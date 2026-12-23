# Scalar Evolution (SCEV)

Scalar Evolution describes how integer and pointer values change as a loop runs. Its central object is the **add recurrence** (AddRec), written `{Start,+,Step}<%loop>`: the value is `Start` on iteration 0 and grows by `Step` each iteration. From these it derives loop trip counts, constant distances between addresses, and value ranges. Expressions are uniqued, so two values with the same expression share one `SCEV` pointer. The companion class `SCEVExpander` goes the other way and turns an expression back into IR.

| Item | Value |
|---|---|
| `opt` name | `print<scalar-evolution>` (printer); `verify<scalar-evolution>`; analysis name `scalar-evolution` ([`ScalarEvolutionAnalysis`](../../llvm/lib/Passes/PassRegistry.def#L391)) |
| Entry point | [`ScalarEvolutionAnalysis::run`](../../llvm/lib/Analysis/ScalarEvolution.cpp#L15135), then lazily [`getSCEV`](../../llvm/lib/Analysis/ScalarEvolution.cpp#L4436) and [`getBackedgeTakenCount`](../../llvm/lib/Analysis/ScalarEvolution.cpp#L8413) |
| Main files | `llvm/lib/Analysis/ScalarEvolution.cpp`, `llvm/include/llvm/Analysis/ScalarEvolution.h`, `llvm/lib/Transforms/Utils/ScalarEvolutionExpander.cpp` |
| Kind | Function analysis. The expander is a utility, not a pass |
| Pipeline position | Not scheduled as a pass. Computed on demand; every loop pipeline requests it in [`LoopStandardAnalysisResults`](../../llvm/lib/Transforms/Scalar/LoopPassManager.cpp#L220) |

## Diagram 1: High-level architecture

```mermaid
flowchart TD
  IR["LLVM IR value"]
  SE["ScalarEvolution<br/>ScalarEvolution.h:645"]
  VEM["ValueExprMap cache<br/>ScalarEvolution.h:1770"]
  UNI["UniqueSCEVs<br/>ScalarEvolution.h:2626"]
  NODES["SCEV nodes: SCEVConstant, SCEVUnknown,<br/>SCEVAddExpr, SCEVMulExpr"]
  AR["SCEVAddRecExpr<br/>ScalarEvolutionExpressions.h:328"]
  BTI["BackedgeTakenInfo<br/>ScalarEvolution.h:1828"]
  PSE["PredicatedScalarEvolution<br/>ScalarEvolution.h:2722"]
  PRED["SCEVUnionPredicate<br/>ScalarEvolution.h:604"]
  EXP["SCEVExpander<br/>ScalarEvolutionExpander.h:65"]
  OUT["New IR instructions"]
  IR -.-> SE
  SE -.-> VEM
  SE -.-> UNI
  UNI -.-> NODES
  UNI -.-> AR
  SE -.-> BTI
  PSE -.-> SE
  PSE -.-> PRED
  EXP -.-> SE
  EXP -.-> OUT
```

Legend: every edge is dashed because this is a data or ownership map, not a call graph.

- `ScalarEvolution` owns the caches. `ValueExprMap` maps IR value to expression; `UniqueSCEVs` guarantees one object per distinct expression, so `==` on pointers is a cheap equality test.
- Anything it cannot model, such as a loaded value, becomes a `SCEVUnknown`: an opaque leaf that can still take part in larger expressions.
- `PredicatedScalarEvolution` is an optional layer that says "this is an AddRec *if* these runtime conditions hold".
- `SCEVExpander` is the only part that writes IR.

## Diagram 2: Execution flow

### 2a: From an IR value to an AddRec

```mermaid
flowchart TD
  A["getSCEV<br/>ScalarEvolution.cpp:4436"] --> B["getExistingSCEV<br/>ScalarEvolution.cpp:4444"]
  A --> C["createSCEVIter<br/>ScalarEvolution.cpp:7450"]
  C --> D["createSCEV<br/>ScalarEvolution.cpp:7724"]
  D --> E["createNodeForGEP<br/>ScalarEvolution.cpp:6168"]
  E --> F["getGEPExpr<br/>ScalarEvolution.cpp:3650"]
  D --> G["createNodeForPHI<br/>ScalarEvolution.cpp:5919"]
  G --> H["createAddRecFromPHI<br/>ScalarEvolution.cpp:5662"]
  H --> I["createSimpleAffineAddRec<br/>ScalarEvolution.cpp:5601"]
  I --> J["getAddRecExpr<br/>ScalarEvolution.cpp:3615"]
  H --> J
  J --> K["getOrCreateAddRecExpr<br/>ScalarEvolution.cpp:2912"]
```

Legend: solid = direct call (`getAddRecExpr` is reached through its two-operand overload at line 3596).

- `createSCEVIter` uses an explicit worklist rather than recursion: operands are given expressions first, then the value itself.
- A header PHI is the seed of every AddRec. The fast path matches `phi(Start, phi + Invariant)` or the pointer form with a `getelementptr` (GEP, LLVM's address arithmetic).
- The slow path temporarily calls the PHI "unknown", analyses the backedge value, and looks for `unknown + Accum`. If found, it replaces the guess and forgets everything built on it.
- A GEP needs no special recurrence logic. `getGEPExpr` builds `base + index * size`, and the add/multiply folders push the arithmetic into the index's AddRec. This is how `a[i]` becomes `{%a,+,4}`.

### 2b: Backedge-taken count

The backedge-taken count (BTC) is how many times control returns to the header. The trip count is normally BTC + 1.

```mermaid
flowchart TD
  A["getBackedgeTakenCount<br/>ScalarEvolution.cpp:8413"] --> B["getBackedgeTakenInfo<br/>ScalarEvolution.cpp:8470"]
  B --> C["computeBackedgeTakenCount<br/>ScalarEvolution.cpp:8923"]
  C --> D["computeExitLimit<br/>ScalarEvolution.cpp:9032"]
  D --> E["computeExitLimitFromCond<br/>ScalarEvolution.cpp:9069"]
  E --> F["computeExitLimitFromCondCached<br/>ScalarEvolution.cpp:9109"]
  F --> G["computeExitLimitFromCondImpl<br/>ScalarEvolution.cpp:9123"]
  G --> H["computeExitLimitFromICmp<br/>ScalarEvolution.cpp:9262"]
  H --> I["howManyLessThans<br/>ScalarEvolution.cpp:13417"]
  H --> J["howFarToZero<br/>ScalarEvolution.cpp:10711"]
  G --> K["computeExitCountExhaustively<br/>ScalarEvolution.cpp:9942"]
```

Legend: solid = direct call.

- Each exiting block is solved separately, then the results are combined (a minimum over the exits).
- `i < n` goes to `howManyLessThans`; `i != n` becomes "how many steps until `i - n` is zero" in `howFarToZero`.
- Three answers are kept: `Exact`, `SymbolicMaximum` (an upper-bound expression) and `ConstantMaximum`. An early-exit loop often has only the last two.
- Computing a BTC discards cached expressions that use the loop, because they can now be made more precise. Hold SCEV pointers if you like (they are not freed), but re-query for the best answer.

### 2c: Back to IR with SCEVExpander

```mermaid
flowchart TD
  A["expandCodeFor<br/>ScalarEvolutionExpander.cpp:1566"] --> B["expand<br/>ScalarEvolutionExpander.cpp:1637"]
  B --> C["findExistingExpansionAndDropPoisonFlags<br/>ScalarEvolutionExpander.cpp:1618"]
  C --> D["FindValueInExprValueMap<br/>ScalarEvolutionExpander.cpp:1584"]
  B --> E["visitAddRecExpr<br/>ScalarEvolutionExpander.cpp:1321"]
  B --> F["visitAddExpr<br/>ScalarEvolutionExpander.cpp:519"]
  B --> G["fixupLCSSAFormFor<br/>ScalarEvolutionExpander.cpp:2414"]
  E --> H["expandAddRecExprLiterally<br/>ScalarEvolutionExpander.cpp:1164"]
  E --> I["expandAddToGEP<br/>ScalarEvolutionExpander.cpp:373"]
```

Legend: solid = direct call; `expand` reaches the `visit...` methods through the visitor's `visit(S)` dispatch at line 1709.

- `expand` first moves the insertion point as far out of the loop nest as is safe, then tries to reuse an existing instruction that dominates it.
- In the default canonical mode an AddRec is rebuilt from the loop's canonical counter, which may *create* a new induction variable if there is none.
- An expression that is loop-invariant, such as an AddRec's start value, expands to plain preheader code with no PHI.
- [`SCEVExpanderCleaner`](../../llvm/lib/Transforms/Utils/ScalarEvolutionExpander.cpp#L2539) deletes the inserted code again unless `markResultUsed` was called. Use it when you expand speculatively.

## Diagram 3: Decision flow

### 3a: Does a PHI become an AddRec?

```mermaid
flowchart TD
  A["createAddRecFromPHI<br/>ScalarEvolution.cpp:5662"] --> B{"PHI in a loop header?"}
  B -- no --> X["return nullptr"]
  B -- yes --> C{"One unique start and<br/>one unique backedge value?"}
  C -- no --> X
  C -- yes --> D{"createSimpleAffineAddRec matches?<br/>ScalarEvolution.cpp:5695"}
  D -- yes --> OK["AddRec"]
  D -- no --> E{"Backedge value is a SCEVAddExpr?"}
  E -- yes --> F{"It contains the PHI, and the rest is<br/>loop invariant or an AddRec of this loop?"}
  F -- yes --> OK
  F -- no --> X
  E -- no --> G{"PHI is the backedge value<br/>shifted by one iteration?"}
  G -- yes --> OK2["Shifted expression"]
  G -- no --> X
  X --> U["createNodeForPHI tries simplification<br/>and select forms, else getUnknown<br/>ScalarEvolution.cpp:5919"]
```

Solid arrows are control flow.

- "Shifted by one iteration" handles `j` following `i` one step behind: `phi(0, i)` with `i = {1,+,1}` is itself `{0,+,1}`.
- That is the integer version of what predictive commoning creates for loaded values. For a *loaded* value the backedge input is a `SCEVUnknown`, so the new PHI is simply unknown to SCEV.

### 3b: Is the distance between two addresses a constant?

```mermaid
flowchart TD
  A["computeConstantDifference<br/>ScalarEvolution.cpp:12503"] --> B{"Same SCEV pointer?"}
  B -- yes --> D["Return accumulated difference"]
  B -- no --> C{"Both AddRecs?"}
  C -- yes --> E{"Same loop, both affine,<br/>same step?"}
  E -- no --> N["nullopt"]
  E -- yes --> F["Compare the start values"]
  F --> B
  C -- no --> G{"Same constant multiplier?"}
  G -- yes --> H["Strip it and scale the difference"]
  H --> B
  G -- no --> I{"Add operands cancel?"}
  I -- "fully" --> D
  I -- "one term left on each side" --> B
  I -- no --> N
```

Solid arrows are control flow. The loop runs at most 8 times to bound compile time.

- [`computeConstantDifference`](../../llvm/lib/Analysis/ScalarEvolution.cpp#L12503) creates no new expressions and is the cheap choice when only a constant is useful.
- [`getMinusSCEV`](../../llvm/lib/Analysis/ScalarEvolution.cpp#L4537) returns the full symbolic difference. For pointers with different bases it returns `SCEVCouldNotCompute`, so check for that before using the result.
- For `a[i]` and `a[i+1]`, both starts reduce to `%a` and `4 + %a`, giving 4 bytes.
- The higher-level [`getPointersDiff`](../../llvm/lib/Analysis/LoopAccessAnalysis.cpp#L2775) strips constant GEP offsets first and falls back to this function.

### 3c: When is an exact BTC available?

```mermaid
flowchart TD
  A["For each exiting block<br/>computeBackedgeTakenCount<br/>ScalarEvolution.cpp:8923"] --> B{"Loop has a single latch and<br/>the exiting block dominates it?"}
  B -- no --> N["This exit: CouldNotCompute"]
  B -- yes --> C{"Terminator is a branch or<br/>a single-exit switch?"}
  C -- no --> N
  C -- yes --> D{"Condition solvable from AddRecs?"}
  D -- no --> E["Try computeExitCountExhaustively,<br/>computeShiftCompareExitLimit"]
  E -- fails --> N
  E -- works --> K["This exit: known count"]
  D -- yes --> K
  K --> L{"All exits known?"}
  N --> M["Exact BTC: CouldNotCompute.<br/>Constant or symbolic max may still exist"]
  L -- no --> M
  L -- yes --> O["Exact BTC: umin_seq of all exits<br/>getUMinFromMismatchedTypes<br/>ScalarEvolution.cpp:8755"]
```

Solid arrows are control flow. Exits whose condition is a constant that never exits are skipped, and so are switches whose exits only reach `unreachable`.

- One unsolvable exit is enough to lose the exact count for the whole loop.
- `getPredicatedBackedgeTakenCount` can succeed where the plain query fails, at the price of runtime checks.

## Diagram 4: Dependencies

### 4a: Inputs and invalidation

```mermaid
flowchart LR
  AC["AssumptionAnalysis"] -.-> SE["ScalarEvolutionAnalysis::run<br/>ScalarEvolution.cpp:15135"]
  DT["DominatorTreeAnalysis"] -.-> SE
  LI["LoopAnalysis"] -.-> SE
  TLI["TargetLibraryAnalysis"] -.-> SE
  SE -.-> INV["invalidate<br/>ScalarEvolution.cpp:15121"]
  FL["forgetLoop<br/>ScalarEvolution.cpp:8564"] --> FB["forgetBackedgeTakenCounts<br/>ScalarEvolution.cpp:14669"]
  FL --> VC["visitAndClearUsers<br/>ScalarEvolution.cpp:8537"]
  FV["forgetValue<br/>ScalarEvolution.cpp:8602"] --> VC
  FL --> FM["forgetMemoizedResults<br/>ScalarEvolution.cpp:14688"]
  FV --> FM
  CB["SCEVCallbackVH::allUsesReplacedWith<br/>ScalarEvolution.cpp:14081"] --> FV
```

Legend: solid = direct call; dashed = input or conceptual dependency.

- The whole result is dropped if it is not preserved, or if assumptions, the dominator tree or loop info are invalidated.
- A pass that *preserves* SCEV must tell it what changed. Pick the narrowest call that covers the edit:

| Call | Use when |
|---|---|
| [`forgetValue`](../../llvm/lib/Analysis/ScalarEvolution.cpp#L8602) | One instruction now computes something else; also forgets its users |
| [`forgetLoop`](../../llvm/lib/Analysis/ScalarEvolution.cpp#L8564) | Trip count or loop body structure changed; also forgets inner loops |
| [`forgetTopmostLoop`](../../llvm/lib/Analysis/ScalarEvolution.cpp#L8598) | The change can affect enclosing loops |
| [`forgetLcssaPhiWithNewPredecessor`](../../llvm/lib/Analysis/ScalarEvolution.cpp#L8629) | An exit PHI gained an incoming edge |
| [`forgetBlockAndLoopDispositions`](../../llvm/lib/Analysis/ScalarEvolution.cpp#L8679) | Instructions moved between blocks or loops but compute the same value |

- Deleting an instruction or calling `replaceAllUsesWith` is handled automatically by value handles: [`deleted`](../../llvm/lib/Analysis/ScalarEvolution.cpp#L14073) and [`allUsesReplacedWith`](../../llvm/lib/Analysis/ScalarEvolution.cpp#L14081). Changing one operand with `setOperand` is not.

### 4b: PredicatedScalarEvolution

```mermaid
flowchart LR
  G["PredicatedScalarEvolution::getAsAddRec<br/>ScalarEvolution.cpp:15703"] --> C["convertSCEVToAddRecWithPredicates<br/>ScalarEvolution.cpp:15376"]
  C --> R["SCEVPredicateRewriter<br/>ScalarEvolution.cpp:15248"]
  R --> P["createAddRecFromPHIWithCasts<br/>ScalarEvolution.cpp:5515"]
  G --> A["addPredicates<br/>ScalarEvolution.cpp:15683"]
  A --> S["addPredicate<br/>ScalarEvolution.cpp:15675"]
  S -.-> U["SCEVUnionPredicate: wrap and equality conditions"]
  U -.-> E["SCEVExpander::expandCodeForPredicate<br/>ScalarEvolutionExpander.cpp:2224"]
  E -.-> V["Runtime check, for example LoopVersioning.cpp:78<br/>expandCodeForPredicate"]
```

Legend: solid = direct call; dashed = data flow.

- Example: a 32-bit index widened with `zext` might wrap, so plain SCEV cannot call the address an AddRec. PSE records "assume it does not wrap" and then can.
- The assumption is a debt. Whoever uses the result must emit the check, normally through [loop versioning](../transforms/loop-versioning.md).
- Predicates can only be added, never removed. Copy the object if you want to experiment.

## Diagram 5: IR in, analysis result out

Input: the predictive commoning shape `b[i] = a[i] + a[i+1]`.

```llvm
loop:
  %i = phi i64 [ 0, %entry ], [ %i.next, %loop ]
  %i.next = add nuw nsw i64 %i, 1
  %p0 = getelementptr inbounds i32, ptr %a, i64 %i
  %v0 = load i32, ptr %p0, align 4
  %p1 = getelementptr inbounds i32, ptr %a, i64 %i.next
  %v1 = load i32, ptr %p1, align 4
  %s = add i32 %v0, %v1
  %q = getelementptr inbounds i32, ptr %b, i64 %i
  store i32 %s, ptr %q, align 4
  %c = icmp slt i64 %i.next, %n
  br i1 %c, label %loop, label %exit
```

`build/bin/opt -passes='print<scalar-evolution>' -disable-output reuse.ll` (condensed: one line per value; ranges, exit values and some instructions removed)

```text
  %i   -->  {0,+,1}<nuw><nsw><%loop>
  %p0  -->  {%a,+,4}<nuw><%loop>          LoopDispositions: { %loop: Computable }
  %v0  -->  %v0                           LoopDispositions: { %loop: Variant }
  %p1  -->  {(4 + %a),+,4}<nuw><%loop>    LoopDispositions: { %loop: Computable }
  %s   -->  (%v1 + %v0)                   LoopDispositions: { %loop: Variant }
Loop %loop: backedge-taken count is (-1 + %n)
Loop %loop: constant max backedge-taken count is i64 9223372036854775806
Loop %loop: symbolic max backedge-taken count is (-1 + %n)
Loop %loop: Trip multiple is 1
```

Predicated result, for a loop indexing with `zext i32 %j to i64` where `%j` has no no-wrap flags. `build/bin/opt -passes='print<access-info>' -disable-output pred.ll` (trimmed):

```text
    SCEV assumptions:
    {%start,+,1}<%loop> Added Flags: <nusw>
    Expressions re-written:
    [PSE]  %p = getelementptr inbounds i32, ptr %a, i64 %j.ext:
      ((4 * (zext i32 {%start,+,1}<%loop> to i64))<nuw><nsw> + %a)<nuw>
      --> {((4 * (zext i32 %start to i64))<nuw><nsw> + %a),+,4}<%loop>
```

Expander result: [indvars](../transforms/indvars.md) replaces the final value of `x = 7, 10, 13, ...` with a closed form. `build/bin/opt -S -passes=indvars expand.ll` (exit block only):

```llvm
exit:                                             ; preds = %loop
  %smax = call i64 @llvm.smax.i64(i64 %n, i64 1)
  %0 = mul i64 %smax, 3
  %1 = add i64 %0, 4
  ret i64 %1
```

```mermaid
flowchart LR
  P0["p0: start a, step 4"] -.-> D["Constant difference: 4 bytes"]
  P1["p1: start a + 4, step 4"] -.-> D
  D -.-> K["4 bytes / step 4 = 1 iteration"]
  K -.-> R["v0 in iteration i+1 reads the address<br/>v1 read in iteration i"]
```

Legend: dashed = reasoning steps, not calls.

- The two addresses share a step and differ by a constant that is a multiple of it, so one load revisits the other's address exactly one iteration later.
- SCEV proves the *addresses* match. It says nothing about whether a store changed the memory in between.

## Relevance to predictive commoning

- **Group loads** by loop, step and pointer base: take `getSCEV(ptr)`, require an affine AddRec for this loop, then call `computeConstantDifference`. A difference divisible by a nonzero constant step gives the reuse distance in iterations.
- **Seed the PHIs** by expanding `AddRec->getStart()` in the preheader with `SCEVExpander`. Loop load elimination already does this for store-to-load reuse ([`InitialPtr`](../../llvm/lib/Transforms/Scalar/LoopLoadElimination.cpp#L441)). Check [`isSafeToExpand`](../../llvm/lib/Transforms/Utils/ScalarEvolutionExpander.cpp#L2511) first.
- **Watch speculation.** With distance D, the preheader loads elements the original loop reads only in iterations up to D-1. Use the BTC to prove at least D iterations, or guard or peel. `isSafeToExpand` covers the address arithmetic, not the load.
- **PSE needs a runtime check**, so only use `getAsAddRec` if the pass is willing to version the loop.
- **Invalidation is light.** Replacing a load by `replaceAllUsesWith` and erasing it notifies SCEV. If you unroll or peel to remove PHI copies, call `forgetLoop`.
- SCEV gives no aliasing facts; pair it with [loop access analysis](loop-access-analysis.md) or [MemorySSA](memory-ssa.md).

## Key source locations

| Function | Location | Role |
|---|---|---|
| `getSCEV` | [`getSCEV`](../../llvm/lib/Analysis/ScalarEvolution.cpp#L4436) | Expression for an IR value |
| `createAddRecFromPHI` | [`createAddRecFromPHI`](../../llvm/lib/Analysis/ScalarEvolution.cpp#L5662) | Header PHI to recurrence |
| `getAddRecExpr` | [`getAddRecExpr`](../../llvm/lib/Analysis/ScalarEvolution.cpp#L3615) | Build and simplify an AddRec |
| `getGEPExpr` | [`getGEPExpr`](../../llvm/lib/Analysis/ScalarEvolution.cpp#L3684) | Address as base plus byte offset |
| `getMinusSCEV` | [`getMinusSCEV`](../../llvm/lib/Analysis/ScalarEvolution.cpp#L4537) | Symbolic difference |
| `computeConstantDifference` | [`computeConstantDifference`](../../llvm/lib/Analysis/ScalarEvolution.cpp#L12503) | Constant difference or nothing |
| `getPointerBase` | [`getPointerBase`](../../llvm/lib/Analysis/ScalarEvolution.cpp#L4700) | Base object of an address |
| `isLoopInvariant` | [`isLoopInvariant`](../../llvm/lib/Analysis/ScalarEvolution.cpp#L14575) | Invariance test on an expression |
| `isKnownPredicate` | [`isKnownPredicate`](../../llvm/lib/Analysis/ScalarEvolution.cpp#L11502) | Prove a comparison |
| `isLoopEntryGuardedByCond` | [`isLoopEntryGuardedByCond`](../../llvm/lib/Analysis/ScalarEvolution.cpp#L12160) | Prove a fact on loop entry |
| `getBackedgeTakenCount` | [`getBackedgeTakenCount`](../../llvm/lib/Analysis/ScalarEvolution.cpp#L8413) | Loop BTC |
| `getSmallConstantTripCount` | [`getSmallConstantTripCount`](../../llvm/lib/Analysis/ScalarEvolution.cpp#L8286) | Small constant trip count or 0 |
| `forgetLoop` | [`forgetLoop`](../../llvm/lib/Analysis/ScalarEvolution.cpp#L8564) | Drop facts about a loop |
| `getAsAddRec` | [`getAsAddRec`](../../llvm/lib/Analysis/ScalarEvolution.cpp#L15703) | AddRec under predicates |
| `expandCodeFor` | [`expandCodeFor`](../../llvm/lib/Transforms/Utils/ScalarEvolutionExpander.cpp#L1566) | Expression to IR |
