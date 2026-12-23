# Must-execute analysis (LoopSafetyInfo and MustBeExecutedContextExplorer)

Answers "if the loop (or a program point) is reached, is this instruction certain to run?". Passes need it before moving something that can fault or trap, such as a load, to a place where it runs unconditionally. It never changes IR.

| Item | Value |
|---|---|
| `opt -passes=` name | `print<must-execute>` (also `print<must-be-executed-contexts>`) |
| Entry points | no analysis result; passes construct [`SimpleLoopSafetyInfo`](../../llvm/include/llvm/Analysis/MustExecute.h#L109) or [`ICFLoopSafetyInfo`](../../llvm/include/llvm/Analysis/MustExecute.h#L134) |
| Main files | `llvm/lib/Analysis/MustExecute.cpp`, `llvm/include/llvm/Analysis/MustExecute.h` |
| Kind | helper classes per loop; printer is a function pass |
| In -O2/-O3 | used inside passes such as [LICM](../transforms/licm.md), added at [`LICMPass`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L599) in the -O2/-O3 function simplification pipeline |

Terms: an instruction has **implicit control flow** (ICF) if it might not pass control to the next one (it may throw, exit or never return). **Must-execute** here means "executes whenever the loop is entered", on the first iteration.

## Diagram 1: High-level architecture

```mermaid
flowchart TD
  B["LoopSafetyInfo<br/>MustExecute.h:58"]
  S["SimpleLoopSafetyInfo<br/>MustExecute.h:109"] -.->|"derives"| B
  I["ICFLoopSafetyInfo<br/>MustExecute.h:134"] -.->|"derives"| B
  B -->|"allLoopPathsLeadToBlock"| P["CFG path proof<br/>MustExecute.cpp:212"]
  I --> T["ICF: first may-throw instruction per block"]
  I --> W["MW: first memory write per block"]
  E["MustBeExecutedContextExplorer<br/>MustExecute.h:383"] -->|"separate machinery"| C["walk forward and backward from an instruction"]
```

*Solid: verified use. Dashed: inheritance.*

There are two unrelated tools. `LoopSafetyInfo` is loop based and used by transforms. The explorer collects all instructions that must run together with a given one, and in `lib/Transforms` only the Attributor uses it ([`MustBeExecutedContextExplorer`](../../llvm/lib/Transforms/IPO/Attributor.cpp#L1048)).

`Simple` only knows whether *any* block in the loop may leave abnormally. `ICF` tracks the exact instructions, so it is more precise, at the price that a pass moving code must call [`insertInstructionTo`](../../llvm/lib/Analysis/MustExecute.cpp#L94) and [`removeInstruction`](../../llvm/lib/Analysis/MustExecute.cpp#L100).

## Diagram 2: Execution flow

```mermaid
sequenceDiagram
  participant P as Client pass (LICM)
  participant I as ICFLoopSafetyInfo
  participant B as LoopSafetyInfo
  P->>I: construct(L), computeLoopSafetyInfo
  P->>I: isGuaranteedToExecute(Inst, DT)
  I->>I: ICF.isDominatedByICFIFromSameBlock(Inst)
  I->>B: allLoopPathsLeadToBlock(block, DT)
  B->>B: collectTransitivePredecessors
  B->>B: check side exits of each predecessor
  B->>B: CanProveNotTakenFirstIteration
  B-->>P: true or false (cached per block)
```

LICM creates an [`ICFLoopSafetyInfo`](../../llvm/lib/Transforms/Scalar/LICM.cpp#L221) and asks before hoisting in [`isSafeToExecuteUnconditionally`](../../llvm/lib/Transforms/Scalar/LICM.cpp#L1459): either the instruction is safe to speculate, or it must be guaranteed to execute.

## Diagram 3: Decision flow

[`ICFLoopSafetyInfo::isGuaranteedToExecute`](../../llvm/lib/Analysis/MustExecute.cpp#L305):

```mermaid
flowchart TD
  A{"may-throw instruction earlier in the same block?"} -->|yes| N["false"]
  A -->|no| H{"block is the loop header?"}
  H -->|yes| Y["true"]
  H -->|no| P["collect loop predecessors of the block"]
  P --> L{"set contains a latch?"}
  L -->|yes| N
  L -->|no| Q["next predecessor"]
  Q --> T{"it may throw?"}
  T -->|yes| N
  T -->|no| D{"dominated by the block?"}
  D -->|yes| M{"more predecessors?"}
  D -->|no| S{"a successor outside block and set?"}
  S -->|no| M
  S -->|yes| X{"is it outside the loop and provably<br/>not taken on iteration 1?"}
  X -->|yes| M
  X -->|no| N
  M -->|yes| Q
  M -->|no| Y
```

*Solid arrows are control flow. Every predecessor must pass.*

A latch among the predecessors means an iteration can finish without visiting the block. The first-iteration proof ([`CanProveNotTakenFirstIteration`](../../llvm/lib/Analysis/MustExecute.cpp#L122)) is narrow: a constant condition, or a compare of a header PHI that simplifies using its start value. It does not use SCEV (see the TODO there).

[`SimpleLoopSafetyInfo::isGuaranteedToExecute`](../../llvm/lib/Analysis/MustExecute.cpp#L287) differs for the header: if the header may throw, only its first non-PHI instruction is accepted.

The printer's [`isMustExecuteIn`](../../llvm/lib/Analysis/MustExecute.cpp#L337) reports the union of `SimpleLoopSafetyInfo` and [`isGuaranteedToExecuteForEveryIteration`](../../llvm/lib/Analysis/ValueTracking.cpp#L6904) (header instructions reached without possible abnormal exit). Its own comment says no real caller gets that combined power.

## Diagram 4: Dependencies

```mermaid
flowchart LR
  DT["DominatorTree"] -.-> M["LoopSafetyInfo"]
  LI["Loop"] -.-> M
  VT["isGuaranteedToTransferExecutionToSuccessor"] -.-> M
  M -.-> LICM["LICM"]
  M -.-> IDIOM["LoopIdiomRecognize"]
  M -.-> UNSW["SimpleLoopUnswitch"]
  M -.-> VEC["LoopVectorizationLegality"]
```

*All dashed: data or client dependencies.*

Other direct users: [`SimpleLoopSafetyInfo`](../../llvm/lib/Transforms/Scalar/LoopIdiomRecognize.cpp#L329) in loop idiom recognition and [`ICFLoopSafetyInfo`](../../llvm/lib/Transforms/Vectorize/LoopVectorizationLegality.cpp#L1977) in the vectorizer, to prove an early-exit load runs. These objects are not cached by the pass manager, so nothing is preserved or invalidated; they go stale if you change the loop without telling them. LICM also uses [`doesNotWriteMemoryBefore`](../../llvm/lib/Analysis/MustExecute.cpp#L330) for guards and `invariant.start`.

## Diagram 5: IR in, analysis result out

`scratchpad/ir/an/me2.ll`:

```llvm
declare void @may_throw() memory(none)
declare void @use(i32) memory(inaccessiblemem: write) nounwind willreturn

define void @me2(ptr %p, ptr %q, i32 %n) {
entry:
  br label %loop
loop:
  %i = phi i32 [ 0, %entry ], [ %i.next, %loop ]
  %a = load i32, ptr %p, align 4
  call void @use(i32 %a)
  call void @may_throw()
  %b = load i32, ptr %q, align 4
  call void @use(i32 %b)
  %i.next = add i32 %i, 1
  %cmp = icmp slt i32 %i.next, %n
  br i1 %cmp, label %loop, label %exit
exit:
  ret void
}
```

`build/bin/opt -disable-output -passes='print<must-execute>' me2.ll` (loop block):

```llvm
  %i = phi i32 [ 0, %entry ], [ %i.next, %loop ] ; (mustexec in: loop)
  %a = load i32, ptr %p, align 4 ; (mustexec in: loop)
  call void @use(i32 %a) ; (mustexec in: loop)
  call void @may_throw() ; (mustexec in: loop)
  %b = load i32, ptr %q, align 4
```

What a client does with it, `build/bin/opt -S -passes='loop-mssa(licm)' me2.ll`:

```llvm
entry:
  %a = load i32, ptr %p, align 4
  br label %loop
loop:
  %i = phi i32 [ 0, %entry ], [ %i.next, %loop ]
  call void @use(i32 %a)
  call void @may_throw()
  %b = load i32, ptr %q, align 4
```

```mermaid
flowchart LR
  A["load p before may_throw<br/>guaranteed"] --> H["hoisted to entry"]
  B["load q after may_throw<br/>not guaranteed"] --> S["stays in loop"]
```

Both loads have invariant addresses and nothing in the loop writes them. Only `%a` can move: if `may_throw` leaves the function, `%q` was never dereferenced, so loading it early could introduce a fault.

## Relevance to predictive commoning

- The new preheader loads run unconditionally. Require each original load to be guaranteed to execute, or prove the address dereferenceable ([`isDereferenceableAndAlignedInLoop`](../../llvm/lib/Analysis/Loads.cpp#L314)).
- Guaranteed on the first iteration is not the same as "every iteration": a load under an `if` cannot feed a PHI. Require it to dominate the latch too.
- A load after a possibly throwing call in the body is the classic reject case, as `%b` shows.
- Use `ICFLoopSafetyInfo` and keep it updated as you insert and erase instructions.

## Key source locations

| Function | Location | Role |
|---|---|---|
| `SimpleLoopSafetyInfo::computeLoopSafetyInfo` | [`computeLoopSafetyInfo`](../../llvm/lib/Analysis/MustExecute.cpp#L55) | does the header or any block throw |
| `ICFLoopSafetyInfo::computeLoopSafetyInfo` | [`computeLoopSafetyInfo`](../../llvm/lib/Analysis/MustExecute.cpp#L81) | reset tracking |
| `allLoopPathsLeadToBlock` | [`allLoopPathsLeadToBlock`](../../llvm/lib/Analysis/MustExecute.cpp#L212) | cached path proof |
| `allLoopPathsLeadToBlockImpl` | [`allLoopPathsLeadToBlockImpl`](../../llvm/lib/Analysis/MustExecute.cpp#L226) | the proof itself |
| `collectTransitivePredecessors` | [`collectTransitivePredecessors`](../../llvm/lib/Analysis/MustExecute.cpp#L180) | blocks on paths from header |
| `doesNotWriteMemoryBefore` | [`doesNotWriteMemoryBefore`](../../llvm/lib/Analysis/MustExecute.cpp#L311) | no earlier write in iteration |
| `MustExecutePrinterPass::run` | [`run`](../../llvm/lib/Analysis/MustExecute.cpp#L915) | printer |
| `getMustBeExecutedNextInstruction` | [`getMustBeExecutedNextInstruction`](../../llvm/lib/Analysis/MustExecute.cpp#L632) | explorer forward step |
