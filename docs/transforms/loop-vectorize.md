# LoopVectorize

LoopVectorize (LV) rewrites an innermost loop so that one iteration of the new loop does the work of `VF * IC` old iterations. **VF** (vectorization factor) is the number of lanes per vector; **IC** (interleave count, also called UF) is how many copies of the vector body are placed side by side. It works in three stages: *legality* (is it correct?), *planning* (build candidate **VPlans** and price them), and *execution* (turn the winning VPlan into IR). A VPlan is a small separate IR made of "recipes", each describing how to emit one widened operation.

| | |
|---|---|
| `opt -passes=` name | `loop-vectorize` |
| Entry point | [`LoopVectorizePass::run`](../../llvm/lib/Transforms/Vectorize/LoopVectorize.cpp#L8004) |
| Main files | [LoopVectorize.cpp](../../llvm/lib/Transforms/Vectorize/LoopVectorize.cpp), [LoopVectorizationLegality.cpp](../../llvm/lib/Transforms/Vectorize/LoopVectorizationLegality.cpp), [LoopVectorizationPlanner.cpp](../../llvm/lib/Transforms/Vectorize/LoopVectorizationPlanner.cpp), [VPlanConstruction.cpp](../../llvm/lib/Transforms/Vectorize/VPlanConstruction.cpp), [VPlanTransforms.cpp](../../llvm/lib/Transforms/Vectorize/VPlanTransforms.cpp), [VPlanRecipes.cpp](../../llvm/lib/Transforms/Vectorize/VPlanRecipes.cpp), [VPlan.cpp](../../llvm/lib/Transforms/Vectorize/VPlan.cpp) |
| Pass kind | Function pass (walks the loops itself) |
| Default pipeline | First pass of [`addVectorPasses`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L1252), added as [`LoopVectorizePass`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L1255). It runs late, long after GVN, and just before [LoopLoadElimination](loop-load-elimination.md) |

> **Answer up front for predictive commoning:** a loop containing the "value from the previous iteration" PHI **still vectorizes**, through the *fixed-order recurrence* path, if the load that feeds the PHI comes before every use of the PHI that cannot be moved. Get that order wrong and vectorization is lost. See [Diagram 3d](#diagram-3d-fixed-order-recurrences-the-phi-you-will-create) and the [test table](#tested-do-loops-with-these-phis-still-vectorize).

## Diagram 1: High-level architecture

```mermaid
flowchart TD
  P["LoopVectorizePass::processLoop<br/>LoopVectorize.cpp:7397"]
  L["LoopVectorizationLegality<br/>LoopVectorizationLegality.cpp:2025 canVectorize"]
  C["LoopVectorizationCostModel<br/>LoopVectorize.cpp:346"]
  F["VFSelectionContext<br/>LoopVectorizationPlanner.h:677"]
  PL["LoopVectorizationPlanner<br/>LoopVectorizationPlanner.h:890"]
  T["VPlanTransforms<br/>VPlanTransforms.h:40"]
  V["VPlan<br/>VPlan.h:4929"]
  R["VPRecipeBase<br/>VPlan.h:372"]
  G["GeneratedRTChecks<br/>LoopVectorize.cpp:1096"]
  S["VPTransformState<br/>VPlanHelpers.h:104"]
  P --> L
  P --> PL
  P --> G
  PL --> T
  PL -.->|"queries"| C
  PL -.->|"queries"| F
  L -.->|"PHI classes, safe distances"| PL
  T -.->|"creates and rewrites"| V
  V -.->|"contains"| R
  R -.->|"execute writes IR through"| S
```
*Solid: direct call or construction. Dashed: data or ownership relationship.*

Think of `processLoop` as the manager. Legality answers yes/no questions about the *original* IR. The planner clones a base VPlan for each range of VFs, and asks the cost model to price it. `GeneratedRTChecks` builds the "do these arrays overlap?" checks early, so that their cost can be measured, and throws them away if they are not worth it. Nothing in the original loop changes until a VPlan is executed.

## Diagram 2: Execution flow

### Diagram 2a: From the pass entry to a decision

```mermaid
flowchart TD
  A["LoopVectorizePass::run<br/>LoopVectorize.cpp:8004"] --> B["runImpl<br/>LoopVectorize.cpp:7936"]
  B --> B1["simplifyLoop<br/>LoopVectorize.cpp:7959"]
  B --> B2["collectSupportedLoops<br/>LoopVectorize.cpp:7969"]
  B --> B3["formLCSSARecursively<br/>LoopVectorize.cpp:7979"]
  B --> C["processLoop<br/>LoopVectorize.cpp:7981"]
  C --> D["LVL.canVectorize<br/>LoopVectorize.cpp:7452"]
  C --> E["LVP.plan<br/>LoopVectorize.cpp:7611"]
  C --> F["LVP.computeBestVF<br/>LoopVectorize.cpp:7612"]
  C --> G["selectInterleaveCount<br/>LoopVectorize.cpp:7631"]
  C --> H["Checks.create<br/>LoopVectorize.cpp:7637"]
  C --> I["isOutsideLoopWorkProfitable<br/>LoopVectorize.cpp:7663"]
  C --> J["LVP.executePlan<br/>LoopVectorize.cpp:7924"]
```
*All arrows are direct calls; siblings run top to bottom in the order D, E, F, G, H, I, J.*

`runImpl` first puts every loop into *simplified form* (one preheader, one latch) and *LCSSA form* (values used after the loop pass through a PHI in the exit block); see [loop-simplify-lcssa](loop-simplify-lcssa.md). This happens even for loops that end up not vectorized. Then each supported loop goes through legality, planning, costing and execution in a straight line. After any change the cached [LoopAccessInfo](../analysis/loop-access-analysis.md) is cleared ([`LAIs->clear`](../../llvm/lib/Transforms/Vectorize/LoopVectorize.cpp#L7984)).

### Diagram 2b: Planning

```mermaid
flowchart TD
  P["LoopVectorizationPlanner::plan<br/>LoopVectorize.cpp:4961"] --> M["computeMaxVF<br/>LoopVectorize.cpp:4965"]
  P --> V1["tryToBuildVPlan1<br/>LoopVectorize.cpp:6128"]
  P --> W["collectNonVectorizedAndSetWideningDecisions<br/>LoopVectorize.cpp:5065"]
  P --> B["buildVPlans<br/>LoopVectorize.cpp:6231"]
  V1 --> V0["buildVPlan0<br/>VPlanConstruction.cpp:608"]
  V1 --> H["createHeaderPhiRecipes<br/>VPlanConstruction.cpp:921"]
  V1 --> RG["createLoopRegions<br/>VPlanConstruction.cpp:1346"]
  V1 --> MK["introduceMasksAndLinearize<br/>VPlanPredicator.cpp:469"]
  B --> TB["tryToBuildVPlan<br/>LoopVectorize.cpp:6276"]
  B --> O["VPlanTransforms::optimize<br/>VPlanTransforms.cpp:2834"]
  TB --> MO["makeMemOpWideningDecisions<br/>VPlanTransforms.cpp:6040"]
  TB --> IG["createInterleaveGroups<br/>VPlanTransforms.cpp:3025"]
  TB --> AF["adjustFirstOrderRecurrenceMiddleUsers<br/>VPlanTransforms.cpp:4885"]
```
*All arrows are direct calls (most go through the `RUN_VPLAN_PASS` wrapper macro).*

One scalar-looking plan ("VPlan1") is built once from the original IR. It is then duplicated per VF range, and each copy is specialised: loads become wide loads, interleave groups or gathers; arithmetic becomes widen recipes. A single plan can cover several VFs, as long as every decision is the same for all of them. When a decision changes, the range is cut (`getDecisionAndClampRange`) and another plan starts.

### Diagram 2c: VPlan execution

```mermaid
flowchart TD
  X["executePlan<br/>LoopVectorize.cpp:5510"] --> U["unrollByUF<br/>VPlanUnroll.cpp:533"]
  X --> RV["replicateByVF<br/>LoopVectorize.cpp:5537"]
  X --> CC["convertToConcreteRecipes<br/>VPlanLowering.cpp:575"]
  X --> DR["dissolveLoopRegions<br/>VPlanLowering.cpp:510"]
  X --> ES["expandSCEVs<br/>VPlanLowering.cpp:1116"]
  X --> SB["SplitBlock creates scalar.ph<br/>LoopVectorize.cpp:5642"]
  X --> E["VPlan::execute<br/>VPlan.cpp:889"]
  X --> MD["updateLoopMetadataAndProfileInfo<br/>VPlan.cpp:1671"]
  E --> BB["VPBasicBlock::execute<br/>VPlan.cpp:424"]
  E --> FX["fixupHeaderPhis<br/>VPlan.cpp:281"]
  BB --> ER["executeRecipes<br/>VPlan.cpp:465"]
  ER -.->|"virtual execute"| VI["VPInstruction::execute<br/>VPlanRecipes.cpp:1758"]
  ER -.->|"virtual execute"| WL["VPWidenLoadRecipe::execute<br/>VPlanRecipes.cpp:4610"]
  ER -.->|"virtual execute"| FO["VPFirstOrderRecurrencePHIRecipe::execute<br/>VPlanRecipes.cpp:5320"]
```
*Solid: direct call. Dashed: virtual dispatch to one of many recipe classes (three shown).*

Up to `VPlan::execute` everything is still a transformation of the plan. Interleaving is a plan rewrite (`unrollByUF` clones recipes), not a separate IR unroll. The vector loop is only a "region" in the plan until `dissolveLoopRegions` turns it into plain blocks. Then each block emits its recipes in order, and header PHIs get their backedge value last, because that value does not exist yet when the PHI is created.

## Diagram 3: Decision flow

### Diagram 3a: Legality

```mermaid
flowchart TD
  H{"allowVectorization by hints<br/>LoopVectorize.cpp:7431"} -->|"no"| X["Reject: loop unchanged"]
  H -->|"yes"| A{"canVectorizeLoopNestCFG<br/>LoopVectorizationLegality.cpp:2033"}
  A -->|"no"| X
  A -->|"yes"| B{"canVectorizeWithIfConvert if several blocks<br/>LoopVectorizationLegality.cpp:2067"}
  B -->|"no"| X
  B -->|"yes"| C{"canVectorizeInstrs, every PHI classified<br/>LoopVectorizationLegality.cpp:2076"}
  C -->|"no"| X
  C -->|"yes"| D{"Trip count known, or isVectorizableEarlyExitLoop<br/>LoopVectorizationLegality.cpp:2085"}
  D -->|"no"| X
  D -->|"yes"| E{"canVectorizeMemory using LoopAccessInfo<br/>LoopVectorizationLegality.cpp:2103"}
  E -->|"no"| X
  E -->|"yes"| F{"canVectorizeFPMath<br/>LoopVectorize.cpp:7575"}
  F -->|"no"| X
  F -->|"yes"| G["Legal: go to planning"]
```
*Arrows are control flow. (Outer loops take a separate path and are omitted.)*

Each diamond is a hard correctness gate. "If-convert" means turning branches into masks/selects. The memory gate delegates to [LoopAccessAnalysis](../analysis/loop-access-analysis.md), which may answer "yes, if these pointers do not overlap at run time". The FP gate matters because summing floats in a different order changes the result, unless reassociation is allowed or the target supports ordered reductions.

### Diagram 3b: How a header PHI is classified

```mermaid
flowchart TD
  P["canVectorizeInstr sees header PHI<br/>LoopVectorizationLegality.cpp:882"] --> T{"int, FP or pointer type, two incoming values"}
  T -->|"no"| X["Reject"]
  T -->|"yes"| R{"isReductionPHI<br/>LoopVectorizationLegality.cpp:918"}
  R -->|"yes"| RO["Reduction"]
  R -->|"no"| I{"isInductionPHI<br/>LoopVectorizationLegality.cpp:931"}
  I -->|"yes"| IO["Induction"]
  I -->|"no"| F{"isFixedOrderRecurrence<br/>LoopVectorizationLegality.cpp:945"}
  F -->|"yes"| FO["FixedOrderRecurrences.insert<br/>LoopVectorizationLegality.cpp:946"]
  F -->|"no"| J{"isInductionPHI again, with SCEV predicates allowed<br/>LoopVectorizationLegality.cpp:952"}
  J -->|"yes"| IO
  J -->|"no"| X
```
*Arrows are control flow. An opt-in conditional-induction check between I and F is omitted.*

The order matters: a commoning PHI is neither a sum nor a counter, so it falls through to the fixed-order test. When nothing matches, the remark is the unhelpful "value that could not be identified as reduction is used outside the loop". **That message is what you see when a commoning PHI is badly placed**, even if nothing is used outside the loop.

### Diagram 3c: Planning and cost

```mermaid
flowchart TD
  M{"computeMaxVF returns a usable VF<br/>LoopVectorize.cpp:2429"} -->|"none"| X["No plans: not vectorized"]
  M -->|"yes"| P{"tryToBuildVPlan1 succeeds<br/>LoopVectorize.cpp:4976"}
  P -->|"nullptr"| X
  P -->|"yes"| W{"willGenerateVectors for this VF<br/>LoopVectorize.cpp:5454"}
  W -->|"no"| S["Skip this VF"]
  W -->|"yes"| C["LoopVectorizationPlanner::cost of plan at VF<br/>LoopVectorize.cpp:5328"]
  C --> B{"isMoreProfitable than best so far<br/>LoopVectorizationPlanner.cpp:685"}
  B -->|"no"| S
  B -->|"yes"| N["New best VF"]
  S --> Q["computeBestVF returns best<br/>LoopVectorize.cpp:5373"]
  N --> Q
  Q --> R{"isOutsideLoopWorkProfitable: runtime checks pay off<br/>LoopVectorize.cpp:6946"}
  R -->|"no"| X
  R -->|"yes"| E["executePlan, if VF or IC is above 1"]
```
*Arrows are control flow. W, C, B repeat for every candidate VF.*

The starting "best" is the scalar loop, priced by [`expectedCost`](../../llvm/lib/Transforms/Vectorize/LoopVectorize.cpp#L5412). Vector VFs are priced by walking the VPlan and asking [TTI](../analysis/target-transform-info.md) for each recipe; the comparison is roughly cost *per lane*. A `#pragma clang loop vectorize(enable)` sets the scalar cost to infinity. Last, the fixed cost of overlap checks is weighed against the expected trip count.

### Diagram 3d: Fixed-order recurrences, the PHI you will create

A **fixed-order recurrence** (FOR) is a header PHI that holds a value computed one iteration earlier. A chain of such PHIs reaches two or more iterations back. This is exactly what predictive commoning produces: `prev = phi [a[0], preheader], [cur, latch]`.

```mermaid
flowchart TD
  A{"PHI in header, one preheader, one latch<br/>IVDescriptors.cpp:1170 isFixedOrderRecurrence"} -->|"no"| X["Not a FOR: loop rejected"]
  A -->|"yes"| B["Previous = latch value, looking through header PHI chains"]
  B --> C{"Reaches a non-PHI instruction without a cycle or a non-header PHI<br/>IVDescriptors.cpp:1200 PrevPhi"}
  C -->|"no"| X
  C -->|"yes"| D{"For each user of the PHI: dominated by Previous<br/>IVDescriptors.cpp:1226 TryToPushSinkCandidate"}
  D -->|"all are"| OK["Accepted as FOR"]
  D -->|"some are not"| E{"Can the user sink below Previous: same block, no side effects, no memory read<br/>IVDescriptors.cpp:1238 mayHaveSideEffects"}
  E -->|"no, or it is Previous itself"| X
  E -->|"yes, and so can its users"| OK
  OK --> G{"Early-exit loop with a FOR<br/>LoopVectorizationLegality.cpp:1771 RecurrencesInEarlyExitLoop"}
  G -->|"yes"| X
  G -->|"no"| V["Continue to planning"]
```
*Arrows are control flow.*

Why the ordering rule? In vector form, `prev` for lanes 1..3 comes from *this* iteration's wide load. So the wide load must be emitted before anything that uses `prev`. Pure arithmetic that sits too early can be moved down ("sunk"). A **store** cannot, so `store prev` placed *above* the load kills vectorization. If the PHI's own value feeds back into `Previous`, there is a true dependence and no order works.

### Diagram 3e: How the splice is built

```mermaid
flowchart TD
  H["createHeaderPhiRecipes<br/>VPlanConstruction.cpp:921"] --> P["new VPFirstOrderRecurrencePHIRecipe<br/>VPlanConstruction.cpp:951"]
  H --> T["tryToSinkOrHoistRecurrenceUsers<br/>VPlanConstruction.cpp:878"]
  T --> S["sinkRecurrenceUsersAfterPrevious<br/>VPlanConstruction.cpp:725"]
  T --> HO["hoistPreviousBeforeFORUsers<br/>VPlanConstruction.cpp:782"]
  T --> C["createNaryOp FirstOrderRecurrenceSplice<br/>VPlanConstruction.cpp:913"]
  C -.->|"same recipe, per unroll part"| U["Part k splices part k-1 with part k<br/>VPlanUnroll.cpp:333 FirstOrderRecurrenceSplice"]
  U -.->|"later, at execution"| G["VPInstruction::generate<br/>VPlanRecipes.cpp:926 FirstOrderRecurrenceSplice"]
  G --> SR["CreateVectorSpliceRight<br/>IRBuilder.cpp:1257"]
  P -.->|"later, at execution"| PE["Creates vector.recur.init and vector.recur<br/>VPlanRecipes.cpp:5320 VPFirstOrderRecurrencePHIRecipe"]
```
*Solid: direct call or creation. Dashed: the recipe's later life.*

A **splice** joins the last lane of the previous vector with the first `VF-1` lanes of the current one: `[p3 | c0 c1 c2]`. Every use of the PHI is replaced by the splice. The hoist attempt runs only if sinking fails. For fixed-width vectors the splice is a `shufflevector`; for scalable vectors it is `llvm.vector.splice.right`. An order-2 recurrence is a chain of two PHIs with one splice each; a TODO in the source notes that skipping unused intermediate PHIs is not optimised. If the PHI is used after the loop, `adjustFirstOrderRecurrenceMiddleUsers` extracts the second-to-last lane.

## Diagram 4: Dependencies

```mermaid
flowchart LR
  LV["LoopVectorizePass::run<br/>LoopVectorize.cpp:8004"]
  LV --> LI["LoopAnalysis"]
  LV --> SE["ScalarEvolutionAnalysis"]
  LV --> DT["DominatorTreeAnalysis"]
  LV --> TTI["TargetIRAnalysis: costs, legal ops"]
  LV --> LAA["LoopAccessAnalysis: dependences, runtime checks"]
  LV --> AA["AAManager"]
  LV --> DB["DemandedBitsAnalysis: narrower types"]
  LV --> TLI["TargetLibraryAnalysis: vector math calls"]
  LV --> AC["AssumptionAnalysis"]
  LV --> OR["OptimizationRemarkEmitterAnalysis"]
  LV -.->|"lazy, on demand"| BF["BlockFrequencyAnalysis, BranchProbabilityAnalysis"]
  LV -.->|"cached only"| PS["ProfileSummaryAnalysis"]
```
*Solid: `AM.getResult` at pass start. Dashed: requested lazily or only if already cached.*

**Preserved when IR changed:** `LoopAnalysis`, `DominatorTreeAnalysis`, `ScalarEvolutionAnalysis`, `LoopAccessAnalysis`; all CFG analyses only if no block was added. **Not preserved:** everything else, notably MemorySSA. Utilities used: `simplifyLoop`, `formLCSSARecursively`, `LoopVersioning` (for no-alias metadata only; see [loop-versioning](loop-versioning.md)), `InterleavedAccessInfo`, `RecurrenceDescriptor` / `InductionDescriptor` ([iv-descriptors](../analysis/iv-descriptors.md)). A CFG change also requests `ShouldRunExtraVectorPasses`, which enables extra clean-up passes later in the pipeline.

## Diagram 5: IR transformation

The input is `b[i] = a[i] + a[i+1]` **after** predictive commoning by hand: one load per iteration and a PHI.

```llvm
entry:
  %init = load i32, ptr %a, align 4
  br label %loop
loop:
  %i = phi i64 [ 0, %entry ], [ %i.next, %loop ]
  %prev = phi i32 [ %init, %entry ], [ %cur, %loop ]        ; a[i], from the last iteration
  %i1 = add nuw nsw i64 %i, 1
  %p1 = getelementptr inbounds i32, ptr %a, i64 %i1
  %cur = load i32, ptr %p1, align 4                         ; a[i+1]
  %s = add i32 %prev, %cur
  %q = getelementptr inbounds i32, ptr %b, i64 %i
  store i32 %s, ptr %q, align 4
  %i.next = add nuw nsw i64 %i, 1
  %c = icmp eq i64 %i.next, %n
  br i1 %c, label %exit, label %loop
```

`build/bin/opt -passes=loop-vectorize -force-vector-width=4 -force-vector-interleave=1 -S recur.ll` (real output for x86-64; the trip-count guard, the leftover scalar loop body, the exit block and metadata are trimmed; VF and IC are forced only to keep it short):

```llvm
vector.ph:                                        ; preds = %entry
  %0 = and i64 %n, 3
  %n.vec = sub i64 %n, %0
  %vector.recur.init = insertelement <4 x i32> poison, i32 %init, i32 3
  br label %vector.body

vector.body:                                      ; preds = %vector.body, %vector.ph
  %index = phi i64 [ 0, %vector.ph ], [ %index.next, %vector.body ]
  %vector.recur = phi <4 x i32> [ %vector.recur.init, %vector.ph ], [ %wide.load, %vector.body ]
  %1 = add nuw nsw i64 %index, 1
  %2 = getelementptr inbounds i32, ptr %a, i64 %1
  %wide.load = load <4 x i32>, ptr %2, align 4
  %3 = shufflevector <4 x i32> %vector.recur, <4 x i32> %wide.load, <4 x i32> <i32 3, i32 4, i32 5, i32 6>
  %4 = add <4 x i32> %3, %wide.load
  %5 = getelementptr inbounds i32, ptr %b, i64 %index
  store <4 x i32> %4, ptr %5, align 4
  %index.next = add nuw i64 %index, 4
  %6 = icmp eq i64 %index.next, %n.vec
  br i1 %6, label %middle.block, label %vector.body, !llvm.loop !0

middle.block:                                     ; preds = %vector.body
  %vector.recur.extract = extractelement <4 x i32> %wide.load, i64 3
  %cmp.n = icmp eq i64 %n, %n.vec
  br i1 %cmp.n, label %exit, label %scalar.ph

scalar.ph:                                        ; preds = %entry, %middle.block
  %bc.resume.val = phi i64 [ %n.vec, %middle.block ], [ 0, %entry ]
  %scalar.recur.init = phi i32 [ %vector.recur.extract, %middle.block ], [ %init, %entry ]
  br label %loop
```

```mermaid
flowchart LR
  A["Scalar PHI prev"] --> B["vector.recur: previous wide load"]
  L["Scalar load cur"] --> W["wide.load: 4 lanes"]
  B --> S["Splice: last lane of vector.recur, first 3 lanes of wide.load"]
  W --> S
  S --> P["Vector add"]
  W --> P
  W --> X["middle.block extracts last lane for the leftover scalar loop"]
```
*Arrows show data flow and replacement, not calls.*

Only the last lane of `vector.recur.init` matters; the rest is `poison` (never read). The mask `<3,4,5,6>` picks lane 3 of the old vector and lanes 0-2 of the new one. The original scalar loop stays behind for the last `n % 4` iterations, and its PHI is restarted from the last vector lane.

### Tested: do loops with these PHIs still vectorize?

Run with `build/bin/opt -passes=loop-vectorize -pass-remarks=loop-vectorize -pass-remarks-analysis=loop-vectorize -disable-output X.ll`, no forced VF, baseline x86-64, `noalias` pointers, `i32` elements.

| Loop | Result |
|---|---|
| `b[i]=a[i]+a[i+1]`, two loads | VF 4, IC 2; cost 7 per vector iteration |
| Same, commoned to 1 load + 1 PHI | **VF 4, IC 2**; cost 8 (one load saved, one splice added at cost 2) |
| `b[i]=a[i]+a[i+1]+a[i+2]`, three loads | VF 4, IC 2; cost 10 |
| Same, commoned to 1 load + 2 chained PHIs | **VF 4, IC 2**; cost 11 |
| PHI used by a `mul` above the load | **Vectorizes** (the `mul` is sunk) |
| PHI **stored above** the load | **Not vectorized**; same loop with the load moved above the store: VF 4, IC 2 |
| PHI fed by a load in a conditional block | **Not vectorized** (latch value is a non-header PHI) |
| Early-exit loop, original two loads | VF 4 |
| Early-exit loop, commoned | **Not vectorized** ("Cannot vectorize early exit loop with fixed-order recurrences") |
| Value carried from a *store* that depends on the PHI | Not vectorized; the uncommoned form was already rejected as "Backward loop carried data dependence" |

Other configurations tried on the commoned loops: `-mcpu=haswell` picks VF 8 and `-mcpu=znver4` VF 16, both before and after commoning; AArch64 `+sve` picks fixed VF 4; RISC-V `+v` picks `vscale x 4` with `llvm.experimental.vp.splice`; `-tail-folding-policy=must-fold-tail` also works. One loss: with `-mcpu=znver4` the two-load loop gets a vectorized epilogue (`vec.epilog.*` blocks) and the commoned one does not, because of [`hasUnsupportedHeaderPhiRecipe`](../../llvm/lib/Transforms/Vectorize/LoopVectorizationPlanner.cpp#L843).

## Relevance to predictive commoning

- **Before LV, commoning is not a clear win.** In vector code it trades a wide load for a splice. By LV's own cost model (commoned vs original, at the chosen VF): baseline x86-64 8 vs 7 and 11 vs 10 (worse); `haswell` 8 vs 7 and 11 vs 10 (worse); `znver4` 7 vs 7 and 9 vs 10 (equal, better). These are model costs, not measured run times. Placing the pass after LV avoids disturbing it, and lets you target the loops that stayed scalar.
- **If it runs before LV, hoist the surviving load above all uses of the PHI**, or at least above every store and memory read that uses it. Avoid commoning loads that are not executed on every iteration, and avoid early-exit loops.
- **This already happens today.** GVN's load PRE does distance-1 commoning before LV ([gvn](gvn.md)). For `b[i]=a[i]*3; d[i]=a[i+1]^5`, `-passes=loop-vectorize` vectorizes at VF 4, but `-passes=gvn,loop-vectorize` and `-passes='default<O3>'` do **not**: GVN leaves the store of the PHI's product above the load. Adding `-enable-load-pre=false` to the O3 run restores VF 4. It is a ready-made motivating test case.
- **Reuse** `RecurrenceDescriptor::isFixedOrderRecurrence` as a check that your output is still vectorizable.
- Vectorized loops, and the scalar leftover loop, carry `llvm.loop.isvectorized` metadata. A pass running after LV should skip or down-rank the leftover loop, since it runs few iterations.

## Key source locations

| Function | Role |
|---|---|
| [`LoopVectorizePass::runImpl`](../../llvm/lib/Transforms/Vectorize/LoopVectorize.cpp#L7936) | Canonicalises loops and runs the worklist |
| [`LoopVectorizePass::processLoop`](../../llvm/lib/Transforms/Vectorize/LoopVectorize.cpp#L7397) | Whole per-loop decision sequence |
| [`LoopVectorizationLegality::canVectorize`](../../llvm/lib/Transforms/Vectorize/LoopVectorizationLegality.cpp#L2025) | Top-level legality |
| [`LoopVectorizationLegality::canVectorizeInstr`](../../llvm/lib/Transforms/Vectorize/LoopVectorizationLegality.cpp#L882) | Per-instruction checks and PHI classification |
| [`LoopVectorizationLegality::canVectorizeMemory`](../../llvm/lib/Transforms/Vectorize/LoopVectorizationLegality.cpp#L1230) | Dependence result from LoopAccessInfo |
| [`RecurrenceDescriptor::isFixedOrderRecurrence`](../../llvm/lib/Analysis/IVDescriptors.cpp#L1170) | FOR recognition and the ordering rule |
| [`LoopVectorizationPlanner::plan`](../../llvm/lib/Transforms/Vectorize/LoopVectorize.cpp#L4961) | Chooses candidate VFs, builds plans |
| [`LoopVectorizationPlanner::tryToBuildVPlan1`](../../llvm/lib/Transforms/Vectorize/LoopVectorize.cpp#L6128) | Shared base plan |
| [`LoopVectorizationPlanner::computeBestVF`](../../llvm/lib/Transforms/Vectorize/LoopVectorize.cpp#L5373) | Cost comparison |
| [`LoopVectorizationCostModel::computeMaxVF`](../../llvm/lib/Transforms/Vectorize/LoopVectorize.cpp#L2429) | Upper bound on VF, tail-folding choice |
| [`tryToSinkOrHoistRecurrenceUsers`](../../llvm/lib/Transforms/Vectorize/VPlanConstruction.cpp#L878) | Moves recipes, creates splices |
| [`FirstOrderRecurrenceSplice`](../../llvm/lib/Transforms/Vectorize/VPlanRecipes.cpp#L1586) | Splice cost (`SK_Splice` shuffle) |
| [`adjustFirstOrderRecurrenceMiddleUsers`](../../llvm/lib/Transforms/Vectorize/VPlanTransforms.cpp#L4885) | Values used after the loop |
| [`LoopVectorizationPlanner::executePlan`](../../llvm/lib/Transforms/Vectorize/LoopVectorize.cpp#L5510) | Lowers and executes the chosen plan |
| [`VPlan::execute`](../../llvm/lib/Transforms/Vectorize/VPlan.cpp#L889) | Emits IR block by block |
