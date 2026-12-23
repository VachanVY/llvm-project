# EarlyCSE

EarlyCSE (early common subexpression elimination) is a fast, simple pass that walks the dominator tree once and removes instructions that an earlier, dominating instruction already computed. It also handles repeated loads, store-to-load forwarding, trivially dead stores and easy simplifications. It never creates PHIs and never moves code, so it **cannot** carry a value from one loop iteration to the next.

| Item | Value |
|---|---|
| `opt` name | `early-cse`, or `early-cse<memssa>` to use MemorySSA ([`EarlyCSEPass`](../../llvm/lib/Passes/PassRegistry.def#L594)) |
| Entry point | [`EarlyCSEPass::run`](../../llvm/lib/Transforms/Scalar/EarlyCSE.cpp#L1739), then [`EarlyCSE::run`](../../llvm/lib/Transforms/Scalar/EarlyCSE.cpp#L1688) |
| Main file | `llvm/lib/Transforms/Scalar/EarlyCSE.cpp` |
| Kind | Function pass |
| Default pipeline (-O2/-O3) | Early cleanup, no MemorySSA ([`EarlyCSEPass`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L1064)); start of function simplification, with MemorySSA ([`EarlyCSEPass`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L526)). Also in [`addPreInlinerPasses`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L726), and after SLP only with `extra_vectorizer_passes` ([`EarlyCSEPass`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L1358)) |

## Diagram 1: High-level architecture

```mermaid
flowchart TD
  P["EarlyCSEPass::run<br/>EarlyCSE.cpp:1739"] --> R["EarlyCSE::run<br/>EarlyCSE.cpp:1688"]
  R --> N["processNode<br/>EarlyCSE.cpp:1252<br/>one block"]
  R -.-> SN["StackNode<br/>EarlyCSE.cpp:632<br/>walk position and scopes"]
  N -.-> AV["AvailableValues<br/>EarlyCSE.cpp:527<br/>arithmetic"]
  N -.-> AL["AvailableLoads<br/>EarlyCSE.cpp:564<br/>pointer to LoadValue"]
  N -.-> AC["AvailableCalls<br/>EarlyCSE.cpp:583"]
  N -.-> AG["AvailableGEPs<br/>EarlyCSE.cpp:590"]
  N -.-> AI["AvailableInvariants<br/>EarlyCSE.cpp:575"]
  N -.-> PM["ParseMemoryInst<br/>EarlyCSE.cpp:675<br/>uniform view of loads and stores"]
```

Solid = direct call. Dashed = data structure used.

The five tables are **scoped** hash tables. Entering a dominator-tree node opens a scope; leaving it discards everything added inside. So at any point the tables hold exactly the values from blocks that dominate the current one, and a hit is always safe to reuse without a separate dominance check. That is the whole trick, and also the limit: values from a loop latch or a sibling branch are never visible.

## Diagram 2: Execution flow

```mermaid
flowchart TD
  R["EarlyCSE::run, depth-first over dominator tree<br/>EarlyCSE.cpp:1688"] --> N["processNode<br/>EarlyCSE.cpp:1718"]
  N --> H["handleBranchCondition<br/>EarlyCSE.cpp:1275"]
  N --> S["simplifyInstruction<br/>EarlyCSE.cpp:1400"]
  N --> V["AvailableValues.lookup<br/>EarlyCSE.cpp:1440"]
  N --> L["AvailableLoads.lookup<br/>EarlyCSE.cpp:1490"]
  N --> M["getMatchingValue<br/>EarlyCSE.cpp:1491"]
  M --> G["isSameMemGeneration<br/>EarlyCSE.cpp:1178"]
  G --> W["getClobberingMemoryAccess, if MemorySSA<br/>EarlyCSE.cpp:1027"]
  N --> GE["AvailableGEPs.lookup<br/>EarlyCSE.cpp:1577"]
  N --> O["overridingStores<br/>EarlyCSE.cpp:1642"]
```

Solid = direct call; siblings are listed roughly in the order an instruction meets them.

Each instruction is tried against one table after another: dead, simplifiable, plain value, load, call, GEP, store. On a hit, its uses are redirected and it is erased; on a miss, it is added to the table. `handleBranchCondition` adds the fact "the condition is true (or false) here" when a block has a single, conditionally branching predecessor.

## Diagram 3: Decision flow

### 3a. Can this load be replaced?

```mermaid
flowchart TD
  A{"AvailableLoads has same pointer value<br/>EarlyCSE.cpp:1490"} -->|no| X["keep, add to AvailableLoads<br/>EarlyCSE.cpp:1512"]
  A -->|yes| B{"volatile or ordered, isUnordered<br/>EarlyCSE.cpp:1145"}
  B -->|yes| X
  B -->|no| C{"isOperatingOnInvariantMemAt<br/>EarlyCSE.cpp:1177"}
  C -->|yes| T
  C -->|no| D{"EarlierGeneration == LaterGeneration<br/>EarlyCSE.cpp:1001"}
  D -->|equal| T{"getOrCreateResult: types match<br/>EarlyCSE.cpp:1183"}
  D -->|"differ, no MemorySSA"| X
  D -->|"differ, MemorySSA"| E{"clobber LaterDef dominates earlier access<br/>EarlyCSE.cpp:1032"}
  E -->|no| X
  E -->|yes| T
  T -->|no| X
  T -->|yes| Y["replace and erase<br/>combineMetadataForCSE EarlyCSE.cpp:1500"]
```

Arrows are control flow. (A zero `memset` as the earlier write has its own branch at the top of `getMatchingValue`, omitted here.)

`CurrentGeneration` is a counter that goes up on anything that may write memory. Equal numbers mean "nothing wrote in between". Without MemorySSA, *any* store, even to an unrelated pointer, ends reuse. With it, a second question is asked: did the last write that could affect this load happen before the earlier load? The number of these queries is capped at 500 per function ([`earlycse-mssa-optimization-cap`](../../llvm/lib/Transforms/Scalar/ScalarOptions.td#L96)); after that a cheaper, less precise answer is used.

### 3b. Why loops block it

```mermaid
flowchart TD
  A{"block has getSinglePredecessor<br/>EarlyCSE.cpp:1262"} -->|yes| B["memory facts from dominator stay current"]
  A -->|"no: join point or loop header"| C["increment CurrentGeneration<br/>EarlyCSE.cpp:1263"]
  C --> D["dominating loads reusable only if<br/>MemorySSA proves no clobber"]
```

Arrows are control flow.

A loop header has at least two predecessors, so memory knowledge from before the loop is treated as stale. The value from the previous iteration is worse off: the latch's facts are never in the tables when the header is processed, and using them would need a PHI, which this pass does not create.

## Diagram 4: Dependencies

```mermaid
flowchart LR
  E["EarlyCSEPass::run<br/>EarlyCSE.cpp:1739"]
  E --> TL["TargetLibraryAnalysis<br/>EarlyCSE.cpp:1741"]
  E --> TT["TargetIRAnalysis<br/>EarlyCSE.cpp:1742"]
  E --> DT["DominatorTreeAnalysis<br/>EarlyCSE.cpp:1743"]
  E --> AC["AssumptionAnalysis<br/>EarlyCSE.cpp:1744"]
  E --> MS["MemorySSAAnalysis, only if UseMemorySSA<br/>EarlyCSE.cpp:1746"]
  E -.-> MU["MemorySSAUpdater<br/>EarlyCSE.cpp:600"]
  E -.-> TI["getTgtMemIntrinsic<br/>EarlyCSE.cpp:681"]
```

Solid = analysis requested. Dashed = helper used inside.

[Target info](../analysis/target-transform-info.md) is there so target-specific load and store intrinsics can be treated as ordinary ones. Alias analysis is not requested directly; it is reached only through [MemorySSA](../analysis/memory-ssa.md). The pass does not change the control flow graph, so it preserves all CFG analyses, plus MemorySSA when it was used ([`preserveSet`](../../llvm/lib/Transforms/Scalar/EarlyCSE.cpp#L1754)).

## Diagram 5: IR transformation

Commands: `build/bin/opt -S -passes=early-cse cse.ll` and `build/bin/opt -S -passes='early-cse<memssa>' cse.ll`. Real output; unchanged blocks are trimmed from the AFTER parts.

```llvm
; BEFORE
define i32 @cse(ptr %p, ptr noalias %q, i64 %i, i1 %c) {
entry:
  %g1 = getelementptr inbounds i32, ptr %p, i64 %i
  %v1 = load i32, ptr %g1, align 4
  store i32 7, ptr %q, align 4
  br i1 %c, label %then, label %exit
then:
  %g2 = getelementptr inbounds i32, ptr %p, i64 %i
  %v2 = load i32, ptr %g2, align 4
  %s = add i32 %v1, %v2
  store i32 %s, ptr %g2, align 4
  %v3 = load i32, ptr %g1, align 4
  ret i32 %v3
exit:
  ret i32 %v1
}
```

```llvm
; AFTER early-cse
then:
  %v2 = load i32, ptr %g1, align 4
  %s = add i32 %v1, %v2
  store i32 %s, ptr %g1, align 4
  ret i32 %s
```

```llvm
; AFTER early-cse<memssa>
then:
  %s = add i32 %v1, %v1
  store i32 %s, ptr %g1, align 4
  ret i32 %s
```

```mermaid
flowchart LR
  G1["g1"] -->|replaces| G2["g2: AvailableGEPs hit"]
  S["stored value s"] -->|replaces| V3["v3: store-to-load forwarding"]
  V1["v1"] -->|"replaces, memssa only"| V2["v2: store to q proven harmless"]
```

Arrows mean "replaces".

- `%g2` had the same base and index as `%g1`. This had to happen first: `AvailableLoads` is keyed by the pointer *value*, so `%v2` could only match once both loads used `%g1`.
- `%v3` reads what was just stored, so it becomes `%s`.
- `%v2` shows the MemorySSA difference. The store to `%q` raised the generation; only MemorySSA can show that it does not touch `%p`.

**Loops and joins (measured).** On the loop reading `a[i]`, `a[i+1]`, `a[i+2]` from [gvn](gvn.md), `early-cse<memssa>` leaves all 3 loads. When both arms of an `if` load `*p` and the join loads it again, both variants keep the third load, while GVN removes it by using a PHI.

## Relevance to predictive commoning

Barely relevant as an algorithm, useful as a helper.

- It cannot do any loop-carried reuse, so it does not compete with a predictive commoning pass.
- It runs early, so duplicate loads of the *same* address within one iteration are usually gone before your pass sees the loop. Do not assume it: a load after a may-alias store remains.
- It is a cheap cleanup for duplicate address arithmetic that your pass may leave in the preheader.
- Its *generation* counter is a simple way to answer "was there a write between these two points in this block?", but across a backedge you need [memory-ssa](../analysis/memory-ssa.md) or [loop-access-analysis](../analysis/loop-access-analysis.md).

## Key source locations

| Function | Role |
|---|---|
| [`EarlyCSEPass::run`](../../llvm/lib/Transforms/Scalar/EarlyCSE.cpp#L1739) | Fetch analyses, report preserved analyses |
| [`EarlyCSE::run`](../../llvm/lib/Transforms/Scalar/EarlyCSE.cpp#L1688) | Iterative depth-first walk of the dominator tree |
| [`processNode`](../../llvm/lib/Transforms/Scalar/EarlyCSE.cpp#L1252) | Process all instructions of one block |
| [`handleBranchCondition`](../../llvm/lib/Transforms/Scalar/EarlyCSE.cpp#L1056) | Record known condition values below a branch |
| [`getMatchingValue`](../../llvm/lib/Transforms/Scalar/EarlyCSE.cpp#L1113) | Decide whether an earlier load or store supplies the value |
| [`isSameMemGeneration`](../../llvm/lib/Transforms/Scalar/EarlyCSE.cpp#L996) | Was memory possibly written in between? |
| [`isOperatingOnInvariantMemAt`](../../llvm/lib/Transforms/Scalar/EarlyCSE.cpp#L1035) | Memory known never to change |
| [`overridingStores`](../../llvm/lib/Transforms/Scalar/EarlyCSE.cpp#L1218) | Does a later store make the earlier one dead? |
| [`combineIRFlags`](../../llvm/lib/Transforms/Scalar/EarlyCSE.cpp#L1187) | Keep only flags valid for both instructions |
| [`SimpleValue`](../../llvm/lib/Transforms/Scalar/EarlyCSE.cpp#L85) | Which arithmetic can be hashed and compared |
