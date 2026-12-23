# NewGVN

NewGVN is a from-scratch rewrite of [GVN](gvn.md). Instead of looking for an earlier copy of each instruction, it sorts all values into **congruence classes** (sets of values proven always equal), starting from the optimistic assumption that everything is equal and splitting classes until nothing changes. It uses [MemorySSA](../analysis/memory-ssa.md) for loads and stores. It is **off by default** and does **no PRE**: it never inserts a new load.

| Item | Value |
|---|---|
| `opt` name | `newgvn` ([`NewGVNPass`](../../llvm/lib/Passes/PassRegistry.def#L507)) |
| Entry point | [`NewGVNPass::run`](../../llvm/lib/Transforms/Scalar/NewGVN.cpp#L4219), then [`NewGVN::runGVN`](../../llvm/lib/Transforms/Scalar/NewGVN.cpp#L3420) |
| Main file | `llvm/lib/Transforms/Scalar/NewGVN.cpp` |
| Kind | Function pass |
| Default pipeline | Not in the default pipeline. With [`enable-newgvn`](../../llvm/lib/Passes/PassesOptions.td#L71) (default false) it replaces GVN at [`NewGVNPass`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L662) and, for full LTO, [`NewGVNPass`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L2210) |

## Diagram 1: High-level architecture

```mermaid
flowchart TD
  P["NewGVNPass::run<br/>NewGVN.cpp:4219"] --> R["runGVN<br/>NewGVN.cpp:3420"]
  R --> IT["iterateTouchedInstructions<br/>NewGVN.cpp:3357<br/>analysis phase"]
  R --> EL["eliminateInstructions<br/>NewGVN.cpp:3804<br/>rewrite phase"]
  IT -.-> TI["TouchedInstructions<br/>NewGVN.cpp:614<br/>worklist bit vector"]
  IT -.-> EC["ExpressionToClass<br/>NewGVN.cpp:588"]
  IT -.-> VC["ValueToClass<br/>NewGVN.cpp:499"]
  EC -.-> CC["CongruenceClass<br/>NewGVN.cpp:277<br/>leader plus members"]
  VC -.-> CC
  EL -.-> CC
  IT -.-> RT["RealToTemp<br/>NewGVN.cpp:519<br/>pending phi-of-ops PHIs"]
  EL -.-> DS["ValueDFSStack<br/>NewGVN.cpp:3724"]
```

Solid = direct call. Dashed = data used by that phase, or data pointing at other data.

The important design point is the split into two phases. The analysis phase only builds classes; it does not replace any program value (temporary clones are inserted and removed again). The rewrite phase then walks each class and lets dominating members replace dominated ones. The *leader* of a class is the member chosen to represent it. All values start in one class called TOP; anything still there at the end is unreachable or dead.

## Diagram 2: Execution flow

```mermaid
flowchart TD
  A["initializeCongruenceClasses<br/>NewGVN.cpp:3446"] -.->|then| B["iterateTouchedInstructions<br/>NewGVN.cpp:3463"]
  B --> MP["valueNumberMemoryPhi<br/>NewGVN.cpp:3407"]
  B --> VI["valueNumberInstruction<br/>NewGVN.cpp:3409"]
  VI --> SE["performSymbolicEvaluation<br/>NewGVN.cpp:3096"]
  SE --> LE["performSymbolicLoadEvaluation<br/>NewGVN.cpp:1986"]
  VI --> PO["makePossiblePHIOfOps<br/>NewGVN.cpp:3103"]
  VI --> CF["performCongruenceFinding<br/>NewGVN.cpp:3120"]
  CF --> MV["moveValueToNewCongruenceClass<br/>NewGVN.cpp:2405"]
  CF --> MU["markUsersTouched<br/>NewGVN.cpp:2409"]
  MU -.->|"re-queues users"| B
  VI --> OE["processOutgoingEdges, for terminators<br/>NewGVN.cpp:3129"]
  B -.->|"when nothing is touched"| E["eliminateInstructions<br/>NewGVN.cpp:3468"]
```

Solid = direct call. Dashed = ordering, or an effect through the worklist.

*Symbolic evaluation* turns an instruction into an `Expression`: an opcode plus the **leaders** of its operands. Two instructions with equal expressions land in the same class. When an instruction changes class, only its users are re-queued, which is what the file header calls the "sparse" formulation. Blocks start unreachable and become reachable only when a branch to them is evaluated, so constant branches are folded into the reasoning.

## Diagram 3: Decision flow

### 3a. What makes two loads congruent

```mermaid
flowchart TD
  A{"isSimple: not volatile, not atomic<br/>NewGVN.cpp:1531"} -->|no| X["own unique class"]
  A -->|yes| B["address leader:<br/>lookupOperandLeader<br/>NewGVN.cpp:1534"]
  B --> C["getClobberingMemoryAccess<br/>NewGVN.cpp:1540"]
  C --> D{"clobber is a MemoryDef giving a known constant?<br/>performSymbolicLoadCoercion<br/>NewGVN.cpp:1553"}
  D -->|yes| K["constant expression"]
  D -->|no| L["createLoadExpression<br/>NewGVN.cpp:1559"]
  L --> M{"same address leader, type,<br/>and memory leader as another load or store?<br/>equalsLoadStoreHelper NewGVN.cpp:895"}
  M -->|yes| Y["same class"]
  M -->|no| N["new class"]
```

Arrows are control flow.

A load is identified by "which address" and "which memory state". Stores use the same key, so a load of a just-stored address joins the store's class and gets the stored value. The memory state comes from the MemorySSA walker, so unrelated stores in between are skipped.

### 3b. Phi-of-ops: the only way a value crosses a backedge

*Phi-of-ops* turns "operation on a PHI" into "PHI of the operation's results", if those results already exist in each predecessor.

```mermaid
flowchart TD
  A{"instruction directly uses a PHI<br/>PHINodeUses NewGVN.cpp:3102"} -->|no| X["no phi-of-ops"]
  A -->|yes| B{"okayForPHIOfOps: binary op, select,<br/>compare or load NewGVN.cpp:2697"}
  B -->|no| X
  B -->|yes| C{"isCycleFree<br/>NewGVN.cpp:2706"}
  C -->|no| X
  C -->|yes| D{"load defined by non-MemoryPhi in own block?<br/>getDefiningAccess NewGVN.cpp:2716"}
  D -->|yes| X
  D -->|no| E{"every reachable predecessor:<br/>findLeaderForInst finds a dominating value<br/>NewGVN.cpp:2798"}
  E -->|"any missing"| X
  E -->|"all found"| F["performSymbolicPHIEvaluation,<br/>PHI phiofops if needed NewGVN.cpp:2826"]
```

Arrows are control flow.

Two of these checks matter for loops. The instruction must use the PHI **directly**, and `getelementptr` is not in the accepted list, so a load of `gep %a, %i` never qualifies. And *every* predecessor must already have the value: where GVN's PRE would insert a load in the preheader, NewGVN gives up.

## Diagram 4: Dependencies

```mermaid
flowchart LR
  N["NewGVNPass::run<br/>NewGVN.cpp:4219"]
  N --> AC["AssumptionAnalysis<br/>NewGVN.cpp:4223"]
  N --> DT["DominatorTreeAnalysis<br/>NewGVN.cpp:4224"]
  N --> TL["TargetLibraryAnalysis<br/>NewGVN.cpp:4225"]
  N --> AA["AAManager<br/>NewGVN.cpp:4226"]
  N --> MS["MemorySSAAnalysis<br/>NewGVN.cpp:4227"]
  N -.-> PI["PredicateInfo<br/>NewGVN.cpp:643"]
  N -.-> VC["VNCoercion: analyzeLoadFromClobberingStore<br/>NewGVN.cpp:1461"]
```

Solid = analysis requested from the pass manager. Dashed = utility used inside.

`PredicateInfo` adds copies of values below branches, so that inside `if (x == 5)` the copy of `x` can be proven equal to 5. LoopInfo and MemDep are not used. If anything changed, only the [dominator tree](../analysis/dominator-tree.md) is preserved ([`PreservedAnalyses`](../../llvm/lib/Transforms/Scalar/NewGVN.cpp#L4233)); MemorySSA and loop info have to be recomputed by whoever needs them next.

## Diagram 5: IR transformation

### 5a. Congruence classes

Command: `build/bin/opt -S -passes=newgvn basic.ll` (real output, `; preds` comments trimmed).

```llvm
; BEFORE
define i32 @congruence(ptr %p, ptr noalias %q, i32 %x, i32 %y, i1 %c) {
entry:
  %a = add i32 %x, %y
  %v1 = load i32, ptr %p, align 4
  br i1 %c, label %then, label %else
then:
  store i32 %a, ptr %q, align 4
  br label %join
else:
  br label %join
join:
  %b = phi i32 [ %x, %then ], [ %y, %else ]
  %b2 = phi i32 [ %x, %then ], [ %y, %else ]
  %a2 = add i32 %y, %x
  %v2 = load i32, ptr %p, align 4
  %d = sub i32 %b, %b2
  %r1 = add i32 %a2, %v2
  %r = add i32 %r1, %d
  %r2 = add i32 %r, %v1
  ret i32 %r2
}
```

```llvm
; AFTER
entry:
  %a = add i32 %x, %y
  %v1 = load i32, ptr %p, align 4
  br i1 %c, label %then, label %else
then:
  store i32 %a, ptr %q, align 4
  br label %join
else:
  br label %join
join:
  %r1 = add i32 %a, %v1
  %r2 = add i32 %r1, %v1
  ret i32 %r2
}
```

`%a2` joined `%a` (operand order does not matter). `%v2` joined `%v1`: same address, and the MemorySSA walker looked past the store to the `noalias` `%q`. `%b` and `%b2` were equal, so `%d` became 0 and the add of 0 vanished.

### 5b. A loop: when it carries a load, and when it does not

Command: `build/bin/opt -S -passes=newgvn ptriv.ll`. This input uses a **pointer** PHI and already loads `*%a` before the loop. Trimmed to the changed lines:

```llvm
; BEFORE
entry:
  %first = load i32, ptr %a, align 4
  br label %loop
loop:
  %p = phi ptr [ %a, %entry ], [ %p1, %loop ]
  %l0 = load i32, ptr %p, align 4
  %p1 = getelementptr inbounds i32, ptr %p, i64 1
  %l1 = load i32, ptr %p1, align 4
```

```llvm
; AFTER
loop:
  %phiofops = phi i32 [ %first, %entry ], [ %l1, %loop ]
  %p = phi ptr [ %a, %entry ], [ %p1, %loop ]
  %p1 = getelementptr inbounds i32, ptr %p, i64 1
  %l1 = load i32, ptr %p1, align 4
```

```mermaid
flowchart LR
  F["first = load a[0], already present"] --> PH["phiofops"]
  L1["l1 = load of p1"] -.->|"next iteration"| PH
  PH --> U["users of old l0"]
```

Solid = value flows within an iteration or from entry. Dashed = value carried over the backedge.

| Input (loads per iteration) | `newgvn` | `gvn` |
|---|---|---|
| Pointer PHI, `*%a` already loaded in entry | 2 to 1 | 2 to 1 |
| Pointer PHI, nothing loaded in entry | 2 (no change) | 2 to 1 |
| `a[i]`, `a[i+1]`, `a[i+2]` with integer index | 3 (no change) | 3 to 2 |
| Same, with `a[0]` already loaded in entry | 3 (no change) | 3 to 2 |

The second row fails for lack of PRE, the last two because the load uses a `getelementptr` rather than the PHI itself.

## Relevance to predictive commoning

Low in practice, since the pass is not in the default pipeline.

- **Do not rely on it for cleanup of loop-carried loads.** If someone builds with NewGVN enabled, the distance-1 commoning that GVN performs on `a[i]`, `a[i+1]` disappears, so a predictive commoning pass matters more there.
- **Congruence is a good model for grouping**: "same address, same memory state" is what a chain needs too, with SCEV distance added on top.
- It can clean up duplicate PHIs that your pass creates, as `%b` and `%b2` show.
- Source comments warn that phi-of-ops "can result in correctness issues" ([`enable-phi-of-ops`](../../llvm/lib/Transforms/Scalar/ScalarOptions.td#L494)).

## Key source locations

| Function | Role |
|---|---|
| [`NewGVNPass::run`](../../llvm/lib/Transforms/Scalar/NewGVN.cpp#L4219) | Fetch analyses, run, preserve only the dominator tree |
| [`runGVN`](../../llvm/lib/Transforms/Scalar/NewGVN.cpp#L3420) | Number instructions, iterate, eliminate, delete |
| [`iterateTouchedInstructions`](../../llvm/lib/Transforms/Scalar/NewGVN.cpp#L3357) | Worklist loop until nothing is touched |
| [`valueNumberInstruction`](../../llvm/lib/Transforms/Scalar/NewGVN.cpp#L3090) | Evaluate one instruction and place it in a class |
| [`performSymbolicEvaluation`](../../llvm/lib/Transforms/Scalar/NewGVN.cpp#L1958) | Instruction to `Expression` |
| [`performSymbolicLoadEvaluation`](../../llvm/lib/Transforms/Scalar/NewGVN.cpp#L1526) | Load to expression, through MemorySSA |
| [`performSymbolicPHIEvaluation`](../../llvm/lib/Transforms/Scalar/NewGVN.cpp#L1730) | Simplify PHIs with equal inputs |
| [`makePossiblePHIOfOps`](../../llvm/lib/Transforms/Scalar/NewGVN.cpp#L2695) | Try to turn op-of-PHI into PHI-of-ops |
| [`findPHIOfOpsLeader`](../../llvm/lib/Transforms/Scalar/NewGVN.cpp#L3773) | Find an existing value usable in a predecessor |
| [`performCongruenceFinding`](../../llvm/lib/Transforms/Scalar/NewGVN.cpp#L2337) | Move a value to its class, re-queue users |
| [`eliminateInstructions`](../../llvm/lib/Transforms/Scalar/NewGVN.cpp#L3804) | Replace dominated members, remove dead stores |
