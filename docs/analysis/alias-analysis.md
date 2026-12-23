# Alias Analysis (../../llvm/lib/Analysis/AliasAnalysis.cpp)

Alias analysis answers: "can these two memory accesses touch the same bytes?" LLVM has several independent implementations, chained behind one interface, `AAResults`. The first one with a definite answer wins.

**Read this first.** A plain `alias(p, q)` compares the two pointers *at the same moment*, with loop variables having the same value in both. `NoAlias(a[i], a[i+1])` is true for that question, and says nothing about `a[i+1]` now versus `a[i]` in the next iteration.

| Item | Value |
|---|---|
| Name for `opt` | analysis [`aa`](../../llvm/lib/Passes/PassRegistry.def#L363); choose the chain with `-aa-pipeline=basic-aa,tbaa,...`; inspect with [`aa-eval`](../../llvm/lib/Passes/PassRegistry.def#L419) and [`print<alias-sets>`](../../llvm/lib/Passes/PassRegistry.def#L517) |
| Entry point | [`AAManager::run`](../../llvm/lib/Analysis/AliasAnalysis.cpp#L886) |
| Main files | [AliasAnalysis.cpp](../../llvm/lib/Analysis/AliasAnalysis.cpp), [BasicAliasAnalysis.cpp](../../llvm/lib/Analysis/BasicAliasAnalysis.cpp), [TypeBasedAliasAnalysis.cpp](../../llvm/lib/Analysis/TypeBasedAliasAnalysis.cpp), [ScopedNoAliasAA.cpp](../../llvm/lib/Analysis/ScopedNoAliasAA.cpp), [GlobalsModRef.cpp](../../llvm/lib/Analysis/GlobalsModRef.cpp), [ScalarEvolutionAliasAnalysis.cpp](../../llvm/lib/Analysis/ScalarEvolutionAliasAnalysis.cpp), [AliasSetTracker.cpp](../../llvm/lib/Analysis/AliasSetTracker.cpp) |
| Kind | Function analysis (`GlobalsAA` is a module analysis) |
| Default pipeline | On demand; chain built by [`buildDefaultAAPipeline`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L2460) |

Two kinds of answer: `alias()` returns `NoAlias`, `MayAlias`, `PartialAlias` or `MustAlias`. `getModRefInfo()` says whether an instruction may read (**Ref**) or write (**Mod**) a location.

## Diagram 1: High-level architecture

```mermaid
flowchart TD
  MG["AAManager::run<br/>AliasAnalysis.cpp:886"] --> R["AAResults<br/>AliasAnalysis.h:339"]
  R --> B["1 BasicAAResult::alias<br/>BasicAliasAnalysis.cpp:977"]
  R --> S["2 ScopedNoAliasAAResult::alias<br/>ScopedNoAliasAA.cpp:91"]
  R --> T["3 TypeBasedAAResult::alias<br/>TypeBasedAliasAnalysis.cpp:329"]
  R --> G["4 GlobalsAAResult::alias<br/>GlobalsModRef.cpp:825"]
  R -.->|"only if requested"| V["SCEVAAResult::alias<br/>ScalarEvolutionAliasAnalysis.cpp:36"]
  BA["BatchAAResults<br/>AliasAnalysis.h:622"] --> R
  AST["AliasSetTracker<br/>AliasSetTracker.h:153"] --> BA
  Q["AAQueryInfo<br/>AliasAnalysis.h:260"] -.-> R
```
Legend: solid = calls; dashed = optional member, or state passed along.

### Registration order in the default pipeline

This order comes from [`buildDefaultAAPipeline`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L2460), whose comment says it "determines their priority".

| # | Analysis | Condition |
|---|---|---|
| 0 | Target "early" AAs, [`registerEarlyDefaultAliasAnalyses`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L2468) | Needs a TargetMachine. In tree only NVPTX: [`NVPTXAA`](../../llvm/lib/Target/NVPTX/NVPTXTargetMachine.cpp#L150) |
| 1 | [`BasicAA`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L2473) | Always |
| 2 | [`ScopedNoAliasAA`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L2477) | Always |
| 3 | [`TypeBasedAA`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L2478) | Always |
| 4 | [`GlobalsAA`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L2485) | `enable_global_analyses` (default on), and only if a result is already cached |
| 5 | Target AAs, [`registerDefaultAliasAnalyses`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L2489) | In tree only AMDGPU: [`AMDGPUAA`](../../llvm/lib/Target/AMDGPU/AMDGPUTargetMachine.cpp#L780), behind its `enable_aa` option |

**`scev-aa` is not in the default pipeline.** It must be named explicitly.

A function analysis may not compute a module analysis, so `AAManager` can only read a [cached](../../llvm/include/llvm/Analysis/AliasAnalysis.h#L1019) `GlobalsAA`. The pipeline therefore computes it with [`RequireAnalysisPass<GlobalsAA`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L877), then throws away the old [`AAManager`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L881) so it is rebuilt with `GlobalsAA` included. [`RecomputeGlobalsAAPass`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L1472) refreshes it before the late loop passes and the vectorizer.

## Diagram 2: Execution flow

### 2a. One alias query through the chain

```mermaid
sequenceDiagram
  participant P as Pass
  participant B as BatchAAResults
  participant R as AAResults
  participant X as BasicAA
  participant O as ScopedNoAlias, TBAA, GlobalsAA
  P->>B: alias (AliasAnalysis.h:633)
  B->>R: AA.alias with the shared AAQI (AliasAnalysis.h:634)
  R->>X: alias (AliasAnalysis.cpp:121)
  X->>X: aliasCheck (BasicAliasAnalysis.cpp:982)
  X-->>R: result
  alt result is MayAlias
    R->>O: alias, one after another (AliasAnalysis.cpp:121)
    O-->>R: first result other than MayAlias
  end
  R-->>P: result
```

`alias()` stops at the first answer that is not `MayAlias`. For loads and stores, `getModRefInfo()` is built on `alias()`. For calls it instead [intersects](../../llvm/lib/Analysis/AliasAnalysis.cpp#L226) the answers of all AAs, stopping early at "no effect".

`BatchAAResults` keeps the cache between queries, which is much faster. It is valid only while **the IR does not change**. Create a new one after every edit.

### 2b. Inside BasicAA

```mermaid
flowchart TD
  C["aliasCheck<br/>BasicAliasAnalysis.cpp:1576"] --> E["isValueEqualInPotentialCycles<br/>BasicAliasAnalysis.cpp:1900"]
  C --> ID["isIdentifiedObject<br/>BasicAliasAnalysis.cpp:1618"]
  C --> R["aliasCheckRecursive<br/>BasicAliasAnalysis.cpp:1810"]
  R --> G["aliasGEP<br/>BasicAliasAnalysis.cpp:1161"]
  R --> P["aliasPHI<br/>BasicAliasAnalysis.cpp:1459"]
  R --> S["aliasSelect<br/>BasicAliasAnalysis.cpp:1425"]
  G --> D["DecomposeGEPExpression<br/>BasicAliasAnalysis.cpp:655"]
  G --> SUB["subtractDecomposedGEPs<br/>BasicAliasAnalysis.cpp:1919"]
  SUB --> E
  G --> V["analyzeVariableOffsets<br/>BasicAliasAnalysis.cpp:1976"]
  G --> MA["computeMinAbsVarOffset<br/>BasicAliasAnalysis.cpp:2052"]
  P -.->|"sets"| X["MayBeCrossIteration = true<br/>BasicAliasAnalysis.cpp:1535"]
  X -.-> E
```
Legend: solid = direct call; dashed = state that changes later answers.

A **GEP** (`getelementptr`) is LLVM's address computation. `aliasGEP` writes both addresses as `base + constant + sum(scale * variable)` and subtracts them. For `a[i]` and `a[i+1]` the `i` terms cancel and a constant 4 bytes remains, which proves `NoAlias` for 4-byte accesses. That cancelling is exactly the "same iteration" assumption.

## Diagram 3: Decision flow

### 3a. How BasicAA decides

```mermaid
flowchart TD
  S["aliasCheck V1, V2<br/>BasicAliasAnalysis.cpp:1576"] --> EQ{"same value, valid in cycles?<br/>isValueEqualInPotentialCycles<br/>BasicAliasAnalysis.cpp:1600"}
  EQ -->|yes| MU["MustAlias"]
  EQ -->|no| OB{"different isIdentifiedObject?<br/>BasicAliasAnalysis.cpp:1618"}
  OB -->|yes| NO["NoAlias"]
  OB -->|no| CAP{"isEscapeSource vs uncaptured local?<br/>BasicAliasAnalysis.cpp:1636"}
  CAP -->|yes| NO
  CAP -->|no| GEP{"aliasGEP: bases MustAlias?<br/>BasicAliasAnalysis.cpp:1243"}
  GEP -->|"no"| BR["return base result"]
  GEP -->|"yes, constant offset"| OFF{"offset less than size?<br/>Off.ult LSize<br/>BasicAliasAnalysis.cpp:1277"}
  OFF -->|yes| PA["PartialAlias"]
  OFF -->|no| NO
  GEP -->|"yes, variable offset"| GCD{"GCD or range proves gap?<br/>analyzeVariableOffsets<br/>BasicAliasAnalysis.cpp:1362"}
  GCD -->|yes| NO
  GCD -->|no| MAY["MayAlias: ask next AA"]
```
Legend: arrows are control flow. Simplified: null and undef pointers, object sizes, PHIs and selects are left out.

An **identified object** is one with a known distinct identity: an alloca, a global, a `noalias` argument, or the result of a `noalias` call. Two different ones never overlap, in any iteration.

### 3b. Same iteration or any iteration?

```mermaid
flowchart TD
  Q["you want to compare accesses in different iterations"] --> F{"enableCrossIterationMode called?<br/>AliasAnalysis.h:681"}
  F -->|no| W["answer holds within one iteration only"]
  F -->|yes| C{"value may be in a cycle?<br/>isNotInCycle<br/>BasicAliasAnalysis.cpp:1915"}
  C -->|"no: loop invariant"| K["equal value counts as equal"]
  C -->|"yes: varies"| N["same SSA name is NOT treated as equal"]
  K --> Z{"size widened with beforeOrAfterPointer?<br/>LoopAccessAnalysis.cpp:1761"}
  N --> Z
  Z -->|yes| G["NoAlias holds for the whole loop"]
  Z -->|no| R["offset proofs need an invariant base,<br/>and no SCEVAA in the chain"]
```
Legend: arrows show the checklist a client should follow; the last two boxes are `inferred:` from how the existing clients use the API.

[`MayBeCrossIteration`](../../llvm/include/llvm/Analysis/AliasAnalysis.h#L317) means "the two accesses may be on different trips of a cycle". It is off by default and only `BasicAA` reads it. Its effects:

- [`isValueEqualInPotentialCycles`](../../llvm/lib/Analysis/BasicAliasAnalysis.cpp#L1900) refuses to treat `%iv` as equal to `%iv` when it lies in a cycle, so index terms no longer cancel.
- In `aliasPHI`, the [`MayBeCrossIteration`](../../llvm/lib/Analysis/BasicAliasAnalysis.cpp#L1469) check BasicAA matching two PHIs edge by edge.
- In `computeMinAbsVarOffset`, the [`MayBeCrossIteration`](../../llvm/lib/Analysis/BasicAliasAnalysis.cpp#L2080) check disables the "these two indices differ" argument.

Existing clients that switch it on, and also widen the size: LoopAccessAnalysis ([`enableCrossIterationMode`](../../llvm/lib/Analysis/LoopAccessAnalysis.cpp#L1684), [`adjustLoc`](../../llvm/lib/Analysis/LoopAccessAnalysis.cpp#L1758)) and DependenceAnalysis ([`enableCrossIterationMode`](../../llvm/lib/Analysis/DependenceAnalysis.cpp#L514), [`adjustLoc`](../../llvm/lib/Analysis/DependenceAnalysis.cpp#L490)).

### 3c. What each AA says about loops

| AA | Basis | Across iterations |
|---|---|---|
| BasicAA, different objects | Object identity | Holds if both underlying objects are loop invariant |
| BasicAA, offsets | GEP arithmetic | **Same iteration only**, unless cross-iteration mode is on |
| [`ScopedNoAliasAA`](../../llvm/lib/Analysis/ScopedNoAliasAA.cpp#L69) | `!alias.scope` / `!noalias` metadata | Holds for a scope declared outside the loop. If the scope is declared *inside* the loop it is per iteration. The AA does not check this; clients must drop such scopes ([`adjustAliasScopeList`](../../llvm/lib/Analysis/LoopAccessAnalysis.cpp#L1768)) |
| [`TypeBasedAA`](../../llvm/lib/Analysis/TypeBasedAliasAnalysis.cpp#L329) | `!tbaa` type tags | Compares only the tags, never the pointer or index, so it is independent of iteration |
| [`GlobalsAA`](../../llvm/lib/Analysis/GlobalsModRef.cpp#L825) | Globals whose address is never taken | Compares underlying globals, not offsets, so it is independent of iteration |
| [`SCEVAA`](../../llvm/lib/Analysis/ScalarEvolutionAliasAnalysis.cpp#L36) | SCEV difference | **Same iteration only.** It ignores `MayBeCrossIteration`; equal SCEVs give [`MustAlias`](../../llvm/lib/Analysis/ScalarEvolutionAliasAnalysis.cpp#L50) and `{a,+,4}` versus `{a+4,+,4}` gives `NoAlias` |

The SCEVAA row is a trap: turning on cross-iteration mode does not fix it. With widened (unknown) sizes its distance test cannot prove `NoAlias` for these cases, which is what protects LoopAccessAnalysis. In a run with `-aa-pipeline=basic-aa,scev-aa`, LAA still reported the dependence in the example below.

## Diagram 4: Dependencies

```mermaid
flowchart LR
  TLI["TargetLibraryAnalysis<br/>AliasAnalysis.cpp:887"] --> M["AAManager::run<br/>AliasAnalysis.cpp:886"]
  BF["BasicAA::run<br/>BasicAliasAnalysis.cpp:2196"] --> M
  CG["CallGraphAnalysis<br/>GlobalsModRef.cpp:999"] --> GA["GlobalsAA::run<br/>GlobalsModRef.cpp:998"]
  GA -.->|"cached only"| M
  SE["ScalarEvolutionAnalysis<br/>ScalarEvolutionAliasAnalysis.cpp:155"] --> SV["SCEVAA::run<br/>ScalarEvolutionAliasAnalysis.cpp:154"]
  SV -.->|"if requested"| M
  M -.-> MS["MemorySSA AAManager<br/>MemorySSA.cpp:2028"]
  M -.-> MD["memdep AAManager<br/>MemoryDependenceAnalysis.cpp:1689"]
```
Legend: solid = analysis requested; dashed = conditional input, or consumer.

`AAResults` is treated as stateless: a pass does not need to list it as preserved. [`AAResults::invalidate`](../../llvm/lib/Analysis/AliasAnalysis.cpp#L68) drops it only when explicitly abandoned or when an AA it is built from becomes invalid. `BasicAA` in turn depends on assumptions, the dominator tree and library info ([`BasicAAResult::invalidate`](../../llvm/lib/Analysis/BasicAliasAnalysis.cpp#L83)).

### AliasSetTracker

```mermaid
flowchart TD
  A["AliasSetTracker::add<br/>AliasSetTracker.cpp:380"] --> M["addMemoryLocation<br/>AliasSetTracker.cpp:466"]
  A --> U["addUnknown<br/>AliasSetTracker.cpp:352"]
  M --> G["getAliasSetFor<br/>AliasSetTracker.cpp:271"]
  G --> MG["mergeAliasSetsForMemoryLocation<br/>AliasSetTracker.cpp:220"]
  MG --> AL["aliasesMemoryLocation<br/>AliasSetTracker.cpp:153"]
  MG --> MI["mergeSetIn<br/>AliasSetTracker.cpp:43"]
  M --> ALL["mergeAllAliasSets, above SaturationThreshold<br/>AliasSetTracker.cpp:429"]
```
Legend: solid = direct call (loads and stores go through small typed `add` overloads first).

It groups accesses so that members of different sets never alias. Each set is "must" or "may", and Ref, Mod or both. The tracker has no notion of iterations: it inherits the mode of the `BatchAAResults` you give it. LICM uses it in normal mode for scalar promotion ([`AliasSetTracker`](../../llvm/lib/Transforms/Scalar/LICM.cpp#L2052)); LoopAccessAnalysis uses it in cross-iteration mode with widened sizes. Above [`alias-set-saturation-threshold`](../../llvm/lib/Analysis/AliasSetTracker.cpp#L38) (250 locations) everything collapses into one "may alias" set.

## Diagram 5: IR in, analysis result out

Input `loop.ll`, function `carried`: each iteration reads `a[i]` and writes `a[i+1]`.

```llvm
define void @carried(ptr noalias %a, i64 %n) {
entry:
  br label %loop
loop:
  %iv = phi i64 [ 0, %entry ], [ %iv.next, %loop ]
  %iv.next = add nuw nsw i64 %iv, 1
  %p0 = getelementptr inbounds i32, ptr %a, i64 %iv
  %p1 = getelementptr inbounds i32, ptr %a, i64 %iv.next
  %x0 = load i32, ptr %p0, align 4      ; a[i]
  %s = add i32 %x0, 1
  store i32 %s, ptr %p1, align 4        ; a[i+1]
  %c = icmp slt i64 %iv.next, %n
  br i1 %c, label %loop, label %exit
exit:
  ret void
}
```

`build/bin/opt -passes=aa-eval -print-all-alias-modref-info -disable-output loop.ll` (real output, this function):

```
Function: carried: 2 pointers, 0 call sites
  NoAlias:	i32* %p0, i32* %p1
```

`build/bin/opt -passes='print<alias-sets>' -disable-output loop.ll` (real output, this function):

```
Alias Set Tracker: 2 alias sets for 2 pointer values.
  AliasSet[0x45153a20, 1] must alias, Ref       Memory locations: (ptr %p0, LocationSize::precise(4))
  AliasSet[0x45153990, 1] must alias, Mod       Memory locations: (ptr %p1, LocationSize::precise(4))
```

`build/bin/opt -passes='print<access-info>' -disable-output loop.ll` (real output, trimmed), which *does* consider iterations:

```
    Report: unsafe dependent memory operations in loop. [...]
Backward loop carried data dependence.
    Dependences:
      Backward:
          %x0 = load i32, ptr %p0, align 4 -> 
          store i32 %s, ptr %p1, align 4
```

```mermaid
flowchart LR
  subgraph I0["iteration i"]
    L0["load a[i]"]
    S0["store a[i+1]"]
  end
  subgraph I1["iteration i+1"]
    L1["load a[i+1]"]
    S1["store a[i+2]"]
  end
  L0 ---|"NoAlias: what AA was asked"| S0
  S0 ==>|"same cell: AA was NOT asked"| L1
```
Legend: thin line = pair compared by `alias()`; thick arrow = the real loop-carried dependence.

All three outputs are correct. They answer different questions. Taking the first as proof that "the store never touches what the load reads" would miscompile this loop.

## Relevance to predictive commoning

- **Never** use a plain `AA.alias()` or default `BatchAAResults` to show that a store cannot overwrite a value you carry across iterations. This is the easiest way to write a miscompile in this pass.
- For stores to **other objects**, use the LoopAccessAnalysis recipe: a `BatchAAResults` with `enableCrossIterationMode()`, sizes set to `beforeOrAfterPointer()`, and loop-local alias scopes dropped. Then `NoAlias` holds for the whole loop.
- For stores to the **same object**, that recipe says "may alias", because the widened sizes always overlap. Use dependence distances from [LoopAccessAnalysis](loop-access-analysis.md) or [DependenceAnalysis](dependence-analysis.md).
- Same-iteration `MustAlias` is still useful, for example to find duplicate loads within one iteration.
- Rebuild `BatchAAResults` after changing the IR.
- When you create the preheader loads, think about AA metadata: a scope that is valid only inside the loop must not be copied onto a load outside it.

## Key source locations

| Function | Role |
|---|---|
| [`buildDefaultAAPipeline`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L2460) | Default AA order |
| [`AAManager::run`](../../llvm/lib/Analysis/AliasAnalysis.cpp#L886) | Collects the AAs for a function |
| [`AAResults::alias`](../../llvm/lib/Analysis/AliasAnalysis.cpp#L98) | The chain loop |
| [`AAResults::getModRefInfo`](../../llvm/lib/Analysis/AliasAnalysis.cpp#L635) | Mod/ref for any instruction |
| [`MayBeCrossIteration`](../../llvm/include/llvm/Analysis/AliasAnalysis.h#L317) | The cross-iteration flag, with an explanatory comment |
| [`enableCrossIterationMode`](../../llvm/include/llvm/Analysis/AliasAnalysis.h#L681) | Switches it on for a batch |
| [`aliasCheck`](../../llvm/lib/Analysis/BasicAliasAnalysis.cpp#L1576) | BasicAA main function |
| [`aliasGEP`](../../llvm/lib/Analysis/BasicAliasAnalysis.cpp#L1161) | Offset reasoning |
| [`aliasPHI`](../../llvm/lib/Analysis/BasicAliasAnalysis.cpp#L1459) | PHI reasoning |
| [`isValueEqualInPotentialCycles`](../../llvm/lib/Analysis/BasicAliasAnalysis.cpp#L1900) | Same-value test that respects loops |
| [`matchAccessTags`](../../llvm/lib/Analysis/TypeBasedAliasAnalysis.cpp#L634) | TBAA comparison |
| [`mayAliasInScopes`](../../llvm/lib/Analysis/ScopedNoAliasAA.cpp#L181) | Scoped noalias comparison |
| [`isNonEscapingGlobalNoAlias`](../../llvm/lib/Analysis/GlobalsModRef.cpp#L704) | Global versus unknown pointer |
| [`getAliasSetFor`](../../llvm/lib/Analysis/AliasSetTracker.cpp#L271) | Put a location into a set |
