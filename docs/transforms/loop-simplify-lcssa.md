# LoopSimplify and LCSSA (loop canonicalization)

Two passes give every loop a predictable shape. **LoopSimplify** ensures a *preheader* (single outside predecessor of the header), a single *latch* (one backedge), and *dedicated exits* (exit blocks reached only from inside the loop). **LCSSA** (loop-closed SSA) ensures every value defined in a loop and used outside goes through a PHI in an exit block. Loop passes assume both.

| Item | LoopSimplify | LCSSA |
|---|---|---|
| `opt -passes=` | `loop-simplify` | `lcssa` |
| Entry point | [`LoopSimplifyPass::run`](../../llvm/lib/Transforms/Utils/LoopSimplify.cpp#L845) | [`LCSSAPass::run`](../../llvm/lib/Transforms/Utils/LCSSA.cpp#L557) |
| Main file | [LoopSimplify.cpp](../../llvm/lib/Transforms/Utils/LoopSimplify.cpp) | [LCSSA.cpp](../../llvm/lib/Transforms/Utils/LCSSA.cpp) |
| Pass kind | function | function |
| In -O2/-O3 | run implicitly by every loop adaptor, which adds [`LoopSimplifyPass`](../../llvm/include/llvm/Transforms/Scalar/LoopPassManager.h#L402) and LCSSA | same |

## Diagram 1: High-level architecture

```mermaid
flowchart TD
  A["FunctionToLoopPassAdaptor<br/>LoopPassManager.h:390"] --> C["LoopCanonicalizationFPM<br/>LoopPassManager.h:402"]
  C --> S["LoopSimplifyPass::run<br/>LoopSimplify.cpp:845"]
  C --> L["LCSSAPass::run<br/>LCSSA.cpp:557"]
  S --> SL["simplifyLoop<br/>LoopSimplify.cpp:716"]
  SL --> ONE["simplifyOneLoop<br/>LoopSimplify.cpp:494"]
  L --> F["formLCSSAOnAllLoops<br/>LCSSA.cpp:477"]
  F --> FR["formLCSSARecursively<br/>LCSSA.cpp:469"]
  FR --> FI["formLCSSAImpl, via the recursive helper<br/>LCSSA.cpp:382"]
  FI --> W["formLCSSAForInstructionsImpl<br/>LCSSA.cpp:82"]
```

Solid = call (possibly through a small helper) or ownership verified in source.

Both passes also export utilities (`simplifyLoop`, `formLCSSA`, `formLCSSARecursively`, `InsertPreheaderForLoop`) that transforms call to repair shape after they edit a loop.

## Diagram 2: Execution flow

### 2a. The new pass manager adaptor

```mermaid
sequenceDiagram
  participant A as FunctionToLoopPassAdaptor::run
  participant F as LoopCanonicalizationFPM
  participant W as Worklist
  participant P as Loop pass
  A->>A: no loops, return early
  A->>F: run LoopSimplify then LCSSA
  A->>A: build LoopStandardAnalysisResults
  A->>W: appendLoopsToWorklist (inner loops come out first)
  loop until worklist empty
    A->>P: run on one loop
    P-->>A: PreservedAnalyses
    A->>A: invalidate loop analyses
  end
```

[`FunctionToLoopPassAdaptor::run`](../../llvm/lib/Transforms/Scalar/LoopPassManager.cpp#L193) canonicalizes **once per adaptor, after checking that the function has loops and before building the analyses handed to loop passes**, not once per loop pass. So passes in one `LoopPassManager` must keep loops simplified and in LCSSA themselves; assertion builds check LCSSA before each pass. If the pipeline asked for MemorySSA (`loop-mssa`), a pass that does not preserve it is a fatal error. In loop-nest mode only top-level loops enter the worklist.

### 2b. Inside simplifyOneLoop

```mermaid
flowchart TD
  A["delete edges from dead<br/>outside predecessors"] --> B["resolve br undef toward exit"]
  B --> C["InsertPreheaderForLoop<br/>LoopSimplify.cpp:116"]
  C --> D["formDedicatedExitBlocks<br/>LoopUtils.cpp:58"]
  D --> E{"single latch"}
  E -->|no, fewer than 8| F["separateNestedLoop<br/>LoopSimplify.cpp:213"]
  F -->|succeeded, reprocess| A
  E -->|no, otherwise| G["simplifyHeaderPHIs then<br/>insertUniqueBackedgeBlock<br/>LoopSimplify.cpp:353"]
  E -->|yes| H["simplifyHeaderPHIs<br/>LoopSimplify.cpp:473"]
  F -->|failed| G
  G --> H
  H --> I["merge redundant exiting blocks"]
```

Solid arrows are control flow.

`separateNestedLoop` is skipped on targets with divergent branches (GPUs) and gives up without a preheader or with convergent calls. The last step folds extra exiting blocks when all exits go to one block and the other instructions can be hoisted out.

## Diagram 3: Decision flow

```mermaid
flowchart TD
  A{"preheader needed, an outside pred<br/>ends in indirectbr"} -->|yes| X["cannot canonicalize"]
  A -->|no| B["insert preheader"]
  B --> R{"exit edge from indirectbr"}
  R -->|yes| Y["that exit stays shared"]
  R -->|no| Z["dedicated exit"]
  C["LCSSA: each loop"] --> N{"has exit blocks"}
  N -->|no| S
  N -->|yes| D{"block dominates an exit<br/>LCSSA.cpp:340"}
  D -->|no| S["skip: cannot be live out"]
  D -->|yes| E{"used outside the loop,<br/>not token type"}
  E -->|no| S
  E -->|yes| F["PHI in each dominated exit block"]
  F --> G["rewrite outside uses,<br/>SSAUpdater if several PHIs"]
```

Solid arrows are control flow.

Neither pass has a profitability test. LoopSimplify fails only when the CFG forbids it (mainly `indirectbr`). LCSSA skips blocks of subloops, which are handled first. Consumers must still check the shape (`getLoopPreheader() != nullptr`, `hasDedicatedExits()`, `isLoopSimplifyForm()`).

In the new PM, `LoopSimplifyPass` does **not** preserve LCSSA ([comment](../../llvm/lib/Transforms/Utils/LoopSimplify.cpp#L861)); LCSSA is simply run after it.

## Diagram 4: Dependencies

```mermaid
flowchart LR
  DT["DominatorTree, LoopInfo"] -.-> LS["LoopSimplify"]
  AC["AssumptionCache, TTI"] -.-> LS
  MS["MemorySSA, if cached"] -.-> LS
  DT -.-> LC["LCSSA"]
  SE["ScalarEvolution, if cached"] -.-> LC
  SE -.-> LS
  LS --> SB["SplitBlockPredecessors"]
  LC --> SU["SSAUpdater"]
```

Solid = direct call; dashed = analysis consumed.

LoopSimplify preserves DominatorTree, LoopInfo, SCEV, BranchProbability and MemorySSA if present; LCSSA only adds PHIs, so it preserves all CFG analyses, SCEV and MemorySSA. See [loop-info](../analysis/loop-info.md), [dominator-tree](../analysis/dominator-tree.md).

## Diagram 5: IR transformation

LoopSimplify: `build/bin/opt -passes='loop-simplify' -S simp.ll`. Input has two outside predecessors, two backedges and an exit shared with a non-loop block:

```llvm
entry:
  br i1 %g, label %loop, label %other
other:
  br i1 %g, label %loop, label %exit
loop:
  %i = phi i32 [ 0, %entry ], [ 1, %other ], [ %i.next, %a ], [ %i.next, %b ]
  ...
a:
  br label %loop
b:
  br label %loop
exit:
  %r = phi i32 [ 0, %other ], [ %i.next, %loop ]
```

Output (real, trimmed to changed blocks):

```llvm
loop.preheader:                        ; preds = %entry, %other
  %i.ph = phi i32 [ 1, %other ], [ 0, %entry ]
  br label %loop
loop:
  %i = phi i32 [ %i.ph, %loop.preheader ], [ %i.next, %loop.backedge ]
  ...
loop.backedge:                         ; preds = %a, %b
  br label %loop
exit.loopexit:                         ; preds = %loop
  br label %exit
exit:
  %r = phi i32 [ 0, %other ], [ %i.next, %exit.loopexit ]
```

LCSSA: `build/bin/opt -passes='lcssa' -S lcssa.ll`. Before, `%r = add i32 %v, 1` in the exit block uses a loop value directly. After (real):

```llvm
exit:                                             ; preds = %loop
  %v.lcssa = phi i32 [ %v, %loop ]
  %r = add i32 %v.lcssa, 1
```

```mermaid
flowchart LR
  A["many entries and backedges"] --> B["preheader, one latch, dedicated exits"]
  C["use of loop value outside"] --> D["use of lcssa PHI in exit block"]
```

The LCSSA PHI looks redundant but it gives transforms one place to patch when they change what a loop computes.

## Relevance to predictive commoning

- A function or loop pass running under the adaptor gets preheader and single latch for free: your header PHI is `[init, preheader], [carried, latch]`.
- Still test for them and bail; `indirectbr` loops stay non-canonical.
- After rewriting loads, any new loop value used outside needs an LCSSA PHI: call [`formLCSSA`](../../llvm/lib/Transforms/Utils/LCSSA.cpp#L447) or preserve it by construction (replacing a load's uses with a same-loop PHI usually keeps it).

## Key source locations

| Function | Location | Role |
|---|---|---|
| `FunctionToLoopPassAdaptor::run` | [`run`](../../llvm/lib/Transforms/Scalar/LoopPassManager.cpp#L193) | canonicalize, then visit loops |
| constructor | [`LoopSimplifyPass`](../../llvm/include/llvm/Transforms/Scalar/LoopPassManager.h#L402) | fills the canonicalization pipeline |
| `LoopSimplifyPass::run` | [`run`](../../llvm/lib/Transforms/Utils/LoopSimplify.cpp#L845) | entry |
| `simplifyLoop` | [`simplifyLoop`](../../llvm/lib/Transforms/Utils/LoopSimplify.cpp#L716) | one nest, inner first |
| `simplifyOneLoop` | [`simplifyOneLoop`](../../llvm/lib/Transforms/Utils/LoopSimplify.cpp#L494) | the steps of 2b |
| `InsertPreheaderForLoop` | [`InsertPreheaderForLoop`](../../llvm/lib/Transforms/Utils/LoopSimplify.cpp#L116) | create preheader |
| `formLCSSARecursively` | [`formLCSSARecursively`](../../llvm/lib/Transforms/Utils/LCSSA.cpp#L469) | nest, inner first |
| `formLCSSAForInstructions` | [`formLCSSAForInstructions`](../../llvm/lib/Transforms/Utils/LCSSA.cpp#L328) | repair chosen values |
