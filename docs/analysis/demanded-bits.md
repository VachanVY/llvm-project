# Demanded Bits

For each integer instruction, computes which bits of its result are ever used. Bits nobody reads can be changed freely, so work that only produces them can be removed or narrowed. It works backwards, from uses to definitions, and never changes IR.

| Item | Value |
|---|---|
| `opt -passes=` name | `print<demanded-bits>` |
| Entry point | [`DemandedBitsAnalysis::run`](../../llvm/lib/Analysis/DemandedBits.cpp#L644); work happens in [`performAnalysis`](../../llvm/lib/Analysis/DemandedBits.cpp#L359) on the first query |
| Main files | `llvm/lib/Analysis/DemandedBits.cpp`, `llvm/include/llvm/Analysis/DemandedBits.h` |
| Kind | function analysis |
| In -O2/-O3 | used by [`BDCEPass`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L674) in the -O2/-O3 simplification pipeline (and by the O1 one), and by the vectorizers |

## Diagram 1: High-level architecture

```mermaid
flowchart TD
  D["DemandedBits<br/>DemandedBits.h:41"] --> P["performAnalysis<br/>DemandedBits.cpp:359"]
  P --> T["determineLiveOperandBits<br/>DemandedBits.cpp:52"]
  D --> A["AliveBits: instruction to bit mask"]
  D --> V["Visited: live non-integer instructions"]
  D --> U["DeadUses: operands with no demanded bit"]
  D --> Q["getDemandedBits, isInstructionDead, isUseDead"]
```

*Solid: verified calls or containment.*

The result is a set of masks. `determineLiveOperandBits` holds one rule per opcode: "if these output bits matter, which input bits matter?"

## Diagram 2: Execution flow

```mermaid
sequenceDiagram
  participant B as BDCE
  participant D as DemandedBits
  B->>D: isInstructionDead(I) or getDemandedBits(I)
  D->>D: performAnalysis, only once
  D->>D: seed worklist with always-live instructions
  loop worklist not empty
    D->>D: take a user, read its alive-out mask
    D->>D: determineLiveOperandBits per operand
    D->>D: OR into operand mask, requeue if it grew
  end
  D-->>B: mask
```

It is a fixed-point iteration: masks only gain bits, so it terminates even with PHI cycles.

## Diagram 3: Decision flow

```mermaid
flowchart TD
  A{"always live: side effects, terminator, EH?"} -->|yes| R["root"]
  A -->|no| B{"reached from a root?"}
  B -->|no| X["isInstructionDead"]
  B -->|yes| C{"user alive mask zero and not always live?"}
  C -->|yes| Z["operands demand nothing"]
  C -->|no| D{"opcode has a rule?"}
  D -->|yes| E["narrowed mask"]
  D -->|no| F["all bits demanded"]
```

*Solid arrows are control flow.*

The root test is [`isAlwaysLive`](../../llvm/lib/Analysis/DemandedBits.cpp#L48). Unknown opcodes keep all bits, which is the safe default. Some rules (shifts, `ctlz`, and/or) also use known bits from `computeKnownBits`.

## Diagram 4: Dependencies

```mermaid
flowchart LR
  AC["AssumptionCache"] -.-> D["DemandedBits"]
  DT["DominatorTree"] -.-> D
  KB["computeKnownBits"] -.-> D
  D -.-> BDCE["BDCE"]
  D -.-> SLP["SLPVectorizer"]
  D -.-> VU["computeMinimumValueSizes"]
  VU -.-> LV["LoopVectorize planner"]
```

*All dashed: data or client dependencies.*

Clients: [`bitTrackingDCE`](../../llvm/lib/Transforms/Scalar/BDCE.cpp#L94), [`getDemandedBits`](../../llvm/lib/Transforms/Vectorize/SLPVectorizer.cpp#L13788) in SLP, and [`computeMinimumValueSizes`](../../llvm/lib/Transforms/Vectorize/LoopVectorizationPlanner.cpp#L627) to pick narrower vector element types. See [scalar-cleanup-passes](../transforms/scalar-cleanup-passes.md) and [slp-vectorizer](../transforms/slp-vectorizer.md).

## Diagram 5: IR in, analysis result out

`scratchpad/ir/an/db.ll`:

```llvm
define i8 @db(i32 %x, i32 %y) {
  %a = add i32 %x, %y
  %s = shl i32 %a, 4
  %o = or i32 %s, 65280
  %t = trunc i32 %o to i8
  ret i8 %t
}
```

`build/bin/opt -disable-output -passes='print<demanded-bits>' db.ll` (per-operand lines trimmed):

```
DemandedBits: 0xff for   %s = shl i32 %a, 4
DemandedBits: 0xff for   %t = trunc i32 %o to i8
DemandedBits: 0xf for   %a = add i32 %x, %y
DemandedBits: 0xff for   %o = or i32 %s, 65280
```

`build/bin/opt -S -passes='bdce' db.ll`:

```llvm
define i8 @db(i32 %x, i32 %y) {
  %a = add i32 %x, %y
  %s = shl i32 %a, 4
  %t = trunc i32 %s to i8
  ret i8 %t
}
```

```mermaid
flowchart RL
  T["trunc to i8"] -->|"0xff"| O["or 65280"]
  O -->|"0xff"| S["shl 4"]
  S -->|"0xf"| A["add"]
  O -.->|"sets only bits 8-15, removed"| X["gone"]
```

*Solid: demanded mask passed backwards. Dashed: effect of BDCE.*

Only the low 8 bits of `%o` are read, and the constant touches none of them, so BDCE bypasses the `or`. After the shift by 4, only 4 bits of `%a` matter.

## Relevance to predictive commoning

Not relevant. It neither reasons about memory nor loops. Its only connection is that BDCE and the vectorizers may run on the code your pass produces.

## Key source locations

| Function | Location | Role |
|---|---|---|
| `performAnalysis` | [`performAnalysis`](../../llvm/lib/Analysis/DemandedBits.cpp#L359) | worklist solver |
| `determineLiveOperandBits` | [`determineLiveOperandBits`](../../llvm/lib/Analysis/DemandedBits.cpp#L52) | transfer rules |
| `getDemandedBits` | [`getDemandedBits`](../../llvm/lib/Analysis/DemandedBits.cpp#L470) | mask of a result |
| `isInstructionDead` | [`isInstructionDead`](../../llvm/lib/Analysis/DemandedBits.cpp#L508) | unreachable from roots |
| `isUseDead` | [`isUseDead`](../../llvm/lib/Analysis/DemandedBits.cpp#L514) | dead operand |
| `determineLiveOperandBitsAdd` | [`determineLiveOperandBitsAdd`](../../llvm/lib/Analysis/DemandedBits.cpp#L623) | add rule, also public |
