# Branch Probability Info and Block Frequency Info

BranchProbabilityInfo (BPI) guesses how likely each branch edge is. BlockFrequencyInfo (BFI) turns those guesses into how often each block runs relative to the function entry. Passes use them for profitability and size decisions, never for legality. Neither changes IR.

| Item | Value |
|---|---|
| `opt -passes=` names | `print<branch-prob>`, `print<block-freq>` |
| Entry points | [`BranchProbabilityAnalysis::run`](../../llvm/lib/Analysis/BranchProbabilityInfo.cpp#L1237), [`BlockFrequencyAnalysis::run`](../../llvm/lib/Analysis/BlockFrequencyInfo.cpp#L299) |
| Main files | `llvm/lib/Analysis/BranchProbabilityInfo.cpp`, `BlockFrequencyInfo.cpp`, `BlockFrequencyInfoImpl.cpp`, `include/llvm/Analysis/BlockFrequencyInfoImpl.h` |
| Kind | function analyses |
| In -O2/-O3 | on demand, for example [`LoopSinkPass`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L1564) |

## Diagram 1: High-level architecture

```mermaid
flowchart TD
  BPA["BranchProbabilityAnalysis"] --> BPI["BranchProbabilityInfo<br/>BranchProbabilityInfo.h:107"]
  BPI --> C["BPIConstruction heuristics<br/>BranchProbabilityInfo.cpp:155"]
  BFA["BlockFrequencyAnalysis"] --> BFI["BlockFrequencyInfo<br/>BlockFrequencyInfo.h:49"]
  BFI --> IMPL["BlockFrequencyInfoImpl<br/>BlockFrequencyInfoImpl.h:952"]
  BPI -.->|"edge probabilities"| BFI
```

*Solid: direct calls or containment. Dashed: data dependency.*

The frequency engine is a template shared with the machine-code layer.

## Diagram 2a: Execution flow, probabilities

```mermaid
flowchart TD
  R["run<br/>BranchProbabilityInfo.cpp:1237"] --> B["BranchProbabilityInfo::calculate<br/>BranchProbabilityInfo.cpp:1186"]
  B --> C["BPIConstruction::calculate<br/>BranchProbabilityInfo.cpp:949"]
  C --> W["estimateBlockWeights<br/>BranchProbabilityInfo.cpp:672"]
  C --> P["each block with 2+ successors, post order"]
  P --> M["calcMetadataWeights"]
  M -->|"not handled"| E["calcEstimatedHeuristics"]
  E -->|"not handled"| PT["calcPointerHeuristics"]
  PT -->|"not handled"| Z["calcZeroHeuristics"]
  Z -->|"not handled"| F["calcFloatingPointHeuristics"]
```

*Solid: calls made by `calculate`, in this order.*

Profile data (`!prof` metadata) wins. Otherwise the first heuristic that applies decides. Loops and unreachable paths are handled by [`calcEstimatedHeuristics`](../../llvm/lib/Analysis/BranchProbabilityInfo.cpp#L741), which assumes a trip count of 124/4 = 31 ([`LBH_TAKEN_WEIGHT`](../../llvm/lib/Analysis/BranchProbabilityInfo.cpp#L86)).

## Diagram 2b: Execution flow, frequencies

```mermaid
flowchart TD
  C["calculate<br/>BlockFrequencyInfoImpl.h:952"] --> R["initializeRPOT"]
  R --> L["initializeLoops"]
  L --> ML["computeMassInLoops, deepest first"]
  ML --> S["computeLoopScale<br/>BlockFrequencyInfoImpl.cpp:361"]
  S --> MF["computeMassInFunction"]
  MF --> U["unwrapLoops"]
  U --> I{"needIterativeInference?"}
  I -->|yes| IT["applyIterativeInference"]
  I -->|no| FM["finalizeMetrics"]
  IT --> FM
```

*Solid arrows are control flow.*

"Mass" is the share of executions flowing through the CFG. A loop is processed alone, packaged into one pseudo-node, and later multiplied by its scale `1 / (1 - backedge mass)`, its expected iteration count.

## Diagram 3: Decision flow

There is no legality check. The choices are which source decides an edge:

```mermaid
flowchart TD
  A{"two or more successors?"} -->|no| N["nothing to set"]
  A -->|yes| B{"profile metadata?"}
  B -->|yes| P["use weights"]
  B -->|no| C{"loop, unreachable, noreturn, cold or unwind estimate?"}
  C -->|yes| E["estimated weights"]
  C -->|no| D{"pointer, zero or float compare pattern?"}
  D -->|yes| H["fixed heuristic ratio"]
  D -->|no| Q["uniform default"]
```

*Solid arrows are control flow.*

## Diagram 4: Dependencies

```mermaid
flowchart LR
  CI["CycleAnalysis"] -.-> BPI["BPI"]
  DT["DomTree and PostDomTree"] -.-> BPI
  TLI["TargetLibraryInfo"] -.-> BPI
  BPI -.-> BFI["BFI"]
  CI -.-> BFI
  BFI -.-> LS["LoopSink"]
  BFI -.-> LLE["LoopLoadElimination size check"]
```

*All dashed: data dependencies.*

Note that both use [cycle info](loop-info.md) (`CycleAnalysis`, a generalization of loops that covers irreducible ones), not LoopInfo. [`BranchProbabilityInfo::invalidate`](../../llvm/lib/Analysis/BranchProbabilityInfo.cpp#L1026) and [`BlockFrequencyInfo::invalidate`](../../llvm/lib/Analysis/BlockFrequencyInfo.cpp#L135) keep results when the CFG analyses are preserved. [LoopLoadElimination](../transforms/loop-load-elimination.md) requests BFI only with a profile summary and uses [`shouldOptimizeForSize`](../../llvm/lib/Transforms/Scalar/LoopLoadElimination.cpp#L588) to avoid versioning loops.

## Diagram 5: IR in, analysis result out

`nest.ll` (the two-level loop from [loop-info](loop-info.md)) has these branches:

```llvm
entry:        br i1 %guard, label %outer.header, label %exit
outer.header: br label %inner
inner:        br i1 %c, label %inner, label %outer.latch
outer.latch:  br i1 %oc, label %outer.header, label %exit
```

`build/bin/opt -disable-output -passes='print<branch-prob>,print<block-freq>' nest.ll` (integer frequencies trimmed):

```
  edge %entry -> %outer.header probability is 0x50000000 / 0x80000000 = 62.50%
  edge %inner -> %inner probability is 0x7c000000 / 0x80000000 = 96.88% [HOT edge]
  edge %outer.latch -> %exit probability is 0x04000000 / 0x80000000 = 3.12%
 - entry: float = 1.0
 - outer.header: float = 20.0
 - inner: float = 640.0
```

```mermaid
flowchart LR
  E["entry 1.0"] --> O["outer.header 20.0"]
  O --> I["inner 640.0"]
```

96.88% is 124/128. The outer header runs 0.625 x 32 = 20 times per call, and the inner block 32 times that. `62.50%` is 20/32 from the zero heuristic on `icmp sgt %n, 0`.

## Relevance to predictive commoning

Optional and for profitability only: skip cold loops or loops that run once, and respect size optimization (PSI plus BFI, as LoopLoadElimination does) if the transform unrolls or adds code. Never use these to decide correctness.

## Key source locations

| Function | Location | Role |
|---|---|---|
| `BPIConstruction::calculate` | [`calculate`](../../llvm/lib/Analysis/BranchProbabilityInfo.cpp#L949) | heuristic chain |
| `calcMetadataWeights` | [`calcMetadataWeights`](../../llvm/lib/Analysis/BranchProbabilityInfo.cpp#L275) | profile weights |
| `getEdgeProbability` | [`getEdgeProbability`](../../llvm/lib/Analysis/BranchProbabilityInfo.cpp#L1058) | query |
| `BlockFrequencyInfo::getBlockFreq` | [`getBlockFreq`](../../llvm/lib/Analysis/BlockFrequencyInfo.cpp#L162) | query |
| `getBlockProfileCount` | [`getBlockProfileCount`](../../llvm/lib/Analysis/BlockFrequencyInfo.cpp#L167) | absolute count with profile |
| `computeMassInLoop` | [`computeMassInLoop`](../../llvm/include/llvm/Analysis/BlockFrequencyInfoImpl.h#L1137) | per-loop propagation |
| `computeLoopScale` | [`computeLoopScale`](../../llvm/lib/Analysis/BlockFrequencyInfoImpl.cpp#L361) | loop multiplier |
