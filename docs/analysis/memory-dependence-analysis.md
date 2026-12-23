# Memory Dependence Analysis (memdep)

Memdep answers: "scanning backwards from this load, which instruction defines or may overwrite the value, in this block and in each predecessor block?" It scans real instructions and caches results lazily. While crossing blocks it rewrites the address for each predecessor (**PHI translation**), including across a loop's backedge. That is how GVN discovers that `a[i]` was loaded as `a[i+1]` one iteration earlier.

| Item | Value |
|---|---|
| Name for `opt` | analysis [`memdep`](../../llvm/lib/Passes/PassRegistry.def#L383) (use `require<memdep>`); no printer pass is registered for it |
| Entry point | [`MemoryDependenceAnalysis::run`](../../llvm/lib/Analysis/MemoryDependenceAnalysis.cpp#L1688) |
| Main files | [MemoryDependenceAnalysis.cpp](../../llvm/lib/Analysis/MemoryDependenceAnalysis.cpp), [MemoryDependenceAnalysis.h](../../llvm/include/llvm/Analysis/MemoryDependenceAnalysis.h), [PHITransAddr.cpp](../../llvm/lib/Analysis/PHITransAddr.cpp) |
| Kind | Function analysis, lazy |
| Default pipeline | Computed on demand by [`GVNPass`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L664), its only requester in `llvm/lib` ([`MemoryDependenceAnalysis`](../../llvm/lib/Transforms/Scalar/GVN.cpp#L1205)) |

## Diagram 1: High-level architecture

```mermaid
flowchart TD
  A["MemoryDependenceAnalysis::run<br/>MemoryDependenceAnalysis.cpp:1688"] --> R["MemoryDependenceResults<br/>MemoryDependenceAnalysis.h:291"]
  R --> L["getDependency, this block<br/>MemoryDependenceAnalysis.cpp:605"]
  R --> N["getNonLocalPointerDependency, other blocks<br/>MemoryDependenceAnalysis.cpp:800"]
  R --> C["getNonLocalCallDependency, calls<br/>MemoryDependenceAnalysis.cpp:676"]
  L -.-> MR["MemDepResult<br/>MemoryDependenceAnalysis.h:38"]
  N -.-> NR["NonLocalDepResult<br/>MemoryDependenceAnalysis.h:245"]
  NR -.-> MR
  N --> P["PHITransAddr<br/>PHITransAddr.h:70"]
  L -.-> LC["LocalDeps cache<br/>MemoryDependenceAnalysis.cpp:610"]
  N -.-> PC["NonLocalPointerDeps cache<br/>MemoryDependenceAnalysis.cpp:1041"]
```
Legend: solid = calls, constructs or offers as API; dashed = returns or reads/writes.

A `MemDepResult` is one of:

| Kind | Meaning for a load |
|---|---|
| [`Def`](../../llvm/include/llvm/Analysis/MemoryDependenceAnalysis.h#L86) | This instruction supplies the value (must-alias load or store, or the allocation itself) |
| [`Clobber`](../../llvm/include/llvm/Analysis/MemoryDependenceAnalysis.h#L61) | This instruction may overwrite it, or overlaps partially |
| [`NonLocal`](../../llvm/include/llvm/Analysis/MemoryDependenceAnalysis.h#L103) | Nothing in this block; look at predecessors |
| [`NonFuncLocal`](../../llvm/include/llvm/Analysis/MemoryDependenceAnalysis.h#L106) | Reached the top of the entry block with nothing found |
| [`Select`](../../llvm/include/llvm/Analysis/MemoryDependenceAnalysis.h#L110) | The address is a select and both arms were found |
| [`Unknown`](../../llvm/include/llvm/Analysis/MemoryDependenceAnalysis.h#L112) | Gave up (limit hit, or the address could not be translated) |

Always check `Unknown` separately: it is neither `Def` nor `Clobber`, and must be treated as unsafe.

## Diagram 2: Execution flow

```mermaid
sequenceDiagram
  participant G as GVN processNonLocalLoad
  participant M as MemoryDependenceResults
  participant P as PHITransAddr
  participant A as BatchAAResults
  G->>M: getNonLocalPointerDependency (GVN.cpp:2415)
  M->>M: getNonLocalPointerDepFromBB, first block skipped (MemoryDependenceAnalysis.cpp:851)
  M->>P: needsPHITranslationFromBlock (MemoryDependenceAnalysis.cpp:1199)
  M->>P: translateValue for each predecessor (MemoryDependenceAnalysis.cpp:1259)
  P-->>M: address in predecessor, or null
  M->>M: getNonLocalPointerDepFromBB, recursive (MemoryDependenceAnalysis.cpp:1351)
  M->>M: getNonLocalInfoForBlock (MemoryDependenceAnalysis.cpp:1183)
  M->>M: getSimplePointerDependencyFrom (MemoryDependenceAnalysis.cpp:917)
  M->>A: alias, for each load or store (MemoryDependenceAnalysis.cpp:468)
  M-->>G: list of block, result, translated address
```

All arrows are direct calls or returns. GVN first asks [`getDependency`](../../llvm/lib/Transforms/Scalar/GVN.cpp#L3254) for the local answer and comes here only if that is non-local.

In a single-block loop, the load's predecessors are the preheader and the **loop block itself**. For the second one memdep scans the loop body from the bottom, with the address translated to what it was on the backedge. The scan therefore runs in the previous iteration's frame.

## Diagram 3: Decision flow

### 3a. Scan inside one block

```mermaid
flowchart TD
  S["getSimplePointerDependencyFrom<br/>previous instruction<br/>MemoryDependenceAnalysis.cpp:332"] --> L{"scan limit hit?<br/>getUnknown<br/>MemoryDependenceAnalysis.cpp:401"}
  L -->|yes| U["Unknown"]
  L -->|no| K{"kind of instruction"}
  K -->|load| LA{"BatchAA.alias LoadLoc<br/>MemoryDependenceAnalysis.cpp:468"}
  LA -->|MustAlias| D["Def"]
  LA -->|PartialAlias with offset| CL["Clobber"]
  LA -->|NoAlias or MayAlias| S
  K -->|store| SA{"BatchAA.alias StoreLoc<br/>MemoryDependenceAnalysis.cpp:536"}
  SA -->|MustAlias| D
  SA -->|NoAlias| S
  SA -->|MayAlias| SP{"isStorePreservingMemoryLocation<br/>MemoryDependenceAnalysis.cpp:544"}
  SP -->|yes| S
  SP -->|no| CL
  K -->|call or other| MR{"getModRefInfo<br/>MemoryDependenceAnalysis.cpp:580"}
  MR -->|no effect, or only reads| S
  MR -->|may write| CL
```
Legend: arrows are control flow, for a plain (non-volatile, non-atomic) load query. Reaching the top of the block gives `NonLocal`, or `NonFuncLocal` in the entry block.

A `MayAlias` *load* is skipped, because reading cannot change the value. A `MayAlias` *store* stops the scan. Volatile and atomic accesses have extra rules in the same function. The scan limit is [`memdep-block-scan-limit`](../../llvm/lib/Analysis/AnalysisOptions.td#L382), default 100 instructions.

### 3b. Moving to predecessor blocks

```mermaid
flowchart TD
  B["block is transparent"] --> N{"needsPHITranslationFromBlock<br/>MemoryDependenceAnalysis.cpp:1199"}
  N -->|no| V{"pred seen with another pointer?<br/>lookupNonLocalPointerDepVisited<br/>MemoryDependenceAnalysis.cpp:1210"}
  V -->|no| W["scan pred with same address"]
  V -->|yes| F["PredTranslationFailure<br/>MemoryDependenceAnalysis.cpp:1383"]
  N -->|yes| I{"isPotentiallyPHITranslatable<br/>MemoryDependenceAnalysis.cpp:1237"}
  I -->|no| F
  I -->|yes| T{"translateValue found an address?<br/>MemoryDependenceAnalysis.cpp:1259"}
  T -->|yes| R["recurse into pred with new address"]
  T -->|no| SE{"translateSelectArms worked?<br/>MemoryDependenceAnalysis.cpp:1266"}
  SE -->|yes| SR["Select result"]
  SE -->|no| U["Unknown for that pred"]
  F --> U2["Unknown for this block, or whole query fails<br/>if SkipFirstBlock<br/>MemoryDependenceAnalysis.cpp:1405"]
```
Legend: arrows are control flow.

PHI translation is syntactic. [`canPHITrans`](../../llvm/lib/Analysis/PHITransAddr.cpp#L28) accepts only PHIs, GEPs, casts and `add x, constant`. After substituting the incoming PHI value, [`translateSubExpr`](../../llvm/lib/Analysis/PHITransAddr.cpp#L128) simplifies the expression, and otherwise needs an **already existing** identical instruction that dominates the predecessor. If the program does not compute that address, the result is `Unknown`. Further limits: [`memdep-block-number-limit`](../../llvm/lib/Analysis/AnalysisOptions.td#L379) (200 blocks), [`NumResultsLimit`](../../llvm/lib/Analysis/MemoryDependenceAnalysis.cpp#L73) (100 results).

### What holds across iterations?

- [`getDependency`](../../llvm/lib/Analysis/MemoryDependenceAnalysis.cpp#L605) is **same block, same iteration only**. It never crosses a backedge.
- [`getNonLocalPointerDependency`](../../llvm/lib/Analysis/MemoryDependenceAnalysis.cpp#L800) does cross the backedge, but only after moving the address to the predecessor's frame. A `Def` in the loop block then means "the value from the *previous* iteration", not this one.
- It effectively looks **one iteration back** along the backedge for a varying address. Each block may be visited with only one address per query ([`setNonLocalPointerDepVisited`](../../llvm/lib/Analysis/MemoryDependenceAnalysis.cpp#L987)), so a second lap with a new address is reported as `Unknown`.
- Memdep never turns on AA's cross-iteration mode (the name `MayBeCrossIteration` does not occur in the file). inferred: this is sound because translated address and scanned instructions are both taken in the same iteration's frame.

## Diagram 4: Dependencies

```mermaid
flowchart LR
  AA["AAManager<br/>MemoryDependenceAnalysis.cpp:1689"] --> M["MemoryDependenceAnalysis::run<br/>MemoryDependenceAnalysis.cpp:1688"]
  AC["AssumptionAnalysis<br/>MemoryDependenceAnalysis.cpp:1690"] --> M
  TLI["TargetLibraryAnalysis<br/>MemoryDependenceAnalysis.cpp:1691"] --> M
  DT["DominatorTreeAnalysis<br/>MemoryDependenceAnalysis.cpp:1692"] --> M
  EEA["EarliestEscapeAnalysis<br/>MemoryDependenceAnalysis.h:381"] -.-> M
  PT["PHITransAddr<br/>MemoryDependenceAnalysis.cpp:839"] -.-> M
  M -.-> G["GVN getNonLocalPointerDependency<br/>GVN.cpp:2415"]
```
Legend: solid = analysis requested; dashed = helper object, or client.

- [`invalidate`](../../llvm/lib/Analysis/MemoryDependenceAnalysis.cpp#L1734) drops the result when it is not preserved, or when AA, the assumption cache or the dominator tree is invalidated.
- The caches hold raw instruction pointers. A client that deletes instructions must call [`removeInstruction`](../../llvm/lib/Analysis/MemoryDependenceAnalysis.cpp#L1477), and [`invalidateCachedPointerInfo`](../../llvm/lib/Analysis/MemoryDependenceAnalysis.cpp#L1463) when it changes what is known about a pointer.
- GVN can use MemorySSA instead: [`isMemDepEnabled`](../../llvm/lib/Transforms/Scalar/GVN.cpp#L1172) turns memdep off when MemorySSA mode is on. Memdep is the default.

## Diagram 5: IR in, analysis result out

There is no printer, so the example shows memdep through its client, GVN. Input `loop.ll`, function `f`:

```llvm
define i32 @f(ptr noalias %a, ptr noalias %b, i64 %n) {
entry:
  br label %loop
loop:
  %iv = phi i64 [ 0, %entry ], [ %iv.next, %loop ]
  %iv.next = add nuw nsw i64 %iv, 1
  %p0 = getelementptr inbounds i32, ptr %a, i64 %iv
  %p1 = getelementptr inbounds i32, ptr %a, i64 %iv.next
  %q = getelementptr inbounds i32, ptr %b, i64 %iv
  %x0 = load i32, ptr %p0, align 4      ; a[i]
  %x1 = load i32, ptr %p1, align 4      ; a[i+1]
  %s = add i32 %x0, %x1
  store i32 %s, ptr %q, align 4         ; b[i]
  %c = icmp slt i64 %iv.next, %n
  br i1 %c, label %loop, label %exit
exit:
  ret i32 0
}
```

`build/bin/opt -passes=gvn -S loop.ll` (real output, function `f`):

```llvm
define i32 @f(ptr noalias %a, ptr noalias %b, i64 %n) {
entry:
  %x0.pre = load i32, ptr %a, align 4
  br label %loop

loop:                                             ; preds = %loop, %entry
  %x0 = phi i32 [ %x0.pre, %entry ], [ %x1, %loop ]
  %iv = phi i64 [ 0, %entry ], [ %iv.next, %loop ]
  %iv.next = add nuw nsw i64 %iv, 1
  %p0 = getelementptr inbounds i32, ptr %a, i64 %iv
  %p1 = getelementptr inbounds i32, ptr %a, i64 %iv.next
  %q = getelementptr inbounds i32, ptr %b, i64 %iv
  %x1 = load i32, ptr %p1, align 4
  %s = add i32 %x0, %x1
  store i32 %s, ptr %q, align 4
  %c = icmp slt i64 %iv.next, %n
  br i1 %c, label %loop, label %exit

exit:                                             ; preds = %loop
  ret i32 0
}
```

`-debug-only=gvn` prints `GVN REMOVING PRE LOAD:   %x0 = load i32, ptr %p0, align 4`.

```mermaid
flowchart TD
  Q["query: load x0 from p0 = a + iv"] --> E["edge from entry: iv is 0"]
  Q --> K["backedge: iv becomes iv.next"]
  E --> E1["address simplifies to a"]
  E1 --> E2["no definition found: load must be inserted"]
  K --> K1["existing p1 = a + iv.next matches"]
  K1 --> K2["store to q: NoAlias, skipped"]
  K2 --> K3["load x1 from p1: Def"]
```
Legend: arrows show the reasoning order for this example (`inferred:` from the code and the output; memdep itself prints nothing).

One predecessor has the value and one does not, so GVN inserts the missing load in `entry` and joins them with a PHI. This **is** predictive commoning with distance 1.

**Where it stops.** `dist2.ll` is the same loop with loads of `a[i]` and `a[i+2]`. `opt -passes=gvn` leaves both loads in place. On the backedge `a[i]` becomes `a[i+1]`, and no instruction computes that address, so translation cannot succeed (inferred from the code; GVN prints no reason).

## Relevance to predictive commoning

- GVN + memdep **already handles distance 1** when the loop contains the address of the next iteration as an explicit instruction. Test your pass against this baseline, and expect such loads to be gone if you run after GVN.
- The gap to fill is **distance 2 or more** (`a[i]`, `a[i+2]`): memdep cannot see it, because it matches instructions and does not compute distances. Use SCEV distances ([scalar-evolution](scalar-evolution.md)) and a loop dependence analysis.
- Memdep is more precise than [MemorySSA](memory-ssa.md) here in one respect: it keeps the exact access size after translation, so the `s[i].x` / `s[i].y` loop that blocks MemorySSA is optimized by GVN.
- Do not add memdep as a dependency of a new pass. It has one client left, is costly to keep valid, and does not give distances.
- Reusable idea: the output shape above (preheader load + header PHI + latch value) is exactly what you must generate.

## Key source locations

| Function | Role |
|---|---|
| [`MemoryDependenceAnalysis::run`](../../llvm/lib/Analysis/MemoryDependenceAnalysis.cpp#L1688) | Entry point |
| [`GetLocation`](../../llvm/lib/Analysis/MemoryDependenceAnalysis.cpp#L97) | Which address an instruction touches, and how |
| [`getDependency`](../../llvm/lib/Analysis/MemoryDependenceAnalysis.cpp#L605) | Local query with cache |
| [`getPointerDependencyFrom`](../../llvm/lib/Analysis/MemoryDependenceAnalysis.cpp#L244) | Adds `invariant.group` handling |
| [`getSimplePointerDependencyFrom`](../../llvm/lib/Analysis/MemoryDependenceAnalysis.cpp#L332) | Backwards scan in one block |
| [`getCallDependencyFrom`](../../llvm/lib/Analysis/MemoryDependenceAnalysis.cpp#L176) | Same for calls |
| [`getNonLocalPointerDependency`](../../llvm/lib/Analysis/MemoryDependenceAnalysis.cpp#L800) | Cross-block query |
| [`getNonLocalPointerDepFromBB`](../../llvm/lib/Analysis/MemoryDependenceAnalysis.cpp#L1018) | Worklist over predecessors with PHI translation |
| [`getNonLocalInfoForBlock`](../../llvm/lib/Analysis/MemoryDependenceAnalysis.cpp#L864) | Per-block cache lookup |
| [`removeInstruction`](../../llvm/lib/Analysis/MemoryDependenceAnalysis.cpp#L1477) | Cache maintenance |
| [`PHITransAddr::translateValue`](../../llvm/lib/Analysis/PHITransAddr.cpp#L329) | Translate an address over one edge |
| [`translateSubExpr`](../../llvm/lib/Analysis/PHITransAddr.cpp#L128) | Recursive translation of one expression |
| [`translateWithInsertion`](../../llvm/lib/Analysis/PHITransAddr.cpp#L468) | Same, but creates missing instructions |
| [`processNonLocalLoad`](../../llvm/lib/Transforms/Scalar/GVN.cpp#L2407) | Main consumer in GVN |
