# SROA and mem2reg (memory to SSA values)

SROA ("scalar replacement of aggregates") splits a stack variable (`alloca`) into independent pieces and turns the pieces into SSA values (values defined once, merged at joins by PHI nodes). mem2reg is the final step on its own: it only promotes allocas that are already simple. After these passes, locals no longer need loads and stores.

| | SROA | mem2reg |
|---|---|---|
| `opt -passes=` | `sroa` (`sroa<preserve-cfg>`, `sroa<modify-cfg>`) | `mem2reg` |
| Entry point | [`SROAPass::run`](../../llvm/lib/Transforms/Scalar/SROA.cpp#L6642) | [`PromotePass::run`](../../llvm/lib/Transforms/Utils/Mem2Reg.cpp#L63) |
| Main files | `Scalar/SROA.cpp`, `Utils/PromoteMemoryToRegister.cpp` | `Utils/Mem2Reg.cpp`, `Utils/PromoteMemoryToRegister.cpp` |
| Kind | function | function |
| Default pipeline | [`SROAPass`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L523) early in function simplification (also [`SROAPass`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L1063) before inlining, and after unrolling) | [`PromotePass`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L1130) in module cleanup |

## Diagram 1: High-level architecture

```mermaid
flowchart TD
  P["SROAPass::run<br/>SROA.cpp:6642"] --> R["SROA::runSROA<br/>SROA.cpp:6582"]
  R --> A["SROA::runOnAlloca<br/>SROA.cpp:6422"]
  A --> F["AggLoadStoreRewriter<br/>SROA.cpp:4329"]
  A --> S["AllocaSlices<br/>SROA.cpp:626"]
  A --> SP["SROA::splitAlloca<br/>SROA.cpp:6105"]
  SP --> RP["SROA::rewritePartition<br/>SROA.cpp:5807"]
  RP --> W["AllocaSliceRewriter<br/>SROA.cpp:2861"]
  R --> PR["SROA::promoteAllocas<br/>SROA.cpp:6566"]
  PR --> M["PromoteMemToReg<br/>PromoteMemoryToRegister.cpp:1362"]
  MR["PromotePass::run<br/>Mem2Reg.cpp:63"] --> H["promoteMemoryToRegister<br/>Mem2Reg.cpp:37"]
  H --> M
```

Solid arrows are direct calls or direct construction and use.

A *slice* is one byte range of an alloca touched by one use. SROA first records all slices, groups overlapping ones into *partitions*, gives every partition its own new alloca, and hands the result to the same SSA builder that mem2reg uses. The difference between the two passes is all the work before that last call.

## Diagram 2: Execution flow

```mermaid
sequenceDiagram
  participant P as SROAPass::run
  participant S as SROA::runSROA
  participant A as SROA::runOnAlloca
  participant M as PromoteMemToReg
  P->>S: DomTreeUpdater, AssumptionCache
  S->>S: collect entry block allocas into Worklist
  loop until Worklist empty
    S->>A: pop alloca
    A->>A: AggLoadStoreRewriter rewrite
    A->>A: build AllocaSlices
    A->>A: splitAlloca, presplit, rewritePartition
    A->>A: speculate PHI and select loads
    S->>S: deleteDeadInstructions
  end
  S->>M: promoteAllocas on PromotableAllocas
  S->>S: repeat for PostPromotionWorklist
```

The outer loop exists because promoting one alloca can make another one promotable, so those are queued again.

The SSA construction itself (both passes):

```mermaid
flowchart TD
  R["PromoteMem2Reg::run<br/>PromoteMemoryToRegister.cpp:898"] --> A["rewriteSingleStoreAlloca<br/>PromoteMemoryToRegister.cpp:583"]
  R --> B["promoteSingleBlockAlloca<br/>PromoteMemoryToRegister.cpp:695"]
  R --> C["ComputeLiveInBlocks<br/>PromoteMemoryToRegister.cpp:1145"]
  R --> D["IDF.calculate<br/>PromoteMemoryToRegister.cpp:994"]
  R --> E["QueuePhiNode<br/>PromoteMemoryToRegister.cpp:1213"]
  R --> F["RenamePass<br/>PromoteMemoryToRegister.cpp:1247"]
  R --> G["simplifyInstruction on new PHIs<br/>PromoteMemoryToRegister.cpp:1070"]
```

Solid arrows are direct calls. They are made in the order listed; the first two are shortcuts that finish an alloca early.

For the general case, the *iterated dominance frontier* (IDF) is the set of blocks where definitions from different paths meet, so a PHI is needed there. PHIs are placed only where the variable is still live, then `RenamePass` walks the CFG and replaces each load with the current value.

## Diagram 3: Decision flow

```mermaid
flowchart TD
  A["alloca<br/>SROA.cpp:6422 runOnAlloca"] --> U{"use_empty<br/>SROA.cpp:6430"}
  U -->|yes| DEL["delete"]
  U -->|no| SZ{"array, scalable or zero size<br/>isScalable SROA.cpp:6440"}
  SZ -->|yes| SKIP["leave alone"]
  SZ -->|no| E{"AS.isEscaped<br/>SROA.cpp:6451"}
  E -->|yes| SKIP
  E -->|no| RO{"isEscapedReadOnly<br/>SROA.cpp:6454"}
  RO -->|yes| FW["propagateStoredValuesToLoads<br/>SROA.cpp:6341"]
  RO -->|no| T["selectPartitionType<br/>SROA.cpp:5668"]
  T --> OK{"rewrite Promotable and PHI/select safe<br/>isSafePHIToSpeculate SROA.cpp:1609"}
  OK -->|yes| Q["queue for promotion"]
  OK -->|no| AG["keep alloca, maybe revisit slices"]
```

Arrows are control flow.

*Escaped* means the address leaks somewhere SROA cannot follow (for example passed to an unknown call), so splitting would be wrong. A PHI or select of pointers does not block promotion if the loads can be safely executed on each incoming pointer (*speculation*); [`isSafeSelectToSpeculateOrPredicate`](../../llvm/lib/Transforms/Scalar/SROA.cpp#L1880) does the same test for selects and, with `modify-cfg`, may add branches instead.

mem2reg's test is [`isAllocaPromotable`](../../llvm/lib/Transforms/Utils/PromoteMemoryToRegister.cpp#L67): every user must be a non-volatile load or store of one single type (or a lifetime, droppable or `fake_use` intrinsic), and the alloca's address must never be the stored value. A GEP user fails this test.

Partition type choice ([`selectPartitionType`](../../llvm/lib/Transforms/Scalar/SROA.cpp#L5668)) tries, in turn, vector promotion ([`isVectorPromotionViable`](../../llvm/lib/Transforms/Scalar/SROA.cpp#L2424)), a common access type ([`findCommonType`](../../llvm/lib/Transforms/Scalar/SROA.cpp#L1540)), integer widening ([`isIntegerWideningViable`](../../llvm/lib/Transforms/Scalar/SROA.cpp#L2601)) and then fallbacks.

## Diagram 4: Dependencies

```mermaid
flowchart LR
  DT["DominatorTreeAnalysis"] -.-> S["SROAPass"]
  AC["AssumptionAnalysis"] -.-> S
  DT -.-> M["PromotePass"]
  AC -.-> M
  S --> DTU["DomTreeUpdater Lazy<br/>SROA.cpp:6645"]
  S -.->|"via promoteAllocas"| T["PromoteMemToReg<br/>PromoteMemoryToRegister.cpp:1362"]
  M -.->|"via promoteMemoryToRegister"| T
  T --> P["PromoteMem2Reg::run<br/>PromoteMemoryToRegister.cpp:898"]
  P --> IDF["ForwardIDFCalculator<br/>PromoteMemoryToRegister.cpp:907"]
  P --> IS["simplifyInstruction<br/>PromoteMemoryToRegister.cpp:1070"]
```

Solid arrows are direct use in code; dashed arrows are analyses requested from the pass manager or indirect calls (labelled).

Neither pass uses alias analysis or MemorySSA: an alloca whose address does not escape can only be accessed through its own uses. mem2reg preserves all CFG analyses. SROA preserves the dominator tree, and preserves CFG analyses only when `CFGChanged` is false (see [`SROAPass::run`](../../llvm/lib/Transforms/Scalar/SROA.cpp#L6642)).

## Diagram 5: IR transformation

Commands, from the repo root: `build/bin/opt -passes=sroa -S in.ll` and `build/bin/opt -passes=mem2reg -S in.ll`. Before:

```llvm
define i32 @sum(ptr %a, i32 %n) {
entry:
  %s = alloca { i32, i32 }, align 4
  %cnt = getelementptr inbounds { i32, i32 }, ptr %s, i32 0, i32 1
  store i32 0, ptr %s, align 4
  store i32 0, ptr %cnt, align 4
  br label %loop
loop:
  %i = load i32, ptr %cnt, align 4
  %idx = sext i32 %i to i64
  %p = getelementptr inbounds i32, ptr %a, i64 %idx
  %v = load i32, ptr %p, align 4
  %acc = load i32, ptr %s, align 4
  %add = add nsw i32 %acc, %v
  store i32 %add, ptr %s, align 4
  %inc = add nsw i32 %i, 1
  store i32 %inc, ptr %cnt, align 4
  %c = icmp slt i32 %inc, %n
  br i1 %c, label %loop, label %exit
exit:
  %r = load i32, ptr %s, align 4
  ret i32 %r
}
```

After `sroa` (module header trimmed):

```llvm
define i32 @sum(ptr %a, i32 %n) {
entry:
  br label %loop

loop:                                             ; preds = %loop, %entry
  %s.sroa.4.0 = phi i32 [ 0, %entry ], [ %inc, %loop ]
  %s.sroa.0.0 = phi i32 [ 0, %entry ], [ %add, %loop ]
  %idx = sext i32 %s.sroa.4.0 to i64
  %p = getelementptr inbounds i32, ptr %a, i64 %idx
  %v = load i32, ptr %p, align 4
  %add = add nsw i32 %s.sroa.0.0, %v
  %inc = add nsw i32 %s.sroa.4.0, 1
  %c = icmp slt i32 %inc, %n
  br i1 %c, label %loop, label %exit

exit:                                             ; preds = %loop
  ret i32 %add
}
```

`mem2reg` on the same input changes nothing, because the alloca has a GEP user.

```mermaid
flowchart LR
  A["one struct alloca"] --> B["two partitions, offset 0 and 4"]
  B --> C["two loop header PHIs"]
  C --> D["all stack loads and stores gone"]
```

SROA split the struct into two 4-byte partitions (`sroa.0`, `sroa.4`) and each became a PHI. The load from `%p` stays: it reads caller memory, not a local.

## Relevance to predictive commoning

- Run this first: predictive commoning should see SSA scalars, not locals in allocas.
- The result shape (header PHI with a preheader value and a latch value) is exactly what predictive commoning produces for array elements carried across iterations.
- `PromoteMemToReg` is reusable: a pass may store carried values into new allocas and let it build the PHIs. `SSAUpdater` is the other option; [loop-load-elimination](loop-load-elimination.md) is the closest existing pass to predictive commoning.
- It does not help with memory reached through arguments or globals; that needs alias and dependence analysis.

## Key source locations

| Function | Location | Role |
|---|---|---|
| `SROAPass::run` | [`SROAPass::run`](../../llvm/lib/Transforms/Scalar/SROA.cpp#L6642) | pass entry |
| `runSROA` | [`runSROA`](../../llvm/lib/Transforms/Scalar/SROA.cpp#L6582) | worklist driver |
| `runOnAlloca` | [`runOnAlloca`](../../llvm/lib/Transforms/Scalar/SROA.cpp#L6422) | process one alloca |
| `AllocaSlices` | [`AllocaSlices`](../../llvm/lib/Transforms/Scalar/SROA.cpp#L626) | records byte ranges used |
| `presplitLoadsAndStores` | [`presplitLoadsAndStores`](../../llvm/lib/Transforms/Scalar/SROA.cpp#L5166) | cuts wide loads and stores |
| `splitAlloca` | [`splitAlloca`](../../llvm/lib/Transforms/Scalar/SROA.cpp#L6105) | forms partitions |
| `rewritePartition` | [`rewritePartition`](../../llvm/lib/Transforms/Scalar/SROA.cpp#L5807) | new alloca and rewrite |
| `isAllocaPromotable` | [`isAllocaPromotable`](../../llvm/lib/Transforms/Utils/PromoteMemoryToRegister.cpp#L67) | promotion legality |
| `PromoteMem2Reg::run` | [`PromoteMem2Reg::run`](../../llvm/lib/Transforms/Utils/PromoteMemoryToRegister.cpp#L898) | SSA construction |
| `RenamePass` | [`RenamePass`](../../llvm/lib/Transforms/Utils/PromoteMemoryToRegister.cpp#L1247) | replaces loads with values |
| `promoteMemoryToRegister` | [`promoteMemoryToRegister`](../../llvm/lib/Transforms/Utils/Mem2Reg.cpp#L37) | mem2reg loop over entry allocas |
