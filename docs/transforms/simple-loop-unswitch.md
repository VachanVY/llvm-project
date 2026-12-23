# SimpleLoopUnswitch

Unswitching moves a loop-invariant condition out of a loop. A *trivial* unswitch handles a branch that exits the loop: the test is simply hoisted to the preheader, with no code duplication. A *non-trivial* unswitch clones the loop, one copy per outcome, so neither copy tests the condition any more.

| Item | Value |
|---|---|
| `opt -passes=` name | `simple-loop-unswitch<nontrivial>` (parameters `nontrivial`, `trivial`; defaults: trivial only, per [`SimpleLoopUnswitchPass`](../../llvm/include/llvm/Transforms/Scalar/SimpleLoopUnswitch.h#L74)) |
| Entry point | [`SimpleLoopUnswitchPass::run`](../../llvm/lib/Transforms/Scalar/SimpleLoopUnswitch.cpp#L3459) |
| Main files | `SimpleLoopUnswitch.cpp`, `Transforms/Utils/LoopUtils.cpp` |
| Pass kind | loop |
| Default pipeline | On. O1: [`SimpleLoopUnswitchPass`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L433), trivial only. O2/O3: [`SimpleLoopUnswitchPass`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L607), non-trivial **only at O3**. A second run is gated on [`ShouldRunExtraSimpleLoopUnswitch`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L616), which IndVarSimplify can request. After vectorization, another runs only above O1 with [`extra_vectorizer_passes`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L1306), when its extra-passes marker analysis was set |

## Diagram 1: High-level architecture

```mermaid
flowchart TD
  P["SimpleLoopUnswitchPass::run<br/>SimpleLoopUnswitch.cpp:3459"] --> U["unswitchLoop<br/>SimpleLoopUnswitch.cpp:3394"]
  U --> T["unswitchAllTrivialConditions<br/>SimpleLoopUnswitch.cpp:1124"]
  U --> B["unswitchBestCondition<br/>SimpleLoopUnswitch.cpp:3300"]
  T --> TB["unswitchTrivialBranch<br/>SimpleLoopUnswitch.cpp:520"]
  T --> TS["unswitchTrivialSwitch<br/>SimpleLoopUnswitch.cpp:819"]
  B --> C["collectUnswitchCandidates<br/>SimpleLoopUnswitch.cpp:2698"]
  B --> F["findBestNonTrivialUnswitchCandidate<br/>SimpleLoopUnswitch.cpp:3122"]
  B --> N["unswitchNontrivialInvariants<br/>SimpleLoopUnswitch.cpp:1955"]
```

Two independent paths: a cheap one that never copies code, and a cost-driven one that does.

## Diagram 2: Execution flow

```mermaid
sequenceDiagram
  participant P as run
  participant U as unswitchLoop
  participant B as unswitchBestCondition
  participant N as unswitchNontrivialInvariants
  P->>U: loop plus analyses
  U->>U: unswitchAllTrivialConditions, return if it changed
  U->>B: if non-trivial allowed
  B->>B: collectUnswitchCandidates
  B->>B: collectUnswitchCandidatesWithInjections
  B->>B: findBestNonTrivialUnswitchCandidate
  B->>B: turnSelectIntoBranch or turnGuardIntoBranch
  B->>N: chosen terminator and invariants
  N->>N: buildClonedLoopBlocks and buildClonedLoops
  N->>N: deleteDeadBlocksFromLoop, rebuildLoopAfterUnswitch
  N->>N: postUnswitch tells the pass manager
```

Only **one** non-trivial condition is handled per visit; the loop pass manager revisits the resulting loops.

## Diagram 3a: Trivial unswitching

```mermaid
flowchart TD
  A["loop in simplify form and LCSSA"] --> B["walk blocks from the header"]
  B --> C["block has side effects or<br/>convergent call?"]
  C -->|yes| X["stop"]
  C -->|no| D["terminator is branch or switch<br/>on non-constant value"]
  D -->|no| X
  D --> E["condition, or some and/or inputs,<br/>invariant and one successor exits"]
  E -->|no| X
  E --> F["hoist test to preheader,<br/>continue with next block"]
```

## Diagram 3b: Non-trivial unswitching

```mermaid
flowchart TD
  A["enable-nontrivial-unswitch flag, or<br/>nontrivial parameter and no divergence"] -->|no| X["stop"]
  A --> B["function not optsize"]
  B -->|no| X
  B --> C["safe to clone, reducible CFG,<br/>exits can be split"]
  C -->|no| X
  C --> D["at least one candidate"]
  D -->|no| X
  D --> E["cheapest cost times multiplier<br/>&lt; unswitch-threshold 50"]
  E -->|no| X
  E --> F["freeze condition if needed,<br/>clone and unswitch"]
```

Arrows in 3a and 3b are control flow.

The *cost* is the size of the code that would be duplicated, from `TargetTransformInfo`. The multiplier ([`calculateUnswitchCostMultiplier`](../../llvm/lib/Transforms/Scalar/SimpleLoopUnswitch.cpp#L2605)) grows with sibling loops and remaining candidates to stop exponential growth. [`shouldInsertFreeze`](../../llvm/lib/Transforms/Scalar/SimpleLoopUnswitch.cpp#L3280) adds `freeze` when the branch might not have executed originally and its condition may be poison, because branching on poison before the loop would be new undefined behaviour. "Partial" unswitching, on a condition that is invariant along one path only, uses [`hasPartialIVCondition`](../../llvm/lib/Transforms/Utils/LoopUtils.cpp#L2391).

## Diagram 4: Dependencies

```mermaid
flowchart LR
  P["SimpleLoopUnswitch"] -.-> DT["DominatorTree, LoopInfo"]
  P -.-> SE["ScalarEvolution"]
  P -.-> AA["AliasAnalysis"]
  P -.-> TTI["TargetTransformInfo"]
  P -.-> AC["AssumptionCache"]
  P -.-> MS["MemorySSA"]
  P --> ICF["ICFLoopSafetyInfo"]
  P --> LPM["LPMUpdater"]
  P --> CM["CodeMetrics::collectEphemeralValues"]
```

Legend: solid = direct use; dashed = analysis input.

It updates DominatorTree, LoopInfo and [MemorySSA](../analysis/memory-ssa.md) in place, preserves the standard loop analyses, and calls `forgetLoop` or `forgetTopmostLoop` on SCEV. New sibling loops are reported through `LPMUpdater`.

## Diagram 5: IR transformation

Command: `build/bin/opt -passes='loop-mssa(simple-loop-unswitch<nontrivial>)' -S u.ll`

Input:

```llvm
loop:
  %i = phi i64 [ 0, %entry ], [ %i.next, %latch ]
  %s = phi i32 [ 0, %entry ], [ %s.next, %latch ]
  %p = getelementptr inbounds i32, ptr %a, i64 %i
  %v = load i32, ptr %p
  br i1 %flag, label %then, label %else
then:
  %x = mul i32 %v, 3
  br label %latch
else:
  %y = add i32 %v, 7
  br label %latch
latch:
  %t = phi i32 [ %x, %then ], [ %y, %else ]
  %s.next = add i32 %s, %t
  %i.next = add nuw nsw i64 %i, 1
  %c = icmp slt i64 %i.next, %n
  br i1 %c, label %loop, label %exit
```

Real output (abbreviated to the key lines):

```llvm
entry:
  br i1 %flag, label %entry.split.us, label %entry.split
loop.us:
  %v.us = load i32, ptr %p.us, align 4
  br label %then.us
latch.us:
  %t.us = phi i32 [ %x.us, %then.us ]
  br i1 %c.us, label %loop.us, label %exit.split.us
loop:
  %v = load i32, ptr %p, align 4
  br label %else
latch:
  %s.next = add i32 %s, %y
  br i1 %c, label %loop, label %exit.split
exit:
  %.us-phi = phi i32 [ %s.next.lcssa, %exit.split ], [ %s.next.lcssa.us, %exit.split.us ]
```

```mermaid
flowchart TD
  C["if flag, tested once"] -->|true| T["loop.us: only the then path"]
  C -->|false| F["loop: only the else path"]
  T --> E["exit merges both"]
  F --> E
```

The branch is in the header and runs whenever the loop is entered, so no `freeze` was needed. The `.us` suffix marks the cloned copy.

## Relevance to predictive commoning

Unswitching runs much earlier and helps you: innermost loops arrive with fewer invariant branches, so more loads execute on every iteration (a precondition for carrying their values in PHIs). Note the duplication: your pass may see several near-identical loops, and at O2 invariant branches remain because non-trivial unswitching is O3 only. The safety reasoning about hoisting (freeze, guaranteed to execute) applies when you speculate the initial loads into the preheader; see [must-execute](../analysis/must-execute.md).

## Key source locations

| Function | Location | Role |
|---|---|---|
| [`unswitchLoop`](../../llvm/lib/Transforms/Scalar/SimpleLoopUnswitch.cpp#L3394) | Scalar | trivial first, then best non-trivial |
| [`unswitchTrivialBranch`](../../llvm/lib/Transforms/Scalar/SimpleLoopUnswitch.cpp#L520) | Scalar | hoist an exiting branch |
| [`collectUnswitchCandidates`](../../llvm/lib/Transforms/Scalar/SimpleLoopUnswitch.cpp#L2698) | Scalar | invariant branches, switches, selects, guards |
| [`isSafeForNoNTrivialUnswitching`](../../llvm/lib/Transforms/Scalar/SimpleLoopUnswitch.cpp#L3088) | Scalar | clone legality |
| [`findBestNonTrivialUnswitchCandidate`](../../llvm/lib/Transforms/Scalar/SimpleLoopUnswitch.cpp#L3122) | Scalar | cost model |
| [`unswitchNontrivialInvariants`](../../llvm/lib/Transforms/Scalar/SimpleLoopUnswitch.cpp#L1955) | Scalar | clone and rewire |
| [`injectPendingInvariantConditions`](../../llvm/lib/Transforms/Scalar/SimpleLoopUnswitch.cpp#L2893) | Scalar | create a new invariant check to unswitch on |
| [`postUnswitch`](../../llvm/lib/Transforms/Scalar/SimpleLoopUnswitch.cpp#L1930) | Scalar | notify the loop pass manager |
