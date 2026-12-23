# LoadStoreVectorizer

The LoadStoreVectorizer (LSV) merges *scalar loads or stores to neighbouring addresses in the same basic block* into one wider memory access. It does not vectorize arithmetic: after a wide load it immediately extracts the scalars again. That is valuable on GPUs, where one 128-bit load is much cheaper than four 32-bit loads. It is a direct "reduce the number of load instructions" pass, but only within one block and one iteration.

| | |
|---|---|
| `opt -passes=` name | `load-store-vectorizer` |
| Entry point | [`LoadStoreVectorizerPass::run`](../../llvm/lib/Transforms/Vectorize/LoadStoreVectorizer.cpp#L437) |
| Main file | [LoadStoreVectorizer.cpp](../../llvm/lib/Transforms/Vectorize/LoadStoreVectorizer.cpp) |
| Pass kind | Function pass |
| Default pipeline | **Not in the default -O2/-O3 pipeline.** GPU-style targets add it during code generation: [`createLoadStoreVectorizerPass`](../../llvm/lib/Target/AMDGPU/AMDGPUTargetMachine.cpp#L1494) (AMDGPU), [`createLoadStoreVectorizerPass`](../../llvm/lib/Target/NVPTX/NVPTXTargetMachine.cpp#L282) (NVPTX), [`createLoadStoreVectorizerPass`](../../llvm/lib/Target/PISA/PISATargetMachine.cpp#L214) (PISA) |

## Diagram 1: High-level architecture

```mermaid
flowchart TD
  P["LoadStoreVectorizerPass::run<br/>LoadStoreVectorizer.cpp:437"]
  LP["LoadStoreVectorizerLegacyPass<br/>LoadStoreVectorizer.cpp:379"]
  V["Vectorizer: all the logic<br/>LoadStoreVectorizer.cpp:239"]
  EC["Equivalence class: same base object, address space, element size, load or store<br/>LoadStoreVectorizer.cpp:1746 collectEquivalenceClasses"]
  CH["Chain: list of ChainElem<br/>LoadStoreVectorizer.cpp:157"]
  P --> V
  LP --> V
  V -.->|"groups accesses into"| EC
  EC -.->|"split by constant offset into"| CH
```
*Solid: direct construction and `run()`. Dashed: data relationship.*

There are two thin wrappers (new and legacy pass manager) around one class. The core data type is the **chain**: a list of (instruction, byte offset from the first one) pairs. Everything after chain creation is cutting chains into smaller pieces until each piece is safe and legal to merge.

## Diagram 2: Execution flow

```mermaid
flowchart TD
  R["Vectorizer::run<br/>LoadStoreVectorizer.cpp:455"] --> PB["runOnPseudoBB<br/>LoadStoreVectorizer.cpp:507"]
  PB --> CE["collectEquivalenceClasses<br/>LoadStoreVectorizer.cpp:1746"]
  CE --> ME["mergeEquivalenceClasses<br/>LoadStoreVectorizer.cpp:1631"]
  PB --> RE["runOnEquivalenceClass<br/>LoadStoreVectorizer.cpp:526"]
  RE --> GC["gatherChains<br/>LoadStoreVectorizer.cpp:1827"]
  GC --> CO["getConstantOffset<br/>LoadStoreVectorizer.cpp:1908"]
  RE --> RC["runOnChain<br/>LoadStoreVectorizer.cpp:545"]
  RC --> S1["splitChainByMayAliasInstrs<br/>LoadStoreVectorizer.cpp:565"]
  RC --> S2["splitChainByContiguity<br/>LoadStoreVectorizer.cpp:651"]
  RC --> S3["splitChainByAlignment<br/>LoadStoreVectorizer.cpp:824"]
  RC --> VC["vectorizeChain<br/>LoadStoreVectorizer.cpp:1081"]
  R --> DE["deleteExtraElements<br/>LoadStoreVectorizer.cpp:2048"]
```
*All arrows are direct calls.*

A **pseudo basic block** is a stretch of a block in which every instruction is guaranteed to reach the next one. A call that might exit the program ends the stretch, because a load after it must not be moved before it. Within a stretch, accesses are grouped, ordered by known constant distance, split three times, and merged. The old scalar instructions are deleted after the whole block is processed.

## Diagram 3: Decision flow

### Diagram 3a: Which accesses can share a chain

```mermaid
flowchart TD
  A{"isSimple: not volatile, not atomic<br/>LoadStoreVectorizer.cpp:1770"} -->|"no"| X["Ignore this access"]
  A -->|"yes"| B{"isLegalToVectorizeLoad or Store on target<br/>LoadStoreVectorizer.cpp:1773"}
  B -->|"no"| X
  B -->|"yes"| C{"Power-of-two element, whole bytes, at most half a vector register"}
  C -->|"no"| X
  C -->|"yes"| D{"getConstantOffset to a chain leader is known<br/>LoadStoreVectorizer.cpp:1874"}
  D -->|"no"| N["Start a new chain"]
  D -->|"yes"| E["Append to that chain"]
```
*Arrows are control flow.*

`getConstantOffset` first strips constant GEP offsets, then asks SCEV for the pointer difference, then tries special patterns with add/zext/select indices. Each access is compared with at most 64 recent chain leaders ([`MaxChainsToTry`](../../llvm/lib/Transforms/Vectorize/LoadStoreVectorizer.cpp#L1868)) to keep compile time down.

### Diagram 3b: Splitting and merging a chain

```mermaid
flowchart TD
  A{"isSafeToMove: no aliasing access in between<br/>LoadStoreVectorizer.cpp:1265"} -->|"no"| S["Cut the chain here"]
  A -->|"yes"| B{"Contiguous addresses, or a small gap the target can mask<br/>LoadStoreVectorizer.cpp:651 splitChainByContiguity"}
  B -->|"no"| S
  B -->|"yes"| C{"getLoadVectorFactor or getStoreVectorFactor accepts the size<br/>LoadStoreVectorizer.cpp:847"}
  C -->|"no"| T["Try a shorter prefix"]
  C -->|"yes"| D{"accessIsAllowedAndFast for this alignment<br/>LoadStoreVectorizer.cpp:1955"}
  D -->|"no"| T
  D -->|"yes"| E{"isLegalToVectorizeLoadChain or StoreChain<br/>LoadStoreVectorizer.cpp:1028"}
  E -->|"no"| T
  E -->|"yes"| V["vectorizeChain<br/>LoadStoreVectorizer.cpp:1081"]
```
*Arrows are control flow. Single-element pieces are dropped.*

Loads are moved *up* to the first load of the chain; stores are moved *down* to the last store. So the alias test asks whether something between them could write (for loads) or read/write (for stores) the same memory. Alignment is the most common reason for rejection. There is no cost comparison with the scalar form: if the target says "legal and fast", it merges.

## Diagram 4: Dependencies

```mermaid
flowchart LR
  L["LoadStoreVectorizerPass::run<br/>LoadStoreVectorizer.cpp:437"]
  L --> AA["AAManager: is moving an access safe"]
  L --> SE["ScalarEvolutionAnalysis: distance between pointers"]
  L --> TTI["TargetIRAnalysis: widths, alignment, legality"]
  L --> DT["DominatorTreeAnalysis"]
  L --> AC["AssumptionAnalysis: known bits of indices"]
```
*Solid: `AM.getResult`.*

**Preserved when IR changed:** CFG analyses only. The pass does nothing in functions marked `noimplicitfloat`. Alias queries are batched (`BatchAAResults`), which is safe because the IR does not change while one chain is being split. See [alias-analysis](../analysis/alias-analysis.md) and [scalar-evolution](../analysis/scalar-evolution.md).

## Diagram 5: IR transformation

Before (NVPTX, sum of four neighbouring floats):

```llvm
define float @sum4(ptr addrspace(1) align 16 %a) {
entry:
  %p1 = getelementptr inbounds float, ptr addrspace(1) %a, i64 1
  %p2 = getelementptr inbounds float, ptr addrspace(1) %a, i64 2
  %p3 = getelementptr inbounds float, ptr addrspace(1) %a, i64 3
  %l0 = load float, ptr addrspace(1) %a, align 16
  %l1 = load float, ptr addrspace(1) %p1, align 4
  %l2 = load float, ptr addrspace(1) %p2, align 8
  %l3 = load float, ptr addrspace(1) %p3, align 4
  %s0 = fadd float %l0, %l1
  %s1 = fadd float %s0, %l2
  %s2 = fadd float %s1, %l3
  ret float %s2
}
```

After `build/bin/opt -passes=load-store-vectorizer -S loads.ll` with `target triple = "nvptx64-nvidia-cuda"` (module header trimmed):

```llvm
define float @sum4(ptr addrspace(1) align 16 %a) {
entry:
  %0 = load <4 x float>, ptr addrspace(1) %a, align 16
  %l01 = extractelement <4 x float> %0, i64 0
  %l12 = extractelement <4 x float> %0, i64 1
  %l23 = extractelement <4 x float> %0, i64 2
  %l34 = extractelement <4 x float> %0, i64 3
  %s0 = fadd float %l01, %l12
  %s1 = fadd float %s0, %l23
  %s2 = fadd float %s1, %l34
  ret float %s2
}
```

```mermaid
flowchart LR
  A["4 loads of 4 bytes"] --> B["1 load of 16 bytes"]
  B --> C["4 extractelement"]
  C --> D["fadd chain, unchanged"]
```
*Arrows show replacement and data flow.*

Four loads became one; the arithmetic is still scalar. The same input also merges when run by hand for x86-64, but no default x86 pipeline runs this pass. With a store through a pointer that may alias placed between two loads, the loads are left alone (also tested).

## Relevance to predictive commoning

- **Same goal, different direction.** LSV removes loads by merging *neighbours in one iteration*. Predictive commoning removes loads by reusing values *across iterations*. LSV never looks at the backedge.
- **They can compete.** Tested on NVPTX: a loop with step 2 loading `a[i]`, `a[i+1]`, `a[i+2]`. The original becomes one `<2 x float>` load plus one scalar load (2 loads). With `a[i]` commoned by hand, `a[i+1]` and `a[i+2]` remain as two scalar loads (also 2), since that pair is only 4-byte aligned. Commoning gained nothing.
- **Reusable idea:** the leader-plus-constant-offset grouping in `gatherChains` / `getConstantOffset` is close to the "group references by distance" step of predictive commoning. The code is private to this file, though, and needs offsets in *iterations* instead of bytes; dividing by the SCEV step gives you that.
- On AMDGPU and NVPTX, consider the target's preferred load width before breaking up a group of neighbouring loads.

## Key source locations

| Function | Role |
|---|---|
| [`Vectorizer::run`](../../llvm/lib/Transforms/Vectorize/LoadStoreVectorizer.cpp#L455) | Splits blocks into pseudo blocks, deletes old accesses |
| [`collectEquivalenceClasses`](../../llvm/lib/Transforms/Vectorize/LoadStoreVectorizer.cpp#L1746) | Filters and groups loads/stores |
| [`gatherChains`](../../llvm/lib/Transforms/Vectorize/LoadStoreVectorizer.cpp#L1827) | Builds chains with constant offsets |
| [`getConstantOffset`](../../llvm/lib/Transforms/Vectorize/LoadStoreVectorizer.cpp#L1908) | Pointer distance: GEPs, then SCEV, then patterns |
| [`splitChainByMayAliasInstrs`](../../llvm/lib/Transforms/Vectorize/LoadStoreVectorizer.cpp#L565) | Safety with respect to other memory accesses |
| [`splitChainByContiguity`](../../llvm/lib/Transforms/Vectorize/LoadStoreVectorizer.cpp#L651) | Cuts at gaps, optionally fills them |
| [`splitChainByAlignment`](../../llvm/lib/Transforms/Vectorize/LoadStoreVectorizer.cpp#L824) | Picks the largest legal and fast width |
| [`vectorizeChain`](../../llvm/lib/Transforms/Vectorize/LoadStoreVectorizer.cpp#L1081) | Emits the wide access |
| [`isSafeToMove`](../../llvm/lib/Transforms/Vectorize/LoadStoreVectorizer.cpp#L1265) | Alias check for one movement |
