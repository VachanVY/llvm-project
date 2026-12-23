# VectorCombine

VectorCombine is a **peephole** pass for vector code: it looks at one small pattern at a time (a shuffle of two adds, a load followed by an extract) and replaces it with a cheaper equivalent. It is like [InstCombine](instcombine.md), with one key difference: InstCombine mostly rewrites into a fixed canonical form without asking the target about cost, while VectorCombine asks the target (TTI) for the cost of the old and new forms. It mainly cleans up after the two vectorizers.

| | |
|---|---|
| `opt -passes=` name | `vector-combine` (option: `vector-combine<early-folds-only>`) |
| Entry point | [`VectorCombinePass::run`](../../llvm/lib/Transforms/Vectorize/VectorCombine.cpp#L7615) |
| Main file | [VectorCombine.cpp](../../llvm/lib/Transforms/Vectorize/VectorCombine.cpp) |
| Pass kind | Function pass |
| Default pipeline | Twice: early in function simplification, shortly before GVN, with [`TryEarlyFoldsOnly`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L657); and in full after SLP in `addVectorPasses` ([`VectorCombinePass`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L1362)) |

## Diagram 1: High-level architecture

```mermaid
flowchart TD
  P["VectorCombinePass::run<br/>VectorCombine.cpp:7615"]
  V["VectorCombine class<br/>VectorCombine.cpp:66"]
  R["VectorCombine::run with the FoldInst dispatcher<br/>VectorCombine.cpp:7373"]
  W["InstructionWorklist<br/>VectorCombine.cpp:100"]
  M["Memory folds, such as scalarizeLoad<br/>VectorCombine.cpp:2189"]
  S["Shuffle folds, such as foldShuffleOfBinops<br/>VectorCombine.cpp:2850"]
  E["Extract folds, such as foldExtractExtract<br/>VectorCombine.cpp:680"]
  D["Reduction folds, such as foldBinopOfReductions<br/>VectorCombine.cpp:1705"]
  P --> V
  P --> R
  R --> M
  R --> S
  R --> E
  R --> D
  R -.->|"revisits changed instructions from"| W
```
*Solid: direct construction or call. Dashed: data structure in use. The four families are this page's grouping, not classes in the source.*

The pass is a long list of independent `fold...` functions. Each returns `true` if it changed the IR. New instructions go into the worklist automatically (through an IRBuilder callback), so one fold can enable another.

## Diagram 2: Execution flow

```mermaid
sequenceDiagram
  participant P as VectorCombinePass::run
  participant R as VectorCombine::run
  participant F as FoldInst lambda
  participant T as One fold function
  P->>R: run (7615)
  loop every instruction in reachable blocks
    R->>F: FoldInst
    F->>T: try folds by type and opcode, stop at first success
    T->>T: match the pattern, check legality
    T->>T: compare OldCost and NewCost from TTI
    T-->>F: true if the IR was changed
  end
  loop until the worklist is empty
    R->>R: delete the instruction if it is dead
    R->>F: FoldInst on instructions touched by earlier folds
  end
  R-->>P: MadeChange
```
*Every solid arrow is a direct call; numbers are lines in VectorCombine.cpp.*

First there is one sweep over the function, then a worklist loop until nothing changes. The dispatcher filters by result type and opcode, to avoid calling dozens of matchers on every instruction. Dead instructions are deleted along the way.

## Diagram 3: Decision flow

### Diagram 3a: The dispatcher

```mermaid
flowchart TD
  A{"Target has vector registers and pass not disabled<br/>VectorCombine.cpp:7373 VectorCombine"} -->|"no"| X["No change"]
  A -->|"yes"| B["Early folds: vectorizeLoadInsert, scalarizeLoad, foldInsertElementsToStores"]
  B -->|"one succeeded"| Y["Changed: queue the users"]
  B -->|"none"| C{"TryEarlyFoldsOnly<br/>VectorCombine.cpp:7433"}
  C -->|"yes"| X
  C -->|"no"| D{"Fixed-width vector result"}
  D -->|"yes"| E["Insert, shuffle, load, bitcast, logic and PHI folds"]
  D -->|"no"| F["Call, extract, compare and scalar binop folds"]
  E -->|"one succeeded"| Y
  F -->|"one succeeded"| Y
  E -->|"none"| X
  F -->|"none"| X
```
*Arrows are control flow. Only some folds are named.*

The early run is limited to folds that help at any time and, per the source comment, "do not introduce new vector operations". The full run may produce forms that InstCombine and others would not recognise as well, so it is done late.

### Diagram 3b: A typical fold, scalarizeLoad

```mermaid
flowchart TD
  A{"Simple vector load with byte-sized elements<br/>VectorCombine.cpp:2189 scalarizeLoad"} -->|"no"| X["Keep the vector load"]
  A -->|"yes"| B{"All users are extracts, or all are bitcasts, in the same block"}
  B -->|"no"| X
  B -->|"yes"| C{"No write to memory between load and users, within the scan limit"}
  C -->|"no"| X
  C -->|"yes, extracts"| D{"canScalarizeAccess: index is in bounds<br/>VectorCombine.cpp:1850"}
  D -->|"no"| X
  D -->|"yes"| E{"ScalarizedCost is not above OriginalCost<br/>VectorCombine.cpp:2307"}
  E -->|"no"| X
  E -->|"yes"| F["Replace the extracts with scalar loads"]
```
*Arrows are control flow. On equal cost, the load must have exactly one use. The all-bitcasts case goes to `scalarizeLoadBitcast` instead.*

Every fold has this shape: match, prove safety, compare costs, rewrite. The scan between load and user is limited (option `vector-combine-max-scan-instrs`, default 30) so that compile time stays linear. A different fold can go the other way: `vectorizeLoadInsert` turns a scalar load plus insert into a vector load.

## Diagram 4: Dependencies

```mermaid
flowchart LR
  V["VectorCombinePass::run<br/>VectorCombine.cpp:7615"]
  V --> TTI["TargetIRAnalysis: costs decide most folds"]
  V --> DT["DominatorTreeAnalysis: skip unreachable blocks, prove facts"]
  V --> AA["AAManager: is memory modified in between"]
  V --> AC["AssumptionAnalysis"]
```
*Solid: `FAM.getResult`.*

**Preserved when IR changed:** CFG analyses only; no blocks are added or removed. The cost kind is code size in functions optimised for size, and throughput otherwise. It uses neither LoopInfo nor ScalarEvolution, so it has no idea that it is inside a loop. See [target-transform-info](../analysis/target-transform-info.md).

## Diagram 5: IR transformation

Before:

```llvm
define i32 @load_extract(ptr %p) {
entry:
  %v = load <4 x i32>, ptr %p, align 16
  %e = extractelement <4 x i32> %v, i64 2
  ret i32 %e
}

define <4 x float> @binop_shuffle(<4 x float> %a, <4 x float> %b, <4 x float> %c, <4 x float> %d) {
entry:
  %x = fadd <4 x float> %a, %b
  %y = fadd <4 x float> %c, %d
  %r = shufflevector <4 x float> %x, <4 x float> %y, <4 x i32> <i32 0, i32 1, i32 4, i32 5>
  ret <4 x float> %r
}
```

After `build/bin/opt -passes=vector-combine -S extract.ll` for x86-64 (module header trimmed):

```llvm
define i32 @load_extract(ptr %p) {
entry:
  %0 = getelementptr inbounds i8, ptr %p, i64 8
  %e = load i32, ptr %0, align 8
  ret i32 %e
}

define <4 x float> @binop_shuffle(<4 x float> %a, <4 x float> %b, <4 x float> %c, <4 x float> %d) {
entry:
  %0 = shufflevector <4 x float> %a, <4 x float> %c, <4 x i32> <i32 0, i32 1, i32 4, i32 5>
  %1 = shufflevector <4 x float> %b, <4 x float> %d, <4 x i32> <i32 0, i32 1, i32 4, i32 5>
  %r = fadd <4 x float> %0, %1
  ret <4 x float> %r
}
```

```mermaid
flowchart LR
  A["Vector load, extract lane 2"] -->|"scalarizeLoad"| B["Scalar load at offset 8"]
  C["2 fadd, then 1 shuffle"] -->|"foldShuffleOfBinops"| D["2 shuffles, then 1 fadd"]
```
*Arrows mean "is replaced by". Fold names are inferred from the code patterns, not from a debug trace.*

In the first function only 4 of the 16 loaded bytes were used, so a scalar load does the job. The second trades an `fadd` for a shuffle, and TTI says that is cheaper here. With `vector-combine<early-folds-only>` the first function is changed in the same way and the second is left alone.

## Relevance to predictive commoning

- **Barely relevant directly.** It works on vectors and never carries values across a backedge.
- **It leaves the recurrence splice alone**, in the case tested: running it on the output of [LoopVectorize](loop-vectorize.md) for a commoned loop kept `vector.recur` and its splice `shufflevector` as they were.
- **Position:** the full run is the last vector clean-up before the late unroll. A commoning pass placed after it sees final vector code, in which wide loads can overlap, such as `a[i..i+3]` and `a[i+1..i+4]`.
- **Worth copying:** the pattern of "old cost against new cost, both from TTI" is a good template for your own profitability check. For a commoned loop, compare the loads removed with the PHIs (registers) added.

## Key source locations

| Function | Role |
|---|---|
| [`VectorCombine::run`](../../llvm/lib/Transforms/Vectorize/VectorCombine.cpp#L7373) | Dispatcher and worklist loop |
| [`vectorizeLoadInsert`](../../llvm/lib/Transforms/Vectorize/VectorCombine.cpp#L250) | Scalar load + insert to vector load |
| [`scalarizeLoad`](../../llvm/lib/Transforms/Vectorize/VectorCombine.cpp#L2189) | Vector load + extracts to scalar loads |
| [`foldInsertElementsToStores`](../../llvm/lib/Transforms/Vectorize/VectorCombine.cpp#L2015) | Load/insert/store of a vector to a scalar store |
| [`foldExtractExtract`](../../llvm/lib/Transforms/Vectorize/VectorCombine.cpp#L680) | Scalar op on two extracts to vector op + one extract |
| [`foldShuffleOfBinops`](../../llvm/lib/Transforms/Vectorize/VectorCombine.cpp#L2850) | Shuffle of two binops to a binop of shuffles |
| [`foldShuffleOfAdjacentLoads`](../../llvm/lib/Transforms/Vectorize/VectorCombine.cpp#L7101) | Two adjacent vector loads feeding shuffles to one wide load |
| [`shrinkLoadForShuffles`](../../llvm/lib/Transforms/Vectorize/VectorCombine.cpp#L6947) | Narrows a load when only some lanes are used |
| [`isMemModifiedBetween`](../../llvm/lib/Transforms/Vectorize/VectorCombine.cpp#L1775) | Bounded memory-clobber scan |
