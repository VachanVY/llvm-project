# LoopFuse

Loop fusion merges two adjacent loops with the same iteration count into one, so that data touched by both is loaded while still in registers or cache. LLVM only does it when legal (no dependence gets reversed) and when at least one value is reused between the two bodies.

| Item | Value |
|---|---|
| `opt -passes=` name | `loop-fusion` |
| Entry point | [`LoopFusePass::run`](../../llvm/lib/Transforms/Scalar/LoopFuse.cpp#L2055) |
| Main files | `LoopFuse.cpp` |
| Pass kind | function |
| Default pipeline | Off by default. Added when [`PTO.LoopFusion`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L1543) is set: the tuning option [`LoopFusion`](../../llvm/include/llvm/Passes/PassBuilder.h#L72) defaults to false; set by `opt` flag [`enable-loopfusion`](../../llvm/tools/opt/NewPMDriver.cpp#L70) or clang `-fexperimental-loop-fusion` ([`FuseLoops`](../../clang/lib/Frontend/CompilerInvocation.cpp#L2003)) |

## Diagram 1: High-level architecture

```mermaid
flowchart TD
  P["LoopFusePass::run<br/>LoopFuse.cpp:2055"] --> F["LoopFuser::fuseLoops<br/>LoopFuse.cpp:577"]
  F --> T["LoopDepthTree<br/>LoopFuse.cpp:492"]
  F --> C["collectFusionCandidates<br/>LoopFuse.cpp:639"]
  C --> FC["FusionCandidate<br/>LoopFuse.cpp:122"]
  F --> U["fuseCandidates<br/>LoopFuse.cpp:815"]
  U --> D["dependencesAllowFusion<br/>LoopFuse.cpp:1383"]
  U --> X["performFusion<br/>LoopFuse.cpp:1730"]
  X --> G["fuseGuardedLoops<br/>LoopFuse.cpp:1895"]
```

Loops are processed level by level (outermost first). A *candidate list* is a chain of loops where each one's exit leads straight into the next. A *guard* is the `if (n > 0)` branch that skips a rotated loop.

## Diagram 2: Execution flow

```mermaid
sequenceDiagram
  participant P as LoopFusePass
  participant F as LoopFuser
  participant DA as DependenceInfo
  P->>P: simplifyLoop and simplifyLoopGuard
  P->>F: fuseLoops
  F->>F: collectFusionCandidates
  F->>F: fuseCandidates, each adjacent pair
  F->>F: calculateTripCountDiff
  F->>DA: depends(I0, I1) via dependencesAllowFusion
  F->>F: collectMovablePreheaderInsts
  F->>F: isBeneficialFusion
  F->>F: movePreheaderInsts, peelFusionCandidate
  F->>F: performFusion
```

The fused loop goes back into the list, so a third adjacent loop can be fused into it in the same pass.

## Diagram 3a: Which loops are candidates

```mermaid
flowchart TD
  A["loop"] --> B["no address-taken block, may-throw,<br/>volatile or atomic instruction"]
  B -->|fail| X["not a candidate"]
  B --> C["loop-invariant trip count,<br/>simplify form, rotated"]
  C -->|fail| X
  C --> D["strictly adjacent to a list tail"]
  D -->|no| N["starts a new list"]
  D -->|yes| Y["joins the list"]
```

## Diagram 3b: Can this pair be fused

```mermaid
flowchart TD
  A["equal trip counts<br/>or first loop peelable"] -->|no| X["not fused"]
  A --> B["both unguarded, or identical guards"]
  B -->|no| X
  B --> G["if guarded, exit and guard block<br/>code is safe to move"]
  G -->|no| X
  G --> C["second loop uses no SSA value<br/>defined in the first"]
  C -->|no| X
  C --> D["every write pair and read-write pair<br/>passes the dependence test"]
  D -->|no| X
  D --> E["second preheader empty or movable"]
  E -->|no| X
  E --> F["reused values &ge; 1"]
  F -->|no| X
  F --> Y["fuse"]
```

Arrows in 3a and 3b are control flow. Checks are in [`isEligibleForFusion`](../../llvm/lib/Transforms/Scalar/LoopFuse.cpp#L294) and [`fuseCandidates`](../../llvm/lib/Transforms/Scalar/LoopFuse.cpp#L815).

The key dependence rule ([`dependencesAllowFusion`](../../llvm/lib/Transforms/Scalar/LoopFuse.cpp#L1272)): a *direction* says whether the second access happens in an earlier, equal or later iteration than the first. Fusion is refused when `DependenceAnalysis` cannot exclude the `GT` direction at the fused level, i.e. when the second loop might need something the first loop would not yet have produced. Exceptions accepted earlier: two stores of the same value, or an enclosing level whose direction excludes `=`. For a loop-invariant (scalar) flow or anti dependence, `LT` also causes rejection. Peeling is effectively off because [`loop-fusion-peel-max-count`](../../llvm/lib/Transforms/Scalar/ScalarOptions.td#L264) defaults to 0.

## Diagram 4: Dependencies

```mermaid
flowchart LR
  P["LoopFuse"] -.-> DA["DependenceAnalysis"]
  P -.-> SE["ScalarEvolution"]
  P -.-> AA["AliasAnalysis"]
  P -.-> DT["DominatorTree and PostDominatorTree"]
  P -.-> TTI["TargetTransformInfo, AssumptionCache"]
  P --> CM["isSafeToMoveBefore"]
  P --> PL["peelLoop"]
  P --> SL["simplifyLoop"]
```

Legend: solid = direct call to a utility; dashed = analysis input.

It preserves DominatorTree, PostDominatorTree, ScalarEvolution and LoopInfo. See [dependence-analysis](../analysis/dependence-analysis.md); alias analysis is used directly only by [`hasInterveningWrite`](../../llvm/lib/Transforms/Scalar/LoopFuse.cpp#L1209) for read-read reuse.

## Diagram 5: IR transformation

Command: `build/bin/opt -passes=loop-fusion -S f.ll` (`%a`, `%b`, `%c` are `noalias`)

Input:

```llvm
l1:
  %i = phi i64 [ 0, %entry ], [ %i.next, %l1 ]
  %va = load i32, ptr %pa            ; a[i]
  store i32 %va, ptr %pb             ; b[i] = a[i]
  %i.next = add nuw nsw i64 %i, 1
  %c1 = icmp slt i64 %i.next, 100
  br i1 %c1, label %l1, label %mid
mid:
  br label %l2
l2:
  %j = phi i64 [ 0, %mid ], [ %j.next, %l2 ]
  %va2 = load i32, ptr %pa2          ; a[j]
  %m = mul i32 %va2, 3
  store i32 %m, ptr %pc              ; c[j] = a[j] * 3
  %j.next = add nuw nsw i64 %j, 1
  %c2 = icmp slt i64 %j.next, 100
  br i1 %c2, label %l2, label %exit
```

(GEPs omitted.) Real output:

```llvm
l1:                                               ; preds = %l1, %entry
  %i = phi i64 [ 0, %entry ], [ %i.next, %l1 ]
  %j = phi i64 [ 0, %entry ], [ %j.next, %l1 ]
  %pa = getelementptr inbounds i32, ptr %a, i64 %i
  %va = load i32, ptr %pa, align 4
  %pb = getelementptr inbounds i32, ptr %b, i64 %i
  store i32 %va, ptr %pb, align 4
  %i.next = add nuw nsw i64 %i, 1
  %c1 = icmp slt i64 %i.next, 100
  %pa2 = getelementptr inbounds i32, ptr %a, i64 %j
  %va2 = load i32, ptr %pa2, align 4
  %m = mul i32 %va2, 3
  %pc = getelementptr inbounds i32, ptr %c, i64 %j
  store i32 %m, ptr %pc, align 4
  %j.next = add nuw nsw i64 %j, 1
  %c2 = icmp slt i64 %j.next, 100
  br i1 %c2, label %l1, label %exit
```

```mermaid
flowchart LR
  A["loop 1: b = a"] --> C["one loop: b = a, c = a * 3"]
  B["loop 2: c = a * 3"] --> C
```

The pass only rewires the CFG; it does not merge the duplicate IVs or loads (later cleanup does). Two variations, checked with `-pass-remarks-missed=loop-fusion`: removing every `noalias` gives "Dependencies prevent fusion"; making loop 2 read a different `noalias` array gives "found 0 cross-loop reused values; configured minimum is 1".

## Relevance to predictive commoning

Fusion creates the loops in which commoning can find reuse across formerly separate bodies, but it is off by default. Worth borrowing: [`getAffineLoadKey`](../../llvm/lib/Transforms/Scalar/LoopFuse.cpp#L1185) groups loads by SCEV (start, step), and `hasInterveningWrite` checks that no store clobbers them. Predictive commoning needs the same, generalised to starts that differ by a whole multiple of the step.

## Key source locations

| Function | Location | Role |
|---|---|---|
| [`collectFusionCandidates`](../../llvm/lib/Transforms/Scalar/LoopFuse.cpp#L639) | Scalar | build adjacent chains |
| [`fuseCandidates`](../../llvm/lib/Transforms/Scalar/LoopFuse.cpp#L815) | Scalar | pairwise checks and fusion |
| [`dependencesAllowFusion`](../../llvm/lib/Transforms/Scalar/LoopFuse.cpp#L1383) | Scalar | all access pairs |
| [`collectReadReadReuse`](../../llvm/lib/Transforms/Scalar/LoopFuse.cpp#L1232) | Scalar | profitability: shared loads |
| [`isStrictlyAdjacent`](../../llvm/lib/Transforms/Scalar/LoopFuse.cpp#L1439) | Scalar | adjacency |
| [`collectMovablePreheaderInsts`](../../llvm/lib/Transforms/Scalar/LoopFuse.cpp#L1132) | Scalar | hoist or sink in between code |
| [`performFusion`](../../llvm/lib/Transforms/Scalar/LoopFuse.cpp#L1730) | Scalar | rewire the CFG |
