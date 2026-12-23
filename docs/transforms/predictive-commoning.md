# Predictive commoning: what LLVM has today, and where a new pass fits

**Predictive commoning** removes a load whose value was already loaded (or stored) in an earlier iteration of the same loop.
The old value is kept in a register and handed to the next iteration through a **PHI** (an SSA instruction that picks its value
depending on which block we came from).

**There is no predictive commoning pass in this tree.** A search of `llvm/lib`, `llvm/include`, `llvm/docs` and `llvm/test` at commit
`6cf9aa55a2af` for "predictive common(ing)" matches only one file, the Hexagon pass described below. So this page documents the *existing* passes
that do part of the job (read from source and tested), then a *suggested* design. Anything suggested is labelled as such.

Test loop used throughout: `for (i = 0; i < n; i++) b[i] = a[i] + a[i+1] + a[i+2];`. It needs only one new load per iteration, but does three.

## Diagram 1: High-level architecture

Who already reuses values across iterations?

```mermaid
flowchart TD
  Goal["Reuse a value from an earlier iteration"]
  Goal -.-> GVN["Load PRE: processNonLocalLoad<br/>GVN.cpp:2407<br/>load to load"]
  Goal -.-> LLE["processLoop<br/>LoopLoadElimination.cpp:484<br/>store to load, distance 1"]
  Goal -.-> VLCR["doVLCR<br/>HexagonVectorLoopCarriedReuse.cpp:591<br/>Hexagon vector values"]
  Goal -.-> LV["isFixedOrderRecurrence<br/>IVDescriptors.cpp:1170<br/>consumes such PHIs, does not create them"]
  Goal -.-> GAP["Reliable load to load reuse at distance 1..N:<br/>no pass"]
  style GAP stroke-dasharray: 5 5
```

*All arrows are conceptual: these passes do not call each other.*

Each existing pass covers one corner. GVN looks for a redundant load and happens to find some loop-carried ones. LoopLoadElimination
is built for loops but only forwards a **store** to a load. The Hexagon pass keeps values in PHIs, but only for that target.
The vectorizer *understands* the resulting PHIs. Details: [gvn](gvn.md), [loop-load-elimination](loop-load-elimination.md),
[hexagon-vector-loop-carried-reuse](hexagon-vector-loop-carried-reuse.md), [loop-vectorize](loop-vectorize.md).

A name to avoid confusing: PowerPC's `ChainCommoning` ([`ChainCommoning`](../../llvm/lib/Target/PowerPC/PPCLoopInstrFormPrep.cpp#L157))
shares **address offsets** to save registers. Its description does not mention removing loads.

### Measured on this tree

| Input | Command | Loads left in the loop | Ideal |
|---|---|---|---|
| `a[i]+a[i+1]+a[i+2]`, `noalias` | `-passes=gvn` | 2 of 3 | 1 |
| same, but `i+2` computed by a plain `add` (no `nuw nsw`) | `-passes=gvn` | **1 of 3** | 1 |
| both versions above | `-passes='default<O2>'`, vectorizers off | 2 of 3 | 1 |
| same | `loop-load-elim`, `newgvn`, `early-cse<memssa>` or `licm` alone | 3 of 3 | 1 |
| `a[i]+a[i+2]` (distance 2 only), `noalias` | `gvn` or `default<O2>` (vectorizers off) | 2 of 2 | 1 |
| `a[i]+a[i+1]+a[i+2]`, `b` may alias `a` | `-passes=gvn` | 3 of 3 | 1, with a runtime alias check |

So GVN *can* build the full chain, but only when the IR happens to have the right form. To carry a value over the backedge it must find an
existing instruction for "next iteration's address". Here that means matching `(i+1)+1` with `i+2`. It rejects the match when the existing
`add` has `nuw`/`nsw` (no-overflow promises) that the translated one cannot guarantee: see
[`FlagsAreSubset`](../../llvm/lib/Analysis/PHITransAddr.cpp#L309). In the `-O2` pipeline, InstCombine also reshapes the address of `a[i+2]`,
which blocks the match too. The full trace is in [gvn](gvn.md).

The opportunity for a new pass is therefore threefold: **reliable** chains (compare addresses with SCEV, not by instruction shape), distances with
no load in between, and loops that need an alias check. A small fix to GVN's matching may be worth considering first, as it could recover
the simplest case without a new pass (inferred, not tested).

## Diagram 2: Execution flow

How the existing passes are reached in the default `-O2` pipeline, and the natural slot for a new one.

```mermaid
flowchart TD
  P["buildPerModuleDefaultPipeline<br/>PassBuilderPipelines.cpp:1661"] --> S["buildModuleSimplificationPipeline<br/>PassBuilderPipelines.cpp:1002"]
  P --> O["buildModuleOptimizationPipeline<br/>PassBuilderPipelines.cpp:1420"]
  S -.->|"via inliner pipeline"| F["buildFunctionSimplificationPipeline<br/>PassBuilderPipelines.cpp:507"]
  F -->|adds| H["invokeLoopOptimizerEndEPCallbacks<br/>PassBuilderPipelines.cpp:639<br/>Hexagon VLCR hooks in here"]
  F -->|adds| G["GVNPass<br/>PassBuilderPipelines.cpp:664"]
  O --> V["addVectorPasses<br/>PassBuilderPipelines.cpp:1252"]
  V -->|"adds first"| LV["LoopVectorizePass<br/>PassBuilderPipelines.cpp:1255"]
  V -->|"adds next"| LLE["LoopLoadEliminationPass<br/>PassBuilderPipelines.cpp:1301"]
  V -->|"adds later"| U["LoopUnrollPass<br/>PassBuilderPipelines.cpp:1377"]
  LLE -.->|"inferred: suggested slot"| NEW["new predictive commoning pass"]
  NEW -.->|"inferred: unroll can remove PHI copies"| U
```

*Solid = direct call while the pipeline is built. Dashed = indirect, or a suggestion when labelled inferred.*

Pipeline building only makes a list; the passes run later in that order. GVN runs well before vectorization and
LoopLoadElimination right after it. Placing the new pass beside LoopLoadElimination means the vectorizer sees plain loads first,
and the new pass then handles what stays scalar. See [pipeline](pipeline.md).

## Diagram 3: Decision flow

**Suggested** checks for a new pass. The boxes name existing helpers; the arrangement is a proposal, not existing code.

```mermaid
flowchart TD
  A["Innermost loop with preheader and single latch?"] -->|no| X["Leave the loop alone"]
  A -->|yes| B["Loads simple, not volatile or atomic, and run every iteration?<br/>isGuaranteedToExecute MustExecute.cpp:305"]
  B -->|no| X
  B -->|yes| C["Same stride for all loads?<br/>getPtrStride LoopAccessAnalysis.cpp:2740"]
  C -->|no| X
  C -->|yes| D["Address difference a constant multiple of the stride?<br/>computeConstantDifference ScalarEvolution.cpp:12503"]
  D -->|no| X
  D -->|yes| E{"Can a store in the loop change these addresses?"}
  E -->|"yes, for certain"| X
  E -->|maybe| R["Runtime check: LoopVersioning<br/>as in LoopLoadElimination.cpp:603"]
  E -->|no| I
  R --> I{"Initial loads safe before the loop?"}
  I -->|no| X
  I -->|yes| T{"Enough registers for one PHI per step?<br/>getNumberOfRegisters TargetTransformInfo.h:1422"}
  T -->|no| X
  T -->|yes| Y["Rewrite the chain"]
```

*Solid arrows are control flow, not calls.*

Two of these are easy to get wrong:

- **Initial loads.** For `a[i], a[i+1], a[i+2]`, the first iteration reads `a[0]`, `a[1]` and `a[2]` anyway, so loading `a[0]` and `a[1]`
  just before the loop adds no new access, provided the loop is entered. For `a[i], a[i+2]`, the value `a[1]` is only read by the
  *second* iteration. Loading it early is speculative, so you need a proof it is dereferenceable
  (see [`isSafeToLoadUnconditionally`](../../llvm/lib/Analysis/Loads.cpp#L467)), a trip-count guard, or peeling.
- **Stores.** One aliasing store between "loaded in iteration i" and "reused in iteration i+k" makes the saved value stale. An alias answer
  for one iteration is not automatically valid across iterations: see [alias-analysis](../analysis/alias-analysis.md) and
  [memory-ssa](../analysis/memory-ssa.md). A store to a *known* chain address could instead supply the value, as LoopLoadElimination does.

## Diagram 4: Dependencies

```mermaid
flowchart LR
  PC["predictive commoning (suggested)"]
  PC -.-> LI["loop shape: LoopInfo, DominatorTree"]
  PC -.-> SE["getMinusSCEV<br/>ScalarEvolution.cpp:4537<br/>address differences"]
  PC -.-> LAA["LoopAccessInfo<br/>LoopAccessAnalysis.h<br/>store conflicts, runtime checks"]
  PC -.-> DA["depends<br/>DependenceAnalysis.cpp:2622<br/>load to load distances"]
  PC -.-> TTI["getMemoryOpCost<br/>TargetTransformInfo.h:1837<br/>profitability"]
  PC -.-> EX["expandCodeFor<br/>ScalarEvolutionExpander.cpp:1566<br/>initial addresses"]
  PC -.-> VER["LoopVersioning<br/>LoopVersioning.cpp"]
```

*All dashed: suggested dependencies of a pass that does not exist yet.*

The two dependence analyses answer different questions:

- **LoopAccessAnalysis does not report load-to-load pairs.** It treats read/read as "no dependence"
  ([`AIsWrite`](../../llvm/lib/Analysis/LoopAccessAnalysis.cpp#L3183)). On the test loop it printed an empty dependence list. It is still
  the right tool for stores, and for building runtime checks.
- **DependenceAnalysis does report them**, as *input* dependences ([`isInput`](../../llvm/lib/Analysis/DependenceAnalysis.cpp#L273)).
  On the test loop, `print<da>` gave `input [-1]!` for `a[i]` to `a[i+1]` and `input [-2]!` for `a[i]` to `a[i+2]`.

You can also subtract the two SCEV addresses directly and divide by the stride, which needs only
[scalar-evolution](../analysis/scalar-evolution.md). That is the lighter option when every access shares one base pointer.

## Diagram 5: IR transformation

**Before** (loop body, simplified from the input file):

```llvm
loop:
  %i = phi i64 [ 0, %entry ], [ %i.next, %loop ]
  %p0 = getelementptr inbounds i32, ptr %a, i64 %i
  %v0 = load i32, ptr %p0, align 4
  %i.next = add nuw nsw i64 %i, 1
  %p1 = getelementptr inbounds i32, ptr %a, i64 %i.next
  %v1 = load i32, ptr %p1, align 4
  %i2 = add nuw nsw i64 %i, 2
  %p2 = getelementptr inbounds i32, ptr %a, i64 %i2
  %v2 = load i32, ptr %p2, align 4
```

**Today**, real output of `build/bin/opt -passes=gvn -S` (rest of the loop trimmed). Only `%v0` became a PHI:

```llvm
entry.loop_crit_edge:
  %v0.pre = load i32, ptr %a, align 4
  br label %loop
loop:
  %v0 = phi i32 [ %v0.pre, %entry.loop_crit_edge ], [ %v1, %loop ]
  %i = phi i64 [ 0, %entry.loop_crit_edge ], [ %i.next, %loop ]
  %p0 = getelementptr inbounds i32, ptr %a, i64 %i
  %i.next = add nuw nsw i64 %i, 1
  %p1 = getelementptr inbounds i32, ptr %a, i64 %i.next
  %v1 = load i32, ptr %p1, align 4
  %i2 = add nuw nsw i64 %i, 2
  %p2 = getelementptr inbounds i32, ptr %a, i64 %i2
  %v2 = load i32, ptr %p2, align 4
```

**Target**, hand-written (no pass produces it; it passes `opt -passes=verify`):

```llvm
preheader:
  %init0 = load i32, ptr %a, align 4
  %a1 = getelementptr inbounds i32, ptr %a, i64 1
  %init1 = load i32, ptr %a1, align 4
  br label %loop
loop:
  %i = phi i64 [ 0, %preheader ], [ %i.next, %loop ]
  %v0 = phi i32 [ %init0, %preheader ], [ %v1, %loop ]
  %v1 = phi i32 [ %init1, %preheader ], [ %v2, %loop ]
  %i.next = add nuw nsw i64 %i, 1
  %i2 = add nuw nsw i64 %i, 2
  %p2 = getelementptr inbounds i32, ptr %a, i64 %i2
  %v2 = load i32, ptr %p2, align 4
```

```mermaid
flowchart LR
  subgraph Pre["preheader"]
    I0["init0 = load a[0]"]
    I1["init1 = load a[1]"]
  end
  subgraph L["each iteration"]
    V2["v2 = load a[i+2]<br/>the only load"]
    V1["v1 = PHI"]
    V0["v0 = PHI"]
  end
  I0 -->|"first iteration"| V0
  I1 -->|"first iteration"| V1
  V2 -->|"next iteration"| V1
  V1 -->|"next iteration"| V0
```

*Arrows are data flow.* The PHIs work like a shift register: each iteration loads one new value, and the older two move down one place.

**Does this block vectorization?** Sometimes.

- *This loop still vectorizes.* `opt -passes=loop-vectorize -mattr=+avx2` handled both the original and the hand-written form at width 8,
  interleave 4. In the hand-written form the PHIs become `vector.recur` values and `shufflevector` instructions, trading wide loads for shuffles.
- *Other loops stop vectorizing.* For `b[i] = a[i]*3; d[i] = a[i+1]^5;` (all `noalias`), plain `-passes='default<O3>'` does **not** vectorize,
  because GVN has already commoned the loads. The store that uses the PHI sits above the load that feeds it, an order the vectorizer rejects.
  Adding `-enable-load-pre=false` brings back width 4. See [loop-vectorize](loop-vectorize.md).

This is the strongest argument for running after the vectorizer. Run time was not measured for any of these.

## Relevance to predictive commoning: a starting plan

1. Start with the smallest useful case: innermost loop, one block, load-only chain, constant distances, no aliasing store.
2. Copy the *structure* of [loop-load-elimination](loop-load-elimination.md). It already collects candidates, asks for runtime checks,
   versions the loop and creates a PHI with an initial load.
3. Expect GVN to have run. The loop may already hold one PHI fed by a load (see "Today" above), so chains must extend an existing PHI.
4. Add intermediate distances, then store-supplied values, then runtime checks, each with its own tests.
5. Decide profit carefully: in the cost model a scalar load often costs the same as an `add`
   (see [target-transform-info](../analysis/target-transform-info.md)), so a plain cost comparison may show no gain.
6. After changing loop values, tell SCEV: [`forgetLoop`](../../llvm/lib/Analysis/ScalarEvolution.cpp#L8564) or
   [`forgetValue`](../../llvm/lib/Analysis/ScalarEvolution.cpp#L8602).

## Key source locations

| Item | Location | Role |
|---|---|---|
| `processNonLocalLoad` | [`processNonLocalLoad`](../../llvm/lib/Transforms/Scalar/GVN.cpp#L2407) | GVN entry for loads redundant across blocks |
| `eliminatePartiallyRedundantLoad` | [`eliminatePartiallyRedundantLoad`](../../llvm/lib/Transforms/Scalar/GVN.cpp#L1949) | Rewrites a partly redundant load |
| `isDependenceDistanceOfOne` | [`isDependenceDistanceOfOne`](../../llvm/lib/Transforms/Scalar/LoopLoadElimination.cpp#L83) | The distance-1 limit |
| `propagateStoredValueToLoadUsers` | [`propagateStoredValueToLoadUsers`](../../llvm/lib/Transforms/Scalar/LoopLoadElimination.cpp#L420) | Best example of making the PHI and initial load |
| `reuseValue` (has known-bad cases, see its page) | [`reuseValue`](../../llvm/lib/Target/Hexagon/HexagonVectorLoopCarriedReuse.cpp#L532) | Hexagon rewrite |
| `isFixedOrderRecurrence` | [`isFixedOrderRecurrence`](../../llvm/lib/Analysis/IVDescriptors.cpp#L1170) | How the vectorizer recognises such PHIs |
