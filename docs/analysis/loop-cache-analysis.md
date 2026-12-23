# Loop cache analysis (CacheCost)

Estimates, for each loop of a nest, how many cache lines the nest would touch if that loop were innermost. It splits array addresses into subscripts, groups accesses that reuse each other's data, and prices one access per group. It never changes IR. Its grouping step is a ready-made "which loads reuse each other" test.

| Item | Value |
|---|---|
| `opt -passes=` name | `print<loop-cache-cost>` |
| Entry point | [`CacheCost::getCacheCost`](../../llvm/lib/Analysis/LoopCacheAnalysis.cpp#L578); printer [`run`](../../llvm/lib/Analysis/LoopCacheAnalysis.cpp#L716) |
| Main files | `llvm/lib/Analysis/LoopCacheAnalysis.cpp`, `llvm/include/llvm/Analysis/LoopCacheAnalysis.h` |
| Kind | on-demand object for one outermost loop (not a cached pass-manager analysis) |
| In -O2/-O3 | only through [LoopInterchange](../transforms/loop-interchange.md), added at [`LoopInterchangePass`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L1536) when `PTO.LoopInterchange` is set (default true in `PassBuilder.h`; clang sets it from its own option) |

## Diagram 1: High-level architecture

```mermaid
flowchart TD
  CC["CacheCost<br/>LoopCacheAnalysis.h:187"] -->|"creates"| IR["IndexedReference<br/>LoopCacheAnalysis.h:48"]
  CC --> RG["ReferenceGroups: accesses that reuse"]
  CC --> LC["LoopCosts: loop and cost, sorted"]
  IR --> D["delinearize: base, subscripts, sizes<br/>LoopCacheAnalysis.cpp:349"]
  IR --> TR["hasTemporalReuse<br/>LoopCacheAnalysis.cpp:203"]
  IR --> SR["hasSpacialReuse<br/>LoopCacheAnalysis.cpp:148"]
  IR --> RC["computeRefCost<br/>LoopCacheAnalysis.cpp:260"]
```

*Solid: verified calls or containment.*

An `IndexedReference` is one load or store rewritten as `Base[s1][s2]...`. Turning a flat address back into multi-dimensional subscripts is called *delinearization* (see [delinearization](delinearization.md)). **Temporal reuse** means two accesses touch the same element a few iterations apart; **spatial reuse** means they touch the same cache line.

## Diagram 2: Execution flow

```mermaid
sequenceDiagram
  participant LI as LoopInterchange
  participant CC as CacheCost
  participant IR as IndexedReference
  participant DI as DependenceInfo
  LI->>CC: getCacheCost(OutermostLoop, AR, DI)
  CC->>CC: getCacheCostImpl, collect loops breadth first
  CC->>CC: constructor records trip counts
  CC->>CC: calculateCacheFootprint
  CC->>IR: populateReferenceGroups, innermost loop only
  IR->>IR: delinearize
  IR->>DI: depends(a, b) for temporal reuse
  loop every loop in the nest
    CC->>CC: computeLoopCacheCost
    CC->>IR: computeRefCost on each group head
  end
  CC->>CC: sortLoopCosts, largest first
```

The sorted order is the suggested nest order from outermost to innermost: the loop that is most expensive when innermost belongs outside. LoopInterchange turns it into a position map in [`computeIfUnitinialized`](../../llvm/lib/Transforms/Scalar/LoopInterchange.cpp#L1825) and compares two loops in [`isProfitablePerLoopCacheAnalysis`](../../llvm/lib/Transforms/Scalar/LoopInterchange.cpp#L1942).

## Diagram 3a: Which accesses are analyzed and grouped

```mermaid
flowchart TD
  A{"loop is outermost?"} -->|no| X["return nullptr"]
  A -->|yes| B["each load or store in innermost loop"]
  B --> C{"delinearize succeeds and every subscript<br/>is an affine AddRec?"}
  C -->|no| S["access ignored"]
  C -->|yes| D{"same base pointer, or must alias?"}
  D -->|no| N["start a new group"]
  D -->|yes| E{"temporal reuse with group head?"}
  E -->|yes| J["join group"]
  E -->|no| F{"spatial reuse with group head?"}
  F -->|yes| J
  F -->|no| N
```

*Solid arrows are control flow.*

[`getCacheCostImpl`](../../llvm/lib/Analysis/LoopCacheAnalysis.cpp#L557) also means to reject nests with sibling loops, but [`getInnerMostLoop`](../../llvm/lib/Analysis/LoopCacheAnalysis.cpp#L49) only checks that the breadth-first list is sorted by depth, which siblings satisfy. A nest with two sibling inner loops (`sib.ll`) still got costs printed; only the last loop's accesses are grouped.

An *AddRec* is SCEV's "starts at X, adds Y each iteration" form (see [scalar-evolution](scalar-evolution.md)). If delinearization fails, [`isOneDimensionalArray`](../../llvm/lib/Analysis/LoopCacheAnalysis.cpp#L68) accepts a plain stride of one element.

[`hasTemporalReuse`](../../llvm/lib/Analysis/LoopCacheAnalysis.cpp#L203) accepts a loop-independent dependence, or a constant distance at every level that is zero except at the innermost loop's depth, where it must not exceed `temporal-reuse-threshold` (default 2, see [`temporal-reuse-threshold`](../../llvm/lib/Analysis/AnalysisOptions.td#L362)). The comment says `|d|`, but the code tests only `> MaxDistance`, so negative distances also pass.

## Diagram 3b: Price of one group for a candidate innermost loop L

```mermaid
flowchart TD
  A{"reference invariant in L?"} -->|yes| ONE["cost 1"]
  A -->|no| B{"L only drives the last subscript and<br/>stride under cache line size?"}
  B -->|yes| CONS["cost = ceil(trip * stride / line)"]
  B -->|no| NC["cost = trip count, times trip counts of<br/>other inner dimensions"]
  ONE --> M["multiply by trip counts of the other loops"]
  CONS --> M
  NC --> M
  M --> SUM["sum over groups = cost of L"]
```

*Solid arrows are control flow.*

This is [`computeRefCost`](../../llvm/lib/Analysis/LoopCacheAnalysis.cpp#L260) and [`computeLoopCacheCost`](../../llvm/lib/Analysis/LoopCacheAnalysis.cpp#L680). Unknown trip counts use [`default-trip-count`](../../llvm/lib/Analysis/AnalysisOptions.td#L357) (100). A cost that does not fold to a constant is marked invalid.

Caveat read from [`hasSpacialReuse`](../../llvm/lib/Analysis/LoopCacheAnalysis.cpp#L148): it compares the difference of the last *subscripts* (in elements) with the line size (in bytes), so it is generous for wide elements. These are profitability heuristics, never legality proofs.

## Diagram 4: Dependencies

```mermaid
flowchart LR
  LI["LoopInfo"] -.-> CC["CacheCost"]
  SE["ScalarEvolution"] -.-> CC
  DI["DependenceInfo"] -.-> CC
  AA["AAResults"] -.-> CC
  TTI["TargetTransformInfo cache line size"] -.-> CC
  DEL["Delinearization"] -.-> CC
  CC -.-> IC["LoopInterchange"]
```

*All dashed: data dependencies.*

See [loop-info](loop-info.md), [dependence-analysis](dependence-analysis.md), [alias-analysis](alias-analysis.md) and [target-transform-info](target-transform-info.md). Nothing is preserved or invalidated: the object is rebuilt when needed. The `-cache-line-size` option overrides TTI in [`getCacheLineSize`](../../llvm/lib/Analysis/TargetTransformInfo.cpp#L941).

## Diagram 5: IR in, analysis result out

`scratchpad/ir/an/reuse.ll` (loop body):

```llvm
loop:
  %i = phi i64 [ 0, %entry ], [ %i.next, %loop ]
  %i.next = add nuw nsw i64 %i, 1
  %p0 = getelementptr inbounds i32, ptr %B, i64 %i
  %p1 = getelementptr inbounds i32, ptr %B, i64 %i.next
  %v0 = load i32, ptr %p0, align 4
  %v1 = load i32, ptr %p1, align 4
  %sum = add nsw i32 %v0, %v1
  %q = getelementptr inbounds i32, ptr %A, i64 %i
  store i32 %sum, ptr %q, align 4
  %c = icmp ult i64 %i.next, 100
```

`build/bin/opt -disable-output -passes='print<loop-cache-cost>' -cache-line-size=64 -debug-only=loop-cache-cost reuse.ll` (excerpt; `-debug-only` needs an assertions build):

```
  Found temporal reuse
  Found spacial reuse.
IDENTIFIED REFERENCE GROUPS:
  RefGroup 1:
    %B[{0,+,1}<nuw><nsw><%loop>], Sizes: [4]
    %B[{1,+,1}<nuw><nsw><%loop>], Sizes: [4]
  RefGroup 2:
    %A[{0,+,1}<nuw><nsw><%loop>], Sizes: [4]
    Access is consecutive: RefCost=(TripCount*Stride)/CLS=7
  Loop 'loop' has cost=14
```

```mermaid
flowchart LR
  B0["load B i"] --> G1["group 1"]
  B1["load B i+1"] --> G1
  A["store A i"] --> G2["group 2"]
  G1 --> C["cost 7 + 7 = 14"]
  G2 --> C
```

A second run on a 100x100 nest computing `A[i][j] = B[i][j] + B[i][j+1]` (`cache.ll`) printed, sorted: `Loop 'inner' has cost = 20000`, `Loop 'outer.header' has cost = 1400`. So the `j` loop (`outer.header`) should be innermost. In my runs without `-cache-line-size=64` neither spatial reuse nor consecutive access was detected (both loops 30000), which behaves like a line size of 0; I did not track down why.

## Relevance to predictive commoning

- Group 1 above is exactly a predictive commoning chain: `B[i+1]` this iteration is `B[i]` next iteration.
- Do not use this as the legality test. It ignores intervening stores and picks an approximate distance. Use SCEV differences plus [loop-access-analysis](loop-access-analysis.md) or [alias-analysis](alias-analysis.md) instead, as [loop-load-elimination](../transforms/loop-load-elimination.md) does.
- The idea worth copying: delinearize once, then group by base pointer and subscript difference.

## Key source locations

| Function | Location | Role |
|---|---|---|
| `IndexedReference::IndexedReference` | [`IndexedReference`](../../llvm/lib/Analysis/LoopCacheAnalysis.cpp#L135) | build one access description |
| `delinearize` | [`delinearize`](../../llvm/lib/Analysis/LoopCacheAnalysis.cpp#L349) | subscripts and sizes |
| `isLoopInvariant` | [`isLoopInvariant`](../../llvm/lib/Analysis/LoopCacheAnalysis.cpp#L426) | invariant-reference test |
| `isConsecutive` | [`isConsecutive`](../../llvm/lib/Analysis/LoopCacheAnalysis.cpp#L443) | small-stride test |
| `computeTripCount` | [`computeTripCount`](../../llvm/lib/Analysis/LoopCacheAnalysis.cpp#L96) | SCEV or default trip count |
| `populateReferenceGroups` | [`populateReferenceGroups`](../../llvm/lib/Analysis/LoopCacheAnalysis.cpp#L603) | grouping |
| `computeRefGroupCacheCost` | [`computeRefGroupCacheCost`](../../llvm/lib/Analysis/LoopCacheAnalysis.cpp#L705) | price the group head |
| `calculateCacheFootprint` | [`calculateCacheFootprint`](../../llvm/lib/Analysis/LoopCacheAnalysis.cpp#L583) | driver |
| `sortLoopCosts` | [`sortLoopCosts`](../../llvm/include/llvm/Analysis/LoopCacheAnalysis.h#L251) | descending order |
