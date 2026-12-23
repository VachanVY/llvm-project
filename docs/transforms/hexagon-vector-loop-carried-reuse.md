# Hexagon Vector Loop Carried Reuse (VLCR)

`hexagon-vlcr` avoids recomputing a **vector expression** that an earlier iteration already computed. Its own registration text calls it "Hexagon-specific predictive commoning for HVX vectors" (HVX is Hexagon's vector unit).
It does not analyze memory and **does not remove loads**. It assumes another pass has already turned `a[i]` / `a[i+1]` into a loop PHI (an SSA node that carries a value from the previous iteration), and then reuses the *computations* built on that PHI.
Its PHI-chain construction for distances above one is the most useful part for a predictive commoning author.

| Property | Value |
|---|---|
| `opt` name | `hexagon-vlcr` (loop pass, needs a Hexagon triple) |
| Entry point | [`HexagonVectorLoopCarriedReusePass::run`](../../llvm/lib/Target/Hexagon/HexagonVectorLoopCarriedReuse.cpp#L218) |
| Main files | [HexagonVectorLoopCarriedReuse.cpp](../../llvm/lib/Target/Hexagon/HexagonVectorLoopCarriedReuse.cpp), [HexagonVectorLoopCarriedReuse.h](../../llvm/lib/Target/Hexagon/HexagonVectorLoopCarriedReuse.h) (long design comment) |
| Pass kind | Loop pass; a legacy pass manager wrapper also exists |
| Default -O2/-O3 | Only for Hexagon, at any level except O0: [`registerLoopOptimizerEndEPCallback`](../../llvm/lib/Target/Hexagon/HexagonTargetMachine.cpp#L187), invoked at the [end of the second loop pipeline](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L639). Not in other targets' pipelines |

## Diagram 1: High-level architecture

```mermaid
flowchart TD
  NEW["HexagonVectorLoopCarriedReusePass::run<br/>HexagonVectorLoopCarriedReuse.cpp:218"] --> RUN["HexagonVectorLoopCarriedReuse::run<br/>HexagonVectorLoopCarriedReuse.cpp:239"]
  OLD["runOnLoop, legacy wrapper<br/>HexagonVectorLoopCarriedReuse.cpp:230"] --> RUN
  RUN --> DO["doVLCR<br/>HexagonVectorLoopCarriedReuse.cpp:591"]
  DO --> F1["findLoopCarriedDeps<br/>HexagonVectorLoopCarriedReuse.cpp:671"]
  DO --> F2["findValueToReuse<br/>HexagonVectorLoopCarriedReuse.cpp:387"]
  DO --> F3["reuseValue<br/>HexagonVectorLoopCarriedReuse.cpp:532"]
  DC["DepChain<br/>HexagonVectorLoopCarriedReuse.cpp:65"]
  RV["ReuseValue<br/>HexagonVectorLoopCarriedReuse.cpp:127"]
  F1 -.->|"creates"| DC
  DC -.->|"searched by"| F2
  F2 -.->|"fills"| RV
  RV -.->|"consumed by"| F3
```

Solid = direct call. Dashed = data passed through a member variable.

A `DepChain` records how a value moves between iterations. For `X2 = phi [.., X1]` the chain is `X2 -> X1`, meaning "X2 is the X1 of one iteration ago". If `Y2 = phi [.., X2]`, the chain `Y2 -> X2 -> X1` means "two iterations ago". The distance is the number of PHIs in the chain.
A `ReuseValue` is one discovered opportunity: the instruction to replace, the equivalent instruction that feeds the backedge, and the chain for each operand.

## Diagram 2: Execution flow

```mermaid
sequenceDiagram
  participant R as run (HexagonVectorLoopCarriedReuse.cpp:239)
  participant D as doVLCR (HexagonVectorLoopCarriedReuse.cpp:591)
  participant C as findLoopCarriedDeps (HexagonVectorLoopCarriedReuse.cpp:671)
  participant F as findValueToReuse (HexagonVectorLoopCarriedReuse.cpp:387)
  participant V as reuseValue (HexagonVectorLoopCarriedReuse.cpp:532)
  R->>D: loop shape accepted
  loop until no candidate is found
    D->>C: walk header PHIs of vector type
    C->>C: findDepChainFromPHI, recursive (HexagonVectorLoopCarriedReuse.cpp:625)
    D->>F: pair a PHI user with a user of the backedge value
    F->>F: isEquivalentOperation (HexagonVectorLoopCarriedReuse.cpp:434)
    F->>F: getDepChainBtwn per operand (HexagonVectorLoopCarriedReuse.cpp:499)
    opt ReuseCandidate.isDefined
      D->>V: clone to preheader, CreatePHI, replaceAllUsesWith
    end
  end
```

The outer loop matters. Each round replaces **one** instruction and creates a new PHI for it. That PHI is itself a dependence chain, so an expression *using* the replaced instruction can match in the next round.
In this way, a tree such as `max(max(a,b),c)` is reused from the leaves up without any tree matching. Everything is recomputed from scratch each round, which is simple but only suitable for small loops.

## Diagram 3: Decision flow

### 3a: Loop and dependence chains

```mermaid
flowchart TD
  A{"getLoopPreheader?<br/>HexagonVectorLoopCarriedReuse.cpp:240"} -->|"no"| X["leave loop unchanged"]
  A -->|"yes"| B{"getSubLoops empty?<br/>HexagonVectorLoopCarriedReuse.cpp:251"}
  B -->|"no"| X
  B -->|"yes"| C{"getNumBlocks is 1?<br/>HexagonVectorLoopCarriedReuse.cpp:262"}
  C -->|"no"| X
  C -->|"yes"| D{"PHI has VectorType?<br/>HexagonVectorLoopCarriedReuse.cpp:675"}
  D -->|"no"| Y["ignore this PHI"]
  D -->|"yes"| E{"preheader value PreHdrVal<br/>is an Instruction?<br/>HexagonVectorLoopCarriedReuse.cpp:652"}
  E -->|"no"| Y
  E -->|"yes"| F{"backedge value is another PHI?<br/>findDepChainFromPHI<br/>HexagonVectorLoopCarriedReuse.cpp:657"}
  F -->|"yes, chain grows by one"| E
  F -->|"no"| G["Dependences.insert<br/>HexagonVectorLoopCarriedReuse.cpp:681"]
```

### 3b: Matching a value to reuse

```mermaid
flowchart TD
  A{"iterations above<br/>HexagonVLCRIterationLim?<br/>HexagonVectorLoopCarriedReuse.cpp:390"} -->|"yes"| Y["skip chain"]
  A -->|"no"| B{"PHI user in loop, not a PHI,<br/>no mayHaveSideEffects, canReplace?<br/>HexagonVectorLoopCarriedReuse.cpp:415"}
  B -->|"no"| Z["skip this user"]
  B -->|"yes"| C{"isEquivalentOperation with a user<br/>of the backedge value?<br/>HexagonVectorLoopCarriedReuse.cpp:434"}
  C -->|"no"| Z
  C -->|"yes"| D{"isCommutative or<br/>isCallInstCommutative?<br/>HexagonVectorLoopCarriedReuse.cpp:450"}
  D -->|"yes"| E{"each operand matches<br/>some BEUser operand?<br/>HexagonVectorLoopCarriedReuse.cpp:456"}
  D -->|"no"| F{"each operand matches at the<br/>same position, same Iters?<br/>HexagonVectorLoopCarriedReuse.cpp:499"}
  E -->|"no"| Z
  F -->|"no"| Z
  E -->|"yes"| G["ReuseCandidate set<br/>HexagonVectorLoopCarriedReuse.cpp:511"]
  F -->|"yes"| G
```

Solid arrows are control flow.

**Exact limits**

- **Distance:** 1 or 2 by default ([`hexagon-vlcr-iteration-lim`](../../llvm/lib/Target/Hexagon/HexagonVectorLoopCarriedReuse.cpp#L55)). All operands of one instruction must have the *same* distance.
- **Control flow:** exactly one block. No `if`, no inner loop.
- **Operands:** each is either a vector header PHI with a matching chain, or a non-instruction value (constant or function argument) identical in both expressions. A loop-invariant value computed by an *instruction* in the preheader blocks the match, because it has no chain.
- **Memory:** no alias analysis, dependence analysis or run-time checks. Safety rests on `mayHaveSideEffects` being false.
- **Cost:** no register-pressure or cost model. Two intrinsics, `V6_hi` and `V6_lo`, are excluded by [`canReplace`](../../llvm/lib/Target/Hexagon/HexagonVectorLoopCarriedReuse.cpp#L371).

### Experiments

Run with `build/bin/opt -passes='loop(hexagon-vlcr)' -S` on `<4 x i32>` loops with `target triple = "hexagon"`. `x'` is the value loaded in this iteration and `x` its PHI (previous iteration).

| Loop body | Reused? | Why |
|---|---|---|
| `x*3 + x'*3`, distance 1 | yes, 1 PHI | basic case |
| distance 2 | yes, 2 PHIs and 2 preheader clones | within the limit |
| distance 3 | no; yes with `-hexagon-vlcr-iteration-lim=3` | default limit is 2 |
| same as distance 1 with scalar `i32` | no | PHI must be a vector |
| two raw loads `A[i]`, `A[i+1]`, no PHI | **no** | the pass does not look at memory |
| `x*k + x'*k`, `k` a function argument | yes | identical non-instruction operand |
| same, `k` computed in the preheader | no | instruction operand without a chain |
| PHI starts from a function argument | no | `PreHdrVal` must be an instruction |

**Problems reproduced in this build.** These matter if you copy the code:

| Input | Observed result |
|---|---|
| `(x+x) * (x'+b)` with `b` unrelated | **Wrong code.** `x+x` is replaced by last iteration's `x'+b`. The commutative matcher does not mark operands as used, so both `x` operands match `x'` |
| `masked.load(P, mask)` and `masked.load(P, mask')`, with a store to `P` in the loop | **Wrong code.** The old loaded value is reused across the store; reading memory is not a "side effect" |
| two vector PHIs that swap each iteration | Crash: `findDepChainFromPHI` recurses forever |
| constant on the backedge of a vector PHI | Assertion "There should be a value over the backedge" |
| `udiv` at distance 2 | The clone for iteration 1 runs in the preheader even if the loop runs once, so it could divide by zero where the original did not |

## Diagram 4: Dependencies

```mermaid
flowchart LR
  LS["LoopSimplifyID, legacy<br/>HexagonVectorLoopCarriedReuse.cpp:167"] -.-> P["HexagonVectorLoopCarriedReuse"]
  LC["LCSSAID, legacy<br/>HexagonVectorLoopCarriedReuse.cpp:168"] -.-> P
  ORE["OptimizationRemarkEmitter<br/>HexagonVectorLoopCarriedReuse.cpp:221"] -.-> P
  P --> SO["isSameOperationAs<br/>HexagonVectorLoopCarriedReuse.cpp:341"]
  P --> IRB["IRBuilder CreatePHI<br/>HexagonVectorLoopCarriedReuse.cpp:571"]
  P -.->|"preserves"| CFG["CFGAnalyses<br/>HexagonVectorLoopCarriedReuse.cpp:226"]
```

Dashed = required or preserved state. Solid = utility called.

The list is short: no SCEV, alias analysis, MemorySSA or dominator tree. The restriction to a single block replaces dominance reasoning, and "a PHI already exists" replaces memory reasoning.
The new pass manager entry reports only CFG analyses as preserved; no block or edge is changed. [LCSSA](loop-simplify-lcssa.md) (values leaving the loop go through an exit PHI) is relied on for the final `replaceAllUsesWith`.
Remarks are available: `-pass-remarks=hexagon-vlcr` and `-pass-remarks-missed=hexagon-vlcr`.

## Diagram 5: IR transformation

This `opt` build includes the Hexagon target, so the output is real. Small distance-2 example; command: `build/bin/opt -passes='loop(hexagon-vlcr),adce' -S d2.ll`. The function header, exit block and loop-control lines are trimmed.

Before (`%y` is `%x1` from two iterations ago):

```llvm
entry:
  %x0 = load <4 x i32>, ptr %A, align 16
  %A1 = getelementptr inbounds <4 x i32>, ptr %A, i32 1
  %y0 = load <4 x i32>, ptr %B, align 16
  br label %loop
loop:
  %i = phi i32 [ 0, %entry ], [ %i.next, %loop ]
  %y = phi <4 x i32> [ %y0, %entry ], [ %x, %loop ]
  %x = phi <4 x i32> [ %x0, %entry ], [ %x1, %loop ]
  %pa = getelementptr inbounds <4 x i32>, ptr %A1, i32 %i
  %x1 = load <4 x i32>, ptr %pa, align 16
  %f = mul <4 x i32> %y, <i32 3, i32 3, i32 3, i32 3>
  %g = mul <4 x i32> %x1, <i32 3, i32 3, i32 3, i32 3>
  %r = add <4 x i32> %f, %g
```

After:

```llvm
entry:
  %x0 = load <4 x i32>, ptr %A, align 16
  %A1 = getelementptr inbounds <4 x i32>, ptr %A, i32 1
  %y0 = load <4 x i32>, ptr %B, align 16
  %f.hexagon.vlcr = mul <4 x i32> %y0, splat (i32 3)
  %f.hexagon.vlcr1 = mul <4 x i32> %x0, splat (i32 3)
  br label %loop

loop:                                             ; preds = %loop, %entry
  %i = phi i32 [ 0, %entry ], [ %i.next, %loop ]
  %0 = phi <4 x i32> [ %f.hexagon.vlcr1, %entry ], [ %g, %loop ]
  %1 = phi <4 x i32> [ %f.hexagon.vlcr, %entry ], [ %0, %loop ]
  %pa = getelementptr inbounds <4 x i32>, ptr %A1, i32 %i
  %x1 = load <4 x i32>, ptr %pa, align 16
  %g = mul <4 x i32> %x1, splat (i32 3)
  %r = add <4 x i32> %1, %g
```

```mermaid
flowchart LR
  P0["preheader clone 0<br/>f.hexagon.vlcr = y0 * 3"] --> PHI1["PHI 1<br/>g from 2 iterations ago"]
  P1["preheader clone 1<br/>f.hexagon.vlcr1 = x0 * 3"] --> PHI0["PHI 0<br/>g from 1 iteration ago"]
  G["g = x1 * 3"] -.->|"backedge"| PHI0
  PHI0 -.->|"backedge"| PHI1
  PHI1 --> R["r = PHI 1 + g"]
  G --> R
```

Solid = value used within one pass through the code; dashed = value carried over the backedge.

One multiply per iteration is gone; the load count is unchanged. A distance of 2 needs two PHIs acting as a shift register: `%g` moves into `%0`, and `%0` moves into `%1`.
Each PHI needs a starting value, so the expression is cloned twice into the preheader, using the operand values that iterations 0 and 1 would have seen. `adce` removes the old multiply and the old PHIs; the pass leaves them dead.
The in-tree test [hexagon_vector_loop_carried_reuse.ll](../../llvm/test/CodeGen/Hexagon/hexagon_vector_loop_carried_reuse.ll) shows two chained rounds on real HVX intrinsics.

**Combined with a pass that builds the load PHI.** For `B[i] = A[i]*3 + A[i+1]*3` written with two raw loads:

| Pipeline | Loads in loop | Multiplies in loop |
|---|---|---|
| `loop(hexagon-vlcr)` | 2 | 2 |
| `gvn` | 1 | 2 |
| `gvn,loop(hexagon-vlcr),adce` | 1 | 1 |

The two steps are complementary: [GVN](gvn.md) removes the load, then VLCR removes the computation. (In the default Hexagon pipeline VLCR runs *before* GVN; the header comment expects SROA to have created the PHIs.)

## Relevance to predictive commoning

- **Reuse the PHI-chain shape.** [`reuseValue`](../../llvm/lib/Target/Hexagon/HexagonVectorLoopCarriedReuse.cpp#L532) is an in-tree example of a distance-`d` chain: `d` preheader values, `d` PHIs, linked from newest to oldest.
- **The load half is missing.** You must find `A[i]`, `A[i+1]`, `A[i+2]` groups with [SCEV](../analysis/scalar-evolution.md) and prove that no store intervenes. Compare [loop load elimination](loop-load-elimination.md).
- **Second stage idea:** after commoning loads, this algorithm (target independent, bugs fixed) could common the arithmetic too.
- **Do not copy** the commutative matcher, the unguarded PHI recursion, or "no side effects" as a test for safe reuse. Also require `isSafeToSpeculativelyExecute`-style checks before cloning later iterations into the preheader.
- **Limit the distance.** Each carried value occupies `d` registers, which is presumably why the default is 2 (inferred; the source gives no reason).

## Key source locations

| Function | Role |
|---|---|
| [`HexagonVectorLoopCarriedReusePass::run`](../../llvm/lib/Target/Hexagon/HexagonVectorLoopCarriedReuse.cpp#L218) | New pass manager entry |
| [`HexagonVectorLoopCarriedReuse::run`](../../llvm/lib/Target/Hexagon/HexagonVectorLoopCarriedReuse.cpp#L239) | Loop shape checks |
| [`doVLCR`](../../llvm/lib/Target/Hexagon/HexagonVectorLoopCarriedReuse.cpp#L591) | Repeats until nothing changes |
| [`findLoopCarriedDeps`](../../llvm/lib/Target/Hexagon/HexagonVectorLoopCarriedReuse.cpp#L671) | Builds chains from vector PHIs |
| [`findDepChainFromPHI`](../../llvm/lib/Target/Hexagon/HexagonVectorLoopCarriedReuse.cpp#L625) | Follows one chain recursively |
| [`findValueToReuse`](../../llvm/lib/Target/Hexagon/HexagonVectorLoopCarriedReuse.cpp#L387) | Finds a matching pair |
| [`isEquivalentOperation`](../../llvm/lib/Target/Hexagon/HexagonVectorLoopCarriedReuse.cpp#L339) | Same opcode, callee, integer constants |
| [`isCallInstCommutative`](../../llvm/lib/Target/Hexagon/HexagonVectorLoopCarriedReuse.cpp#L275) | List of commutative HVX intrinsics |
| [`getDepChainBtwn`](../../llvm/lib/Target/Hexagon/HexagonVectorLoopCarriedReuse.cpp#L661) | Chain lookup by ends and distance |
| [`reuseValue`](../../llvm/lib/Target/Hexagon/HexagonVectorLoopCarriedReuse.cpp#L532) | Preheader clones, PHIs, replacement |
