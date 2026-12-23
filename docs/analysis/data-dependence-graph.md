# Data Dependence Graph (DDG)

The DDG turns a loop into a graph: instructions are nodes, and edges say "this value is used there" or "these two may touch the same memory". Groups of instructions that depend on each other in a circle are collapsed into one node called a **pi-block**, leaving a graph without cycles. It is a thin layer over [dependence-analysis](dependence-analysis.md). **Load-to-load dependences do become `[memory]` edges**, but the edge carries neither kind nor distance, and its direction is not corrected.

| Item | Value |
|---|---|
| Analysis name | `ddg` ([`DDGAnalysis`](../../llvm/lib/Passes/PassRegistry.def#L786)); print with `print<ddg>`, or `dot-ddg` for a Graphviz file |
| Entry point | [`DDGAnalysis::run`](../../llvm/lib/Analysis/DDG.cpp#L304) |
| Main files | `llvm/lib/Analysis/DDG.cpp`, `llvm/lib/Analysis/DependenceGraphBuilder.cpp` and their headers |
| Kind | Loop analysis |
| In -O2/-O3 | Not in the default pipeline. A search of `llvm/lib` finds no transformation that uses it, only its printers |

Terms used below:

- **Def-use edge**: from the instruction producing a value to one consuming it.
- **SCC** (strongly connected component): a set of nodes where each can reach every other, that is, a cycle.
- **Ordinal**: an instruction's position in program order.

## Diagram 1: High-level architecture

```mermaid
flowchart TD
  AN["DDGAnalysis<br/>DDG.h:412"]
  G["DataDependenceGraph<br/>DDG.h:303"]
  B["DDGBuilder<br/>DDG.h:343"]
  AB["AbstractDependenceGraphBuilder<br/>DependenceGraphBuilder.h:32"]
  INFO["DependenceGraphInfo<br/>DDG.h:252"]
  DG["DirectedGraph<br/>DirectedGraph.h:161"]
  E["DDGEdge<br/>DDG.h:210"]
  S["SimpleDDGNode<br/>DDG.h:105"]
  P["PiBlockDDGNode<br/>DDG.h:167"]
  R["RootDDGNode<br/>DDG.h:90"]
  AN -->|"constructs"| G
  G -->|"constructor runs"| B
  B -.->|"derives from"| AB
  G -.->|"derives from"| DG
  G -.->|"derives from"| INFO
  B -->|"creates"| S
  B -->|"creates"| P
  B -->|"creates"| R
  B -->|"creates"| E
```

*Solid = creates or calls. Dashed = inheritance.*

- The *algorithm* lives in `AbstractDependenceGraphBuilder`; `DDGBuilder` only says how to create this graph's nodes and edges.
- Three node types matter: a simple node (one or more instructions), a pi-block (a whole cycle), and a single root that reaches everything so one walk visits the entire graph.
- `DependenceGraphInfo` keeps a **copy of `DependenceInfo`**, because edges do not store dependence details. They are recomputed when asked for.

## Diagram 2: Execution flow

```mermaid
flowchart TD
  RUN["DDGAnalysis::run<br/>DDG.cpp:304"] --> CTOR["DataDependenceGraph constructor<br/>DDG.cpp:189"]
  CTOR --> POP["populate<br/>DependenceGraphBuilder.h:60"]
  POP --> A["1 computeInstructionOrdinals<br/>DependenceGraphBuilder.cpp:42"]
  POP --> B["2 createFineGrainedNodes<br/>DependenceGraphBuilder.cpp:51"]
  POP --> C["3 createDefUseEdges<br/>DependenceGraphBuilder.cpp:228"]
  POP --> D["4 createMemoryDependencyEdges<br/>DependenceGraphBuilder.cpp:273"]
  POP --> E["5 simplify<br/>DependenceGraphBuilder.cpp:373"]
  POP --> F["6 createAndConnectRootNode<br/>DependenceGraphBuilder.cpp:64"]
  POP --> H["7 createPiBlocks<br/>DependenceGraphBuilder.cpp:91"]
  POP --> I["8 sortNodesTopologically<br/>DependenceGraphBuilder.cpp:477"]
  D --> DEP["DependenceInfo depends(ISrc, IDst)<br/>DependenceGraphBuilder.cpp:295"]
```

*Solid = direct call; the numbers give the order.*

The graph starts with one node per instruction. Edges are added, then simple chains such as "compute address, then load" are merged to reduce clutter. Finally cycles are folded into pi-blocks, and the nodes are sorted so that producers come before consumers. Step 4 compares every pair of memory instructions, so building the graph is quadratic in their number.

## Diagram 3: Decision flow

### 3a: What edge does a memory pair get?

```mermaid
flowchart TD
  A{"depends returns null?<br/>DependenceGraphBuilder.cpp:295"} -->|"yes"| N["no edge"]
  A -->|"no"| B{"isConfused?<br/>DependenceGraphBuilder.cpp:334"}
  B -->|"yes"| BOTH["createConfusedEdges:<br/>edges both ways<br/>DependenceGraphBuilder.cpp:305"]
  B -->|"no"| C{"isOrdered and not<br/>isLoopIndependent?<br/>DependenceGraphBuilder.cpp:336"}
  C -->|"no: input dependence,<br/>or same iteration"| F["createForwardEdge,<br/>direction never examined<br/>DependenceGraphBuilder.cpp:318"]
  C -->|"yes"| D{"First non-EQ direction<br/>getDirection<br/>DependenceGraphBuilder.cpp:339"}
  D -->|"LT"| F2["createForwardEdge"]
  D -->|"GT"| BK["createBackwardEdge<br/>DependenceGraphBuilder.cpp:326"]
  D -->|"anything else"| BOTH
```

*Solid = control flow.*

This is where loads are special. `isOrdered()` is false for read-read pairs, so they fall to the final `else` and get one edge from the textually first load to the second, **even when the distance is negative**. For anti, flow and output dependences the builder turns the edge around. The practical reason is sound: input dependences impose no order, so they should not create cycles. A *confused* pair of loads does get edges both ways, and therefore a pi-block.

### 3b: Merging and pi-blocks

```mermaid
flowchart TD
  A{"shouldSimplify?<br/>DDG.cpp:291"} -->|"yes"| B{"Node has one outgoing edge<br/>and isDefUse?<br/>DependenceGraphBuilder.cpp:393"}
  B -->|"yes"| C{"TargetInDegreeMap is 1,<br/>and areNodesMergeable?<br/>DependenceGraphBuilder.cpp:442"}
  C -->|"yes"| M["mergeNodes<br/>DDG.cpp:271"]
  B -->|"no"| K["keep separate"]
  C -->|"no"| K
  A -->|"no"| P
  M --> P{"shouldCreatePiBlocks?<br/>DDG.cpp:295"}
  K --> P
  P -->|"yes"| S{"More than one node, ListOfSCCs?<br/>DependenceGraphBuilder.cpp:114"}
  S -->|"yes"| PI["createPiBlock<br/>DependenceGraphBuilder.cpp:129"]
  S -->|"no"| Z["leave as is"]
  P -->|"no"| Z
```

*Solid = control flow. The root node is added between the two halves.*

Both steps are on by default (options [`ddg-simplify`](../../llvm/lib/Analysis/AnalysisOptions.td#L126) and [`ddg-pi-blocks`](../../llvm/lib/Analysis/AnalysisOptions.td#L124)). `areNodesMergeable` also requires both nodes to be in the same basic block. An input edge counts toward a node's incoming edges, so a load that is the target of one is not merged with its address computation (visible in Diagram 5).

## Diagram 4: Dependencies

```mermaid
flowchart LR
  AR["LoopStandardAnalysisResults:<br/>AA, SE, LI<br/>DDG.cpp:307"] -.-> DI["DependenceInfo<br/>DependenceAnalysis.h:308"]
  DI -.-> DDG["DataDependenceGraph<br/>DDG.h:303"]
  LI["LoopBlocksDFS<br/>DDG.cpp:197"] -.-> DDG
  SCC["scc_begin<br/>DependenceGraphBuilder.cpp:113"] -.-> DDG
  DDG -.-> PR["DDGAnalysisPrinterPass<br/>DDG.cpp:312"]
  DDG -.-> DOT["DDGDotPrinterPass<br/>DDGPrinter.cpp:27"]
```

*Dashed = uses the result of.*

- `DDGAnalysis` builds its own `DependenceInfo` from the standard loop analyses rather than requesting the cached one.
- It preserves all analyses, since it never edits IR. It has no `invalidate` method, so the default rule applies: it is dropped unless a pass explicitly preserves it.
- After a transformation the graph is stale, because nodes hold raw instruction pointers. Rebuild it rather than patching it.

## Diagram 5: IR in, analysis result out

Input is the `B[i] = A[i] + A[i+2]` loop listed in full in [dependence-analysis](dependence-analysis.md#one-loop):

```llvm
  %p0 = getelementptr inbounds i32, ptr %A, i64 %i
  %l0 = load i32, ptr %p0, align 4
  %i2 = add nuw nsw i64 %i, 2
  %p2 = getelementptr inbounds i32, ptr %A, i64 %i2
  %l2 = load i32, ptr %p2, align 4
  %s = add i32 %l0, %l2
  %q = getelementptr inbounds i32, ptr %B, i64 %i
  store i32 %s, ptr %q, align 4
```

`build/bin/opt -passes='print<ddg>' -disable-output pc.ll` (excerpt; addresses replaced by names):

```text
Node Address:N_l0:multi-instruction
 Instructions:
    %p0 = getelementptr inbounds i32, ptr %A, i64 %i
    %l0 = load i32, ptr %p0, align 4
 Edges:
  [def-use] to N_s
  [memory] to N_l2

Node Address:N_l2:single-instruction
 Instructions:
    %l2 = load i32, ptr %p2, align 4
 Edges:
  [def-use] to N_s
```

```mermaid
flowchart TD
  IV["pi-block: i, i.next"] -->|"def-use"| L0["p0, l0 = load A at i"]
  IV -->|"def-use"| P2["i2, p2"]
  P2 -->|"def-use"| L2["l2 = load A at i+2"]
  L0 -->|"memory: input dependence"| L2
  L0 -->|"def-use"| S["s"]
  L2 -->|"def-use"| S
  S -->|"def-use"| ST["store B at i"]
  IV -->|"def-use"| Q["q"]
  Q -->|"def-use"| ST
```

*Solid = edge printed by `print<ddg>`; the root and the exit-test node are left out.*

- The load-load reuse is visible as the `[memory]` edge. The output does not say "input", "2 iterations", or that `l2` is the load that runs first. By reuse order the arrow should point the other way.
- `%p0` and `%l0` were merged, `%p2` and `%l2` were not, because of that extra incoming edge.
- The loop counter and its increment form a pi-block, as in almost every loop.
- For `A[i+4] = A[i] + A[i+2]`, the store feeds later loads, so both loads, the add and the store fold into one pi-block: a real recurrence.

## Relevance to predictive commoning

- **You probably do not need the DDG.** Predictive commoning needs pairs of loads with a distance, and `DependenceInfo::depends()` gives exactly that without building a graph.
- If you do use it, the `[memory]` edge finds candidates, and [`getDependencies`](../../llvm/include/llvm/Analysis/DDG.h#L441) recomputes the `Dependence` objects, from which you can read `isInput()` and the distance. Query in edge direction and `normalize()` the result.
- **Never infer "which load comes first" from an input edge.** Only ordered dependences have corrected direction.
- **Do not equate a memory edge with a conflict.** Edges for harmless read-read pairs look identical to store edges.
- Pi-blocks are useful for one thing: a load inside a pi-block with a store is part of a recurrence, where store-to-load forwarding ([loop-load-elimination](../transforms/loop-load-elimination.md)) may be the better fit.

## Key source locations

| Function | Location | Role |
|---|---|---|
| `DDGAnalysis::run` | [`DDGAnalysis::run`](../../llvm/lib/Analysis/DDG.cpp#L304) | entry point |
| `populate` | [`populate`](../../llvm/include/llvm/Analysis/DependenceGraphBuilder.h#L60) | the eight build steps |
| `createMemoryDependencyEdges` | [`createMemoryDependencyEdges`](../../llvm/lib/Analysis/DependenceGraphBuilder.cpp#L273) | calls DA for each pair |
| ordered check | [`isOrdered`](../../llvm/lib/Analysis/DependenceGraphBuilder.cpp#L336) | why input edges are not reversed |
| `createPiBlocks` | [`createPiBlocks`](../../llvm/lib/Analysis/DependenceGraphBuilder.cpp#L91) | folds cycles |
| `simplify` | [`simplify`](../../llvm/lib/Analysis/DependenceGraphBuilder.cpp#L373) | merges def-use chains |
| `EdgeKind` | [`EdgeKind`](../../llvm/include/llvm/Analysis/DDG.h#L213) | def-use, memory, rooted; no input kind |
| `getDependencies` | [`getDependencies`](../../llvm/include/llvm/Analysis/DDG.h#L441) | recomputes details for two nodes |
| `getPiBlock` | [`getPiBlock`](../../llvm/lib/Analysis/DDG.cpp#L235) | pi-block containing a node |
