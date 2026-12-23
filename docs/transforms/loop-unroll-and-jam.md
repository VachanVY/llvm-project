# Loop Unroll-and-Jam

*Unroll-and-jam* unrolls an **outer** loop and then fuses ("jams") the copies of the inner loop into one, so work from several outer iterations runs side by side in one inner loop. It is legal only if reordering the memory accesses this way respects every dependence.

| Item | Value |
|---|---|
| `opt -passes=` | `loop-unroll-and-jam` (loop-nest pass) |
| Entry point | [`LoopUnrollAndJamPass::run`](../../llvm/lib/Transforms/Scalar/LoopUnrollAndJamPass.cpp#L425) |
| Main files | `Scalar/LoopUnrollAndJamPass.cpp`, `Utils/LoopUnrollAndJam.cpp` |
| Default -O2/-O3 | not in the default pipeline: the [`LoopUnrollAndJamPass`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L1375) slot is guarded by `enable_unroll_and_jam`, which [defaults to false](../../llvm/lib/Passes/PassesOptions.td#L81) (`enable-unroll-and-jam`) |

## Diagram 1: High-level architecture

```mermaid
flowchart TD
  R["LoopUnrollAndJamPass::run<br/>LoopUnrollAndJamPass.cpp:425"] --> T["tryToUnrollAndJamLoop<br/>LoopUnrollAndJamPass.cpp:247"]
  T --> S["isSafeToUnrollAndJam<br/>LoopUnrollAndJam.cpp:856"]
  T --> C["computeUnrollAndJamCount<br/>LoopUnrollAndJamPass.cpp:124"]
  C --> U0["computeUnrollCount<br/>LoopUnrollPass.cpp:976"]
  T --> J["UnrollAndJamLoop<br/>LoopUnrollAndJam.cpp:214"]
  S --> D["checkDependencies<br/>LoopUnrollAndJam.cpp:750"]
  J --> RT["UnrollRuntimeLoopRemainder<br/>LoopUnrollRuntime.cpp:673"]
  J --> SU["simplifyLoopAfterUnroll<br/>LoopUnroll.cpp:368"]
```

Solid arrows are direct calls.

Safety is checked first, then a factor is chosen (reusing the unroller's cost model), then the IR is rewritten.

## Diagram 2: Execution flow

```mermaid
sequenceDiagram
  participant Run as LoopUnrollAndJamPass run
  participant Try as tryToUnrollAndJamLoop
  participant Safe as isSafeToUnrollAndJam
  participant Cnt as computeUnrollAndJamCount
  participant Jam as UnrollAndJamLoop
  Run->>Run: build DependenceInfo
  Run->>Try: each loop of the nest from a worklist
  Try->>Try: TTI preferences and pragmas
  Try->>Safe: loop shape and dependences
  Safe-->>Try: yes or no
  Try->>Cnt: outer and inner trip counts and sizes
  Cnt-->>Try: Count
  Try->>Jam: Count greater than 1
  Jam->>Jam: optional remainder loop, clone Fore, Sub and Aft blocks
  Jam->>Jam: rewire branches, update DomTree, simplify
```

*Fore* blocks are the outer-loop code before the inner loop, *Sub* blocks are the inner loop, *Aft* blocks are the outer-loop code after it. Jamming orders them as all Fores, then one inner loop containing all Subs, then all Afts.

## Diagram 3: Decision flow

```mermaid
flowchart TD
  A{"not disabled, enabled by TTI, flag or pragma, threshold not zero?"} -->|no| X["reject"]
  A -->|yes| B{"only llvm.loop.unroll pragmas present?"}
  B -->|yes| X
  B -->|no| C{"isEligibleLoopForm: one child per level, simplify, rotated, single exit"}
  C -->|no| X
  C -->|yes| D{"one Aft block, inner trip count invariant, nothing may throw"}
  D -->|no| X
  D -->|yes| P{"header PHI operands can move before the inner loop?"}
  P -->|no| X
  P -->|yes| E{"checkDependencies ok?"}
  E -->|no| X
  E -->|yes| F{"canUnroll, no inline candidates, not convergent"}
  F -->|no| X
  F -->|yes| G["computeUnrollAndJamCount"]
  G --> H{"Count above 1?"}
  H -->|no| X
  H -->|yes| I["UnrollAndJamLoop"]
  I -->|remainder loop cannot be built| X
```

Arrows mean control flow.

Without a pragma or explicit count, [`computeUnrollAndJamCount`](../../llvm/lib/Transforms/Scalar/LoopUnrollAndJamPass.cpp#L124) also requires: the inner loop is not small enough to be fully unrolled instead, it is a single block, and it contains at least one load that is invariant in the outer loop (so the jammed copies can share it). The dependence test ([`checkDependency`](../../llvm/lib/Transforms/Utils/LoopUnrollAndJam.cpp#L686)) rejects "confused" dependences and any direction that the new interleaving would reverse.

## Diagram 4: Dependencies

```mermaid
flowchart LR
  P["unroll-and-jam"] --> DI["DependenceInfo, constructed by the pass"]
  P -.-> AA["AAResults"]
  P -.-> SE["ScalarEvolution"]
  P -.-> LI["LoopInfo"]
  P -.-> DT["DominatorTree"]
  P -.-> TTI["TargetTransformInfo"]
  P -.-> AC["AssumptionCache"]
  DI -.-> AA
```

Solid arrows are direct construction; dashed arrows are analyses consumed.

It preserves the standard loop analyses, plus the loop nest analysis if no loop was removed. It calls SCEV's `forgetLoop` before rewriting. See [dependence-analysis](../analysis/dependence-analysis.md), [loop-nest-analysis](../analysis/loop-nest-analysis.md), [loop-unroll](loop-unroll.md).

## Diagram 5: IR transformation

Input (excerpt), a row sum `a[i] += b[j]`:

```llvm
outer:
  %i = phi i64 [ 0, %entry ], [ %i.next, %latch ]
  br label %inner
inner:
  %j = phi i64 [ 0, %outer ], [ %j.next, %inner ]
  %sum = phi i32 [ 0, %outer ], [ %sum.next, %inner ]
  %pb = getelementptr inbounds i32, ptr %b, i64 %j
  %x = load i32, ptr %pb, align 4
  %sum.next = add i32 %sum, %x
```

Output of `build/bin/opt -passes=loop-unroll-and-jam -allow-unroll-and-jam -unroll-and-jam-count=2 -S j.ll` (excerpt):

```llvm
outer:
  %i = phi i64 [ 0, %entry ], [ %i.next.1, %latch ]
  %i.next = add nuw nsw i64 %i, 1
  %i.next.1 = add nuw nsw i64 %i, 2
  br label %inner
inner:
  %j = phi i64 [ 0, %outer ], [ %j.next, %inner ]
  %sum = phi i32 [ 0, %outer ], [ %sum.next, %inner ]
  %j.1 = phi i64 [ 0, %outer ], [ %j.next.1, %inner ]
  %sum.1 = phi i32 [ 0, %outer ], [ %sum.next.1, %inner ]
  %pb = getelementptr inbounds i32, ptr %b, i64 %j
  %x = load i32, ptr %pb, align 4
  %sum.next = add i32 %sum, %x
  %j.next = add nuw nsw i64 %j, 1
  %pb.1 = getelementptr inbounds i32, ptr %b, i64 %j.1
  %x.1 = load i32, ptr %pb.1, align 4
  %sum.next.1 = add i32 %sum.1, %x.1
  %j.next.1 = add nuw nsw i64 %j.1, 1
```

```mermaid
flowchart LR
  A["outer iteration i: inner loop"] --> J["one inner loop doing rows i and i+1"]
  B["outer iteration i+1: inner loop"] --> J
```

The two loads `%x` and `%x.1` read the same `b[j]` but are not merged here: the pass runs `simplifyLoopAfterUnroll` without alias analysis, so no load CSE happens, and the two IVs are distinct PHIs. Appending `indvars,instcombine,gvn` to the pipeline in this experiment still left both loads.

## Relevance to predictive commoning

- Mostly indirect. Unroll-and-jam creates reuse *across outer iterations* inside one inner loop; a predictive commoning pass should recognise identical address recurrences held in different PHIs, as in the output above.
- Reuse the way it calls [`DependenceInfo`](../analysis/dependence-analysis.md) if you need distance or direction vectors between loads and stores in a nest.

## Key source locations

| Function | Location | Role |
|---|---|---|
| `tryToUnrollAndJamLoop` | [`tryToUnrollAndJamLoop`](../../llvm/lib/Transforms/Scalar/LoopUnrollAndJamPass.cpp#L247) | gatekeeping and dispatch |
| `computeUnrollAndJamCount` | [`computeUnrollAndJamCount`](../../llvm/lib/Transforms/Scalar/LoopUnrollAndJamPass.cpp#L124) | factor and profitability |
| `isSafeToUnrollAndJam` | [`isSafeToUnrollAndJam`](../../llvm/lib/Transforms/Utils/LoopUnrollAndJam.cpp#L856) | legality |
| `isEligibleLoopForm` | [`isEligibleLoopForm`](../../llvm/lib/Transforms/Utils/LoopUnrollAndJam.cpp#L800) | CFG shape |
| `checkDependencies` | [`checkDependencies`](../../llvm/lib/Transforms/Utils/LoopUnrollAndJam.cpp#L750) | pairwise memory dependence test |
| `UnrollAndJamLoop` | [`UnrollAndJamLoop`](../../llvm/lib/Transforms/Utils/LoopUnrollAndJam.cpp#L214) | the rewrite |
