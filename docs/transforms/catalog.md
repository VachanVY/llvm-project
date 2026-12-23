# Catalog of LLVM transform passes

Every transform pass registered in [`PassRegistry.def`](../../llvm/lib/Passes/PassRegistry.def#L1) (LLVM 24git, commit 6cf9aa55a2af), grouped by theme. A *pass* is one step the optimizer runs over a unit of IR: a module (whole file), CGSCC (a group of mutually recursive functions), function or loop.

Run any entry with `build/bin/opt -passes='NAME' in.ll -S`. See [the analysis catalog](../analysis/catalog.md) for the analyses these passes consume.

## How to read the tables

- **O2/O3?** means: is the pass added by the per-module default pipeline, [`buildPerModuleDefaultPipeline`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L1661), with no extra flags. `flag off` names the option that would enable it (defaults in [`PassesOptions.td`](../../llvm/lib/Passes/PassesOptions.td)). Front ends and targets can change tuning options or add passes through callbacks, so this column describes plain `opt`.
- **Tag** marks `codegen` (runs in the backend pipeline), `target` (only some targets add it) and `instrumentation/sanitizer`.
- Pipeline entry points: [`buildFunctionSimplificationPipeline`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L509), [`buildModuleSimplificationPipeline`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L1002), [`buildModuleOptimizationPipeline`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L1420), [`addVectorPasses`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L1252).

## Where the loop passes sit

```mermaid
flowchart TD
  A["buildPerModuleDefaultPipeline<br/>PassBuilderPipelines.cpp:1661"] --> B["buildModuleSimplificationPipeline<br/>PassBuilderPipelines.cpp:1002"]
  A --> C["buildModuleOptimizationPipeline<br/>PassBuilderPipelines.cpp:1420"]
  B --> D["buildInlinerPipeline<br/>PassBuilderPipelines.cpp:848"]
  D --> E["buildFunctionSimplificationPipeline<br/>PassBuilderPipelines.cpp:509"]
  E --> F["LPM1 and LPM2 loop passes<br/>LICMPass PassBuilderPipelines.cpp:599"]
  C --> G["LoopRotatePass to LoopDistributePass<br/>PassBuilderPipelines.cpp:1526"]
  C --> H["addVectorPasses<br/>PassBuilderPipelines.cpp:1252"]
  H --> I["LoopLoadEliminationPass<br/>PassBuilderPipelines.cpp:1301"]
```

Solid arrows are direct calls or pass additions in the source. The graph shows the O2/O3 path only. The inliner pipeline runs the function simplification pipeline over call-graph groups, so the loop passes there see code after inlining. `LoopLoadEliminationPass` runs late, right after the vectorizer, which makes that neighbourhood the natural place to experiment with predictive commoning.

## Loop passes (the area predictive commoning belongs to)

| Pass name | Class | Kind | Implementation | What it does | O2/O3? | Tag | Deep doc |
|---|---|---|---|---|---|---|---|
| `loop-simplify` | `LoopSimplifyPass` | function | [`LoopSimplifyPass::run`](../../llvm/lib/Transforms/Utils/LoopSimplify.cpp#L845) | canonicalizes loops (preheader, single backedge, dedicated exits). Run automatically by the function-to-loop adaptor | yes |  | [loop-simplify-lcssa](loop-simplify-lcssa.md) |
| `lcssa` | `LCSSAPass` | function | [`LCSSAPass::run`](../../llvm/lib/Transforms/Utils/LCSSA.cpp#L557) | inserts exit PHIs for loop-defined values used outside (Loop-Closed SSA). Run by the adaptor too | yes |  | [loop-simplify-lcssa](loop-simplify-lcssa.md) |
| `loop-rotate` | `LoopRotatePass` | loop (params) | [`LoopRotatePass::run`](../../llvm/lib/Transforms/Scalar/LoopRotation.cpp#L57) | turns a while-loop into a guarded do-while | yes |  | [loop-rotate](loop-rotate.md) |
| `licm` | `LICMPass` | loop (params) | [`LICMPass::run`](../../llvm/lib/Transforms/Scalar/LICM.cpp#L255) | hoists or sinks loop-invariant code and promotes memory to registers | yes |  | [licm](licm.md) |
| `lnicm` | `LNICMPass` | loop (params) | [`LNICMPass::run`](../../llvm/lib/Transforms/Scalar/LICM.cpp#L291) | LICM applied to a whole loop nest | no |  | [licm](licm.md) |
| `loop-instsimplify` | `LoopInstSimplifyPass` | loop | [`LoopInstSimplifyPass::run`](../../llvm/lib/Transforms/Scalar/LoopInstSimplify.cpp#L170) | simplifies instructions inside a loop without creating new ones | yes |  | [minor-loop-passes](minor-loop-passes.md) |
| `loop-simplifycfg` | `LoopSimplifyCFGPass` | loop | [`LoopSimplifyCFGPass::run`](../../llvm/lib/Transforms/Scalar/LoopSimplifyCFG.cpp#L747) | removes dead blocks and constant branches inside a loop | yes |  | [minor-loop-passes](minor-loop-passes.md) |
| `simple-loop-unswitch` | `SimpleLoopUnswitchPass` | loop (params) | [`SimpleLoopUnswitchPass::run`](../../llvm/lib/Transforms/Scalar/SimpleLoopUnswitch.cpp#L3459) | moves invariant conditions out of the loop by cloning it | yes |  | [simple-loop-unswitch](simple-loop-unswitch.md) |
| `indvars` | `IndVarSimplifyPass` | loop | [`IndVarSimplifyPass::run`](../../llvm/lib/Transforms/Scalar/IndVarSimplify.cpp#L2190) | canonicalizes induction variables and exit conditions | yes |  | [indvars](indvars.md) |
| `loop-idiom` | `LoopIdiomRecognizePass` | loop | [`LoopIdiomRecognizePass::run`](../../llvm/lib/Transforms/Scalar/LoopIdiomRecognize.cpp#L237) | turns loops into memset/memcpy and other intrinsics | yes |  | [loop-idiom](loop-idiom.md) |
| `loop-deletion` | `LoopDeletionPass` | loop | [`LoopDeletionPass::run`](../../llvm/lib/Transforms/Scalar/LoopDeletion.cpp#L485) | removes loops with no observable effect | yes |  | [loop-deletion](loop-deletion.md) |
| `loop-unroll-full` | `LoopFullUnrollPass` | loop (params) | [`LoopFullUnrollPass::run`](../../llvm/lib/Transforms/Scalar/LoopUnrollPass.cpp#L1546) | fully unrolls small constant-trip-count loops | yes |  | [loop-unroll](loop-unroll.md) |
| `loop-unroll` | `LoopUnrollPass` | function (params) | [`LoopUnrollPass::run`](../../llvm/lib/Transforms/Scalar/LoopUnrollPass.cpp#L1649) | partial, runtime and remainder unrolling | yes |  | [loop-unroll](loop-unroll.md) |
| `loop-unroll-and-jam` | `LoopUnrollAndJamPass` | loop nest | [`LoopUnrollAndJamPass::run`](../../llvm/lib/Transforms/Scalar/LoopUnrollAndJamPass.cpp#L425) | unrolls an outer loop and fuses the inner copies | flag off (-enable-unroll-and-jam) |  | [loop-unroll-and-jam](loop-unroll-and-jam.md) |
| `loop-flatten` | `LoopFlattenPass` | loop nest | [`LoopFlattenPass::run`](../../llvm/lib/Transforms/Scalar/LoopFlatten.cpp#L973) | collapses a two-level nest into one loop | flag off (-enable-loop-flatten) |  | [loop-flatten](loop-flatten.md) |
| `loop-interchange` | `LoopInterchangePass` | loop nest | [`LoopInterchangePass::run`](../../llvm/lib/Transforms/Scalar/LoopInterchange.cpp#L2755) | swaps loops of a nest for better locality (PTO.LoopInterchange defaults to true) | yes |  | [loop-interchange](loop-interchange.md) |
| `loop-fusion` | `LoopFusePass` | function | [`LoopFusePass::run`](../../llvm/lib/Transforms/Scalar/LoopFuse.cpp#L2055) | merges adjacent loops (PTO.LoopFusion defaults to false) | no (PTO.LoopFusion false) |  | [loop-fusion](loop-fusion.md) |
| `loop-distribute` | `LoopDistributePass` | function | [`LoopDistributePass::run`](../../llvm/lib/Transforms/Scalar/LoopDistribute.cpp#L983) | splits a loop to isolate unsafe dependences (acts on annotated loops by default) | yes |  | [loop-distribute](loop-distribute.md) |
| `loop-load-elim` | `LoopLoadEliminationPass` | function | [`LoopLoadEliminationPass::run`](../../llvm/lib/Transforms/Scalar/LoopLoadElimination.cpp#L683) | forwards a stored value to a later-iteration load through a PHI, the closest existing relative of predictive commoning | yes |  | [loop-load-elimination](loop-load-elimination.md) |
| `loop-vectorize` | `LoopVectorizePass` | function (params) | [`LoopVectorizePass::run`](../../llvm/lib/Transforms/Vectorize/LoopVectorize.cpp#L8004) | widens iterations into vector operations | yes |  | [loop-vectorize](loop-vectorize.md) |
| `loop-versioning` | `LoopVersioningPass` | function | [`LoopVersioningPass::run`](../../llvm/lib/Transforms/Utils/LoopVersioning.cpp#L339) | clones a loop behind runtime alias checks | no |  | [loop-versioning](loop-versioning.md) |
| `loop-versioning-licm` | `LoopVersioningLICMPass` | loop | [`LoopVersioningLICMPass::run`](../../llvm/lib/Transforms/Scalar/LoopVersioningLICM.cpp#L538) | versions a loop so that LICM can fire | flag off (-enable-loop-versioning-licm) |  | [loop-versioning-licm](loop-versioning-licm.md) |
| `loop-sink` | `LoopSinkPass` | function | [`LoopSinkPass::run`](../../llvm/lib/Transforms/Scalar/LoopSink.cpp#L354) | moves preheader code into cold loop blocks (needs profile data) | yes |  | [loop-sink](loop-sink.md) |
| `loop-predication` | `LoopPredicationPass` | loop | [`LoopPredicationPass::run`](../../llvm/lib/Transforms/Scalar/LoopPredication.cpp#L305) | widens guards so they can be hoisted | no |  | [loop-predication](loop-predication.md) |
| `guard-widening` | `GuardWideningPass` | function, loop | [`GuardWideningPass::run`](../../llvm/lib/Transforms/Scalar/GuardWidening.cpp#L976) | merges guard conditions into an earlier guard | no |  | [minor-loop-passes](minor-loop-passes.md) |
| `irce` | `IRCEPass` | function | [`IRCEPass::run`](../../llvm/lib/Transforms/Scalar/InductiveRangeCheckElimination.cpp#L863) | splits the iteration space to remove range checks | no |  | [minor-loop-passes](minor-loop-passes.md) |
| `loop-bound-split` | `LoopBoundSplitPass` | loop | [`LoopBoundSplitPass::run`](../../llvm/lib/Transforms/Scalar/LoopBoundSplit.cpp#L478) | splits a loop whose body branch depends on the induction variable | no |  | [minor-loop-passes](minor-loop-passes.md) |
| `canon-freeze` | `CanonicalizeFreezeInLoopsPass` | loop | [`CanonicalizeFreezeInLoopsPass::run`](../../llvm/lib/Transforms/Utils/CanonicalizeFreezeInLoops.cpp#L241) | moves freeze instructions off induction variables | codegen pipeline | codegen | [minor-loop-passes](minor-loop-passes.md) |
| `loop-reduce` | `LoopStrengthReducePass` | loop | [`LoopStrengthReducePass::run`](../../llvm/lib/Transforms/Scalar/LoopStrengthReduce.cpp#L7331) | Loop Strength Reduction: rewrites addressing around cheaper induction variables | codegen pipeline | codegen | [loop-strength-reduce](loop-strength-reduce.md) |
| `loop-term-fold` | `LoopTermFoldPass` | loop | [`LoopTermFoldPass::run`](../../llvm/lib/Transforms/Scalar/LoopTermFold.cpp#L382) | replaces the exit test so a primary induction variable can die | codegen pipeline | codegen | [minor-loop-passes](minor-loop-passes.md) |
| `loop-data-prefetch` | `LoopDataPrefetchPass` | function | [`LoopDataPrefetchPass::run`](../../llvm/lib/Transforms/Scalar/LoopDataPrefetch.cpp#L152) | inserts prefetch intrinsics (targets add it in codegen) | no (target adds it) | target | [minor-loop-passes](minor-loop-passes.md) |
| `loop-idiom-vectorize` | `LoopIdiomVectorizePass` | loop | [`LoopIdiomVectorizePass::run`](../../llvm/lib/Transforms/Vectorize/LoopIdiomVectorize.cpp#L156) | turns byte-compare and find-first loops into vector code (AArch64, RISC-V) | no (target adds it) | target | [minor-loop-passes](minor-loop-passes.md) |

## Memory and redundancy elimination

| Pass name | Class | Kind | Implementation | What it does | O2/O3? | Tag | Deep doc |
|---|---|---|---|---|---|---|---|
| `sroa` | `SROAPass` | function (params) | [`SROAPass::run`](../../llvm/lib/Transforms/Scalar/SROA.cpp#L6642) | splits aggregates and promotes allocas to SSA values | yes |  | [sroa-mem2reg](sroa-mem2reg.md) |
| `logical-sroa` | `LogicalSROAPass` | function | [`LogicalSROAPass::run`](../../llvm/lib/Transforms/Scalar/LogicalSROA.cpp#L283) | SROA variant for logical-pointer IR | no |  |  |
| `mem2reg` | `PromotePass` | function | [`PromotePass::run`](../../llvm/lib/Transforms/Utils/Mem2Reg.cpp#L63) | promotes allocas to SSA registers | yes |  | [sroa-mem2reg](sroa-mem2reg.md) |
| `early-cse` | `EarlyCSEPass` | function (params) | [`EarlyCSEPass::run`](../../llvm/lib/Transforms/Scalar/EarlyCSE.cpp#L1739) | fast dominator-tree CSE, optionally using MemorySSA | yes |  | [early-cse](early-cse.md) |
| `gvn` | `GVNPass` | function (params) | [`GVNPass::run`](../../llvm/lib/Transforms/Scalar/GVN.cpp#L1194) | global value numbering with load elimination and PRE | yes |  | [gvn](gvn.md) |
| `newgvn` | `NewGVNPass` | function | [`NewGVNPass::run`](../../llvm/lib/Transforms/Scalar/NewGVN.cpp#L4219) | alternative value numbering algorithm | flag off (-enable-newgvn) |  | [new-gvn](new-gvn.md) |
| `gvn-hoist` | `GVNHoistPass` | function | [`GVNHoistPass::run`](../../llvm/lib/Transforms/Scalar/GVNHoist.cpp#L1171) | hoists identical expressions from sibling blocks | flag off (-enable-gvn-hoist) |  | [gvn-hoist-sink](gvn-hoist-sink.md) |
| `gvn-sink` | `GVNSinkPass` | function | [`GVNSinkPass::run`](../../llvm/lib/Transforms/Scalar/GVNSink.cpp#L841) | sinks identical instructions into a common successor | flag off (-enable-gvn-sink) |  | [gvn-hoist-sink](gvn-hoist-sink.md) |
| `dse` | `DSEPass` | function | [`DSEPass::run`](../../llvm/lib/Transforms/Scalar/DeadStoreElimination.cpp#L2815) | deletes dead stores | yes |  | [dead-store-elimination](dead-store-elimination.md) |
| `memcpyopt` | `MemCpyOptPass` | function | [`MemCpyOptPass::run`](../../llvm/lib/Transforms/Scalar/MemCpyOptimizer.cpp#L2371) | forms and simplifies memcpy/memset | yes |  | [memcpyopt](memcpyopt.md) |
| `mldst-motion` | `MergedLoadStoreMotionPass` | function (params) | [`MergedLoadStoreMotionPass::run`](../../llvm/lib/Transforms/Scalar/MergedLoadStoreMotion.cpp#L389) | merges loads/stores of the two arms of a diamond | yes |  | [merged-load-store-motion](merged-load-store-motion.md) |
| `move-auto-init` | `MoveAutoInitPass` | function | [`MoveAutoInitPass::run`](../../llvm/lib/Transforms/Utils/MoveAutoInit.cpp#L221) | moves automatic variable initialization closer to use | yes |  |  |
| `mergeicmps` | `MergeICmpsPass` | function | [`MergeICmpsPass::run`](../../llvm/lib/Transforms/Scalar/MergeICmps.cpp#L991) | merges chains of field compares into memcmp | yes |  |  |
| `expand-memcmp` | `ExpandMemCmpPass` | function | [`ExpandMemCmpPass::run`](../../llvm/lib/Transforms/Scalar/ExpandMemCmp.cpp#L1085) | expands small memcmp calls into loads and compares | yes |  |  |
| `load-store-vectorizer` | `LoadStoreVectorizerPass` | function | [`LoadStoreVectorizerPass::run`](../../llvm/lib/Transforms/Vectorize/LoadStoreVectorizer.cpp#L437) | merges adjacent scalar loads/stores into vector ones | no (target adds it) | target | [load-store-vectorizer](load-store-vectorizer.md) |
| `infer-alignment` | `InferAlignmentPass` | function | [`InferAlignmentPass::run`](../../llvm/lib/Transforms/Scalar/InferAlignment.cpp#L206) | raises load/store alignment from known bits | yes |  |  |
| `alignment-from-assumptions` | `AlignmentFromAssumptionsPass` | function | [`AlignmentFromAssumptionsPass::run`](../../llvm/lib/Transforms/Scalar/AlignmentFromAssumptions.cpp#L304) | applies alignment facts from llvm.assume | yes |  |  |

## Scalar simplification and control flow

| Pass name | Class | Kind | Implementation | What it does | O2/O3? | Tag | Deep doc |
|---|---|---|---|---|---|---|---|
| `instcombine` | `InstCombinePass` | function (params) | [`InstCombinePass::run`](../../llvm/lib/Transforms/InstCombine/InstructionCombining.cpp#L6387) | peephole canonicalization of instructions | yes |  | [instcombine](instcombine.md) |
| `instsimplify` | `InstSimplifyPass` | function | [`InstSimplifyPass::run`](../../llvm/lib/Transforms/Scalar/InstSimplifyPass.cpp#L130) | folds instructions to existing values | yes |  |  |
| `aggressive-instcombine` | `AggressiveInstCombinePass` | function | [`AggressiveInstCombinePass::run`](../../llvm/lib/Transforms/AggressiveInstCombine/AggressiveInstCombine.cpp#L2802) | costlier pattern matches (popcount, tables, truncation) | yes |  | [scalar-cleanup-passes](scalar-cleanup-passes.md) |
| `simplifycfg` | `SimplifyCFGPass` | function (params) | [`SimplifyCFGPass::run`](../../llvm/lib/Transforms/Scalar/SimplifyCFGPass.cpp#L293) | merges and removes blocks, speculates, forms selects and switches | yes |  | [simplifycfg](simplifycfg.md) |
| `reassociate` | `ReassociatePass` | function | [`ReassociatePass::run`](../../llvm/lib/Transforms/Scalar/Reassociate.cpp#L2733) | reorders associative expressions to expose CSE and constants | yes |  | [scalar-cleanup-passes](scalar-cleanup-passes.md) |
| `nary-reassociate` | `NaryReassociatePass` | function | [`NaryReassociatePass::run`](../../llvm/lib/Transforms/Scalar/NaryReassociate.cpp#L181) | reassociates to reuse an already computed subexpression | no (target adds it) | target | [scalar-cleanup-passes](scalar-cleanup-passes.md) |
| `slsr` | `StraightLineStrengthReducePass` | function | [`StraightLineStrengthReducePass::run`](../../llvm/lib/Transforms/Scalar/StraightLineStrengthReduce.cpp#L1454) | straight-line strength reduction | no (target adds it) | target | [scalar-cleanup-passes](scalar-cleanup-passes.md) |
| `separate-const-offset-from-gep` | `SeparateConstOffsetFromGEPPass` | function, function (params) | [`SeparateConstOffsetFromGEPPass::run`](../../llvm/lib/Transforms/Scalar/SeparateConstOffsetFromGEP.cpp#L1551) | splits constant offsets out of GEPs so the variable part is shared | no (target adds it) | target | [scalar-cleanup-passes](scalar-cleanup-passes.md) |
| `sccp` | `SCCPPass` | function | [`SCCPPass::run`](../../llvm/lib/Transforms/Scalar/SCCP.cpp#L128) | sparse conditional constant propagation | yes |  | [scalar-cleanup-passes](scalar-cleanup-passes.md) |
| `correlated-propagation` | `CorrelatedValuePropagationPass` | function | [`CorrelatedValuePropagationPass::run`](../../llvm/lib/Transforms/Scalar/CorrelatedValuePropagation.cpp#L1525) | uses value ranges to simplify compares and operations | yes |  | [scalar-cleanup-passes](scalar-cleanup-passes.md) |
| `jump-threading` | `JumpThreadingPass` | function | [`JumpThreadingPass::run`](../../llvm/lib/Transforms/Scalar/JumpThreading.cpp#L221) | redirects predecessors past a branch whose outcome is known | yes |  | [scalar-cleanup-passes](scalar-cleanup-passes.md) |
| `dfa-jump-threading` | `DFAJumpThreadingPass` | function | [`DFAJumpThreadingPass::run`](../../llvm/lib/Transforms/Scalar/DFAJumpThreading.cpp#L1540) | threads switch-based state machines in loops | yes |  |  |
| `constraint-elimination` | `ConstraintEliminationPass` | function | [`ConstraintEliminationPass::run`](../../llvm/lib/Transforms/Scalar/ConstraintElimination.cpp#L3134) | proves conditions from dominating linear inequalities | yes |  | [scalar-cleanup-passes](scalar-cleanup-passes.md) |
| `adce` | `ADCEPass` | function | [`ADCEPass::run`](../../llvm/lib/Transforms/Scalar/ADCE.cpp#L586) | aggressive dead code elimination (assumes dead until proven live) | yes |  | [scalar-cleanup-passes](scalar-cleanup-passes.md) |
| `bdce` | `BDCEPass` | function | [`BDCEPass::run`](../../llvm/lib/Transforms/Scalar/BDCE.cpp#L207) | removes computations of bits nobody uses | yes |  | [scalar-cleanup-passes](scalar-cleanup-passes.md) |
| `dce` | `DCEPass` | function | [`DCEPass::run`](../../llvm/lib/Transforms/Scalar/DCE.cpp#L109) | simple dead code elimination | no |  |  |
| `div-rem-pairs` | `DivRemPairsPass` | function | [`DivRemPairsPass::run`](../../llvm/lib/Transforms/Scalar/DivRemPairs.cpp#L423) | shares work between matching div and rem | yes |  | [scalar-cleanup-passes](scalar-cleanup-passes.md) |
| `tailcallelim` | `TailCallElimPass` | function | [`TailCallElimPass::run`](../../llvm/lib/Transforms/Scalar/TailRecursionElimination.cpp#L1230) | turns self tail recursion into loops and marks tail calls | yes |  | [scalar-cleanup-passes](scalar-cleanup-passes.md) |
| `consthoist` | `ConstantHoistingPass` | function | [`ConstantHoistingPass::run`](../../llvm/lib/Transforms/Scalar/ConstantHoisting.cpp#L962) | hoists expensive constants | codegen pipeline | codegen |  |
| `float2int` | `Float2IntPass` | function | [`Float2IntPass::run`](../../llvm/lib/Transforms/Scalar/Float2Int.cpp#L501) | converts float arithmetic to integer when exact | yes |  |  |
| `sink` | `SinkingPass` | function (params) | [`SinkingPass::run`](../../llvm/lib/Transforms/Scalar/Sink.cpp#L327) | moves instructions toward their users | no (target adds it) | target |  |
| `speculative-execution` | `SpeculativeExecutionPass` | function (params) | [`SpeculativeExecutionPass::run`](../../llvm/lib/Transforms/Scalar/SpeculativeExecution.cpp#L316) | hoists cheap instructions above branches (only on divergent targets in this pipeline) | yes |  |  |
| `flatten-cfg` | `FlattenCFGPass` | function | [`FlattenCFGPass::run`](../../llvm/lib/Transforms/Scalar/FlattenCFGPass.cpp#L96) | flattens if-regions | no (target adds it) | target |  |
| `structurizecfg` | `StructurizeCFGPass` | function (params) | [`StructurizeCFGPass::run`](../../llvm/lib/Transforms/Scalar/StructurizeCFG.cpp#L1302) | restructures control flow for GPU backends | no (target adds it) | target |  |
| `fix-irreducible` | `FixIrreduciblePass` | function (params) | [`FixIrreduciblePass::run`](../../llvm/lib/Transforms/Utils/FixIrreducible.cpp#L456) | converts irreducible control flow to natural loops | no (target adds it) | target |  |
| `unify-loop-exits` | `UnifyLoopExitsPass` | function (params) | [`UnifyLoopExitsPass::run`](../../llvm/lib/Transforms/Utils/UnifyLoopExits.cpp#L311) | gives each loop a single exit block | no (target adds it) | target |  |
| `break-crit-edges` | `BreakCriticalEdgesPass` | function | [`BreakCriticalEdgesPass::run`](../../llvm/lib/Transforms/Utils/BreakCriticalEdges.cpp#L85) | splits critical edges | no |  |  |
| `jump-table-to-switch` | `JumpTableToSwitchPass` | function | [`JumpTableToSwitchPass::run`](../../llvm/lib/Transforms/Scalar/JumpTableToSwitch.cpp#L201) | turns indirect calls through constant tables into switches | yes |  |  |
| `callsite-splitting` | `CallSiteSplittingPass` | function | [`CallSiteSplittingPass::run`](../../llvm/lib/Transforms/Scalar/CallSiteSplitting.cpp#L539) | splits call sites so arguments are known per path | O3 only |  |  |
| `libcalls-shrinkwrap` | `LibCallsShrinkWrapPass` | function | [`LibCallsShrinkWrapPass::run`](../../llvm/lib/Transforms/Utils/LibCallsShrinkWrap.cpp#L514) | guards libm calls that only matter for errno | yes |  |  |
| `partially-inline-libcalls` | `PartiallyInlineLibCallsPass` | function | [`PartiallyInlineLibCallsPass::run`](../../llvm/lib/Transforms/Scalar/PartiallyInlineLibCalls.cpp#L171) | inlines the fast path of libcalls such as sqrt | codegen pipeline | codegen |  |
| `lower-constant-intrinsics` | `LowerConstantIntrinsicsPass` | function | [`LowerConstantIntrinsicsPass::run`](../../llvm/lib/Transforms/Scalar/LowerConstantIntrinsics.cpp#L158) | resolves is.constant and objectsize | yes |  |  |
| `lower-expect` | `LowerExpectIntrinsicPass` | function | [`LowerExpectIntrinsicPass::run`](../../llvm/lib/Transforms/Scalar/LowerExpectIntrinsic.cpp#L390) | converts llvm.expect to branch weights | yes |  |  |
| `chr` | `ControlHeightReductionPass` | function | [`ControlHeightReductionPass::run`](../../llvm/lib/Transforms/Instrumentation/ControlHeightReduction.cpp#L2100) | control height reduction of biased branches (O3, acts with profile data) | O3 only |  |  |
| `lower-matrix-intrinsics` | `LowerMatrixIntrinsicsPass` | function (params) | [`LowerMatrixIntrinsicsPass::run`](../../llvm/lib/Transforms/Scalar/LowerMatrixIntrinsics.cpp#L2919) | lowers matrix intrinsics | flag off (-enable-matrix) |  |  |
| `scalarizer` | `ScalarizerPass` | function (params) | [`ScalarizerPass::run`](../../llvm/lib/Transforms/Scalar/Scalarizer.cpp#L1388) | splits vector operations into scalars | no |  |  |
| `reg2mem` | `RegToMemPass` | function | [`RegToMemPass::run`](../../llvm/lib/Transforms/Scalar/Reg2Mem.cpp#L95) | demotes SSA values to stack slots | no |  |  |
| `lower-switch` | `LowerSwitchPass` | function | [`LowerSwitchPass::run`](../../llvm/lib/Transforms/Utils/LowerSwitch.cpp#L603) | lowers switch to branches | no |  |  |
| `lower-invoke` | `LowerInvokePass` | function | [`LowerInvokePass::run`](../../llvm/lib/Transforms/Utils/LowerInvoke.cpp#L67) | lowers invoke to call | no |  |  |
| `lower-atomic` | `LowerAtomicPass` | function | [`LowerAtomicPass::run`](../../llvm/lib/Transforms/Scalar/LowerAtomicPass.cpp#L69) | lowers atomics to plain operations | no |  |  |
| `lower-guard-intrinsic` | `LowerGuardIntrinsicPass` | function | [`LowerGuardIntrinsicPass::run`](../../llvm/lib/Transforms/Scalar/LowerGuardIntrinsic.cpp#L56) | lowers guard intrinsics to branches | no |  |  |
| `lower-widenable-condition` | `LowerWidenableConditionPass` | function | [`LowerWidenableConditionPass::run`](../../llvm/lib/Transforms/Scalar/LowerWidenableCondition.cpp#L52) | replaces widenable conditions with true | no |  |  |
| `make-guards-explicit` | `MakeGuardsExplicitPass` | function | [`MakeGuardsExplicitPass::run`](../../llvm/lib/Transforms/Scalar/MakeGuardsExplicit.cpp#L80) | rewrites guards as explicit branches | no |  |  |
| `drop-unnecessary-assumes` | `DropUnnecessaryAssumesPass` | function (params) | [`DropUnnecessaryAssumesPass::run`](../../llvm/lib/Transforms/Scalar/DropUnnecessaryAssumes.cpp#L67) | drops assumes that no longer help | yes |  |  |
| `assume-builder` | `AssumeBuilderPass` | function | [`AssumeBuilderPass::run`](../../llvm/lib/Transforms/Utils/AssumeBundleBuilder.cpp#L302) | creates assume bundles from instructions | no |  |  |
| `add-discriminators` | `AddDiscriminatorsPass` | function | [`AddDiscriminatorsPass::run`](../../llvm/lib/Transforms/Utils/AddDiscriminators.cpp#L242) | adds debug discriminators for sample profiling | PGO debug only |  |  |
| `redundant-dbg-inst-elim` | `RedundantDbgInstEliminationPass` | function | [`RedundantDbgInstEliminationPass::run`](../../llvm/lib/Transforms/Scalar/DCE.cpp#L40) | removes redundant debug records | no |  |  |
| `declare-to-assign` | `AssignmentTrackingPass` | function | [`AssignmentTrackingPass::run`](../../llvm/lib/IR/DebugInfo.cpp#L2420) | converts debug declares to assignment tracking | no |  |  |
| `normalize` | `IRNormalizerPass` | function (params) | [`IRNormalizerPass::run`](../../llvm/lib/Transforms/Utils/IRNormalizer.cpp#L702) | renames and reorders IR for diffing | no |  |  |
| `instnamer` | `InstructionNamerPass` | function | [`InstructionNamerPass::run`](../../llvm/lib/Transforms/Utils/InstructionNamer.cpp#L53) | names anonymous values | no |  |  |
| `infer-address-spaces` | `InferAddressSpacesPass` | function (params) | [`InferAddressSpacesPass::run`](../../llvm/lib/Transforms/Scalar/InferAddressSpaces.cpp#L1795) | replaces generic address-space pointers with specific ones | no (target adds it) | target |  |

## Vectorization

| Pass name | Class | Kind | Implementation | What it does | O2/O3? | Tag | Deep doc |
|---|---|---|---|---|---|---|---|
| `slp-vectorizer` | `SLPVectorizerPass` | function | [`SLPVectorizerPass::run`](../../llvm/lib/Transforms/Vectorize/SLPVectorizer.cpp#L32542) | vectorizes isomorphic straight-line scalars (enabled at O2/O3 via PTO.SLPVectorization) | yes |  | [slp-vectorizer](slp-vectorizer.md) |
| `vector-combine` | `VectorCombinePass` | function (params) | [`VectorCombinePass::run`](../../llvm/lib/Transforms/Vectorize/VectorCombine.cpp#L7615) | cost-model driven scalar/vector rewrites | yes |  | [vector-combine](vector-combine.md) |
| `sandbox-vectorizer` | `SandboxVectorizerPass` | function | [`SandboxVectorizerPass::run`](../../llvm/lib/Transforms/Vectorize/SandboxVectorizer/SandboxVectorizer.cpp#L51) | experimental modular vectorizer | no |  |  |
| `inject-tli-mappings` | `InjectTLIMappings` | function | [`InjectTLIMappings::run`](../../llvm/lib/Transforms/Utils/InjectTLIMappings.cpp#L153) | records available vector library variants on calls | yes |  |  |
| `extra-vector-passes` | `ExtraFunctionPassManager&lt;ShouldRunExtraVectorPasses&gt;` | function | [`ExtraFunctionPassManager`](../../llvm/include/llvm/Transforms/Utils/ExtraPassManager.h#L58) | container that runs cleanups after vectorization | flag off (-extra-vectorizer-passes) |  |  |
| `extra-simple-loop-unswitch-passes` | `ExtraLoopPassManager&lt;ShouldRunExtraSimpleLoopUnswitch&gt;` | loop | [`ExtraLoopPassManager`](../../llvm/include/llvm/Transforms/Utils/ExtraPassManager.h#L80) | loop-pass container that runs only when requested by the should-run analysis | yes (runs only if requested) |  |  |

## Interprocedural (module and CGSCC)

| Pass name | Class | Kind | Implementation | What it does | O2/O3? | Tag | Deep doc |
|---|---|---|---|---|---|---|---|
| `inline` | `InlinerPass` | CGSCC (params) | [`InlinerPass::run`](../../llvm/lib/Transforms/IPO/Inliner.cpp#L111) | inlines call sites (run inside the inliner wrapper) | yes |  |  |
| `inliner-wrapper` | `ModuleInlinerWrapperPass` | module | [`ModuleInlinerWrapperPass::run`](../../llvm/lib/Transforms/IPO/Inliner.cpp#L529) | drives the CGSCC inliner pipeline | yes |  |  |
| `inliner-wrapper-no-mandatory-first` | `ModuleInlinerWrapperPass` | module | [`ModuleInlinerWrapperPass::run`](../../llvm/lib/Transforms/IPO/Inliner.cpp#L529) | wrapper without the mandatory-only first run | no |  |  |
| `inliner-ml-advisor-release` | `ModuleInlinerWrapperPass` | module | [`ModuleInlinerWrapperPass::run`](../../llvm/lib/Transforms/IPO/Inliner.cpp#L529) | wrapper using the ML inline advisor | no |  |  |
| `module-inline` | `ModuleInlinerPass` | module | [`ModuleInlinerPass::run`](../../llvm/lib/Transforms/IPO/ModuleInliner.cpp#L87) | module-wide priority-order inliner | flag off (-enable-module-inliner) |  |  |
| `always-inline` | `AlwaysInlinerPass` | module | [`AlwaysInlinerPass::run`](../../llvm/lib/Transforms/IPO/AlwaysInliner.cpp#L273) | inlines alwaysinline callees | yes |  |  |
| `partial-inliner` | `PartialInlinerPass` | module | [`PartialInlinerPass::run`](../../llvm/lib/Transforms/IPO/PartialInlining.cpp#L1386) | inlines only the early-return part of a function | flag off (-enable-partial-inlining) |  |  |
| `function-attrs` | `PostOrderFunctionAttrsPass` | CGSCC (params) | [`PostOrderFunctionAttrsPass::run`](../../llvm/lib/Transforms/IPO/FunctionAttrs.cpp#L2304) | deduces function and argument attributes bottom-up | yes |  |  |
| `rpo-function-attrs` | `ReversePostOrderFunctionAttrsPass` | module | [`ReversePostOrderFunctionAttrsPass::run`](../../llvm/lib/Transforms/IPO/FunctionAttrs.cpp#L2473) | deduces norecurse top-down | yes |  |  |
| `norecurse-lto-inference` | `NoRecurseLTOInferencePass` | module | [`NoRecurseLTOInferencePass::run`](../../llvm/lib/Transforms/IPO/FunctionAttrs.cpp#L2489) | norecurse inference during LTO | LTO only |  |  |
| `inferattrs` | `InferFunctionAttrsPass` | module | [`InferFunctionAttrsPass::run`](../../llvm/lib/Transforms/IPO/InferFunctionAttrs.cpp#L39) | adds attributes to known library functions | yes |  |  |
| `forceattrs` | `ForceFunctionAttrsPass` | module | [`ForceFunctionAttrsPass::run`](../../llvm/lib/Transforms/IPO/ForceFunctionAttrs.cpp#L91) | forces attributes given on the command line | yes |  |  |
| `pgo-force-function-attrs` | `PGOForceFunctionAttrsPass` | module | [`PGOForceFunctionAttrsPass::run`](../../llvm/lib/Transforms/Instrumentation/PGOForceFunctionAttrs.cpp#L33) | adds size/minsize to cold functions | PGO only |  |  |
| `attributor` | `AttributorPass` | module | [`AttributorPass::run`](../../llvm/lib/Transforms/IPO/Attributor.cpp#L4103) | fixpoint attribute deduction framework | flag off (-attributor-enable) |  |  |
| `attributor-light` | `AttributorLightPass` | module | [`AttributorLightPass::run`](../../llvm/lib/Transforms/IPO/Attributor.cpp#L4156) | cheaper Attributor subset | flag off (-attributor-enable) |  |  |
| `attributor-cgscc` | `AttributorCGSCCPass` | CGSCC | [`AttributorCGSCCPass::run`](../../llvm/lib/Transforms/IPO/Attributor.cpp#L4124) | Attributor on one call-graph SCC | flag off (-attributor-enable) |  |  |
| `attributor-light-cgscc` | `AttributorLightCGSCCPass` | CGSCC | [`AttributorLightCGSCCPass::run`](../../llvm/lib/Transforms/IPO/Attributor.cpp#L4182) | light Attributor on one SCC | flag off (-attributor-enable) |  |  |
| `argpromotion` | `ArgumentPromotionPass` | CGSCC | [`ArgumentPromotionPass::run`](../../llvm/lib/Transforms/IPO/ArgumentPromotion.cpp#L913) | passes pointed-to values instead of pointers | O3 only |  |  |
| `deadargelim` | `DeadArgumentEliminationPass` | module | [`DeadArgumentEliminationPass::run`](../../llvm/lib/Transforms/IPO/DeadArgumentElimination.cpp#L1103) | removes unused arguments and return values | yes |  |  |
| `globalopt` | `GlobalOptPass` | module | [`GlobalOptPass::run`](../../llvm/lib/Transforms/IPO/GlobalOpt.cpp#L2498) | optimizes global variables and constructors | yes |  |  |
| `globaldce` | `GlobalDCEPass` | module (params) | [`GlobalDCEPass::run`](../../llvm/lib/Transforms/IPO/GlobalDCE.cpp#L287) | removes unreachable globals | yes |  |  |
| `constmerge` | `ConstantMergePass` | module | [`ConstantMergePass::run`](../../llvm/lib/Transforms/IPO/ConstantMerge.cpp#L245) | merges identical constant globals | yes |  |  |
| `elim-avail-extern` | `EliminateAvailableExternallyPass` | module | [`EliminateAvailableExternallyPass::run`](../../llvm/lib/Transforms/IPO/ElimAvailExtern.cpp#L152) | drops available_externally bodies | yes |  |  |
| `ipsccp` | `IPSCCPPass` | module (params) | [`IPSCCPPass::run`](../../llvm/lib/Transforms/IPO/SCCP.cpp#L369) | interprocedural constant propagation and function specialization | yes |  |  |
| `called-value-propagation` | `CalledValuePropagationPass` | module | [`CalledValuePropagationPass::run`](../../llvm/lib/Transforms/IPO/CalledValuePropagation.cpp#L416) | records possible indirect callees as metadata | yes |  |  |
| `openmp-opt` | `OpenMPOptPass` | module | [`OpenMPOptPass::run`](../../llvm/lib/Transforms/IPO/OpenMPOpt.cpp#L5900) | OpenMP runtime-aware optimizations | yes |  |  |
| `openmp-opt-cgscc` | `OpenMPOptCGSCCPass` | CGSCC | [`OpenMPOptCGSCCPass::run`](../../llvm/lib/Transforms/IPO/OpenMPOpt.cpp#L6019) | OpenMP optimizations per SCC | yes |  |  |
| `openmp-opt-postlink` | `OpenMPOptPass` | module | [`OpenMPOptPass::run`](../../llvm/lib/Transforms/IPO/OpenMPOpt.cpp#L5900) | OpenMP optimizations after full LTO linking | no |  |  |
| `mergefunc` | `MergeFunctionsPass` | module | [`MergeFunctionsPass::run`](../../llvm/lib/Transforms/IPO/MergeFunctions.cpp#L302) | merges identical functions | flag off (-enable-merge-functions) |  |  |
| `hotcoldsplit` | `HotColdSplittingPass` | module | [`HotColdSplittingPass::run`](../../llvm/lib/Transforms/IPO/HotColdSplitting.cpp#L781) | outlines cold regions | flag off (-hot-cold-split) |  |  |
| `rel-lookup-table-converter` | `RelLookupTableConverterPass` | module | [`RelLookupTableConverterPass::run`](../../llvm/lib/Transforms/Utils/RelLookupTableConverter.cpp#L339) | makes lookup tables position independent | yes |  |  |
| `wholeprogramdevirt` | `WholeProgramDevirtPass` | module | [`WholeProgramDevirtPass::run`](../../llvm/lib/Transforms/IPO/WholeProgramDevirt.cpp#L704) | devirtualizes using whole-program type information | LTO only |  |  |
| `lowertypetests` | `LowerTypeTestsPass` | module | [`LowerTypeTestsPass::run`](../../llvm/lib/Transforms/IPO/LowerTypeTests.cpp#L3038) | lowers CFI type tests | LTO only |  |  |
| `simplify-type-tests` | `SimplifyTypeTestsPass` | module | [`SimplifyTypeTestsPass::run`](../../llvm/lib/Transforms/IPO/LowerTypeTests.cpp#L3096) | simplifies type tests after ThinLTO import | LTO only |  |  |
| `drop-type-tests` | `DropTypeTestsPass` | module (params) | [`DropTypeTestsPass::run`](../../llvm/lib/Transforms/IPO/LowerTypeTests.cpp#L3066) | removes type tests | LTO only |  |  |
| `cross-dso-cfi` | `CrossDSOCFIPass` | module | [`CrossDSOCFIPass::run`](../../llvm/lib/Transforms/IPO/CrossDSOCFI.cpp#L120) | emits the cross-DSO CFI check function | LTO only |  |  |
| `globalsplit` | `GlobalSplitPass` | module | [`GlobalSplitPass::run`](../../llvm/lib/Transforms/IPO/GlobalSplit.cpp#L193) | splits vtable globals | LTO only |  |  |
| `function-import` | `FunctionImportPass` | module | [`FunctionImportPass::run`](../../llvm/lib/Transforms/IPO/FunctionImport.cpp#L2442) | ThinLTO cross-module function import (LTO backend) | no |  |  |
| `internalize` | `InternalizePass` | module (params) | [`InternalizePass::run`](../../llvm/lib/Transforms/IPO/Internalize.cpp#L273) | gives symbols internal linkage (LTO) | no |  |  |
| `memprof-context-disambiguation` | `MemProfContextDisambiguation` | module | [`MemProfContextDisambiguation::run`](../../llvm/lib/Transforms/IPO/MemProfContextDisambiguation.cpp#L7951) | clones functions for heap allocation context | LTO only |  |  |
| `memprof-remove-attributes` | `MemProfRemoveInfo` | module | [`MemProfRemoveInfo::run`](../../llvm/lib/Transforms/IPO/MemProfContextDisambiguation.cpp#L8064) | strips memprof attributes | yes (non-LTO path) |  |  |
| `expand-variadics` | `ExpandVariadicsPass` | module | [`ExpandVariadicsPass::run`](../../llvm/lib/Transforms/IPO/ExpandVariadics.cpp#L1154) | rewrites variadic functions | LTO only |  |  |
| `canonicalize-aliases` | `CanonicalizeAliasesPass` | module | [`CanonicalizeAliasesPass::run`](../../llvm/lib/Transforms/Utils/CanonicalizeAliases.cpp#L69) | canonicalizes alias chains | LTO pre-link only |  |  |
| `name-anon-globals` | `NameAnonGlobalPass` | module | [`NameAnonGlobalPass::run`](../../llvm/lib/Transforms/Utils/NameAnonGlobals.cpp#L82) | names anonymous globals for ThinLTO | LTO pre-link only |  |  |
| `extract-blocks` | `BlockExtractorPass` | module | [`BlockExtractorPass::run`](../../llvm/lib/Transforms/IPO/BlockExtractor.cpp#L199) | extracts blocks into new functions | no |  |  |
| `annotation2metadata` | `Annotation2MetadataPass` | module | [`Annotation2MetadataPass::run`](../../llvm/lib/Transforms/IPO/Annotation2Metadata.cpp#L64) | turns annotations into metadata | yes |  |  |
| `annotation-remarks` | `AnnotationRemarksPass` | function | [`AnnotationRemarksPass::run`](../../llvm/lib/Transforms/Scalar/AnnotationRemarks.cpp#L85) | emits remarks about annotated instructions | yes |  |  |
| `transform-warning` | `WarnMissedTransformationsPass` | function | [`WarnMissedTransformationsPass::run`](../../llvm/lib/Transforms/Scalar/WarnMissedTransforms.cpp#L100) | warns when a forced loop transform did not happen | yes |  |  |
| `lower-comment-string` | `LowerCommentStringPass` | module | [`LowerCommentStringPass::run`](../../llvm/lib/Transforms/Utils/LowerCommentStringPass.cpp#L75) | lowers embedded comment string metadata | yes |  |  |
| `cg-profile` | `CGProfilePass` | module (params) | [`CGProfilePass::run`](../../llvm/lib/Transforms/Instrumentation/CGProfile.cpp#L103) | records call-graph edge frequencies | yes |  |  |
| `recompute-globalsaa` | `RecomputeGlobalsAAPass` | module | [`RecomputeGlobalsAAPass::run`](../../llvm/lib/Analysis/GlobalsModRef.cpp#L1002) | recomputes GlobalsAA before loop optimizations | yes |  |  |

## Coroutines

| Pass name | Class | Kind | Implementation | What it does | O2/O3? | Tag | Deep doc |
|---|---|---|---|---|---|---|---|
| `coro-early` | `CoroEarlyPass` | module | [`CoroEarlyPass::run`](../../llvm/lib/Transforms/Coroutines/CoroEarly.cpp#L238) | early coroutine intrinsic lowering | yes |  |  |
| `coro-split` | `CoroSplitPass` | CGSCC (params) | [`CoroSplitPass::run`](../../llvm/lib/Transforms/Coroutines/CoroSplit.cpp#L2318) | splits coroutines into ramp, resume and destroy | yes |  |  |
| `coro-elide` | `CoroElidePass` | function | [`CoroElidePass::run`](../../llvm/lib/Transforms/Coroutines/CoroElide.cpp#L450) | elides coroutine heap allocation | yes |  |  |
| `coro-annotation-elide` | `CoroAnnotationElidePass` | CGSCC | [`CoroAnnotationElidePass::run`](../../llvm/lib/Transforms/Coroutines/CoroAnnotationElide.cpp#L111) | elision for annotated calls | yes |  |  |
| `coro-cleanup` | `CoroCleanupPass` | module | [`CoroCleanupPass::run`](../../llvm/lib/Transforms/Coroutines/CoroCleanup.cpp#L290) | final coroutine lowering | yes |  |  |

## PGO and profile

| Pass name | Class | Kind | Implementation | What it does | O2/O3? | Tag | Deep doc |
|---|---|---|---|---|---|---|---|
| `pgo-instr-gen` | `PGOInstrumentationGen` | module | [`PGOInstrumentationGen::run`](../../llvm/lib/Transforms/Instrumentation/PGOInstrumentation.cpp#L1917) | inserts profile counters | PGO only |  |  |
| `ctx-instr-gen` | `PGOInstrumentationGen` | module | [`PGOInstrumentationGen::run`](../../llvm/lib/Transforms/Instrumentation/PGOInstrumentation.cpp#L1917) | contextual profile instrumentation | PGO only |  |  |
| `instrprof` | `InstrProfilingLoweringPass` | module | [`InstrProfilingLoweringPass::run`](../../llvm/lib/Transforms/Instrumentation/InstrProfiling.cpp#L643) | lowers profiling intrinsics | PGO only |  |  |
| `ctx-instr-lower` | `PGOCtxProfLoweringPass` | module | [`PGOCtxProfLoweringPass::run`](../../llvm/lib/Transforms/Instrumentation/PGOCtxProfLowering.cpp#L216) | lowers contextual profiling intrinsics | PGO only |  |  |
| `pgo-instr-use` | `PGOInstrumentationUse` | module | [`PGOInstrumentationUse::run`](../../llvm/lib/Transforms/Instrumentation/PGOInstrumentation.cpp#L2322) | annotates IR from a profile | PGO only |  |  |
| `pgo-icall-prom` | `PGOIndirectCallPromotion` | module | [`PGOIndirectCallPromotion::run`](../../llvm/lib/Transforms/Instrumentation/IndirectCallPromotion.cpp#L1047) | promotes hot indirect calls | PGO only |  |  |
| `pgo-memop-opt` | `PGOMemOPSizeOpt` | function | [`PGOMemOPSizeOpt::run`](../../llvm/lib/Transforms/Instrumentation/PGOMemOPSizeOpt.cpp#L419) | specializes memory intrinsics by size | PGO only |  |  |
| `sample-profile` | `SampleProfileLoaderPass` | module | [`SampleProfileLoaderPass::run`](../../llvm/lib/Transforms/IPO/SampleProfile.cpp#L2432) | loads sample profile data | PGO only |  |  |
| `pseudo-probe` | `SampleProfileProbePass` | module | [`SampleProfileProbePass::run`](../../llvm/lib/Transforms/IPO/SampleProfileProbe.cpp#L511) | inserts pseudo probes | PGO only |  |  |
| `pseudo-probe-update` | `PseudoProbeUpdatePass` | module | [`PseudoProbeUpdatePass::run`](../../llvm/lib/Transforms/IPO/SampleProfileProbe.cpp#L559) | updates probe distribution factors | PGO only |  |  |
| `memprof-use` | `MemProfUsePass` | module (params) | [`MemProfUsePass::run`](../../llvm/lib/Transforms/Instrumentation/MemProfUse.cpp#L850) | applies memory profile | PGO only |  |  |
| `ctx-prof-flatten` | `PGOCtxProfFlatteningPass` | module | [`PGOCtxProfFlatteningPass::run`](../../llvm/lib/Transforms/Instrumentation/PGOCtxProfFlattening.cpp#L147) | flattens contextual profile | PGO only |  |  |
| `ctx-prof-flatten-prethinlink` | `PGOCtxProfFlatteningPass` | module | [`PGOCtxProfFlatteningPass::run`](../../llvm/lib/Transforms/Instrumentation/PGOCtxProfFlattening.cpp#L147) | flattens before ThinLTO link | PGO only |  |  |
| `noinline-nonprevailing` | `NoinlineNonPrevailing` | module | [`NoinlineNonPrevailing::run`](../../llvm/lib/Transforms/Instrumentation/PGOCtxProfLowering.cpp#L416) | marks non-prevailing copies noinline | PGO only |  |  |
| `assign-guid` | `AssignGUIDPass` | module | [`AssignGUIDPass::run`](../../llvm/include/llvm/Transforms/Utils/AssignGUID.h#L34) | attaches GUID metadata (only in LTO and contextual-profile setups) | LTO / contextual PGO only |  |  |
| `insert-gcov-profiling` | `GCOVProfilerPass` | module | [`GCOVProfilerPass::run`](../../llvm/lib/Transforms/Instrumentation/GCOVProfiling.cpp#L558) | gcov instrumentation | no |  |  |

## Debug and symbol stripping

| Pass name | Class | Kind | Implementation | What it does | O2/O3? | Tag | Deep doc |
|---|---|---|---|---|---|---|---|
| `strip` | `StripSymbolsPass` | module | [`StripSymbolsPass::run`](../../llvm/lib/Transforms/IPO/StripSymbols.cpp#L270) | strips symbols | no |  |  |
| `strip-dead-debug-info` | `StripDeadDebugInfoPass` | module | [`StripDeadDebugInfoPass::run`](../../llvm/lib/Transforms/IPO/StripSymbols.cpp#L294) | drops unused debug info | no |  |  |
| `strip-dead-prototypes` | `StripDeadPrototypesPass` | module | [`StripDeadPrototypesPass::run`](../../llvm/lib/Transforms/IPO/StripDeadPrototypes.cpp#L53) | removes unused declarations | no |  |  |
| `strip-debug-declare` | `StripDebugDeclarePass` | module | [`StripDebugDeclarePass::run`](../../llvm/lib/Transforms/IPO/StripSymbols.cpp#L286) | removes debug declares | no |  |  |
| `strip-nondebug` | `StripNonDebugSymbolsPass` | module | [`StripNonDebugSymbolsPass::run`](../../llvm/lib/Transforms/IPO/StripSymbols.cpp#L278) | strips non-debug symbols | no |  |  |
| `strip-nonlinetable-debuginfo` | `StripNonLineTableDebugInfoPass` | module | [`StripNonLineTableDebugInfoPass::run`](../../llvm/lib/Transforms/Utils/StripNonLineTableDebugInfo.cpp#L15) | keeps only line tables | no |  |  |
| `strip-dead-cg-profile` | `StripDeadCGProfilePass` | module | [`StripDeadCGProfilePass::run`](../../llvm/lib/Transforms/IPO/StripSymbols.cpp#L302) | prunes dead call-graph profile entries | no |  |  |
| `strip-gc-relocates` | `StripGCRelocates` | function | [`StripGCRelocates::run`](../../llvm/lib/Transforms/Utils/StripGCRelocates.cpp#L44) | removes gc.relocate calls | no |  |  |
| `strip-convergence-intrinsics` | `StripConvergenceIntrinsicsPass` | function | [`StripConvergenceIntrinsicsPass::run`](../../llvm/lib/Transforms/Utils/StripConvergenceIntrinsics.cpp#L67) | removes convergence control intrinsics | no |  |  |

## GC, ObjC, HipStdPar, misc lowering

| Pass name | Class | Kind | Implementation | What it does | O2/O3? | Tag | Deep doc |
|---|---|---|---|---|---|---|---|
| `place-safepoints` | `PlaceSafepointsPass` | function | [`PlaceSafepointsPass::run`](../../llvm/lib/Transforms/Scalar/PlaceSafepoints.cpp#L358) | inserts GC safepoint polls | no |  |  |
| `rewrite-statepoints-for-gc` | `RewriteStatepointsForGC` | module | [`RewriteStatepointsForGC::run`](../../llvm/lib/Transforms/Scalar/RewriteStatepointsForGC.cpp#L99) | makes GC relocations explicit | no |  |  |
| `objc-arc` | `ObjCARCOptPass` | function | [`ObjCARCOptPass::run`](../../llvm/lib/Transforms/ObjCARC/ObjCARCOpts.cpp#L2804) | optimizes ObjC retain/release | no |  |  |
| `objc-arc-contract` | `ObjCARCContractPass` | function | [`ObjCARCContractPass::run`](../../llvm/lib/Transforms/ObjCARC/ObjCARCContract.cpp#L782) | contracts ARC sequences | no |  |  |
| `objc-arc-expand` | `ObjCARCExpandPass` | function | [`ObjCARCExpandPass::run`](../../llvm/lib/Transforms/ObjCARC/ObjCARCExpand.cpp#L91) | expands ARC calls | no |  |  |
| `hipstdpar-interpose-alloc` | `HipStdParAllocationInterpositionPass` | module | [`HipStdParAllocationInterpositionPass::run`](../../llvm/lib/Transforms/HipStdPar/HipStdPar.cpp#L533) | redirects allocations for offload | no |  |  |
| `hipstdpar-math-fixup` | `HipStdParMathFixupPass` | module | [`HipStdParMathFixupPass::run`](../../llvm/lib/Transforms/HipStdPar/HipStdPar.cpp#L615) | fixes math calls for accelerators | no |  |  |
| `hipstdpar-select-accelerator-code` | `HipStdParAcceleratorCodeSelectionPass` | module | [`HipStdParAcceleratorCodeSelectionPass::run`](../../llvm/lib/Transforms/HipStdPar/HipStdPar.cpp#L434) | keeps only accelerator code | no |  |  |
| `hoist-zero-cost-conditional-values` | `HoistZeroCostConditionalValuesPass` | function | [`HoistZeroCostConditionalValuesPass::run`](../../llvm/lib/Transforms/Scalar/HoistZeroCostConditionalValues.cpp#L359) | hoists conditionals that cost nothing | no |  |  |
| `dxil-upgrade` | `DXILUpgradePass` | module | [`DXILUpgradePass::run`](../../llvm/lib/Transforms/Utils/DXILUpgrade.cpp#L36) | upgrades DXIL metadata | no |  |  |
| `lower-ifunc` | `LowerIFuncPass` | module | [`LowerIFuncPass::run`](../../llvm/lib/Transforms/Utils/LowerIFunc.cpp#L21) | lowers ifuncs | no |  |  |
| `rewrite-symbols` | `RewriteSymbolPass` | module | [`RewriteSymbolPass::run`](../../llvm/lib/Transforms/Utils/SymbolRewriter.cpp#L530) | renames symbols from a map | no |  |  |
| `declare-runtime-libcalls` | `DeclareRuntimeLibcallsPass` | module (params) | [`DeclareRuntimeLibcallsPass::run`](../../llvm/lib/Transforms/Utils/DeclareRuntimeLibcalls.cpp#L20) | declares runtime library calls | no |  |  |
| `embed-bitcode` | `EmbedBitcodePass` | module (params) | [`EmbedBitcodePass::run`](../../llvm/lib/Transforms/IPO/EmbedBitcodePass.cpp#L41) | embeds bitcode in the object | FatLTO only |  |  |
| `fatlto-cleanup` | `FatLtoCleanup` | module | [`FatLtoCleanup::run`](../../llvm/lib/Transforms/IPO/FatLTOCleanup.cpp#L28) | cleanup for FatLTO | FatLTO only |  |  |

## Instrumentation and sanitizers

| Pass name | Class | Kind | Implementation | What it does | O2/O3? | Tag | Deep doc |
|---|---|---|---|---|---|---|---|
| `lower-allow-check` | `LowerAllowCheckPass` | function (params) | [`LowerAllowCheckPass::run`](../../llvm/lib/Transforms/Instrumentation/LowerAllowCheckPass.cpp#L185) | lowers allow.check intrinsics by cutoff | no | instrumentation/sanitizer |  |
| `kcfi` | `KCFIPass` | function | [`KCFIPass::run`](../../llvm/lib/Transforms/Instrumentation/KCFI.cpp#L119) | kernel CFI checks | no | instrumentation/sanitizer |  |
| `bounds-checking` | `BoundsCheckingPass` | function (params) | [`BoundsCheckingPass::run`](../../llvm/lib/Transforms/Instrumentation/BoundsChecking.cpp#L301) | runtime bounds checks | no | instrumentation/sanitizer |  |
| `memprof-module` | `ModuleMemProfilerPass` | module | [`ModuleMemProfilerPass::run`](../../llvm/lib/Transforms/Instrumentation/MemProfInstrumentation.cpp#L187) | heap profiling (module) | no | instrumentation/sanitizer |  |
| `asan` | `AddressSanitizerPass` | module (params) | [`AddressSanitizerPass::run`](../../llvm/lib/Transforms/Instrumentation/AddressSanitizer.cpp#L1046) | AddressSanitizer | no | instrumentation/sanitizer |  |
| `ee-instrument` | `EntryExitInstrumenterPass` | function (params) | [`EntryExitInstrumenterPass::run`](../../llvm/lib/Transforms/Utils/EntryExitInstrumenter.cpp#L207) | function entry/exit hooks | yes (acts only if requested) | instrumentation/sanitizer |  |
| `tsan` | `ThreadSanitizerPass` | function | [`ThreadSanitizerPass::run`](../../llvm/lib/Transforms/Instrumentation/ThreadSanitizer.cpp#L154) | ThreadSanitizer (function part) | no | instrumentation/sanitizer |  |
| `csan-module` | `ModuleConcurrencySanitizerPass` | module | [`ModuleConcurrencySanitizerPass::run`](../../llvm/lib/Transforms/Instrumentation/ConcurrencySanitizer.cpp#L264) | concurrency sanitizer (module) | no | instrumentation/sanitizer |  |
| `dfsan` | `DataFlowSanitizerPass` | module | [`DataFlowSanitizerPass::run`](../../llvm/lib/Transforms/Instrumentation/DataFlowSanitizer.cpp#L3421) | DataFlowSanitizer | no | instrumentation/sanitizer |  |
| `sanmd-module` | `SanitizerBinaryMetadataPass` | module | [`SanitizerBinaryMetadataPass::run`](../../llvm/lib/Transforms/Instrumentation/SanitizerBinaryMetadata.cpp#L478) | sanitizer binary metadata | no | instrumentation/sanitizer |  |
| `rtsan` | `RealtimeSanitizerPass` | module | [`RealtimeSanitizerPass::run`](../../llvm/lib/Transforms/Instrumentation/RealtimeSanitizer.cpp#L83) | realtime sanitizer | no | instrumentation/sanitizer |  |
| `copyprof-stores` | `CopyProfStoresPass` | function | [`CopyProfStoresPass::run`](../../llvm/lib/Transforms/Instrumentation/CopyProf.cpp#L315) | copy profiling of stores | no | instrumentation/sanitizer |  |
| `nsan` | `NumericalStabilitySanitizerPass` | module | [`NumericalStabilitySanitizerPass::run`](../../llvm/lib/Transforms/Instrumentation/NumericalStabilitySanitizer.cpp#L564) | numerical stability sanitizer | no | instrumentation/sanitizer |  |
| `alloc-token` | `AllocTokenPass` | module (params) | [`AllocTokenPass::run`](../../llvm/lib/Transforms/Instrumentation/AllocToken.cpp#L585) | allocation token instrumentation | yes (acts only if requested) | instrumentation/sanitizer |  |
| `msan` | `MemorySanitizerPass` | module (params) | [`MemorySanitizerPass::run`](../../llvm/lib/Transforms/Instrumentation/MemorySanitizer.cpp#L609) | MemorySanitizer | no | instrumentation/sanitizer |  |
| `memprof` | `MemProfilerPass` | function | [`MemProfilerPass::run`](../../llvm/lib/Transforms/Instrumentation/MemProfInstrumentation.cpp#L172) | heap profiling (function) | no | instrumentation/sanitizer |  |
| `instrumentor` | `InstrumentorPass` | module | [`InstrumentorPass::run`](../../llvm/lib/Transforms/IPO/Instrumentor.cpp#L537) | configurable instrumentation | flag off (-enable-instrumentor) | instrumentation/sanitizer |  |
| `csan` | `ConcurrencySanitizerPass` | function | [`ConcurrencySanitizerPass::run`](../../llvm/lib/Transforms/Instrumentation/ConcurrencySanitizer.cpp#L256) | concurrency sanitizer (function) | no | instrumentation/sanitizer |  |
| `hwasan` | `HWAddressSanitizerPass` | module (params) | [`HWAddressSanitizerPass::run`](../../llvm/lib/Transforms/Instrumentation/HWAddressSanitizer.cpp#L347) | hardware-assisted AddressSanitizer | no | instrumentation/sanitizer |  |
| `copyprof` | `CopyProfPass` | function | [`CopyProfPass::run`](../../llvm/lib/Transforms/Instrumentation/CopyProf.cpp#L299) | copy profiling | no | instrumentation/sanitizer |  |
| `tsan-module` | `ModuleThreadSanitizerPass` | module | [`ModuleThreadSanitizerPass::run`](../../llvm/lib/Transforms/Instrumentation/ThreadSanitizer.cpp#L162) | ThreadSanitizer (module part) | no | instrumentation/sanitizer |  |
| `tysan` | `TypeSanitizerPass` | module | [`TypeSanitizerPass::run`](../../llvm/lib/Transforms/Instrumentation/TypeSanitizer.cpp#L961) | type-based aliasing sanitizer | no | instrumentation/sanitizer |  |
| `sancov-module` | `SanitizerCoveragePass` | module | [`SanitizerCoveragePass::run`](../../llvm/lib/Transforms/Instrumentation/SanitizerCoverage.cpp#L264) | coverage instrumentation | no | instrumentation/sanitizer |  |
| `copyprof-module` | `ModuleCopyProfPass` | module | [`ModuleCopyProfPass::run`](../../llvm/lib/Transforms/Instrumentation/CopyProf.cpp#L310) | copy profiling (module) | no | instrumentation/sanitizer |  |

## Codegen-only IR passes

| Pass name | Class | Kind | Implementation | What it does | O2/O3? | Tag | Deep doc |
|---|---|---|---|---|---|---|---|
| `complex-deinterleaving` | `ComplexDeinterleavingPass` | function | [`ComplexDeinterleavingPass::run`](../../llvm/lib/CodeGen/ComplexDeinterleavingPass.cpp#L515) | forms complex-number operations | codegen pipeline | codegen |  |
| `atomic-expand` | `AtomicExpandPass` | function | [`AtomicExpandPass::run`](../../llvm/lib/CodeGen/AtomicExpandPass.cpp#L568) | expands atomics the target lacks | codegen pipeline | codegen |  |
| `global-merge-func` | `GlobalMergeFuncPass` | module | [`GlobalMergeFuncPass::run`](../../llvm/lib/CodeGen/GlobalMergeFunctions.cpp#L636) | merges similar functions using hashes | codegen pipeline | codegen |  |
| `jmc-instrumenter` | `JMCInstrumenterPass` | module | [`JMCInstrumenterPass::run`](../../llvm/lib/CodeGen/JMCInstrumenter.cpp#L55) | Just My Code instrumentation | codegen pipeline | codegen |  |
| `select-optimize` | `SelectOptimizePass` | function | [`SelectOptimizePass::run`](../../llvm/lib/CodeGen/SelectOptimize.cpp#L317) | turns selects into branches when profitable | codegen pipeline | codegen |  |
| `free-machine-function` | `FreeMachineFunctionPass` | function | [`FreeMachineFunctionPass::run`](../../llvm/lib/CodeGen/MachineFunctionAnalysis.cpp#L53) | frees machine IR | codegen pipeline | codegen |  |
| `hardware-loops` | `HardwareLoopsPass` | function (params) | [`HardwareLoopsPass::run`](../../llvm/lib/CodeGen/HardwareLoops.cpp#L221) | forms hardware loop intrinsics | codegen pipeline | codegen |  |
| `gc-lowering` | `GCLoweringPass` | function | [`GCLoweringPass::run`](../../llvm/lib/CodeGen/GCRootLowering.cpp#L82) | lowers GC intrinsics | codegen pipeline | codegen |  |
| `dwarf-eh-prepare` | `DwarfEHPreparePass` | function | [`DwarfEHPreparePass::run`](../../llvm/lib/CodeGen/DwarfEHPrepare.cpp#L385) | prepares DWARF exception handling | codegen pipeline | codegen |  |
| `replace-with-veclib` | `ReplaceWithVeclib` | function | [`ReplaceWithVeclib::run`](../../llvm/lib/CodeGen/ReplaceWithVeclib.cpp#L297) | replaces vector intrinsics with vector library calls | codegen pipeline | codegen |  |
| `wasm-eh-prepare` | `WasmEHPreparePass` | function | [`WasmEHPreparePass::run`](../../llvm/lib/CodeGen/WasmEHPrepare.cpp#L140) | prepares WebAssembly exception handling | codegen pipeline | codegen |  |
| `lower-emutls` | `LowerEmuTLSPass` | module | [`LowerEmuTLSPass::run`](../../llvm/lib/CodeGen/LowerEmuTLS.cpp#L57) | emulated thread-local storage | codegen pipeline | codegen |  |
| `lower-global-dtors` | `LowerGlobalDtorsPass` | module | [`LowerGlobalDtorsPass::run`](../../llvm/lib/Transforms/Utils/LowerGlobalDtors.cpp#L66) | lowers global destructors | codegen pipeline | codegen |  |
| `inline-asm-prepare` | `InlineAsmPreparePass` | function | [`InlineAsmPreparePass::run`](../../llvm/lib/CodeGen/InlineAsmPrepare.cpp#L254) | prepares inline asm | codegen pipeline | codegen |  |
| `typepromotion` | `TypePromotionPass` | function | [`TypePromotionPass::run`](../../llvm/lib/CodeGen/TypePromotion.cpp#L1096) | widens narrow integer operations | codegen pipeline | codegen |  |
| `stack-protector` | `StackProtectorPass` | function | [`StackProtectorPass::run`](../../llvm/lib/CodeGen/StackProtector.cpp#L112) | inserts stack canaries | codegen pipeline | codegen |  |
| `machine-outliner` | `MachineOutlinerPass` | module | [`MachineOutlinerPass::run`](../../llvm/lib/CodeGen/MachineOutliner.cpp#L1861) | outlines repeated machine code | codegen pipeline | codegen |  |
| `shadow-stack-gc-lowering` | `ShadowStackGCLoweringPass` | module | [`ShadowStackGCLoweringPass::run`](../../llvm/lib/CodeGen/ShadowStackGCLowering.cpp#L106) | shadow stack GC lowering | codegen pipeline | codegen |  |
| `codegenprepare` | `CodeGenPreparePass` | function | [`CodeGenPreparePass::run`](../../llvm/lib/CodeGen/CodeGenPrepare.cpp#L411) | last IR shaping before instruction selection | codegen pipeline | codegen |  |
| `interleaved-load-combine` | `InterleavedLoadCombinePass` | function | [`InterleavedLoadCombinePass::run`](../../llvm/lib/CodeGen/InterleavedLoadCombinePass.cpp#L1402) | combines interleaved loads | codegen pipeline | codegen |  |
| `assign-sections-to-globals` | `AssignSectionsToGlobalsPass` | module | [`AssignSectionsToGlobalsPass::run`](../../llvm/lib/CodeGen/AssignSectionsToGlobals.cpp#L97) | assigns sections to globals | codegen pipeline | codegen |  |
| `scalarize-masked-mem-intrin` | `ScalarizeMaskedMemIntrinPass` | function | [`ScalarizeMaskedMemIntrinPass::run`](../../llvm/lib/Transforms/Scalar/ScalarizeMaskedMemIntrin.cpp#L1208) | scalarizes masked memory intrinsics | codegen pipeline | codegen |  |
| `safe-stack` | `SafeStackPass` | function | [`SafeStackPass::run`](../../llvm/lib/CodeGen/SafeStack.cpp#L926) | separates unsafe stack objects | codegen pipeline | codegen |  |
| `unreachableblockelim` | `UnreachableBlockElimPass` | function | [`UnreachableBlockElimPass::run`](../../llvm/lib/CodeGen/UnreachableBlockElim.cpp#L66) | removes unreachable blocks | codegen pipeline | codegen |  |
| `pre-isel-intrinsic-lowering` | `PreISelIntrinsicLoweringPass` | module | [`PreISelIntrinsicLoweringPass::run`](../../llvm/lib/CodeGen/PreISelIntrinsicLowering.cpp#L1012) | lowers intrinsics before instruction selection | codegen pipeline | codegen |  |
| `cfguard` | `CFGuardPass` | function | [`CFGuardPass::run`](../../llvm/lib/Transforms/CFGuard/CFGuard.cpp#L305) | Windows control flow guard | codegen pipeline | codegen |  |
| `win-eh-prepare` | `WinEHPreparePass` | function | [`WinEHPreparePass::run`](../../llvm/lib/CodeGen/WinEHPrepare.cpp#L156) | prepares Windows exception handling | codegen pipeline | codegen |  |
| `static-data-annotator` | `StaticDataAnnoatorPass` | module | [`StaticDataAnnoatorPass::run`](../../llvm/lib/CodeGen/StaticDataAnnotator.cpp#L99) | annotates static data hotness | codegen pipeline | codegen |  |
| `interleaved-access` | `InterleavedAccessPass` | function | [`InterleavedAccessPass::run`](../../llvm/lib/CodeGen/InterleavedAccessPass.cpp#L158) | matches interleaved load/store intrinsics | codegen pipeline | codegen |  |
| `sjlj-eh-prepare` | `SjLjEHPreparePass` | function | [`SjLjEHPreparePass::run`](../../llvm/lib/CodeGen/SjLjEHPrepare.cpp#L88) | prepares setjmp/longjmp exceptions | codegen pipeline | codegen |  |
| `global-merge` | `GlobalMergePass` | module (params) | [`GlobalMergePass::run`](../../llvm/lib/CodeGen/GlobalMerge.cpp#L247) | merges globals to share a base address | codegen pipeline | codegen |  |
| `expand-reductions` | `ExpandReductionsPass` | function | [`ExpandReductionsPass::run`](../../llvm/lib/CodeGen/ExpandReductions.cpp#L220) | expands vector reductions | codegen pipeline | codegen |  |
| `expand-ir-insts` | `ExpandIRInstsPass` | function (params) | [`ExpandIRInstsPass::run`](../../llvm/lib/CodeGen/ExpandIRInsts.cpp#L1455) | expands large div/rem and fp conversions | codegen pipeline | codegen |  |
| `indirectbr-expand` | `IndirectBrExpandPass` | function | [`IndirectBrExpandPass::run`](../../llvm/lib/CodeGen/IndirectBrExpandPass.cpp#L88) | turns indirectbr into switch | codegen pipeline | codegen |  |

## Pipeline aliases

These registry entries expand to whole pipelines, not to a single pass class: `scc-oz-module-inliner`, `default`, `thinlto-pre-link`, `thinlto`, `lto-pre-link`, `lto`, `fatlto-pre-link`, `function-simplification`.

## Printers, viewers, verifiers and test-only passes

Not part of optimization (no-op, crash triggers, statistics, debug info testing). Useful while developing: `print<...>` passes dump analysis results.

`check-debugify`, `debugify`, `dot-callgraph`, `print<ctx-prof-analysis>`, `invalidate<all>`, `metarenamer`, `mir-debugify`, `mir-check-debugify`, `mir-strip-debug`, `no-op-module`, `print`, `print-callgraph`, `print-callgraph-sccs`, `print-lcg`, `print-lcg-dot`, `print-mir`, `print-must-be-executed-contexts`, `print-profile-summary`, `print-stack-safety`, `print<dxil-metadata>`, `print<dxil-resources>`, `print<inline-advisor>`, `print<ir2vec>`, `print<ir2vec-vocab>`, `print<mir2vec-vocab>`, `print<module-debuginfo>`, `print<reg-usage>`, `prof-verify`, `trigger-crash-module`, `trigger-verifier-error`, `verify`, `view-callgraph`, `print<structural-hash>`, `no-op-cgscc`, `trigger-crash-cgscc`, `aa-eval`, `count-visits`, `dot-cfg`, `dot-cfg-only`, `dot-dom`, `dot-dom-only`, `dot-post-dom`, `dot-post-dom-only`, `helloworld`, `kernel-info`, `no-op-function`, `pa-eval`, `print<alias-sets>`, `print<cfg-sccs>`, `print<mem-derefs>`, `print<must-execute>`, `print<predicate-info>`, `print<assumptions>`, `print<block-freq>`, `print<branch-prob>`, `print<cost-model>`, `print<cycles>`, `print<da>`, `print<debug-ata>`, `print<delinearization>`, `print<demanded-bits>`, `print<domfrontier>`, `print<domtree>`, `print<func-properties>`, `print<inline-cost>`, `print<lazy-value-info>`, `print<loops>`, `print<loop-cache-cost>`, `print<memoryssa>`, `print<memoryssa-walker>`, `print<phi-values>`, `print<postdomtree>`, `print<regions>`, `print<scalar-evolution>`, `print<scev-division>`, `print<stack-safety-local>`, `print<uniformity>`, `prof-inject`, `trigger-crash-function`, `verify<cycles>`, `verify<domtree>`, `verify<loops>`, `verify<memoryssa>`, `verify<regions>`, `verify<safepoint-ir>`, `verify<scalar-evolution>`, `view-cfg`, `view-cfg-only`, `view-dom`, `view-dom-only`, `view-post-dom`, `view-post-dom-only`, `func-properties-stats`, `instcount`, `lint`, `print<access-info>`, `print<stack-lifetime>`, `no-op-loopnest`, `dot-ddg`, `no-op-loop`, `print<ddg>`, `print<hash-recognize>`, `print<iv-users>`, `print<loopnest>`, `trigger-crash-loop`

## Note on predictive commoning

No pass named predictive commoning appears in this registry. The nearest relatives are `loop-load-elim`, `gvn` load PRE, `licm` promotion and `loop-unroll` (which can remove the carried PHIs afterwards). See [predictive-commoning](predictive-commoning.md) and [pipeline](pipeline.md).
