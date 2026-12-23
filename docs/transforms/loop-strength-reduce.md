# Loop Strength Reduction (LSR)

LSR rewrites address and counter computations in a loop so they use cheaper operations (for example, advance a pointer by 16 instead of multiplying the index each time) and fit the target's addressing modes with few registers. **It is not part of the middle-end optimization pipeline**: it runs in the code generator (backend), just before instruction selection.

| Item | Value |
|---|---|
| `opt -passes=` | `loop-reduce` (loop pass) |
| Entry points | new PM [`LoopStrengthReducePass::run`](../../llvm/lib/Transforms/Scalar/LoopStrengthReduce.cpp#L7331), legacy [`runOnLoop`](../../llvm/lib/Transforms/Scalar/LoopStrengthReduce.cpp#L7309) |
| Main file | `Scalar/LoopStrengthReduce.cpp` |
| Default -O2/-O3 middle end | not in the default pipeline (no mention in `PassBuilderPipelines.cpp`) |
| Codegen pipeline | legacy [`createLoopStrengthReducePass`](../../llvm/lib/CodeGen/TargetPassConfig.cpp#L715), new PM [`LoopStrengthReducePass`](../../llvm/lib/Passes/CodeGenPassBuilder.cpp#L431), when optimizing and LSR is not disabled; a target can turn it off ([SPIR-V does](../../llvm/lib/Target/SPIRV/SPIRVTargetMachine.cpp#L117), `EnableLoopStrengthReduce`) |

## Diagram 1: High-level architecture

```mermaid
flowchart TD
  R["LoopStrengthReducePass::run<br/>LoopStrengthReduce.cpp:7331"] --> RL["ReduceLoopStrength<br/>LoopStrengthReduce.cpp:7218"]
  RL --> I["LSRInstance constructor<br/>LoopStrengthReduce.cpp:6334"]
  I --> F["CollectFixupsAndInitialFormulae<br/>LoopStrengthReduce.cpp:3615"]
  I --> G["GenerateAllReuseFormulae<br/>LoopStrengthReduce.cpp:4807"]
  I --> S["Solve<br/>LoopStrengthReduce.cpp:5686"]
  I --> IM["ImplementSolution<br/>LoopStrengthReduce.cpp:6248"]
  RL --> C["replaceCongruentIVs and rewriteLoopExitValues"]
```

Solid arrows are direct calls.

A *use* (`LSRUse`) is a place that needs an IV-derived value, a *formula* is one way to compute it from registers, and the solver picks one formula per use to minimise target cost.

## Diagram 2: Execution flow

```mermaid
flowchart TD
  A["IVUsers gives the IV uses"] --> B["OptimizeShadowIV and OptimizeLoopTermCond"]
  B --> C["CollectChains, when register count matters"]
  C --> D["CollectFixupsAndInitialFormulae"]
  D --> E["GenerateAllReuseFormulae"]
  E --> F["FilterOutUndesirableDedicatedRegisters"]
  F --> G["NarrowSearchSpaceUsingHeuristics"]
  G --> H["Solve"]
  H --> I["ImplementSolution: expand with SCEVExpander, rewrite uses"]
  I --> J["delete dead PHIs, fold congruent IVs, rewrite exit values"]
```

Arrows are execution order inside the [`LSRInstance`](../../llvm/lib/Transforms/Scalar/LoopStrengthReduce.cpp#L6334) constructor and [`ReduceLoopStrength`](../../llvm/lib/Transforms/Scalar/LoopStrengthReduce.cpp#L7218).

## Diagram 3: Decision flow

```mermaid
flowchart TD
  A{"loop-simplify form?"} -->|no| X["no LSR rewrite"]
  A -->|yes| B{"IVUsers empty or too many, or catchswitch PHI?"}
  B -->|yes| X
  B -->|no| C["shadow IV and exit condition tweaks"]
  C --> W{"IVUsers now empty?"}
  W -->|yes| X
  W -->|no| D{"innermost loop?"}
  D -->|no| X
  D -->|yes| E{"any uses collected?"}
  E -->|no| X
  E -->|yes| F["generate, prune, solve"]
  F --> G{"solution found?"}
  G -->|no| X
  G -->|yes| H["ImplementSolution"]
```

Arrows mean control flow. These checks are in the constructor; the user limit is checked with [`MaxIVUsers`](../../llvm/lib/Transforms/Scalar/LoopStrengthReduce.cpp#L6355).

For outer loops only the preparatory tweaks run. Even when the rewrite is skipped, [`ReduceLoopStrength`](../../llvm/lib/Transforms/Scalar/LoopStrengthReduce.cpp#L7218) still runs its clean-ups (dead PHIs, congruent IVs, exit values), so the IR can change.

## Diagram 4: Dependencies

```mermaid
flowchart LR
  P["loop-reduce"] -.-> IU["IVUsers"]
  P -.-> SE["ScalarEvolution"]
  P -.-> TTI["TargetTransformInfo"]
  P -.-> DT["DominatorTree"]
  P -.-> LI["LoopInfo"]
  P -.-> AC["AssumptionCache"]
  P -.-> TLI["TargetLibraryInfo"]
  P -.-> MS["MemorySSA, updated if present"]
  P --> EX["SCEVExpander"]
```

Solid arrows are direct use of a helper class; dashed arrows are analyses consumed.

TTI (the target's description of legal addressing modes and costs) drives the decisions, which is why LSR lives in the backend. See [iv-users](../analysis/iv-users.md), [scalar-evolution](../analysis/scalar-evolution.md), [target-transform-info](../analysis/target-transform-info.md).

## Diagram 5: IR transformation

Input (x86-64 datalayout and triple; excerpt):

```llvm
loop:
  %i = phi i64 [ 0, %entry ], [ %i.next, %loop ]
  %pb = getelementptr inbounds [16 x i8], ptr %b, i64 %i
  %x = load i32, ptr %pb, align 4
  %pa = getelementptr inbounds [16 x i8], ptr %a, i64 %i
  store i32 %x, ptr %pa, align 4
  %i.next = add nuw nsw i64 %i, 1
  %c = icmp ne i64 %i.next, %n
```

Output of `build/bin/opt -passes=loop-reduce -S l.ll`:

```llvm
loop:                                             ; preds = %loop, %entry
  %lsr.iv1 = phi i64 [ %lsr.iv.next2, %loop ], [ 0, %entry ]
  %lsr.iv = phi i64 [ %lsr.iv.next, %loop ], [ %n, %entry ]
  %scevgep3 = getelementptr i8, ptr %b, i64 %lsr.iv1
  %x = load i32, ptr %scevgep3, align 4
  %scevgep = getelementptr i8, ptr %a, i64 %lsr.iv1
  store i32 %x, ptr %scevgep, align 4
  %lsr.iv.next = add i64 %lsr.iv, -1
  %lsr.iv.next2 = add nuw i64 %lsr.iv1, 16
  %c = icmp ne i64 %lsr.iv.next, 0
  br i1 %c, label %loop, label %exit
```

```mermaid
flowchart LR
  A["index i scaled by 16"] --> B["byte offset IV stepping 16"]
  C["compare i with n"] --> D["separate counter down to zero"]
```

## Relevance to predictive commoning

- Barely relevant: it runs after all middle-end passes and does not remove loads.
- One interaction: PHIs holding loaded values occupy registers that LSR's cost model does not account for as IVs, so heavy commoning can raise register pressure that LSR will not undo.
- Do not expect its rewritten addresses (`getelementptr i8` with a byte offset IV) as your input; a middle-end pass sees the form before this.

## Key source locations

| Function | Location | Role |
|---|---|---|
| `ReduceLoopStrength` | [`ReduceLoopStrength`](../../llvm/lib/Transforms/Scalar/LoopStrengthReduce.cpp#L7218) | driver and clean-up |
| `LSRInstance` | [`LSRInstance`](../../llvm/lib/Transforms/Scalar/LoopStrengthReduce.cpp#L6334) | main algorithm |
| `OptimizeLoopTermCond` | [`OptimizeLoopTermCond`](../../llvm/lib/Transforms/Scalar/LoopStrengthReduce.cpp#L2690) | exit condition tweaks |
| `GenerateAllReuseFormulae` | [`GenerateAllReuseFormulae`](../../llvm/lib/Transforms/Scalar/LoopStrengthReduce.cpp#L4807) | candidate formulas |
| `Solve` | [`Solve`](../../llvm/lib/Transforms/Scalar/LoopStrengthReduce.cpp#L5686) | pick formulas |
| `ImplementSolution` | [`ImplementSolution`](../../llvm/lib/Transforms/Scalar/LoopStrengthReduce.cpp#L6248) | rewrite IR |
