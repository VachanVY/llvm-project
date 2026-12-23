# Lazy Value Info (LVI)

Answers "what can this integer (or pointer) be *here*?" using the branches and assumes that lead to a point. It returns a constant, a range, or "not this constant". It computes only what is asked and caches it. It never changes IR itself.

| Item | Value |
|---|---|
| `opt -passes=` name | `print<lazy-value-info>`; analysis `lazy-value-info` |
| Entry point | [`LazyValueAnalysis::run`](../../llvm/lib/Analysis/LazyValueInfo.cpp#L2033), then queries such as [`getConstantRange`](../../llvm/lib/Analysis/LazyValueInfo.cpp#L2092) |
| Main files | `llvm/lib/Analysis/LazyValueInfo.cpp`, `llvm/include/llvm/Analysis/LazyValueInfo.h` |
| Kind | function analysis, on demand |
| In -O2/-O3 | used by [`JumpThreadingPass`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L543) and [`CorrelatedValuePropagationPass`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L544) ([scalar-cleanup-passes](../transforms/scalar-cleanup-passes.md)) |

## Diagram 1: High-level architecture

```mermaid
flowchart TD
  F["LazyValueInfo facade<br/>LazyValueInfo.h:32"] -->|"getOrCreateImpl"| I["LazyValueInfoImpl<br/>LazyValueInfo.cpp:376"]
  I --> C["LazyValueInfoCache per block<br/>LazyValueInfo.cpp:116"]
  I --> W["BlockValueStack work list"]
  I --> L["ValueLatticeElement"]
  I --> S["solveBlockValue<br/>LazyValueInfo.cpp:630"]
  I --> E["getEdgeValue<br/>LazyValueInfo.cpp:1810"]
```

*Solid: verified containment or calls.*

A *lattice value* is a summary that only gets less precise as paths merge: unknown, a constant or range, then "overdefined" (nothing known).

## Diagram 2: Execution flow

```mermaid
sequenceDiagram
  participant P as Client pass
  participant L as LazyValueInfo
  participant I as Impl
  P->>L: getConstantRange(V, CtxI)
  L->>I: getValueInBlock
  I->>I: getBlockValue, miss pushes work
  I->>I: solve
  loop until stack empty
    I->>I: solveBlockValue
    I->>I: non-local: getEdgeValue for each predecessor
    I->>I: insert result in cache
  end
  I-->>P: range or constant
```

The solver is an explicit stack instead of recursion: if a predecessor's value is not cached, it is pushed and the current item is retried later ([`solve`](../../llvm/lib/Analysis/LazyValueInfo.cpp#L531)).

## Diagram 3: Decision flow

```mermaid
flowchart TD
  A{"value is a constant?"} -->|yes| K["that constant"]
  A -->|no| B{"cached for this block?"}
  B -->|yes| R["use cache, refine by assumes and guards"]
  B -->|no| C{"already on the stack, a cycle?"}
  C -->|yes| O["overdefined"]
  C -->|no| D{"defined in this block?"}
  D -->|no| E["merge values on all incoming edges<br/>edge value uses the branch condition"]
  D -->|yes| F["PHI, select, nonnull pointer, integer op rules,<br/>else range metadata or overdefined"]
  E --> G{"more than 500 work items?"}
  F --> G
  G -->|yes| O
  G -->|no| R
```

*Solid arrows are control flow.*

The throttle is [`MaxProcessedPerValue`](../../llvm/lib/Analysis/LazyValueInfo.cpp#L54). Cycles give "overdefined", so LVI learns little from a loop-carried PHI; for induction variables use [scalar-evolution](scalar-evolution.md) instead.

## Diagram 4: Dependencies

```mermaid
flowchart LR
  AC["AssumptionCache"] -.-> LVI["LazyValueInfo"]
  DT["DominatorTree"] -.->|"printer only"| LVI
  CR["ConstantRange, ValueLattice"] -.-> LVI
  LVI -.-> CVP["CorrelatedValuePropagation"]
  LVI -.-> JT["JumpThreading"]
  LVI -.-> LS["LowerSwitch"]
```

*All dashed: data or client dependencies.*

[`invalidate`](../../llvm/lib/Analysis/LazyValueInfo.cpp#L2020) keeps the result only if `LazyValueAnalysis` (or all function analyses) is preserved; preserving the CFG is not enough. Passes that edit the IR use [`forgetValue`](../../llvm/lib/Analysis/LazyValueInfo.cpp#L2320), [`eraseBlock`](../../llvm/lib/Analysis/LazyValueInfo.cpp#L2325) and [`threadEdge`](../../llvm/lib/Analysis/LazyValueInfo.cpp#L2314).

## Diagram 5: IR in, analysis result out

`scratchpad/ir/an/lvi.ll`:

```llvm
define i1 @lvi(i32 %x) {
entry:
  %c = icmp ult i32 %x, 10
  br i1 %c, label %small, label %exit
small:
  %y = add i32 %x, 5
  %r = icmp ult i32 %y, 100
  ret i1 %r
exit:
  ret i1 false
}
```

`build/bin/opt -disable-output -passes='correlated-propagation' -debug-only=lazy-value-info lvi.ll` (excerpt; assertions build). `print<lazy-value-info>` printed only its header line in my runs, so the solver trace is shown instead:

```
POP i32 %x in entry = overdefined
POP i32 %x in small = constantrange<0, 10>
POP   %y = add nuw nsw i32 %x, 5 in small = constantrange<5, 15>
```

With `-S -passes='correlated-propagation'` the client rewrites (function body):

```llvm
small:                                            ; preds = %entry
  %y = add nuw nsw i32 %x, 5
  ret i1 true
```

```mermaid
flowchart LR
  A["x in 0 to 9 on the true edge"] --> B["y in 5 to 14"]
  B --> C["add gains nuw nsw"]
  B --> D["icmp y ult 100 becomes true"]
```

The range comes from the branch in `entry`; in `entry` itself `%x` is unknown.

## Relevance to predictive commoning

Barely relevant. Predictive commoning needs exact distances between addresses, which SCEV provides. LVI cannot prove that two loads hit the same element. At most, a later cleanup pass uses it to simplify your generated code.

## Key source locations

| Function | Location | Role |
|---|---|---|
| `getConstantRange` | [`getConstantRange`](../../llvm/lib/Analysis/LazyValueInfo.cpp#L2092) | range at an instruction |
| `getConstantOnEdge` | [`getConstantOnEdge`](../../llvm/lib/Analysis/LazyValueInfo.cpp#L2108) | constant on a CFG edge |
| `getPredicateAt` | [`getPredicateAt`](../../llvm/lib/Analysis/LazyValueInfo.cpp#L2178) | is a compare known |
| `solveBlockValueNonLocal` | [`solveBlockValueNonLocal`](../../llvm/lib/Analysis/LazyValueInfo.cpp#L742) | merge over predecessors |
| `solveBlockValuePHINode` | [`solveBlockValuePHINode`](../../llvm/lib/Analysis/LazyValueInfo.cpp#L797) | merge PHI inputs |
| `getEdgeValueLocal` | [`getEdgeValueLocal`](../../llvm/lib/Analysis/LazyValueInfo.cpp#L1656) | facts from one branch |
