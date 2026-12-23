# Loop Access Analysis (LAA)

LAA answers one question about an **innermost** loop: "can several iterations run at once without breaking the order of memory accesses?" It classifies each pair of accesses that includes at least one store, and, when it cannot decide at compile time, describes the runtime checks that would decide it. It was built for the loop vectorizer, and [LoopLoadElimination](../transforms/loop-load-elimination.md) reuses it to forward stores to loads. **It never reports load-to-load reuse**: two reads are declared independent before any distance is computed.

| Item | Value |
|---|---|
| Analysis name | `access-info` ([`LoopAccessAnalysis`](../../llvm/lib/Passes/PassRegistry.def#L364)); print it with `print<access-info>` |
| Entry point | [`LoopAccessInfoManager::getInfo`](../../llvm/lib/Analysis/LoopAccessAnalysis.cpp#L4359), lazily, once per loop |
| Main files | `llvm/lib/Analysis/LoopAccessAnalysis.cpp`, `llvm/include/llvm/Analysis/LoopAccessAnalysis.h` |
| Kind | Function analysis whose result is a per-loop cache |
| In -O2/-O3 | No slot of its own; computed when a user asks. Scheduled users: [`LoopDistributePass`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L1550), [`LoopVectorizePass`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L1255), [`LoopLoadEliminationPass`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L1301) |

Terms used below:

- **SCEV** (scalar evolution): LLVM's symbolic formula for a value. `{%A,+,4}<%loop>` means "starts at `%A`, grows by 4 each iteration"; this form is called an *AddRec*. See [scalar-evolution](scalar-evolution.md).
- **Stride**: how far a pointer moves per iteration, in elements.
- **Dependence distance**: here, the **byte** difference between two addresses in the *same* iteration, `Sink - Src`. It is not a number of iterations.
- **Backedge-taken count (BTC)**: number of times the loop jumps back to its header; trip count minus one.

## Diagram 1: High-level architecture

```mermaid
flowchart TD
  MGR["LoopAccessInfoManager<br/>LoopAccessAnalysis.h:1037"]
  LAI["LoopAccessInfo<br/>LoopAccessAnalysis.h:757"]
  AA["AccessAnalysis<br/>LoopAccessAnalysis.cpp:1669"]
  MDC["MemoryDepChecker<br/>LoopAccessAnalysis.h:102"]
  RPC["RuntimePointerChecking<br/>LoopAccessAnalysis.h:558"]
  DEP["Dependence<br/>LoopAccessAnalysis.h:123"]
  GRP["RuntimeCheckingPtrGroup<br/>LoopAccessAnalysis.h:509"]
  PSE["PredicatedScalarEvolution member PSE<br/>LoopAccessAnalysis.h:883"]
  STR["SymbolicStrides<br/>LoopAccessAnalysis.h:928"]
  MGR -->|"creates and caches"| LAI
  LAI -->|"creates, local to analyzeLoop"| AA
  LAI -->|"owns"| MDC
  LAI -->|"owns"| RPC
  LAI -->|"owns"| PSE
  LAI -->|"owns"| STR
  MDC -->|"records list of"| DEP
  RPC -->|"builds list of"| GRP
  AA -.->|"fills with pointer bounds"| RPC
  AA -.->|"chooses pairs to test"| MDC
```

*Solid = creates, owns or records. Dashed = data flow.*

- `LoopAccessInfo` is the result object for one loop. The rest are its parts.
- `AccessAnalysis` is a temporary helper. It sorts pointers into groups that may touch the same memory and decides which groups contain a write worth checking.
- `MemoryDepChecker` does the compile-time distance arithmetic. `RuntimePointerChecking` holds the fallback: address ranges to compare before entering the loop.
- `PSE` is SCEV plus a list of *assumptions* (for example "`%S` equals 1"). If that list is not empty, every answer holds only when the assumptions are checked at runtime.

## Diagram 2: Execution flow

### 2a: From request to verdict

```mermaid
sequenceDiagram
  participant P as Client pass
  participant M as LoopAccessInfoManager
  participant L as LoopAccessInfo
  participant A as AccessAnalysis
  participant D as MemoryDepChecker
  P->>M: getInfo (LoopAccessAnalysis.cpp:4359)
  M->>L: LoopAccessInfo constructor (LoopAccessAnalysis.cpp:4279)
  L->>L: canAnalyzeLoop (LoopAccessAnalysis.cpp:3644)
  L->>L: analyzeLoop (LoopAccessAnalysis.cpp:3682)
  L->>D: addAccess for each load and store (LoopAccessAnalysis.cpp:2910)
  L->>L: collectStridedAccess (LoopAccessAnalysis.cpp:4200)
  Note over L: no stores at all: return true here, nothing is recorded
  L->>A: addStore, then addLoad (LoopAccessAnalysis.cpp:1697)
  L->>A: buildDependenceSets (LoopAccessAnalysis.cpp:2597)
  L->>A: canCheckPtrAtRT (LoopAccessAnalysis.cpp:2381)
  L->>D: areDepsSafe, only if isDependencyCheckNeeded (LoopAccessAnalysis.cpp:3538)
  opt unsafe, but shouldRetryWithRuntimeChecks
    L->>A: canCheckPtrAtRT again, now using Unknown dependences
    L->>A: resetDepChecks removes Unknown entries (LoopAccessAnalysis.cpp:1746)
  end
  L-->>P: CanVecMem, dependences, checks, predicates
```

The order matters. LAA first tries to prepare runtime checks between *different* objects, then tests pairs inside the *same* object. If a same-object pair comes out as `Unknown`, it retries and covers that pair with a runtime check too. After a successful retry the `Unknown` entries are **deleted from the dependence list**, so an empty list does not by itself mean "no conflicts" (see the relevance section).

### 2b: Testing one pair

```mermaid
flowchart TD
  S["areDepsSafe<br/>LoopAccessAnalysis.cpp:3538"] --> I["isDependent<br/>LoopAccessAnalysis.cpp:3304"]
  I --> G["getDependenceDistanceStrideAndSize<br/>LoopAccessAnalysis.cpp:3174"]
  G --> ST["getPtrStride<br/>LoopAccessAnalysis.cpp:2740"]
  ST --> R["replaceSymbolicStrideSCEV<br/>LoopAccessAnalysis.cpp:119"]
  ST --> SA["getStrideFromAddRec<br/>LoopAccessAnalysis.cpp:1843"]
  ST --> NW["isNoWrap<br/>LoopAccessAnalysis.cpp:1900"]
  I --> SD["isSafeDependenceDistance<br/>LoopAccessAnalysis.cpp:3064"]
  I --> SI["areStridedAccessesIndependent<br/>LoopAccessAnalysis.cpp:3113"]
  I --> SL["couldPreventStoreLoadForward<br/>LoopAccessAnalysis.cpp:2991"]
  I --> BA["areAccessesCompletelyBeforeOrAfter<br/>LoopAccessAnalysis.cpp:3142"]
```

*Solid = direct call.*

For every pair, LAA needs both strides and the address difference. `getPtrStride` gives up unless the pointer moves by a constant whole number of elements and does not wrap around the address space (proven, or recorded as an assumption in `PSE`). The remaining helpers are special cases that prove a pair harmless, or decide how wide a vector may safely be.

## Diagram 3: Decision flow

### 3a: Can the loop be analyzed at all?

```mermaid
flowchart TD
  A{"isInnermost?<br/>LoopAccessAnalysis.cpp:3651"} -->|"no"| R["not analyzed<br/>canVectorizeMemory is false"]
  A -->|"yes"| B{"getNumBackEdges is 1?<br/>LoopAccessAnalysis.cpp:3658"}
  B -->|"no"| R
  B -->|"yes"| C{"getSymbolicMaxBackedgeTakenCount known?<br/>LoopAccessAnalysis.cpp:3669"}
  C -->|"no"| R
  C -->|"yes"| D{"Only isSimple loads and stores,<br/>or vectorizable calls?<br/>LoopAccessAnalysis.cpp:3779"}
  D -->|"no"| R
  D -->|"yes"| E{"Any Stores?<br/>LoopAccessAnalysis.cpp:3825"}
  E -->|"no"| OK["safe, empty dependence list"]
  E -->|"yes"| F{"HasCompletePtrRtChecking?<br/>LoopAccessAnalysis.cpp:3946"}
  F -->|"no"| R
  F -->|"yes"| G["test pairs, diagram 3b"]
```

*Solid = control flow.*

"Simple" means neither volatile nor atomic. A read-only loop exits early: with no writes nothing can conflict, so LAA has nothing to say. A loop with stores is also rejected if it contains a *convergent* call. The read-only case is precisely where predictive commoning is easiest, and LAA's dependence list is empty for it.

### 3b: Classifying one pair

```mermaid
flowchart TD
  A{"Both reads: AIsWrite and<br/>BIsWrite false?<br/>LoopAccessAnalysis.cpp:3183"} -->|"yes"| N["NoDep"]
  A -->|"no"| B{"Constant strides<br/>StrideAPtr and StrideBPtr?<br/>LoopAccessAnalysis.cpp:3230"}
  B -->|"no"| IU["IndirectUnsafe"]
  B -->|"yes"| C{"StrideAPtrInt or StrideBPtrInt zero?<br/>LoopAccessAnalysis.cpp:3241"}
  C -->|"yes"| C2["InvariantUnsafe, NoDep or Unknown"]
  C -->|"no"| D{"Too far apart or interleaved?<br/>isSafeDependenceDistance<br/>LoopAccessAnalysis.cpp:3345"}
  D -->|"yes"| N
  D -->|"no"| E{"isKnownNonPositive distance?<br/>LoopAccessAnalysis.cpp:3374"}
  E -->|"yes"| F["Forward or<br/>ForwardButPreventsForwarding"]
  E -->|"no"| G{"MinDistance above zero?<br/>LoopAccessAnalysis.cpp:3432"}
  G -->|"no"| U["Unknown, or NoDep if<br/>ranges are disjoint"]
  G -->|"yes"| H{"MinDistanceNeeded fits?<br/>LoopAccessAnalysis.cpp:3486"}
  H -->|"no, constant distance"| BK["Backward"]
  H -->|"yes"| V["BackwardVectorizable and variants"]
```

*Solid = control flow. Simplified: mismatched sizes, opposite stride directions and address-space mismatches mostly end in `Unknown`.*

- **The first diamond is the key one for this project.** Two reads return `NoDep` immediately.
- The names describe *program order versus memory order*. The first access in the text of the loop is always `Source`. `Forward`: the textually earlier access also reaches the shared address first, or in the same iteration. `Backward`: the textually later access reached it first, in an earlier iteration.
- `Backward` blocks vectorization; `BackwardVectorizable` permits it up to a limited width. `Unknown` can be rescued by a runtime check.

| `DepType` | Meaning | [`isSafeForVectorization`](../../llvm/lib/Analysis/LoopAccessAnalysis.cpp#L2931) |
|---|---|---|
| `Forward`, `BackwardVectorizable` | order kept, or distance large enough | Safe |
| `Unknown` | direction or distance not known | Possibly safe with runtime checks |
| `Backward`, `ForwardButPreventsForwarding`, `BackwardVectorizableButPreventsForwarding` | real or performance hazard | Unsafe |
| `IndirectUnsafe`, `InvariantUnsafe` | address like `A[B[i]]`; same fixed address with a write | Unsafe |

## Diagram 4: Dependencies

```mermaid
flowchart LR
  SE["ScalarEvolutionAnalysis<br/>LoopAccessAnalysis.cpp:4403"] -.-> LAA["LoopAccessAnalysis::run<br/>LoopAccessAnalysis.cpp:4401"]
  AAM["AAManager<br/>LoopAccessAnalysis.cpp:4404"] -.-> LAA
  DT["DominatorTreeAnalysis<br/>LoopAccessAnalysis.cpp:4405"] -.-> LAA
  LI["LoopAnalysis<br/>LoopAccessAnalysis.cpp:4406"] -.-> LAA
  TTI["TargetIRAnalysis<br/>LoopAccessAnalysis.cpp:4407"] -.-> LAA
  MISC["TargetLibraryAnalysis, AssumptionAnalysis<br/>LoopAccessAnalysis.cpp:4408"] -.-> LAA
  LAA -.-> LV["LoopVectorizationLegality<br/>LoopVectorizationLegality.cpp:1231"]
  LAA -.-> LLE["LoopLoadElimination: getInfo<br/>LoopLoadElimination.cpp:675"]
  LAA -.-> LD["LoopDistribute: getInfo<br/>LoopDistribute.cpp:651"]
  LAA -.-> VER["LoopVersioning: getInfo<br/>LoopVersioning.cpp:318"]
  LAA -.-> LVL["LoopVersioningLICM: getInfo<br/>LoopVersioningLICM.cpp:366"]
```

*Dashed = uses the result of. Left side are inputs, right side are clients.*

- LAA only reads IR, so it invalidates nothing. Its own result is dropped when alias analysis, SCEV, loop info or the dominator tree is invalidated ([`invalidate`](../../llvm/lib/Analysis/LoopAccessAnalysis.cpp#L4383)).
- After changing a loop, call [`LoopAccessInfoManager::clear`](../../llvm/lib/Analysis/LoopAccessAnalysis.cpp#L4371). It removes only entries that hold runtime checks or predicates, since those cache SCEVs.
- Alias queries use *cross-iteration mode* ([`enableCrossIterationMode`](../../llvm/lib/Analysis/LoopAccessAnalysis.cpp#L1684)), so "no alias" means none in any pair of iterations. A new pass comparing loop-carried accesses needs the same setting.

## Diagram 5: IR in, analysis result out

Source: `for (i = 0; i < 1000; i++) A[i+4] = A[i] + A[i+2];` Among the loads, `A[i]` rereads what `A[i+2]` loaded two iterations earlier. Loop body only; the counter runs from 0 to 999:

```llvm
loop:
  %i = phi i64 [ 0, %entry ], [ %i.next, %loop ]
  %p0 = getelementptr inbounds i32, ptr %A, i64 %i
  %l0 = load i32, ptr %p0, align 4
  %i2 = add nuw nsw i64 %i, 2
  %p2 = getelementptr inbounds i32, ptr %A, i64 %i2
  %l2 = load i32, ptr %p2, align 4
  %s = add i32 %l0, %l2
  %i4 = add nuw nsw i64 %i, 4
  %p4 = getelementptr inbounds i32, ptr %A, i64 %i4
  store i32 %s, ptr %p4, align 4
```

`build/bin/opt -passes='print<access-info>' -disable-output flow.ll` (empty trailing sections trimmed):

```text
Memory dependences are safe with a maximum safe vector width of 64 bits, with a maximum safe store-load forward width of 64 bits
Dependences:
  BackwardVectorizable:
      %l2 = load i32, ptr %p2, align 4 -> 
      store i32 %s, ptr %p4, align 4

  BackwardVectorizable:
      %l0 = load i32, ptr %p0, align 4 -> 
      store i32 %s, ptr %p4, align 4
```

```mermaid
flowchart LR
  L0["l0: load A at i"] -->|"BackwardVectorizable"| ST["store A at i+4"]
  L2["l2: load A at i+2"] -->|"BackwardVectorizable"| ST
  L0 -.->|"real reuse, 2 iterations,<br/>NOT reported by LAA"| L2
```

*Solid = printed by LAA. Dashed = exists in the program but absent from the output.*

Three accesses give three pairs, but only two are printed. The load-load pair is missing although all three pointers were in the same dependence set. Running the same command with `-debug-only=loop-accesses` (needs a build with assertions) confirms it: LAA prints a `Distance for` line for the two load-store pairs and none for `%l0`/`%l2`. The load-to-load reuse does show up in [dependence-analysis](dependence-analysis.md) for the same file.

**Symbolic strides.** For `B[i] = A[i * S]` with `A` and `B` possibly overlapping, the output is `safe with run-time checks` plus:

```text
SCEV assumptions:
Equal predicate: %S == 1

Expressions re-written:
[PSE]  %p0 = getelementptr inbounds i32, ptr %A, i64 %iS:
  {%A,+,(4 * %S)}<%loop>
  --> {%A,+,4}<%loop>
```

[`collectStridedAccess`](../../llvm/lib/Analysis/LoopAccessAnalysis.cpp#L4200) noticed the invariant multiplier and LAA *speculated* that it is 1 (option [`laa-speculate-unit-stride`](../../llvm/lib/Analysis/AnalysisOptions.td#L337), on by default). The answer is valid only in a loop version guarded by `S == 1`.

## Relevance to predictive commoning

- **Do not look for reuse candidates in `getDependences()`.** Read-after-read pairs are dropped at [`AIsWrite`](../../llvm/lib/Analysis/LoopAccessAnalysis.cpp#L3183), and read-only loops return even earlier. Removing that check would feed new entries to the vectorizer and others, so a separate query is cleaner.
- **Compute load-load distance with LAA's free functions instead.** [`getPointersDiff`](../../llvm/lib/Analysis/LoopAccessAnalysis.cpp#L2775) returns the constant element gap `B - A` between two pointers (pass `StrictCheck=true` so partial elements are rejected), and [`getPtrStride`](../../llvm/lib/Analysis/LoopAccessAnalysis.cpp#L2740) the elements moved per iteration. When both loads have the same stride and it divides the gap, `gap / stride` is the reuse distance in iterations. Neither needs a `LoopAccessInfo`. Pass no `Predicates` to `getPtrStride` unless you will emit the checks.
- **Do use LAA for the store side**: is any store able to overwrite the value between the two loads? This is how [`findStoreToLoadDependences`](../../llvm/lib/Transforms/Scalar/LoopLoadElimination.cpp#L174) consumes it.
- **An empty list is not proof of safety.** Check all of these: `canVectorizeMemory()`; `getRuntimePointerChecking()->Need` (pairs in different objects are never listed, and `Unknown` pairs are removed after a retry); `getPSE().getPredicate().isAlwaysTrue()`; and that `getDependences()` is not null, which happens at 100 dependences ([`max-dependences`](../../llvm/lib/Analysis/AnalysisOptions.td#L340)).
- **`A[i] = A[i] + 1` through one pointer value is omitted**: when that is the only access pattern, no check is needed and the list stays empty (documented in the [`FIXME: If we only have loop-independent forward dependences`](../../llvm/include/llvm/Analysis/LoopAccessAnalysis.h#L143) comment, reproduced with `opt`). Treat stores to a candidate's own address yourself.
- LAA's "safe" means *safe to vectorize*. `Backward` is unsafe for LAA but perfectly usable for store-to-load reuse.

## Key source locations

| Function | Location | Role |
|---|---|---|
| `LoopAccessAnalysis::run` | [`LoopAccessAnalysis::run`](../../llvm/lib/Analysis/LoopAccessAnalysis.cpp#L4401) | gathers input analyses, returns the lazy manager |
| `canAnalyzeLoop` | [`canAnalyzeLoop`](../../llvm/lib/Analysis/LoopAccessAnalysis.cpp#L3644) | loop shape requirements |
| `analyzeLoop` | [`analyzeLoop`](../../llvm/lib/Analysis/LoopAccessAnalysis.cpp#L3682) | main driver |
| `buildDependenceSets` | [`buildDependenceSets`](../../llvm/lib/Analysis/LoopAccessAnalysis.cpp#L2597) | groups pointers, selects those needing checks |
| `areDepsSafe` | [`areDepsSafe`](../../llvm/lib/Analysis/LoopAccessAnalysis.cpp#L3538) | loops over pairs, records dependences |
| `isDependent` | [`isDependent`](../../llvm/lib/Analysis/LoopAccessAnalysis.cpp#L3304) | classifies one pair |
| read-read exit | [`AIsWrite`](../../llvm/lib/Analysis/LoopAccessAnalysis.cpp#L3183) | returns `NoDep` for two loads |
| `DepType` | [`DepType`](../../llvm/include/llvm/Analysis/LoopAccessAnalysis.h#L125) | all dependence kinds, with comments |
| `generateChecks` | [`RuntimePointerChecking::generateChecks`](../../llvm/lib/Analysis/LoopAccessAnalysis.cpp#L648) | groups pointers and builds range comparisons |
| `needsChecking` | [`needsChecking`](../../llvm/lib/Analysis/LoopAccessAnalysis.cpp#L1595) | also skips read-read pairs |
| `getStartAndEndForAccess` | [`getStartAndEndForAccess`](../../llvm/lib/Analysis/LoopAccessAnalysis.cpp#L367) | address range covered by a pointer |
