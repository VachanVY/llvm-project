# Loop Versioning

Loop versioning makes two copies of a loop and puts a run-time test in front. If the test proves that the arrays do not overlap (and that any SCEV assumptions hold), control goes to the copy that later code may optimize aggressively; otherwise it goes to an untouched fallback copy.
It is mainly a **utility class**, `LoopVersioning`, used by other passes. The `loop-versioning` pass is a thin wrapper that its header describes as "currently only used for unit-testing". It removes no loads itself.

| Property | Value |
|---|---|
| `opt` name | `loop-versioning` |
| Entry point | [`LoopVersioningPass::run`](../../llvm/lib/Transforms/Utils/LoopVersioning.cpp#L339); for library users, [`LoopVersioning::versionLoop`](../../llvm/lib/Transforms/Utils/LoopVersioning.cpp#L54) |
| Main files | [LoopVersioning.cpp](../../llvm/lib/Transforms/Utils/LoopVersioning.cpp), [LoopVersioning.h](../../llvm/include/llvm/Transforms/Utils/LoopVersioning.h) |
| Pass kind | Function pass over innermost loops, plus a reusable class |
| Default -O2/-O3 | The pass is not in the default pipeline. The class is used there by other passes, e.g. [`LoopLoadEliminationPass`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L1301) |

## Diagram 1: High-level architecture

```mermaid
flowchart TD
  PASS["LoopVersioningPass, runImpl<br/>LoopVersioning.cpp:299"] --> LV["LoopVersioning::versionLoop<br/>LoopVersioning.cpp:54"]
  LLE["LoopLoadElimination<br/>LoopVersioning at LoopLoadElimination.cpp:603"] --> LV
  LD["LoopDistribute<br/>LoopVersioning at LoopDistribute.cpp:794"] --> LV
  LVL["LoopVersioningLICM<br/>LoopVersioning at LoopVersioningLICM.cpp:519"] --> LV
  LF["LoopFlatten<br/>LoopVersioning at LoopFlatten.cpp:950"] --> LV
  VEC["LoopVectorize<br/>LVer at LoopVectorize.cpp:6137"] --> MD["prepareNoAliasMetadata<br/>LoopVersioning.cpp:205"]
  PASS --> ANN["annotateLoopWithNoAlias<br/>LoopVersioning.cpp:246"]
  LD --> ANN
  ANN --> MD
  LAI["LoopAccessInfo<br/>LoopVersioning.cpp:47"] -.->|"pointer groups, SCEV predicate"| LV
```

Solid = direct call. Dashed = data used.

The class has two independent halves. `versionLoop` changes the control-flow graph. `annotateLoopWithNoAlias` attaches metadata that tells later passes what the run-time test proved.
Clients pick what they need: loop distribution uses both, [loop load elimination](loop-load-elimination.md) only versions, and the [vectorizer](loop-vectorize.md) uses only the metadata half because it builds its own checks and loop copies.
The caller chooses *which* checks to pass in; the class does not decide whether versioning is worthwhile.

## Diagram 2: Execution flow

### 2a: Building the check and cloning

```mermaid
sequenceDiagram
  participant C as Client, e.g. runImpl (LoopVersioning.cpp:299)
  participant V as versionLoop (LoopVersioning.cpp:54)
  participant U as Utilities
  C->>V: LoopVersioning object with LAI, Checks, L
  V->>U: addRuntimeChecks (LoopVersioning.cpp:73)
  U-->>V: MemRuntimeCheck, true means conflict
  V->>U: expandCodeForPredicate (LoopVersioning.cpp:78)
  U-->>V: SCEVRuntimeCheck, true means assumption broken
  V->>V: CreateOr when both exist (LoopVersioning.cpp:86)
  V->>U: SplitBlock makes an empty preheader (LoopVersioning.cpp:102)
  V->>U: cloneLoopWithPreheader (LoopVersioning.cpp:111)
  V->>U: remapInstructionsInBlocks (LoopVersioning.cpp:113)
```

### 2b: Wiring and repair

```mermaid
sequenceDiagram
  participant V as versionLoop (LoopVersioning.cpp:54)
  participant A as Analyses
  participant H as Helpers
  V->>V: CreateCondBr to fallback or versioned loop (LoopVersioning.cpp:120)
  V->>A: changeImmediateDominator of the exit (LoopVersioning.cpp:129)
  opt MSSAU was given
    V->>A: updateForClonedLoop (LoopVersioning.cpp:135)
    V->>A: applyInsertUpdates (LoopVersioning.cpp:146)
  end
  V->>H: addPHINodes (LoopVersioning.cpp:151)
  V->>H: formDedicatedExitBlocks for both loops (LoopVersioning.cpp:152)
```

The **original** `Loop` object becomes the optimized ("versioned") copy, and the clone, with names ending in `.lver.orig`, is the fallback. That naming is easy to misread, but it is deliberate: a client can keep its pointers to instructions and transform the same loop whether or not versioning took place.
Both checks are phrased as "something is wrong", so a **true** condition branches to the fallback.
A value used after the loop can now come from either copy, so `addPHINodes` merges the two in the shared exit block. Then each loop gets its own dedicated exit block, which restores loop-simplify form.

## Diagram 3: Decision flow

```mermaid
flowchart TD
  A{"isInnermost?<br/>LoopVersioning.cpp:309"} -->|"no"| X["leave loop unchanged"]
  A -->|"yes"| B{"isLoopSimplifyForm, isRotatedForm,<br/>getExitingBlock?<br/>LoopVersioning.cpp:315"}
  B -->|"any no"| X
  B -->|"all yes"| C{"hasConvergentOp?<br/>LoopVersioning.cpp:319"}
  C -->|"yes"| X
  C -->|"no"| D{"getNumRuntimePointerChecks above zero?<br/>LoopVersioning.cpp:320"}
  D -->|"yes"| F{"isRecursivelyLCSSAForm?<br/>LoopVersioning.cpp:323"}
  D -->|"no"| E{"SCEV predicate isAlwaysTrue?<br/>LoopVersioning.cpp:321"}
  E -->|"yes, nothing to check"| X
  E -->|"no"| F
  F -->|"no"| G["formLCSSARecursively<br/>LoopVersioning.cpp:324"] --> H
  F -->|"yes"| H["versionLoop, then<br/>annotateLoopWithNoAlias<br/>LoopVersioning.cpp:328"]
```

Solid arrows are control flow. This is the logic of the *wrapper pass*; other clients apply their own.

There is no profitability test here: if a check can be emitted, the loop is versioned. Real clients must limit code growth themselves (LLE, for example, allows one check per eliminated load and refuses when optimizing for size).
A *convergent* operation is one whose set of executing threads must not be changed by new control flow (GPU barriers, for example), so inserting a branch above it is illegal.
**Preconditions of `versionLoop`, enforced only by asserts:** a unique exit block, [loop-simplify form](loop-simplify-lcssa.md), and LCSSA form (loop values used outside go through a PHI in the exit block). `addPHINodes` also relies on a single exiting block.

**Custom conditions are possible.** LoopFlatten ([`LoopVersioning LVer(...)`](../../llvm/lib/Transforms/Scalar/LoopFlatten.cpp#L950)) passes an empty check list, which yields a constant `false` branch condition, and then replaces it with its own overflow test.

**When checks are emitted.** They come from [LAA](../analysis/loop-access-analysis.md). [`needsChecking`](../../llvm/lib/Analysis/LoopAccessAnalysis.cpp#L1595) skips a pair when both pointers are read-only, when they belong to the same dependence set (analyzed statically instead), or when they are in different alias sets.

| Experiment (`-passes=loop-versioning`) | Versioned? |
|---|---|
| `B[i] = A[i] + A[i+1] + A[i+2]`, pointers may alias | yes, one group-vs-group check |
| same with `noalias` on both pointers | no |
| same loads but no store | no, only reads |

## Diagram 4: Dependencies

```mermaid
flowchart LR
  SE["ScalarEvolutionAnalysis<br/>LoopVersioning.cpp:341"] -.-> P["LoopVersioningPass"]
  LI["LoopAnalysis<br/>LoopVersioning.cpp:342"] -.-> P
  LAA["LoopAccessAnalysis<br/>LoopVersioning.cpp:343"] -.-> P
  DT["DominatorTreeAnalysis<br/>LoopVersioning.cpp:344"] -.-> P
  MSSA["MemorySSAAnalysis, only if cached<br/>LoopVersioning.cpp:347"] -.-> P
  P --> ARC["addRuntimeChecks<br/>LoopUtils.cpp:2279"]
  P --> EXP["expandCodeForPredicate<br/>ScalarEvolutionExpander.cpp:2224"]
  P --> CL["cloneLoopWithPreheader<br/>CloneFunction.cpp:1054"]
  P --> DE["formDedicatedExitBlocks<br/>LoopUtils.cpp:58"]
  P --> LC["formLCSSARecursively<br/>LCSSA.cpp:469"]
```

Dashed = analysis result consumed. Solid = utility called.

[LoopInfo](../analysis/loop-info.md) and the [dominator tree](../analysis/dominator-tree.md) are updated in place and [preserved](../../llvm/lib/Transforms/Utils/LoopVersioning.cpp#L358). [MemorySSA](../analysis/memory-ssa.md) is preserved only if it was already cached.
SCEV is not in the preserved set. After each versioned loop the pass calls [`LAIs.clear()`](../../llvm/lib/Transforms/Utils/LoopVersioning.cpp#L331), because cached LAA results may refer to stale state.
The object keeps *references* to `LoopAccessInfo` and to its SCEV predicate, so those must stay alive until you have finished with it.

## Diagram 5: IR transformation

Input: the load-only stencil `B[i] = A[i] + A[i+1] + A[i+2]`, with no `noalias`. Command: `build/bin/opt -passes=loop-versioning -S stencil-mayalias.ll`.

Before:

```llvm
define void @stencil(ptr %A, ptr %B, i64 %n) {
entry:
  br label %loop
loop:
  %i = phi i64 [ 0, %entry ], [ %i.next, %loop ]
  %i.next = add nuw nsw i64 %i, 1
  %i2 = add nuw nsw i64 %i, 2
  %p0 = getelementptr inbounds i32, ptr %A, i64 %i
  %p1 = getelementptr inbounds i32, ptr %A, i64 %i.next
  %p2 = getelementptr inbounds i32, ptr %A, i64 %i2
  %pb = getelementptr inbounds i32, ptr %B, i64 %i
  %a0 = load i32, ptr %p0, align 4
  %a1 = load i32, ptr %p1, align 4
  %a2 = load i32, ptr %p2, align 4
  %s0 = add i32 %a0, %a1
  %s1 = add i32 %s0, %a2
  store i32 %s1, ptr %pb, align 4
  %c = icmp eq i64 %i.next, %n
  br i1 %c, label %exit, label %loop
exit:
  ret void
}
```

After (real output; the fallback body, unchanged address computations and exit blocks are trimmed, marked `...`):

```llvm
loop.lver.check:
  %0 = shl i64 %n, 2
  %scevgep = getelementptr i8, ptr %B, i64 %0
  %1 = add i64 %0, 8
  %scevgep1 = getelementptr i8, ptr %A, i64 %1
  %bound0 = icmp ult ptr %B, %scevgep1
  %bound1 = icmp ult ptr %A, %scevgep
  %found.conflict = and i1 %bound0, %bound1
  br i1 %found.conflict, label %loop.ph.lver.orig, label %loop.ph

loop.lver.orig:                                   ; preds = %loop.lver.orig, %loop.ph.lver.orig
  ...                                             ; plain copy of the original body

loop:                                             ; preds = %loop, %loop.ph
  ...
  %a0 = load i32, ptr %p0, align 4, !alias.scope !0
  %a1 = load i32, ptr %p1, align 4, !alias.scope !0
  %a2 = load i32, ptr %p2, align 4, !alias.scope !0
  %s0 = add i32 %a0, %a1
  %s1 = add i32 %s0, %a2
  store i32 %s1, ptr %pb, align 4, !alias.scope !3, !noalias !0
  ...
```

```mermaid
flowchart TD
  CHK["loop.lver.check<br/>do A[0..n+2) and B[0..n) overlap?"] -->|"conflict"| O["loop.lver.orig<br/>fallback clone"]
  CHK -->|"no conflict"| V["loop<br/>same instructions plus noalias metadata"]
  O --> E["exit"]
  V --> E
```

Arrows are control flow. The three loads of `A` form one pointer group, so one interval comparison covers them all: `B`'s start against `A`'s end, and `A`'s start against `B`'s end. The extra 8 bytes come from `A[i+2]`.
The check compares the *whole range touched by the loop* and runs once, so its cost does not grow with the trip count.
`!alias.scope !0` names the group of `A`, and `!noalias !0` on the store says "this does not touch that group". This is how the fact survives for later passes.

**What this unlocks.** On this input, `-passes=gvn` keeps all three loads. With `-passes=loop-versioning,gvn`, the versioned loop reuses `%a1` as the next iteration's `%a0`:

```llvm
  %a0 = phi i32 [ %a0.pre, %loop.ph ], [ %a1, %loop ]
  %a1 = load i32, ptr %p1, align 4, !alias.scope !0
  %a2 = load i32, ptr %p2, align 4, !alias.scope !0
```

(Only the PHI for `%a0` and the remaining loads are shown.) `%a1` is still loaded even though it equals the previous `%a2`. A predictive commoning pass should remove that one too.

## Relevance to predictive commoning

Directly reusable when a store may alias the loads you want to carry across iterations.

- Follow the client pattern in [`LoopVersioning LV(...)`](../../llvm/lib/Transforms/Scalar/LoopLoadElimination.cpp#L603): finish all legality and cost checks first, form LCSSA, version, then transform the original `Loop`.
- Pass only the checks you need. LLE's `collectMemchecks` shows how to filter LAA's list.
- Re-query SCEV after versioning. LLE drops candidates whose pointers are no longer AddRecs.
- Do not version loops with convergent operations or when optimizing for size, and keep a check budget. Every use duplicates the loop body.
- Call `annotateLoopWithNoAlias` if later passes should benefit. LLE does not.
- A store to the *same* array (`A[i+1] = ...`) is in the same dependence set, so no overlap check helps; it needs distance reasoning.

## Key source locations

| Function | Role |
|---|---|
| [`LoopVersioning::LoopVersioning`](../../llvm/lib/Transforms/Utils/LoopVersioning.cpp#L47) | Stores the checks and the SCEV predicate |
| [`versionLoop`](../../llvm/lib/Transforms/Utils/LoopVersioning.cpp#L54) | Emits checks, clones, wires the CFG |
| [`addPHINodes`](../../llvm/lib/Transforms/Utils/LoopVersioning.cpp#L159) | Merges values used after the loop |
| [`prepareNoAliasMetadata`](../../llvm/lib/Transforms/Utils/LoopVersioning.cpp#L205) | One alias scope per pointer group |
| [`annotateLoopWithNoAlias`](../../llvm/lib/Transforms/Utils/LoopVersioning.cpp#L246) | Annotates every load and store |
| [`getNoAliasMetadataFor`](../../llvm/lib/Transforms/Utils/LoopVersioning.cpp#L260) | Metadata lookup, also used when building VPlan |
| [`runImpl`](../../llvm/lib/Transforms/Utils/LoopVersioning.cpp#L299) | Loop filter of the wrapper pass |
| [`LoopVersioningPass::run`](../../llvm/lib/Transforms/Utils/LoopVersioning.cpp#L339) | Pass entry |
| [`addRuntimeChecks`](../../llvm/lib/Transforms/Utils/LoopUtils.cpp#L2279) | Emits the `bound0` / `bound1` comparisons |
| [`findDefsUsedOutsideOfLoop`](../../llvm/lib/Transforms/Utils/LoopUtils.cpp#L124) | Default input for `addPHINodes` |
