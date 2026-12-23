# Induction Variable Simplification (indvars)

An *induction variable* (IV) is a value that changes by a regular step each iteration, like `i`. This pass canonicalizes IVs: it removes redundant ones, widens narrow ones to the native register width, removes sign/zero extensions, rewrites values used after the loop into closed forms, and simplifies exit tests.

| Item | Value |
|---|---|
| `opt -passes=` | `indvars` (loop pass) |
| Entry point | [`IndVarSimplifyPass::run`](../../llvm/lib/Transforms/Scalar/IndVarSimplify.cpp#L2190) |
| Main files | `Scalar/IndVarSimplify.cpp`, `Utils/SimplifyIndVar.cpp` |
| Default -O2/-O3 | [`IndVarSimplifyPass`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L613) after [loop-idiom](loop-idiom.md) (O1: [`IndVarSimplifyPass`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L438); also full-LTO post-link above O1: [`IndVarSimplifyPass`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L2229)) |

## Diagram 1: High-level architecture

```mermaid
flowchart TD
  R["IndVarSimplifyPass::run<br/>IndVarSimplify.cpp:2190"] --> I["IndVarSimplify::run<br/>IndVarSimplify.cpp:2027"]
  I --> SX["simplifyAndExtend<br/>IndVarSimplify.cpp:666"]
  SX --> SU["simplifyUsersOfIV<br/>SimplifyIndVar.cpp:1055"]
  SX --> W["createWideIV<br/>SimplifyIndVar.cpp:2308"]
  I --> EV["rewriteLoopExitValues<br/>LoopUtils.cpp:1876"]
  I --> CG["replaceCongruentIVs<br/>ScalarEvolutionExpander.cpp:1856"]
  I --> OE["optimizeLoopExits<br/>IndVarSimplify.cpp:1628"]
  I --> LF["linearFunctionTestReplace<br/>IndVarSimplify.cpp:1023"]
```

Solid arrows are direct calls.

`IndVarSimplify::run` is a fixed sequence of independent clean-ups. `SimplifyIndvar` (in Utils) walks the users of one IV and simplifies each, and is shared with the unroller through `simplifyLoopIVs`.

## Diagram 2: Execution flow

```mermaid
flowchart TD
  A["rewriteNonIntegerIVs :2045"] --> B["simplifyAndExtend: simplify users, widen IVs if enabled :2062"]
  B --> C["rewriteLoopExitValues, unless replexitval is never :2069"]
  C --> D["replaceCongruentIVs :2077"]
  D --> E["canonicalizeExitCondition :2081"]
  E --> F["optimizeLoopExits :2084"]
  F --> G["predicateLoopExits :2094"]
  G --> H["unless LFTR is disabled, per exiting block: needsLFTR, FindLoopCounter, linearFunctionTestReplace"]
  H --> J["delete dead instructions"]
  J --> K["sinkUnusedInvariants"]
  K --> L["rewriteFirstIterationLoopExitValues"]
```

Arrows are execution order inside [`IndVarSimplify::run`](../../llvm/lib/Transforms/Scalar/IndVarSimplify.cpp#L2027); line numbers are in that file.

*LFTR* (linear function test replacement) rewrites the loop's exit test as an equality compare of a simple counter against a precomputed limit.

## Diagram 3: Decision flow

```mermaid
flowchart TD
  A{"loop-simplify form?"} -->|no| X["return false"]
  A -->|yes| B["run the clean-ups"]
  B --> C{"LFTR enabled, exit is a conditional branch of this loop?"}
  C -->|no| Z["skip this exit"]
  C -->|yes| D{"needsLFTR"}
  D -->|no| Z
  D -->|yes| E{"exit count computable and not zero?"}
  E -->|no| Z
  E -->|yes| F{"FindLoopCounter finds a usable IV?"}
  F -->|no| Z
  F -->|yes| G{"cheap and safe to expand?"}
  G -->|no| Z
  G -->|yes| H["linearFunctionTestReplace"]
```

Arrows mean control flow. The pass also requires LCSSA form (asserted, not rejected).

There are no memory legality checks here: the pass only rewrites integer and pointer arithmetic and control conditions, relying on ScalarEvolution proofs.

## Diagram 4: Dependencies

```mermaid
flowchart LR
  P["indvars"] -.-> SE["ScalarEvolution"]
  P -.-> LI["LoopInfo"]
  P -.-> DT["DominatorTree"]
  P -.-> TTI["TargetTransformInfo"]
  P -.-> TLI["TargetLibraryInfo"]
  P -.-> MS["MemorySSA, updated if present"]
  P --> EX["SCEVExpander"]
```

Solid arrows are direct use of a helper class; dashed arrows are analyses consumed.

It preserves the CFG analyses and the standard loop analyses, and may ask for an extra round of loop unswitching. It calls `forgetTopmostLoop` or `forgetLoop` after changing exits. See [scalar-evolution](../analysis/scalar-evolution.md), [iv-users](../analysis/iv-users.md), [loop-info](../analysis/loop-info.md).

## Diagram 5: IR transformation

Input (excerpt) with two identical counters and a 32-bit index:

```llvm
loop:
  %i = phi i32 [ 0, %entry ], [ %i.next, %loop ]
  %j = phi i32 [ 0, %entry ], [ %j.next, %loop ]
  %idx = sext i32 %i to i64
  %p = getelementptr inbounds i32, ptr %a, i64 %idx
  store i32 %j, ptr %p, align 4
  %i.next = add nsw i32 %i, 1
  %j.next = add nsw i32 %j, 1
  %c = icmp slt i32 %i.next, %n
  br i1 %c, label %loop, label %loopexit
```

Output of `build/bin/opt -passes=indvars -S iv.ll` (excerpt; the file sets `target datalayout = "n8:16:32:64"`):

```llvm
loop:
  %indvars.iv = phi i64 [ 0, %loop.preheader ], [ %indvars.iv.next, %loop ]
  %i = phi i32 [ %i.next, %loop ], [ 0, %loop.preheader ]
  %p = getelementptr inbounds i32, ptr %a, i64 %indvars.iv
  store i32 %i, ptr %p, align 4
  %indvars.iv.next = add nuw nsw i64 %indvars.iv, 1
  %i.next = add nuw nsw i32 %i, 1
  %exitcond = icmp ne i64 %indvars.iv.next, %wide.trip.count
  br i1 %exitcond, label %loop, label %loopexit
```

```mermaid
flowchart LR
  A["sext of i each iteration"] --> B["64-bit IV indvars.iv"]
  C["i and j, identical"] --> D["only i remains"]
  E["slt exit test"] --> F["ne against wide.trip.count"]
```

The `%j` PHI is gone, the `sext` is gone, and the exit test is an equality compare. `%i` stays because it is still stored.

## Relevance to predictive commoning

- It runs before the point where a commoning pass would naturally sit, so expect a canonical, widened IV and no duplicate IVs. That makes SCEV of load addresses simple `{base,+,step}` recurrences.
- Nothing here reuses loaded values. If your pass creates new PHIs or IVs, [`replaceCongruentIVs`](../../llvm/lib/Transforms/Utils/ScalarEvolutionExpander.cpp#L1856) shows how duplicates are merged, but it only handles SCEV-able header PHIs, so PHIs of loaded values are not merged by it in any useful way.

## Key source locations

| Function | Location | Role |
|---|---|---|
| `IndVarSimplify::run` | [`run`](../../llvm/lib/Transforms/Scalar/IndVarSimplify.cpp#L2027) | the sequence of steps |
| `simplifyAndExtend` | [`simplifyAndExtend`](../../llvm/lib/Transforms/Scalar/IndVarSimplify.cpp#L666) | IV user simplification and widening |
| `simplifyUsers` | [`simplifyUsers`](../../llvm/lib/Transforms/Utils/SimplifyIndVar.cpp#L957) | worklist over IV users |
| `eliminateIVUser` | [`eliminateIVUser`](../../llvm/lib/Transforms/Utils/SimplifyIndVar.cpp#L642) | compare, remainder, overflow, trunc rewrites |
| `createWideIV` | [`createWideIV`](../../llvm/lib/Transforms/Utils/SimplifyIndVar.cpp#L2308) | build the wide IV |
| `needsLFTR` | [`needsLFTR`](../../llvm/lib/Transforms/Scalar/IndVarSimplify.cpp#L784) | is the exit test already canonical |
| `linearFunctionTestReplace` | [`linearFunctionTestReplace`](../../llvm/lib/Transforms/Scalar/IndVarSimplify.cpp#L1023) | rewrite the exit test |
| `simplifyLoopIVs` | [`simplifyLoopIVs`](../../llvm/lib/Transforms/Utils/SimplifyIndVar.cpp#L1068) | used by the unroller |
