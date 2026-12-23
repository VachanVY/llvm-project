# Loop nest analysis (LoopNest)

Describes a tree of nested loops and reports how deep it is **perfectly nested**: each level has exactly one inner loop and nothing but loop bookkeeping between them. It is used by passes that reorder or merge loop levels. It never changes IR.

| Item | Value |
|---|---|
| `opt -passes=` name | `loop(print<loopnest>)` |
| Entry point | [`LoopNest::getLoopNest`](../../llvm/lib/Analysis/LoopNestAnalysis.cpp#L47) |
| Main files | `llvm/lib/Analysis/LoopNestAnalysis.cpp`, `llvm/include/llvm/Analysis/LoopNestAnalysis.h` |
| Kind | per loop nest; built by the loop pass manager for loop-nest passes |
| In -O2/-O3 | built at [`getLoopNest`](../../llvm/lib/Transforms/Scalar/LoopPassManager.cpp#L103) for passes such as LoopFlatten, added at [`LoopFlattenPass`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L610) (only with `enable_loop_flatten`) |

## Diagram 1: High-level architecture

```mermaid
flowchart TD
  LN["LoopNest<br/>LoopNestAnalysis.h:39"] --> L["Loops in breadth-first order"]
  LN --> M["MaxPerfectDepth"]
  M --> G["getMaxPerfectDepth<br/>LoopNestAnalysis.cpp:259"]
  G --> P["arePerfectlyNested<br/>LoopNestAnalysis.cpp:101"]
  P --> A["analyzeLoopNestForPerfectNest<br/>LoopNestAnalysis.cpp:107"]
  A --> S["checkLoopsStructure<br/>LoopNestAnalysis.cpp:313"]
  A --> I["checkSafeInstruction<br/>LoopNestAnalysis.cpp:82"]
```

*Solid: direct calls.*

The object is just a list of loops plus one number. All real work is the pairwise test of an outer loop with its single child.

## Diagram 2: Execution flow

```mermaid
sequenceDiagram
  participant PM as LoopPassManager
  participant LN as LoopNest
  participant SE as ScalarEvolution
  PM->>LN: getLoopNest(outermost, SE)
  LN->>LN: getMaxPerfectDepth
  loop while exactly one subloop
    LN->>LN: analyzeLoopNestForPerfectNest
    LN->>LN: checkLoopsStructure
    LN->>SE: OuterLoop.getBounds(SE)
    LN->>LN: scan blocks around the inner loop
  end
  LN->>LN: append loops breadth first
  LN-->>PM: LoopNest
```

Depth starts at 1 and grows while each pair passes. The walk stops at the first failure.

## Diagram 3: Decision flow

```mermaid
flowchart TD
  A{"exactly one child, both in simplify form?"} -->|no| X["InvalidLoopStructure"]
  A -->|yes| B{"both exit only from the latch,<br/>inner has one exit block?"}
  B -->|no| X
  B -->|yes| C{"header flows to inner preheader, or<br/>only the inner guard branches around?"}
  C -->|no| X
  C -->|yes| D{"inner exit flows to outer latch?"}
  D -->|no| X
  D -->|yes| E{"outer bounds computable?"}
  E -->|no| Y["OuterLoopLowerBoundUnknown"]
  E -->|yes| F{"surrounding blocks hold only safe instructions?"}
  F -->|no| Z["ImperfectLoopNest"]
  F -->|yes| OK["PerfectLoopNest"]
```

*Solid arrows are control flow.*

The surrounding blocks are the outer header, outer latch, inner preheader and inner exit. [`checkSafeInstruction`](../../llvm/lib/Analysis/LoopNestAnalysis.cpp#L82) allows speculatable instructions, PHIs and branches; of the binary operators only the outer step, and of the compares only the outer latch compare and the inner guard. A store between the loops therefore makes the nest imperfect.

## Diagram 4: Dependencies

```mermaid
flowchart LR
  LI["LoopInfo"] -.-> LN["LoopNest"]
  SE["ScalarEvolution"] -.-> LN
  VT["isSafeToSpeculativelyExecute"] -.-> LN
  LN -.-> IC["LoopInterchange"]
  LN -.-> FL["LoopFlatten"]
  LN -.-> UJ["LoopUnrollAndJam"]
  LN -.-> LICM["LNICM"]
```

*All dashed: data or client dependencies.*

Clients with a `LoopNest` run method include [`LoopInterchangePass`](../../llvm/lib/Transforms/Scalar/LoopInterchange.cpp#L2755), [`LoopFlattenPass`](../../llvm/lib/Transforms/Scalar/LoopFlatten.cpp#L973), [`LoopUnrollAndJamPass`](../../llvm/lib/Transforms/Scalar/LoopUnrollAndJamPass.cpp#L425) and [`LNICMPass`](../../llvm/lib/Transforms/Scalar/LICM.cpp#L291). The pass manager drops the cached nest when a pass does not preserve [`LoopNestAnalysis`](../../llvm/lib/Transforms/Scalar/LoopPassManager.cpp#L132).

## Diagram 5: IR in, analysis result out

`nest.ll` has nothing but `br label %inner` in the outer header. `imperfect.ll` is the same with a store added there:

```llvm
outer.header:
  %j = phi i64 [ 0, %entry ], [ %j.next, %outer.latch ]
  %jp = getelementptr inbounds i32, ptr %A, i64 %j
  store i32 0, ptr %jp
  br label %inner
```

`build/bin/opt -disable-output -passes='loop(print<loopnest>)' nest.ll`, then the same for `imperfect.ll`:

```
IsPerfect=true, Depth=1, OutermostLoop: inner, Loops: ( inner )
IsPerfect=true, Depth=2, OutermostLoop: outer.header, Loops: ( outer.header inner )
```

```
IsPerfect=true, Depth=1, OutermostLoop: inner, Loops: ( inner )
IsPerfect=false, Depth=2, OutermostLoop: outer.header, Loops: ( outer.header inner )
```

```mermaid
flowchart LR
  A["store in outer header"] --> B["not a safe instruction"]
  B --> C["perfect depth 1 of nest depth 2"]
```

The printer runs once per loop, so the inner loop is also reported as a nest of its own.

## Relevance to predictive commoning

Barely relevant. Predictive commoning works on one innermost loop at a time; [LoopInfo](loop-info.md) already gives that. Perfect nesting matters only if you later carry values across outer iterations, which would be a different transformation.

## Key source locations

| Function | Location | Role |
|---|---|---|
| `LoopNest::getLoopNest` | [`getLoopNest`](../../llvm/lib/Analysis/LoopNestAnalysis.cpp#L47) | construct |
| `analyzeLoopNestForPerfectNest` | [`analyzeLoopNestForPerfectNest`](../../llvm/lib/Analysis/LoopNestAnalysis.cpp#L107) | pair verdict |
| `checkLoopsStructure` | [`checkLoopsStructure`](../../llvm/lib/Analysis/LoopNestAnalysis.cpp#L313) | CFG shape |
| `getInterveningInstructions` | [`getInterveningInstructions`](../../llvm/lib/Analysis/LoopNestAnalysis.cpp#L179) | list the offenders |
| `getPerfectLoops` | [`getPerfectLoops`](../../llvm/lib/Analysis/LoopNestAnalysis.cpp#L239) | split into perfect chains |
| `skipEmptyBlockUntil` | [`skipEmptyBlockUntil`](../../llvm/lib/Analysis/LoopNestAnalysis.cpp#L286) | walk empty blocks |
