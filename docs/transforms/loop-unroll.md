# Loop Unrolling and Peeling

*Unrolling* copies the loop body several times so one iteration of the new loop does the work of N old ones; *full* unrolling removes the loop. *Peeling* copies the first (or last) few iterations outside the loop. Both live in the same decision code, and partial unrolling ends with a small load CSE that removes loads repeated between neighbouring copies.

| Item | Value |
|---|---|
| `opt -passes=` | `loop-unroll` (function pass), `loop-unroll-full` (loop pass) |
| Entry points | [`LoopUnrollPass::run`](../../llvm/lib/Transforms/Scalar/LoopUnrollPass.cpp#L1649), [`LoopFullUnrollPass::run`](../../llvm/lib/Transforms/Scalar/LoopUnrollPass.cpp#L1546), both call [`tryToUnrollLoop`](../../llvm/lib/Transforms/Scalar/LoopUnrollPass.cpp#L1112) |
| Main files | `Scalar/LoopUnrollPass.cpp`, `Utils/LoopUnroll.cpp`, `Utils/LoopUnrollRuntime.cpp`, `Utils/LoopPeel.cpp` |
| Default -O2/-O3 | [`LoopFullUnrollPass`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L633) in the loop simplification pipeline (O1: [`LoopFullUnrollPass`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L451)); [`LoopUnrollPass`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L1377) after the vectorizers (full-LTO post-link: [`LoopUnrollPass`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L1276)); the latter is not part of the ThinLTO pre-link pipeline, and full unroll is skipped there with sample PGO |

## Diagram 1: High-level architecture

```mermaid
flowchart TD
  F["LoopUnrollPass::run<br/>LoopUnrollPass.cpp:1649"] --> T["tryToUnrollLoop<br/>LoopUnrollPass.cpp:1112"]
  L["LoopFullUnrollPass::run<br/>LoopUnrollPass.cpp:1546"] --> T
  T --> C["computeUnrollCount<br/>LoopUnrollPass.cpp:976"]
  C --> PC["computePeelCount<br/>LoopPeel.cpp:749"]
  T --> P["peelLoop<br/>LoopPeel.cpp:1102"]
  T --> U["UnrollLoop<br/>LoopUnroll.cpp:927"]
  U --> R["UnrollRuntimeLoopRemainder<br/>LoopUnrollRuntime.cpp:673"]
  T -->|after peeling| S["simplifyLoopAfterUnroll<br/>LoopUnroll.cpp:368"]
  U --> S
  S --> CSE["loadCSE<br/>LoopUnroll.cpp:290"]
```

Solid arrows are direct calls.

There is one decision function and two ways to change the IR: `peelLoop` or `UnrollLoop`. Never both in one visit (the code asserts that the count is 1 when peeling). `loadCSE` is reached only when `simplifyLoopAfterUnroll` receives alias analysis, which happens for partial or runtime unrolling in the new pass manager `loop-unroll`, not for peeling, not for the runtime remainder loop and not in the legacy pass.

## Diagram 2: Execution flow

```mermaid
sequenceDiagram
  participant Run as LoopUnrollPass run
  participant Try as tryToUnrollLoop
  participant Cnt as computeUnrollCount
  participant Un as UnrollLoop
  participant Simp as simplifyLoopAfterUnroll
  Run->>Run: simplifyLoop and formLCSSARecursively on all loops
  Run->>Try: each loop from the worklist
  Try->>Try: pragmas, loop-simplify form, UnrollCostEstimator
  Try->>Cnt: trip count, trip multiple, loop size
  Cnt-->>Try: Count and PeelCount
  alt PeelCount is not zero
    Try->>Try: peelLoop
    Try->>Simp: AA is nullptr, so no loadCSE
  else Count is not zero
    Try->>Un: UnrollLoopOptions
    Un->>Un: optional UnrollRuntimeLoopRemainder
    Un->>Un: clone body, rewire header PHIs and latches
    Un->>Simp: SimplifyIVs only if not completely unrolled
    Simp->>Simp: simplifyLoopIVs, loadCSE, instsimplify, DCE
  end
```

A *trip count* is how many times the loop body runs; the *trip multiple* is a number known to divide it. The pass first puts every loop in *loop-simplify form* (one preheader, one latch, dedicated exits) and *LCSSA form* (values used after the loop pass through a PHI in an exit block), then visits loops one at a time.

## Diagram 3: Decision flow

### 3a: Gatekeeping in tryToUnrollLoop

```mermaid
flowchart TD
  A{"disabled by metadata or unroll-and-jam pragma? :1131"} -->|yes| X["Unmodified"]
  A -->|no| B{"loop-simplify form? :1161"}
  B -->|no| X
  B -->|yes| C{"OnlyWhenForced and not enabled? :1176"}
  C -->|yes| X
  C -->|no| D{"all thresholds zero and not optsize? :1193"}
  D -->|yes| X
  D -->|no| E{"canUnroll: convergence, size, noduplicate? :1230"}
  E -->|no| X
  E -->|yes| F{"inline candidates and not forced? :1242"}
  F -->|yes| X
  F -->|no| G["computeUnrollCount :1292"]
  G --> H{"Count is zero?"}
  H -->|yes| X
  H -->|no| I{"PeelCount set?"}
  I -->|yes| J["peelLoop"]
  I -->|no| K{"full-unroll pass and not a full unroll?"}
  K -->|yes| X
  K -->|no| L{"UnrollLoop: preheader, latch, cloneable, header address not taken, latch form, runtime remainder"}
  L -->|fails| X
  L -->|ok| M["unrolled"]
```

Line numbers are in `LoopUnrollPass.cpp`. Arrows mean control flow.

These are cheap rejections. `canUnroll` refuses loops whose instructions must not be copied. A call that the inliner may still inline also blocks unrolling (unless unrolling is forced and this is not an LTO pre-link), because inlining first gives a better size estimate. A runtime remainder failure is ignored when unrolling is forced.

### 3b: Choosing the count (priority order)

```mermaid
flowchart TD
  P{"explicit peel count or unroll pragma or option?"} -->|accepted| R1["use it"]
  P -->|no| Q{"trip count known and shouldFullUnroll accepts?"}
  Q -->|yes| R2["full unroll"]
  Q -->|no| U{"small max trip count and UpperBound or MaxOrZero?"}
  U -->|yes| R3["upper bound unroll"]
  U -->|no| K{"computePeelCount sets PeelCount?"}
  K -->|yes| R4["peel, Count = 1"]
  K -->|no| M{"trip count known?"}
  M -->|yes| R5["shouldPartialUnroll: needs UP.Partial"]
  M -->|no| R6["shouldRuntimeUnroll: needs UP.Runtime"]
```

The order is that of [`computeUnrollCount`](../../llvm/lib/Transforms/Scalar/LoopUnrollPass.cpp#L976). Arrows mean control flow. A pragma or option count that cannot be honoured falls through to the later strategies. Partial and runtime unrolling are off unless the target (through TTI), an option or a pragma turns them on. The size threshold is larger above O2.

### 3c: What computePeelCount peels for

```mermaid
flowchart TD
  A{"canPeel and innermost, or target allows nests? :749"} -->|no| Z["PeelCount = 0"]
  A -->|yes| Q{"forced peel count option?"}
  Q -->|yes| F["peel from the front"]
  Q -->|no| R{"peeling allowed, size fits, not already at max?"}
  R -->|no| Z
  R -->|yes| B["PhiAnalyzer :808, countToEliminateCompares :816"]
  B --> D{"any count so far?"}
  D -->|no| E["peelToTurnInvariantLoadsDereferenceable :820"]
  D -->|yes| M{"within max peel count?"}
  E -->|1| M
  M -->|yes| F
  E -->|0| G{"last-iteration count within max?"}
  M -->|no| G
  G -->|yes| H["peel the last iteration"]
  G -->|no| I{"trip count unknown, profile peeling allowed, small estimate?"}
  I -->|yes| F
  I -->|no| Z
```

Line numbers are in `LoopPeel.cpp`. Arrows mean control flow.

[`PhiAnalyzer::calculate`](../../llvm/lib/Transforms/Utils/LoopPeel.cpp#L343) is the interesting part: for `x = phi [init], [y]` it asks after how many iterations `x` holds a loop-invariant value. It does not look through loads, so a PHI that carries a *loaded* value from the previous iteration (the predictive commoning pattern) is "Unknown" and does not cause peeling.

## Diagram 4: Dependencies

```mermaid
flowchart LR
  P["loop-unroll"] -.-> SE["ScalarEvolution"]
  P -.-> DT["DominatorTree"]
  P -.-> LI["LoopInfo"]
  P -.-> TTI["TargetTransformInfo"]
  P -.-> AC["AssumptionCache"]
  P -.-> AA["AAManager"]
  P -.-> BFI["BlockFrequency and ProfileSummary"]
  CSE["loadCSE"] --> MS["MemorySSA, built locally on demand"]
  CSE -.-> SE
  CSE -.-> AA
```

Solid arrows are direct construction or calls; dashed arrows are analyses consumed.

`loop-unroll` requests these analyses in [`LoopUnrollPass::run`](../../llvm/lib/Transforms/Scalar/LoopUnrollPass.cpp#L1649) (BlockFrequency only with a profile, UniformityInfo only on targets with divergent branches). It preserves DominatorTree, LoopInfo and ScalarEvolution ([`getLoopPassPreservedAnalyses`](../../llvm/lib/Analysis/LoopAnalysisManager.cpp#L141)). SCEV's cached facts about the loop nest are dropped with [`forgetTopmostLoop`](../../llvm/lib/Transforms/Utils/LoopUnroll.cpp#L1126). See [scalar-evolution](../analysis/scalar-evolution.md), [memory-ssa](../analysis/memory-ssa.md), [alias-analysis](../analysis/alias-analysis.md), [target-transform-info](../analysis/target-transform-info.md).

## Diagram 5: IR transformation

### 5a: Partial unroll by 2 plus load CSE

Input (`a` and `b` are `noalias`), the loop `a[i] = b[i] + b[i+1]`:

```llvm
loop:
  %i = phi i64 [ 0, %entry ], [ %i.next, %loop ]
  %i.next = add nuw nsw i64 %i, 1
  %p0 = getelementptr inbounds i32, ptr %b, i64 %i
  %x = load i32, ptr %p0, align 4
  %p1 = getelementptr inbounds i32, ptr %b, i64 %i.next
  %y = load i32, ptr %p1, align 4
  %s = add i32 %x, %y
  %pa = getelementptr inbounds i32, ptr %a, i64 %i
  store i32 %s, ptr %pa, align 4
  %c = icmp ne i64 %i.next, 100
  br i1 %c, label %loop, label %exit
```

Output of `build/bin/opt -passes=loop-unroll -unroll-count=2 -S sum.ll` (loop block only):

```llvm
loop:
  %i = phi i64 [ 0, %entry ], [ %i.next.1, %loop ]
  %i.next = add nuw nsw i64 %i, 1
  %p0 = getelementptr inbounds i32, ptr %b, i64 %i
  %x = load i32, ptr %p0, align 4
  %p1 = getelementptr inbounds i32, ptr %b, i64 %i.next
  %y = load i32, ptr %p1, align 4
  %s = add i32 %x, %y
  %pa = getelementptr inbounds i32, ptr %a, i64 %i
  store i32 %s, ptr %pa, align 4
  %i.next.1 = add nuw nsw i64 %i, 2
  %p1.1 = getelementptr inbounds i32, ptr %b, i64 %i.next.1
  %y.1 = load i32, ptr %p1.1, align 4
  %s.1 = add i32 %y, %y.1
  %pa.1 = getelementptr inbounds i32, ptr %a, i64 %i.next
  store i32 %s.1, ptr %pa.1, align 4
  %c.1 = icmp ne i64 %i.next.1, 100
  br i1 %c.1, label %loop, label %exit, !llvm.loop !0
```

```mermaid
flowchart LR
  A["4 loads per 2 iterations"] --> B["copy 2 reload of b i+1 replaced by %y"]
  B --> C["3 loads per 2 iterations"]
```

How [`loadCSE`](../../llvm/lib/Transforms/Utils/LoopUnroll.cpp#L290) did it: it walks the dominator tree of the loop with a scoped hash table keyed by the **SCEV of the pointer** (SCEV is a symbolic formula for a value). The second copy's `b[i+1]` has the same SCEV as `%y`'s address, so the load is replaced. A store bumps a "generation" number; a match from an older generation is accepted only if [MemorySSA](../analysis/memory-ssa.md) shows no clobbering write in between ([`getMatchingValue`](../../llvm/lib/Transforms/Utils/LoopUnroll.cpp#L262)). One load per unrolled iteration still crosses the backedge: `b[i]` of the next round is `%y.1`, and removing it needs a PHI, which `loadCSE` never creates.

### 5b: Peeling one iteration

`build/bin/opt -passes=loop-unroll -unroll-peel-count=1 -S sum.ll` (excerpt, empty forwarding blocks omitted):

```llvm
loop.peel:
  %i.next.peel = add nuw nsw i64 0, 1
  %p0.peel = getelementptr inbounds i32, ptr %b, i64 0
  %x.peel = load i32, ptr %p0.peel, align 4
  %p1.peel = getelementptr inbounds i32, ptr %b, i64 %i.next.peel
  %y.peel = load i32, ptr %p1.peel, align 4
  ...
loop:
  %i = phi i64 [ %i.next.peel, %entry.peel.newph ], [ %i.next, %loop ]
```

```mermaid
flowchart LR
  E["entry"] --> P["loop.peel: iteration 0"]
  P --> N["new preheader"]
  N --> L["loop from i = 1"]
```

The header PHIs now take their initial values from the last peeled copy ([`setIncomingValueForBlock`](../../llvm/lib/Transforms/Utils/LoopPeel.cpp#L1386)). Loads in the loop are not rewritten to use `%y.peel`; no load CSE runs after peeling.

### 5c: PHI copies and unrolling

A loop that already carries the previous load in a PHI (`%prev = phi [%init, %entry], [%cur, %loop]`, the shape predictive commoning produces) unrolled by 2 with `-unroll-count=2` (excerpt):

```llvm
  %prev = phi i32 [ %init, %entry ], [ %cur.1, %loop ]
  %cur = load i32, ptr %p1, align 4
  %s = add i32 %prev, %cur
  ...
  %cur.1 = load i32, ptr %p1.1, align 4
  %s.1 = add i32 %cur, %cur.1
```

The header PHI remains, but the intermediate copy now uses `%cur` directly, so the "move previous value" happens once per two original iterations. This is why predictive commoning implementations unroll by the length of the PHI chain. Without `-unroll-count` or a target enabling partial unroll, this loop (trip count 100) is left alone.

## Relevance to predictive commoning

- **Reuse** [`UnrollLoop`](../../llvm/lib/Transforms/Utils/LoopUnroll.cpp#L927) for the "unroll to remove PHI copies" step, and [`peelLoop`](../../llvm/lib/Transforms/Utils/LoopPeel.cpp#L1102) if you want initial values computed by real iterations. Usually a load in the preheader is cheaper than peeling, but it needs proof that the address is dereferenceable.
- `loadCSE` covers only reuse **within** one unrolled iteration, only for identical pointer SCEVs, and never across the backedge.
- Peeling and complete unrolling do not call `loadCSE` in this file; [gvn](gvn.md) or [early-cse](early-cse.md) has to clean up.
- Ordering: `LoopUnrollPass` runs after the vectorizers, so unrolling done by your pass before vectorization changes what the vectorizer sees.

## Key source locations

| Function | Location | Role |
|---|---|---|
| `tryToUnrollLoop` | [`tryToUnrollLoop`](../../llvm/lib/Transforms/Scalar/LoopUnrollPass.cpp#L1112) | gatekeeping and dispatch |
| `computeUnrollCount` | [`computeUnrollCount`](../../llvm/lib/Transforms/Scalar/LoopUnrollPass.cpp#L976) | strategy and count |
| `computePeelCount` | [`computePeelCount`](../../llvm/lib/Transforms/Utils/LoopPeel.cpp#L749) | peel decision |
| `peelLoop` | [`peelLoop`](../../llvm/lib/Transforms/Utils/LoopPeel.cpp#L1102) | clone iterations outside the loop |
| `UnrollLoop` | [`UnrollLoop`](../../llvm/lib/Transforms/Utils/LoopUnroll.cpp#L927) | clone the body, fix PHIs and branches |
| `UnrollRuntimeLoopRemainder` | [`UnrollRuntimeLoopRemainder`](../../llvm/lib/Transforms/Utils/LoopUnrollRuntime.cpp#L673) | prologue or epilogue loop for unknown trip counts |
| `isEpilogProfitable` | [`isEpilogProfitable`](../../llvm/lib/Transforms/Utils/LoopUnroll.cpp#L210) | pick epilogue if a header PHI starts from a constant |
| `simplifyLoopAfterUnroll` | [`simplifyLoopAfterUnroll`](../../llvm/lib/Transforms/Utils/LoopUnroll.cpp#L368) | IV simplify, load CSE, instsimplify, DCE |
| `loadCSE` | [`loadCSE`](../../llvm/lib/Transforms/Utils/LoopUnroll.cpp#L290) | remove repeated loads in the unrolled body |
