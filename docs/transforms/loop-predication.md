# LoopPredication

A *guard* (`llvm.experimental.guard`, or a branch using `llvm.experimental.widenable.condition`) is a check that may bail out to an interpreter ("deoptimize") and is allowed to fail *earlier* than strictly necessary. Managed-language JITs use guards for array bounds checks. This pass replaces a range check `i u< len`, which changes every iteration, with a loop-invariant check covering all iterations at once.

| Item | Value |
|---|---|
| `opt -passes=` name | `loop-predication` |
| Entry point | [`LoopPredicationPass::run`](../../llvm/lib/Transforms/Scalar/LoopPredication.cpp#L305) |
| Main files | `LoopPredication.cpp`, `Analysis/GuardUtils.cpp`, `Transforms/Utils/GuardUtils.cpp` |
| Pass kind | loop |
| Default pipeline | Not in the default pipeline (only registered in [PassRegistry.def:810](../../llvm/lib/Passes/PassRegistry.def#L810)); front ends that emit guards add it themselves |

## Diagram 1: High-level architecture

```mermaid
flowchart LR
  P["LoopPredicationPass::run<br/>LoopPredication.cpp:305"] --> R["runOnLoop<br/>LoopPredication.cpp:1168"]
  R --> LC["parseLoopLatchICmp<br/>LoopPredication.cpp:786"]
  R --> PR["isLoopProfitableToPredicate<br/>LoopPredication.cpp:853"]
  R --> G["widenGuardConditions<br/>LoopPredication.cpp:705"]
  R --> W["widenWidenableBranchGuardConditions<br/>LoopPredication.cpp:735"]
  R --> E["predicateLoopExits<br/>LoopPredication.cpp:1013"]
  G --> CH["widenChecks<br/>LoopPredication.cpp:694"]
  W --> CH
  CH --> RC["widenICmpRangeCheck<br/>LoopPredication.cpp:630"]
  RC --> H["widenICmpRangeCheckIncrementingLoop<br/>LoopPredication.cpp:516<br/>or Decrementing:566"]
  H --> EX["expandCheck<br/>LoopPredication.cpp:349"]
```

There are two independent ideas here: widening range checks inside the loop, and `predicateLoopExits`, which folds whole loop exits into a guard above the loop.

## Diagram 2: Execution flow

```mermaid
sequenceDiagram
  participant R as runOnLoop
  participant G as widenGuardConditions
  participant C as widenICmpRangeCheck
  participant H as Incrementing or Decrementing helper
  participant X as SCEVExpander
  R->>R: parseLoopLatchICmp
  R->>R: isLoopProfitableToPredicate
  R->>G: each guard
  G->>G: parseWidenableGuard
  G->>C: each icmp via widenChecks
  C->>C: parseLoopICmp and generateLoopLatchCheck
  C->>H: step is 1 or -1
  H->>X: expandCheck, twice
  H-->>G: freeze of the and of both checks
  G->>G: setOperand on the guard
  R->>R: predicateLoopExits
```

A *SCEV* is ScalarEvolution's formula for a value, and an *add recurrence* `{start,+,step}` is its form for induction variables. [`parseLoopICmp`](../../llvm/lib/Transforms/Scalar/LoopPredication.cpp#L323) turns an `icmp` into (predicate, add recurrence, limit).

## Diagram 3: Decision flow

```mermaid
flowchart TD
  A["module uses guards or<br/>widenable conditions?"] -->|no| X["no change"]
  A -->|yes| B["preheader exists"]
  B -->|no| X
  B --> C["latch check is affine IV,<br/>step 1 or -1, supported predicate"]
  C -->|no| X
  C --> D["isLoopProfitableToPredicate:853<br/>latch exit is not deopt, and no other<br/>exit is much likelier than the latch"]
  D -->|no| X
  D --> E["guard check is<br/>affine IV u&lt; limit"]
  E -->|no| S["check left as is"]
  E --> F["same step as latch,<br/>IV type compatible"]
  F -->|no| S
  F --> G["start and limits loop invariant<br/>and safe to expand"]
  G -->|no| S
  G --> H["replace check with invariant one"]
```

Arrows here are control flow. Line numbers are in `LoopPredication.cpp`.

For an up-counting loop the new condition is `start u< len` and `latchLimit <pred> len - start + latchStart - 1`, where `<pred>` is the latch predicate with its strictness flipped ([`widenICmpRangeCheckIncrementingLoop`](../../llvm/lib/Transforms/Scalar/LoopPredication.cpp#L516)). [`isLoopInvariantValue`](../../llvm/lib/Transforms/Scalar/LoopPredication.cpp#L479) also accepts an unordered load from constant or `invariant.load` memory that is still inside the loop. Profitability is skipped with `loop-predication-skip-profitability-checks`.

## Diagram 4: Dependencies

```mermaid
flowchart LR
  P["LoopPredication"] -.-> SE["ScalarEvolution"]
  P -.-> AA["AliasAnalysis"]
  P -.-> DT["DominatorTree and LoopInfo"]
  P -.-> AC["AssumptionCache"]
  P -.-> MS["MemorySSA updater, optional"]
  P --> EX["SCEVExpander"]
  P --> GU["parseWidenableGuard<br/>GuardUtils.cpp:138"]
  P --> WB["widenWidenableBranch<br/>GuardUtils.cpp:81"]
```

Legend: solid = direct call into a utility; dashed = analysis input.

The result preserves the usual loop analyses, plus MemorySSA when it was available. Branch probabilities are computed from `!prof` metadata directly, not from [BranchProbabilityInfo](../analysis/block-frequency-branch-probability.md), as a source comment explains.

## Diagram 5: IR transformation

Command: `build/bin/opt -passes='loop(loop-predication)' -S g.ll`

Input (loop part; `%len` and `%n` are arguments):

```llvm
loop.ph:
  br label %loop
loop:
  %i = phi i32 [ 0, %loop.ph ], [ %i.next, %loop ]
  %s = phi i32 [ 0, %loop.ph ], [ %s.next, %loop ]
  %in.bounds = icmp ult i32 %i, %len
  call void (i1, ...) @llvm.experimental.guard(i1 %in.bounds, i32 9) [ "deopt"() ]
  %p = getelementptr inbounds i32, ptr %a, i32 %i
  %v = load i32, ptr %p
  %s.next = add i32 %s, %v
  %i.next = add nuw i32 %i, 1
  %c = icmp ult i32 %i.next, %n
  br i1 %c, label %loop, label %exit
```

Real output (same part; entry and exit blocks trimmed):

```llvm
loop.ph:
  %0 = icmp ule i32 %n, %len
  %1 = icmp ult i32 0, %len
  %2 = and i1 %1, %0
  %3 = freeze i1 %2
  br label %loop
loop:
  %i = phi i32 [ 0, %loop.ph ], [ %i.next, %loop ]
  %s = phi i32 [ 0, %loop.ph ], [ %s.next, %loop ]
  %in.bounds = icmp ult i32 %i, %len
  call void (i1, ...) @llvm.experimental.guard(i1 %3, i32 9) [ "deopt"() ]
  call void @llvm.assume(i1 %in.bounds)
  %p = getelementptr inbounds i32, ptr %a, i32 %i
  %v = load i32, ptr %p, align 4
```

```mermaid
flowchart LR
  A["guard on i u&lt; len<br/>evaluated per iteration"] --> B["guard on invariant value<br/>computed in preheader"]
  B --> C["assume i u&lt; len keeps the fact"]
```

The guard is still inside the loop but its condition no longer changes, so [unswitching](simple-loop-unswitch.md) can later move it out. The `assume` keeps the per-iteration fact available to later passes.

## Relevance to predictive commoning

Barely relevant: it rewrites bounds checks, not loads. The reusable ideas are expanding loop-invariant SCEVs into the preheader with `SCEVExpander` (`isSafeToExpandAt` first) and adding `freeze` when hoisting a possibly poison value. Loops that contain guards or other early exits are a hazard for you: a load in a later part of the body may not execute in every iteration, see [must-execute](../analysis/must-execute.md).

## Key source locations

| Function | Location | Role |
|---|---|---|
| [`runOnLoop`](../../llvm/lib/Transforms/Scalar/LoopPredication.cpp#L1168) | Scalar | driver |
| [`parseLoopLatchICmp`](../../llvm/lib/Transforms/Scalar/LoopPredication.cpp#L786) | Scalar | understand the latch test |
| [`generateLoopLatchCheck`](../../llvm/lib/Transforms/Scalar/LoopPredication.cpp#L421) | Scalar | truncate latch IV to range type |
| [`isLoopProfitableToPredicate`](../../llvm/lib/Transforms/Scalar/LoopPredication.cpp#L853) | Scalar | exit probability heuristic |
| [`widenICmpRangeCheck`](../../llvm/lib/Transforms/Scalar/LoopPredication.cpp#L630) | Scalar | match and widen one check |
| [`widenICmpRangeCheckDecrementingLoop`](../../llvm/lib/Transforms/Scalar/LoopPredication.cpp#L566) | Scalar | down-counting form |
| [`expandCheck`](../../llvm/lib/Transforms/Scalar/LoopPredication.cpp#L349) | Scalar | emit invariant compare |
| [`predicateLoopExits`](../../llvm/lib/Transforms/Scalar/LoopPredication.cpp#L1013) | Scalar | fold loop exits into a guard above the loop |
