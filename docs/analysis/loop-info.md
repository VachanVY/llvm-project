# LoopInfo (loop analysis)

LoopInfo finds the *natural loops* of a function and arranges them as a tree (the loop forest). A natural loop has one entry block (the **header**) and at least one **backedge** (a jump back to the header). It never changes IR. Almost every loop pass, including a future predictive commoning pass, starts here.

| Item | Value |
|---|---|
| `opt -passes=` name | `print<loops>` (printer); analysis name `loops` |
| Entry point | [`LoopAnalysis::run`](../../llvm/lib/Analysis/LoopInfo.cpp#L1023) |
| Main files | `llvm/include/llvm/Support/GenericLoopInfo.h`, `GenericLoopInfoImpl.h`, `llvm/lib/Analysis/LoopInfo.cpp` |
| Kind | function analysis |
| In -O2/-O3 | computed on demand; loop pass adaptors request it ([`LoopAnalysis`](../../llvm/lib/Transforms/Scalar/LoopPassManager.cpp#L215)) |

## Diagram 1: High-level architecture

```mermaid
flowchart TD
  A["LoopAnalysis<br/>LoopInfo.h:598"] -->|"run builds"| B["LoopInfo<br/>LoopInfo.h:437"]
  B -.->|"derives from"| C["LoopInfoBase<br/>GenericLoopInfo.h:511"]
  C -->|"owns tree of"| D["Loop<br/>LoopInfo.h:40"]
  D -.->|"derives from"| E["LoopBase<br/>GenericLoopInfo.h:59"]
  C --> F["BBMap, block number to innermost loop<br/>getLoopFor GenericLoopInfo.h:696"]
  E --> G["CFG queries: header, preheader, latch, exits"]
  D --> H["IR queries: isLoopInvariant, IV, LCSSA<br/>LoopInfo.cpp:64"]
```

*Solid: verified containment or call. Dashed: inheritance.*

The split into "Base" templates and concrete classes exists so the same algorithm serves IR and machine code. `Loop` adds IR-specific questions such as "is this value the same on every iteration?" ([`isLoopInvariant`](../../llvm/lib/Analysis/LoopInfo.cpp#L64) simply checks that the defining instruction is outside the loop).

## Diagram 2: Execution flow

```mermaid
sequenceDiagram
  participant PM as Pass manager
  participant LA as LoopAnalysis
  participant LI as LoopInfoBase
  participant DT as DominatorTree
  PM->>LA: run(F)  LoopInfo.cpp:1023
  LA->>LI: analyze(F, GetDomTree)  GenericLoopInfoImpl.h:469
  LI->>LI: analyzeImpl, iterative DFS  GenericLoopInfoImpl.h:500
  LI->>LI: tagLoopHeader on retreating edges
  alt some loop is re-entered (irreducible)
    LI->>DT: GetDomTree()  (only now)
    LI->>LI: shrink to natural loop of the backedges
  end
  LI->>LI: allocateLoop per header, fill BBMap
  LI->>LI: lay out blocks, header first
  LA-->>PM: LoopInfo
```

One depth-first walk of the CFG (control-flow graph) tags every block with its innermost enclosing header; the algorithm is from Wei et al. (cited in the source comment). Unlike older descriptions of LoopInfo, the [dominator tree](dominator-tree.md) is **lazy**: [`analyzeImpl`](../../llvm/include/llvm/Support/GenericLoopInfoImpl.h#L500) asks for it only when the CFG has a cycle with more than one entry.

## Diagram 3: Decision flow

When does a cycle become a `Loop`, and which shape queries succeed?

```mermaid
flowchart TD
  A["DFS finds edge to a block on the current path"] --> B["that block is a candidate header"]
  B --> C{"cycle re-entered from elsewhere?"}
  C -->|no| D["natural loop"]
  C -->|yes| E{"header dominates some predecessor?"}
  E -->|no| F["no Loop for this cycle"]
  E -->|yes| G["keep only blocks reaching those latches"]
  D --> H{"getLoopPreheader: one outside predecessor, legal to<br/>hoist into, with one successor? GenericLoopInfoImpl.h:211"}
  G --> H
  H -->|no| I["returns nullptr"]
  H -->|yes| J{"getLoopLatch: exactly one in-loop<br/>predecessor of header? GenericLoopInfoImpl.h:257"}
  J -->|no| I
  J -->|yes| K{"hasDedicatedExits? GenericLoopInfoImpl.h:113"}
  K -->|yes| L["isLoopSimplifyForm true<br/>LoopInfo.cpp:504"]
  K -->|no| I
```

*Solid arrows are control flow. The last part is a query chain, not construction.*

LoopInfo reports loops in any shape. The "simplify form" (preheader, single latch, exits reached only from inside) is something a pass must check or obtain from [loop-simplify](../transforms/loop-simplify-lcssa.md). [`getLoopPreheader`](../../llvm/include/llvm/Support/GenericLoopInfoImpl.h#L211) also requires that hoisting into that block is legal.

## Diagram 4: Dependencies

```mermaid
flowchart LR
  DT["DominatorTreeAnalysis"] -.->|"only for irreducible CFG"| LA["LoopAnalysis"]
  LA -.-> SE["ScalarEvolution"]
  LA -.-> LP["Loop pass manager"]
  LA -.-> LCSSA["LoopSimplify and LCSSA"]
  CFG["CFGAnalyses preserved"] -.->|"keeps LoopInfo valid"| LA
  UPD["passes that edit the CFG"] -.->|"addBasicBlockToLoop, erase"| LA
```

*All dashed: conceptual dependencies.*

[`LoopInfo::invalidate`](../../llvm/lib/Analysis/LoopInfo.cpp#L932) keeps the result if `LoopAnalysis`, all function analyses, or the CFG analyses are preserved. A pass that only adds PHIs and loads inside existing blocks preserves the CFG. A pass that creates blocks must update LoopInfo ([`addBasicBlockToLoop`](../../llvm/include/llvm/Support/GenericLoopInfoImpl.h#L283)) or call [`recompute`](../../llvm/include/llvm/Support/GenericLoopInfoImpl.h#L476); [`LoopInfo::erase`](../../llvm/lib/Analysis/LoopInfo.cpp#L941) removes a loop and reparents its blocks.

## Diagram 5: IR in, analysis result out

Input (`scratchpad/ir/an/nest.ll`, body trimmed):

```llvm
entry:
  %guard = icmp sgt i64 %n, 0
  br i1 %guard, label %outer.header, label %exit
outer.header:
  %j = phi i64 [ 0, %entry ], [ %j.next, %outer.latch ]
  br label %inner
inner:
  %i = phi i64 [ 0, %outer.header ], [ %i.next, %inner ]
  ; ... loads of B[i], B[i+1], store to A[i]
  br i1 %c, label %inner, label %outer.latch
outer.latch:
  ; ...
  br i1 %oc, label %outer.header, label %exit
```

`build/bin/opt -disable-output -passes='print<loops>' nest.ll`

```
Loop info for function 'nest':
Loop at depth 1 containing: %outer.header<header>,%inner,%outer.latch<latch><exiting>
    Loop at depth 2 containing: %inner<header><latch><exiting>
```

```mermaid
flowchart TD
  F["function nest"] --> O["outer loop, header outer.header<br/>depth 1"]
  O --> I["inner loop, header inner<br/>depth 2"]
```

`<latch>` marks the block with the backedge and `<exiting>` a block that can leave the loop. The outer loop's block list includes the inner loop's blocks. Here `entry` branches to two places, so the outer loop has **no preheader** until loop-simplify runs.

## Relevance to predictive commoning

- Iterate innermost loops (`isInnermost`) using [`getLoopsInPreorder`](../../llvm/include/llvm/Support/GenericLoopInfo.h#L603) or run as a loop pass.
- Require `isLoopSimplifyForm`: the preheader takes the initial loads and the single latch supplies each PHI's backedge value.
- [`Loop::getInductionVariable`](../../llvm/lib/Analysis/LoopInfo.cpp#L312) needs [ScalarEvolution](scalar-evolution.md); for address strides use SCEV AddRecs directly.
- If you unroll or add a prologue, keep LoopInfo and the dominator tree up to date.

## Key source locations

| Function | Location | Role |
|---|---|---|
| `LoopAnalysis::run` | [`run`](../../llvm/lib/Analysis/LoopInfo.cpp#L1023) | build LoopInfo |
| `analyzeImpl` | [`analyzeImpl`](../../llvm/include/llvm/Support/GenericLoopInfoImpl.h#L500) | discovery algorithm |
| `getLoopPreheader` | [`getLoopPreheader`](../../llvm/include/llvm/Support/GenericLoopInfoImpl.h#L211) | preheader or null |
| `getLoopPredecessor` | [`getLoopPredecessor`](../../llvm/include/llvm/Support/GenericLoopInfoImpl.h#L236) | unique outside predecessor |
| `getLoopLatch` | [`getLoopLatch`](../../llvm/include/llvm/Support/GenericLoopInfoImpl.h#L257) | unique latch or null |
| `hasDedicatedExits` | [`hasDedicatedExits`](../../llvm/include/llvm/Support/GenericLoopInfoImpl.h#L113) | exits only from inside |
| `makeLoopInvariant` | [`makeLoopInvariant`](../../llvm/lib/Analysis/LoopInfo.cpp#L82) | hoist pure, non-load instructions |
| `isLCSSAForm` | [`isLCSSAForm`](../../llvm/lib/Analysis/LoopInfo.cpp#L487) | loop-closed SSA check |
| `recompute` | [`recompute`](../../llvm/include/llvm/Support/GenericLoopInfoImpl.h#L476) | rebuild, reusing Loop objects |
