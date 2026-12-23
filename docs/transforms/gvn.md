# GVN (Global Value Numbering)

GVN gives every value a number so that two expressions with the same number are known to be equal, then replaces the later one with the earlier one. It also removes redundant **loads**, and does **PRE** (partial redundancy elimination): if a value is already available on some paths into a block but not on others, GVN computes it on the missing path and joins the copies with a PHI. For loads in a loop, that is already a limited form of predictive commoning: a value loaded in the previous iteration arrives over the backedge through a PHI.

| Item | Value |
|---|---|
| `opt` name | `gvn`, or with options such as `gvn<memoryssa>`, `gvn<no-load-pre>` ([`GVNPass`](../../llvm/lib/Passes/PassRegistry.def#L628), [`parseGVNOptions`](../../llvm/lib/Passes/PassBuilder.cpp#L1468)) |
| Entry point | [`GVNPass::run`](../../llvm/lib/Transforms/Scalar/GVN.cpp#L1194), then [`GVNPassImpl::run`](../../llvm/lib/Transforms/Scalar/GVN.cpp#L3976) |
| Main files | `llvm/lib/Transforms/Scalar/GVN.cpp`, `llvm/include/llvm/Transforms/Scalar/GVN.h`, address translation in `llvm/lib/Analysis/PHITransAddr.cpp` |
| Kind | Function pass |
| Default pipeline | -O2/-O3: once, in the function simplification pipeline after the loop passes ([`GVNPass`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L664)); again in the full-LTO link pipeline ([`GVNPass`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L2212)). Replaced by [NewGVN](new-gvn.md) when [`enable-newgvn`](../../llvm/lib/Passes/PassesOptions.td#L71) is set (default false) |

**Short answer for predictive commoning** (measured, see Diagram 5): on a loop reading `a[i]`, `a[i+1]`, `a[i+2]`, GVN goes from 3 loads per iteration to **2**, not 1, when the index adds carry `nuw nsw` (the usual form from C). With flag-free adds it reaches **1**. A store to a `noalias` pointer changes nothing; a store that may alias stops it completely.

## Diagram 1: High-level architecture

```mermaid
flowchart TD
  P["GVNPass::run<br/>GVN.cpp:1194"] --> I["GVNPassImpl::run<br/>GVN.cpp:3976"]
  I -.-> VN["GVNValueTable VN<br/>GVN.cpp:284<br/>value to number"]
  I -.-> LT["GVNLeaderMap LeaderTable<br/>GVN.cpp:286<br/>number to defining values"]
  I --> IT["iterateOnFunction<br/>GVN.cpp:4358"]
  I --> SP["performPRE<br/>GVN.cpp:4294<br/>scalar PRE"]
  IT --> PB["processBlock<br/>GVN.cpp:4063"]
  PB --> PI["processInstruction<br/>GVN.cpp:3823"]
  PI --> PL["processLoad<br/>GVN.cpp:3235"]
  PI --> FL["findLeader<br/>GVN.cpp:3524"]
  PL -.-> RMV["ReachingMemVal<br/>GVN.cpp:318<br/>what memory holds, per block"]
  PL -.-> AV["AvailableValueInBlock<br/>GVN.cpp:576<br/>usable value, per block"]
```

Solid = direct call. Dashed = uses this data structure.

There are really two engines here. Ordinary arithmetic goes through `VN` and `LeaderTable`: number the expression, then look for a *leader* (an earlier value with that number whose block dominates this one). Loads go through `processLoad`, which asks a memory analysis "which instruction last determined this memory?". The answers are a list of `ReachingMemVal`, one per relevant block. Each is then turned into an `AvailableValue` (a value we can reuse) or the block is recorded as unavailable.

## Diagram 2: Execution flow

### 2a. The driver

```mermaid
flowchart TD
  R["GVNPassImpl::run<br/>GVN.cpp:3976"] --> M["MergeBlockIntoPredecessor<br/>GVN.cpp:4016"]
  M -.->|"then, repeat while changed"| IT["iterateOnFunction<br/>GVN.cpp:4031"]
  IT --> PB["processBlock, reverse post-order<br/>GVN.cpp:4369"]
  PB --> PI["processInstruction<br/>GVN.cpp:3823"]
  PI --> S["simplifyInstruction<br/>GVN.cpp:3829"]
  PI --> PL["processLoad<br/>GVN.cpp:3854"]
  PI --> PE["propagateEquality, for branches and switches<br/>GVN.cpp:3884"]
  PI --> FL["findLeader and patchAndReplaceAllUsesWith<br/>GVN.cpp:3951"]
  IT -.->|"then, repeat while changed"| PRE["performPRE, scalars only<br/>GVN.cpp:4042"]
```

Solid = direct call. Dashed = runs afterwards in the same function.

Load PRE happens *inside* the main loop (through `processLoad`), so later iterations see its results. Scalar PRE runs after that loop has settled, and GVN is not re-run after it. Loads are visited in program order: `a[i]` is replaced before `a[i+1]` is looked at, which matters in Diagram 5.

### 2b. A non-local load, from query to PHI

```mermaid
sequenceDiagram
  participant PL as processLoad (GVN.cpp:3235)
  participant MD as MemoryDependenceResults
  participant NL as processNonLocalLoad (GVN.cpp:2450)
  participant AL as analyzeLoadAvailability (GVN.cpp:1822)
  participant PRE as performLoadPRE (GVN.cpp:2038)
  participant EL as eliminatePartiallyRedundantLoad (GVN.cpp:1949)
  participant SSA as constructSSAForLoadSet (GVN.cpp:1414)
  PL->>MD: getDependency(L)
  MD-->>PL: isNonLocal
  PL->>NL: processNonLocalLoad(L)
  NL->>MD: getNonLocalPointerDependency
  MD-->>NL: one result per block, PHI-translated address
  NL->>AL: Deps
  AL-->>NL: ValuesPerBlock, UnavailableBlocks
  NL->>PRE: performLoopLoadPRE returned false, try performLoadPRE
  PRE->>EL: PredLoads, block to address
  EL->>EL: create NAME.pre load
  EL->>SSA: ValuesPerBlock plus new load
  SSA-->>EL: PHI from SSAUpdater
  EL->>EL: replaceAllUsesWith, delete old load
```

This is the default (MemDep) route when PRE succeeds. The one-argument [`processNonLocalLoad`](../../llvm/lib/Transforms/Scalar/GVN.cpp#L2407) converts MemDep results into `ReachingMemVal`s and forwards to the two-argument overload shown here. The final step is generic: `SSAUpdater` is given "block X provides value V" facts and places whatever PHIs are needed.

### 2c. MemDep mode versus MemorySSA mode

```mermaid
flowchart TD
  Q{"isMemorySSAEnabled<br/>GVN.cpp:1181"}
  Q -->|"no: the default"| D1["MD->getDependency<br/>GVN.cpp:3254"]
  D1 -->|"non-local"| D2["getNonLocalPointerDependency<br/>GVN.cpp:2415"]
  Q -->|"yes: gvn&lt;memoryssa&gt;"| F["findReachingValuesForLoad<br/>GVN.cpp:3006"]
  F --> F1["Phase 1, own block:<br/>scanMemoryAccessesUsers<br/>GVN.cpp:3030"]
  F1 --> F2["Phase 2, walk predecessors:<br/>collectPredecessors<br/>GVN.cpp:3098"]
  F2 --> F3["Phase 3, find reusable loads:<br/>collectClobberList and scanMemoryAccessesUsers<br/>GVN.cpp:3199"]
  D2 --> C["shared: processNonLocalLoad<br/>GVN.cpp:2450"]
  F3 --> C
```

Arrows are control flow.

**MemDep is the default in this tree.** [`enable-gvn-memoryssa`](../../llvm/lib/Transforms/Scalar/ScalarOptions.td#L118) is `false`, and [`isMemDepEnabled`](../../llvm/lib/Transforms/Scalar/GVN.cpp#L1172) falls back to true. The modes are mutually exclusive: the pass parameter `memoryssa` turns MemDep off and vice versa ([`setMemorySSA`](../../llvm/lib/Passes/PassBuilder.cpp#L1487)), and forcing both command-line flags is a fatal error ([`report_fatal_error`](../../llvm/lib/Transforms/Scalar/GVN.cpp#L3986)). If MemDep is used and MemorySSA happens to be cached, GVN still keeps it up to date.
MemorySSA only chains *writes* (see [memory-ssa](../analysis/memory-ssa.md)), so finding an earlier *load* of the same address needs the extra Phase 3 scan over users of each write. MemDep (see [memory-dependence-analysis](../analysis/memory-dependence-analysis.md)) reports loads directly. All the loop examples below gave the same result in both modes.

## Diagram 3: Decision flow

In all of Diagram 3, arrows are control flow.

### 3a. processLoad and processNonLocalLoad

```mermaid
flowchart TD
  A{"isUnordered, not volatile<br/>GVN.cpp:3240"} -->|no| X["keep load"]
  A -->|yes| B{"answer inside own block?<br/>getDependency GVN.cpp:3254"}
  B -->|yes| B1{"analyzeLoadAvailability<br/>GVN.cpp:3286"}
  B1 -->|"no value"| X
  B1 -->|value| B2["replace load with value"]
  B -->|non-local| C{"NumDeps over gvn_max_num_deps, 100<br/>GVN.cpp:2421"}
  C -->|yes| X
  C -->|no| D{"ValuesPerBlock empty<br/>GVN.cpp:2482"}
  D -->|"yes: no path has it"| X
  D -->|no| E{"UnavailableBlocks empty<br/>GVN.cpp:2490"}
  E -->|"yes: fully redundant"| F["constructSSAForLoadSet<br/>GVN.cpp:2494"]
  E -->|"no: partial"| G{"isLoadPREEnabled and isLoadInLoopPREEnabled<br/>GVN.cpp:2516"}
  G -->|no| X
  G -->|yes| H["performLoopLoadPRE, then performLoadPRE<br/>GVN.cpp:2521"]
```

*Fully redundant* means every path already has the value, so only PHIs are needed. *Partially redundant* means at least one path has it. Both PRE switches default to on ([`enable-load-in-loop-pre`](../../llvm/lib/Transforms/Scalar/ScalarOptions.td#L119), [`enable-load-pre`](../../llvm/lib/Transforms/Scalar/ScalarOptions.td#L120)). ASan and HWASan functions skip non-local work altogether ([`SanitizeAddress`](../../llvm/lib/Transforms/Scalar/GVN.cpp#L2409)).

### 3b. performLoadPRE: the route that commons across iterations

```mermaid
flowchart TD
  A["walk up through single predecessors to LoadBB<br/>GVN.cpp:2074"] --> B{"did a block passed on the way branch?<br/>getNumSuccessors GVN.cpp:2086"}
  B -->|yes| X["reject"]
  B -->|no| C{"each predecessor:<br/>isValueFullyAvailableInBlock<br/>GVN.cpp:2122"}
  C -->|"unavailable, critical edge, is a backedge"| X
  C -->|"unavailable, critical edge, other"| S["split edge, or findLoadToHoistIntoPred<br/>GVN.cpp:2151"]
  C -->|"unavailable, plain edge"| N["candidate insertion point"]
  S --> P{"NumInsertPreds > 1<br/>GVN.cpp:2173"}
  N --> P
  P -->|yes| X
  P -->|no| Q{"implicit control flow above load?<br/>then isSafeToSpeculativelyExecute<br/>GVN.cpp:2180"}
  Q -->|"not safe"| X
  Q -->|"safe or none"| T{"translateWithInsertion<br/>GVN.cpp:2235"}
  T -->|"no address"| X
  T -->|address| Y["eliminatePartiallyRedundantLoad<br/>GVN.cpp:2286"]
```

- A *critical edge* goes from a block with several successors to a block with several predecessors. GVN will not split a backedge by default ([`enable-split-backedge-in-load-pre`](../../llvm/lib/Transforms/Scalar/ScalarOptions.td#L122)).
- Profitability is just "insert at most one new load". For a loop header, that one place is the preheader.
- The branch check at 2086 is why **loop rotation matters**. In a non-rotated `while` loop the load sits in a body block below a conditional header, so the header branch rejects it. Verified: with `header: br %c, body, exit` and loads of `a[i]`, `a[i+1]` in `body`, GVN changes nothing. See [loop-rotate](loop-rotate.md).

### 3c. performLoopLoadPRE: a different problem

```mermaid
flowchart TD
  A{"load is in loop header,<br/>preheader and latch exist<br/>getLoopPreheader GVN.cpp:2300"} -->|no| X["return false,<br/>performLoadPRE is tried next"]
  A -->|yes| B{"isLoopInvariant(LoadPtr)<br/>GVN.cpp:2307"}
  B -->|no| X
  B -->|yes| C{"isDominatedByICFIFromSameBlock<br/>GVN.cpp:2313"}
  C -->|yes| X
  C -->|no| D{"exactly one clobbering block in loop<br/>LoopBlock GVN.cpp:2327"}
  D -->|no| X
  D -->|yes| E{"does it run every iteration?<br/>dominates Latch GVN.cpp:2357"}
  E -->|yes| X
  E -->|"no: cold path"| F{"canBeFreed and not willNotFreeBetween<br/>GVN.cpp:2377"}
  F -->|"may be freed"| X
  F -->|safe| G["reload in Preheader and LoopBlock<br/>GVN.cpp:2387"]
```

Despite its name this is **not** predictive commoning. It handles a load from the *same* address every iteration, clobbered only on a rarely taken path. The load moves to the preheader plus the cold block. An address like `a[i]` fails the loop-invariance check immediately.

### 3d. PHI translation: can the address be named on the other edge?

*PHI translation* rewrites an address as seen from a predecessor. Going back over the backedge, `i` becomes `i.next`, so "`a[i]` now" is "`a[i+1]` in the previous iteration".

```mermaid
flowchart TD
  S["translateSubExpr<br/>PHITransAddr.cpp:128"] --> K{"kind of expression"}
  K -->|"PHI in this block"| P["use incoming value for the edge"]
  K -->|"add X, constant"| A["translate X, fold constants,<br/>set isNSW = isNUW = false<br/>PHITransAddr.cpp:283"]
  K -->|getelementptr| G["translate each operand"]
  K -->|"other, for example mul"| F["fail: null"]
  A --> A1{"simplifies, or an existing add matches and<br/>FlagsAreSubset PHITransAddr.cpp:309"}
  A1 -->|no| F
  A1 -->|yes| OK["translated address"]
  G --> G1{"simplifies, or an existing GEP matches and<br/>FlagsAreSubset PHITransAddr.cpp:250"}
  G1 -->|no| F
  G1 -->|yes| OK
```

The key limit: during analysis, translation only finds expressions that **already exist in the IR**; it does not reason about equality the way SCEV does. MemDep calls it at [`translateValue`](../../llvm/lib/Analysis/MemoryDependenceAnalysis.cpp#L1259), MemorySSA mode at [`translateValue`](../../llvm/lib/Transforms/Scalar/GVN.cpp#L2892). Only when PRE inserts the preheader load may it create code, through [`insertTranslatedSubExpr`](../../llvm/lib/Analysis/PHITransAddr.cpp#L490): casts and GEPs always, adds only with [`gvn-add-phi-translation`](../../llvm/lib/Analysis/AnalysisOptions.td#L413) (default false).

*FlagsAreSubset*: an existing `add nuw nsw` may be poison where a plain add is not, so it may only stand in if the translated add is allowed the same flags. After folding `(i+1)+1` into `i+2` the flags are dropped, so an existing `add nuw nsw i, 2` is refused.

## Diagram 4: Dependencies

```mermaid
flowchart LR
  G["GVNPass::run<br/>GVN.cpp:1194"]
  G --> DT["DominatorTreeAnalysis<br/>GVN.cpp:1201"]
  G --> AA["AAManager<br/>GVN.cpp:1203"]
  G --> MD["MemoryDependenceAnalysis<br/>GVN.cpp:1205, default mode"]
  G --> LI["LoopAnalysis<br/>GVN.cpp:1207"]
  G --> MS["MemorySSAAnalysis<br/>GVN.cpp:1208, cached or requested"]
  G --> O["AssumptionAnalysis, TargetLibraryAnalysis,<br/>OptimizationRemarkEmitterAnalysis<br/>GVN.cpp:1200"]
  G -.-> PT["PHITransAddr<br/>GVN.cpp:2234"]
  G -.-> SU["SSAUpdater<br/>GVN.cpp:1428"]
  G -.-> VC["VNCoercion, reuse of wider values:<br/>analyzeLoadFromClobberingStore<br/>GVN.cpp:1699"]
  G -.-> IC["ImplicitControlFlowTracking<br/>GVN.cpp:3996"]
```

Solid = analysis requested from the pass manager. Dashed = helper used inside the pass.

If anything changed, GVN preserves the dominator tree, target library info, loop info, and MemorySSA if it had one ([`PreservedAnalyses`](../../llvm/lib/Transforms/Scalar/GVN.cpp#L1219)). ScalarEvolution is neither used nor listed as preserved. More on the inputs: [alias-analysis](../analysis/alias-analysis.md), [dominator-tree](../analysis/dominator-tree.md), [loop-info](../analysis/loop-info.md).

## Diagram 5: IR transformation

### 5a. The experiment: `a[i] + a[i+1] + a[i+2]`

Command: `build/bin/opt -S -passes=gvn load3.ll`. Output blocks are real, trimmed to the lines that matter.

```llvm
; BEFORE (3 loads per iteration)
loop:
  %i = phi i64 [ 0, %entry ], [ %i1, %loop ]
  %s = phi i32 [ 0, %entry ], [ %s3, %loop ]
  %i1 = add nuw nsw i64 %i, 1
  %i2 = add nuw nsw i64 %i, 2
  %p0 = getelementptr inbounds i32, ptr %a, i64 %i
  %p1 = getelementptr inbounds i32, ptr %a, i64 %i1
  %p2 = getelementptr inbounds i32, ptr %a, i64 %i2
  %l0 = load i32, ptr %p0, align 4
  %l1 = load i32, ptr %p1, align 4
  %l2 = load i32, ptr %p2, align 4
```

```llvm
; AFTER gvn, adds have nuw nsw (2 loads per iteration)
entry:
  %l0.pre = load i32, ptr %a, align 4
  br label %loop
loop:
  %l0 = phi i32 [ %l0.pre, %entry ], [ %l1, %loop ]
  ...
  %l1 = load i32, ptr %p1, align 4
  %l2 = load i32, ptr %p2, align 4
```

```llvm
; AFTER gvn, same input with plain `add` (1 load per iteration)
entry:
  %l0.pre = load i32, ptr %a, align 4
  %p1.phi.trans.insert = getelementptr inbounds i32, ptr %a, i64 1
  %l1.pre = load i32, ptr %p1.phi.trans.insert, align 4
  br label %loop
loop:
  %l1 = phi i32 [ %l1.pre, %entry ], [ %l2, %loop ]
  %l0 = phi i32 [ %l0.pre, %entry ], [ %l1, %loop ]
  ...
  %l2 = load i32, ptr %p2, align 4
```

```mermaid
flowchart LR
  E["entry: l0.pre = load a[0]<br/>l1.pre = load a[1]"] --> H
  subgraph H["loop, flag-free case"]
    L2["l2 = load a[i+2]"] -.->|"next iteration"| L1["phi l1"]
    L1 -.->|"next iteration"| L0["phi l0"]
  end
```

Solid = control flow. Dashed = value carried over the backedge.

All results below are measured loads per iteration. Every `gvn` row gave the same count with `gvn<memoryssa>`.

| Input | Loads per iteration |
|---|---|
| Load-only, `add nuw nsw` | 3 to 2 |
| Load-only, plain `add` | 3 to 1 |
| Load-only, only `%i2` made plain | 3 to 1 |
| Load-only, `add nuw` | 3 to 2 |
| Plus `store` to a `noalias` `%b`, `add nuw nsw` | 3 to 2 |
| Plus `store` to a `noalias` `%b`, plain `add` | 3 to 1 |
| Plus `store` to a may-alias `%b`, `add nuw nsw` | 3 (no change) |
| Stencil `a[i]`, `a[i-1]`, `a[i-2]`, `add nsw` | 3 to 2 |
| `a[i]` and `a[i+2]` only, plain `add` | 2 (no change) |
| Non-rotated `while` loop, `a[i]` and `a[i+1]`, plain `add` | 2 (no change) |
| GEPs chained as `gep %p0, 1` and `gep %p0, 2` | 3 (no change) |
| Load-only `add nuw nsw`, whole `default<O2>` pipeline (no target triple) | 3 to 2 |
| Load-only plain `add`, whole `default<O2>` pipeline (no target triple) | 3 to 2 |

**Why `a[i]` works.** Over the backedge, `i` becomes `%i1`, giving `gep %a, %i1`. That is exactly the existing `%p1`, already loaded as `%l1`: the latch is available. From `entry` the address is `%a`, not loaded there: unavailable. One insertion, on a plain edge, so `performLoadPRE` accepts.

**Why `a[i+1]` stops with flags.** Over the backedge, `i+1` becomes `%i1 + 1`, folded to `%i + 2` *without* flags. The only matching instruction is `%i2 = add nuw nsw`, refused by `FlagsAreSubset`. Neither edge then has a value, so `ValuesPerBlock` is empty and GVN gives up. Changing `%i2` alone to a plain `add` fixes it, which confirms the cause.

**Why the other rows behave as they do.**
- *noalias store*: alias analysis says the store cannot touch `a`, so the search passes over it.
- *may-alias store*: the store is the nearest thing to the end of the latch and is reported as a clobber with no usable value, so no path has the value.
- *`a[i]` and `a[i+2]`*: the value is two iterations old. GVN looks one backedge back and needs `a[i+1]` to be loaded there. Nothing loads it.
- *Chained GEPs*: `a[i]` translates to `gep %a, %i1`, but the IR spells that address `gep %p0, 1`, so nothing matches.
- *-O2 with plain adds*: InstCombine runs earlier and rewrites `a[i+2]` as `gep i8, %p0, 8`. The shape `gep %a, (i+2)` no longer exists for translation to find.

### 5b. performLoopLoadPRE

Command: `build/bin/opt -S -passes=gvn loopload.ll`. Input: the header loads invariant `%p`; the cold block `slow` calls `@cold_clobber()`, declared `nofree nounwind willreturn`; the function is `nofree nosync` and `%p` is `dereferenceable(4)`. Statistics report `1 gvn - Number of loop loads PRE'd`. Real output, trimmed:

```llvm
entry:
  %v.pre1 = load i32, ptr %p, align 4
  br label %header
header:
  %v = phi i32 [ %v.pre1, %entry ], [ %v2, %latch ]   ; was: %v = load i32, ptr %p
  %cold = icmp eq i32 %v, 0
  br i1 %cold, label %slow, label %latch
slow:
  call void @cold_clobber()
  %v.pre = load i32, ptr %p, align 4
  br label %latch
latch:
  %v2 = phi i32 [ %v.pre, %slow ], [ %v, %header ]
```

## Relevance to predictive commoning

- **Do not measure against zero.** GVN already removes the distance-1 load in simple rotated loops. A new pass earns its keep on: longer chains with `nuw nsw`, gaps (`a[i]`, `a[i+2]`), and addresses reshaped by InstCombine.
- **Use SCEV distances, not syntax.** Only the may-alias store above is a real legality problem. Apart from it and the non-rotated loop, the misses come from address matching or from looking back only one iteration. Comparing [scalar-evolution](../analysis/scalar-evolution.md) expressions avoids the flag, GEP-shape and distance problems.
- **Expect GVN's output as input.** If you run after GVN, part of a chain may already be a header PHI fed by a load. Recognize that as a chain member, or run before GVN.
- **Reuse:** `SSAUpdater` for PHIs; the metadata-copying list in [`eliminatePartiallyRedundantLoad`](../../llvm/lib/Transforms/Scalar/GVN.cpp#L1949) (TBAA, range, access groups and so on) for preheader loads.
- **Watch out:** initial loads must be safe in the preheader. GVN relies on the load being reached whenever the edge is taken, and checks `isSafeToSpeculativelyExecute` only if something above it might not fall through.
- [loop-load-elimination](loop-load-elimination.md) covers the store-to-load version of the same idea.

## Key source locations

| Function | Role |
|---|---|
| [`GVNPass::run`](../../llvm/lib/Transforms/Scalar/GVN.cpp#L1194) | Fetch analyses, choose MemDep or MemorySSA, report preserved analyses |
| [`GVNPassImpl::run`](../../llvm/lib/Transforms/Scalar/GVN.cpp#L3976) | Merge blocks, iterate to a fixed point, then scalar PRE |
| [`processInstruction`](../../llvm/lib/Transforms/Scalar/GVN.cpp#L3823) | Simplify, dispatch by kind, value-number, replace with leader |
| [`processLoad`](../../llvm/lib/Transforms/Scalar/GVN.cpp#L3235) | Load entry: local case, or hand over to non-local |
| [`processNonLocalLoad`](../../llvm/lib/Transforms/Scalar/GVN.cpp#L2450) | Fully redundant versus partially redundant |
| [`analyzeLoadAvailability`](../../llvm/lib/Transforms/Scalar/GVN.cpp#L1682) | Can this store, load or memset supply the value? |
| [`findReachingValuesForLoad`](../../llvm/lib/Transforms/Scalar/GVN.cpp#L3006) | MemorySSA-based replacement for the MemDep query |
| [`isValueFullyAvailableInBlock`](../../llvm/lib/Transforms/Scalar/GVN.cpp#L1275) | Is the value available on all paths into a block? |
| [`performLoadPRE`](../../llvm/lib/Transforms/Scalar/GVN.cpp#L2038) | Insert one load on the missing edge |
| [`performLoopLoadPRE`](../../llvm/lib/Transforms/Scalar/GVN.cpp#L2292) | Invariant address, cold clobber |
| [`eliminatePartiallyRedundantLoad`](../../llvm/lib/Transforms/Scalar/GVN.cpp#L1949) | Create `.pre` loads, build PHIs, delete the load |
| [`constructSSAForLoadSet`](../../llvm/lib/Transforms/Scalar/GVN.cpp#L1414) | Feed per-block values to `SSAUpdater` |
| [`PHITransAddr::translateSubExpr`](../../llvm/lib/Analysis/PHITransAddr.cpp#L128) | Rewrite an address for a predecessor edge |
| [`PHITransAddr::translateWithInsertion`](../../llvm/lib/Analysis/PHITransAddr.cpp#L468) | Same, but may insert instructions |
| [`performScalarPRE`](../../llvm/lib/Transforms/Scalar/GVN.cpp#L4132) | PRE for non-memory expressions |
