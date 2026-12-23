# Loop Invariant Code Motion (LICM)

LICM moves work out of loops: it *hoists* instructions whose result is the same every iteration into the *preheader* (the single block that runs just before the loop), *sinks* instructions only used after the loop into the exit blocks, and *promotes* a memory location with a fixed address into an SSA register for the duration of the loop. An *SSA value* is a virtual register assigned exactly once; a *PHI* node picks a value depending on which predecessor block was taken. Promotion is the closest thing in LICM to reusing a loaded value across iterations.

| Item | Value |
|---|---|
| `opt -passes=` | `licm` inside `loop-mssa(...)`; variant `lnicm` (whole loop nest) |
| Entry point | [`LICMPass::run`](../../llvm/lib/Transforms/Scalar/LICM.cpp#L255), then [`runOnLoop`](../../llvm/lib/Transforms/Scalar/LICM.cpp#L376) |
| Main files | [LICM.cpp](../../llvm/lib/Transforms/Scalar/LICM.cpp), [LICM.h](../../llvm/include/llvm/Transforms/Scalar/LICM.h) |
| Pass kind | loop pass (needs MemorySSA) |
| Default -O2/-O3 | twice around rotation in the simplification loop pipeline ([`LICMPass`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L599), [again](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L605)), after DSE ([late](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L701)), and after unrolling ([vector passes](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L1410)) |

## Diagram 1: High-level architecture

```mermaid
flowchart TD
  P["LICMPass::run<br/>LICM.cpp:255"] --> R["runOnLoop<br/>LICM.cpp:376"]
  L["LNICMPass::run<br/>LICM.cpp:291"] --> R
  R --> S["sinkRegion<br/>LICM.cpp:525"]
  R --> H["hoistRegion<br/>LICM.cpp:608"]
  R --> C["collectPromotionCandidates<br/>LICM.cpp:2047"]
  R --> M["promoteLoopAccessesToScalars<br/>LICM.cpp:1640"]
  S --> K["canSinkOrHoistInst<br/>LICM.cpp:927"]
  H --> K
  K --> CL["canHoistLoad<br/>LICM.cpp:887"]
  M --> LP["LoopPromoter<br/>LICM.cpp:1485"]
  F["SinkAndHoistLICMFlags<br/>LICM.cpp:354"] -.-> K
```

Solid = direct call (or construction); dashed = data used by the callee.

There are three independent phases (sink, hoist, promote) sharing one legality function, `canSinkOrHoistInst`. The flags object carries compile-time budgets: how many MemorySSA queries may be made and whether the loop has too many memory accesses to attempt promotion.

## Diagram 2: Execution flow

```mermaid
sequenceDiagram
  participant A as LICMPass::run
  participant R as runOnLoop
  participant S as sinkRegion
  participant H as hoistRegion
  participant M as promotion
  A->>R: loop plus dependencies
  R->>S: if dedicated exits (LICM.cpp:429)
  S->>S: isNotUsedOrFoldableInLoop, canSinkOrHoistInst, sink
  R->>H: if preheader (LICM.cpp:437)
  H->>H: hasLoopInvariantOperands, canSinkOrHoistInst, isSafeToExecuteUnconditionally, hoist
  loop until nothing more is promoted
    R->>M: collectPromotionCandidates
    R->>M: promoteLoopAccessesToScalars per must-alias set
  end
  R->>R: formLCSSARecursively if promoted (LICM.cpp:499)
  R->>R: forgetLoopDispositions if changed
```

Sinking runs first, walking blocks in reverse dominator order so uses are seen before definitions. Hoisting walks in reverse post order so definitions are seen before uses, which lets chains of invariant instructions leave in one pass. Promotion repeats because removing one location can make another pointer invariant.

`hoistRegion` also does small rewrites: an `fdiv` by an invariant divisor becomes a reciprocal multiply, and [`hoistArithmetics`](../../llvm/lib/Transforms/Scalar/LICM.cpp#L2818) reassociates expressions so that their invariant part can leave.

## Diagram 3: Decision flow

### 3a. Hoisting and sinking

[`runOnLoop`](../../llvm/lib/Transforms/Scalar/LICM.cpp#L376) first gives up on the whole loop if metadata disables LICM ([`hasDisableLICMTransformsHint`](../../llvm/lib/Transforms/Scalar/LICM.cpp#L384)). Sinking runs only with dedicated exits, hoisting only with a preheader. Each phase applies its own gate, then the shared check:

```mermaid
flowchart TD
  I["instruction, not in a subloop"] --> P{"phase"}
  P -->|hoist| H{"operands invariant"}
  P -->|sink| S{"no side effects, and unused<br/>or foldable in loop"}
  H -->|no| X["stay"]
  S -->|no| X
  H -->|yes| K{"canSinkOrHoistInst<br/>LICM.cpp:927"}
  S -->|yes| K
  K -->|no| X
  K -->|yes, sink| SK["sink<br/>can fail if a split is impossible"]
  K -->|yes, hoist| G{"speculatable and allowed,<br/>or guaranteed to execute<br/>LICM.cpp:1459"}
  G -->|no| X
  G -->|yes| Y["hoist"]
```

```mermaid
flowchart TD
  T{"kind of instruction<br/>isHoistableAndSinkableInst<br/>LICM.cpp:845"} -->|unsupported opcode| X["reject"]
  T -->|load| L{"canHoistLoad<br/>LICM.cpp:887"}
  T -->|store| W{"unordered, and only access<br/>or no conflicting access"}
  T -->|call| C{"not throwing, convergent or<br/>in presplit coroutine"}
  T -->|fence| F{"only memory access in loop"}
  T -->|pure| OK["accept"]
  L -->|volatile or ordered| X
  L -->|constant memory, invariant.load<br/>or invariant.start| OK
  L -->|clobbered in loop| X
  L -->|not clobbered| OK
  W -->|yes| OK
  W -->|no| X
  F -->|yes| OK
  F -->|no| X
  C -->|no| X
  C -->|yes| M{"memory effects ok"}
  M -->|yes| OK
  M -->|no| X
```

For calls, "memory effects ok" means: an `assume`, or accesses no memory, or only reads memory that the loop does not clobber, or only writes with no conflicting access. Any other call is rejected. An unordered atomic load is also rejected when the caller cannot promise it runs once per loop (LICM promises; LoopSink does not).

Solid arrows are control flow. A *clobber* is a write that may change the loaded memory.

Two questions are asked separately. *Is the value the same?* (operands and memory not modified). *Is it safe to run here?* A hoisted instruction may run even if the original would not have (for example a division guarded by an `if`), so it must be harmless to speculate or certain to execute. The first pipeline instance disables speculation (`AllowSpeculation=false`).

For sinking a load, [`pointerInvalidatedByLoop`](../../llvm/lib/Transforms/Scalar/LICM.cpp#L2170) is stricter than for hoisting: almost any write (MemoryDef) in the loop rejects it, because the walker cannot see cross-iteration clobbers.

### 3b. Scalar promotion, the nearest analogue of load reuse

```mermaid
flowchart TD
  G{"not disabled, preheader, dedicated exits,<br/>few accesses, no coro suspend, no catchswitch<br/>LICM.cpp:448"} -->|no| Z["no promotion"]
  G -->|yes| C["must-alias sets with a write,<br/>invariant pointer<br/>LICM.cpp:2047"]
  C -->|other write may alias| Z
  C --> T{"same type, unordered, not mixed atomic,<br/>atomics naturally aligned<br/>LICM.cpp:1837"}
  T -->|no| Z
  T -->|yes| D{"dereferenceable in preheader<br/>LICM.cpp:1866"}
  D -->|no| Z
  D -->|yes| S{"store safe to insert at exits"}
  S -->|yes| P["promote load and store"]
  S -->|no, loads exist| Q["promote loads only,<br/>stores stay"]
  S -->|no, no loads| Z
```

Solid arrows are control flow.

A candidate must have a **loop-invariant address** ([`isPotentiallyPromotable`](../../llvm/lib/Transforms/Scalar/LICM.cpp#L1978)). `a[i]` or `a[i-1]` is never a candidate; that gap is exactly what predictive commoning fills.

Whether a store is "safe to insert" is decided as follows ([`promoteLoopAccessesToScalars`](../../llvm/lib/Transforms/Scalar/LICM.cpp#L1640)):

- No reads of the location outside the set, and, if the loop may throw, the object is invisible on unwind.
- Then at least one of: a store is guaranteed to execute, or a store's block dominates every exit, or the object is writable and thread-local ([`isThreadLocalObject`](../../llvm/lib/Transforms/Scalar/LICM.cpp#L1620)). Otherwise a new store could introduce a data race.

### 3c. What LoopPromoter does

```mermaid
flowchart LR
  A["load in preheader<br/>LICM.cpp:1933"] --> B["SSAUpdater::AddAvailableValue"]
  B --> C["LoopPromoter run<br/>loads become SSA values"]
  C --> D["PHIs placed by SSAUpdater"]
  C --> E["insertStoresInLoopExitBlocks<br/>LICM.cpp:1531"]
```

Solid arrows are order of operations. The last box runs only for load-and-store promotion. The preheader load is skipped (poison is used) when no load is promoted and a store is guaranteed to execute.

The promoter reuses the generic `LoadAndStorePromoter` utility: tell it the value in the preheader and at each store, and it works out which PHIs are needed.

## Diagram 4: Dependencies

```mermaid
flowchart LR
  MS["MemorySSA + Updater"] -.-> LICM["LICM"]
  AA["AAResults, AliasSetTracker"] -.-> LICM
  DT["DominatorTree, LoopInfo"] -.-> LICM
  SI["ICFLoopSafetyInfo<br/>MustExecute.cpp:305"] -.-> LICM
  CAP["CaptureTracking, EarliestEscapeAnalysis"] -.-> LICM
  VT["ValueTracking speculation,<br/>AssumptionCache, TLI"] -.-> LICM
  TTI["TargetTransformInfo"] -.-> LICM
  SE["ScalarEvolution, optional"] -.-> LICM
  LICM --> U["SSAUpdater, formLCSSA"]
```

Solid = direct call; dashed = analysis consumed.

Related docs: [memory-ssa](../analysis/memory-ssa.md), [alias-analysis](../analysis/alias-analysis.md), [must-execute](../analysis/must-execute.md), [loop-info](../analysis/loop-info.md), [loop-simplify-lcssa](loop-simplify-lcssa.md). `TTI` is used to decide whether a use is free to fold inside the loop (no point sinking it then). If nothing changed all analyses are preserved; otherwise [`getLoopPassPreservedAnalyses`](../../llvm/lib/Analysis/LoopAnalysisManager.cpp#L141) plus MemorySSA, and SCEV's cached loop dispositions are dropped.

## Diagram 5: IR transformation

Command: `build/bin/opt -passes='loop-mssa(licm)' -S input.ll`

Before (accumulate into `*acc`, scaled by `*k`):

```llvm
define void @sum(ptr noalias dereferenceable(4) %acc, ptr noalias dereferenceable(4) %k, ptr noalias %a, i64 %n) {
entry:
  br label %loop
loop:
  %i = phi i64 [ 0, %entry ], [ %i.next, %loop ]
  %scale = load i32, ptr %k, align 4
  %p = getelementptr inbounds i32, ptr %a, i64 %i
  %v = load i32, ptr %p, align 4
  %m = mul i32 %v, %scale
  %old = load i32, ptr %acc, align 4
  %new = add i32 %old, %m
  store i32 %new, ptr %acc, align 4
  %i.next = add nuw nsw i64 %i, 1
  %c = icmp ult i64 %i.next, %n
  br i1 %c, label %loop, label %exit
exit:
  ret void
}
```

After (real output):

```llvm
entry:
  %scale = load i32, ptr %k, align 4
  %acc.promoted = load i32, ptr %acc, align 4
  br label %loop
loop:
  %new1 = phi i32 [ %acc.promoted, %entry ], [ %new, %loop ]
  %i = phi i64 [ 0, %entry ], [ %i.next, %loop ]
  %p = getelementptr inbounds i32, ptr %a, i64 %i
  %v = load i32, ptr %p, align 4
  %m = mul i32 %v, %scale
  %new = add i32 %new1, %m
  %i.next = add nuw nsw i64 %i, 1
  %c = icmp ult i64 %i.next, %n
  br i1 %c, label %loop, label %exit
exit:
  %new.lcssa = phi i32 [ %new, %loop ]
  store i32 %new.lcssa, ptr %acc, align 4
```

Load-only promotion: `*p` is updated under an `if`, and `%p` is not known to be writable. Input loop body: `%old = load i32, ptr %p` / `%v = load i32, ptr %q` / `if (%v > %old) store i32 %v, ptr %p`. Output (real, trimmed to the relevant lines):

```llvm
entry:
  %p.promoted = load i32, ptr %p, align 4
loop:
  %v2 = phi i32 [ %p.promoted, %entry ], [ %v1, %latch ]
  %c = icmp sgt i32 %v, %v2
then:
  store i32 %v, ptr %p, align 4          ; store stays
latch:
  %v1 = phi i32 [ %v, %then ], [ %v2, %loop ]
```

What it does **not** do: for `a[i] = a[i-1] + a[i]` (load `%pa = gep a, i-1`, load `%pb = gep a, i`, store `%pb`) the same command leaves the loop unchanged, both loads remain.

```mermaid
flowchart LR
  A["load *acc each iteration"] --> B["one load in preheader"]
  B --> C["PHI carries value round the loop"]
  C --> D["one store at exit"]
```

The PHI `%new1` is the register holding the memory value. Predictive commoning builds the same kind of header PHI, but fed by a value from an earlier iteration at a *different* address.

## Relevance to predictive commoning

- Reuse the recipe: initial load in the preheader, header PHI, `SSAUpdater`, and `MemorySSAUpdater` calls ([`promoteLoopAccessesToScalars`](../../llvm/lib/Transforms/Scalar/LICM.cpp#L1640)).
- Reuse the preheader-load safety test ([`isSafeToExecuteUnconditionally`](../../llvm/lib/Transforms/Scalar/LICM.cpp#L1459)); your initial loads of `a[i-1]` face the same question.
- LICM only handles distance 0 with an invariant address. Run your pass after LICM so invariant loads are already gone.
- Drop metadata that no longer holds when moving a load, as [`hoist`](../../llvm/lib/Transforms/Scalar/LICM.cpp#L1415) does. See [predictive-commoning](predictive-commoning.md).

## Key source locations

| Function | Location | Role |
|---|---|---|
| `LICMPass::run` | [`run`](../../llvm/lib/Transforms/Scalar/LICM.cpp#L255) | new-PM entry |
| `runOnLoop` | [`runOnLoop`](../../llvm/lib/Transforms/Scalar/LICM.cpp#L376) | orchestrates sink, hoist, promote |
| `sinkRegion` | [`sinkRegion`](../../llvm/lib/Transforms/Scalar/LICM.cpp#L525) | sink to exits, delete dead code |
| `hoistRegion` | [`hoistRegion`](../../llvm/lib/Transforms/Scalar/LICM.cpp#L608) | hoist to preheader |
| `canHoistLoad` | [`canHoistLoad`](../../llvm/lib/Transforms/Scalar/LICM.cpp#L887) | load legality |
| `canSinkOrHoistInst` | [`canSinkOrHoistInst`](../../llvm/lib/Transforms/Scalar/LICM.cpp#L927) | memory legality for any instruction |
| `sink` | [`sink`](../../llvm/lib/Transforms/Scalar/LICM.cpp#L1308) | clone into exit blocks |
| `hoist` | [`hoist`](../../llvm/lib/Transforms/Scalar/LICM.cpp#L1415) | move to preheader |
| `LoopPromoter` | [`LoopPromoter`](../../llvm/lib/Transforms/Scalar/LICM.cpp#L1485) | rewrite loads, emit exit stores |
| `promoteLoopAccessesToScalars` | [`promoteLoopAccessesToScalars`](../../llvm/lib/Transforms/Scalar/LICM.cpp#L1640) | promotion of one alias set |
| `collectPromotionCandidates` | [`collectPromotionCandidates`](../../llvm/lib/Transforms/Scalar/LICM.cpp#L2047) | find must-alias sets |
| `noConflictingReadWrites` | [`noConflictingReadWrites`](../../llvm/lib/Transforms/Scalar/LICM.cpp#L2129) | store and writeonly-call check |
