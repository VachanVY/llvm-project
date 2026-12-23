# Minor loop passes

Nine smaller loop passes, each with one flowchart and real `opt` output. In every flowchart a solid arrow means control flow inside the pass (checked in the source); reject paths lead to a "no change" node. Terms: a *preheader* is the single block that enters a loop, the *latch* is the block that jumps back to the loop header, *SCEV* (scalar evolution) is LLVM's description of how a value changes per iteration. An *AddRec* is a SCEV of the form start plus step per iteration.

All commands run from the repository root on the input files under `/tmp/claude-1000/s/293228139328/scratchpad/ir/minor/` (temporary, so copy the input shown here). Outputs are trimmed: module header, declarations, attributes and metadata are removed.

| Pass | Entry point | Unit | In default -O2/-O3? |
|---|---|---|---|
| `irce` | [`IRCEPass::run`](../../llvm/lib/Transforms/Scalar/InductiveRangeCheckElimination.cpp#L863) | function | no |
| `loop-bound-split` | [`LoopBoundSplitPass::run`](../../llvm/lib/Transforms/Scalar/LoopBoundSplit.cpp#L478) | loop | no |
| `loop-term-fold` | [`LoopTermFoldPass::run`](../../llvm/lib/Transforms/Scalar/LoopTermFold.cpp#L382) | loop | no, added in codegen ([`createLoopTermFoldPass`](../../llvm/lib/CodeGen/TargetPassConfig.cpp#L717)) |
| `loop-data-prefetch` | [`LoopDataPrefetchPass::run`](../../llvm/lib/Transforms/Scalar/LoopDataPrefetch.cpp#L152) | function | no, some targets add it in codegen |
| `loop-instsimplify` | [`LoopInstSimplifyPass::run`](../../llvm/lib/Transforms/Scalar/LoopInstSimplify.cpp#L170) | loop | yes ([`LoopInstSimplifyPass`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L590)) |
| `loop-simplifycfg` | [`LoopSimplifyCFGPass::run`](../../llvm/lib/Transforms/Scalar/LoopSimplifyCFG.cpp#L747) | loop | yes ([`LoopSimplifyCFGPass`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L591)) |
| `guard-widening` | [`GuardWideningPass::run`](../../llvm/lib/Transforms/Scalar/GuardWidening.cpp#L976) | function or loop | no |
| `canon-freeze` | [`CanonicalizeFreezeInLoopsPass::run`](../../llvm/lib/Transforms/Utils/CanonicalizeFreezeInLoops.cpp#L241) | loop | no, added in codegen ([`createCanonicalizeFreezeInLoopsPass`](../../llvm/lib/CodeGen/TargetPassConfig.cpp#L714)) |
| `loop-idiom-vectorize` | [`LoopIdiomVectorizePass::run`](../../llvm/lib/Transforms/Vectorize/LoopIdiomVectorize.cpp#L156) | loop | no, AArch64 and RISC-V add it |

## irce (Inductive Range Check Elimination)

Removes bounds checks like `i < len` from a loop by splitting the iteration space: the main loop runs only over iterations where the check is known to pass, and a *post loop* (and sometimes a pre loop) runs the rest with the check intact.

```mermaid
flowchart TD
  A["IRCEPass::run<br/>InductiveRangeCheckElimination.cpp:863"] --> B["InductiveRangeCheckElimination::run<br/>InductiveRangeCheckElimination.cpp:954"]
  B --> C{"loop small enough and has preheader?"}
  C -->|no| X["no change"]
  C -->|yes| D{"estimated trip count high enough?"}
  D -->|no| X
  D -->|yes| E["extractRangeChecksFromBranch<br/>InductiveRangeCheckElimination.cpp:483"]
  E --> F{"parseLoopStructure succeeds?<br/>InductiveRangeCheckElimination.cpp:1005"}
  F -->|no| X
  F -->|yes| G["computeSafeIterationSpace<br/>InductiveRangeCheckElimination.cpp:629"]
  G --> H{"calculateSubRanges<br/>InductiveRangeCheckElimination.cpp:544"}
  H -->|fails| X
  H -->|ok| I["LoopConstrainer run<br/>LC.run InductiveRangeCheckElimination.cpp:1054"]
  I --> J["set each removed check to a constant"]
```

The pass also runs `simplifyLoop` and LCSSA on every top-level loop first. A check is only worth removing if it is very likely to pass: with no trip count estimate, the branch probability must be at least 15/16.

Input (`irce.ll`), command `build/bin/opt -S -passes=irce irce.ll`:

```llvm
define void @f(ptr %a, ptr %len_ptr, i32 %n) {
entry:
  %len = load i32, ptr %len_ptr, !range !0
  %first = icmp sgt i32 %n, 0
  br i1 %first, label %loop, label %exit
loop:
  %idx = phi i32 [ 0, %entry ], [ %idx.next, %in.bounds ]
  %idx.next = add i32 %idx, 1
  %abc = icmp slt i32 %idx, %len
  br i1 %abc, label %in.bounds, label %oob, !prof !1
in.bounds:
  %addr = getelementptr i32, ptr %a, i32 %idx
  store i32 0, ptr %addr
  %next = icmp slt i32 %idx.next, %n
  br i1 %next, label %loop, label %exit
oob:
  call void @out_of_bounds()
  unreachable
exit:
  ret void
}
!0 = !{i32 0, i32 2147483647}
!1 = !{!"branch_weights", i32 64, i32 4}
```

Output, key blocks only:

```llvm
loop.preheader:
  %smin = call i32 @llvm.smin.i32(i32 %len, i32 %n)
  %exit.mainloop.at = call i32 @llvm.smax.i32(i32 %smin, i32 0)
  ...
loop:
  %abc = icmp slt i32 %idx, %len
  br i1 true, label %in.bounds, label %oob.loopexit2, !prof !1
in.bounds:
  ...
  %1 = icmp slt i32 %idx.next, %exit.mainloop.at
  br i1 %1, label %loop, label %main.exit.selector
loop.postloop:
  %abc.postloop = icmp slt i32 %idx.postloop, %len
  br i1 %abc.postloop, label %in.bounds.postloop, label %oob.loopexit, !prof !1
```

## loop-bound-split

Splits a loop whose body branches on `i < a` into two loops, so the branch is constant in each.

```mermaid
flowchart TD
  A["splitLoopBound<br/>LoopBoundSplit.cpp:280"] --> B{"canSplitLoopBound: not optsize, innermost, simplified, LCSSA, one exiting block<br/>LoopBoundSplit.cpp:171"}
  B -->|no| X["no change"]
  B -->|yes| C{"hasProcessableCondition: affine AddRec, positive constant step<br/>LoopBoundSplit.cpp:97"}
  C -->|no| X
  C -->|yes| D{"findSplitCandidate: condition true on entry, same bound type<br/>LoopBoundSplit.cpp:235"}
  D -->|none| X
  D -->|found| E{"isProfitableToTransform: diamond CFG<br/>LoopBoundSplit.cpp:215"}
  E -->|no| X
  E -->|yes| F["clone loop, new bound is min of both bounds, fix branches to true and false"]
```

The profitability test is purely structural: both successors of the branch must meet again in one block.

Command `build/bin/opt -S -passes=loop-bound-split split.ll`. Input loop (preceded by guards `n > 0` and `a > 0`):

```llvm
loop:
  %i = phi i64 [ 0, %ph ], [ %i.next, %latch ]
  %c = icmp slt i64 %i, %a
  br i1 %c, label %then, label %else
then:
  br label %latch
else:
  br label %latch
latch:
  %v = phi i64 [ %b, %then ], [ 1, %else ]
  %p = getelementptr inbounds i64, ptr %dst, i64 %i
  store i64 %v, ptr %p
  %i.next = add nuw nsw i64 %i, 1
  %ec = icmp slt i64 %i.next, %n
  br i1 %ec, label %loop, label %loopexit
```

Output, key blocks only:

```llvm
ph.split:
  %0 = add i64 %n, -1
  %new.bound = call i64 @llvm.smin.i64(i64 %a, i64 %0)
  br label %loop
loop:
  br i1 true, label %then, label %else
latch:
  %ec = icmp slt i64 %i.next, %new.bound
  br i1 %ec, label %loop, label %ph.split.split
loop.split:
  br i1 false, label %then.split, label %else.split
```

## loop-term-fold

Replaces the loop exit test so that it compares a different induction variable (usually a pointer) and the old counter becomes dead.

```mermaid
flowchart TD
  A["RunTermFold<br/>LoopTermFold.cpp:260"] --> B{"canFoldTermCondOfLoop: innermost, simplified, invariant backedge count<br/>LoopTermFold.cpp:54"}
  B -->|no| X["no change"]
  B -->|yes| C{"latch ends in icmp with one use, counter against invariant value?"}
  C -->|no| X
  C -->|yes| D{"another affine header PHI, cheap to expand its final value, poison safe?<br/>mustExecuteUBIfPoisonOnPathTo LoopTermFold.cpp:209"}
  D -->|no| X
  D -->|yes| E["SCEVExpander expandCodeFor final value in preheader<br/>LoopTermFold.cpp:299"]
  E --> F["new icmp eq in latch, then DeleteDeadPHIs<br/>LoopTermFold.cpp:327"]
```

This runs very late, after Loop Strength Reduction has usually created the pointer induction variable that makes the integer counter redundant.

Command `build/bin/opt -S -passes=loop-term-fold term.ll`:

```llvm
; before
loop:
  %p = phi ptr [ %p0, %entry ], [ %p.next, %loop ]
  %i = phi i32 [ 0, %entry ], [ %i.next, %loop ]
  store i32 1, ptr %p
  %i.next = add nsw i32 %i, 1
  %p.next = getelementptr i8, ptr %p, i64 4
  %done = icmp eq i32 %i.next, 379
  br i1 %done, label %exit, label %loop
```

```llvm
; after (%p0 is a+84, %scevgep is new in entry)
  %scevgep = getelementptr i8, ptr %a, i64 1600
loop:
  %p = phi ptr [ %p0, %entry ], [ %p.next, %loop ]
  store i32 1, ptr %p, align 4
  %p.next = getelementptr i8, ptr %p, i64 4
  %lsr_fold_term_cond.replaced_term_cond = icmp eq ptr %p.next, %scevgep
  br i1 %lsr_fold_term_cond.replaced_term_cond, label %exit, label %loop
```

## loop-data-prefetch

Inserts `llvm.prefetch` calls for addresses a few iterations ahead. It only does something on targets that report a prefetch distance and cache line size.

```mermaid
flowchart TD
  A["LoopDataPrefetch::run<br/>LoopDataPrefetch.cpp:195"] --> B{"prefetch distance and cache line size nonzero?"}
  B -->|no| X["no change"]
  B -->|yes| C["LoopDataPrefetch::runOnLoop, innermost only<br/>LoopDataPrefetch.cpp:256"]
  C --> D{"iterations ahead within getMaxPrefetchIterationsAhead?<br/>LoopDataPrefetch.cpp:298"}
  D -->|no| X
  D -->|yes| E{"load or store address is an AddRec?"}
  E -->|yes| F["merge accesses within one cache line"]
  F --> G{"isStrideLargeEnough<br/>LoopDataPrefetch.cpp:136"}
  G -->|yes| H["insert Intrinsic::prefetch of the future address<br/>LoopDataPrefetch.cpp:390"]
  G -->|no| X
```

Iterations ahead is the prefetch distance divided by the loop size in instructions. Stores are considered only if the target enables write prefetching.

Command (the two extra options override the target limits, which otherwise reject this tiny loop): `build/bin/opt -S -mtriple=aarch64 -mcpu=a64fx -min-prefetch-stride=1 -max-prefetch-iters-ahead=100 -passes=loop-data-prefetch pref.ll`

```llvm
; before
loop:
  %i = phi i64 [ 0, %entry ], [ %i.next, %loop ]
  %pb = getelementptr inbounds double, ptr %b, i64 %i
  %v = load double, ptr %pb
  %w = fadd double %v, 1.0
  %pa = getelementptr inbounds double, ptr %a, i64 %i
  store double %w, ptr %pa
```

```llvm
; after (added lines)
  %0 = shl nuw nsw i64 %i, 3
  %1 = add i64 %0, 168
  %scevgep = getelementptr i8, ptr %b, i64 %1
  call void @llvm.prefetch.p0(ptr %scevgep, i32 0, i32 3, i32 1)
```

## loop-instsimplify

Applies InstructionSimplify (folding to an existing value) to the instructions of one loop, iterating until nothing changes.

```mermaid
flowchart TD
  A["simplifyLoopInst<br/>LoopInstSimplify.cpp:42"] --> B["visit blocks in reverse post order"]
  B --> C{"instruction dead?"}
  C -->|yes| D["queue for deletion"]
  C -->|no| E{"simplifyInstruction finds a value?<br/>LoopInstSimplify.cpp:95"}
  E -->|no| B
  E -->|yes| F{"replacementPreservesLCSSAForm<br/>LoopInstSimplify.cpp:96"}
  F -->|no| B
  F -->|yes| G["replace uses, requeue users and PHIs"]
  G --> H["RecursivelyDeleteTriviallyDeadInstructions<br/>LoopInstSimplify.cpp:148"]
  H -->|"more queued"| B
```

It never creates instructions and never changes the control flow graph, so it is cheap to run between other loop passes.

Command `build/bin/opt -S -passes=loop-instsimplify isimp.ll`:

```llvm
; before
  %a = add i32 %x, 0
  %b = mul i32 %a, 1
  %i.next = add i32 %i, %b
```

```llvm
; after
  %i.next = add i32 %i, %x
```

## loop-simplifycfg

Folds branches with constant conditions inside a loop, deletes the dead blocks and merges straight-line blocks.

```mermaid
flowchart TD
  A["simplifyLoopCFG<br/>LoopSimplifyCFG.cpp:726"] --> B{"constantFoldTerminators: option on and single latch?<br/>LoopSimplifyCFG.cpp:672"}
  B -->|yes| C["analyze live blocks and exits<br/>LoopSimplifyCFG.cpp:200"]
  C --> D{"irreducible CFG, nothing to fold, or loop would be destroyed?"}
  D -->|yes| M
  D -->|no| E["handleDeadExits<br/>LoopSimplifyCFG.cpp:354"]
  E --> F["foldTerminators<br/>LoopSimplifyCFG.cpp:499"]
  F --> G["deleteDeadLoopBlocks<br/>LoopSimplifyCFG.cpp:453"]
  G --> M["mergeBlocksIntoPredecessors<br/>LoopSimplifyCFG.cpp:691"]
  B -->|no| M
```

The term folding part is controlled by `-enable-loop-simplifycfg-term-folding` (default true). SCEV is told to forget the loop whenever the CFG changes.

Command `build/bin/opt -S -passes=loop-simplifycfg scfg.ll`:

```llvm
; before
loop:
  %i = phi i32 [ 0, %entry ], [ %i.next, %latch ]
  br i1 false, label %dead, label %live
dead:
  store i32 -1, ptr %p
  br label %latch
live:
  store i32 %i, ptr %p
  br label %latch
latch:
  %i.next = add i32 %i, 1
```

```llvm
; after
loop:
  %i = phi i32 [ 0, %entry ], [ %i.next, %loop ]
  store i32 %i, ptr %p, align 4
  %i.next = add i32 %i, 1
  %c = icmp slt i32 %i.next, %n
  br i1 %c, label %loop, label %exit
```

## guard-widening

A *guard* is a check that deoptimizes (leaves compiled code) if it fails. Because failing early is allowed, the pass ANDs a later guard's condition into an earlier one and deletes the later check.

```mermaid
flowchart TD
  A["GuardWideningImpl::run<br/>GuardWidening.cpp:338"] --> B{"isSupportedGuardInstruction?<br/>GuardWidening.cpp:329"}
  B -->|no| X["no change"]
  B -->|yes| C["eliminateInstrViaWidening over dominating guards<br/>GuardWidening.cpp:373"]
  C --> D["computeWideningScore<br/>GuardWidening.cpp:456"]
  D --> E{"checks can be hoisted to that point?<br/>canBeHoistedTo GuardWidening.cpp:560"}
  E -->|no| X
  E -->|yes| F{"score legal: rejects an unprofitable move into a hotter block"}
  F -->|no| X
  F -->|yes| G["widen the dominating guard, set later condition to true, remove it"]
```

The function form returns early if the module uses no guard or widenable condition intrinsics, so it is a no-op for ordinary C and C++.

Command `build/bin/opt -S -passes=guard-widening gw.ll`:

```llvm
; before
  call void (i1, ...) @llvm.experimental.guard(i1 %c1) [ "deopt"() ]
  store i32 0, ptr %p
  call void (i1, ...) @llvm.experimental.guard(i1 %c2) [ "deopt"() ]
```

```llvm
; after
  %c2.gw.fr = freeze i1 %c2
  %wide.chk = and i1 %c1, %c2.gw.fr
  call void (i1, ...) @llvm.experimental.guard(i1 %wide.chk) [ "deopt"() ]
  store i32 0, ptr %p, align 4
```

## canon-freeze

A `freeze` turns an undefined or poison value into some fixed value. A freeze on an induction variable hides it from SCEV, so this pass moves the freezing to the start value and step, outside the loop.

```mermaid
flowchart TD
  A["CanonicalizeFreezeInLoopsImpl::run<br/>CanonicalizeFreezeInLoops.cpp:137"] --> B{"loop in simplified form?"}
  B -->|no| X["no change"]
  B -->|yes| C{"header PHI is an induction<br/>isInductionPHI CanonicalizeFreezeInLoops.cpp:146"}
  C -->|no| X
  C -->|yes| D{"step is add, sub or mul and step value is outside the loop?"}
  D -->|no| X
  D -->|yes| E{"a freeze uses the PHI or the step?"}
  E -->|no| X
  E -->|yes| F["dropPoisonGeneratingFlags on the step<br/>CanonicalizeFreezeInLoops.cpp:193"]
  F --> G["InsertFreezeAndForgetFromSCEV on start and step<br/>CanonicalizeFreezeInLoops.cpp:117"]
  G --> H["delete the old freeze"]
```

Command `build/bin/opt -S -passes=canon-freeze canon.ll`:

```llvm
; before
loop:
  %i = phi i32 [ %init, %entry ], [ %i.next, %loop ]
  %i.fr = freeze i32 %i
  call void @use(i32 %i.fr)
  %i.next = add nsw i32 %i, %step
```

```llvm
; after
entry:
  %step.frozen = freeze i32 %step
  %init.frozen = freeze i32 %init
loop:
  %i = phi i32 [ %init.frozen, %entry ], [ %i.next, %loop ]
  call void @use(i32 %i)
  %i.next = add i32 %i, %step.frozen
```

## loop-idiom-vectorize

Matches two exact loop shapes, a byte-by-byte mismatch search and a find-first-byte search, and replaces them with predicated vector code guarded by runtime page checks.

```mermaid
flowchart TD
  A["LoopIdiomVectorize::run<br/>LoopIdiomVectorize.cpp:190"] --> B{"enabled, not optsize, hints allow, has preheader?"}
  B -->|no| X["no change"]
  B -->|yes| C{"recognizeByteCompare<br/>LoopIdiomVectorize.cpp:259"}
  C -->|match| D["transformByteCompare<br/>LoopIdiomVectorize.cpp:888"]
  D --> E["expandFindMismatch emits vector and scalar paths<br/>LoopIdiomVectorize.cpp:637"]
  C -->|no| F{"recognizeFindFirstByte<br/>LoopIdiomVectorize.cpp:960"}
  F -->|match| G["transformFindFirstByte<br/>LoopIdiomVectorize.cpp:1401"]
  F -->|no| X
```

Both matchers require scalable vectors and a known minimum page size, so that reading ahead cannot fault into the next page. The shapes are strict: the byte compare loop must have exactly two blocks.

Command `build/bin/opt -S -mtriple=aarch64 -mattr=+sve -passes=loop-idiom-vectorize vec.ll`:

```llvm
; before
while.cond:
  %len.addr = phi i32 [ %len, %entry ], [ %inc, %while.body ]
  %inc = add i32 %len.addr, 1
  %cmp.not = icmp eq i32 %inc, %n
  br i1 %cmp.not, label %while.end, label %while.body
while.body:
  %idxprom = zext i32 %inc to i64
  %arrayidx = getelementptr inbounds i8, ptr %a, i64 %idxprom
  %0 = load i8, ptr %arrayidx
  %arrayidx2 = getelementptr inbounds i8, ptr %b, i64 %idxprom
  %1 = load i8, ptr %arrayidx2
  %cmp.not2 = icmp eq i8 %0, %1
  br i1 %cmp.not2, label %while.cond, label %while.end
```

```llvm
; after, vector loop only
mismatch_vec_loop:
  %23 = call <vscale x 16 x i8> @llvm.masked.load.nxv16i8.p0(ptr align 1 %22, <vscale x 16 x i1> %mismatch_vec_loop_pred, <vscale x 16 x i8> zeroinitializer)
  %25 = call <vscale x 16 x i8> @llvm.masked.load.nxv16i8.p0(ptr align 1 %24, <vscale x 16 x i1> %mismatch_vec_loop_pred, <vscale x 16 x i8> zeroinitializer)
  %26 = icmp ne <vscale x 16 x i8> %23, %25
```

## Relevance to predictive commoning

Mostly indirect. `canon-freeze` and `loop-term-fold` show how to inspect header PHIs with SCEV and how to keep poison rules right when adding new uses. `loop-bound-split` and `irce` show how to peel or clone iteration ranges, which a commoning pass needs if the first iterations must load for real. `loop-data-prefetch` shows grouping of loads by constant SCEV distance, the same first step predictive commoning takes.
