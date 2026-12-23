# LoopInterchange

Loop interchange swaps the order of two nested loops, for example turning `for j { for i { A[j][i] } }` ordering problems into accesses that walk memory contiguously. It needs a *perfect* (tightly nested) pair, proof from dependence analysis that no dependence gets reversed, and a cost model saying the new order is better.

| Item | Value |
|---|---|
| `opt -passes=` name | `loop-interchange` |
| Entry point | [`LoopInterchangePass::run`](../../llvm/lib/Transforms/Scalar/LoopInterchange.cpp#L2755) |
| Main files | `LoopInterchange.cpp`, `Analysis/LoopCacheAnalysis.cpp`, `Analysis/DependenceAnalysis.cpp` |
| Pass kind | loop nest |
| Default pipeline | On by default: added in the module optimization pipeline (O1 and higher) when [`PTO.LoopInterchange`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L1535) is set, and the tuning option [`LoopInterchange`](../../llvm/include/llvm/Passes/PassBuilder.h#L69) defaults to true. Clang: `-fno-loop-interchange` turns it off ([`InterchangeLoops`](../../clang/lib/Frontend/CompilerInvocation.cpp#L2001)). Not in the full LTO post-link pipeline (a `FIXME` there) |

## Diagram 1: High-level architecture

```mermaid
flowchart TD
  P["LoopInterchangePass::run<br/>LoopInterchange.cpp:2755"] --> S["struct LoopInterchange<br/>LoopInterchange.cpp:640"]
  S --> M["populateDependencyMatrix<br/>LoopInterchange.cpp:125"]
  S --> L["LoopInterchangeLegality<br/>LoopInterchange.cpp:424"]
  S --> PR["LoopInterchangeProfitability<br/>LoopInterchange.cpp:577"]
  S --> T["LoopInterchangeTransform<br/>LoopInterchange.cpp:609"]
  PR -.-> CC["CacheCostManager<br/>LoopInterchange.cpp:552"]
```

The *dependency matrix* has one row per distinct dependence and one column per loop level, each entry `<`, `>`, `=`, `*` (unknown) or `I`, plus a final column saying whether the dependence is known to go forward.

## Diagram 2: Execution flow

```mermaid
sequenceDiagram
  participant P as run
  participant S as LoopInterchange
  participant L as Legality
  participant R as Profitability
  participant T as Transform
  P->>S: run(LoopNest)
  S->>S: collectPerfectNests, depth and trip count checks
  S->>S: processLoopList, populateDependencyMatrix
  loop bubble the innermost loop outwards
    S->>L: canInterchangeLoops
    S->>R: isProfitable
    S->>T: transform
    T->>T: adjustLoopBranches and restructureLoops
    S->>S: swap list entries and matrix columns
  end
```

[`processLoopList`](../../llvm/lib/Transforms/Scalar/LoopInterchange.cpp#L731) works like a bubble sort over adjacent loop levels and stops after a round with no change. The matrix is built once and only its columns are swapped.

## Diagram 3a: Screening and dependences

```mermaid
flowchart TD
  A["perfect subnest, depth 2..10,<br/>trip counts computable, one backedge"] -->|no| X["skip nest"]
  A --> B["only simple loads and stores,<br/>not too many memory ops"]
  B -->|no| X
  B --> C["no row that is all unknown"]
  C -->|no| X
  C --> D["every row stays lexicographically<br/>positive after swapping columns"]
  D -->|no| Y["pair rejected"]
```

## Diagram 3b: Structure and profit

```mermaid
flowchart TD
  A["no convergent ops or unsafe calls"] -->|fail| X["pair rejected"]
  A --> B["checkInductionsAndReductions"]
  B -->|fail| X
  B --> C["supported latch PHIs, no re-nested freeze,<br/>currentLimitations, tightlyNested,<br/>supported exit PHIs"]
  C -->|fail| X
  C --> D["both loops iterate more than once"]
  D -->|no| X
  D --> E["cache cost, else instruction order,<br/>else vectorizability says yes"]
  E -->|no| X
  E --> F["interchange"]
```

Arrows in 3a and 3b are control flow. A vector is *lexicographically positive* if its first non-`=` entry is `<`: the source really runs before the sink. See [`isLegalToInterChangeLoops`](../../llvm/lib/Transforms/Scalar/LoopInterchange.cpp#L323). The three profitability rules are tried in order until one gives a definite answer; `loop-interchange-profitabilities` changes the order.

## Diagram 4: Dependencies

```mermaid
flowchart LR
  P["LoopInterchange"] --> DI["DependenceInfo::depends"]
  P --> CC["CacheCost::getCacheCost"]
  P -.-> SE["ScalarEvolution"]
  P -.-> DT["DominatorTree, LoopInfo"]
  P --> RD["RecurrenceDescriptor"]
  P --> SB["SplitBlock"]
  P --> LCSSA["formLCSSARecursively"]
```

Legend: solid = direct call; dashed = analysis input.

The pass constructs its own `DependenceInfo` in `run` rather than asking the analysis manager. It preserves the standard loop analyses and calls `markLoopNestChanged`. See [dependence-analysis](../analysis/dependence-analysis.md), [loop-cache-analysis](../analysis/loop-cache-analysis.md), [delinearization](../analysis/delinearization.md) and [iv-descriptors](../analysis/iv-descriptors.md).

## Diagram 5: IR transformation

Command: `build/bin/opt -passes=loop-interchange -cache-line-size=64 -S i.ll -pass-remarks=loop-interchange`

Input (`@A` is `[100 x [100 x i32]]`; the inner index `j` is the *row*):

```llvm
for.i:
  %i = phi i64 [ 0, %entry ], [ %i.next, %for.i.latch ]
  br label %for.j
for.j:
  %j = phi i64 [ 0, %for.i ], [ %j.next, %for.j ]
  %p = getelementptr inbounds [100 x [100 x i32]], ptr @A, i64 0, i64 %j, i64 %i
  %v = load i32, ptr %p
  %add = add nsw i32 %v, 1
  store i32 %add, ptr %p
  %j.next = add nuw nsw i64 %j, 1
  %cj = icmp eq i64 %j.next, 100
  br i1 %cj, label %for.i.latch, label %for.j
```

Real output (preheaders trimmed):

```llvm
for.i:
  %i = phi i64 [ %i.next, %for.i.latch ], [ 0, %for.i.preheader ]
  br label %for.j.split1
for.j:                                   ; now the outer header
  %j = phi i64 [ %0, %for.j.split ], [ 0, %for.j.preheader ]
  br label %for.i.preheader
for.j.split1:                            ; body, now inside the i loop
  %p = getelementptr inbounds [100 x [100 x i32]], ptr @A, i64 0, i64 %j, i64 %i
  %v = load i32, ptr %p, align 4
  %add = add nsw i32 %v, 1
  store i32 %add, ptr %p, align 4
  %j.next = add nuw nsw i64 %j, 1
  %cj = icmp eq i64 %j.next, 100
  br label %for.i.latch
for.j.split:                             ; outer latch
  %0 = add nuw nsw i64 %j, 1
  %1 = icmp eq i64 %0, 100
  br i1 %1, label %exit, label %for.j
for.i.latch:
  %i.next = add nuw nsw i64 %i, 1
  %ci = icmp eq i64 %i.next, 100
  br i1 %ci, label %for.j.split, label %for.i
```

```mermaid
flowchart LR
  A["outer i, inner j<br/>stride 400 bytes"] --> B["outer j, inner i<br/>stride 4 bytes"]
```

The body instructions are unchanged; only branches, PHIs and block ownership move (`%j.next` and `%cj` are left dead for cleanup).

## Relevance to predictive commoning

Interchange runs before your likely insertion point and decides which dimension is innermost, so it affects which reuse is visible across iterations of the inner loop. The distance-vector reasoning here is the same you need to tell whether a load repeats an earlier iteration's value. Note that its cost model optimises stride, not load count.

## Key source locations

| Function | Location | Role |
|---|---|---|
| [`populateDependencyMatrix`](../../llvm/lib/Transforms/Scalar/LoopInterchange.cpp#L125) | Scalar | build direction rows |
| [`processLoop`](../../llvm/lib/Transforms/Scalar/LoopInterchange.cpp#L790) | Scalar | one pair |
| [`canInterchangeLoops`](../../llvm/lib/Transforms/Scalar/LoopInterchange.cpp#L1651) | Scalar | legality |
| [`tightlyNested`](../../llvm/lib/Transforms/Scalar/LoopInterchange.cpp#L933) | Scalar | perfect-nest check |
| [`isProfitable`](../../llvm/lib/Transforms/Scalar/LoopInterchange.cpp#L2022) | Scalar | rule list |
| [`transform`](../../llvm/lib/Transforms/Scalar/LoopInterchange.cpp#L2267) | Scalar | split latch and header |
| [`adjustLoopBranches`](../../llvm/lib/Transforms/Scalar/LoopInterchange.cpp#L2590) | Scalar | rewire the CFG |
| [`restructureLoops`](../../llvm/lib/Transforms/Scalar/LoopInterchange.cpp#L2146) | Scalar | update LoopInfo |
