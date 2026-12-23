# Loop Rotation

Rotation turns a top-tested loop (`while`) into a bottom-tested loop (`do ... while`) guarded by one copy of the test. The *header* (first block of the loop) is duplicated into the preheader, and the *latch* (the block that jumps back) becomes the exiting block. After rotation the body is known to run once the loop is entered, so later passes can hoist loads and reason about trip counts.

| Item | Value |
|---|---|
| `opt -passes=` | `loop-rotate` inside `loop(...)` or `loop-mssa(...)` |
| Entry point | [`LoopRotatePass::run`](../../llvm/lib/Transforms/Scalar/LoopRotation.cpp#L57) |
| Main files | [LoopRotation.cpp](../../llvm/lib/Transforms/Scalar/LoopRotation.cpp), [LoopRotationUtils.cpp](../../llvm/lib/Transforms/Utils/LoopRotationUtils.cpp) |
| Pass kind | loop pass |
| Default -O2/-O3 | simplification loop pipeline, between two LICM runs ([`LoopRotatePass`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L603)); again in the module optimization pipeline before vectorization ([`LoopRotatePass`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L1526)) |

## Diagram 1: High-level architecture

```mermaid
flowchart TD
  P["LoopRotatePass::run<br/>LoopRotation.cpp:57"] --> U["LoopRotation<br/>LoopRotationUtils.cpp:1020"]
  U --> PL["processLoop<br/>LoopRotationUtils.cpp:994"]
  PL --> SL["simplifyLoopLatch<br/>LoopRotationUtils.cpp:956"]
  PL --> RL["rotateLoop<br/>LoopRotationUtils.cpp:395"]
  SL --> SP["shouldSpeculateInstrs<br/>LoopRotationUtils.cpp:886"]
  RL --> PR["profitableToRotateLoopExitingLatch<br/>LoopRotationUtils.cpp:190"]
  RL --> RW["RewriteUsesOfClonedInstructions<br/>LoopRotationUtils.cpp:101"]
  RL --> BW["updateBranchWeights<br/>LoopRotationUtils.cpp:216"]
```

Solid = direct call verified in source.

The pass file is a thin wrapper: it picks the header-size budget and calls a utility that other passes can also call. All real work is in the `LoopRotate` class.

## Diagram 2: Execution flow

```mermaid
sequenceDiagram
  participant P as LoopRotatePass::run
  participant U as LoopRotate
  participant SSA as SSAUpdater side
  P->>U: LoopRotation with threshold
  U->>U: simplifyLoopLatch
  U->>U: rotateLoop checks
  U->>U: move invariants or clone header into preheader
  U->>SSA: RewriteUsesOfClonedInstructions adds PHIs
  U->>U: moveToHeader, update DomTree and MemorySSA
  U->>U: split critical edges or fold the guard
  U->>U: MergeBlockIntoPredecessor
  U-->>P: changed
```

The order matters: header contents are copied first, then every value with two definitions (original and clone) is repaired with PHI nodes, then the CFG shape is restored to canonical form. `simplifyLoopLatch` is a cheaper alternative: it folds a trivial latch (typically one increment) into the exiting block.

The threshold is `rotation-max-header-size` (default 16, [`rotation-max-header-size`](../../llvm/lib/Transforms/Scalar/ScalarOptions.td#L346)), or 0 when header duplication is disabled or the function is minsize (unless vectorization is forced or `enable-loop-header-duplication-at-minsize` is set).

## Diagram 3: Decision flow

```mermaid
flowchart TD
  A{"more than 1 block, conditional<br/>header exits the loop, one latch"} -->|no| X["not rotated"]
  A -->|yes| B{"latch already exiting and<br/>rotation not profitable"}
  B -->|yes| X
  B -->|no| C{"header duplicatable,<br/>not convergent, cost valid"}
  C -->|no| X
  C -->|yes| D{"NumInsts within MaxHeaderSize<br/>LoopRotationUtils.cpp:452"}
  D -->|no| X
  D -->|yes| E{"LTO pre-link with<br/>inline candidates"}
  E -->|yes| X
  E -->|no| F{"preheader and dedicated exits<br/>LoopRotationUtils.cpp:474"}
  F -->|no| X
  F -->|yes| R["rotate"]
  R --> G{"guard folds to constant enter"}
  G -->|yes| H["unconditional branch"]
  G -->|no| I["split edges, new preheader"]
```

Solid arrows are control flow.

"Profitable" ([`profitableToRotateLoopExitingLatch`](../../llvm/lib/Transforms/Utils/LoopRotationUtils.cpp#L190)) means a header PHI is used only by the header's exit, or (only when `CheckExitCount` is set, which in the default pipeline is the [pre-vectorization instance](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L1526), not the [`LoopRotatePass`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L603) in simplification) rotating would turn an uncomputable latch exit count into a computable one. A latch just simplified also justifies rotating.

While copying the header, an instruction is **moved** (not cloned) to the preheader only if its operands are invariant and it neither reads nor writes memory ([line 588](../../llvm/lib/Transforms/Utils/LoopRotationUtils.cpp#L588)); loads are always cloned.

## Diagram 4: Dependencies

```mermaid
flowchart LR
  LI["LoopInfo, DominatorTree"] -.-> R["LoopRotate"]
  TTI["TTI and CodeMetrics"] -.-> R
  AC["AssumptionCache"] -.-> R
  SE["ScalarEvolution"] -.-> R
  R --> SIM["simplifyInstruction"]
  R --> EDGE["SplitCriticalEdge,<br/>MergeBlockIntoPredecessor"]
  R --> MSU["MemorySSAUpdater"]
  R --> FG["SE forgetTopmostLoop"]
```

Solid = direct call; dashed = analysis consumed.

Rotation changes the CFG heavily, so it updates LoopInfo, DominatorTree and MemorySSA itself and tells ScalarEvolution to forget the whole nest. It preserves the standard loop analyses plus MemorySSA. See [loop-info](../analysis/loop-info.md), [scalar-evolution](../analysis/scalar-evolution.md), [dominator-tree](../analysis/dominator-tree.md).

## Diagram 5: IR transformation

Command: `build/bin/opt -passes='loop(loop-rotate)' -S rot.ll`

Before:

```llvm
define i32 @sum(ptr %a, i32 %n) {
entry:
  br label %header
header:
  %i = phi i32 [ 0, %entry ], [ %i.next, %body ]
  %s = phi i32 [ 0, %entry ], [ %s.next, %body ]
  %c = icmp slt i32 %i, %n
  br i1 %c, label %body, label %exit
body:
  %idx = sext i32 %i to i64
  %p = getelementptr inbounds i32, ptr %a, i64 %idx
  %v = load i32, ptr %p, align 4
  %s.next = add i32 %s, %v
  %i.next = add nsw i32 %i, 1
  br label %header
exit:
  ret i32 %s
}
```

After (real output):

```llvm
entry:
  %c1 = icmp slt i32 0, %n
  br i1 %c1, label %body.lr.ph, label %exit
body.lr.ph:
  br label %body
body:
  %s3 = phi i32 [ 0, %body.lr.ph ], [ %s.next, %body ]
  %i2 = phi i32 [ 0, %body.lr.ph ], [ %i.next, %body ]
  %idx = sext i32 %i2 to i64
  %p = getelementptr inbounds i32, ptr %a, i64 %idx
  %v = load i32, ptr %p, align 4
  %s.next = add i32 %s3, %v
  %i.next = add nsw i32 %i2, 1
  %c = icmp slt i32 %i.next, %n
  br i1 %c, label %body, label %header.exit_crit_edge
header.exit_crit_edge:
  %split = phi i32 [ %s.next, %body ]
  br label %exit
exit:
  %s.lcssa = phi i32 [ %split, %header.exit_crit_edge ], [ 0, %entry ]
  ret i32 %s.lcssa
```

```mermaid
flowchart LR
  A["entry, header test, body, back"] --> B["guard in entry"]
  B --> C["preheader body.lr.ph"]
  C --> D["single-block body, test at bottom"]
```

The loop is now one block that always executes when entered, and `body.lr.ph` is a safe place to put code that should run only if the loop runs.

## Relevance to predictive commoning

- Expect rotated input: the preheader is only reached when at least one iteration runs, so an initial load such as `a[-1+start]` placed there is much easier to justify.
- The body still needs to be proven to execute the original load on the first iteration (multiple blocks, early exits); rotation does not guarantee that.
- If your pass requires rotated form, check `L->isRotatedForm()` and bail; do not rotate inside the pass.
- Cloned header code means an unrotated load can appear twice (guard plus body).

## Key source locations

| Function | Location | Role |
|---|---|---|
| `LoopRotatePass::run` | [`run`](../../llvm/lib/Transforms/Scalar/LoopRotation.cpp#L57) | entry, threshold |
| `LoopRotation` | [`LoopRotation`](../../llvm/lib/Transforms/Utils/LoopRotationUtils.cpp#L1020) | public utility |
| `processLoop` | [`processLoop`](../../llvm/lib/Transforms/Utils/LoopRotationUtils.cpp#L994) | latch simplification then rotate |
| `rotateLoop` | [`rotateLoop`](../../llvm/lib/Transforms/Utils/LoopRotationUtils.cpp#L395) | checks and transform |
| `simplifyLoopLatch` | [`simplifyLoopLatch`](../../llvm/lib/Transforms/Utils/LoopRotationUtils.cpp#L956) | fold trivial latch |
| `RewriteUsesOfClonedInstructions` | [`RewriteUsesOfClonedInstructions`](../../llvm/lib/Transforms/Utils/LoopRotationUtils.cpp#L101) | SSA repair |
