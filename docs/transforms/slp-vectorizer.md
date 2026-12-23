# SLPVectorizer

SLP (superword-level parallelism) vectorization looks for several *similar scalar instructions next to each other* and merges them into one vector instruction. Unlike [LoopVectorize](loop-vectorize.md) it needs no loop: it starts from a **seed** (for example, four stores to consecutive addresses) and walks *up* the operands, building a tree of bundles. A **bundle** is a group of scalars that would become one vector. The pass compares the cost of the tree with the scalar code, and rewrites it if the vector form is cheaper.

| | |
|---|---|
| `opt -passes=` name | `slp-vectorizer` |
| Entry point | [`SLPVectorizerPass::run`](../../llvm/lib/Transforms/Vectorize/SLPVectorizer.cpp#L32542) |
| Main files | [SLPVectorizer.cpp](../../llvm/lib/Transforms/Vectorize/SLPVectorizer.cpp) (40k lines), helpers in `SLPVectorizer/` next to it |
| Pass kind | Function pass, works block by block |
| Default pipeline | In `addVectorPasses`, after LoopVectorize: [`SLPVectorizerPass`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L1356), if [`SLPVectorization`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L1355) is set. `default<O2>` and above set it ([`SLPVectorization`](../../llvm/lib/Passes/PassBuilder.cpp#L2129)) |

This page maps the main path. It was written from outlines and selected functions, not a full read of the file.

## Diagram 1: High-level architecture

```mermaid
flowchart TD
  P["SLPVectorizerPass::runImpl<br/>SLPVectorizer.cpp:32568"]
  B["BoUpSLP: bottom-up tree builder<br/>SLPVectorizer.cpp:198"]
  TE["TreeEntry: one bundle<br/>SLPVectorizer.cpp:2813"]
  BS["BlockScheduling: can the bundle be scheduled together<br/>SLPVectorizer.cpp:4774"]
  LS["LoadsState: how loads can be vectorized<br/>SLPVectorizer.cpp:221"]
  HR["HorizontalReduction<br/>SLPVectorizer.cpp:34192"]
  SC["StoreChainContext<br/>SLPVectorizer.cpp:33026"]
  SI["ShuffleInstructionBuilder<br/>SLPVectorizer.cpp:24839"]
  P --> B
  P -.->|"store seeds"| SC
  P -.->|"reduction seeds"| HR
  B -.->|"owns a tree of"| TE
  B -.->|"one per basic block"| BS
  B -.->|"classifies loads as"| LS
  B -.->|"emits shuffles with"| SI
```
*Solid: direct construction. Dashed: used by or owned by.*

`SLPVectorizerPass` finds seeds. `BoUpSLP` does the hard work for one seed: build, price, emit. Each `TreeEntry` has a state: either it is vectorized in some form, or it is a **gather**, meaning the scalars stay scalar and are packed into a vector one by one (slow). `BlockScheduling` checks that all scalars in a bundle can be moved next to each other without breaking a dependence.

## Diagram 2: Execution flow

### Diagram 2a: Seeds, per basic block

```mermaid
flowchart TD
  A["SLPVectorizerPass::run<br/>SLPVectorizer.cpp:32542"] --> B["runImpl<br/>SLPVectorizer.cpp:32568"]
  B --> C["collectSeedInstructions<br/>SLPVectorizer.cpp:33885"]
  B --> S["vectorizeStoreChains<br/>SLPVectorizer.cpp:40235"]
  B --> V["tryToVectorizeList for void calls<br/>SLPVectorizer.cpp:33933"]
  B --> R["vectorizeChainsInBlock: PHIs, reductions, compares<br/>SLPVectorizer.cpp:39464"]
  B --> G["vectorizeGEPIndices<br/>SLPVectorizer.cpp:40124"]
  B --> O["optimizeGatherSequence<br/>SLPVectorizer.cpp:29981"]
  S --> SS["vectorizeStores<br/>SLPVectorizer.cpp:33626"]
  SS --> V1["vectorizeOneVF<br/>SLPVectorizer.cpp:33408"]
  V1 -.->|"callback"| CH["vectorizeStoreChain<br/>SLPVectorizer.cpp:32765"]
  CH --> CI["vectorizeStoreChainImpl<br/>SLPVectorizer.cpp:32849"]
```
*Solid: direct call. Dashed: call through a lambda. Calls from `runImpl` sit inside its lambdas.*

Blocks are visited in post order (a block's successors come first, so roughly bottom to top). Stores are the best seeds, because consecutive stores prove that a vector is wanted. PHI nodes in a block are also collected as seeds. Clean-up of redundant packing code runs once at the end, only if something changed.

### Diagram 2b: What happens to one seed

```mermaid
sequenceDiagram
  participant S as vectorizeStoreChainImpl
  participant R as BoUpSLP
  S->>R: buildTree (32945)
  R->>R: buildTreeRec (9021), recursive over operands
  S->>R: isTreeTinyAndNotFullyVectorizable (32947)
  S->>R: reorderTopToBottom and reorderBottomToTop (32955)
  S->>R: transformNodes (32960)
  S->>R: computeMinimumValueSizes (32961)
  S->>R: calculateTreeCostAndTrimNonProfitable (32963)
  S->>R: buildExternalUses (32964)
  S->>R: getTreeCost (32969)
  Note over S,R: only if the cost is below the threshold
  S->>R: vectorizeTree (33014)
  R->>R: scheduleBlock (28734), then emit each TreeEntry
```
*Every arrow is a direct call; numbers are lines in SLPVectorizer.cpp.*

The same recipe is repeated for lists ([`tryToVectorizeList`](../../llvm/lib/Transforms/Vectorize/SLPVectorizer.cpp#L33933)). *Reordering* picks a lane order that avoids shuffles. `computeMinimumValueSizes` narrows integers when high bits are unused. *External uses* are scalars still needed outside the tree; each one costs an `extractelement`. No IR is modified before `vectorizeTree`.

## Diagram 3: Decision flow

### Diagram 3a: Building a bundle

```mermaid
flowchart TD
  A["buildTreeRec gets a list of scalars<br/>SLPVectorizer.cpp:13128"] --> B{"getScalarsVectorizationLegality is OK<br/>SLPVectorizer.cpp:13194"}
  B -->|"no"| G["newGatherTreeEntry: pack scalars<br/>SLPVectorizer.cpp:3375"]
  B -->|"yes"| D{"tryToFindDuplicates OK<br/>SLPVectorizer.cpp:10422"}
  D -->|"no"| G
  D -->|"yes"| E{"getScalarsVectorizationState<br/>SLPVectorizer.cpp:9803"}
  E -->|"NeedToGather"| G
  E -->|"vectorizable"| F{"tryScheduleBundle succeeds<br/>SLPVectorizer.cpp:30168"}
  F -->|"no"| G
  F -->|"yes"| H["Vectorized TreeEntry, recurse into operands"]
```
*Arrows are control flow. Attempts to split a node in two are omitted.*

A failed check does not abort the tree. It only turns that bundle into a gather, whose cost may later sink the whole tree. Scheduling fails, for example, when a may-alias store sits between two loads. For stores, SLP can then retry with **runtime alias checks**, which duplicates the block (option `slp-vectorize-with-runtime-alias-checks`, on by default).

### Diagram 3b: Loads and profitability

```mermaid
flowchart TD
  L{"canVectorizeLoads<br/>SLPVectorizer.cpp:6754"} -->|"consecutive"| V["LoadsState Vectorize: one wide load"]
  L -->|"other profitable pattern"| M["Strided, compressed, blended or masked gather"]
  L -->|"no pattern"| G["LoadsState Gather: scalar loads"]
  V --> T{"isTreeTinyAndNotFullyVectorizable<br/>SLPVectorizer.cpp:19733"}
  M --> T
  G --> T
  T -->|"yes"| X["Give up on this seed and size"]
  T -->|"no"| C{"Cost below minus getCostThreshold<br/>SLPVectorizer.cpp:33002"}
  C -->|"no"| X
  C -->|"yes"| Y["vectorizeTree<br/>SLPVectorizer.cpp:33014"]
```
*Arrows are control flow.*

Costs are differences: negative means the vector version is cheaper. The default threshold is 0 ([`getCostThreshold`](../../llvm/lib/Transforms/Vectorize/SLPVectorizer.cpp#L626)), so any strict gain is enough. A loop of consecutive scalar loads is the ideal case. Loads in an order such as `a[1], a[0]` are still fine, at the price of a shuffle.

## Diagram 4: Dependencies

```mermaid
flowchart LR
  S["SLPVectorizerPass::run<br/>SLPVectorizer.cpp:32542"]
  S --> SE["ScalarEvolutionAnalysis: pointer distances"]
  S --> TTI["TargetIRAnalysis: all costs"]
  S --> AA["AAManager: scheduling dependences"]
  S --> LI["LoopAnalysis"]
  S --> DT["DominatorTreeAnalysis"]
  S --> AC["AssumptionAnalysis"]
  S --> DB["DemandedBitsAnalysis: narrower integers"]
  S --> OR["OptimizationRemarkEmitterAnalysis"]
  S -.->|"cached only"| TLI["TargetLibraryAnalysis"]
```
*Solid: `AM.getResult`. Dashed: used only if already cached.*

**Preserved when IR changed:** all CFG analyses, normally. If runtime alias checks added blocks, only `DominatorTreeAnalysis` is preserved. ScalarEvolution, alias results and MemorySSA are not listed as preserved. See [target-transform-info](../analysis/target-transform-info.md), [scalar-evolution](../analysis/scalar-evolution.md) and [demanded-bits](../analysis/demanded-bits.md).

## Diagram 5: IR transformation

Before (`b[k] = a[k] + 7` for k = 0..3, written out by hand):

```llvm
define void @add4(ptr noalias %a, ptr noalias %b) {
entry:
  %a1 = getelementptr inbounds i32, ptr %a, i64 1
  %a2 = getelementptr inbounds i32, ptr %a, i64 2
  %a3 = getelementptr inbounds i32, ptr %a, i64 3
  %l0 = load i32, ptr %a, align 4
  %l1 = load i32, ptr %a1, align 4
  %l2 = load i32, ptr %a2, align 4
  %l3 = load i32, ptr %a3, align 4
  %s0 = add i32 %l0, 7
  %s1 = add i32 %l1, 7
  %s2 = add i32 %l2, 7
  %s3 = add i32 %l3, 7
  %b1 = getelementptr inbounds i32, ptr %b, i64 1
  %b2 = getelementptr inbounds i32, ptr %b, i64 2
  %b3 = getelementptr inbounds i32, ptr %b, i64 3
  store i32 %s0, ptr %b, align 4
  store i32 %s1, ptr %b1, align 4
  store i32 %s2, ptr %b2, align 4
  store i32 %s3, ptr %b3, align 4
  ret void
}
```

After `build/bin/opt -passes=slp-vectorizer -pass-remarks=slp-vectorizer -S pair4.ll` for x86-64 (module header trimmed). The remark says "Stores SLP vectorized with cost -9 and with tree size 4".

```llvm
define void @add4(ptr noalias %a, ptr noalias %b) {
entry:
  %0 = load <4 x i32>, ptr %a, align 4
  %1 = add <4 x i32> %0, splat (i32 7)
  store <4 x i32> %1, ptr %b, align 4
  ret void
}
```

```mermaid
flowchart BT
  S["Seed bundle: 4 stores, becomes one vector store"] --> A["Bundle: 4 adds, becomes one vector add"]
  A --> L["Bundle: 4 loads, becomes one vector load"]
  A --> C["Bundle: constant 7 four times, becomes a splat"]
```
*Arrows point from a bundle to its operands: the direction in which the tree is built.*

Four bundles form the tree, hence "tree size 4". Construction starts at the stores and stops at the loads. Everything is a perfect match, so no gathers or extracts are needed.

## Relevance to predictive commoning

- **Replacing one load of a consecutive group with a PHI hurts SLP.** Tested: a loop with step 4 computing `b[i+k] = a[i+k] + a[i+k+1]` for k = 0..3. The original gets two wide loads and cost **-18**. After commoning `a[i]` by hand into a PHI fed by `a[i+4]`, SLP still fires, but at cost **-8**: the bundle `{phi, a[i+1], a[i+2], a[i+3]}` needs an `insertelement` and shuffles, and the scalar load of `a[i+4]` remains.
- So running commoning *after* SLP is safer. If it must run before, treat groups of consecutive loads feeding consecutive stores as poor candidates.
- Header PHIs are SLP seeds too (`vectorizeChainsInBlock`). Several parallel commoning chains could be merged into a vector PHI; this was not tested here.
- [`canVectorizeLoads`](../../llvm/lib/Transforms/Vectorize/SLPVectorizer.cpp#L6754) belongs to `BoUpSLP`, a class local to this file. For "are these two loads N elements apart?", use ScalarEvolution or [LoopAccessAnalysis](../analysis/loop-access-analysis.md) instead.

## Key source locations

| Function | Role |
|---|---|
| [`SLPVectorizerPass::runImpl`](../../llvm/lib/Transforms/Vectorize/SLPVectorizer.cpp#L32568) | Visits blocks, tries each kind of seed |
| [`collectSeedInstructions`](../../llvm/lib/Transforms/Vectorize/SLPVectorizer.cpp#L33885) | Collects stores, GEPs, void calls |
| [`vectorizeStoreChains`](../../llvm/lib/Transforms/Vectorize/SLPVectorizer.cpp#L40235) | Sorts and groups stores |
| [`vectorizeStoreChainImpl`](../../llvm/lib/Transforms/Vectorize/SLPVectorizer.cpp#L32849) | Build, price and emit for one store chain |
| [`vectorizeChainsInBlock`](../../llvm/lib/Transforms/Vectorize/SLPVectorizer.cpp#L39464) | PHI, reduction and compare seeds |
| [`BoUpSLP::buildTreeRec`](../../llvm/lib/Transforms/Vectorize/SLPVectorizer.cpp#L13128) | Recursive tree construction |
| [`getScalarsVectorizationState`](../../llvm/lib/Transforms/Vectorize/SLPVectorizer.cpp#L9803) | Per-opcode "vectorize or gather" choice |
| [`tryScheduleBundle`](../../llvm/lib/Transforms/Vectorize/SLPVectorizer.cpp#L30168) | Dependence check for a bundle |
| [`calculateTreeCostAndTrimNonProfitable`](../../llvm/lib/Transforms/Vectorize/SLPVectorizer.cpp#L20931) | Tree cost; turns bad subtrees into gathers |
| [`BoUpSLP::getTreeCost`](../../llvm/lib/Transforms/Vectorize/SLPVectorizer.cpp#L21928) | Adds external uses, spills, final heuristics |
| [`BoUpSLP::vectorizeTree`](../../llvm/lib/Transforms/Vectorize/SLPVectorizer.cpp#L26119) | Emits IR for one tree entry |
