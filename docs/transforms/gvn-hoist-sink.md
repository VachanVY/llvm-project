# GVNHoist and GVNSink

Both passes use *value numbering* (giving the same number to expressions that compute the same value) to merge duplicated code around branches. GVNHoist moves identical instructions from several paths **up** to a common dominator. GVNSink moves matching instructions from several predecessors **down** into their join block. Both are **off by default**.

| | GVNHoist | GVNSink |
|---|---|---|
| `opt -passes=` | `gvn-hoist` | `gvn-sink` |
| Entry point | [`GVNHoistPass::run`](../../llvm/lib/Transforms/Scalar/GVNHoist.cpp#L1171) | [`GVNSinkPass::run`](../../llvm/lib/Transforms/Scalar/GVNSink.cpp#L841) |
| Main file | `Scalar/GVNHoist.cpp` | `Scalar/GVNSink.cpp` |
| Kind | function | function |
| Default pipeline | only with `enable-gvn-hoist` ([`GVNHoistPass`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L530)), default false | only with `enable-gvn-sink` ([`GVNSinkPass`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L534)), default false |

## Diagram 1: High-level architecture

```mermaid
flowchart TD
  H["GVNHoist::run<br/>GVNHoist.cpp:482"] --> HE["hoistExpressions<br/>GVNHoist.cpp:1109"]
  HE --> IP["computeInsertionPoints<br/>GVNHoist.cpp:366"]
  IP --> FC["findHoistableCandidates<br/>GVNHoist.cpp:808"]
  FC --> CS["checkSafety<br/>GVNHoist.cpp:734"]
  HE --> HO["GVNHoist::hoist<br/>GVNHoist.cpp:1032"]
  S["GVNSink::run<br/>GVNSink.cpp:509"] --> SB["sinkBB<br/>GVNSink.cpp:710"]
  SB --> AN["analyzeInstructionForSinking<br/>GVNSink.cpp:589"]
  SB --> SL["sinkLastInstruction<br/>GVNSink.cpp:785"]
```

Solid arrows are direct calls.

The two passes share no code. GVNHoist uses the GVN pass's value table (`GVNValueTable`) plus MemorySSA; GVNSink has its own simpler [`ValueTable`](../../llvm/lib/Transforms/Scalar/GVNSink.cpp#L322) that numbers instructions by how their results are *used*.

## Diagram 2: Execution flow

```mermaid
sequenceDiagram
  participant H as GVNHoist run
  participant E as hoistExpressions
  participant I as computeInsertionPoints
  participant O as hoist
  H->>H: DFS numbering of blocks and instructions
  loop until nothing moves or chain limit
    H->>E: function
    E->>E: number scalars, loads, stores, calls
    E->>I: per kind
    I->>I: post dominance frontiers, CHI nodes
    I->>I: findHoistableCandidates, checkSafety
    E->>O: hoisting point list
    O->>O: move one copy, removeAndReplace others
  end
```

A *CHI node* here is a bookkeeping record (not IR) at a branch, listing which equal instruction is available along each outgoing edge; it is the upside-down version of a PHI.

```mermaid
sequenceDiagram
  participant R as GVNSink run
  participant B as sinkBB
  participant A as analyzeInstructionForSinking
  participant L as sinkLastInstruction
  R->>B: each block in reverse post order
  B->>B: collect predecessors, analyzeInitialPHIs
  loop backwards in lockstep
    B->>A: last instructions of all predecessors
    A-->>B: candidate with cost, or stop
  end
  B->>B: pick best candidate with positive cost
  B->>B: SplitBlockPredecessors if only some preds join
  B->>L: repeated NumInstructions times
```

## Diagram 3: Decision flow

Hoisting a load or store:

```mermaid
flowchart TD
  C["candidates with same value number<br/>findHoistableCandidates GVNHoist.cpp:808"] --> S{"safeToHoistLdSt<br/>GVNHoist.cpp:680"}
  S -->|clobber below target| X["reject"]
  S -->|EH or barrier on path| X
  S -->|store with loads on path| X
  S -->|ok| A{"valueAnticipable<br/>GVNHoist.cpp:722"}
  A -->|some successor lacks it| X
  A -->|all successors have it| G{"operands available or GEPs clonable<br/>makeGepOperandsAvailable :998"}
  G -->|no| X
  G -->|yes| DO["hoist and replace"]
```

Sinking:

```mermaid
flowchart TD
  P{"2 or more preds ending in br or switch<br/>sinkBB GVNSink.cpp:710"} -->|no| X["skip"]
  P -->|yes| V{"at least two instructions share a number<br/>analyzeInstructionForSinking :589"}
  V -->|no| X
  V -->|yes| O{"same operation, not PHI, EH pad or alloca<br/>shouldAvoidSinkingInstruction :536"}
  O -->|no| X
  O -->|yes| Q{"differing operands may become PHIs<br/>canReplaceOperandWithVariable"}
  Q -->|no| X
  Q -->|yes| K{"Cost above zero<br/>calculateCost :109"}
  K -->|no| X
  K -->|yes| DO["sink"]
```

Arrows are control flow.

Hoisting is only done when the value is *anticipable*: every path leaving the target block computes it anyway, so nothing is speculated. Sinking is a trade: cost is `instructions * (blocks - 1) - extraPHIs^2`, minus 2 if an edge must be split. Hoisting is also bounded by `gvn-hoist-max-bbs` (4), `gvn-hoist-max-depth` (100) and `gvn-hoist-max-chain-length` (10).

## Diagram 4: Dependencies

```mermaid
flowchart LR
  DT["DominatorTreeAnalysis"] -.-> H["GVNHoist, created by GVNHoistPass::run<br/>GVNHoist.cpp:1171"]
  PDT["PostDominatorTreeAnalysis"] -.-> H
  AA["AAManager"] -.-> H
  MS["MemorySSAAnalysis"] -.-> H
  H --> VT["GVNValueTable<br/>GVNHoist.cpp:145"]
  H --> U["MemorySSAUpdater moveToPlace<br/>GVNHoist.cpp:986"]
  H --> K["preserves DominatorTree and MemorySSA<br/>GVNHoist.cpp:1180"]
  S["GVNSinkPass<br/>GVNSink.cpp:841"] --> N["preserves none<br/>GVNSink.cpp:846"]
```

Dashed arrows are analyses requested by the pass; solid arrows are use or results.

GVNSink requests no analyses at all. See [dominator-tree](../analysis/dominator-tree.md), [memory-ssa](../analysis/memory-ssa.md) and [gvn](gvn.md).

## Diagram 5: IR transformation

Commands: `build/bin/opt -passes=gvn-hoist -S hoist.ll` and `build/bin/opt -passes=gvn-sink -S sink.ll`.

Hoist, before:

```llvm
define i32 @h(ptr %p, i1 %c, i32 %a) {
entry:
  br i1 %c, label %then, label %else
then:
  %l = load i32, ptr %p, align 4
  %x = add i32 %l, %a
  br label %end
else:
  %r = load i32, ptr %p, align 4
  %y = mul i32 %r, 3
  br label %end
end:
  %v = phi i32 [ %x, %then ], [ %y, %else ]
  ret i32 %v
}
```

After:

```llvm
define i32 @h(ptr %p, i1 %c, i32 %a) {
entry:
  %l = load i32, ptr %p, align 4
  br i1 %c, label %then, label %else

then:                                             ; preds = %entry
  %x = add i32 %l, %a
  br label %end

else:                                             ; preds = %entry
  %y = mul i32 %l, 3
  br label %end

end:                                              ; preds = %else, %then
  %v = phi i32 [ %x, %then ], [ %y, %else ]
  ret i32 %v
}
```

Sink, before:

```llvm
define i32 @s(i32 %a, i32 %b, i1 %c, ptr %p, ptr %q) {
entry:
  br i1 %c, label %then, label %else
then:
  %l = load i32, ptr %p, align 4
  %x = add i32 %l, %a
  %x2 = mul i32 %x, 7
  br label %end
else:
  %r = load i32, ptr %q, align 4
  %y = add i32 %r, %b
  %y2 = mul i32 %y, 7
  br label %end
end:
  %v = phi i32 [ %x2, %then ], [ %y2, %else ]
  ret i32 %v
}
```

After:

```llvm
define i32 @s(i32 %a, i32 %b, i1 %c, ptr %p, ptr %q) {
entry:
  br i1 %c, label %then, label %else

then:                                             ; preds = %entry
  br label %end

else:                                             ; preds = %entry
  br label %end

end:                                              ; preds = %else, %then
  %q.sink = phi ptr [ %q, %else ], [ %p, %then ]
  %b.sink = phi i32 [ %b, %else ], [ %a, %then ]
  %r = load i32, ptr %q.sink, align 4
  %y = add i32 %r, %b.sink
  %y2 = mul i32 %y, 7
  ret i32 %y2
}
```

```mermaid
flowchart LR
  A["load p in both arms"] --> B["one load in entry"]
  C["load, add, mul in both arms"] --> D["two PHIs, then one load, add, mul in end"]
```

Note that sinking merged two loads of **different** pointers by creating a pointer PHI.

## Relevance to predictive commoning

- Off by default, so normally no effect.
- If enabled, hoisting can help: it gives a loop body one load per address that executes on every path.
- Sinking can hurt: a load through a PHI of pointers no longer has a simple [scalar-evolution](../analysis/scalar-evolution.md) expression, which your pass needs to find the distance between accesses. [simplifycfg](simplifycfg.md) does similar sinking and **is** on by default late in the pipeline.
- Neither pass reasons across iterations.

## Key source locations

| Function | Location | Role |
|---|---|---|
| `GVNHoist::run` | [`GVNHoist::run`](../../llvm/lib/Transforms/Scalar/GVNHoist.cpp#L482) | fixed point driver |
| `computeInsertionPoints` | [`computeInsertionPoints`](../../llvm/lib/Transforms/Scalar/GVNHoist.cpp#L366) | CHI placement |
| `safeToHoistLdSt` | [`safeToHoistLdSt`](../../llvm/lib/Transforms/Scalar/GVNHoist.cpp#L680) | memory safety |
| `hasEHOrLoadsOnPath` | [`hasEHOrLoadsOnPath`](../../llvm/lib/Transforms/Scalar/GVNHoist.cpp#L615) | store barrier check |
| `GVNHoist::hoist` | [`GVNHoist::hoist`](../../llvm/lib/Transforms/Scalar/GVNHoist.cpp#L1032) | rewrite |
| `GVNSink::sinkBB` | [`sinkBB`](../../llvm/lib/Transforms/Scalar/GVNSink.cpp#L710) | per join block |
| `analyzeInstructionForSinking` | [`analyzeInstructionForSinking`](../../llvm/lib/Transforms/Scalar/GVNSink.cpp#L589) | legality and cost |
| `sinkLastInstruction` | [`sinkLastInstruction`](../../llvm/lib/Transforms/Scalar/GVNSink.cpp#L785) | rewrite |
