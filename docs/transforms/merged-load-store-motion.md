# MergedLoadStoreMotion (store sinking across diamonds)

This pass looks for a *diamond* (an `if`/`else` whose two arms rejoin in one block) and, when both arms store to the same address, replaces the two stores with one store in the join block. Despite its name it **no longer hoists loads**: the file header says load hoisting is now covered by GVNHoist, and no code here touches loads.

| | |
|---|---|
| `opt -passes=` | `mldst-motion` (`mldst-motion<split-footer-bb>`) |
| Entry point | [`MergedLoadStoreMotionPass::run`](../../llvm/lib/Transforms/Scalar/MergedLoadStoreMotion.cpp#L389) |
| Main file | `Scalar/MergedLoadStoreMotion.cpp` |
| Kind | function |
| Default pipeline | -O2/-O3 function simplification, just before GVN: [`MergedLoadStoreMotionPass`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L660) |

## Diagram 1: High-level architecture

```mermaid
flowchart TD
  P["MergedLoadStoreMotionPass::run<br/>MergedLoadStoreMotion.cpp:389"] --> R["MergedLoadStoreMotion::run<br/>MergedLoadStoreMotion.cpp:370"]
  R --> D["isDiamondHead<br/>MergedLoadStoreMotion.cpp:139"]
  R --> M["mergeStores<br/>MergedLoadStoreMotion.cpp:307"]
  M --> C["canSinkFromBlock<br/>MergedLoadStoreMotion.cpp:186"]
  C --> B["isStoreSinkBarrierInRange<br/>MergedLoadStoreMotion.cpp:171"]
  M --> G["canSinkStoresAndGEPs<br/>MergedLoadStoreMotion.cpp:235"]
  M --> S["sinkStoresAndGEPs<br/>MergedLoadStoreMotion.cpp:251"]
  S --> PH["getPHIOperand<br/>MergedLoadStoreMotion.cpp:215"]
```

Solid arrows are direct calls.

The whole pass is one class with no state except the alias analysis pointer. It only examines blocks that end in a conditional branch forming a strict diamond; triangles (`if` without `else`) are skipped.

## Diagram 2: Execution flow

```mermaid
sequenceDiagram
  participant R as run
  participant M as mergeStores
  participant C as canSinkFromBlock
  participant S as sinkStoresAndGEPs
  R->>M: each block where isDiamondHead
  M->>M: scan first arm bottom up for simple stores
  M->>C: find matching store in second arm
  C-->>M: Store1 or null
  M->>M: canSinkStoresAndGEPs
  M->>M: SplitBlockPredecessors if tail has 3 or more preds
  M->>S: merge the pair
  M->>M: restart scan from the bottom
```

Scanning from the bottom means the last store of each arm is matched first, which keeps the order of stores when several pairs sink one after another.

## Diagram 3: Decision flow

```mermaid
flowchart TD
  H{"isDiamondHead<br/>MergedLoadStoreMotion.cpp:139"} -->|no| X["skip"]
  H -->|yes| T{"tail has 3 or more preds and no split option<br/>hasNPredecessorsOrMore :324"}
  T -->|yes| X
  T -->|no| S{"store isSimple<br/>MergedLoadStoreMotion.cpp:338"}
  S -->|no| X2["try earlier instruction"]
  S -->|yes| B{"size budget<br/>MagicCompileTimeControl :342"}
  B -->|exceeded| STOP["stop"]
  B -->|ok| A{"isMustAlias, no barrier, hasSameSpecialState, castable<br/>canSinkFromBlock :186"}
  A -->|no| X2
  A -->|yes| G{"same pointer or identical single-use GEPs<br/>canSinkStoresAndGEPs :235"}
  G -->|no| STOP
  G -->|yes| DO["sinkStoresAndGEPs"]
```

Arrows are control flow.

A *barrier* is anything after the store in its own arm that may throw, or may read or write that memory location. Both arms are checked. The addresses must be provably identical (`isMustAlias`). If a matched pair cannot be sunk, the scan stops, so no earlier store is moved past it.

## Diagram 4: Dependencies

```mermaid
flowchart LR
  AA["AAManager"] -.-> P["MergedLoadStoreMotion<br/>MergedLoadStoreMotion.cpp:98"]
  P --> M["isMustAlias and canInstructionRangeModRef<br/>MergedLoadStoreMotion.cpp:180"]
  P --> SB["SplitBlockPredecessors<br/>MergedLoadStoreMotion.cpp:355"]
  P --> CM["combineMetadataForCSE<br/>MergedLoadStoreMotion.cpp:264"]
  P --> K["preserves CFGAnalyses only without split-footer-bb<br/>MergedLoadStoreMotion.cpp:397"]
```

Dashed arrows are analyses requested by the pass; solid arrows are calls made or results returned.

Only alias analysis is needed: no dominator tree, MemorySSA or loop information. `split-footer-bb` is off by default, so by default the CFG never changes.

## Diagram 5: IR transformation

Command: `build/bin/opt -passes=mldst-motion -S in.ll`. Before:

```llvm
define void @f(ptr %p, i32 %a, i32 %b, i1 %c) {
entry:
  br i1 %c, label %then, label %else
then:
  %x = add i32 %a, 1
  %g1 = getelementptr inbounds i32, ptr %p, i64 3
  store i32 %x, ptr %g1, align 4
  br label %end
else:
  %y = mul i32 %b, 3
  %g2 = getelementptr inbounds i32, ptr %p, i64 3
  store i32 %y, ptr %g2, align 4
  br label %end
end:
  ret void
}
```

After:

```llvm
define void @f(ptr %p, i32 %a, i32 %b, i1 %c) {
entry:
  br i1 %c, label %then, label %else

then:                                             ; preds = %entry
  %x = add i32 %a, 1
  br label %end

else:                                             ; preds = %entry
  %y = mul i32 %b, 3
  br label %end

end:                                              ; preds = %else, %then
  %y.sink = phi i32 [ %x, %then ], [ %y, %else ]
  %0 = getelementptr inbounds i32, ptr %p, i64 3
  store i32 %y.sink, ptr %0, align 4
  ret void
}
```

```mermaid
flowchart LR
  A["store in then and store in else"] --> B["PHI of the two values in end"]
  B --> C["one GEP and one store in end"]
```

The same command on a diamond whose arms each load `%p` leaves both loads in place, confirming that no load hoisting happens.

## Relevance to predictive commoning

- Barely relevant: it moves stores within one acyclic region and never removes loads.
- Indirect effect: it can reduce the number of store instructions in a loop body before your pass analyses it.
- For hoisting duplicate loads out of branches see [gvn-hoist-sink](gvn-hoist-sink.md) and [gvn](gvn.md).

## Key source locations

| Function | Location | Role |
|---|---|---|
| `MergedLoadStoreMotionPass::run` | [`MergedLoadStoreMotionPass::run`](../../llvm/lib/Transforms/Scalar/MergedLoadStoreMotion.cpp#L389) | pass entry |
| `isDiamondHead` | [`isDiamondHead`](../../llvm/lib/Transforms/Scalar/MergedLoadStoreMotion.cpp#L139) | shape test |
| `isStoreSinkBarrierInRange` | [`isStoreSinkBarrierInRange`](../../llvm/lib/Transforms/Scalar/MergedLoadStoreMotion.cpp#L171) | safety test |
| `canSinkFromBlock` | [`canSinkFromBlock`](../../llvm/lib/Transforms/Scalar/MergedLoadStoreMotion.cpp#L186) | find partner store |
| `sinkStoresAndGEPs` | [`sinkStoresAndGEPs`](../../llvm/lib/Transforms/Scalar/MergedLoadStoreMotion.cpp#L251) | rewrite |
| `mergeStores` | [`mergeStores`](../../llvm/lib/Transforms/Scalar/MergedLoadStoreMotion.cpp#L307) | per diamond driver |
