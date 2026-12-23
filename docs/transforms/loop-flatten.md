# LoopFlatten

This pass turns a two-level loop nest that only uses its counters as `i * M + j` (a "linearised" index into a flat array) into a single loop counting from 0 to `N * M`. It removes the inner loop's compare and branch. The main risk is that `N * M` overflows, which the pass handles by proving it cannot, by widening the counters, or by versioning.

| Item | Value |
|---|---|
| `opt -passes=` name | `loop-flatten` |
| Entry point | [`LoopFlattenPass::run`](../../llvm/lib/Transforms/Scalar/LoopFlatten.cpp#L973) |
| Main files | `LoopFlatten.cpp`, `Transforms/Utils/LoopVersioning.cpp` |
| Pass kind | loop nest |
| Default pipeline | Off by default. `enable-loop-flatten` adds it: [O1 function pipeline](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L434) (`enable_loop_flatten`), [O2/O3](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L609) (`enable_loop_flatten`) and [full LTO post-link](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L2227) (`enable_loop_flatten`). Option definition of [`enable-loop-flatten`](../../llvm/lib/Passes/PassesOptions.td#L54) |

## Diagram 1: High-level architecture

```mermaid
flowchart TD
  P["LoopFlattenPass::run<br/>LoopFlatten.cpp:973"] --> F["FlattenLoopPair<br/>LoopFlatten.cpp:884"]
  F --> C["CanFlattenLoopPair<br/>LoopFlatten.cpp:680"]
  F --> W["CanWidenIV<br/>LoopFlatten.cpp:817"]
  F --> O["checkOverflow<br/>LoopFlatten.cpp:624"]
  F --> D["DoFlattenLoopPair<br/>LoopFlatten.cpp:726"]
  C --> FC["findLoopComponents<br/>LoopFlatten.cpp:369"]
  C --> PH["checkPHIs<br/>LoopFlatten.cpp:449"]
  C --> OI["checkOuterLoopInsts<br/>LoopFlatten.cpp:534"]
  C --> IV["checkIVUsers<br/>LoopFlatten.cpp:600"]
  F -.-> FI["struct FlattenInfo<br/>LoopFlatten.cpp:96"]
```

Legend: solid = direct call; dashed = shared state passed around.

[`FlattenInfo`](../../llvm/lib/Transforms/Scalar/LoopFlatten.cpp#L96) collects the two induction PHIs, both trip counts, the increments and branches, and the `i*M+j` values that will be replaced. `run` tries every (parent, child) pair in the loop nest.

## Diagram 2: Execution flow

```mermaid
sequenceDiagram
  participant R as LoopFlattenPass
  participant F as FlattenLoopPair
  participant C as CanFlattenLoopPair
  participant D as DoFlattenLoopPair
  R->>F: each parent and child pair
  F->>C: structural checks
  F->>F: CanWidenIV
  alt widening worked
    F->>C: CanWidenIV re-runs the checks
    F->>D: transform
  else not widened
    F->>F: checkOverflow
    F->>F: if may overflow, versionLoop plus umul.with.overflow
    F->>D: transform
  end
```

*Widening* means rewriting a 32-bit counter as a 64-bit one so that the product of two 32-bit counts cannot overflow. It needs a legal integer type at least twice as wide. If widening succeeded but the re-check fails, the function returns `true` because the IR already changed.

## Diagram 3: Decision flow

```mermaid
flowchart TD
  A["findLoopComponents for both loops<br/>IV from 0 by 1, one latch compare, trip count"] -->|fail| X["not flattened"]
  A --> B["both trip counts invariant<br/>in the outer loop"]
  B -->|no| X
  B --> C["checkPHIs: other header PHIs form<br/>matching outer and inner pairs"]
  C -->|no| X
  C --> C2["both IVs have the same type"]
  C2 -->|no| X
  C2 --> D["checkOuterLoopInsts: speculatable,<br/>repeated cost &le; 2"]
  D -->|no| X
  D --> E["checkIVUsers: every use is i*M+j<br/>or a two step GEP"]
  E -->|no| X
  E --> F["can widen IVs"]
  F -->|yes| T["transform"]
  F -->|widened but recheck fails| W["not flattened,<br/>IV widening stays"]
  F -->|no| G["checkOverflow"]
  G -->|never| T
  G -->|always| X
  G -->|may, versioning allowed and width legal| V["version, then transform"]
  G -->|may, otherwise| X
  V --> T
```

Arrows here are control flow.

[`checkOverflow`](../../llvm/lib/Transforms/Scalar/LoopFlatten.cpp#L624) first uses known value ranges. Failing that, it looks for an `inbounds` GEP indexed by `i*M+j` that runs every iteration and is at least pointer-wide: wrapping would already be undefined behaviour there. Knobs: [`loop-flatten-assume-no-overflow`](../../llvm/lib/Transforms/Scalar/ScalarOptions.td#L254), `loop-flatten-cost-threshold`, `loop-flatten-version-loops` and `loop-flatten-widen-iv`.

## Diagram 4: Dependencies

```mermaid
flowchart LR
  P["LoopFlatten"] -.-> SE["ScalarEvolution"]
  P -.-> TTI["TargetTransformInfo"]
  P -.-> DT["DominatorTree, LoopInfo, AssumptionCache"]
  P -.-> LAI["LoopAccessInfo of the outer loop"]
  P --> W["createWideIV"]
  P --> EX["SCEVExpander"]
  P --> V["LoopVersioning::versionLoop"]
  P -.-> MS["MemorySSA updater, optional"]
```

Legend: solid = direct call; dashed = analysis input.

It preserves the standard loop analyses (and MemorySSA if present), tells the loop pass manager the inner loop is gone, and calls `SE->forgetLoop`. There is **no** memory [dependence analysis](../analysis/dependence-analysis.md): iteration order is unchanged, so none is needed. `LoopAccessInfo` is only passed to the `LoopVersioning` constructor, with an empty check list.

## Diagram 5: IR transformation

Command: `build/bin/opt -passes='loop(loop-flatten)' -S f.ll` (`target datalayout` with `n8:16:32:64`)

Input:

```llvm
outer:
  %i = phi i32 [ 0, %outer.ph ], [ %i.next, %outer.latch ]
  %mul = mul i32 %i, %N
  br label %inner
inner:
  %j = phi i32 [ 0, %outer ], [ %j.next, %inner ]
  %idx = add i32 %mul, %j
  %p = getelementptr inbounds i32, ptr %a, i32 %idx
  %v = load i32, ptr %p
  %v2 = add i32 %v, 1
  store i32 %v2, ptr %p
  %j.next = add nuw nsw i32 %j, 1
  %cj = icmp slt i32 %j.next, %N
  br i1 %cj, label %inner, label %outer.latch
outer.latch:
  %i.next = add nuw nsw i32 %i, 1
  %ci = icmp slt i32 %i.next, %N
  br i1 %ci, label %outer, label %exit.loopexit
```

Real output (loop part):

```llvm
outer.ph:
  %0 = sext i32 %N to i64
  %1 = sext i32 %N to i64
  %flatten.tripcount = mul i64 %0, %1
  br label %outer
outer:
  %indvar1 = phi i64 [ %indvar.next2, %outer.latch ], [ 0, %outer.ph ]
  %2 = trunc nuw nsw i64 %indvar1 to i32
  %mul = mul i32 %2, %N
  %flatten.trunciv = trunc i64 %indvar1 to i32
  br label %inner
inner:
  %indvar = phi i64 [ 0, %outer ]
  %p = getelementptr inbounds i32, ptr %a, i32 %flatten.trunciv
  %v = load i32, ptr %p, align 4
  %v2 = add i32 %v, 1
  store i32 %v2, ptr %p, align 4
  br label %outer.latch
outer.latch:
  %indvar.next2 = add nuw nsw i64 %indvar1, 1
  %ci = icmp slt i64 %indvar.next2, %flatten.tripcount
  br i1 %ci, label %outer, label %exit.loopexit
```

(Now-dead instructions in `inner` trimmed.) With `n8:16:32` there is no wider type, and the same input is instead versioned: the output gains `outer.lver.check` calling `llvm.umul.with.overflow.i32` and keeps the original nest as `*.lver.orig`.

```mermaid
flowchart LR
  A["outer i, inner j<br/>access a[i*N+j]"] --> B["one loop k &lt; N*N<br/>access a[k]"]
```

The old inner "loop" is now a straight line: its back edge was deleted and `LoopInfo` no longer records it.

## Relevance to predictive commoning

Mostly indirect. Predictive commoning works on innermost loops; after flattening, row boundaries disappear, so reuse distances such as `a[k-1]` become valid across what used to be outer iterations. It is off by default, so do not rely on it. The IV matching in `matchLinearIVUser` is a simple contrast to using [ScalarEvolution](../analysis/scalar-evolution.md), which you should prefer for address distances.

## Key source locations

| Function | Location | Role |
|---|---|---|
| [`FlattenLoopPair`](../../llvm/lib/Transforms/Scalar/LoopFlatten.cpp#L884) | Scalar | driver for one pair |
| [`findLoopComponents`](../../llvm/lib/Transforms/Scalar/LoopFlatten.cpp#L369) | Scalar | IV, trip count, latch |
| [`checkPHIs`](../../llvm/lib/Transforms/Scalar/LoopFlatten.cpp#L449) | Scalar | loop-carried PHI pairs |
| [`matchLinearIVUser`](../../llvm/lib/Transforms/Scalar/LoopFlatten.cpp#L182) | Scalar | recognise i*M+j |
| [`checkOverflow`](../../llvm/lib/Transforms/Scalar/LoopFlatten.cpp#L624) | Scalar | is N*M safe |
| [`CanWidenIV`](../../llvm/lib/Transforms/Scalar/LoopFlatten.cpp#L817) | Scalar | widen counters |
| [`DoFlattenLoopPair`](../../llvm/lib/Transforms/Scalar/LoopFlatten.cpp#L726) | Scalar | rewrite the IR |
