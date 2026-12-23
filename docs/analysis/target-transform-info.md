# Target Transform Info (TTI)

Target Transform Info is how target-independent optimizations ask questions about the machine: what does this load cost, how many registers are there, is this addressing mode free, how far should this loop be unrolled? Passes hold a `TargetTransformInfo` object and call it; each target answers through its own subclass, and there is a conservative default when no target is known. It is a set of hints for profitability. It never says whether a transformation is *legal*.

| Item | Value |
|---|---|
| `opt` name | Analysis `target-ir` ([`TargetIRAnalysis`](../../llvm/lib/Passes/PassRegistry.def#L399)); observe costs with `print<cost-model>` ([`CostModelPrinterPass`](../../llvm/lib/Passes/PassRegistry.def#L525)) |
| Entry point | [`TargetIRAnalysis::run`](../../llvm/lib/Analysis/TargetTransformInfo.cpp#L1723) |
| Main files | `llvm/include/llvm/Analysis/TargetTransformInfo.h`, `TargetTransformInfoImpl.h` (same folder), `llvm/lib/Analysis/TargetTransformInfo.cpp`, `llvm/include/llvm/CodeGen/BasicTTIImpl.h`, `llvm/lib/Target/<T>/<T>TargetTransformInfo.cpp` |
| Kind | Function analysis, because different functions may target different CPU features |
| Pipeline position | Not scheduled as a pass. Requested on demand; loop passes receive it in `LoopStandardAnalysisResults` ([`TargetIRAnalysis`](../../llvm/lib/Transforms/Scalar/LoopPassManager.cpp#L226)) |

## Diagram 1: High-level architecture

```mermaid
flowchart TD
  P["Optimization pass"]
  T["TargetTransformInfo, the facade<br/>TargetTransformInfo.h:301"]
  B["TargetTransformInfoImplBase, virtual defaults<br/>TargetTransformInfoImpl.h:35"]
  C["TargetTransformInfoImplCRTPBase of T<br/>TargetTransformInfoImpl.h:1372"]
  N["NoTTIImpl, no target known<br/>TargetTransformInfo.cpp:52"]
  D["BasicTTIImplBase of T, uses codegen tables<br/>BasicTTIImpl.h:84"]
  G["BasicTTIImpl, target without its own TTI<br/>BasicTTIImpl.h:3894"]
  X["X86TTIImpl<br/>X86TargetTransformInfo.h:28"]
  A["AArch64TTIImpl<br/>AArch64TargetTransformInfo.h:44"]
  H["HexagonTTIImpl<br/>HexagonTargetTransformInfo.h:33"]
  W["PPCTTIImpl<br/>PPCTargetTransformInfo.h:27"]
  P --> T
  T -.->|"owns, via TTIImpl"| B
  C -.->|"derives from"| B
  N -.-> C
  D -.-> C
  G -.-> D
  X -.-> D
  A -.-> D
  H -.-> D
  W -.-> D
```

Legend: solid = calls; dashed arrows point from a class to its base class, except the one marked "owns".

- `TargetTransformInfo` is a thin wrapper around a `unique_ptr` to an implementation. Nearly every method is a one-line forward to `TTIImpl`.
- Dispatch uses both C++ virtual functions (wrapper to implementation) and CRTP, a template trick where the base class knows its derived type `T` and can call its overrides directly.
- `BasicTTIImplBase` answers from the code generator's own tables, such as `TargetLowering` and the subtarget, so a new target gets sensible answers for free.
- Targets override only what they want to tune.

## Diagram 2: Execution flow

### 2a: Obtaining the right object

```mermaid
sequenceDiagram
  participant AM as FunctionAnalysisManager
  participant TA as TargetIRAnalysis
  participant TM as TargetMachine
  participant X as X86TargetMachine
  Note over TM,TA: At registration, getTargetIRAnalysis captures the TargetMachine in a callback
  AM->>TA: run on function F
  TA->>TM: TTICallback, calls getTargetTransformInfo
  TM->>X: virtual override
  X-->>TA: TargetTransformInfo wrapping X86TTIImpl for F
  TA-->>AM: cached result
```

Solid arrows are calls, dashed arrows are returns.

- The callback in [`getTargetIRAnalysis`](../../llvm/lib/Target/TargetMachine.cpp#L372) exists because the Analysis library may not depend on the Target library.
- [`X86TargetMachine::getTargetTransformInfo`](../../llvm/lib/Target/X86/X86TargetMachine.cpp#L349) builds the object for one function, so `target-cpu` and `target-features` attributes are honoured.
- Without a `TargetMachine`, the default callback returns the `NoTTIImpl` version ([`getDefaultTTI`](../../llvm/lib/Analysis/TargetTransformInfo.cpp#L1731)).

### 2b: One query, the cost of a load

```mermaid
flowchart TD
  A["TargetTransformInfo::getInstructionCost<br/>TargetTransformInfo.cpp:264"] -->|"virtual"| B["ImplCRTPBase::getInstructionCost, switch on opcode<br/>TargetTransformInfoImpl.h:1493"]
  B -->|"Load, via CRTP cast"| C["X86TTIImpl::getMemoryOpCost<br/>X86TargetTransformInfo.cpp:6122"]
  D["TargetTransformInfo::getMemoryOpCost<br/>TargetTransformInfo.cpp:1380"] -->|"virtual"| C
  C -->|"some cases"| E["BasicTTIImplBase::getMemoryOpCost<br/>BasicTTIImpl.h:1654"]
  E --> F["getTypeLegalizationCost<br/>BasicTTIImpl.h:1663"]
```

Legend: solid = direct call. X86 is the example; other targets substitute their own class.

- Ask about an existing instruction with `getInstructionCost`. Ask about one you have not created yet with the specific hook.
- *Type legalization* is splitting or widening a type the CPU lacks. A load that must be split in two costs 2.
- The answer is an `InstructionCost`, which can be *invalid* ("cannot be done"). Check `isValid()` before comparing.

## Diagram 3: Decision flow

### 3a: Which cost kind to ask for

```mermaid
flowchart TD
  A{"What do you compare?<br/>TargetCostKind<br/>TargetTransformInfo.h:364"} -->|"sustained work per cycle"| B["TCK_RecipThroughput"]
  A -->|"time until the result is ready"| C["TCK_Latency"]
  A -->|"bytes of code"| D["TCK_CodeSize"]
  A -->|"loop buffer and unroll budgets"| E["TCK_SizeAndLatency"]
```

Solid arrows are choices, not calls.

- Never add or compare numbers from different kinds.
- The generic basis is [`TCC_Basic`](../../llvm/include/llvm/Analysis/TargetTransformInfo.h#L391) = 1, a typical `add`.
- In the generic code a scalar load is 1 for throughput but 4 for latency, marked "Arbitrary cost" in the source. The choice of kind can flip a decision about loads.

### 3b: How unrolling preferences are decided

```mermaid
flowchart TD
  A["gatherUnrollingPreferences sets defaults<br/>LoopUnrollPass.cpp:90"] --> B["TTI getUnrollingPreferences<br/>LoopUnrollPass.cpp:109"]
  B --> C{"Generic version: any micro-op<br/>buffer size known?<br/>LoopMicroOpBufferSize, BasicTTIImpl.h:772"}
  C -- no --> D["Leave defaults: no partial or runtime unrolling"]
  C -- yes --> E{"Loop contains a real call?<br/>isLoweredToCall, BasicTTIImpl.h:782"}
  E -- yes --> D
  E -- no --> F["Partial = Runtime = UpperBound = true,<br/>PartialThreshold = buffer size<br/>BasicTTIImpl.h:802"]
  D --> G["Apply size attributes, then command-line options"]
  F --> G
```

Solid arrows are control flow. Targets may replace the middle part: Hexagon allows partial unrolling only at -O3 and [never runtime unrolling](../../llvm/lib/Target/Hexagon/HexagonTargetTransformInfo.cpp#L66) (`getUnrollingPreferences`).

- The pattern is always the same: the pass fills in defaults, the target edits the struct, then user options win.
- [`gatherPeelingPreferences`](../../llvm/lib/Transforms/Utils/LoopPeel.cpp#L1057) follows it too. `AllowPeeling` defaults to true and `AllowLoopNestsPeeling` to false.

### 3c: Register budget, as loop passes use it

```mermaid
flowchart TD
  A["getRegisterClassForType: vector or scalar, and type<br/>TargetTransformInfo.cpp:880"] --> B["ClassID"]
  B --> C["getNumberOfRegisters of ClassID<br/>TargetTransformInfo.cpp:871"]
  C --> D{"Estimated live values fit?"}
  D -- yes --> E["Go ahead"]
  D -- no --> F["Reduce the factor or add a spill penalty"]
```

Solid arrows are data and control flow in the caller, not calls between the hooks.

- LSR adds one instruction for each register [beyond the budget](../../llvm/lib/Transforms/Scalar/LoopStrengthReduce.cpp#L1572) (`getNumberOfRegisters`). The vectorizer divides the budget by the live values to choose an [interleave count](../../llvm/lib/Transforms/Vectorize/LoopVectorize.cpp#L3307) (`getNumberOfRegisters`).
- Class IDs are target-specific. Always get one from `getRegisterClassForType`; PowerPC asserts on IDs it does not know.
- The count is the architectural total. It is not reduced by what is already in use.

## Diagram 4: Dependencies

```mermaid
flowchart LR
  TL["TargetLowering: legal types and addressing"] -.-> TTI["TargetTransformInfo"]
  ST["Subtarget: caches, prefetch, schedule model"] -.-> TTI
  DL["DataLayout"] -.-> TTI
  TTI -.-> U["LoopUnroll<br/>LoopUnrollPass.cpp:109<br/>getUnrollingPreferences"]
  TTI -.-> E["LoopPeel<br/>LoopPeel.cpp:1072<br/>getPeelingPreferences"]
  TTI -.-> S["LoopStrengthReduce<br/>LoopStrengthReduce.cpp:1823<br/>isLegalAddressingMode"]
  TTI -.-> F["LoopDataPrefetch<br/>LoopDataPrefetch.cpp:199<br/>getPrefetchDistance"]
  TTI -.-> CA["LoopCacheAnalysis<br/>LoopCacheAnalysis.cpp:606<br/>getCacheLineSize"]
  TTI -.-> V["LoopVectorize<br/>LoopVectorize.cpp:3880<br/>getMemoryOpCost"]
```

Legend: dashed = data dependency; each right-hand node is a verified call site.

- [`invalidate`](../../llvm/include/llvm/Analysis/TargetTransformInfo.h#L348) always returns false, so TTI survives every IR change. You never need to preserve or refresh it.

Hooks that loop passes use most:

| Hook | Answers | Default with no target | Generic codegen version |
|---|---|---|---|
| [`getMemoryOpCost`](../../llvm/lib/Analysis/TargetTransformInfo.cpp#L1380) | Cost of a load or store | [1](../../llvm/include/llvm/Analysis/TargetTransformInfoImpl.h#L944) (`getMemoryOpCost`) | Number of legal pieces; 4 for load latency |
| [`getUnrollingPreferences`](../../llvm/lib/Analysis/TargetTransformInfo.cpp#L411) | Thresholds and switches for unrolling | No change | See 3b |
| [`getPeelingPreferences`](../../llvm/lib/Analysis/TargetTransformInfo.cpp#L417) | Peel count and permission | No change | Allowed, but not for nests |
| [`getNumberOfRegisters`](../../llvm/lib/Analysis/TargetTransformInfo.cpp#L871) | Registers in a class | [8](../../llvm/include/llvm/Analysis/TargetTransformInfoImpl.h#L631) (`getNumberOfRegisters`) | Same, unless the target overrides |
| [`isLegalAddressingMode`](../../llvm/lib/Analysis/TargetTransformInfo.cpp#L439) | Can `base + offset + scale*index` fold into the access | Register or register+register only | Asks `TargetLowering` |
| [`getScalingFactorCost`](../../llvm/lib/Analysis/TargetTransformInfo.cpp#L593) | Extra cost of a scaled index | 0 if legal, else invalid | Same rule |
| [`getPreferredAddressingMode`](../../llvm/lib/Analysis/TargetTransformInfo.cpp#L478) | Pre- or post-increment preference | None | None; [Hexagon](../../llvm/lib/Target/Hexagon/HexagonTargetTransformInfo.cpp#L86) (`getPreferredAddressingMode`) says post |
| [`getCacheLineSize`](../../llvm/lib/Analysis/TargetTransformInfo.cpp#L941) | Bytes per line | 0, meaning unknown | From the subtarget; 64 on [x86-64](../../llvm/lib/Target/X86/X86Subtarget.h#L458) (`getCacheLineSize`) |
| [`getPrefetchDistance`](../../llvm/lib/Analysis/TargetTransformInfo.cpp#L961) | Instructions to prefetch ahead | 0, meaning off | From the subtarget |
| [`getMinPrefetchStride`](../../llvm/lib/Analysis/TargetTransformInfo.cpp#L965) | Smallest stride worth prefetching | 1 | From the subtarget |

The loop data prefetch pass does nothing if either the prefetch distance or the line size is 0 ([`getPrefetchDistance`](../../llvm/lib/Transforms/Scalar/LoopDataPrefetch.cpp#L199)).

## Diagram 5: IR in, analysis result out

```llvm
define i32 @costs(ptr %a, i64 %i) {
  %p = getelementptr inbounds i32, ptr %a, i64 %i
  %v = load i32, ptr %p, align 4
  %w = load <8 x i32>, ptr %a, align 4
  %e = extractelement <8 x i32> %w, i32 0
  %s = add i32 %v, %e
  ret i32 %s
}
```

`build/bin/opt -mtriple=x86_64-- -passes='print<cost-model>' -cost-kind=throughput -disable-output cost.ll` (first four lines)

```text
Cost Model: Found an estimated cost of 0 for instruction:   %p = getelementptr inbounds i32, ptr %a, i64 %i
Cost Model: Found an estimated cost of 1 for instruction:   %v = load i32, ptr %p, align 4
Cost Model: Found an estimated cost of 2 for instruction:   %w = load <8 x i32>, ptr %a, align 4
Cost Model: Found an estimated cost of 1 for instruction:   %e = extractelement <8 x i32> %w, i32 0
```

Same command with other targets and `-cost-kind=latency`, collected from the real outputs:

| Target flags | GEP | `load i32` throughput | `load i32` latency | `load <8 x i32>` throughput | `add` (both kinds) |
|---|---|---|---|---|---|
| none | 1 | 1 | 1 | 1 | 1 |
| `-mtriple=x86_64--` | 0 | 1 | 4 | 2 | 1 |
| `-mtriple=aarch64--` | 0 | 1 | 4 | 2 | 1 |
| `-mtriple=powerpc64le-- -mcpu=pwr9` | 1 | 1 | 4 | 2 | 1 |
| `-mtriple=hexagon` | 1 | 1 | 4 | 8 | 1 |

```mermaid
flowchart LR
  I["load i32"] -.-> T["Throughput: 1, same as an add"]
  I -.-> L["Latency: 4, on all four real targets"]
  G["gep a, i"] -.-> A["x86-64, AArch64: 0, folds into the load"]
  G -.-> B["PowerPC, Hexagon: 1, separate instruction"]
```

Legend: dashed = query result.

- With no target, everything costs 1. A test that depends on cost must set a triple.
- By throughput, a load looks no dearer than an add on every target shown.

## Relevance to predictive commoning

- **Benefit.** Each removed load saves `getMemoryOpCost(Load, ...)`, plus its address computation if that dies too and was not free. Query `TCK_Latency` as well: by throughput alone one load only equals one `add`, which undersells the change. `TCK_SizeAndLatency` does not help; it also returned 1 for this `load i32` on all four real targets above.
- **Cost.** A reuse distance of D needs about D live registers per chain. Take the budget from `getNumberOfRegisters(getRegisterClassForType(false, Ty))`, keep headroom for the loop's other values, and stop adding chains when it is used up. A spilled PHI turns one load into a store plus a load.
- **Copies.** Distances above 1 shift values between PHIs every iteration. Unrolling by D removes the shifts; read `getUnrollingPreferences` before doing that so the target's limits are respected.
- **Do not hard-code targets.** If you need an opt-out, add a TTI hook with a conservative default in `TargetTransformInfoImplBase`, as existing hooks do.
- TTI does not estimate register pressure; the pass must count live values itself. Once over budget, [`getRegisterClassSpillCost`](../../llvm/lib/Analysis/TargetTransformInfo.cpp#L889) and [`getRegisterClassReloadCost`](../../llvm/lib/Analysis/TargetTransformInfo.cpp#L894) price the overflow.

## Key source locations

| Function | Location | Role |
|---|---|---|
| `TargetIRAnalysis::run` | [`TargetIRAnalysis`](../../llvm/lib/Analysis/TargetTransformInfo.cpp#L1723) | Create TTI for a function |
| `getTargetIRAnalysis` | [`getTargetIRAnalysis`](../../llvm/lib/Target/TargetMachine.cpp#L372) | Bind the analysis to a target |
| `getTargetTransformInfo` | [`getTargetTransformInfo`](../../llvm/lib/CodeGen/CodeGenTargetMachineImpl.cpp#L103) | Fallback for targets with no TTI class |
| `getInstructionCost` | [`getInstructionCost`](../../llvm/lib/Analysis/TargetTransformInfo.cpp#L264) | Cost of an existing instruction |
| `getMemoryOpCost` (generic) | [`getMemoryOpCost`](../../llvm/include/llvm/CodeGen/BasicTTIImpl.h#L1654) | Legalization-based load/store cost |
| `getMemoryOpCost` (X86) | [`getMemoryOpCost`](../../llvm/lib/Target/X86/X86TargetTransformInfo.cpp#L6122) | X86 tuning |
| `getNumberOfRegisters` (X86) | [`getNumberOfRegisters`](../../llvm/lib/Target/X86/X86TargetTransformInfo.cpp#L134) | 8, 16 or 32 by feature |
| `UnrollingPreferences` | [`UnrollingPreferences`](../../llvm/include/llvm/Analysis/TargetTransformInfo.h#L686) | Unroll knobs and their defaults |
| `PeelingPreferences` | [`PeelingPreferences`](../../llvm/include/llvm/Analysis/TargetTransformInfo.h#L805) | Peel knobs |
| `LSRCost` | [`LSRCost`](../../llvm/include/llvm/Analysis/TargetTransformInfo.h#L671) | What LSR compares |
| `isLSRCostLess` | [`isLSRCostLess`](../../llvm/include/llvm/Analysis/TargetTransformInfoImpl.h#L337) | Default: fewest registers first |
| `CostModelPrinterPass::run` | [`CostModelPrinterPass`](../../llvm/lib/Analysis/CostModel.cpp#L65) | Prints the costs above |
