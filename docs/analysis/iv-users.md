# IV Users

IV Users lists the places in a loop where a value derived from an induction variable (IV, a loop counter or a pointer that advances by a fixed step) is finally *used*: an address in a load or store, an operand of the exit comparison, and so on. It starts at the header PHIs and walks forward through every value whose [SCEV](scalar-evolution.md) expression it understands. Loop Strength Reduction (LSR) is its real client; no other transformation uses it.

| Item | Value |
|---|---|
| `opt` name | `print<iv-users>` ([`IVUsersPrinterPass`](../../llvm/lib/Passes/PassRegistry.def#L819)); analysis name `iv-users` ([`IVUsersAnalysis`](../../llvm/lib/Passes/PassRegistry.def#L787)) |
| Entry point | [`IVUsersAnalysis::run`](../../llvm/lib/Analysis/IVUsers.cpp#L36); legacy [`IVUsersWrapperPass::runOnLoop`](../../llvm/lib/Analysis/IVUsers.cpp#L309) |
| Main files | `llvm/lib/Analysis/IVUsers.cpp`, `llvm/include/llvm/Analysis/IVUsers.h` |
| Kind | Loop analysis |
| Pipeline position | Not in the default middle-end pipeline (no reference in PassBuilderPipelines.cpp). Computed when LSR runs, which the code generator schedules in [`createLoopStrengthReducePass`](../../llvm/lib/CodeGen/TargetPassConfig.cpp#L715) |

## Diagram 1: High-level architecture

```mermaid
flowchart TD
  L["Loop header PHIs"]
  IU["IVUsers<br/>IVUsers.h:92"]
  PR["Processed: visited instructions<br/>IVUsers.h:99"]
  LIST["IVUses: list of IVStrideUse<br/>IVUsers.h:103"]
  EPH["EphValues: values only feeding assumes<br/>IVUsers.h:106"]
  USE["IVStrideUse<br/>IVUsers.h:35"]
  POST["PostIncLoops<br/>IVUsers.h:85"]
  LSR["LSRInstance, IU member<br/>LoopStrengthReduce.cpp:2145"]
  L -.-> IU
  IU -.-> PR
  IU -.-> EPH
  IU -.-> LIST
  LIST -.-> USE
  USE -.-> POST
  LSR -.-> IU
```

Legend: dashed = ownership or data dependency.

- One `IVStrideUse` is a pair: the *user* instruction and the *operand* in it that could be recomputed another way.
- `Processed` holds everything the walk visited, including instructions it rejected. LSR asks about it through `isIVUserOrOperand`.
- `PostIncLoops` records loops where the user sees the counter *after* its increment, which is typical for code after the loop.
- `IVStrideUse` is a value handle: when the user instruction is deleted, its entry removes itself ([`deleted`](../../llvm/lib/Analysis/IVUsers.cpp#L368)).

## Diagram 2: Execution flow

```mermaid
flowchart TD
  A["IVUsersAnalysis::run<br/>IVUsers.cpp:36"] --> B["IVUsers constructor<br/>IVUsers.cpp:250"]
  B --> C["collectEphemeralValues<br/>IVUsers.cpp:255"]
  B --> D["AddUsersIfInteresting<br/>IVUsers.cpp:136"]
  D --> E["getSCEV<br/>IVUsers.cpp:166"]
  D --> F["isInteresting<br/>IVUsers.cpp:56"]
  D -->|"recurse into each user"| D
  D --> G["AddUser<br/>IVUsers.cpp:245"]
  D --> H["normalizeForPostIncUseIf<br/>IVUsers.cpp:218"]
  H -->|"predicate callback"| I["IVUseShouldUsePostIncValue<br/>IVUsers.cpp:97"]
  D --> J["denormalizeForPostIncUse<br/>IVUsers.cpp:226"]
```

Legend: solid = direct call (the callback is invoked by the normaliser).

- The constructor calls `AddUsersIfInteresting` once per header PHI. That function returns true for "I understood this, keep walking through it" and false for "stop here".
- When a user returns false, the walk has reached the edge of what SCEV can re-express, so that user is recorded.
- In `load a[i]`, the walk goes PHI, then GEP, then stops at the load. The recorded use is the load, with the GEP as its operand.
- *Normalising* rewrites an after-increment value in terms of the before-increment one. If converting back does not give the original, the use is dropped.

## Diagram 3: Decision flow

```mermaid
flowchart TD
  A["AddUsersIfInteresting<br/>IVUsers.cpp:136"] --> B{"Already in Processed?"}
  B -- yes --> T["return true"]
  B -- no --> C{"Integer or pointer type<br/>isSCEVable, IVUsers.cpp:144"}
  C -- no --> F["return false: caller records<br/>this instruction as a user"]
  C -- yes --> D{"PHI, or safe to speculate?<br/>isSafeToSpeculativelyExecute, IVUsers.cpp:150"}
  D -- no --> F
  D -- yes --> E{"At most 64 bits and a legal integer width?<br/>isLegalInteger, IVUsers.cpp:157"}
  E -- no --> F
  E -- yes --> G{"Only feeds an assume?<br/>EphValues, IVUsers.cpp:162"}
  G -- yes --> F
  G -- no --> H{"isInteresting expression?<br/>IVUsers.cpp:170"}
  H -- no --> F
  H -- yes --> I["Visit each user"]
  I --> J{"User itself returns true?"}
  J -- yes --> I
  J -- no --> K{"Normalisation invertible?<br/>IVUsers.cpp:230 DenormalizedISE"}
  K -- yes --> R["Keep IVStrideUse"]
  K -- no --> Q["Drop it and return false"]
```

Solid arrows are control flow.

- "Interesting" means an affine AddRec of this loop, or an add with exactly one such term. AddRecs of other loops count only if their start is interesting and their step is not.
- Division is refused because LSR may compute the expression where the original did not run.
- The legal-width test reads the module's data layout. **Without a data layout no integer width is legal, so every IV is rejected and the list is empty.** Pass `-mtriple` or add a `target datalayout` when testing.

## Diagram 4: Dependencies

```mermaid
flowchart LR
  AC["AssumptionCache"] -.-> IU["IVUsersAnalysis::run<br/>IVUsers.cpp:36"]
  LI["LoopInfo"] -.-> IU
  DT["DominatorTree"] -.-> IU
  SE["ScalarEvolution"] -.-> IU
  DL["DataLayout: legal integer widths"] -.-> IU
  N["ScalarEvolutionNormalization.cpp:115<br/>normalizeForPostIncUseIf"] -.-> IU
  IU -.-> LSR["ReduceLoopStrength<br/>LoopStrengthReduce.cpp:7218"]
  IU -.-> PRN["IVUsersPrinterPass::run<br/>IVUsersPrinter.cpp:15"]
```

Legend: dashed = data dependency.

- The first four inputs come from the standard loop analysis bundle, so using this analysis in a loop pass costs no extra function analyses.
- It changes nothing; the legacy wrapper declares `setPreservesAll`.
- The class has no custom `invalidate`, so a loop pass that changes the loop and does not name it as preserved drops it. LSR's new-pass-manager version returns the standard loop set, which does not include it.
- Latent hazard: the [move constructor `IVUsers(IVUsers &&X)`](../../llvm/include/llvm/Analysis/IVUsers.h#L112) does not copy the `LI` member. The walk finishes in the constructor, so this is harmless today, but do not call `AddUsersIfInteresting` on a cached result.

## Diagram 5: IR in, analysis result out

```llvm
loop:
  %i = phi i64 [ 0, %entry ], [ %i.next, %loop ]
  %i.next = add nuw nsw i64 %i, 1
  %p0 = getelementptr inbounds i32, ptr %a, i64 %i
  %v0 = load i32, ptr %p0, align 4
  %p1 = getelementptr inbounds i32, ptr %a, i64 %i.next
  store i32 %v0, ptr %p1, align 4
  %c = icmp slt i64 %i.next, %n
  br i1 %c, label %loop, label %exit

exit:
  %end = getelementptr inbounds i32, ptr %a, i64 %i.next
  store i32 0, ptr %end, align 4
  ret ptr %a
```

`build/bin/opt -mtriple=x86_64-- -passes='print<iv-users>' -disable-output post.ll`

```text
IV Users for loop %loop with backedge-taken count (-1 + (1 smax %n))<nsw>:
  %p0 = {%a,+,4}<nuw><%loop> in    %v0 = load i32, ptr %p0, align 4
  %i.next = {1,+,1}<nuw><nsw><%loop> (post-inc with loop %loop) in    %i.next.lcssa = phi i64 [ %i.next, %loop ]
  %i.next = {1,+,1}<nuw><nsw><%loop> in    %c = icmp slt i64 %i.next, %n
  %p1 = {(4 + %a)<nuw>,+,4}<nuw><%loop> in    store i32 %v0, ptr %p1, align 4
```

Without `-mtriple`, the same command prints only the header line, for the data-layout reason above.

```mermaid
flowchart LR
  I["phi i"] --> P0["gep p0"]
  I --> N["add i.next"]
  P0 --> U1["USE: load v0"]
  N --> P1["gep p1"]
  P1 --> U2["USE: store"]
  N --> U3["USE: icmp"]
  N --> U4["USE, post-inc: exit PHI i.next.lcssa"]
```

Legend: here solid arrows are def-use edges in the IR, which the walk follows.

- Intermediate steps (`%p0`, `%p1`, `%i.next`) are looked through; only the end points are recorded.
- The `lcssa` PHI was added by the loop pass manager's canonicalisation, which puts an exit PHI on every value that leaves a loop. It is post-inc because it runs after the latch.

## Relevance to predictive commoning

- Barely relevant to building the pass. You need the memory accesses of a loop, and walking the loads and stores and calling `getSCEV` on their pointers is simpler and has no data-layout or 64-bit limits.
- It matters *downstream*. Each load you remove deletes one address use, so LSR has fewer formulas to serve and may need fewer IVs. On the other side, each PHI you add occupies a register. Inferred, not checked in detail: LSR counts registers for its own address formulas, so it would not account for yours.
- The new PHIs carry loaded values, whose SCEV is an unknown, so this analysis ignores them.

## Key source locations

| Function | Location | Role |
|---|---|---|
| `IVUsers::IVUsers` | [`IVUsers`](../../llvm/lib/Analysis/IVUsers.cpp#L250) | Seeds the walk from header PHIs |
| `AddUsersIfInteresting` | [`AddUsersIfInteresting`](../../llvm/lib/Analysis/IVUsers.cpp#L136) | Recursive walk and filters |
| `isInteresting` | [`isInteresting`](../../llvm/lib/Analysis/IVUsers.cpp#L56) | Which expressions LSR can handle |
| `IVUseShouldUsePostIncValue` | [`IVUseShouldUsePostIncValue`](../../llvm/lib/Analysis/IVUsers.cpp#L97) | Before- or after-increment choice |
| `AddUser` | [`AddUser`](../../llvm/lib/Analysis/IVUsers.cpp#L245) | Append a use; LSR also calls it |
| `getExpr` | [`getExpr`](../../llvm/lib/Analysis/IVUsers.cpp#L333) | Normalised expression of a use |
| `getStride` | [`getStride`](../../llvm/lib/Analysis/IVUsers.cpp#L355) | Step of a use in a given loop |
| `normalizeForPostIncUse` | [`normalizeForPostIncUse`](../../llvm/lib/Analysis/ScalarEvolutionNormalization.cpp#L97) | Post-inc to pre-inc rewrite |
| `print` | [`print`](../../llvm/lib/Analysis/IVUsers.cpp#L264) | Output shown above |
