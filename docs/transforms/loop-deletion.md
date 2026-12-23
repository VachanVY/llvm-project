# Loop Deletion

LoopDeletion removes loops that have no observable effect, loops that are never entered, and backedges that are never taken. It does not require the loop to be empty: it requires that nothing computed in it is visible outside and that the loop terminates (or is assumed to).

| Item | Value |
|---|---|
| `opt -passes=` | `loop-deletion` inside `loop(...)` |
| Entry point | [`LoopDeletionPass::run`](../../llvm/lib/Transforms/Scalar/LoopDeletion.cpp#L485) |
| Main files | [LoopDeletion.cpp](../../llvm/lib/Transforms/Scalar/LoopDeletion.cpp), [LoopUtils.cpp](../../llvm/lib/Transforms/Utils/LoopUtils.cpp#L521) |
| Pass kind | loop pass |
| Default -O2/-O3 | second simplification loop pipeline ([`LoopDeletionPass`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L624)); after rotation in module optimization ([`LoopDeletionPass`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L1533)) |

## Diagram 1: High-level architecture

```mermaid
flowchart TD
  R["LoopDeletionPass::run<br/>LoopDeletion.cpp:485"] --> D["deleteLoopIfDead<br/>LoopDeletion.cpp:405"]
  R --> B["breakBackedgeIfNotTaken<br/>LoopDeletion.cpp:368"]
  D --> N["isLoopNeverExecuted<br/>LoopDeletion.cpp:116"]
  D --> I["isLoopDead<br/>LoopDeletion.cpp:60"]
  D --> DL["deleteDeadLoop<br/>LoopUtils.cpp:521"]
  B --> P["canProveExitOnFirstIteration<br/>LoopDeletion.cpp:185"]
  B --> BL["breakLoopBackedge<br/>LoopUtils.cpp:745"]
  I --> FIN["isLoopNestFinite<br/>LoopInfo.cpp:1211"]
  P --> V["getValueOnFirstIteration<br/>LoopDeletion.cpp:146"]
```

Solid = direct call verified in source.

There are two tries: delete the whole loop, and if that fails, remove only the backedge (the body then runs at most once).

## Diagram 2: Execution flow

```mermaid
sequenceDiagram
  participant R as run
  participant D as deleteLoopIfDead
  participant B as breakBackedgeIfNotTaken
  participant U as LoopUtils
  R->>D: loop
  D->>D: never executed, or isLoopDead
  D->>U: deleteDeadLoop
  R->>B: only if not deleted
  B->>B: SCEV trip count or first-iteration proof
  B->>U: breakLoopBackedge
  R->>R: markLoopAsDeleted on the updater
```

`breakBackedgeIfNotTaken` reports "Deleted" too, because without a backedge the loop no longer exists for the loop pass manager.

## Diagram 3: Decision flow

```mermaid
flowchart TD
  A{"preheader and dedicated exits"} -->|no| X["try backedge only"]
  A -->|yes| B{"exit block is EH pad"}
  B -->|yes| X
  B -->|no| C{"never executed<br/>LoopDeletion.cpp:431"}
  C -->|yes| Y["delete, exit PHIs become poison"]
  C -->|no| D{"at most one exit block"}
  D -->|no| X
  D -->|yes| E{"exit PHI values invariant<br/>and same from all exits"}
  E -->|no| X
  E -->|yes| F{"no side effects,<br/>droppable ignored"}
  F -->|no| X
  F -->|yes| G{"loop nest finite"}
  G -->|no| X
  G -->|yes| Z["deleteDeadLoop"]
```

Solid arrows are control flow.

"Never executed" means every predecessor of the preheader branches on a constant away from it. `isLoopDead` may hoist exit values out of the loop (`makeLoopInvariant`) even when it then gives up, which is why the result can be "Modified".

The backedge path first needs a single latch. The backedge is then broken when the maximum backedge-taken count is 0, or the exact count is 0, or (unless SCEV knows it is non-zero) [`canProveExitOnFirstIteration`](../../llvm/lib/Transforms/Scalar/LoopDeletion.cpp#L185) succeeds by simulating iteration one with constant folding (on by default, `loop-deletion-enable-symbolic-execution`; it gives up on irreducible control flow or a missing loop predecessor).

## Diagram 4: Dependencies

```mermaid
flowchart LR
  SE["ScalarEvolution"] -.-> LD["LoopDeletion"]
  DT["DominatorTree, LoopInfo"] -.-> LD
  MS["MemorySSA, optional"] -.-> LD
  LD --> IS["InstructionSimplify"]
  LD --> LU["deleteDeadLoop, breakLoopBackedge"]
  LD --> UP["LPMUpdater markLoopAsDeleted"]
```

Solid = direct call; dashed = analysis consumed.

The utilities keep DominatorTree, LoopInfo, SCEV and MemorySSA up to date, and the pass reports them preserved. It assumes LCSSA (asserted). See [scalar-evolution](../analysis/scalar-evolution.md) and [loop-simplify-lcssa](loop-simplify-lcssa.md).

## Diagram 5: IR transformation

Command: `build/bin/opt -passes='loop(loop-deletion)' -S del.ll`

Before:

```llvm
define i32 @dead(i32 %x) mustprogress {
entry:
  br label %loop
loop:
  %i = phi i32 [ 0, %entry ], [ %i.next, %loop ]
  %i.next = add nuw nsw i32 %i, 1
  %c = icmp ult i32 %i.next, 100
  br i1 %c, label %loop, label %exit
exit:
  ret i32 %x
}
define void @once(ptr %p) {
entry:
  br label %loop
loop:
  %i = phi i32 [ 0, %entry ], [ %i.next, %loop ]
  store i32 %i, ptr %p, align 4
  %i.next = add i32 %i, 1
  %c = icmp ult i32 %i.next, 1
  br i1 %c, label %loop, label %exit
exit:
  ret void
}
```

After (real output, attributes trimmed):

```llvm
define i32 @dead(i32 %x) {
entry:
  br label %exit
exit:
  ret i32 %x
}
define void @once(ptr %p) {
entry:
  br label %loop
loop:
  %i = phi i32 [ 0, %entry ]
  store i32 %i, ptr %p, align 4
  %i.next = add i32 %i, 1
  %c = icmp ult i32 %i.next, 1
  br label %exit
exit:
  ret void
}
```

```mermaid
flowchart LR
  A["@dead: preheader, loop, exit"] --> B["preheader to exit"]
  C["@once: backedge never taken"] --> D["straight-line code, store kept"]
```

`@dead` disappears completely; `@once` has a store, so only its backedge is removed.

## Relevance to predictive commoning

- Little direct relevance. A commoning pass leaves loads dead, not loops.
- Loops with trip count 0 or 1 may already be gone before you see them, but still check the trip count: reuse gains nothing with one iteration.
- `breakLoopBackedge` and `deleteDeadLoop` show the full set of analyses that must be updated after CFG surgery.

## Key source locations

| Function | Location | Role |
|---|---|---|
| `LoopDeletionPass::run` | [`run`](../../llvm/lib/Transforms/Scalar/LoopDeletion.cpp#L485) | entry |
| `deleteLoopIfDead` | [`deleteLoopIfDead`](../../llvm/lib/Transforms/Scalar/LoopDeletion.cpp#L405) | whole-loop deletion |
| `isLoopDead` | [`isLoopDead`](../../llvm/lib/Transforms/Scalar/LoopDeletion.cpp#L60) | no observable effect |
| `breakBackedgeIfNotTaken` | [`breakBackedgeIfNotTaken`](../../llvm/lib/Transforms/Scalar/LoopDeletion.cpp#L368) | backedge removal |
| `deleteDeadLoop` | [`deleteDeadLoop`](../../llvm/lib/Transforms/Utils/LoopUtils.cpp#L521) | CFG and analysis update |
| `breakLoopBackedge` | [`breakLoopBackedge`](../../llvm/lib/Transforms/Utils/LoopUtils.cpp#L745) | cut latch edge |
| `isLoopNestFinite` | [`isLoopNestFinite`](../../llvm/lib/Analysis/LoopInfo.cpp#L1211) | termination test |
