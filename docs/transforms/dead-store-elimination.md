# Dead Store Elimination (DSE)

DSE deletes memory writes that nobody can observe: a store that is overwritten before any read, a store that writes back the value already there, or a store to memory that dies with the function. It walks *MemorySSA*, a graph that links each memory read and write to the write before it (see [memory-ssa](../analysis/memory-ssa.md)). It removes stores, not loads.

| | |
|---|---|
| `opt -passes=` | `dse` |
| Entry point | [`DSEPass::run`](../../llvm/lib/Transforms/Scalar/DeadStoreElimination.cpp#L2815) |
| Main file | `Scalar/DeadStoreElimination.cpp` |
| Kind | function |
| Default pipeline | -O2/-O3 function simplification, right after MemCpyOpt: [`DSEPass`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L697) |

## Diagram 1: High-level architecture

```mermaid
flowchart TD
  P["DSEPass::run<br/>DeadStoreElimination.cpp:2815"] --> E["eliminateDeadStores<br/>DeadStoreElimination.cpp:2776"]
  E --> S["DSEState<br/>DeadStoreElimination.cpp:912"]
  E --> D["eliminateDeadDefs<br/>DeadStoreElimination.cpp:2737"]
  D --> G["getDomMemoryDef<br/>DeadStoreElimination.cpp:1617"]
  D --> O["isOverwrite<br/>DeadStoreElimination.cpp:1218"]
  D --> N["storeIsNoop<br/>DeadStoreElimination.cpp:2361"]
  D --> C["tryFoldIntoCalloc<br/>DeadStoreElimination.cpp:2255"]
  D --> X["deleteDeadInstruction<br/>DeadStoreElimination.cpp:2000"]
```

Solid arrows are direct calls or construction (the two calls from `eliminateDeadDefs` to the walk and overlap test go through its per-location overload).

`DSEState` holds the analyses, the list of all writes (`MemDefs`) and helper queries. Each write is taken in turn as the *killing* write, and DSE searches upwards for earlier writes it makes dead.

## Diagram 2: Execution flow

```mermaid
sequenceDiagram
  participant E as eliminateDeadStores
  participant K as eliminateDeadDefs
  participant W as getDomMemoryDef
  E->>E: build DSEState, collect MemDefs
  loop each killing MemoryDef
    E->>K: MemoryDefWrapper
    loop worklist ToCheck
      K->>W: walk up defining accesses
      W-->>K: candidate dead access
      K->>K: isOverwrite, isPartialOverwrite
      K->>K: deleteDeadInstruction if complete
    end
    K->>K: storeIsNoop, tryFoldIntoCalloc
  end
  E->>E: removePartiallyOverlappedStores
  E->>E: eliminateRedundantStoresOfExistingValues
  E->>E: eliminateDeadWritesAtEndOfFunction
  E->>E: eliminateRedundantStoresViaDominatingConditions
  E->>E: erase instructions in ToRemove
```

The main loop handles "overwritten later". The four steps after it are separate sweeps for patterns that do not fit that shape.

## Diagram 3: Decision flow

```mermaid
flowchart TD
  S["getDomMemoryDef<br/>DeadStoreElimination.cpp:1617"] --> L{"reached liveOnEntry or limit<br/>isLiveOnEntryDef :1653"}
  L -->|yes| NO["no candidate"]
  L -->|no| T{"mayThrowBetween or isDSEBarrier<br/>DeadStoreElimination.cpp:2062"}
  T -->|yes| NO
  T -->|no| R{"isReadClobber<br/>DeadStoreElimination.cpp:1569"}
  R -->|read in between| NO
  R -->|no| M{"isRemovable and analyzable<br/>DeadStoreElimination.cpp:1442"}
  M -->|no| UP["keep walking up"]
  M -->|yes| LI{"isGuaranteedLoopIndependent<br/>DeadStoreElimination.cpp:1589"}
  LI -->|no| UP
  LI -->|yes| OV{"overlap<br/>isOverwrite :1218"}
  OV -->|none| UP
  OV -->|yes| U["check every later use of the candidate"]
```

```mermaid
flowchart TD
  U["uses of candidate dead access"] --> A{"some read before overwrite<br/>isReadClobber :1569"}
  A -->|yes| NO["keep the store"]
  A -->|no| V{"visible after return<br/>isInvisibleToCallerAfterRet :1365"}
  V -->|not visible| OK["candidate returned"]
  V -->|visible| P{"every exit path passes a killing block<br/>PDT.dominates :1943 plus CFG scan"}
  P -->|no| NO
  P -->|yes| OK
  OK --> C{"OW_Complete<br/>eliminateDeadDefs :2599"}
  C -->|yes| DEL["delete earlier store"]
  C -->|partial| IOL["record interval, shorten or merge"]
```

Arrows are control flow.

A `MemoryPhi` met on the upward walk is returned to the caller, which queues its incoming accesses. The exit-path check gives up after `dse-memoryssa-path-check-limit` (50) blocks.

Legality is: the old value is never read, on any path, before being overwritten; if the memory is visible to the caller, the overwrite must happen on every path to exit and no unwind may expose the old value. Limits such as `ScanLimit` and `WalkerStepLimit` make DSE give up rather than scan forever. Only unordered (non-volatile, non-ordered-atomic) stores are removable ([`isRemovable`](../../llvm/lib/Transforms/Scalar/DeadStoreElimination.cpp#L1442)).

## Diagram 4: Dependencies

```mermaid
flowchart LR
  AA["AAManager"] -.-> D["DSEPass<br/>DeadStoreElimination.cpp:2815"]
  MS["MemorySSAAnalysis"] -.-> D
  DT["DominatorTreeAnalysis"] -.-> D
  PDT["PostDominatorTreeAnalysis"] -.-> D
  TLI["TargetLibraryAnalysis"] -.-> D
  CI["CycleAnalysis"] -.-> D
  D -.->|"via eliminateDeadStores"| S["DSEState<br/>DeadStoreElimination.cpp:912"]
  S --> B["BatchAAResults<br/>DeadStoreElimination.cpp:925"]
  D --> K["preserves CFGAnalyses and MemorySSAAnalysis<br/>DeadStoreElimination.cpp:2837"]
```

Dashed arrows are analyses requested from the pass manager or indirect creation (labelled); solid arrows are use or results inside the pass.

`BatchAAResults` caches alias queries, which is safe while the IR changes only by deleting stores. Instructions are queued in `ToRemove` and erased at the end.

## Diagram 5: IR transformation

Command: `build/bin/opt -passes=dse -S in.ll`. Before:

```llvm
define void @f(ptr noalias %p, ptr noalias %q) {
  %local = alloca i32, align 4
  store i32 1, ptr %p, align 4
  %x = load i32, ptr %q, align 4
  store i32 2, ptr %p, align 4
  store i32 %x, ptr %q, align 4
  call void @use(i32 %x)
  store i32 7, ptr %local, align 4
  ret void
}

define void @loop(ptr noalias %a, ptr noalias %sum, i32 %n) {
entry:
  br label %body
body:
  %i = phi i32 [ 0, %entry ], [ %next, %body ]
  store i32 0, ptr %sum, align 4
  %idx = sext i32 %i to i64
  %p = getelementptr inbounds i32, ptr %a, i64 %idx
  %v = load i32, ptr %p, align 4
  store i32 %v, ptr %sum, align 4
  %next = add nsw i32 %i, 1
  %c = icmp slt i32 %next, %n
  br i1 %c, label %body, label %exit
exit:
  ret void
}
```

After (header and `declare` trimmed):

```llvm
define void @f(ptr noalias %p, ptr noalias %q) {
  %x = load i32, ptr %q, align 4
  store i32 2, ptr %p, align 4
  call void @use(i32 %x)
  ret void
}

define void @loop(ptr noalias %a, ptr noalias %sum, i32 %n) {
entry:
  br label %body

body:                                             ; preds = %body, %entry
  %i = phi i32 [ 0, %entry ], [ %next, %body ]
  %idx = sext i32 %i to i64
  %p = getelementptr inbounds i32, ptr %a, i64 %idx
  %v = load i32, ptr %p, align 4
  store i32 %v, ptr %sum, align 4
  %next = add nsw i32 %i, 1
  %c = icmp slt i32 %next, %n
  br i1 %c, label %body, label %exit

exit:                                             ; preds = %body
  ret void
}
```

```mermaid
flowchart LR
  A["store 1 to p, later overwritten"] --> X["deleted"]
  B["store x back to q, no-op"] --> X
  C["store to local alloca, dies at ret"] --> X
  D["store 0 to sum in loop, overwritten same iteration"] --> X
```

The load of `%q` and the final store to `%sum` in every iteration remain. DSE does not sink the loop store to the exit; that is promotion, done by [licm](licm.md).

## Relevance to predictive commoning

- Run after it: once carried values live in PHIs, DSE can clean up stores that became dead, but it will not remove the loads for you.
- The reusable part is the MemorySSA walk: the same "is there a clobber between these two accesses" question decides whether a carried value is still valid. A forward transform needs `getClobberingMemoryAccess` or dependence analysis, not this backward walk.
- [`isGuaranteedLoopIndependent`](../../llvm/lib/Transforms/Scalar/DeadStoreElimination.cpp#L1589) is a warning: DSE deliberately avoids reasoning across iterations. Cross-iteration facts must come from [dependence-analysis](../analysis/dependence-analysis.md) or [loop-access-analysis](../analysis/loop-access-analysis.md).

## Key source locations

| Function | Location | Role |
|---|---|---|
| `DSEPass::run` | [`DSEPass::run`](../../llvm/lib/Transforms/Scalar/DeadStoreElimination.cpp#L2815) | pass entry |
| `eliminateDeadStores` | [`eliminateDeadStores`](../../llvm/lib/Transforms/Scalar/DeadStoreElimination.cpp#L2776) | driver |
| `DSEState` | [`DSEState`](../../llvm/lib/Transforms/Scalar/DeadStoreElimination.cpp#L912) | state and helpers |
| `eliminateDeadDefs` | [`eliminateDeadDefs`](../../llvm/lib/Transforms/Scalar/DeadStoreElimination.cpp#L2599) | per write location |
| `getDomMemoryDef` | [`getDomMemoryDef`](../../llvm/lib/Transforms/Scalar/DeadStoreElimination.cpp#L1617) | finds removable earlier write |
| `isOverwrite` | [`isOverwrite`](../../llvm/lib/Transforms/Scalar/DeadStoreElimination.cpp#L1218) | classifies overlap |
| `isPartialOverwrite` | [`isPartialOverwrite`](../../llvm/lib/Transforms/Scalar/DeadStoreElimination.cpp#L212) | interval tracking |
| `storeIsNoop` | [`storeIsNoop`](../../llvm/lib/Transforms/Scalar/DeadStoreElimination.cpp#L2361) | writes existing value |
| `eliminateDeadWritesAtEndOfFunction` | [`eliminateDeadWritesAtEndOfFunction`](../../llvm/lib/Transforms/Scalar/DeadStoreElimination.cpp#L2098) | writes dead at return |
