# MemCpyOpt (memory transfer optimization)

MemCpyOpt improves bulk memory operations: it merges neighbouring constant-byte stores into `memset`, turns an aggregate load-store pair into `memcpy`/`memmove`, forwards `memcpy` chains, lets a call write straight into its final destination (*call slot*), and merges two stack slots that only copy into each other (*stack move*). The aim is to work on memory that SSA values do not describe well.

| | |
|---|---|
| `opt -passes=` | `memcpyopt` |
| Entry point | [`MemCpyOptPass::run`](../../llvm/lib/Transforms/Scalar/MemCpyOptimizer.cpp#L2371) |
| Main file | `Scalar/MemCpyOptimizer.cpp` |
| Kind | function |
| Default pipeline | -O2/-O3 function simplification before DSE: [`MemCpyOptPass`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L695); -O1 uses [`MemCpyOptPass`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L473) |

## Diagram 1: High-level architecture

```mermaid
flowchart TD
  P["MemCpyOptPass::run<br/>MemCpyOptimizer.cpp:2371"] --> R["runImpl<br/>MemCpyOptimizer.cpp:2388"]
  R --> I["iterateOnFunction<br/>MemCpyOptimizer.cpp:2319"]
  I --> S["processStore<br/>MemCpyOptimizer.cpp:809"]
  I --> C["processMemCpy<br/>MemCpyOptimizer.cpp:1926"]
  I --> M["processMemSet<br/>MemCpyOptimizer.cpp:887"]
  I --> V["processMemMove<br/>MemCpyOptimizer.cpp:2110"]
  I --> B["processByValArgument<br/>MemCpyOptimizer.cpp:2142"]
  I --> A["processImmutArgument<br/>MemCpyOptimizer.cpp:2225"]
  S --> SL["processStoreOfLoad<br/>MemCpyOptimizer.cpp:697"]
  S --> T["tryMergingIntoMemset<br/>MemCpyOptimizer.cpp:368"]
  M --> T
```

Solid arrows are direct calls.

The pass is one linear walk that dispatches on the instruction type. [`runImpl`](../../llvm/lib/Transforms/Scalar/MemCpyOptimizer.cpp#L2388) repeats the walk until nothing changes, so one rewrite can enable the next.

## Diagram 2: Execution flow (processMemCpy)

```mermaid
sequenceDiagram
  participant I as iterateOnFunction
  participant C as processMemCpy
  participant W as MemorySSA walker
  I->>C: memcpy
  C->>C: trivial cases (same pointer, zero size, constant source)
  C->>W: getClobberingMemoryAccess for destination
  C->>C: processMemSetMemCpyDependence
  C->>W: getClobberingMemoryAccess for source
  C->>C: performCallSlotOptzn if source written by a call
  C->>C: processMemCpyMemCpyDependence
  C->>C: performMemCpyToMemSetOptzn
  C->>C: hasUndefContents, erase copy of undef
  C->>C: performStackMoveOptzn
```

The question in every case is "who last wrote the source (or destination)?", answered by MemorySSA. The first rewrite that succeeds returns.

## Diagram 3: Decision flow

Stores:

```mermaid
flowchart TD
  S["store<br/>processStore MemCpyOptimizer.cpp:809"] --> A{"SI isSimple, not nontemporal<br/>MemCpyOptimizer.cpp:810"}
  A -->|no| X["leave"]
  A -->|yes| L{"stored value is a load<br/>processStoreOfLoad :697"}
  L -->|yes| L2{"simple, one use, same block<br/>MemCpyOptimizer.cpp:700"}
  L2 -->|no| X
  L2 -->|yes| L3["memcpy or memmove, call slot, or stack move"]
  L -->|no| B{"isBytewiseValue<br/>MemCpyOptimizer.cpp:842"}
  B -->|no| X
  B -->|yes| P{"worth it<br/>isProfitableToUseMemset :111"}
  P -->|yes| MS["emit memset"]
  P -->|no| AG{"aggregate type"}
  AG -->|yes| MS
  AG -->|no| X
```

memcpy forwarding (`a` to `b`, then `b` to `c` becomes `a` to `c`):

```mermaid
flowchart TD
  S["processMemCpyMemCpyDependence<br/>MemCpyOptimizer.cpp:1185"] --> V{"first copy volatile"}
  V -->|yes| X["reject"]
  V -->|no| SELF{"first copy is a self copy<br/>isMustAlias :1199"}
  SELF -->|yes| X
  SELF -->|no| O{"second source inside first destination"}
  O -->|no| X
  O -->|yes| Len{"first copy long enough"}
  Len -->|no| X
  Len -->|yes| W{"writtenBetween for original source<br/>MemCpyOptimizer.cpp:1290"}
  W -->|yes| X
  W -->|no| Al{"may overlap<br/>UseMemMove = true :1314"}
  Al -->|yes| MM["emit memmove"]
  Al -->|no| MC["emit memcpy"]
```

Arrows are control flow.

Also, only an aggregate-typed load-store pair becomes `memcpy`/`memmove`; other types can only use the call slot or stack move rewrites. Stores of non-integral pointers are skipped. After the `writtenBetween` check, a second copy whose destination is the original source is simply erased, and a force-inlined `memcpy` is never turned into `memmove`.

The store path only merges when the result is likely cheaper (4 or more stores, or 16 or more bytes, with further rules for 2 and 3). An aggregate-typed store becomes a `memset` even alone. Forwarding is legal only if the original source is unchanged between the two copies, and it needs `memmove` if the new source and destination may overlap. A too-short first copy is still accepted when the extra bytes are undefined ([`overreadUndefContents`](../../llvm/lib/Transforms/Scalar/MemCpyOptimizer.cpp#L1516)).

## Diagram 4: Dependencies

```mermaid
flowchart LR
  AA["AAManager"] -.-> P["MemCpyOptPass"]
  AC["AssumptionAnalysis"] -.-> P
  DT["DominatorTreeAnalysis"] -.-> P
  PDT["PostDominatorTreeAnalysis"] -.-> P
  MS["MemorySSAAnalysis"] -.-> P
  P --> U["MemorySSAUpdater<br/>MemCpyOptimizer.cpp:2397"]
  P --> E["EarliestEscapeAnalysis<br/>MemCpyOptimizer.cpp:2399"]
  P --> K["preserves CFGAnalyses and MemorySSAAnalysis<br/>MemCpyOptimizer.cpp:2384"]
```

Dashed arrows are analyses requested by the pass; solid arrows are objects it creates or results it returns.

Alias queries go through `BatchAAResults` with `EarliestEscapeAnalysis`, which knows that a local object cannot be accessed by others before its address first escapes. MemorySSA is updated as instructions are added and removed.

## Diagram 5: IR transformation

Command: `build/bin/opt -passes=memcpyopt -S in.ll`. Before:

```llvm
define void @zero4(ptr %p) {
  store i32 0, ptr %p, align 4
  %p1 = getelementptr inbounds i8, ptr %p, i64 4
  store i32 0, ptr %p1, align 4
  %p2 = getelementptr inbounds i8, ptr %p, i64 8
  store i32 0, ptr %p2, align 4
  %p3 = getelementptr inbounds i8, ptr %p, i64 12
  store i32 0, ptr %p3, align 4
  ret void
}

define void @copy(ptr noalias %dst, ptr noalias %src) {
  %v = load [4 x i32], ptr %src, align 4
  store [4 x i32] %v, ptr %dst, align 4
  ret void
}

define void @chain(ptr noalias %dst, ptr noalias %src) {
  %tmp = alloca [64 x i8], align 1
  call void @llvm.memcpy.p0.p0.i64(ptr %tmp, ptr %src, i64 64, i1 false)
  call void @llvm.memcpy.p0.p0.i64(ptr %dst, ptr %tmp, i64 64, i1 false)
  ret void
}
```

After (declarations trimmed):

```llvm
define void @zero4(ptr %p) {
  %p1 = getelementptr inbounds i8, ptr %p, i64 4
  %p2 = getelementptr inbounds i8, ptr %p, i64 8
  %p3 = getelementptr inbounds i8, ptr %p, i64 12
  call void @llvm.memset.p0.i64(ptr align 4 %p, i8 0, i64 16, i1 false)
  ret void
}

define void @copy(ptr noalias %dst, ptr noalias %src) {
  call void @llvm.memcpy.p0.p0.i64(ptr align 4 %dst, ptr align 4 %src, i64 16, i1 false)
  ret void
}

define void @chain(ptr noalias %dst, ptr noalias %src) {
  %tmp = alloca [64 x i8], align 1
  call void @llvm.memcpy.p0.p0.i64(ptr %dst, ptr %src, i64 64, i1 false)
  ret void
}
```

```mermaid
flowchart LR
  A["4 stores of 0"] --> B["1 memset of 16 bytes"]
  C["load and store of array"] --> D["memcpy"]
  E["copy through tmp"] --> F["direct copy, tmp left for DSE"]
```

In `@chain` the first copy into `%tmp` is gone too and only the unused `alloca` remains; a later pass removes it.

## Relevance to predictive commoning

- Barely relevant to the load-reuse idea itself: it does not reason across loop iterations, and store loops become `memset`/`memcpy` in [loop-idiom](loop-idiom.md), not here.
- Watch out: aggregate copies may already be `memcpy` by the time your pass runs, so there are no scalar loads to reuse.
- Reusable patterns: `MemorySSAUpdater` usage when adding or removing memory instructions, and `writtenBetween` for "was this location modified" checks.

## Key source locations

| Function | Location | Role |
|---|---|---|
| `MemCpyOptPass::run` | [`MemCpyOptPass::run`](../../llvm/lib/Transforms/Scalar/MemCpyOptimizer.cpp#L2371) | pass entry |
| `iterateOnFunction` | [`iterateOnFunction`](../../llvm/lib/Transforms/Scalar/MemCpyOptimizer.cpp#L2319) | dispatch loop |
| `tryMergingIntoMemset` | [`tryMergingIntoMemset`](../../llvm/lib/Transforms/Scalar/MemCpyOptimizer.cpp#L368) | store merging |
| `processStoreOfLoad` | [`processStoreOfLoad`](../../llvm/lib/Transforms/Scalar/MemCpyOptimizer.cpp#L697) | load-store pair |
| `performCallSlotOptzn` | [`performCallSlotOptzn`](../../llvm/lib/Transforms/Scalar/MemCpyOptimizer.cpp#L915) | write into final destination |
| `processMemCpy` | [`processMemCpy`](../../llvm/lib/Transforms/Scalar/MemCpyOptimizer.cpp#L1926) | memcpy rewrites |
| `performStackMoveOptzn` | [`performStackMoveOptzn`](../../llvm/lib/Transforms/Scalar/MemCpyOptimizer.cpp#L1638) | merge stack slots |
| `writtenBetween` | [`writtenBetween`](../../llvm/lib/Transforms/Scalar/MemCpyOptimizer.cpp#L328) | clobber check |
