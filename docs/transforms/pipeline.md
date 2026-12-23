# The middle-end pipeline, from a loop optimizer's point of view

The **middle end** is the list of passes that turn LLVM IR into better LLVM IR, before code generation. This page shows the order for
`-O2`/`-O3` without LTO (link-time optimization). Everything comes from
[`buildPerModuleDefaultPipeline`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L1661) and the functions it calls. Passes not relevant to
loops or memory are left out; [the catalog](catalog.md) has them all. Print the exact list with
`build/bin/opt -passes='default<O2>' -print-pipeline-passes -disable-output file.ll`.

## Diagram 1: The big phases

```mermaid
flowchart TD
  A["buildPerModuleDefaultPipeline<br/>PassBuilderPipelines.cpp:1661"] --> B["buildModuleSimplificationPipeline<br/>PassBuilderPipelines.cpp:1002"]
  A --> C["buildModuleOptimizationPipeline<br/>PassBuilderPipelines.cpp:1420"]
  B --> D["buildInlinerPipeline<br/>PassBuilderPipelines.cpp:1232"]
  D --> E["buildFunctionSimplificationPipeline<br/>PassBuilderPipelines.cpp:507"]
  C --> F["addVectorPasses<br/>PassBuilderPipelines.cpp:1252"]
```

*Solid arrows are direct calls. The inliner path shown is the default choice; line 1230 has an alternative module inliner.*

**Simplification** makes code small and regular (canonical), one function at a time alongside inlining. **Optimization** then does the
target-aware, size-increasing work: vectorizing and unrolling. Reductions in loads help both, but a transform that hides simple loop
structure usually belongs in the second phase.

## Diagram 2: Simplification phase

```mermaid
flowchart TD
  subgraph L1["Loop pass group 1, uses MemorySSA"]
    a["LoopInstSimplifyPass<br/>PassBuilderPipelines.cpp:590"] --> b["LoopSimplifyCFGPass<br/>PassBuilderPipelines.cpp:591"] --> c["LICMPass<br/>PassBuilderPipelines.cpp:599"] --> d["LoopRotatePass<br/>PassBuilderPipelines.cpp:603"] --> e["LICMPass again<br/>PassBuilderPipelines.cpp:605"] --> f["SimpleLoopUnswitchPass<br/>PassBuilderPipelines.cpp:608"]
  end
  subgraph L2["Loop pass group 2, no MemorySSA"]
    g["LoopIdiomRecognizePass<br/>PassBuilderPipelines.cpp:612"] --> h["IndVarSimplifyPass<br/>PassBuilderPipelines.cpp:613"] --> i["LoopDeletionPass<br/>PassBuilderPipelines.cpp:624"] --> j["LoopFullUnrollPass<br/>PassBuilderPipelines.cpp:633"]
  end
  subgraph M["Memory and scalar cleanup"]
    k["SROAPass<br/>PassBuilderPipelines.cpp:653"] --> l["MergedLoadStoreMotionPass<br/>PassBuilderPipelines.cpp:660"] --> m["GVNPass<br/>PassBuilderPipelines.cpp:664"] --> n["MemCpyOptPass<br/>PassBuilderPipelines.cpp:695"] --> o["DSEPass<br/>PassBuilderPipelines.cpp:697"]
  end
  f -->|"then SimplifyCFG, InstCombine"| g
  j --> k
```

*Arrows mean "runs before", not calls.*

The loop passes come in two groups because group 2 does not keep MemorySSA up to date, and every pass in a group must do so for any of them to
use it (the source comment above line 649 says this). GVN runs after the loop groups. That is where part of a load chain may already turn
into a PHI, as shown in [predictive-commoning](predictive-commoning.md).

## Diagram 3: Optimization phase

```mermaid
flowchart TD
  a["LoopRotatePass<br/>PassBuilderPipelines.cpp:1526"] --> b["LoopDeletionPass<br/>PassBuilderPipelines.cpp:1533"] --> c["LoopInterchangePass<br/>PassBuilderPipelines.cpp:1536"]
  c --> e["LoopDistributePass<br/>PassBuilderPipelines.cpp:1550"]
  c -.->|"only if PTO.LoopFusion"| d["LoopFusePass<br/>PassBuilderPipelines.cpp:1544"]
  d -.-> e
  e --> f["LoopVectorizePass<br/>PassBuilderPipelines.cpp:1255"]
  f --> g["LoopLoadEliminationPass<br/>PassBuilderPipelines.cpp:1301"]
  g --> h["SLPVectorizerPass<br/>PassBuilderPipelines.cpp:1356"]
  h --> i["VectorCombinePass<br/>PassBuilderPipelines.cpp:1362"]
  i --> j["LoopUnrollPass<br/>PassBuilderPipelines.cpp:1377"]
  j --> k["LICMPass<br/>PassBuilderPipelines.cpp:1410"]
  k --> l["LoopSinkPass<br/>PassBuilderPipelines.cpp:1564"]
```

*Arrows mean "runs before". Dashed = optional path.*

LoopLoadElimination sits just after the vectorizer and before unrolling, so that is the closest existing precedent for a predictive
commoning pass. Full LTO differs: its post-link pipeline unrolls right after vectorizing and does not add LoopLoadElimination
([`isFullLTOPostLink`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L1299)).

Defaults worth knowing in this tree:

| Pass | Default | Where |
|---|---|---|
| Loop interchange | scheduled | [`LoopInterchange`](../../llvm/include/llvm/Passes/PassBuilder.h#L69) is `true` |
| Loop fusion | not scheduled | [`LoopFusion`](../../llvm/include/llvm/Passes/PassBuilder.h#L72) is `false` |
| Loop distribution | scheduled, but acts only on request | comment above [`LoopDistributePass`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L1550) |
| NewGVN, loop flatten, unroll-and-jam | behind options | [`enable_newgvn`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L661), [`enable_loop_flatten`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L609), [`enable_unroll_and_jam`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L1373) |
| Loop strength reduction | not in the middle end; added by codegen | [`createLoopStrengthReducePass`](../../llvm/lib/CodeGen/TargetPassConfig.cpp#L715) |

## Diagram 4: Where you can plug in

```mermaid
flowchart LR
  a["invokeLateLoopOptimizationsEPCallbacks<br/>PassBuilderPipelines.cpp:622"] --> b["invokeLoopOptimizerEndEPCallbacks<br/>PassBuilderPipelines.cpp:639"]
  b --> c["invokeVectorizerStartEPCallbacks<br/>PassBuilderPipelines.cpp:1521"]
  c --> d["invokeVectorizerEndEPCallbacks<br/>PassBuilderPipelines.cpp:1558"]
```

*Arrows mean "runs before".*

An **extension point** is a hook where a target or plugin can add passes without editing the pipeline. The first two take loop passes, the last
two take function passes. While prototyping, run your pass alone with `opt -passes=...`, or attach it at `VectorizerEnd`. Hexagon attaches its
reuse pass at the loop-optimizer-end hook ([`HexagonVectorLoopCarriedReusePass`](../../llvm/lib/Target/Hexagon/HexagonTargetMachine.cpp#L190)).
`VectorizerEnd` comes after the late unroll, so it is not equivalent to the slot next to LoopLoadElimination.
