# LoopDistribute

Loop distribution (also called loop fission) splits one loop into several consecutive loops over the same iterations. LLVM does it for one reason: to isolate a memory *dependence cycle* (a statement that needs a value written in an earlier iteration) so that the remaining work can be vectorized. It often versions the loop with runtime overlap checks first.

| Item | Value |
|---|---|
| `opt -passes=` name | `loop-distribute` |
| Entry point | [`LoopDistributePass::run`](../../llvm/lib/Transforms/Scalar/LoopDistribute.cpp#L983) |
| Main files | `LoopDistribute.cpp`, `Transforms/Utils/LoopVersioning.cpp`, `Analysis/LoopAccessAnalysis.cpp` |
| Pass kind | function |
| Default pipeline | Scheduled in the O1 and higher module optimization pipeline ([`LoopDistributePass`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L1550), and [full LTO](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L2240) `LoopDistributePass`), but **does nothing by default**: a loop is processed only with `llvm.loop.distribute.enable` metadata (`#pragma clang loop distribute(enable)`) or the flag [`enable-loop-distribute`](../../llvm/lib/Transforms/Scalar/ScalarOptions.td#L242) |

## Diagram 1: High-level architecture

```mermaid
flowchart TD
  P["LoopDistributePass::run<br/>LoopDistribute.cpp:983"] --> R["runImpl<br/>LoopDistribute.cpp:946"]
  R --> L["LoopDistributeForLoop::processLoop<br/>LoopDistribute.cpp:633"]
  L --> M["MemoryInstructionDependences<br/>LoopDistribute.cpp:583"]
  L --> C["InstPartitionContainer<br/>LoopDistribute.cpp:245"]
  C -.->|holds| I["InstPartition<br/>LoopDistribute.cpp:94"]
  L --> V["LoopVersioning::versionLoop"]
  C -.->|member| CL["cloneLoops<br/>LoopDistribute.cpp:407"]
```

Legend: solid = direct call or construction; dashed = containment. A *partition* is the set of instructions that will form one output loop. `MemoryInstructionDependences` annotates each memory instruction with how many unsafe dependences start or end there.

## Diagram 2: Execution flow

```mermaid
sequenceDiagram
  participant R as runImpl
  participant L as processLoop
  participant A as LoopAccessInfoManager
  participant P as InstPartitionContainer
  participant V as LoopVersioning
  R->>L: each innermost loop, if forced or flag on
  L->>A: getInfo(loop)
  L->>P: addToCyclicPartition or addToNewNonCyclicPartition
  L->>P: mergeBeforePopulating
  L->>P: populateUsedSet
  L->>P: mergeToAvoidDuplicatedLoads
  L->>P: computePartitionSetForPointers
  L->>L: includeOnlyCrossPartitionChecks
  L->>V: versionLoop and annotateLoopWithNoAlias, if needed
  L->>P: cloneLoops
  L->>P: removeUnusedInsts
```

Memory instructions seed the partitions in program order; [`populateUsedSet`](../../llvm/lib/Transforms/Scalar/LoopDistribute.cpp#L400) then pulls in everything they depend on (address arithmetic, induction variable, branch).

## Diagram 3: Decision flow

```mermaid
flowchart TD
  A["innermost, not already distributed,<br/>enabled"] --> B["one exit block, simplify form,<br/>rotated"]
  B -->|no| X["not distributed"]
  B --> C["LAA says memory is not vectorizable"]
  C -->|it is| X
  C --> D["dependences were recorded"]
  D -->|no| X
  D --> E["at least 2 partitions after seeding"]
  E -->|no| X
  E --> F["at least 2 after merging<br/>non-cyclic and duplicated loads"]
  F -->|no| X
  F --> G["convergent op and a SCEV predicate?"]
  G -->|yes| X
  G --> H["SCEV predicate cost &le; 8<br/>or 128 with pragma"]
  H -->|no| X
  H --> I["not forced but all transforms<br/>disabled by hint?"]
  I -->|yes| X
  I --> J["convergent op and pointer checks?"]
  J -->|yes| X
  J --> Y["version if needed, clone, prune"]
```

Arrows here are control flow. All checks are in [`processLoop`](../../llvm/lib/Transforms/Scalar/LoopDistribute.cpp#L633).

Why the merges: adjacent cycle-free partitions can share one vectorized loop, and a load must not be duplicated, because copying it into two loops would reorder it relative to the stores. There is **no cost model**: that is why it is opt-in. A function-wide "disable all transforms" hint also stops it unless distribution is forced.

## Diagram 4: Dependencies

```mermaid
flowchart LR
  P["LoopDistribute"] -.-> LAA["LoopAccessAnalysis"]
  P -.-> SE["ScalarEvolution"]
  P -.-> LI["LoopInfo, DominatorTree"]
  P -.-> ORE["OptimizationRemarkEmitter"]
  P --> V["LoopVersioning"]
  P --> CL["cloneLoopWithPreheader"]
  P --> S["SplitBlock and formLCSSARecursively"]
```

Legend: solid = direct call; dashed = analysis input.

Only LoopInfo and the DominatorTree are preserved. The key input is [LoopAccessInfo](../analysis/loop-access-analysis.md): its `MemoryDepChecker` dependences (see `Dep.isPossiblyBackward()` at [LoopDistribute.cpp:606](../../llvm/lib/Transforms/Scalar/LoopDistribute.cpp#L606)) and its runtime pointer checks. [`includeOnlyCrossPartitionChecks`](../../llvm/lib/Transforms/Scalar/LoopDistribute.cpp#L881) drops checks between pointers that stay in the same loop.

## Diagram 5: IR transformation

Command: `build/bin/opt -passes=loop-distribute -enable-loop-distribute -S d.ll`

Input, equivalent to `a[i+1] = a[i]*b[i]; c[i] = d[i]*e[i];` (`%a` is `noalias`, the rest may alias):

```llvm
for.body:
  %i = phi i64 [ 0, %entry ], [ %i.next, %for.body ]
  %va = load i32, ptr %pa          ; a[i]
  %vb = load i32, ptr %pb          ; b[i]
  %mul = mul i32 %vb, %va
  %i.next = add nuw nsw i64 %i, 1
  store i32 %mul, ptr %pa1         ; a[i+1]
  %vd = load i32, ptr %pd
  %ve = load i32, ptr %pe
  %mul2 = mul i32 %vd, %ve
  store i32 %mul2, ptr %pc         ; c[i]
  %cond = icmp eq i64 %i.next, 100
  br i1 %cond, label %exit, label %for.body
```

(GEPs omitted above.) Real output, abbreviated:

```llvm
for.body.lver.check:
  %scevgep = getelementptr i8, ptr %c, i64 400
  %scevgep1 = getelementptr i8, ptr %b, i64 400
  %bound0 = icmp ult ptr %c, %scevgep1
  %bound1 = icmp ult ptr %b, %scevgep
  %found.conflict = and i1 %bound0, %bound1
  br i1 %found.conflict, label %for.body.ph.lver.orig, label %for.body.ph.ldist1

for.body.ldist1:                       ; the recurrence on a
  %va.ldist1 = load i32, ptr %pa.ldist1, align 4, !alias.scope !2
  %vb.ldist1 = load i32, ptr %pb.ldist1, align 4, !alias.scope !5
  store i32 %mul.ldist1, ptr %pa1.ldist1, align 4, !alias.scope !2

for.body:                              ; vectorizable part
  %vd = load i32, ptr %pd, align 4, !alias.scope !7
  %ve = load i32, ptr %pe, align 4, !alias.scope !9
  store i32 %mul2, ptr %pc, align 4, !alias.scope !11, !noalias !5
```

The metadata `llvm.loop.isdistributed` prevents reprocessing.

```mermaid
flowchart TD
  C["check c against b"] -->|overlap| O["original loop"]
  C -->|disjoint| A["loop 1: a recurrence, stays scalar"]
  A --> B["loop 2: c = d * e, can vectorize"]
```

Only one of the possible pointer pairs is checked: the one that crosses the two new loops.

## Relevance to predictive commoning

Two points. First, the `a[i+1] = a[i]*b[i]` loop that is isolated here is exactly a load you could remove: `a[i]` is the value stored by the previous iteration ([loop-load-elimination](loop-load-elimination.md) does that, and runs after vectorization). Second, the seeding code shows how to walk `MemoryDepChecker` dependences in program order. Distribution is off by default, so it will rarely change the loops you see.

## Key source locations

| Function | Location | Role |
|---|---|---|
| [`runImpl`](../../llvm/lib/Transforms/Scalar/LoopDistribute.cpp#L946) | Scalar | worklist and enable check |
| [`processLoop`](../../llvm/lib/Transforms/Scalar/LoopDistribute.cpp#L633) | Scalar | all legality and the transform |
| [`setForced`](../../llvm/lib/Transforms/Scalar/LoopDistribute.cpp#L916) | Scalar | read loop metadata |
| [`mergeBeforePopulating`](../../llvm/lib/Transforms/Scalar/LoopDistribute.cpp#L305) | Scalar | merge heuristics |
| [`mergeToAvoidDuplicatedLoads`](../../llvm/lib/Transforms/Scalar/LoopDistribute.cpp#L318) | Scalar | keep each load once |
| [`computePartitionSetForPointers`](../../llvm/lib/Transforms/Scalar/LoopDistribute.cpp#L470) | Scalar | pointer to partition map |
| [`cloneLoops`](../../llvm/lib/Transforms/Scalar/LoopDistribute.cpp#L407) | Scalar | build the loop chain |
