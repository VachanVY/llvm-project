# SimplifyCFG (control-flow graph cleanup)

SimplifyCFG simplifies the *control-flow graph* (CFG: blocks and the jumps between them): it deletes unreachable blocks, merges straight-line blocks, turns small branches into `select` instructions, and hoists or sinks duplicated code. It works on one block at a time and repeats until nothing changes.

| | |
|---|---|
| `opt -passes=` | `simplifycfg<...options>` |
| Entry point | [`SimplifyCFGPass::run`](../../llvm/lib/Transforms/Scalar/SimplifyCFGPass.cpp#L293) |
| Main files | `Scalar/SimplifyCFGPass.cpp` (driver), `Utils/SimplifyCFG.cpp` (rewrites) |
| Kind | function |
| Default pipeline | many times, for example [`SimplifyCFGPass`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L551) early, with hoist and sink on at [`SimplifyCFGPass`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L709) |

## Diagram 1: High-level architecture

```mermaid
flowchart TD
  P["SimplifyCFGPass::run<br/>SimplifyCFGPass.cpp:293"] --> F["simplifyFunctionCFG<br/>SimplifyCFGPass.cpp:208"]
  F --> U["removeUnreachableBlocks<br/>SimplifyCFGPass.cpp:212"]
  F --> T["tailMergeBlocksWithSimilarFunctionTerminators<br/>SimplifyCFGPass.cpp:116"]
  F --> I["iterativelySimplifyCFG<br/>SimplifyCFGPass.cpp:172"]
  I --> S["llvm::simplifyCFG<br/>SimplifyCFG.cpp:9171"]
  S --> O["SimplifyCFGOpt::simplifyOnce<br/>SimplifyCFG.cpp:9069"]
  O --> CB["simplifyCondBranch<br/>SimplifyCFG.cpp:8712"]
  O --> UB["simplifyUncondBranch<br/>SimplifyCFG.cpp:8570"]
  O --> SW["simplifySwitch<br/>SimplifyCFG.cpp:8369"]
```

Solid arrows are direct calls.

`llvm::simplifyCFG` is also a utility that other passes call on a single block. `SimplifyCFGOptions` decides which riskier rewrites are allowed at each point in the pipeline.

## Diagram 2: Execution flow

```mermaid
sequenceDiagram
  participant D as iterativelySimplifyCFG
  participant O as simplifyOnce
  D->>D: FindFunctionBackedges, record loop headers
  loop while something changed
    D->>O: each block
    O->>O: DeleteDeadBlock if unreachable
    O->>O: ConstantFoldTerminator, duplicate PHIs
    O->>O: MergeBlockIntoPredecessor
    O->>O: sinkCommonCodeFromPredecessors
    O->>O: foldTwoEntryPHINode
    O->>O: dispatch on terminator opcode
  end
```

The order matters: cheap cleanups come first, and a success often returns at once so the block is revisited in its new shape.

Inside `simplifyCondBranch`, after other folds:

```mermaid
flowchart LR
  C["simplifyCondBranch<br/>SimplifyCFG.cpp:8712"] --> H["hoistCommonCodeFromSuccessors<br/>SimplifyCFG.cpp:1824"]
  C --> S["speculativelyExecuteBB<br/>SimplifyCFG.cpp:3188"]
  C --> K["foldCondBranchOnValueKnownInPredecessor<br/>SimplifyCFG.cpp:3788"]
```

Solid arrows are direct calls.

## Diagram 3: Decision flow

Turning a small `if` block into straight-line code (*speculation*: running it even when the condition is false):

```mermaid
flowchart TD
  A["speculativelyExecuteBB<br/>SimplifyCFG.cpp:3188"] --> B{"SpeculateBlocks on"}
  B -->|no| X["reject"]
  B -->|yes| C{"isProfitableToSpeculate<br/>SimplifyCFG.cpp:3129"}
  C -->|predictably skipped| X
  C -->|yes| N{"at most one speculated instruction<br/>SpeculatedInstructions &gt; 1 SimplifyCFG.cpp:3255"}
  N -->|more| X
  N -->|ok| D{"isSafeToSpeculativelyExecute or safe store<br/>SimplifyCFG.cpp:3261"}
  D -->|no| X
  D -->|yes| E{"instruction and select cost within budget<br/>PHINodeFoldingThreshold :3196"}
  E -->|no| X
  E -->|yes| F["move instruction up, add select"]
```

Hoisting common code:

```mermaid
flowchart TD
  A["hoistCommonCodeFromSuccessors<br/>SimplifyCFG.cpp:1824"] --> B{"successors have only this predecessor"}
  B -->|no| X["reject"]
  B -->|yes| C{"HoistCommonInsts option"}
  C -->|off| D["only if all instructions match"]
  C -->|on| E["hoist identical instructions in order"]
```

Arrows are control flow.

A load may only be speculated if it cannot trap (for example, a known-dereferenceable pointer). Only one instruction is speculated here (loads and stores covered by conditional faulting are counted separately). The default budget is 2 basic-instruction costs; folding a two-entry PHI into a `select` defaults to 4, plus the branch mispredict penalty when the branch is marked unpredictable and `speculate-unpredictables` is on. Stores can only be speculated in the narrow case accepted by [`isSafeToSpeculateStore`](../../llvm/lib/Transforms/Utils/SimplifyCFG.cpp#L3002). With `NeedCanonicalLoop` (default on) it avoids removing blocks in ways that would break loop shape.

## Diagram 4: Dependencies

```mermaid
flowchart LR
  TTI["TargetIRAnalysis"] -.-> P["SimplifyCFGPass<br/>SimplifyCFGPass.cpp:293"]
  AC["AssumptionAnalysis"] -.-> P
  P -.-> I["iterativelySimplifyCFG<br/>SimplifyCFGPass.cpp:172"]
  I --> B["FindFunctionBackedges<br/>SimplifyCFGPass.cpp:178"]
  P --> R["renumberBlocks<br/>SimplifyCFGPass.cpp:300"]
  P --> N["preserves none when changed<br/>SimplifyCFGPass.cpp:301"]
```

Dashed arrows are analyses requested by the pass; solid arrows are calls or results.

It does not use the dominator tree or loop information in this pass; loop headers are approximated by back-edge targets. Any change invalidates all analyses.

## Diagram 5: IR transformation

Commands: `build/bin/opt -passes=simplifycfg -S in.ll` and `build/bin/opt -passes='simplifycfg<sink-common-insts;hoist-common-insts>' -S in.ll`.

Default options, before:

```llvm
define i32 @sel(i1 %c, i32 %a, i32 %b) {
entry:
  br i1 %c, label %then, label %end
then:
  %x = add i32 %a, %b
  br label %end
end:
  %r = phi i32 [ %x, %then ], [ %a, %entry ]
  ret i32 %r
}

define i32 @cond_load(i1 %c, ptr %p) {
entry:
  br i1 %c, label %then, label %end
then:
  %x = load i32, ptr %p, align 4
  br label %end
end:
  %r = phi i32 [ %x, %then ], [ 0, %entry ]
  ret i32 %r
}
```

After: `@sel` becomes branch-free, `@cond_load` is unchanged because the load might trap.

```llvm
define i32 @sel(i1 %c, i32 %a, i32 %b) {
entry:
  %x = add i32 %a, %b
  %spec.select = select i1 %c, i32 %x, i32 %a
  ret i32 %spec.select
}
```

Hoist and sink, before:

```llvm
define void @sink(i1 %c, ptr %p) {
entry:
  br i1 %c, label %then, label %else
then:
  store i32 1, ptr %p, align 4
  br label %end
else:
  store i32 2, ptr %p, align 4
  br label %end
end:
  ret void
}

define i32 @hoist(i1 %c, ptr %p, i32 %a) {
entry:
  br i1 %c, label %then, label %else
then:
  %l = load i32, ptr %p, align 4
  %x = add i32 %l, %a
  br label %end
else:
  %r = load i32, ptr %p, align 4
  %y = mul i32 %r, 3
  br label %end
end:
  %v = phi i32 [ %x, %then ], [ %y, %else ]
  ret i32 %v
}
```

With both options on (default options leave these two functions unchanged):

```llvm
define void @sink(i1 %c, ptr %p) {
entry:
  %. = select i1 %c, i32 1, i32 2
  store i32 %., ptr %p, align 4
  ret void
}

define i32 @hoist(i1 %c, ptr %p, i32 %a) {
entry:
  %l = load i32, ptr %p, align 4
  %x = add i32 %l, %a
  %y = mul i32 %l, 3
  %v = select i1 %c, i32 %x, i32 %y
  ret i32 %v
}
```

```mermaid
flowchart LR
  A["diamond with duplicate loads"] --> B["one load, both arithmetic ops, select"]
  C["two stores to same address"] --> D["select value, one store"]
```

## Relevance to predictive commoning

- It changes the shape you will see: conditional code in loop bodies may already be `select`, which is easier because every load then runs on every iteration.
- A load that stays conditional cannot simply be carried to the next iteration; check that it executes on every iteration ([must-execute](../analysis/must-execute.md)).
- Do not run it on a loop form you depend on without re-checking [loop-simplify-lcssa](loop-simplify-lcssa.md); late-pipeline options are aggressive.
- Sinking can turn distinct addresses into a PHI or select of pointers, which defeats [scalar-evolution](../analysis/scalar-evolution.md).

## Key source locations

| Function | Location | Role |
|---|---|---|
| `SimplifyCFGPass::run` | [`SimplifyCFGPass::run`](../../llvm/lib/Transforms/Scalar/SimplifyCFGPass.cpp#L293) | pass entry |
| `iterativelySimplifyCFG` | [`iterativelySimplifyCFG`](../../llvm/lib/Transforms/Scalar/SimplifyCFGPass.cpp#L172) | fixed point loop |
| `simplifyOnce` | [`simplifyOnce`](../../llvm/lib/Transforms/Utils/SimplifyCFG.cpp#L9069) | per block dispatch |
| `sinkCommonCodeFromPredecessors` | [`sinkCommonCodeFromPredecessors`](../../llvm/lib/Transforms/Utils/SimplifyCFG.cpp#L2378) | tail sinking |
| `hoistCommonCodeFromSuccessors` | [`hoistCommonCodeFromSuccessors`](../../llvm/lib/Transforms/Utils/SimplifyCFG.cpp#L1824) | head hoisting |
| `speculativelyExecuteBB` | [`speculativelyExecuteBB`](../../llvm/lib/Transforms/Utils/SimplifyCFG.cpp#L3188) | if conversion |
| `foldTwoEntryPHINode` | [`foldTwoEntryPHINode`](../../llvm/lib/Transforms/Utils/SimplifyCFG.cpp#L3807) | PHI to select |
