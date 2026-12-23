# Scalar cleanup passes

Thirteen passes that simplify straight-line code and control flow. Each has one flowchart and real `opt` output. In the flowcharts a solid arrow means control flow inside the pass (checked in the source), and reject paths end in "no change". Terms: a block *dominates* another if every path to the second goes through the first; *SCEV* is scalar evolution, LLVM's symbolic description of values.

Commands run from the repository root on small files under `/tmp/claude-1000/s/293228139328/scratchpad/ir/cleanup/` (temporary, so the input is shown here). Outputs are trimmed to the function body.

| Pass | Entry point | In default -O2/-O3? |
|---|---|---|
| `reassociate` | [`ReassociatePass::run`](../../llvm/lib/Transforms/Scalar/Reassociate.cpp#L2733) | yes ([`ReassociatePass`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L571)) |
| `nary-reassociate` | [`NaryReassociatePass::run`](../../llvm/lib/Transforms/Scalar/NaryReassociate.cpp#L181) | no, some GPU targets add it |
| `slsr` | [`StraightLineStrengthReducePass::run`](../../llvm/lib/Transforms/Scalar/StraightLineStrengthReduce.cpp#L1454) | no, some GPU targets add it |
| `separate-const-offset-from-gep` | [`SeparateConstOffsetFromGEPPass::run`](../../llvm/lib/Transforms/Scalar/SeparateConstOffsetFromGEP.cpp#L1551) | no, some targets add it |
| `sccp` | [`SCCPPass::run`](../../llvm/lib/Transforms/Scalar/SCCP.cpp#L128) | yes ([`SCCPPass`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L669)) |
| `correlated-propagation` | [`CorrelatedValuePropagationPass::run`](../../llvm/lib/Transforms/Scalar/CorrelatedValuePropagation.cpp#L1525) | yes ([`CorrelatedValuePropagationPass`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L544)) |
| `jump-threading` | [`JumpThreadingPass::run`](../../llvm/lib/Transforms/Scalar/JumpThreading.cpp#L221) | yes ([`JumpThreadingPass`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L543)) |
| `constraint-elimination` | [`ConstraintEliminationPass::run`](../../llvm/lib/Transforms/Scalar/ConstraintElimination.cpp#L3134) | yes ([`ConstraintEliminationPass`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L574)) |
| `adce` | [`ADCEPass::run`](../../llvm/lib/Transforms/Scalar/ADCE.cpp#L586) | yes ([`ADCEPass`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L692)) |
| `bdce` | [`BDCEPass::run`](../../llvm/lib/Transforms/Scalar/BDCE.cpp#L207) | yes ([`BDCEPass`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L674)) |
| `div-rem-pairs` | [`DivRemPairsPass::run`](../../llvm/lib/Transforms/Scalar/DivRemPairs.cpp#L423) | yes ([`DivRemPairsPass`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L1572)) |
| `tailcallelim` | [`TailCallElimPass::run`](../../llvm/lib/Transforms/Scalar/TailRecursionElimination.cpp#L1230) | yes ([`TailCallElimPass`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L563)) |
| `aggressive-instcombine` | [`AggressiveInstCombinePass::run`](../../llvm/lib/Transforms/AggressiveInstCombine/AggressiveInstCombine.cpp#L2802) | yes ([`AggressiveInstCombinePass`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L553)) |

All are function passes.

## reassociate

Reorders chains of associative operations so constants meet each other and common pieces line up.

```mermaid
flowchart TD
  A["ReassociatePass::runImpl<br/>Reassociate.cpp:2741"] --> B["BuildRankMap and BuildPairMap<br/>Reassociate.cpp:204"]
  B --> C["OptimizeInst per instruction<br/>Reassociate.cpp:2296"]
  C --> D{"associative and commutative op?"}
  D -->|no| X["leave it"]
  D -->|yes| E["ReassociateExpression<br/>Reassociate.cpp:2447"]
  E --> F["LinearizeExprTree into a flat operand list<br/>Reassociate.cpp:432"]
  F --> G["OptimizeExpression: fold constants, cancel terms<br/>Reassociate.cpp:2040"]
  G --> H["RewriteExprTree sorted by rank<br/>Reassociate.cpp:624"]
```

The *rank* of a value is roughly how late it is computed. Sorting by rank groups constants and early (often loop-invariant) values together. Floating point is only reassociated when fast-math flags allow it.

`build/bin/opt -S -passes=reassociate reassoc.ll`

```llvm
; before
  %x = add i32 %a, 5
  %y = add i32 %x, %b
  %z = add i32 %y, 7
; after
  %y = add i32 %a, 12
  %z = add i32 %y, %b
```

## nary-reassociate

Rewrites `(a+b)+c` to reuse an `a+c` that was already computed in a dominating place.

```mermaid
flowchart TD
  A["NaryReassociatePass::doOneIteration<br/>NaryReassociate.cpp:217"] --> B["walk dominator tree in depth first order"]
  B --> C{"tryReassociate: add, mul, GEP or min max, SCEV-able?<br/>NaryReassociate.cpp:272"}
  C -->|no| B
  C -->|yes| D{"findClosestMatchingDominator has the needed SCEV?<br/>NaryReassociate.cpp:548"}
  D -->|no| E["record this expression as seen"]
  D -->|yes| F["replace with new instruction using the dominating value"]
  E --> B
  F --> B
```

It identifies equal expressions by their SCEV, not by their operands, so differently written forms still match.

`build/bin/opt -S -passes=nary-reassociate nary.ll`

```llvm
; before
  %ac = add i32 %a, %c
  call void @use(i32 %ac)
  %ab = add i32 %a, %b
  %abc = add i32 %ab, %c
; after
  %ac = add i32 %a, %c
  call void @use(i32 %ac)
  %abc = add i32 %ac, %b
```

## slsr (straight-line strength reduction)

For expressions of the shape base plus index times stride, computes a later one from an earlier, dominating one by adding the difference.

```mermaid
flowchart TD
  A["StraightLineStrengthReduce::runOnFunction<br/>StraightLineStrengthReduce.cpp:1413"] --> B["allocateCandidatesAndFindBasis: add, mul, GEP<br/>StraightLineStrengthReduce.cpp:1061"]
  B --> C{"a similar dominating candidate exists as basis?<br/>isSimilar StraightLineStrengthReduce.cpp:709"}
  C -->|no| X["no change"]
  C -->|yes| D{"pickRewriteCandidate: rewrite is cheaper?<br/>StraightLineStrengthReduce.cpp:1013"}
  D -->|no| X
  D -->|yes| E["rewriteCandidate as basis plus a bump<br/>StraightLineStrengthReduce.cpp:1343"]
```

This is strength reduction without a loop: it turns repeated multiplies into one addition each.

`build/bin/opt -S -passes=slsr slsr.ll`

```llvm
; before (calls to use omitted)
  %t1 = add i32 %b, %s
  %s2 = shl i32 %s, 1
  %t2 = add i32 %b, %s2
  %s3 = mul i32 %s, 3
  %t3 = add i32 %b, %s3
; after
  %t1 = add i32 %b, %s
  %t2 = add i32 %t1, %s
  %t3 = add i32 %t2, %s
```

## separate-const-offset-from-gep

Pulls the constant part out of an address computation, so that several addresses share one variable base that later CSE can merge. A *GEP* (getelementptr) is LLVM's address arithmetic instruction.

```mermaid
flowchart TD
  A["SeparateConstOffsetFromGEP::run<br/>SeparateConstOffsetFromGEP.cpp:1302"] --> B["splitGEP on each reachable GEP<br/>SeparateConstOffsetFromGEP.cpp:1075"]
  B --> C{"scalar GEP with an extractable constant?<br/>accumulateByteOffset SeparateConstOffsetFromGEP.cpp:914"}
  C -->|no| X["no change, or only reorder"]
  C -->|yes| D{"target addressing mode accepts the offset?<br/>isLegalAddressingMode SeparateConstOffsetFromGEP.cpp:1123"}
  D -->|no| X
  D -->|yes| E["variable GEP plus constant byte offset GEP"]
  E --> F["reuniteExts"]
```

The legality check is skipped when the pass is run with `lower-gep`.

`build/bin/opt -S -passes=separate-const-offset-from-gep -mtriple=nvptx64-nvidia-cuda sep.ll`

```llvm
; before
  %i5 = add nsw i64 %i, 5
  %p1 = getelementptr inbounds [10 x float], ptr %a, i64 %i5, i64 %j
  %v1 = load float, ptr %p1
  %i6 = add nsw i64 %i, 6
  %p2 = getelementptr inbounds [10 x float], ptr %a, i64 %i6, i64 %j
; after
  %1 = getelementptr [10 x float], ptr %a, i64 %i, i64 %j
  %p11 = getelementptr i8, ptr %1, i64 200
  %v1 = load float, ptr %p11, align 4
  %2 = getelementptr [10 x float], ptr %a, i64 %i, i64 %j
  %p22 = getelementptr i8, ptr %2, i64 240
```

## sccp (sparse conditional constant propagation)

Finds constants and unreachable code together: a value only counts if it flows along an edge already proven executable.

```mermaid
flowchart TD
  A["runSCCP<br/>SCCP.cpp:56"] --> B["mark entry executable, arguments unknown"]
  B --> C["Solver.solve until fixed point<br/>SCCP.cpp:81"]
  C --> D{"resolvedUndefsIn changed something?<br/>SCCP.cpp:83"}
  D -->|yes| C
  D -->|no| E["simplifyInstsInBlock for executable blocks<br/>SCCP.cpp:103"]
  E --> F["remove dead blocks, removeNonFeasibleEdges<br/>SCCP.cpp:115"]
```

The solver starts optimistic (everything is unknown and unreachable) and only lowers its beliefs when forced. That is why it can prove constants around a loop that simple folding cannot.

`build/bin/opt -S -passes=sccp sccp.ll`

```llvm
; before
loop:
  %x = phi i32 [ 1, %entry ], [ %x.next, %latch ]
  %i = phi i32 [ 0, %entry ], [ %i.next, %latch ]
  %c = icmp eq i32 %x, 1
  br i1 %c, label %latch, label %other
other:
  br label %latch
latch:
  %x.next = phi i32 [ %x, %loop ], [ 2, %other ]
  ...
exit:
  ret i32 %x.next
```

```llvm
; after
loop:
  %i = phi i32 [ 0, %entry ], [ %i.next, %latch ]
  br label %latch
latch:
  %i.next = add i32 %i, 1
  %d = icmp slt i32 %i.next, %n
  br i1 %d, label %loop, label %exit
exit:
  ret i32 1
```

## correlated-propagation (CVP)

Asks LazyValueInfo what range a value has at this program point, given the branches taken to get there, and uses that to simplify.

```mermaid
flowchart TD
  A["CVPImpl::run<br/>CorrelatedValuePropagation.cpp:1505"] --> B["processInstruction, switch on opcode<br/>CorrelatedValuePropagation.cpp:1445"]
  B --> C{"LazyValueInfo proves a range or predicate?"}
  C -->|no| X["no change"]
  C -->|compare| D["processCmp<br/>CorrelatedValuePropagation.cpp:420"]
  C -->|unsigned div| E["narrowUDivOrURem<br/>CorrelatedValuePropagation.cpp:1002"]
  C -->|signed div| F["processSDivOrSRem<br/>CorrelatedValuePropagation.cpp:1173"]
```

Besides folding compares, it narrows divisions, turns signed operations into unsigned ones and adds `nuw` or `nsw` flags.

`build/bin/opt -S -passes=correlated-propagation cvp.ll` (the function also gained a `range` return attribute)

```llvm
; before, block body is reached only when 0 < x < 100
  %d = sdiv i32 %x, 4
  %c3 = icmp eq i32 %x, 200
  %r = select i1 %c3, i32 0, i32 %d
; after
  %d1.lhs.trunc = trunc i32 %x to i8
  %d12 = udiv i8 %d1.lhs.trunc, 4
  %d1.zext = zext i8 %d12 to i32
  %r = select i1 false, i32 0, i32 %d1.zext
```

## jump-threading

If a predecessor already determines where a block's branch will go, copies the block for that predecessor and jumps straight to the target.

```mermaid
flowchart TD
  A["JumpThreadingPass::runImpl<br/>JumpThreading.cpp:265"] --> B["findLoopHeaders<br/>JumpThreading.cpp:511"]
  B --> C["processBlock<br/>JumpThreading.cpp:932"]
  C --> D{"condition constant or undef?"}
  D -->|yes| E["fold the branch"]
  D -->|no| F{"processThreadableEdges: block is not a loop header?<br/>JumpThreading.cpp:1561"}
  F -->|header| X["no threading"]
  F -->|ok| G{"value known along some predecessor?"}
  G -->|no| X
  G -->|yes| H{"tryThreadEdge: no loop headers, duplication cost under threshold?<br/>JumpThreading.cpp:2367"}
  H -->|no| X
  H -->|yes| I["threadEdge<br/>JumpThreading.cpp:2406"]
```

Loop headers are protected because threading across them can create irreducible loops, which later loop passes cannot handle.

`build/bin/opt -S -passes=jump-threading jt.ll`

```llvm
; before
entry:
  br i1 %c, label %t, label %e
t:
  call void @a()
  br label %merge
e:
  br label %merge
merge:
  %p = phi i1 [ true, %t ], [ false, %e ]
  br i1 %p, label %x, label %y
```

```llvm
; after
entry:
  br i1 %c, label %x, label %y
x:
  call void @a()
  call void @b()
  ret void
y:
  ret void
```

## constraint-elimination

Collects linear inequalities from dominating branches, assumes and loop inductions, then asks whether a later compare is implied by them.

```mermaid
flowchart TD
  A["eliminateConstraints<br/>ConstraintElimination.cpp:2765"] --> B["State addInfoFor each reachable block<br/>ConstraintElimination.cpp:1827"]
  B --> C["sort worklist by dominator tree order"]
  C --> D{"entry is a fact or a check?"}
  D -->|fact| E["ConstraintInfo addFact<br/>ConstraintElimination.cpp:2598"]
  D -->|check| F{"doesHold for it or its negation?<br/>ConstraintElimination.cpp:1209"}
  F -->|no| X["keep the compare"]
  F -->|yes| G["replace compare with constant"]
  E --> H["facts popped when leaving the dominance scope"]
```

Signed and unsigned facts are kept in separate systems. The pass also strengthens flags such as `nuw` when the facts allow it.

`build/bin/opt -S -passes=constraint-elimination ce.ll`

```llvm
; before
  %c = icmp ult i32 %i, %n
  br i1 %c, label %t, label %e
t:
  %i1 = add nuw i32 %i, 1
  %r = icmp ule i32 %i1, %n
  ret i1 %r
; after
t:
  %i1 = add nuw i32 %i, 1
  ret i1 true
```

## adce (aggressive dead code elimination)

Assumes every instruction is dead until something observable needs it, so it can delete cycles of values that only feed each other.

```mermaid
flowchart TD
  A["performDeadCodeElimination<br/>ADCE.cpp:175"] --> B["initialize: mark isAlwaysLive instructions<br/>ADCE.cpp:235"]
  B --> C["markLiveInstructions, follow operands<br/>ADCE.cpp:264"]
  C --> D["markLiveBranchesFromControlDependences<br/>ADCE.cpp:374"]
  D -->|"new live values"| C
  D --> E["updateDeadRegions<br/>ADCE.cpp:465"]
  E --> F["removeDeadInstructions<br/>ADCE.cpp:414"]
```

It needs the post-dominator tree to know which branches control whether a live instruction runs.

`build/bin/opt -S -passes=adce adce.ll`

```llvm
; before
  %dead = phi i32 [ 0, %entry ], [ %dead.next, %loop ]
  %dead.next = add i32 %dead, %i
  store i32 %i, ptr %p
; after (both dead instructions are gone)
  store i32 %i, ptr %p, align 4
```

## bdce (bit-tracking DCE)

Uses DemandedBits, which records which bits of each integer any user actually reads.

```mermaid
flowchart TD
  A["bitTrackingDCE<br/>BDCE.cpp:94"] --> B{"isInstructionDead or no bits demanded?<br/>BDCE.cpp:106"}
  B -->|yes| R["delete"]
  B -->|no| C{"sext whose high bits are unused?"}
  C -->|yes| Z["turn into zext"]
  C -->|no| D{"and, or, xor mask that changes no demanded bit?"}
  D -->|yes| M["use the other operand"]
  D -->|no| E{"isUseDead on an operand?<br/>BDCE.cpp:179"}
  E -->|yes| Q["replace operand with zero"]
```

Whenever it changes bits nobody reads, it calls `clearAssumptionsOfUsers` to drop flags such as `nsw` that might no longer be true.

`build/bin/opt -S -passes=bdce bdce.ll`

```llvm
; before
  %x = or i32 %a, 65280
  %s = sext i8 %b to i32
  %y = add i32 %x, %s
  %t = trunc i32 %y to i8
; after
  %s1 = zext i8 %b to i32
  %y = add i32 %a, %s1
  %t = trunc i32 %y to i8
```

## div-rem-pairs

When a division and a remainder have the same operands, either places them together (target has a combined instruction) or computes the remainder as `X - (X / Y) * Y`.

```mermaid
flowchart TD
  A["optimizeDivRem<br/>DivRemPairs.cpp:181"] --> B["getWorklist of matching pairs<br/>DivRemPairs.cpp:122"]
  B --> C{"one dominates the other, or both can be hoisted safely?"}
  C -->|no| X["no change"]
  C -->|yes| D{"TTI hasDivRemOp?<br/>DivRemPairs.cpp:194"}
  D -->|yes| E["move the two next to each other"]
  D -->|no| F["decompose rem into mul and sub, freeze operands"]
```

`build/bin/opt -S -passes=div-rem-pairs drp.ll` (no target triple, so no combined div-rem; with `-mtriple=x86_64` this input is left unchanged)

```llvm
; before
  %d = sdiv i32 %a, %b
  store i32 %d, ptr %p
  %r = srem i32 %a, %b
; after
  %a.frozen = freeze i32 %a
  %b.frozen = freeze i32 %b
  %d = sdiv i32 %a.frozen, %b.frozen
  store i32 %d, ptr %p, align 4
  %1 = mul i32 %d, %b.frozen
  %r.decomposed = sub i32 %a.frozen, %1
```

## tailcallelim

Marks calls as `tail` and turns self recursion in tail position into a loop.

```mermaid
flowchart TD
  A["TailRecursionEliminator::eliminate<br/>TailRecursionElimination.cpp:1147"] --> B["markTails<br/>TailRecursionElimination.cpp:265"]
  B --> C{"not varargs and canTRE: only static allocas?<br/>TailRecursionElimination.cpp:141"}
  C -->|no| X["only the tail markers"]
  C -->|yes| D["processBlock looks for a recursive call before ret<br/>TailRecursionElimination.cpp:1105"]
  D --> E{"instructions after the call can move above it?<br/>canMoveAboveCall TailRecursionElimination.cpp:420"}
  E -->|yes| G["eliminateCall: branch back to loop header<br/>TailRecursionElimination.cpp:855"]
  E -->|no| F{"one associative accumulator?<br/>canTransformAccumulatorRecursion TailRecursionElimination.cpp:636"}
  F -->|yes| G
  F -->|no| X
```

`build/bin/opt -S -passes=tailcallelim tre.ll`

```llvm
; before
rec:
  %m = sub i32 %n, 1
  %r = call i32 @sum(i32 %m)
  %s = add i32 %n, %r
  ret i32 %s
; after
tailrecurse:
  %accumulator.tr = phi i32 [ 0, %entry ], [ %s, %rec ]
  %n.tr = phi i32 [ %n, %entry ], [ %m, %rec ]
  ...
rec:
  %m = sub i32 %n.tr, 1
  %s = add i32 %n.tr, %accumulator.tr
  br label %tailrecurse
```

## aggressive-instcombine

Pattern matching that is too expensive for InstCombine, which runs many times: wider instruction chains, table-based bit counting, and load merging.

```mermaid
flowchart TD
  A["runImpl<br/>AggressiveInstCombine.cpp:2791"] --> B["TruncInstCombine narrows truncated expression trees<br/>AggressiveInstCombine.cpp:2796"]
  B --> C["foldUnusualPatterns, bottom up per block<br/>AggressiveInstCombine.cpp:2713"]
  C --> D{"opcode"}
  D -->|or| E["foldConsecutiveLoads<br/>AggressiveInstCombine.cpp:1632"]
  D -->|others| F["popcount, cttz tables, fp to sat, libcalls"]
  E --> G["SimplifyInstructionsInBlock cleanup<br/>AggressiveInstCombine.cpp:2784"]
  F --> G
```

Load merging asks alias analysis whether any store sits between the narrow loads, and asks the target whether the wide access is allowed and fast.

`build/bin/opt -S -passes=aggressive-instcombine -mtriple=x86_64 aic.ll`

```llvm
; before: four i8 loads at p, p+1, p+2, p+3, zero extended, shifted by 0, 8, 16, 24 and or-ed
  %o3 = or i32 %o2, %s3
  ret i32 %o3
; after
  %b0 = load i32, ptr %p, align 1
  ret i32 %b0
```

## Relevance to predictive commoning

These are mainly the cleanup you can rely on after your pass. `reassociate`, `nary-reassociate` and `slsr` change how equal addresses are written, so match addresses by SCEV rather than by instruction shape. `adce` removes dead PHI cycles you leave behind. `constraint-elimination` and CVP show how to use facts from guards, which helps when your pass needs to prove a trip count is large enough. `aggressive-instcombine` can merge adjacent narrow loads before you see them.
