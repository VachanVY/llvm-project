# Dominator tree, post-dominator tree, dominance frontier, DomTreeUpdater

Block A **dominates** B if every path from the function entry to B passes through A. A **post-dominates** B if every path from B to an exit passes through A. The trees answer these questions quickly, which is how passes prove that a value or a load is available where they want to use it. They never change IR.

| Item | Value |
|---|---|
| `opt -passes=` names | `print<domtree>`, `print<postdomtree>`, `print<domfrontier>` |
| Entry points | [`DominatorTreeAnalysis::run`](../../llvm/lib/IR/Dominators.cpp#L336), [`PostDominatorTreeAnalysis::run`](../../llvm/lib/Analysis/PostDominators.cpp#L96), [`DominanceFrontierAnalysis::run`](../../llvm/lib/Analysis/DominanceFrontier.cpp#L38) |
| Main files | `llvm/include/llvm/Support/GenericDomTree.h`, `GenericDomTreeConstruction.h`, `llvm/lib/IR/Dominators.cpp`, `llvm/lib/Analysis/DomTreeUpdater.cpp` |
| Kind | function analyses; DomTreeUpdater is a utility |
| In -O2/-O3 | computed on demand by many passes |

## Diagram 1: High-level architecture

```mermaid
flowchart TD
  B["DominatorTreeBase<br/>GenericDomTree.h:263"]
  DT["DominatorTree<br/>Dominators.h:122"] -.->|"derives"| B
  PDT["PostDominatorTree<br/>PostDominators.h:29"] -.->|"derives"| B
  B --> N["DomTreeNodeBase<br/>GenericDomTree.h:57"]
  B -->|"build and update"| S["SemiNCAInfo<br/>GenericDomTreeConstruction.h:54"]
  DF["DominanceFrontier"] -.->|"computed from"| DT
  U["DomTreeUpdater<br/>DomTreeUpdater.h:32"] -->|"applyUpdates"| DT
  U -->|"applyUpdates"| PDT
```

*Solid: direct use in code. Dashed: inheritance or data dependency.*

One generic tree template serves both directions. The post-dominator version runs on the reversed CFG and hangs all exits under a virtual root (a null block), so functions with several exits still form one tree.

## Diagram 2: Execution flow

```mermaid
sequenceDiagram
  participant A as DominatorTreeAnalysis
  participant T as DominatorTreeBase
  participant S as SemiNCAInfo
  A->>T: recalculate(F)
  T->>S: Calculate, then CalculateFromScratch
  S->>S: FindRoots
  S->>S: doFullDFSWalk (runDFS)
  S->>S: runSemiNCA (immediate dominators)
  S->>T: attachNewSubtree
  Note over T,S: later CFG edits
  T->>S: ApplyUpdates(insert and delete edges)
  alt many updates
    S->>S: CalculateFromScratch
  else few
    S->>S: InsertEdge or DeleteEdge one at a time
  end
```

Construction uses the Semi-NCA algorithm ([`runSemiNCA`](../../llvm/include/llvm/Support/GenericDomTreeConstruction.h#L270)). For batches, [`ApplyUpdates`](../../llvm/include/llvm/Support/GenericDomTreeConstruction.h#L1137) gives up on incremental updating and rebuilds when the number of updates exceeds the tree size (trees up to 100 nodes) or a fortieth of it (bigger trees).

## Diagram 3: Decision flow

How [`dominates`](../../llvm/include/llvm/Support/GenericDomTree.h#L462) answers for two tree nodes, then for instructions.

```mermaid
flowchart TD
  A{"same node, or B unreachable?"} -->|yes| T["true"]
  A -->|no| C{"A unreachable?"}
  C -->|yes| F["false"]
  C -->|no| D{"direct parent, child, or level test decides?"}
  D -->|yes| R["answer immediately"]
  D -->|no| E{"DFS numbers valid?"}
  E -->|yes| G["interval containment test"]
  E -->|no| H{"more than 32 slow queries?"}
  H -->|yes| I["updateDFSNumbers, then interval test<br/>GenericDomTree.h:757"]
  H -->|no| J["walk up the tree"]
```

*Solid arrows are control flow.*

For instructions, [`DominatorTree::dominates`](../../llvm/lib/IR/Dominators.cpp#L134) adds rules: an instruction does not dominate uses in its own block through the block-level overload, and an `invoke` result is usable only along the normal edge.

## Diagram 4: Dependencies

```mermaid
flowchart LR
  CFG["CFG of the function"] -.-> DT["DominatorTree"]
  CFG -.-> PDT["PostDominatorTree"]
  DT -.-> DF["DominanceFrontier"]
  DT -.-> LI["LoopInfo (irreducible CFG only)"]
  DT -.-> SE["ScalarEvolution, MemorySSA"]
  IDF["IDFCalculatorBase"] -.->|"uses tree"| M2R["mem2reg, SSAUpdaterBulk, MemorySSA"]
  DT -.-> IDF
```

*All dashed: data dependencies.*

[`DominatorTree::invalidate`](../../llvm/lib/IR/Dominators.cpp#L71) keeps the tree if it or the CFG analyses are preserved. A search of `llvm/lib/Transforms` found no user of `DominanceFrontierAnalysis`: SSA construction uses the on-demand [`IDFCalculatorBase`](../../llvm/include/llvm/Support/GenericIteratedDominanceFrontier.h#L58) instead (for example [`ForwardIDFCalculator`](../../llvm/lib/Transforms/Utils/PromoteMemoryToRegister.cpp#L907)).

[`DomTreeUpdater`](../../llvm/include/llvm/Analysis/DomTreeUpdater.h#L32) wraps both trees. In the `Eager` [`UpdateStrategy`](../../llvm/include/llvm/Analysis/GenericDomTreeUpdater.h#L31) updates apply at once; in `Lazy` they queue until a flush, and [`deleteBB`](../../llvm/lib/Analysis/DomTreeUpdater.cpp#L63) defers the deletion too.

## Diagram 5: IR in, analysis result out

Input: the two-level nest from [loop-info](loop-info.md) (`entry` either skips to `exit` or enters `outer.header` -> `inner` -> `outer.latch`).

```llvm
entry:        br i1 %guard, label %outer.header, label %exit
outer.header: br label %inner
inner:        br i1 %c, label %inner, label %outer.latch
outer.latch:  br i1 %oc, label %outer.header, label %exit
exit:         ret void
```

(Condensed to terminators.) `build/bin/opt -disable-output -passes='print<domtree>,print<postdomtree>,print<domfrontier>' nest.ll` (DFS-number columns trimmed):

```
DominatorTree for function: nest
  [1] %entry
    [2] %outer.header
      [3] %inner
        [4] %outer.latch
    [2] %exit
PostDominatorTree for function: nest
  [1]  <<exit node>>
    [2] %exit
      [3] %entry
      [3] %outer.latch
        [4] %inner
          [5] %outer.header
DominanceFrontier for function: nest
  DomFrontier for BB %entry is:
  DomFrontier for BB %outer.latch is:	 %outer.header %exit
  DomFrontier for BB %outer.header is:	 %outer.header %exit
  DomFrontier for BB %inner is:	 %inner %outer.header %exit
  DomFrontier for BB %exit is:
```

```mermaid
flowchart TD
  E["entry"] --> H["outer.header"]
  E --> X["exit"]
  H --> I["inner"]
  I --> L["outer.latch"]
```

The tree shows that `inner` dominates `outer.latch`. `exit` is a child of `entry`, not of `outer.latch`, because the guard can skip the loop. A block's frontier is where its dominance stops, which is where SSA needs PHIs.

## Relevance to predictive commoning

- A load is safe to reuse across iterations only if it runs every iteration: check `DT.dominates(LoadBB, Latch)`, and see [must-execute](must-execute.md) for side exits.
- A store that may alias must be ordered relative to the loads; dominance within the loop body gives that order for straight-line bodies.
- Adding header PHIs and preheader loads does not change the CFG, so declare `CFGAnalyses` preserved.
- If you unroll or split blocks, update through `DomTreeUpdater`. The frontier analysis is irrelevant here.

## Key source locations

| Function | Location | Role |
|---|---|---|
| `DominatorTree::dominates` | [`dominates`](../../llvm/lib/IR/Dominators.cpp#L134) | instruction-level query |
| `findNearestCommonDominator` | [`findNearestCommonDominator`](../../llvm/lib/IR/Dominators.cpp#L309) | common insertion point |
| `CalculateFromScratch` | [`CalculateFromScratch`](../../llvm/include/llvm/Support/GenericDomTreeConstruction.h#L554) | full build |
| `InsertEdge` / `DeleteEdge` | [`InsertEdge`](../../llvm/include/llvm/Support/GenericDomTreeConstruction.h#L638), [`DeleteEdge`](../../llvm/include/llvm/Support/GenericDomTreeConstruction.h#L909) | incremental update |
| `PostDominatorTree::dominates` | [`dominates`](../../llvm/lib/Analysis/PostDominators.cpp#L52) | instruction-level post-dominance |
| `DominanceFrontierBase::analyze` | [`analyze`](../../llvm/include/llvm/Analysis/DominanceFrontierImpl.h#L77) | frontier computation |
| `GenericDomTreeUpdater::applyUpdates` | [`applyUpdates`](../../llvm/include/llvm/Analysis/GenericDomTreeUpdaterImpl.h#L59) | queue or apply edge changes |
