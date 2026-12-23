# LoopVersioningLICM

LICM (loop-invariant code motion) cannot hoist a load whose address does not change inside a loop if a store in that loop *might* write the same memory. This pass makes two copies of such a loop, guarded by a runtime overlap check. In the copy taken when nothing overlaps, memory accesses get `noalias` metadata, so a later LICM run can move them out. The pass itself hoists nothing.

| Item | Value |
|---|---|
| `opt -passes=` name | `loop-versioning-licm` |
| Entry point | [`LoopVersioningLICMPass::run`](../../llvm/lib/Transforms/Scalar/LoopVersioningLICM.cpp#L538) |
| Main files | `LoopVersioningLICM.cpp`, `Transforms/Utils/LoopVersioning.cpp` |
| Pass kind | loop |
| Default pipeline | Off by default. [`enable_loop_versioning_licm`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L1489) (flag [`enable-loop-versioning-licm`](../../llvm/lib/Passes/PassesOptions.td#L56)) adds it in the module optimization pipeline, followed by LICM |

## Diagram 1: High-level architecture

```mermaid
flowchart LR
  P["LoopVersioningLICMPass::run<br/>LoopVersioningLICM.cpp:538"] --> C["LoopVersioningLICM::run<br/>LoopVersioningLICM.cpp:505"]
  C --> L["isLegalForVersioning<br/>LoopVersioningLICM.cpp:452"]
  L --> S["legalLoopStructure<br/>LoopVersioningLICM.cpp:158"]
  L --> I["legalLoopInstructions<br/>LoopVersioningLICM.cpp:359"]
  L --> M["legalLoopMemoryAccesses<br/>LoopVersioningLICM.cpp:209"]
  I -.-> LAA["LoopAccessInfo runtime checks"]
  M -.-> AST["AliasSetTracker"]
  C --> V["LoopVersioning::versionLoop<br/>LoopVersioning.cpp:54"]
  C --> A["annotateLoopWithNoAlias<br/>LoopVersioning.cpp:246"]
```

Legend: solid = direct call; dashed = data used by the caller.

The pass is small: three legality checks, then two calls into the shared `LoopVersioning` utility that does the cloning and tagging. See [loop-versioning](loop-versioning.md) for that utility.

## Diagram 2: Execution flow

```mermaid
sequenceDiagram
  participant P as LoopVersioningLICMPass
  participant C as LoopVersioningLICM
  participant L as LoopAccessInfoManager
  participant V as LoopVersioning
  P->>C: run(DT)
  C->>C: hasLICMVersioningTransformation
  C->>C: isLegalForVersioning
  C->>L: getInfo(loop, AllowPartial)
  L-->>C: runtime pointer checks
  C->>V: construct with the checks
  C->>V: versionLoop
  C->>C: addStringMetadataToLoop on both copies
  C->>V: annotateLoopWithNoAlias
```

[`LoopAccessInfo`](../analysis/loop-access-analysis.md) is requested only inside `legalLoopInstructions`, after the cheap structural checks have passed. Both copies are tagged `llvm.loop.licm_versioning.disable` so that the pass never processes them again.

## Diagram 3: Decision flow

```mermaid
flowchart TD
  A["run: disabled by metadata?"] -->|yes| X["return false"]
  A -->|no| B["isLoopAlreadyVisited:440"]
  B -->|yes| X
  B -->|no| S["legalLoopStructure:158<br/>simplify form, innermost, one backedge,<br/>exit is the latch, not parallel,<br/>depth &le; 2, trip count computable"]
  S -->|fail| X
  S --> I["legalLoopInstructions:359<br/>LAA has checks, every instruction safe,<br/>checks &le; threshold"]
  I -->|fail| X
  I --> R["at least one invariant access,<br/>at least one store"]
  R -->|fail| X
  R --> T["invariant accesses &ge; 25 percent<br/>of loads and stores"]
  T -->|fail| X
  T --> M["legalLoopMemoryAccesses:209<br/>no must-alias set, a mod and a may-alias set"]
  M -->|fail| X
  M --> Y["version the loop"]
```

Arrows here are control flow. Line numbers are in `LoopVersioningLICM.cpp`.

"Safe" in [`instructionSafeForVersioning`](../../llvm/lib/Transforms/Scalar/LoopVersioningLICM.cpp#L287) means: only simple (not volatile, not atomic) loads and stores, nothing that may throw, and calls only if they are not convergent or `noduplicate`, will return, and touch only inaccessible memory. Every store pointer must appear in the runtime check list, otherwise it could not be marked `noalias`. The profitability knobs are `licm-versioning-invariant-threshold` (25) and `licm-versioning-max-depth-threshold` (2) ([`licm-versioning-invariant-threshold`](../../llvm/lib/Transforms/Scalar/ScalarOptions.td#L454)).

## Diagram 4: Dependencies

```mermaid
flowchart LR
  P["LoopVersioningLICM"] -.-> AA["AliasAnalysis"]
  P -.-> SE["ScalarEvolution"]
  P -.-> LAA["LoopAccessInfoManager"]
  P -.-> LI["LoopInfo and DominatorTree"]
  P --> V["LoopVersioning"]
  P -.-> ORE["OptimizationRemarkEmitter"]
  P -.-> K["getLoopPassPreservedAnalyses<br/>LoopAnalysisManager.cpp:141"]
```

Legend: solid = direct use of the utility's methods; dashed = analysis input or result.

When it changes something it preserves DominatorTree, LoopInfo, ScalarEvolution and the loop analysis proxy. It does **not** preserve [MemorySSA](../analysis/memory-ssa.md): running it inside `loop-mssa(...)` aborts with "contains a pass that does not preserve MemorySSA". The pipeline therefore runs it in a plain loop adaptor and runs [LICM](licm.md) separately.

## Diagram 5: IR transformation

Command: `build/bin/opt -passes='function(loop(loop-versioning-licm),loop-mssa(licm))' -S v.ll`

Input:

```llvm
define void @f(ptr %a, ptr %b, i64 %n) {
entry:
  br label %loop
loop:
  %i = phi i64 [ 0, %entry ], [ %i.next, %loop ]
  %x = load i32, ptr %b, align 4
  %p = getelementptr inbounds i32, ptr %a, i64 %i
  store i32 %x, ptr %p, align 4
  %i.next = add nuw nsw i64 %i, 1
  %c = icmp slt i64 %i.next, %n
  br i1 %c, label %loop, label %exit
exit:
  ret void
}
```

Real output (declarations, attributes, metadata and trailing exit blocks trimmed):

```llvm
loop.lver.check:
  %smax = call i64 @llvm.smax.i64(i64 %n, i64 1)
  %0 = shl i64 %smax, 2
  %scevgep = getelementptr i8, ptr %a, i64 %0
  %scevgep1 = getelementptr i8, ptr %b, i64 4
  %bound0 = icmp ult ptr %a, %scevgep1
  %bound1 = icmp ult ptr %b, %scevgep
  %found.conflict = and i1 %bound0, %bound1
  br i1 %found.conflict, label %loop.ph.lver.orig, label %loop.ph

loop.lver.orig:                                   ; unchanged copy, reloads %b every time
  %x.lver.orig = load i32, ptr %b, align 4
  store i32 %x.lver.orig, ptr %p.lver.orig, align 4

loop.ph:
  %x = load i32, ptr %b, align 4, !alias.scope !2   ; hoisted by LICM
  br label %loop

loop:
  %i = phi i64 [ 0, %loop.ph ], [ %i.next, %loop ]
  %p = getelementptr inbounds i32, ptr %a, i64 %i
  store i32 %x, ptr %p, align 4, !alias.scope !5, !noalias !2
```

```mermaid
flowchart TD
  C["runtime overlap check"] -->|may overlap| O["original loop: load each iteration"]
  C -->|disjoint| N["noalias copy: load once in preheader"]
```

The load of `%b` was executed `n` times; in the no-overlap copy it is executed once. The cost is a duplicated loop body plus the check.

## Relevance to predictive commoning

Same recipe you may want: predictive commoning also needs proof that no store clobbers a value carried across iterations. When static analysis cannot prove it, `LoopAccessInfo` runtime checks plus `LoopVersioning` give you that proof at run time. [loop-load-elimination](loop-load-elimination.md) is the closer precedent (forwards values across iterations with versioning). Watch out for code size, and for MemorySSA preservation if your pass runs in a `loop-mssa` manager.

## Key source locations

| Function | Location | Role |
|---|---|---|
| [`LoopVersioningLICMPass::run`](../../llvm/lib/Transforms/Scalar/LoopVersioningLICM.cpp#L538) | Scalar | pass entry |
| [`legalLoopStructure`](../../llvm/lib/Transforms/Scalar/LoopVersioningLICM.cpp#L158) | Scalar | loop shape and trip count |
| [`legalLoopMemoryAccesses`](../../llvm/lib/Transforms/Scalar/LoopVersioningLICM.cpp#L209) | Scalar | alias set checks |
| [`instructionSafeForVersioning`](../../llvm/lib/Transforms/Scalar/LoopVersioningLICM.cpp#L287) | Scalar | per-instruction legality |
| [`legalLoopInstructions`](../../llvm/lib/Transforms/Scalar/LoopVersioningLICM.cpp#L359) | Scalar | runtime checks, invariant ratio |
| [`isLegalForVersioning`](../../llvm/lib/Transforms/Scalar/LoopVersioningLICM.cpp#L452) | Scalar | combines the checks |
| [`versionLoop`](../../llvm/lib/Transforms/Utils/LoopVersioning.cpp#L54) | Utils | clone and branch on checks |
| [`annotateLoopWithNoAlias`](../../llvm/lib/Transforms/Utils/LoopVersioning.cpp#L246) | Utils | add alias scopes |
