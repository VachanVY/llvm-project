# Loop Idiom Recognition

This pass spots loops that hand-implement a well known operation and replaces them with a single call or intrinsic: `memset`, `memcpy`/`memmove`, `strlen`/`wcslen`, popcount, count-leading/trailing-zeros, shift loops and CRC. It usually leaves an empty or shrunken loop behind for later passes to delete.

| Item | Value |
|---|---|
| `opt -passes=` | `loop-idiom` (loop pass) |
| Entry point | [`LoopIdiomRecognizePass::run`](../../llvm/lib/Transforms/Scalar/LoopIdiomRecognize.cpp#L237) |
| Main file | `Scalar/LoopIdiomRecognize.cpp` |
| Default -O2/-O3 | in the second loop pipeline, [`LoopIdiomRecognizePass`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L612), just before [indvars](indvars.md) (O1: [`LoopIdiomRecognizePass`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L437)) |

## Diagram 1: High-level architecture

```mermaid
flowchart TD
  R["LoopIdiomRecognizePass::run<br/>LoopIdiomRecognize.cpp:237"] --> L["runOnLoop<br/>LoopIdiomRecognize.cpp:273"]
  L --> C["runOnCountableLoop<br/>LoopIdiomRecognize.cpp:308"]
  L --> N["runOnNoncountableLoop<br/>LoopIdiomRecognize.cpp:2010"]
  C --> B["runOnLoopBlock<br/>LoopIdiomRecognize.cpp:557"]
  C --> CRC["optimizeCRCLoop<br/>LoopIdiomRecognize.cpp:1605"]
  B --> PS["processLoopStores<br/>LoopIdiomRecognize.cpp:593"]
  PS --> S["processLoopStridedStore<br/>LoopIdiomRecognize.cpp:1090"]
  B --> MI["processLoopMemCpy and processLoopMemSet, existing intrinsics<br/>LoopIdiomRecognize.cpp:584"]
  B --> M["processLoopStoreOfLoopLoad<br/>LoopIdiomRecognize.cpp:1358"]
  N --> P["recognizePopcount, FFS, shift loops, strlen<br/>LoopIdiomRecognize.cpp:2016"]
```

Solid arrows are calls (the intrinsic handlers are called through the template `processLoopMemIntrinsic`).

A *countable* loop is one whose backedge-taken count ScalarEvolution can express before the loop starts. Memory idioms need that; bit-twiddling and string idioms handle the other loops by matching an exact instruction shape.

## Diagram 2: Execution flow (store/load to memcpy)

```mermaid
sequenceDiagram
  participant R as runOnCountableLoop
  participant B as runOnLoopBlock
  participant C as collectStores
  participant M as processLoopStoreOfLoopLoad
  participant X as SCEVExpander
  R->>R: getBackedgeTakenCount, may-throw check
  R->>B: each block not in a subloop
  B->>B: block must dominate all exits
  B->>C: classify each store with isLegalStore
  B->>M: each Memcpy candidate
  M->>X: expand destination base in preheader
  M->>M: mayLoopAccessLocation on destination
  M->>X: expand source base
  M->>M: mayLoopAccessLocation on source
  M->>X: expand number of bytes
  M->>M: CreateMemCpy or CreateMemMove, erase the store
```

The new call goes in the *preheader*, the block that runs once right before the loop. Only the store is erased; the now unused load is left for dead code elimination.

## Diagram 3: Decision flow

```mermaid
flowchart TD
  A{"preheader, function not named memset, memcpy, strlen, wcslen"} -->|no| X["no change"]
  A -->|yes| B{"computable backedge count?"}
  B -->|no| Y["non-countable idioms"]
  B -->|yes| Z{"BECount not zero, nothing may throw?"}
  Z -->|no| X
  Z -->|yes| C{"block dominates all exits"}
  C -->|no| X
  C -->|yes| D{"isLegalStore: not volatile or ordered, affine address, constant stride"}
  D -->|no| X
  D -->|splat or pattern| E{"adjacent store size equals stride?"}
  E -->|no| X
  E -->|yes| G{"mayLoopAccessLocation false?"}
  G -->|yes| H["emit memset or memset pattern"]
  G -->|no| X
  D -->|load with same stride| F{"destination untouched, or load has one use and only it touches?"}
  F -->|no| X
  F -->|yes| I{"loop does not write the source?"}
  I -->|no| X
  I -->|yes| K{"overlap needs memmove?"}
  K -->|no| J["emit memcpy"]
  K -->|yes| V{"MemmoveVerifier: safe direction and size"}
  V -->|yes| L["emit memmove"]
  V -->|no| X
```

Arrows mean control flow. Not drawn: library availability and disable options, `isSafeToExpand`, the size heuristic `avoidLIRForMultiBlockLoop` when optimizing for size, and extra limits for atomic accesses.

`isLegalStore` ([source](../../llvm/lib/Transforms/Scalar/LoopIdiomRecognize.cpp#L405)) wants an address of the form `{base,+,stride}` (SCEV's notation for "starts at base, grows by stride each iteration") and the stride must equal the access size (for memset, the total size of the adjacent stores). A store that reads back what an earlier iteration wrote (`a[i] = a[i-1]`) overlaps the source in the wrong direction for `memmove`, so it stays a loop.

## Diagram 4: Dependencies

```mermaid
flowchart LR
  P["loop-idiom"] -.-> SE["ScalarEvolution"]
  P -.-> AA["AAResults"]
  P -.-> DT["DominatorTree"]
  P -.-> LI["LoopInfo"]
  P -.-> TLI["TargetLibraryInfo"]
  P -.-> TTI["TargetTransformInfo"]
  P -.-> MS["MemorySSA, updated if present"]
  P --> EX["SCEVExpander"]
  P --> HR["HashRecognize, CRC only"]
```

Solid arrows are direct use of a helper class; dashed arrows are analyses consumed.

It preserves the standard loop analyses and MemorySSA. See [scalar-evolution](../analysis/scalar-evolution.md), [alias-analysis](../analysis/alias-analysis.md), [memory-ssa](../analysis/memory-ssa.md).

## Diagram 5: IR transformation

Input loop (`a`, `b` are `noalias`):

```llvm
loop:
  %i = phi i64 [ 0, %entry ], [ %i.next, %loop ]
  %pb = getelementptr inbounds i32, ptr %b, i64 %i
  %x = load i32, ptr %pb, align 4
  %pa = getelementptr inbounds i32, ptr %a, i64 %i
  store i32 %x, ptr %pa, align 4
```

Output of `build/bin/opt -passes=loop-idiom -S cp.ll` (function `copy`, excerpt):

```llvm
entry:
  %0 = shl nuw i64 %n, 2
  call void @llvm.memcpy.p0.p0.i64(ptr align 4 %a, ptr align 4 %b, i64 %0, i1 false)
  br label %loop

loop:
  %i = phi i64 [ 0, %entry ], [ %i.next, %loop ]
  %pb = getelementptr inbounds i32, ptr %b, i64 %i
  %x = load i32, ptr %pb, align 4
  %pa = getelementptr inbounds i32, ptr %a, i64 %i
  %i.next = add nuw nsw i64 %i, 1
```

```mermaid
flowchart LR
  A["loop with load and store"] --> B["memcpy in preheader"]
  A --> C["store erased, load left dead"]
```

In the same file, the function `prev` (`a[i] = a[i-1]`, a value carried from the previous iteration) is left unchanged. That loop is exactly what predictive commoning targets.

## Relevance to predictive commoning

- It runs earlier, so plain copy and fill loops will be gone before your pass sees them.
- Reuse the pattern of [`processLoopStoreOfLoopLoad`](../../llvm/lib/Transforms/Scalar/LoopIdiomRecognize.cpp#L1358): SCEV `AddRec` on the load address, `SCEVExpander` for preheader code, `SCEVExpanderCleaner` to undo it on failure.
- [`mayLoopAccessLocation`](../../llvm/lib/Transforms/Scalar/LoopIdiomRecognize.cpp#L964) is a simple "does anything in this loop write here" check; predictive commoning needs the same, but distance-aware (see [dependence-analysis](../analysis/dependence-analysis.md)).

## Key source locations

| Function | Location | Role |
|---|---|---|
| `runOnLoop` | [`runOnLoop`](../../llvm/lib/Transforms/Scalar/LoopIdiomRecognize.cpp#L273) | setup, countable split |
| `runOnCountableLoop` | [`runOnCountableLoop`](../../llvm/lib/Transforms/Scalar/LoopIdiomRecognize.cpp#L308) | scan blocks, CRC |
| `isLegalStore` | [`isLegalStore`](../../llvm/lib/Transforms/Scalar/LoopIdiomRecognize.cpp#L405) | classify stores |
| `processLoopStores` | [`processLoopStores`](../../llvm/lib/Transforms/Scalar/LoopIdiomRecognize.cpp#L593) | chain adjacent stores |
| `processLoopStridedStore` | [`processLoopStridedStore`](../../llvm/lib/Transforms/Scalar/LoopIdiomRecognize.cpp#L1090) | emit memset |
| `processLoopStoreOfLoopLoad` | [`processLoopStoreOfLoopLoad`](../../llvm/lib/Transforms/Scalar/LoopIdiomRecognize.cpp#L1358) | emit memcpy or memmove |
| `runOnNoncountableLoop` | [`runOnNoncountableLoop`](../../llvm/lib/Transforms/Scalar/LoopIdiomRecognize.cpp#L2010) | bit and string idioms |
