# Catalog of LLVM analyses

An *analysis* computes facts about IR and never changes it. Transform passes ask an *analysis manager* for a result with `AM.getResult<SomeAnalysis>(IR)`; the result is cached until a transform reports that it no longer holds. This file lists every analysis registered in [`PassRegistry.def`](../../llvm/lib/Passes/PassRegistry.def#L18) (LLVM 24git, commit 6cf9aa55a2af), then the important helpers that are not registered. See also [the transform catalog](../transforms/catalog.md).

*Kind* is the unit of IR the analysis is registered for. *Implementation* links the `run` method (or the class, for marker analyses that only inherit one). *Main users* lists important consumers, not all of them.

For predictive commoning, start with [loop-info](loop-info.md), [scalar-evolution](scalar-evolution.md), [loop-access-analysis](loop-access-analysis.md), [dependence-analysis](dependence-analysis.md), [memory-ssa](memory-ssa.md), [alias-analysis](alias-analysis.md) and [dominator-tree](dominator-tree.md).

## Control flow and loop structure

| Name | Class | Kind | Implementation | What it computes | Main middle-end users | Deep doc |
|---|---|---|---|---|---|---|
| `domtree` | `DominatorTreeAnalysis` | function | [`DominatorTreeAnalysis::run`](../../llvm/lib/IR/Dominators.cpp#L336) | dominator tree: which blocks must run before which | almost every transform: GVN, LICM, SROA, the loop passes | [dominator-tree](dominator-tree.md) |
| `postdomtree` | `PostDominatorTreeAnalysis` | function | [`PostDominatorTreeAnalysis::run`](../../llvm/lib/Analysis/PostDominators.cpp#L96) | post-dominator tree: which blocks must run after which | ADCE, DSE, GVNHoist, MemCpyOpt, LoopFuse | [dominator-tree](dominator-tree.md) |
| `domfrontier` | `DominanceFrontierAnalysis` | function | [`DominanceFrontierAnalysis::run`](../../llvm/lib/Analysis/DominanceFrontier.cpp#L38) | dominance frontiers (where PHIs would be needed) | printing only in the middle end. PHI placement uses the iterated-frontier utility instead |  |
| `loops` | `LoopAnalysis` | function | [`LoopAnalysis::run`](../../llvm/lib/Analysis/LoopInfo.cpp#L1023) | natural loop nesting forest (LoopInfo) | every loop pass, LoopVectorize, LoopLoadElimination | [loop-info](loop-info.md) |
| `cycles` | `CycleAnalysis` | function | [`CycleAnalysis::run`](../../llvm/lib/Analysis/CycleAnalysis.cpp#L31) | generic cycle forest, including irreducible cycles | BlockFrequency and BranchProbability, Uniformity, DSE, LoopVectorize, FixIrreducible |  |
| `regions` | `RegionInfoAnalysis` | function | [`RegionInfoAnalysis::run`](../../llvm/lib/Analysis/RegionInfo.cpp#L186) | single-entry single-exit regions | StructurizeCFG, ControlHeightReduction |  |

## Scalar values, ranges and induction variables

| Name | Class | Kind | Implementation | What it computes | Main middle-end users | Deep doc |
|---|---|---|---|---|---|---|
| `scalar-evolution` | `ScalarEvolutionAnalysis` | function | [`ScalarEvolutionAnalysis::run`](../../llvm/lib/Analysis/ScalarEvolution.cpp#L15135) | SCEV: closed forms for values across iterations, trip counts | IndVarSimplify, LSR, LoopVectorize, LoopLoadElimination, LAA, dependence analysis | [scalar-evolution](scalar-evolution.md) |
| `iv-users` | `IVUsersAnalysis` | loop | [`IVUsersAnalysis::run`](../../llvm/lib/Analysis/IVUsers.cpp#L36) | users of induction variables worth strength reducing | LoopStrengthReduce | [iv-users](iv-users.md) |
| `assumptions` | `AssumptionAnalysis` | function | [`AssumptionAnalysis::run`](../../llvm/lib/Analysis/AssumptionCache.cpp#L319) | cache of llvm.assume calls | InstCombine, ValueTracking clients, GVN, SCEV, LazyValueInfo |  |
| `ephemerals` | `EphemeralValuesAnalysis` | function | [`EphemeralValuesAnalysis::run`](../../llvm/lib/Analysis/EphemeralValuesCache.cpp#L23) | values that only feed assumes (ignored by cost models) | Inliner |  |
| `demanded-bits` | `DemandedBitsAnalysis` | function | [`DemandedBitsAnalysis::run`](../../llvm/lib/Analysis/DemandedBits.cpp#L644) | which bits of each integer value are actually used | BDCE, LoopVectorize, SLPVectorizer | [demanded-bits](demanded-bits.md) |
| `lazy-value-info` | `LazyValueAnalysis` | function | [`LazyValueAnalysis::run`](../../llvm/lib/Analysis/LazyValueInfo.cpp#L2033) | value ranges and constants at a given program point, on demand | JumpThreading, CorrelatedValuePropagation, LowerSwitch | [lazy-value-info](lazy-value-info.md) |
| `uniformity` | `UniformityInfoAnalysis` | function | [`UniformityInfoAnalysis::run`](../../llvm/lib/Analysis/UniformityAnalysis.cpp#L167) | which values are the same across GPU threads | Sink, Reassociate, LoopUnroll, StructurizeCFG, instruction selection |  |

## Alias analysis (may two pointers refer to the same memory?)

| Name | Class | Kind | Implementation | What it computes | Main middle-end users | Deep doc |
|---|---|---|---|---|---|---|
| `aa` | `AAManager` | function | [`AAManager::run`](../../llvm/lib/Analysis/AliasAnalysis.cpp#L886) | aggregates all registered alias analyses into one AAResults | GVN, LICM (via loop pass results), DSE, MemCpyOpt, vectorizers, MemorySSA | [alias-analysis](alias-analysis.md) |
| `basic-aa` | `BasicAA` | function aa | [`BasicAA::run`](../../llvm/lib/Analysis/BasicAliasAnalysis.cpp#L2196) | stateless reasoning about GEPs, allocas, globals, sizes | queried through aa | [alias-analysis](alias-analysis.md) |
| `scoped-noalias-aa` | `ScopedNoAliasAA` | function aa | [`ScopedNoAliasAA::run`](../../llvm/lib/Analysis/ScopedNoAliasAA.cpp#L248) | alias.scope and noalias metadata | queried through aa (LoopVersioning adds this metadata) | [alias-analysis](alias-analysis.md) |
| `tbaa` | `TypeBasedAA` | function aa | [`TypeBasedAA::run`](../../llvm/lib/Analysis/TypeBasedAliasAnalysis.cpp#L692) | type-based aliasing from !tbaa metadata | queried through aa | [alias-analysis](alias-analysis.md) |
| `globals-aa` | `GlobalsAA` | module aa | [`GlobalsAA::run`](../../llvm/lib/Analysis/GlobalsModRef.cpp#L998) | module-level mod/ref facts about non-escaping globals | queried through aa when cached | [alias-analysis](alias-analysis.md) |
| `scev-aa` | `SCEVAA` | function aa | [`SCEVAA::run`](../../llvm/lib/Analysis/ScalarEvolutionAliasAnalysis.cpp#L154) | alias answers from SCEV pointer differences | not in the default AA stack. Request it with -aa-pipeline=scev-aa | [alias-analysis](alias-analysis.md) |
| `objc-arc-aa` | `ObjCARCAA` | function aa | [`ObjCARCAA::run`](../../llvm/lib/Analysis/ObjCARCAliasAnalysis.cpp#L142) | ARC-runtime-aware aliasing | ObjC ARC passes | [alias-analysis](alias-analysis.md) |

## Memory dependence and loop dependence

| Name | Class | Kind | Implementation | What it computes | Main middle-end users | Deep doc |
|---|---|---|---|---|---|---|
| `memoryssa` | `MemorySSAAnalysis` | function | [`MemorySSAAnalysis::run`](../../llvm/lib/Analysis/MemorySSA.cpp#L2025) | SSA form over memory: each load links to the store or PHI that may define it | LICM, GVN, DSE, MemCpyOpt, EarlyCSE, NewGVN | [memory-ssa](memory-ssa.md) |
| `memdep` | `MemoryDependenceAnalysis` | function | [`MemoryDependenceAnalysis::run`](../../llvm/lib/Analysis/MemoryDependenceAnalysis.cpp#L1688) | older per-query dependence walker | GVN | [memory-dependence-analysis](memory-dependence-analysis.md) |
| `da` | `DependenceAnalysis` | function | [`DependenceAnalysis::run`](../../llvm/lib/Analysis/DependenceAnalysis.cpp#L104) | pairwise dependence between two accesses, with direction and distance per loop level | LoopFuse, LoopInterchange, LoopUnrollAndJam | [dependence-analysis](dependence-analysis.md) |
| `access-info` | `LoopAccessAnalysis` | function | [`LoopAccessAnalysis::run`](../../llvm/lib/Analysis/LoopAccessAnalysis.cpp#L4401) | LoopAccessInfo: dependence checks and runtime alias checks for one loop | LoopVectorize, LoopLoadElimination, LoopDistribute, LoopVersioning | [loop-access-analysis](loop-access-analysis.md) |
| `ddg` | `DDGAnalysis` | loop | [`DDGAnalysis::run`](../../llvm/lib/Analysis/DDG.cpp#L304) | data dependence graph of a loop | printer and graph dumps. No transform in the middle end requests it | [data-dependence-graph](data-dependence-graph.md) |
| `phi-values` | `PhiValuesAnalysis` | function | [`PhiValuesAnalysis::run`](../../llvm/lib/Analysis/PhiValues.cpp#L192) | underlying non-PHI values of PHI chains | no middle-end transform requests it through getResult |  |

## Profile, frequency and cost

| Name | Class | Kind | Implementation | What it computes | Main middle-end users | Deep doc |
|---|---|---|---|---|---|---|
| `branch-prob` | `BranchProbabilityAnalysis` | function | [`BranchProbabilityAnalysis::run`](../../llvm/lib/Analysis/BranchProbabilityInfo.cpp#L1237) | probability of each CFG edge | block-freq, JumpThreading, IRCE, LoopVectorize, PGO passes | [block-frequency-branch-probability](block-frequency-branch-probability.md) |
| `block-freq` | `BlockFrequencyAnalysis` | function | [`BlockFrequencyAnalysis::run`](../../llvm/lib/Analysis/BlockFrequencyInfo.cpp#L299) | relative execution frequency of each block | inliner, LoopSink, LoopUnroll, LoopVectorize, hot/cold splitting | [block-frequency-branch-probability](block-frequency-branch-probability.md) |
| `profile-summary` | `ProfileSummaryAnalysis` | module | [`ProfileSummaryAnalysis::run`](../../llvm/lib/Analysis/ProfileSummaryInfo.cpp#L244) | program-wide hot and cold thresholds | inliner, LoopUnroll, LoopVectorize, PGO passes |  |
| `target-ir` | `TargetIRAnalysis` | function | [`TargetIRAnalysis::run`](../../llvm/lib/Analysis/TargetTransformInfo.cpp#L1723) | TargetTransformInfo: costs, register widths, legality | vectorizers, LoopUnroll, LSR, SimplifyCFG, InstCombine | [target-transform-info](target-transform-info.md) |
| `target-lib-info` | `TargetLibraryAnalysis` | function | [`TargetLibraryAnalysis::run`](../../llvm/lib/Analysis/TargetLibraryInfo.cpp#L1617) | which C library functions exist and what they do | InstCombine, GVN, DSE, LoopIdiom, aa |  |
| `runtime-libcall-info` | `RuntimeLibraryAnalysis` | module | [`RuntimeLibraryAnalysis::run`](../../llvm/lib/Analysis/RuntimeLibcallInfo.cpp#L17) | runtime library calls available on the target | DeclareRuntimeLibcalls, codegen |  |
| `libcall-lowering-info` | `LibcallLoweringModuleAnalysis` | module | [`LibcallLoweringModuleAnalysis::run`](../../llvm/lib/Analysis/LibcallLoweringInfo.cpp#L47) | how runtime calls are lowered | codegen preparation passes |  |
| `opt-remark-emit` | `OptimizationRemarkEmitterAnalysis` | function | [`OptimizationRemarkEmitterAnalysis::run`](../../llvm/lib/Analysis/OptimizationRemarkEmitter.cpp#L127) | emitter for optimization remarks, with hotness | LoopVectorize, inliner, GVN and many others |  |
| `inline-advisor` | `InlineAdvisorAnalysis` | module | [`InlineAdvisorAnalysis`](../../llvm/include/llvm/Analysis/InlineAdvisor.h#L311) | inline or not decisions | Inliner, ModuleInliner |  |
| `func-properties` | `FunctionPropertiesAnalysis` | function | [`FunctionPropertiesAnalysis::run`](../../llvm/lib/Analysis/FunctionPropertiesAnalysis.cpp#L353) | feature counts of a function | ML inline advisor |  |
| `ir2vec-vocab` | `IR2VecVocabAnalysis` | module | [`IR2VecVocabAnalysis::run`](../../llvm/lib/Analysis/IR2Vec.cpp#L707) | vocabulary for IR2Vec embeddings | ML inline advisor, IR2Vec printers |  |
| `mir2vec-vocab` | `MIR2VecVocabAnalysis` | module | [`MIR2VecVocabAnalysis::run`](../../llvm/lib/CodeGen/MIR2Vec.cpp#L562) | vocabulary for machine IR embeddings | MIR2Vec printers (codegen) |  |
| `static-data-profile-info` | `StaticDataProfileInfoAnalysis` | module | [`StaticDataProfileInfoAnalysis::run`](../../llvm/lib/Analysis/StaticDataProfileInfo.cpp#L224) | hotness of static data | static data splitting and annotation (codegen) |  |
| `ctx-prof-analysis` | `CtxProfAnalysis` | module | [`CtxProfAnalysis::run`](../../llvm/lib/Analysis/CtxProfAnalysis.cpp#L412) | contextual profile loaded from disk | contextual profile flattening, ModuleInliner |  |

## Call graph and whole-module summaries

| Name | Class | Kind | Implementation | What it computes | Main middle-end users | Deep doc |
|---|---|---|---|---|---|---|
| `callgraph` | `CallGraphAnalysis` | module | [`CallGraphAnalysis`](../../llvm/include/llvm/Analysis/CallGraph.h#L270) | legacy-style call graph | globals-aa |  |
| `lcg` | `LazyCallGraphAnalysis` | module | [`LazyCallGraphAnalysis::run`](../../llvm/lib/Analysis/LazyCallGraph.cpp#L2003) | lazy call graph that drives the CGSCC pipeline | CGSCC pass manager, FunctionAttrs, SampleProfile |  |
| `module-summary` | `ModuleSummaryIndexAnalysis` | module | [`ModuleSummaryIndexAnalysis::run`](../../llvm/lib/Analysis/ModuleSummaryAnalysis.cpp#L1160) | per-module summary index used by ThinLTO | ThinLTOBitcodeWriter |  |
| `immutable-module-summary` | `ImmutableModuleSummaryIndexAnalysis` | module | [`ImmutableModuleSummaryIndexAnalysis`](../../llvm/include/llvm/Analysis/ModuleSummaryAnalysis.h#L101) | summary index passed in from outside | stack safety, MachineOutliner |  |
| `stack-safety` | `StackSafetyGlobalAnalysis` | module | [`StackSafetyGlobalAnalysis::run`](../../llvm/lib/Analysis/StackSafetyAnalysis.cpp#L1080) | whole-module proof that stack accesses stay in bounds | HWAddressSanitizer, AddressSanitizer |  |
| `stack-safety-local` | `StackSafetyAnalysis` | function | [`StackSafetyAnalysis::run`](../../llvm/lib/Analysis/StackSafetyAnalysis.cpp#L1044) | per-function input to stack-safety | stack-safety, module summary |  |

## Codegen support, infrastructure and verification

| Name | Class | Kind | Implementation | What it computes | Main middle-end users | Deep doc |
|---|---|---|---|---|---|---|
| `collector-metadata` | `CollectorMetadataAnalysis` | module | [`CollectorMetadataAnalysis::run`](../../llvm/lib/CodeGen/GCMetadata.cpp#L38) | GC strategy metadata for the module | gc-function |  |
| `gc-function` | `GCFunctionAnalysis` | function | [`GCFunctionAnalysis::run`](../../llvm/lib/CodeGen/GCMetadata.cpp#L56) | GC metadata of one function | GC lowering (codegen) |  |
| `dxil-metadata` | `DXILMetadataAnalysis` | module | [`DXILMetadataAnalysis::run`](../../llvm/lib/Analysis/DXILMetadataAnalysis.cpp#L121) | DirectX metadata | DirectX backend |  |
| `dxil-resources` | `DXILResourceAnalysis` | module | [`DXILResourceAnalysis::run`](../../llvm/lib/Analysis/DXILResource.cpp#L1140) | DirectX resource map | DirectX backend |  |
| `dxil-resource-type` | `DXILResourceTypeAnalysis` | module | [`DXILResourceTypeAnalysis`](../../llvm/include/llvm/Analysis/DXILResource.h#L500) | DirectX resource type info | dxil-resources, dxil-resource-bindings |  |
| `dxil-resource-bindings` | `DXILResourceBindingAnalysis` | module | [`DXILResourceBindingAnalysis::run`](../../llvm/lib/Analysis/DXILResource.cpp#L1149) | DirectX binding table | DirectX backend |  |
| `machine-function-info` | `MachineFunctionAnalysis` | function | [`MachineFunctionAnalysis::run`](../../llvm/lib/CodeGen/MachineFunctionAnalysis.cpp#L37) | owns the MachineFunction for a Function | codegen |  |
| `reg-usage` | `PhysicalRegisterUsageAnalysis` | module | [`PhysicalRegisterUsageAnalysis::run`](../../llvm/lib/CodeGen/RegisterUsageInfo.cpp#L106) | registers clobbered per function | codegen inter-procedural register allocation |  |
| `ssp-layout` | `SSPLayoutAnalysis` | function | [`SSPLayoutAnalysis::run`](../../llvm/lib/CodeGen/StackProtector.cpp#L101) | which stack objects need protection | stack protector (codegen) |  |
| `debug-ata` | `DebugAssignmentTrackingAnalysis` | function | [`DebugAssignmentTrackingAnalysis::run`](../../llvm/lib/CodeGen/AssignmentTrackingAnalysis.cpp#L3071) | debug variable locations from assignment tracking | instruction selection |  |
| `bb-sections-profile-reader` | `BasicBlockSectionsProfileReaderAnalysis` | function | [`BasicBlockSectionsProfileReaderAnalysis::run`](../../llvm/lib/CodeGen/BasicBlockSectionsProfileReader.cpp#L622) | basic block sections profile | codegen |  |
| `verify` | `VerifierAnalysis` | function, module | [`VerifierAnalysis::run`](../../llvm/lib/IR/Verifier.cpp#L8688) | IR validity check as an analysis | verify pass |  |
| `pass-instrumentation` | `PassInstrumentationAnalysis` | cgscc, function, loop, module | [`PassInstrumentationAnalysis`](../../llvm/include/llvm/IR/PassInstrumentation.h#L339) | hooks for pass callbacks (printing, timing) | pass managers |  |
| `last-run-tracking` | `LastRunTrackingAnalysis` | function, module | [`LastRunTrackingAnalysis::run`](../../llvm/lib/Analysis/LastRunTrackingAnalysis.cpp#L48) | remembers which passes made no change, to skip reruns | InstCombine |  |
| `should-not-run-function-passes` | `ShouldNotRunFunctionPassesAnalysis` | function | [`ShouldNotRunFunctionPassesAnalysis`](../../llvm/include/llvm/Analysis/CGSCCPassManager.h#L510) | marker to skip rerunning a function pipeline | CGSCC pass manager adaptor |  |
| `should-run-extra-vector-passes` | `ShouldRunExtraVectorPasses` | function | [`ShouldRunExtraVectorPasses`](../../llvm/include/llvm/Transforms/Vectorize/LoopVectorize.h#L170) | marker asking for extra cleanup after vectorization | set by LoopVectorize |  |
| `should-run-extra-simple-loop-unswitch` | `ShouldRunExtraSimpleLoopUnswitch` | loop | [`ShouldRunExtraSimpleLoopUnswitch`](../../llvm/include/llvm/Transforms/Scalar/SimpleLoopUnswitch.h#L88) | marker asking for another unswitch run | set by IndVarSimplify |  |
| `fam-proxy` | `FunctionAnalysisManagerCGSCCProxy` | cgscc | [`FunctionAnalysisManagerCGSCCProxy::run`](../../llvm/lib/Analysis/CGSCCPassManager.cpp#L667) | gives CGSCC passes access to function analyses | pass managers |  |
| `no-op-module` | `NoOpModuleAnalysis` | module | [`NoOpModuleAnalysis`](../../llvm/include/llvm/Passes/PassBuilder.h#L977) | test placeholder | tests |  |
| `no-op-cgscc` | `NoOpCGSCCAnalysis` | cgscc | [`NoOpCGSCCAnalysis`](../../llvm/include/llvm/Passes/PassBuilder.h#L995) | test placeholder | tests |  |
| `no-op-function` | `NoOpFunctionAnalysis` | function | [`NoOpFunctionAnalysis`](../../llvm/include/llvm/Passes/PassBuilder.h#L1014) | test placeholder | tests |  |
| `no-op-loop` | `NoOpLoopAnalysis` | loop | [`NoOpLoopAnalysis`](../../llvm/include/llvm/Passes/PassBuilder.h#L1048) | test placeholder | tests |  |

## Utilities that are not registered analyses

These are plain classes or functions that passes call directly. No `getResult` is involved, so nothing is cached or invalidated by the pass manager.

| Utility | Entry point | What it gives you | Main users | Deep doc |
|---|---|---|---|---|
| LoopNestAnalysis | [`LoopNest::getLoopNest`](../../llvm/lib/Analysis/LoopNestAnalysis.cpp#L47), [`LoopNest::arePerfectlyNested`](../../llvm/lib/Analysis/LoopNestAnalysis.cpp#L101) | the shape of a loop nest, and whether it is perfectly nested | loop-nest passes (built by the loop pass manager) | [loop-nest-analysis](loop-nest-analysis.md) |
| LoopCacheAnalysis | [`CacheCost::getCacheCost`](../../llvm/lib/Analysis/LoopCacheAnalysis.cpp#L578) | estimated cache cost per loop of a nest | LoopInterchange | [loop-cache-analysis](loop-cache-analysis.md) |
| Delinearization | [`delinearize`](../../llvm/lib/Analysis/Delinearization.cpp#L453), [`delinearizeFixedSizeArray`](../../llvm/lib/Analysis/Delinearization.cpp#L634) | recovers multi-dimensional subscripts from a flat address | DependenceAnalysis, LoopCacheAnalysis | [delinearization](delinearization.md) |
| MustExecute | [`computeLoopSafetyInfo`](../../llvm/lib/Analysis/MustExecute.cpp#L55), [`SimpleLoopSafetyInfo::isGuaranteedToExecute`](../../llvm/lib/Analysis/MustExecute.cpp#L287), [`MustBeExecutedContextExplorer`](../../llvm/lib/Analysis/MustExecute.cpp#L632) | is an instruction sure to run once the loop is entered? | LICM, LoopIdiom, SimpleLoopUnswitch, UnrollAndJam, Attributor | [must-execute](must-execute.md) |
| IVDescriptors | [`RecurrenceDescriptor::isReductionPHI`](../../llvm/lib/Analysis/IVDescriptors.cpp#L1088), [`isFixedOrderRecurrence`](../../llvm/lib/Analysis/IVDescriptors.cpp#L1170), [`InductionDescriptor::isInductionPHI`](../../llvm/lib/Analysis/IVDescriptors.cpp#L1634) | classifies loop header PHIs: induction, reduction, fixed-order recurrence | LoopVectorize, LoopInterchange, LoopUnroll | [iv-descriptors](iv-descriptors.md) |
| ValueTracking | [`computeKnownBits`](../../llvm/lib/Analysis/ValueTracking.cpp#L129), [`getUnderlyingObject`](../../llvm/lib/Analysis/ValueTracking.cpp#L5758), [`isSafeToSpeculativelyExecute`](../../llvm/lib/Analysis/ValueTracking.cpp#L6008), [`isGuaranteedToTransferExecutionToSuccessor`](../../llvm/lib/Analysis/ValueTracking.cpp#L6844) | known bits, base object of a pointer, speculation safety | InstCombine, LICM, GVN, vectorizers and most others | |
| Loads | [`isDereferenceableAndAlignedInLoop`](../../llvm/lib/Analysis/Loads.cpp#L314), [`isSafeToLoadUnconditionally`](../../llvm/lib/Analysis/Loads.cpp#L467), [`FindAvailableLoadedValue`](../../llvm/lib/Analysis/Loads.cpp#L565) | can a load be executed early, and is its value already available? | JumpThreading, SROA, LICM, vectorizers | |
| CaptureTracking | [`PointerMayBeCaptured`](../../llvm/lib/Analysis/CaptureTracking.cpp#L214) | can a pointer escape, so unknown code may access it? | DSE, MemCpyOpt, LICM, BasicAA | |
| InstructionSimplify | [`simplifyInstructionWithOperands`](../../llvm/lib/Analysis/InstructionSimplify.cpp#L8157) | folds an instruction to an existing value without creating new ones | EarlyCSE, GVN, LoopInstSimplify, InstSimplify | |
| AliasSetTracker | [`AliasSetTracker::add`](../../llvm/lib/Analysis/AliasSetTracker.cpp#L316) | groups memory accesses that may overlap | LICM promotion, LoopVersioningLICM, LAA | |
| HashRecognize | [`HashRecognize::recognizeCRC`](../../llvm/lib/Analysis/HashRecognize.cpp#L518) | recognizes CRC-style polynomial loops | LoopIdiomRecognize | |
| MemoryLocation | [`MemoryLocation::get`](../../llvm/lib/Analysis/MemoryLocation.cpp#L36) | the (pointer, size, metadata) triple used in alias queries | every alias query | [alias-analysis](alias-analysis.md) |
| PHITransAddr | [`PHITransAddr::translateValue`](../../llvm/lib/Analysis/PHITransAddr.cpp#L329) | rewrites an address as it looks in a predecessor block, such as last iteration across a back edge | GVN load PRE, MemoryDependenceAnalysis, DSE | |
| MemorySSAUpdater | [`MemorySSAUpdater::insertUse`](../../llvm/lib/Analysis/MemorySSAUpdater.cpp#L353) | keeps MemorySSA valid while you edit IR | LICM, loop passes | [memory-ssa](memory-ssa.md) |
| DomTreeUpdater | [`DomTreeUpdater::deleteBB`](../../llvm/lib/Analysis/DomTreeUpdater.cpp#L63) | keeps dominator trees valid across CFG edits | SimplifyCFG, JumpThreading, loop passes | [dominator-tree](dominator-tree.md) |
| SCEVExpander | [`SCEVExpander::expandCodeFor`](../../llvm/lib/Transforms/Utils/ScalarEvolutionExpander.cpp#L1566) | turns a SCEV expression back into instructions | LoopLoadElimination, LSR, IndVarSimplify, vectorizer | [scalar-evolution](scalar-evolution.md) |
| SSAUpdater | [`SSAUpdater::GetValueInMiddleOfBlock`](../../llvm/lib/Transforms/Utils/SSAUpdater.cpp#L97) | builds the PHIs needed for a value with several definitions | GVN, LICM promotion, JumpThreading | |
| PredicateInfo | [`PredicateInfo`](../../llvm/lib/Transforms/Utils/PredicateInfo.cpp#L730) | renames values with facts from branches and assumes | SCCP, NewGVN | |
| SCEVDivision | [`SCEVDivision::divide`](../../llvm/lib/Analysis/ScalarEvolutionDivision.cpp#L54) | divides SCEV expressions | Delinearization | [delinearization](delinearization.md) |
| MemoryBuiltins | [`isRemovableAlloc`](../../llvm/lib/Analysis/MemoryBuiltins.cpp#L136) | recognizes allocation and free functions | InstCombine, GlobalOpt, Attributor | |
| ConstantFolding | [`ConstantFoldInstruction`](../../llvm/lib/Analysis/ConstantFolding.cpp#L1305) | evaluates instructions with constant operands | most simplifiers | |
| CodeMetrics | [`CodeMetrics::analyzeBasicBlock`](../../llvm/lib/Analysis/CodeMetrics.cpp#L129) | size estimate for code that would be duplicated | LoopUnroll, unswitch, rotate, vectorizers | |
| InlineCost | [`getInlineCost`](../../llvm/lib/Analysis/InlineCost.cpp#L3043) | cost of inlining a call | inliners | |
| VectorUtils | [`InterleavedAccessInfo::analyzeInterleaving`](../../llvm/lib/Analysis/VectorUtils.cpp#L1360) | groups accesses with a constant stride into interleave groups | LoopVectorize | |
| ConstraintSystem | [`ConstraintSystem::mayHaveSolution`](../../llvm/lib/Analysis/ConstraintSystem.cpp#L238) | solves systems of linear inequalities | ConstraintElimination | |

## How analyses depend on each other

Each solid arrow `A --> B` means that `run` of A directly calls `getResult` for B, verified in the source. A dashed arrow is a data dependency that is not a `getResult` call in that method. Node locations are the `run` methods.

### Control flow and frequency

```mermaid
flowchart TD
  LI["LoopAnalysis::run<br/>LoopInfo.cpp:1023"] --> DT["DominatorTreeAnalysis::run<br/>Dominators.cpp:336"]
  DF["DominanceFrontierAnalysis::run<br/>DominanceFrontier.cpp:38"] --> DT
  RI["RegionInfoAnalysis::run<br/>RegionInfo.cpp:186"] --> DT
  RI --> PDT["PostDominatorTreeAnalysis::run<br/>PostDominators.cpp:96"]
  BF["BlockFrequencyAnalysis::run<br/>BlockFrequencyInfo.cpp:299"] --> BP["BranchProbabilityAnalysis::run<br/>BranchProbabilityInfo.cpp:1237"]
  BF --> CY["CycleAnalysis::run<br/>CycleAnalysis.cpp:31"]
  BP --> CY
  BP --> DT
  BP --> PDT
```

The dominator tree is the root of most structural analyses. `LoopAnalysis` only needs it lazily, for irreducible control flow. `BranchProbabilityAnalysis` also asks for `TargetLibraryAnalysis` (not drawn).

### Scalar values

```mermaid
flowchart TD
  SE["ScalarEvolutionAnalysis::run<br/>ScalarEvolution.cpp:15135"] --> LI["LoopAnalysis<br/>LoopInfo.cpp:1023"]
  SE --> DT["DominatorTreeAnalysis<br/>Dominators.cpp:336"]
  SE --> AC["AssumptionAnalysis::run<br/>AssumptionCache.cpp:319"]
  SE --> TLI["TargetLibraryAnalysis::run<br/>TargetLibraryInfo.cpp:1617"]
  DB["DemandedBitsAnalysis::run<br/>DemandedBits.cpp:644"] --> AC
  DB --> DT
  LVI["LazyValueAnalysis::run<br/>LazyValueInfo.cpp:2033"] --> AC
  AC --> TTI["TargetIRAnalysis::run<br/>TargetTransformInfo.cpp:1723"]
```

Scalar evolution sits on loop structure and dominance, so a transform that changes loop shape must tell SE to forget what it knew. `iv-users` is not drawn: it receives these results ready-made from the loop pass manager.

### Memory

```mermaid
flowchart TD
  LAA["LoopAccessAnalysis::run<br/>LoopAccessAnalysis.cpp:4401"] --> AA["AAManager::run<br/>AliasAnalysis.cpp:886"]
  LAA --> SE["ScalarEvolutionAnalysis<br/>ScalarEvolution.cpp:15135"]
  LAA --> DT["DominatorTreeAnalysis<br/>Dominators.cpp:336"]
  DA["DependenceAnalysis::run<br/>DependenceAnalysis.cpp:104"] --> AA
  DA --> SE
  MSSA["MemorySSAAnalysis::run<br/>MemorySSA.cpp:2025"] --> AA
  MSSA --> DT
  MD["MemoryDependenceAnalysis::run<br/>MemoryDependenceAnalysis.cpp:1688"] --> AA
  MD --> DT
  DDG["DDGAnalysis::run<br/>DDG.cpp:304"] -.-> AA
  DDG -.-> SE
```

`LoopAccessAnalysis` also asks for `LoopAnalysis`, `TargetIRAnalysis`, `TargetLibraryAnalysis` and `AssumptionAnalysis`, `DependenceAnalysis` for `LoopAnalysis`, and `MemoryDependenceAnalysis` for `AssumptionAnalysis` and `TargetLibraryAnalysis`. The dashed DDG edges are results taken from `LoopStandardAnalysisResults` to build a `DependenceInfo`.

### Inside the alias analysis stack

```mermaid
flowchart TD
  P["buildDefaultAAPipeline<br/>PassBuilderPipelines.cpp:2460"] -.-> B["BasicAA<br/>PassBuilderPipelines.cpp:2473"]
  P -.-> S["ScopedNoAliasAA<br/>PassBuilderPipelines.cpp:2477"]
  P -.-> T["TypeBasedAA<br/>PassBuilderPipelines.cpp:2478"]
  P -.-> G["GlobalsAA<br/>PassBuilderPipelines.cpp:2485"]
  BR["BasicAA::run<br/>BasicAliasAnalysis.cpp:2196"] --> DT["DominatorTreeAnalysis<br/>Dominators.cpp:336"]
  GR["GlobalsAA::run<br/>GlobalsModRef.cpp:998"] --> CG["CallGraphAnalysis<br/>CallGraph.h:282"]
  SR["SCEVAA::run<br/>ScalarEvolutionAliasAnalysis.cpp:154"] --> SE["ScalarEvolutionAnalysis<br/>ScalarEvolution.cpp:15135"]
```

Dashed edges mean the builder registers that analysis into the `AAManager`, which queries them in registration order. Solid edges are `getResult` calls. `BasicAA` also asks for `TargetLibraryAnalysis` and `AssumptionAnalysis`. `SCEVAA` is not registered by the default builder.

### Module-level summaries

```mermaid
flowchart TD
  MS["ModuleSummaryIndexAnalysis::run<br/>ModuleSummaryAnalysis.cpp:1160"] --> PS["ProfileSummaryAnalysis::run<br/>ProfileSummaryInfo.cpp:244"]
  MS --> BF["BlockFrequencyAnalysis<br/>BlockFrequencyInfo.cpp:299"]
  MS --> SSL["StackSafetyAnalysis::run<br/>StackSafetyAnalysis.cpp:1044"]
  SSG["StackSafetyGlobalAnalysis::run<br/>StackSafetyAnalysis.cpp:1080"] --> SSL
  SSL --> SE["ScalarEvolutionAnalysis<br/>ScalarEvolution.cpp:15135"]
```

Module analyses reach function analyses through a proxy and then call `getResult` per function.
