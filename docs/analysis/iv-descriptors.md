# IV Descriptors

IV Descriptors is a set of pattern matchers that answer one question about a PHI in a loop header: what kind of value does it carry from one iteration to the next? The answers are a **reduction** (a running sum, product, minimum and so on), an **induction** (a counter with a fixed step), or a **fixed-order recurrence** (simply a value computed one or more iterations ago). The last kind is exactly what predictive commoning produces. This is a utility library with static functions, not a pass.

| Item | Value |
|---|---|
| `opt` name | None. Observe it with `-debug-only=iv-descriptors` (needs an assertions build) or through `-passes=loop-vectorize` |
| Entry points | [`isReductionPHI`](../../llvm/lib/Analysis/IVDescriptors.cpp#L1088), [`isInductionPHI`](../../llvm/lib/Analysis/IVDescriptors.cpp#L1634), [`isFixedOrderRecurrence`](../../llvm/lib/Analysis/IVDescriptors.cpp#L1170), [`isConditionalInductionPHI`](../../llvm/lib/Analysis/IVDescriptors.cpp#L1748) |
| Main files | `llvm/lib/Analysis/IVDescriptors.cpp`, `llvm/include/llvm/Analysis/IVDescriptors.h` |
| Kind | Analysis utility, called per PHI |
| Pipeline position | Not a pass. Runs inside its callers, mainly the loop vectorizer; also loop interchange, unrolling and `LoopInfo` helpers |

## Diagram 1: High-level architecture

```mermaid
flowchart TD
  PHI["Header PHI"]
  RD["RecurrenceDescriptor<br/>IVDescriptors.h:91"]
  RK["RecurKind: Add, Mul, SMin, FAdd, AnyOf<br/>IVDescriptors.h:38"]
  ID["InductionDescriptor<br/>IVDescriptors.h:373"]
  IK["InductionKind: Int, Ptr, Fp<br/>IVDescriptors.h:376"]
  CID["ConditionalInductionDescriptor<br/>IVDescriptors.h:486"]
  FOR["isFixedOrderRecurrence: yes or no<br/>IVDescriptors.cpp:1170"]
  LEG["LoopVectorizationLegality::canVectorizeInstr<br/>LoopVectorizationLegality.cpp:882"]
  PHI -.-> RD
  PHI -.-> ID
  PHI -.-> CID
  PHI -.-> FOR
  RD -.-> RK
  ID -.-> IK
  LEG --> RD
  LEG --> ID
  LEG --> CID
  LEG --> FOR
```

Legend: solid = calls a static function of that class; dashed = data relationship.

- `RecurrenceDescriptor` stores the start value, the operation kind, fast-math flags and the instruction whose value leaves the loop.
- `InductionDescriptor` stores the start value, the step (a [SCEV](scalar-evolution.md) expression) and the increment instruction.
- A fixed-order recurrence has no descriptor object. The function only returns true or false, and the caller keeps the PHI in a set.
- `ConditionalInductionDescriptor` covers a counter that advances only on some iterations.

## Diagram 2: Execution flow

The vectorizer's order of attempts is the best way to see how the matchers fit together.

```mermaid
sequenceDiagram
  participant L as canVectorizeInstr
  participant R as RecurrenceDescriptor
  participant I as InductionDescriptor
  participant P as PredicatedScalarEvolution
  L->>R: isReductionPHI
  R->>R: AddReductionVar, once per RecurKind
  R->>R: isRecurrenceInstr, per instruction in the cycle
  R-->>L: false
  L->>I: isInductionPHI
  I->>P: getSCEV of the PHI
  I-->>L: false
  L->>R: isFixedOrderRecurrence
  R-->>L: true or false
  Note over L,P: Only if everything above failed
  L->>I: isInductionPHI with Assume = true
  I->>P: getAsAddRec, may add runtime predicates
```

All arrows are direct calls, in source order from [`canVectorizeInstr`](../../llvm/lib/Transforms/Vectorize/LoopVectorizationLegality.cpp#L882). A conditional-induction attempt sits between the second and third steps when the `lv_compressing_patterns` option is on.

- `isReductionPHI` tries each operation kind in turn, so a failed match is relatively expensive: one graph walk per kind.
- Integer and pointer inductions are decided by SCEV: the PHI must be an affine AddRec of this loop. Floating-point ones are matched by hand in [`isFPInductionPHI`](../../llvm/lib/Analysis/IVDescriptors.cpp#L1467), because SCEV does not model floating point.
- `isFixedOrderRecurrence` comes late because it is the most general description.
- The last retry accepts an induction that is only valid under runtime checks.

## Diagram 3: Decision flow

### 3a: isFixedOrderRecurrence

```mermaid
flowchart TD
  A["isFixedOrderRecurrence<br/>IVDescriptors.cpp:1170"] --> B{"PHI in the header,<br/>two inputs, preheader and latch?"}
  B -- no --> N["false"]
  B -- yes --> C["Previous = latch input.<br/>Follow header PHIs until a non-PHI"]
  C --> D{"Found an instruction?<br/>No PHI cycle"}
  D -- no --> N
  D -- yes --> E{"Previous defined in the loop?"}
  E -- no --> Y["true"]
  E -- yes --> F["TryToPushSinkCandidate for each user,<br/>recursively, IVDescriptors.cpp:1226"]
  F --> G{"User is Previous itself?"}
  G -- yes --> N
  G -- no --> H{"Previous dominates the user?"}
  H -- yes --> Y2["This user is fine"]
  H -- no --> I{"In the header, no memory read,<br/>no side effects, not a terminator?"}
  I -- no --> N
  I -- yes --> J["Can be sunk below Previous,<br/>check its users too"]
  J --> F
  Y2 --> K{"All users fine?"}
  K -- yes --> Y
```

Solid arrows are control flow. A user that is another header PHI is accepted without further walking.

- `Previous` is the instruction that computes the value to be remembered, for example the leading load.
- Following a chain of header PHIs is what allows order 2 and higher: `t0 <- t1 <- load`.
- Every use of the PHI must be placeable *after* `Previous`, because the vectorizer combines the old and new vectors there. Uses in front of it are allowed only if they can be moved.
- A load or store that uses the PHI before `Previous` therefore makes the answer false.
- The function assumes the sinking will be done; it does not move anything.

### 3b: AddReductionVar

```mermaid
flowchart TD
  A["AddReductionVar<br/>IVDescriptors.cpp:455"] --> B{"Header PHI, two inputs,<br/>preheader exists?"}
  B -- no --> N["false"]
  B -- yes --> C{"Type fits this RecurKind?"}
  C -- no --> N
  C -- yes --> D["Worklist: follow all users of the PHI"]
  D --> E{"Each one is the allowed operation?<br/>isRecurrenceInstr, IVDescriptors.cpp:634"}
  E -- no --> N
  E -- yes --> F{"Partial value used only by the chain?"}
  F -- no --> N
  F -- yes --> G{"At most one value used outside the loop,<br/>and it is the latch value?"}
  G -- no --> N
  G -- yes --> H{"Cycle closed, an operation found,<br/>and an exit value exists?"}
  H -- no --> N
  H -- yes --> Y["Fill RecurrenceDescriptor, true"]
```

Solid arrows are control flow. This is the common case; min/max goes through [`getMinMaxRecurrence`](../../llvm/lib/Analysis/IVDescriptors.cpp#L265), and find-last and any-of patterns have extra rules.

- A reduction can be reordered only if nobody looks at the intermediate values, which is why extra uses are rejected.
- A store of the running value to a loop-invariant address is tolerated and recorded as `IntermediateStore`.

### 3c: isInductionPHI

```mermaid
flowchart TD
  A["isInductionPHI<br/>IVDescriptors.cpp:1634"] --> B{"Integer, pointer, half,<br/>float or double?"}
  B -- no --> N["false"]
  B -- yes --> C{"Floating point?"}
  C -- yes --> F["isFPInductionPHI<br/>IVDescriptors.cpp:1467"]
  C -- no --> D{"SCEV is an AddRec?"}
  D -- "no, Assume set" --> E["getAsAddRec with predicates<br/>IVDescriptors.cpp:1658"]
  D -- "no, Assume not set" --> N
  E -- fails --> N
  E -- works --> G
  D -- yes --> G{"Affine and belongs to this loop?<br/>m_scev_AffineAddRec, IVDescriptors.cpp:1697"}
  G -- no --> N
  G -- yes --> H{"Preheader and latch exist?"}
  H -- no --> N
  H -- yes --> Y["Fill InductionDescriptor, true"]
```

Solid arrows are control flow.

- The step may be any loop-invariant expression, not only a constant. Use [`getConstStepValue`](../../llvm/lib/Analysis/IVDescriptors.cpp#L1461) when you need a number.
- If predicates were needed, they are stored in the descriptor and the caller must check them at run time.

## Diagram 4: Dependencies

```mermaid
flowchart LR
  SE["ScalarEvolution"] -.-> IVD["IVDescriptors.cpp"]
  PSE["PredicatedScalarEvolution"] -.-> IVD
  DT["DominatorTree"] -.-> IVD
  DB["DemandedBits, optional"] -.-> IVD
  AC["AssumptionCache, optional"] -.-> IVD
  IVD -.-> LV["LoopVectorizationLegality.cpp:918<br/>isReductionPHI"]
  IVD -.-> LIC["LoopInterchange.cpp:1118<br/>isReductionPHI"]
  IVD -.-> UN["LoopUnroll.cpp:1797<br/>isReductionPHI"]
  IVD -.-> LI["LoopInfo.cpp:327<br/>isInductionPHI"]
```

Legend: dashed = data dependency; each right-hand node is a verified call site.

- `isFixedOrderRecurrence` needs only the loop and the dominator tree, no SCEV.
- `DemandedBits`, or `AssumptionCache` plus the dominator tree, let a reduction be done in a narrower type.
- Nothing is cached and no IR is changed, so there is nothing to invalidate. A descriptor does hold pointers to instructions and goes stale if you edit the loop.

## Diagram 5: IR in, analysis result out

This input is what `b[i] = a[i] + a[i+1]` looks like *after* predictive commoning, plus a running sum so that all three kinds appear.

```llvm
loop:
  %i = phi i64 [ 0, %entry ], [ %i.next, %loop ]
  %prev = phi i32 [ %init, %entry ], [ %cur, %loop ]
  %sum = phi i32 [ 0, %entry ], [ %sum.next, %loop ]
  %i.next = add nuw nsw i64 %i, 1
  %p1 = getelementptr inbounds i32, ptr %a, i64 %i.next
  %cur = load i32, ptr %p1, align 4
  %s = add i32 %prev, %cur
  %q = getelementptr inbounds i32, ptr %b, i64 %i
  store i32 %s, ptr %q, align 4
  %sum.next = add i32 %sum, %s
```

`build/bin/opt -passes=loop-vectorize -force-vector-width=4 -force-vector-interleave=1 -debug-only=iv-descriptors,loop-vectorize -disable-output for.ll` (selected lines)

```text
LV: Found an induction variable.
LV: PHI is not a poly recurrence.
Found an ADD reduction PHI.  %sum = phi i32 [ 0, %entry ], [ %sum.next, %loop ]
    FIRST-ORDER-RECURRENCE-PHI ir<%prev> = phi ir<%init>, ir<%cur>
    WIDEN-REDUCTION-PHI ir<%sum> = phi (add) vp<%4>, ir<%sum.next>
    EMIT vp<%8> = first-order splice ir<%prev>, ir<%cur>
```

What the client then does with it, from the same command with `-S` and no debug flags (`vector.body` trimmed):

```llvm
  %vector.recur = phi <4 x i32> [ %vector.recur.init, %vector.ph ], [ %wide.load, %vector.body ]
  %wide.load = load <4 x i32>, ptr %3, align 4
  %4 = shufflevector <4 x i32> %vector.recur, <4 x i32> %wide.load, <4 x i32> <i32 3, i32 4, i32 5, i32 6>
  %5 = add <4 x i32> %4, %wide.load
```

```mermaid
flowchart LR
  I["phi i"] -.-> K1["Integer induction, step 1"]
  P["phi prev"] -.-> K2["Fixed-order recurrence, Previous = load cur"]
  S["phi sum"] -.-> K3["Reduction, RecurKind Add"]
  K2 -.-> V["Vectorizer emits a splice shuffle"]
```

Legend: dashed = classification result.

- "PHI is not a poly recurrence" is `%prev` failing the induction test. It then passes the fixed-order test.
- The splice takes the last lane of the previous vector and the first three lanes of the new one, giving `a[i..i+3]` without a second load.

## Relevance to predictive commoning

- **Your output is a fixed-order recurrence.** If `isFixedOrderRecurrence` accepts the PHIs you create, the loop stays vectorizable even when your pass runs before the vectorizer. A distance-2 chain (`t0 <- t1 <- load`) was tried with the same flags and also vectorized, using two shuffles.
- **Place the leading load early.** Users of the PHI must be dominated by that load or be sinkable below it. A store that uses the reused value before the leading load blocks vectorization.
- **Avoid duplicating work.** If the header already has a fixed-order recurrence whose `Previous` is a load of the same address stream, an earlier pass has done this reuse. Extend that chain rather than adding a second one.
- **It proves nothing about memory.** The matcher sees only the PHI structure; the legality of replacing the load is yours to prove.
- Use `isInductionPHI` only if you need the counter itself. For addresses go straight to [SCEV](scalar-evolution.md).

## Key source locations

| Function | Location | Role |
|---|---|---|
| `isFixedOrderRecurrence` | [`isFixedOrderRecurrence`](../../llvm/lib/Analysis/IVDescriptors.cpp#L1170) | Value from an earlier iteration |
| `isReductionPHI` | [`isReductionPHI`](../../llvm/lib/Analysis/IVDescriptors.cpp#L1088) | Try every reduction kind |
| `AddReductionVar` | [`AddReductionVar`](../../llvm/lib/Analysis/IVDescriptors.cpp#L455) | Match one kind |
| `isRecurrenceInstr` | [`isRecurrenceInstr`](../../llvm/lib/Analysis/IVDescriptors.cpp#L1018) | Is this opcode allowed for the kind |
| `getReductionOpChain` | [`getReductionOpChain`](../../llvm/lib/Analysis/IVDescriptors.cpp#L1311) | Ordered list of reduction operations |
| `isInductionPHI` | [`isInductionPHI`](../../llvm/lib/Analysis/IVDescriptors.cpp#L1681) | SCEV-only overload |
| `isInductionPHI` (PSE) | [`isInductionPHI`](../../llvm/lib/Analysis/IVDescriptors.cpp#L1634) | Overload that can add predicates |
| `isFPInductionPHI` | [`isFPInductionPHI`](../../llvm/lib/Analysis/IVDescriptors.cpp#L1467) | Floating-point counter |
| `isConditionalInductionPHI` | [`isConditionalInductionPHI`](../../llvm/lib/Analysis/IVDescriptors.cpp#L1748) | Counter that sometimes advances |
| `canVectorizeInstr` | [`canVectorizeInstr`](../../llvm/lib/Transforms/Vectorize/LoopVectorizationLegality.cpp#L882) | Main client, shows the order |
