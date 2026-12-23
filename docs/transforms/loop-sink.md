# Loop Sink

LoopSink is the reverse of LICM hoisting: it moves instructions from a loop's preheader back **into** the loop when profile data shows the blocks using them run less often than the preheader (cold paths). It is late in the pipeline so it does not undo LICM before other optimizations have used the hoisted form. Without profile data it does nothing.

| Item | Value |
|---|---|
| `opt -passes=` | `loop-sink` |
| Entry point | [`LoopSinkPass::run`](../../llvm/lib/Transforms/Scalar/LoopSink.cpp#L354) |
| Main file | [LoopSink.cpp](../../llvm/lib/Transforms/Scalar/LoopSink.cpp) |
| Pass kind | **function** pass (walks loops itself) |
| Default -O2/-O3 | module optimization pipeline after vectorization ([`LoopSinkPass`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L1564)); also in the LTO pipeline ([`LoopSinkPass`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L2275)) |

## Diagram 1: High-level architecture

```mermaid
flowchart TD
  R["LoopSinkPass::run<br/>LoopSink.cpp:354"] --> S["sinkLoopInvariantInstructions<br/>LoopSink.cpp:294"]
  S --> K["canSinkOrHoistInst<br/>LICM.cpp:927"]
  S --> I["sinkInstruction<br/>LoopSink.cpp:181"]
  I --> F["findBBsToSinkInto<br/>LoopSink.cpp:108"]
  F --> A["adjustedSumFreq<br/>LoopSink.cpp:69"]
```

Solid = direct call verified in source.

Legality is borrowed from LICM; only the placement choice (which blocks, how many copies) is LoopSink's own.

## Diagram 2: Execution flow

```mermaid
sequenceDiagram
  participant R as LoopSinkPass::run
  participant S as sinkLoopInvariantInstructions
  participant I as sinkInstruction
  R->>R: require profile data and loops
  R->>S: each loop, inner loops first
  S->>S: collect blocks colder than preheader, sort by frequency
  loop preheader instructions, last to first
    S->>S: canSinkOrHoistInst
    S->>I: try to sink
    I->>I: find use blocks, pick targets, clone and move
  end
```

Instructions are visited bottom-up so that a user is sunk before its operand; then the operand's only use is already inside the loop.

## Diagram 3: Decision flow

```mermaid
flowchart TD
  A{"function has profile data<br/>LoopSink.cpp:357"} -->|no| X["do nothing"]
  A -->|yes| P{"loop has a preheader"}
  P -->|no| X
  P -->|yes| B{"some block not hotter<br/>than preheader"}
  B -->|no| X
  B -->|yes| C{"canSinkOrHoistInst"}
  C -->|no| X
  C -->|yes| D{"all uses inside loop"}
  D -->|no| X
  D -->|yes| E{"PHI use from preheader,<br/>or more than 30 use blocks"}
  E -->|yes| X
  E -->|no| F{"targets exist with insertion points,<br/>summed frequency not above preheader"}
  F -->|no| X
  F -->|yes| G{"single target, or all targets cold"}
  G -->|no| X
  G -->|yes| H["move one, clone the rest"]
```

Solid arrows are control flow.

Cloning grows code, so when more than one target is needed the summed frequency is divided by `sink-freq-percent-threshold` (90%), making it look about 11% more expensive. The use-block cap is `max-uses-for-sinking` (30, [`max-uses-for-sinking`](../../llvm/lib/Transforms/Scalar/ScalarOptions.td#L355)).

## Diagram 4: Dependencies

```mermaid
flowchart LR
  BFI["BlockFrequencyInfo"] -.-> S["LoopSink"]
  DT["DominatorTree, LoopInfo"] -.-> S
  AA["AAResults"] -.-> S
  MS["MemorySSA"] -.-> S
  S --> K["canSinkOrHoistInst"]
  S --> U["MemorySSAUpdater,<br/>replaceDominatedUsesWith"]
```

Solid = direct call; dashed = analysis consumed.

SCEV is deliberately not requested. When something changes, CFG analyses and MemorySSA are preserved (no blocks are created). See [block-frequency-branch-probability](../analysis/block-frequency-branch-probability.md), [memory-ssa](../analysis/memory-ssa.md), [licm](licm.md).

## Diagram 5: IR transformation

Command: `build/bin/opt -passes='loop-sink' -S sink.ll`

Before (the `%rare` branch has weights 1:2000):

```llvm
define i32 @f(ptr noalias dereferenceable(4) %g, i32 %n, i1 %rare) !prof !0 {
entry:
  br label %ph
ph:
  %v = load i32, ptr %g, align 4
  br label %header
header:
  %i = phi i32 [ 0, %ph ], [ %i.next, %latch ]
  %s = phi i32 [ 0, %ph ], [ %s.next, %latch ]
  br i1 %rare, label %cold, label %latch, !prof !1
cold:
  %t = add i32 %s, %v
  br label %latch
latch:
  %s.next = phi i32 [ %t, %cold ], [ %s, %header ]
  %i.next = add i32 %i, 1
  %c = icmp slt i32 %i.next, %n
  br i1 %c, label %header, label %exit, !prof !2
exit:
  %r = phi i32 [ %s.next, %latch ]
  ret i32 %r
}
!0 = !{!"function_entry_count", i64 1}
!1 = !{!"branch_weights", i32 1, i32 2000}
!2 = !{!"branch_weights", i32 100, i32 1}
```

After (real output, changed blocks):

```llvm
ph:
  br label %header
cold:
  %v = load i32, ptr %g, align 4
  %t = add i32 %s, %v
  br label %latch
```

```mermaid
flowchart LR
  A["load in preheader, runs once"] --> B["load in cold block, runs rarely"]
```

The load now executes only on the cold path, which is expected to run less than once per loop entry, and no register is tied up across the hot loop.

## Relevance to predictive commoning

- Barely relevant: it runs very late and only with profiles.
- It can put a load back inside a loop, so a late run of your pass would see loads that LICM had removed; schedule yours before it.
- Its cost idea (compare block frequencies before adding work to the preheader) is reusable for a profitability check.

## Key source locations

| Function | Location | Role |
|---|---|---|
| `LoopSinkPass::run` | [`run`](../../llvm/lib/Transforms/Scalar/LoopSink.cpp#L354) | entry, loop walk |
| `sinkLoopInvariantInstructions` | [`sinkLoopInvariantInstructions`](../../llvm/lib/Transforms/Scalar/LoopSink.cpp#L294) | per loop |
| `sinkInstruction` | [`sinkInstruction`](../../llvm/lib/Transforms/Scalar/LoopSink.cpp#L181) | clone and move |
| `findBBsToSinkInto` | [`findBBsToSinkInto`](../../llvm/lib/Transforms/Scalar/LoopSink.cpp#L108) | pick target blocks |
| `adjustedSumFreq` | [`adjustedSumFreq`](../../llvm/lib/Transforms/Scalar/LoopSink.cpp#L69) | cost with code-size tax |
