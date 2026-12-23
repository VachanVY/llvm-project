# InstCombine (peephole combining)

InstCombine rewrites instructions into simpler or *canonical* (one agreed standard) forms using a worklist, until nothing more changes or the iteration limit is hit. It never changes the control-flow graph. Later passes rely on the canonical forms, so it matters even when you are not optimizing arithmetic.

| | |
|---|---|
| `opt -passes=` | `instcombine` |
| Entry point | [`InstCombinePass::run`](../../llvm/lib/Transforms/InstCombine/InstructionCombining.cpp#L6387) |
| Main files | `InstCombine/InstructionCombining.cpp` plus one `InstCombine*.cpp` file per instruction family |
| Kind | function |
| Default pipeline | many times, for example [`InstCombinePass`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L552) early, [`InstCombinePass`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L678) after GVN, [`InstCombinePass`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L714) at the end |

## Diagram 1: High-level architecture

```mermaid
flowchart TD
  P["InstCombinePass::run<br/>InstructionCombining.cpp:6387"] --> F["combineInstructionsOverFunction<br/>InstructionCombining.cpp:6304"]
  F --> W["prepareWorklist<br/>InstructionCombining.cpp:6149"]
  F --> R["InstCombinerImpl::run<br/>InstructionCombining.cpp:5856"]
  R --> V["visit, by opcode<br/>InstCombineInternal.h:68 InstVisitor"]
  V --> L["visitLoadInst<br/>InstCombineLoadStoreAlloca.cpp:1146"]
  V --> S["visitStoreInst<br/>InstCombineLoadStoreAlloca.cpp:1537"]
  V --> A["visitAdd<br/>InstCombineAddSub.cpp:1596"]
  V --> PH["visitPHINode<br/>InstCombinePHI.cpp:1384"]
  V --> G["visitGetElementPtrInst<br/>InstructionCombining.cpp:3433"]
  V --> C["visitCallInst<br/>InstCombineCalls.cpp:2084"]
```

Solid arrows are direct calls (`visit` dispatches to the method for the opcode).

`InstCombinerImpl` is one class whose methods are spread over many files. Each `visitX` returns null (no change), the same instruction (changed in place) or a new instruction to replace the old one. Only a few visitors are shown.

## Diagram 2: Execution flow

```mermaid
sequenceDiagram
  participant F as combineInstructionsOverFunction
  participant P as prepareWorklist
  participant R as InstCombinerImpl run
  participant V as visit
  loop up to MaxIterations
    F->>P: dead code removal, constant folding, fill worklist in RPO
    F->>R: process worklist
    loop worklist not empty
      R->>R: erase if trivially dead
      R->>R: tryToSinkInstruction
      R->>V: visit instruction
      V-->>R: null, same or new instruction
      R->>R: replaceAllUsesWith, push users
    end
    F->>F: stop if no change
  end
```

*RPO* (reverse post order) visits definitions before uses. Every change pushes the users back on the worklist, so follow-on folds happen in the same iteration; the default limit is one outer iteration.

## Diagram 3: Decision flow (representative load fold)

```mermaid
flowchart TD
  A["visitLoadInst<br/>InstCombineLoadStoreAlloca.cpp:1146"] --> S{"simplifyLoadInst<br/>InstructionSimplify.cpp:7965"}
  S -->|value found| R["replace load"]
  S -->|no| C["type, GEP index and aggregate canonicalization"]
  C --> AV{"FindAvailableLoadedValue<br/>Loads.cpp:811"}
  AV -->|found| R
  AV -->|no| U{"LI isUnordered<br/>InstCombineLoadStoreAlloca.cpp:1178"}
  U -->|no| X["stop"]
  U -->|yes| NL{"load from null<br/>canSimplifyNullLoadOrGEP :1183"}
  NL -->|yes| UR["mark unreachable, poison"]
  NL -->|no| SE{"single use pointer is a select"}
  SE -->|no| O["const pointer select and nonnull folds"]
  SE -->|yes| D{"isSafeToLoadUnconditionally on both arms<br/>Loads.cpp:467"}
  D -->|no| O
  D -->|yes| T["two loads plus select of values"]
```

Arrows are control flow. Each box that rewrites returns immediately.

The load forwarding here is deliberately tiny: [`FindAvailableLoadedValue`](../../llvm/lib/Analysis/Loads.cpp#L811) walks backwards **inside the load's own block**, gives up after [`DefMaxInstsToScan`](../../llvm/lib/Analysis/Loads.cpp#L560) (6) instructions, and rejects the value if anything in between may modify the location. Loading from both select arms is only legal if neither load can trap. Cross-block redundancy is left to [gvn](gvn.md) and [early-cse](early-cse.md).

## Diagram 4: Dependencies

```mermaid
flowchart LR
  AA["AAManager"] -.-> P["InstCombinePass<br/>InstructionCombining.cpp:6387"]
  AC["AssumptionAnalysis"] -.-> P
  DT["DominatorTreeAnalysis"] -.-> P
  TLI["TargetLibraryAnalysis"] -.-> P
  TTI["TargetIRAnalysis"] -.-> P
  PSI["ProfileSummary and BlockFrequency, only with profile"] -.-> P
  LRT["LastRunTrackingAnalysis"] -.-> P
  P -.->|"via visitLoadInst"| VL["visitLoadInst<br/>InstCombineLoadStoreAlloca.cpp:1146"]
  VL --> IS["simplifyLoadInst<br/>InstCombineLoadStoreAlloca.cpp:1148"]
  P --> K["preserves CFGAnalyses and LastRunTracking"]
```

Dashed arrows are analyses requested by the pass or indirect calls (labelled); solid arrows are calls or results.

`LastRunTrackingAnalysis` lets the pass return early when nothing changed since its last run on this function. MemorySSA is not used and not preserved.

## Diagram 5: IR transformation

Command: `build/bin/opt -passes=instcombine -S in.ll`. Before:

```llvm
define i32 @sel(i1 %c) {
  %p = select i1 %c, ptr @A, ptr @B
  %v = load i32, ptr %p, align 4
  ret i32 %v
}
define i32 @fwd(ptr %p, i32 %x) {
  store i32 %x, ptr %p, align 4
  %v = load i32, ptr %p, align 4
  ret i32 %v
}
define i32 @carried(ptr %a, i32 %n) {
entry:
  br label %loop
loop:
  %i = phi i64 [ 1, %entry ], [ %next, %loop ]
  %s = phi i32 [ 0, %entry ], [ %t2, %loop ]
  %im1 = add nsw i64 %i, -1
  %p0 = getelementptr inbounds i32, ptr %a, i64 %im1
  %x = load i32, ptr %p0, align 4
  %p1 = getelementptr inbounds i32, ptr %a, i64 %i
  %y = load i32, ptr %p1, align 4
  %t = add i32 %x, %y
  %t2 = add i32 %s, %t
  %next = add nsw i64 %i, 1
  %c = icmp slt i64 %next, 100
  br i1 %c, label %loop, label %exit
exit:
  ret i32 %t2
}
```

After (`@A`, `@B` are `global i32`; header trimmed):

```llvm
define i32 @sel(i1 %c) {
  %A.val = load i32, ptr @A, align 4
  %B.val = load i32, ptr @B, align 4
  %v = select i1 %c, i32 %A.val, i32 %B.val
  ret i32 %v
}

define i32 @fwd(ptr %p, i32 %x) {
  store i32 %x, ptr %p, align 4
  ret i32 %x
}

define i32 @carried(ptr %a, i32 %n) {
entry:
  br label %loop

loop:                                             ; preds = %loop, %entry
  %i = phi i64 [ 1, %entry ], [ %next, %loop ]
  %s = phi i32 [ 0, %entry ], [ %t2, %loop ]
  %0 = getelementptr [4 x i8], ptr %a, i64 %i
  %p0 = getelementptr i8, ptr %0, i64 -4
  %x = load i32, ptr %p0, align 4
  %p1 = getelementptr inbounds nuw [4 x i8], ptr %a, i64 %i
  %y = load i32, ptr %p1, align 4
  %t = add i32 %x, %y
  %t2 = add i32 %s, %t
  %next = add nuw nsw i64 %i, 1
  %c = icmp samesign ult i64 %i, 99
  br i1 %c, label %loop, label %exit

exit:                                             ; preds = %loop
  ret i32 %t2
}
```

```mermaid
flowchart LR
  A["load of select of addresses"] --> B["select of two loaded values"]
  C["store then load"] --> D["stored value used directly"]
  E["a of i minus 1 and a of i in a loop"] --> F["both loads stay, GEPs rewritten"]
```

## Relevance to predictive commoning

- `@carried` is your target: `a[i-1]` re-reads what `a[i]` loaded one iteration earlier, and InstCombine cannot remove it.
- Expect canonical IR as input: GEPs become `getelementptr [4 x i8]` or `i8` byte offsets, `i - 1` becomes a constant byte offset. Compare addresses with [scalar-evolution](../analysis/scalar-evolution.md), not by matching GEP shapes.
- Run InstCombine after your pass to clean up PHIs and compare results.
- A loop pass must not rely on InstCombine for loop-aware work; it has no loop analysis in its required list.

## Key source locations

| Function | Location | Role |
|---|---|---|
| `InstCombinePass::run` | [`InstCombinePass::run`](../../llvm/lib/Transforms/InstCombine/InstructionCombining.cpp#L6387) | pass entry |
| `combineInstructionsOverFunction` | [`combineInstructionsOverFunction`](../../llvm/lib/Transforms/InstCombine/InstructionCombining.cpp#L6304) | iteration loop |
| `prepareWorklist` | [`prepareWorklist`](../../llvm/lib/Transforms/InstCombine/InstructionCombining.cpp#L6149) | initial worklist |
| `InstCombinerImpl::run` | [`InstCombinerImpl::run`](../../llvm/lib/Transforms/InstCombine/InstructionCombining.cpp#L5856) | main loop |
| `tryToSinkInstruction` | [`tryToSinkInstruction`](../../llvm/lib/Transforms/InstCombine/InstructionCombining.cpp#L5632) | sink to single user block |
| `InstCombinerImpl` | [`InstCombinerImpl`](../../llvm/lib/Transforms/InstCombine/InstCombineInternal.h#L66) | visitor class |
| `visitLoadInst` | [`visitLoadInst`](../../llvm/lib/Transforms/InstCombine/InstCombineLoadStoreAlloca.cpp#L1146) | load folds |
| `FindAvailableLoadedValue` | [`FindAvailableLoadedValue`](../../llvm/lib/Analysis/Loads.cpp#L811) | block local forwarding |
