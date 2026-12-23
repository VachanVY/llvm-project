# Loop Load Elimination (LLE)

`loop-load-elim` removes a load when the value it reads was **stored by the previous iteration**. In `A[i+1] = A[i] + B[i]`, iteration `i` writes exactly the location that iteration `i+1` reads, so the value can travel in a register through a PHI (an SSA node that picks its value according to which edge entered the block) instead of through memory.
It handles **store-to-load** forwarding only, at a distance of **exactly one iteration**. It never reuses a value that was *loaded* earlier, so on a load-only stencil such as `A[i] + A[i+1] + A[i+2]` it does nothing (proved below).

| Property | Value |
|---|---|
| `opt` name | `loop-load-elim` |
| Entry point | [`LoopLoadEliminationPass::run`](../../llvm/lib/Transforms/Scalar/LoopLoadElimination.cpp#L683) |
| Main files | [LoopLoadElimination.cpp](../../llvm/lib/Transforms/Scalar/LoopLoadElimination.cpp), [LoopLoadElimination.h](../../llvm/include/llvm/Transforms/Scalar/LoopLoadElimination.h) |
| Pass kind | Function pass that collects innermost loops itself |
| Default -O2/-O3 | Yes: [`LoopLoadEliminationPass()`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L1301) in `addVectorPasses`, after the loop vectorizer; skipped in the full-LTO post-link step |

## Diagram 1: High-level architecture

```mermaid
flowchart TD
  RUN["LoopLoadEliminationPass::run<br/>LoopLoadElimination.cpp:683"]
  ELIM["eliminateLoadsAcrossLoops<br/>LoopLoadElimination.cpp:646"]
  LEL["LoadEliminationForLoop::processLoop<br/>LoopLoadElimination.cpp:484"]
  CAND["StoreToLoadForwardingCandidate<br/>LoopLoadElimination.cpp:73"]
  LAA["LoopAccessInfo, from LAIs.getInfo in LoadEliminationForLoop setup<br/>used at LoopLoadElimination.cpp:675"]
  LV["LoopVersioning::versionLoop<br/>called at LoopLoadElimination.cpp:604"]
  PROP["propagateStoredValueToLoadUsers<br/>LoopLoadElimination.cpp:420"]
  RUN --> ELIM
  ELIM --> LEL
  LEL --> LV
  LEL --> PROP
  LAA -.->|"dependences, checks, SCEV predicates"| LEL
  CAND -.->|"load and store pair"| LEL
```

Solid = direct call. Dashed = data used.

`LoadEliminationForLoop` is a worker object created for each innermost loop. It does no dependence analysis of its own: it asks [LoopAccessAnalysis](../analysis/loop-access-analysis.md) (LAA, the analysis written for the vectorizer) for a list of memory dependences and keeps the store-to-load pairs.
A `StoreToLoadForwardingCandidate` is just such a pair plus the distance test. If a different store might overwrite the location in between, the loop is duplicated by [LoopVersioning](loop-versioning.md), and only the copy guarded by a "no overlap" check is optimized.

## Diagram 2: Execution flow

### 2a: From pass entry to a filtered candidate list

```mermaid
sequenceDiagram
  participant R as run (LoopLoadElimination.cpp:683)
  participant E as eliminateLoadsAcrossLoops (LoopLoadElimination.cpp:646)
  participant P as processLoop (LoopLoadElimination.cpp:484)
  participant H as LoadEliminationForLoop helpers
  R->>E: LI, DT, SE, AC, LAIs
  E->>E: simplifyLoop on every loop (LoopLoadElimination.cpp:663)
  E->>P: each rotated innermost loop with one exiting block
  P->>H: findStoreToLoadDependences (LoopLoadElimination.cpp:174)
  H-->>P: store and load pairs
  P->>H: removeDependencesFromMultipleStores (LoopLoadElimination.cpp:264)
  P->>P: doesStoreDominatesAllLatches (LoopLoadElimination.cpp:529)
  P->>P: isLoadConditional (LoopLoadElimination.cpp:535)
  P->>P: isDependenceDistanceOfOne (LoopLoadElimination.cpp:540)
```

### 2b: From candidates to new IR

```mermaid
sequenceDiagram
  participant P as processLoop (LoopLoadElimination.cpp:484)
  participant M as collectMemchecks (LoopLoadElimination.cpp:387)
  participant V as LoopVersioning (LoopVersioning.cpp:54)
  participant T as propagateStoredValueToLoadUsers (LoopLoadElimination.cpp:420)
  P->>M: surviving candidates
  M->>M: findPointersWrittenOnForwardingPath (LoopLoadElimination.cpp:331)
  M-->>P: subset of the LAA pointer checks
  opt checks or SCEV predicates are needed
    P->>P: formLCSSARecursively if needed (LoopLoadElimination.cpp:601)
    P->>V: versionLoop (LoopLoadElimination.cpp:604)
    P->>P: drop NoLongerGoodCandidate (LoopLoadElimination.cpp:615)
  end
  loop each candidate
    P->>T: expandCodeFor, load_initial, store_forwarded PHI, replaceAllUsesWith
  end
```

The pass separates "is it correct?" from "what must be proved at run time?". Everything in 2a only reads the IR, apart from `simplifyLoop`, which may add a preheader (a block that runs once just before the loop).
Rejections happen before versioning, because versioning clones the loop. After it, a pointer may no longer be a *SCEVAddRec* (SCEV's `{start,+,step}` form for a value that advances by a fixed step), so candidates are re-filtered.
The original load is **not erased**. It is left dead, and the InstCombine run scheduled [right after](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L1304) cleans it up.

## Diagram 3: Decision flow

### 3a: Loop shape and candidate discovery

```mermaid
flowchart TD
  A{"isInnermost?<br/>LoopLoadElimination.cpp:665"} -->|"no"| X["leave loop unchanged"]
  A -->|"yes"| B{"isRotatedForm and getExitingBlock?<br/>LoopLoadElimination.cpp:672"}
  B -->|"no"| X
  B -->|"yes"| C{"getDependences recorded?<br/>LoopLoadElimination.cpp:178"}
  C -->|"null or empty"| X
  C -->|"yes"| D{"load has Unknown, IndirectUnsafe<br/>or InvariantUnsafe dep?<br/>LoopLoadElimination.cpp:192"}
  D -->|"yes"| Y["drop candidate"]
  D -->|"no"| E{"store to load, and<br/>isBitOrNoopPointerCastable?<br/>LoopLoadElimination.cpp:218"}
  E -->|"no"| Y
  E -->|"yes"| F{"several stores feed the load?<br/>removeDependencesFromMultipleStores<br/>LoopLoadElimination.cpp:264"}
  F -->|"one store"| G["go to 3b"]
  F -->|"same block, all distance one"| H["keep only the later store"] --> G
  F -->|"otherwise"| Y
```

### 3b: Per-candidate legality, then cost

```mermaid
flowchart TD
  A{"doesStoreDominatesAllLatches?<br/>LoopLoadElimination.cpp:529"} -->|"no"| Y["drop candidate"]
  A -->|"yes"| B{"isLoadConditional?<br/>LoopLoadElimination.cpp:535"}
  B -->|"yes, not in header"| Y
  B -->|"no"| C{"isDependenceDistanceOfOne?<br/>LoopLoadElimination.cpp:540"}
  C -->|"no"| Y
  C -->|"yes"| D{"Checks above candidates times<br/>runtime_check_per_loop_load_elim?<br/>LoopLoadElimination.cpp:564"}
  D -->|"yes"| X["leave loop unchanged"]
  D -->|"no"| E{"predicate complexity above<br/>loop_load_elimination_scev_check_threshold?<br/>LoopLoadElimination.cpp:570"}
  E -->|"yes"| X
  E -->|"no"| F{"any Checks or SCEV predicate?<br/>LoopLoadElimination.cpp:580"}
  F -->|"no"| T["propagateStoredValueToLoadUsers<br/>LoopLoadElimination.cpp:622"]
  F -->|"yes"| G{"hasConvergentOp or shouldOptimizeForSize?<br/>LoopLoadElimination.cpp:581"}
  G -->|"yes"| X
  G -->|"no"| V["versionLoop<br/>LoopLoadElimination.cpp:604"] --> T
```

Solid arrows are control flow. The `isLoopSimplifyForm` check (line 575), between the two thresholds and the versioning test, is omitted from 3b.

**Exact distance rule.** [`isDependenceDistanceOfOne`](../../llvm/lib/Transforms/Scalar/LoopLoadElimination.cpp#L83) requires all of these:

- load and store strides (elements advanced per iteration) are known, non-zero and equal;
- the stride is `+1` or `-1`. A TODO in the source says larger strides are excluded because LAA might then emit too many no-wrap checks;
- `StorePtr - LoadPtr` is a compile-time constant equal to `element size * stride`.

**Why the control-flow rules exist.** The store must dominate the latch (the block that jumps back to the header), so every iteration produces the value that the next one consumes. The load must be in the header, because its first instance moves to the preheader, where it runs unconditionally; hoisting a conditional load could read memory that the program never read. Multi-block bodies are fine if both rules hold.

**When run-time checks appear.** `collectMemchecks` starts from all of LAA's checks, and keeps one only if it compares a *candidate load* with a *store on the forwarding path*: after the first forwarding store to the end of the body, then from the top of the body to the last forwarded load. May-alias *loads* cost nothing. By default, one check is allowed per eliminated load and the SCEV predicate complexity limit is 8 ([`runtime-check-per-loop-load-elim`, `loop-load-elimination-scev-check-threshold`](../../llvm/lib/Transforms/Scalar/ScalarOptions.td#L318)).

**Limits inherited from LAA.** [`canAnalyzeLoop`](../../llvm/lib/Analysis/LoopAccessAnalysis.cpp#L3644) needs an innermost loop with one backedge and a computable (at least symbolic maximum) trip count. Volatile or atomic accesses, and most calls that touch memory, [make LAA give up](../../llvm/lib/Analysis/LoopAccessAnalysis.cpp#L3817). LAA stops recording at [`max_dependences`](../../llvm/lib/Analysis/LoopAccessAnalysis.cpp#L3591) (default 100), after which LLE sees none.

### Experiments

Each row is a small loop run through `build/bin/opt -passes=loop-load-elim -S`. "Fires" means a `store_forwarded` PHI appeared.

| Loop body | Fires? | Deciding rule |
|---|---|---|
| `A[i+1] = A[i] + B[i]`, `noalias` | yes, no checks | distance 1 |
| same, `A` and `B` may alias | yes, **no checks** | `B` is only read |
| `for (i=n; i>0; i--) A[i-1] = A[i] + 1` | yes | stride -1 |
| `A[i+2] = A[i] + 1` (also `i+3`) | **no** | distance is not 1 |
| `A[i+2] = A[i] + 1`, `i += 2` | **no** | one iteration apart, but stride is 2 |
| `B[i] = A[i] + A[i+1] + A[i+2]`, `noalias` | **no** | no store-to-load pair |
| `A[i+1] = A[i] + A[i+1] + A[i+2]` | only `A[i]` replaced | `A[i+1]`, `A[i+2]` are still loaded |
| store to `A[i+1]` placed before the load of `A[i]` | yes | lexical order does not matter |
| store `i32`, load `float` | yes | adds a `store_forward_cast` bitcast |
| load in the header, `if` in the middle, store in the latch | yes | both control-flow rules hold |
| load inside an `if` / store inside an `if` | no / no | `isLoadConditional` / latch dominance |
| extra exit in the middle of the body | no | `getExitingBlock` is null |
| `A[i+1] = A[i] + 1; C[i] = 0`, may alias | yes, loop versioned | 1 check for 1 load |
| same plus `E[i] = 0`, may alias | no | "Too many run-time checks needed." |
| same with `-runtime-check-per-loop-load-elim=2` | yes, loop versioned | budget raised |
| one-check version, function marked `optsize` | no | versioning is not allowed for size |

**Why the load-only loop fails.** LAA never reports load-to-load pairs: [`getDependenceDistanceStrideAndSize`](../../llvm/lib/Analysis/LoopAccessAnalysis.cpp#L3174) returns `NoDep` when both accesses are reads ("Two reads are independent"). `findStoreToLoadDependences` therefore has nothing to look at. With no stores at all, LAA returns even earlier ("Found a read-only loop!").

## Diagram 4: Dependencies

```mermaid
flowchart LR
  LI["LoopAnalysis<br/>LoopLoadElimination.cpp:685"] -.-> P["LoopLoadEliminationPass"]
  SE["ScalarEvolutionAnalysis<br/>LoopLoadElimination.cpp:690"] -.-> P
  DT["DominatorTreeAnalysis<br/>LoopLoadElimination.cpp:691"] -.-> P
  AC["AssumptionAnalysis<br/>LoopLoadElimination.cpp:692"] -.-> P
  LAA["LoopAccessAnalysis<br/>LoopLoadElimination.cpp:697"] -.-> P
  PSI["ProfileSummaryAnalysis, cached only<br/>LoopLoadElimination.cpp:694"] -.-> P
  BFI["BlockFrequencyAnalysis, if profiled<br/>LoopLoadElimination.cpp:696"] -.-> P
  P --> SL["simplifyLoop<br/>LoopLoadElimination.cpp:663"]
  P --> LC["formLCSSARecursively<br/>LoopLoadElimination.cpp:601"]
  P --> LV["LoopVersioning<br/>LoopLoadElimination.cpp:603"]
  P --> EX["SCEVExpander<br/>LoopLoadElimination.cpp:620"]
```

Dashed = analysis result consumed. Solid = utility called.

[SCEV](../analysis/scalar-evolution.md) supplies pointer strides and distances, and the [dominator tree](../analysis/dominator-tree.md) answers the latch question. `SCEVExpander` turns the symbolic start address of the load back into instructions in the preheader. [Profile data](../analysis/block-frequency-branch-probability.md) only feeds the "optimize for size" decision.
When something changed, only `DominatorTreeAnalysis` and `LoopAnalysis` are [preserved](../../llvm/lib/Transforms/Scalar/LoopLoadElimination.cpp#L704). SCEV, LAA and [MemorySSA](../analysis/memory-ssa.md) are not, and `simplifyLoop` is called with a null MemorySSA updater.

## Diagram 5: IR transformation

Command: `build/bin/opt -passes=loop-load-elim -S fwd.ll`. Output is real; module header, exit block and unchanged lines (`...`) are trimmed. Source: `A[i+1] = A[i] + B[i]`.

Before:

```llvm
define void @fwd(ptr noalias %A, ptr noalias %B, i64 %n) {
entry:
  br label %loop
loop:
  %i = phi i64 [ 0, %entry ], [ %i.next, %loop ]
  %i.next = add nuw nsw i64 %i, 1
  %pa = getelementptr inbounds i32, ptr %A, i64 %i
  %pa1 = getelementptr inbounds i32, ptr %A, i64 %i.next
  %pb = getelementptr inbounds i32, ptr %B, i64 %i
  %a = load i32, ptr %pa, align 4
  %b = load i32, ptr %pb, align 4
  %s = add i32 %a, %b
  store i32 %s, ptr %pa1, align 4
  %c = icmp eq i64 %i.next, %n
  br i1 %c, label %exit, label %loop
```

After:

```llvm
entry:
  %load_initial = load i32, ptr %A, align 4
  br label %loop

loop:                                             ; preds = %loop, %entry
  %store_forwarded = phi i32 [ %load_initial, %entry ], [ %s, %loop ]
  ...                                             ; same %i, %i.next, %pa, %pa1, %pb
  %a = load i32, ptr %pa, align 4                 ; now unused, removed by later cleanup
  %b = load i32, ptr %pb, align 4
  %s = add i32 %store_forwarded, %b
  store i32 %s, ptr %pa1, align 4
  ...                                             ; same exit test
```

(Comments and `...` were added here. With `-passes=loop-load-elim,dce` the load disappears.)

```mermaid
flowchart LR
  subgraph PH["preheader, runs once"]
    LI["load_initial = load A[0]"]
  end
  subgraph LP["loop"]
    PHI["store_forwarded PHI"] --> ADD["s = store_forwarded + b"]
    ADD --> ST["store s to A[i+1]"]
    ADD -.->|"backedge, next iteration"| PHI
  end
  LI --> PHI
```

Arrows show data flow. The PHI has two inputs: on entry the value comes from one load in the preheader, and on every later iteration it is `%s`, the value the previous iteration stored.
The PHI is one node long because the distance is one. Distance `d` would need a chain of `d` PHIs and `d` initial loads, which this pass does not build.

## Relevance to predictive commoning

This is the closest generic relative, and a good skeleton: loop worklist, candidate list, legality filter, check budget, versioning, then PHI creation.

- **Reuse:** the preheader load via `SCEVExpander` plus header PHI in `propagateStoredValueToLoadUsers`; the path-sensitive check filter in `collectMemchecks`; the versioning sequence at lines 580-616.
- **Missing, and the core of the new work:** load-to-load groups, distances above 1, strides other than 1. LAA does not list load-load pairs, so group loads by SCEV base and constant offset yourself.
- **Initial loads:** a distance-`d` chain needs `d` preheader loads. Only the first iteration is certain to run, so loads for later iterations must be proved safe to speculate, or taken from addresses iteration 0 reads anyway (true for `A[i]`, `A[i+1]`, `A[i+2]`).
- **Clobbers:** a store between the generating access and its reuse breaks the chain, exactly as `findPointersWrittenOnForwardingPath` models. For distance `d`, consider stores in all `d` iterations.
- **Position:** LLE runs after vectorization. See [pipeline](pipeline.md) and [predictive-commoning](predictive-commoning.md). [GVN](gvn.md) load PRE already handles some distance-1 load-load cases.

## Key source locations

| Function | Role |
|---|---|
| [`LoopLoadEliminationPass::run`](../../llvm/lib/Transforms/Scalar/LoopLoadElimination.cpp#L683) | Entry; fetches analyses |
| [`eliminateLoadsAcrossLoops`](../../llvm/lib/Transforms/Scalar/LoopLoadElimination.cpp#L646) | Simplifies loops, builds the worklist |
| [`processLoop`](../../llvm/lib/Transforms/Scalar/LoopLoadElimination.cpp#L484) | Per-loop driver |
| [`findStoreToLoadDependences`](../../llvm/lib/Transforms/Scalar/LoopLoadElimination.cpp#L174) | Collects candidates from LAA |
| [`removeDependencesFromMultipleStores`](../../llvm/lib/Transforms/Scalar/LoopLoadElimination.cpp#L264) | Resolves loads fed by several stores |
| [`isDependenceDistanceOfOne`](../../llvm/lib/Transforms/Scalar/LoopLoadElimination.cpp#L83) | The distance and stride rule |
| [`doesStoreDominatesAllLatches`](../../llvm/lib/Transforms/Scalar/LoopLoadElimination.cpp#L144) | Value is available in every next iteration |
| [`findPointersWrittenOnForwardingPath`](../../llvm/lib/Transforms/Scalar/LoopLoadElimination.cpp#L331) | Finds possibly intervening stores |
| [`collectMemchecks`](../../llvm/lib/Transforms/Scalar/LoopLoadElimination.cpp#L387) | Picks the needed run-time checks |
| [`propagateStoredValueToLoadUsers`](../../llvm/lib/Transforms/Scalar/LoopLoadElimination.cpp#L420) | Creates the initial load and the PHI |
