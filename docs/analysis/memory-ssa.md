# MemorySSA

MemorySSA puts memory into SSA form: it treats all of memory as **one** variable and gives each write a new version. SSA ("static single assignment") means every version has exactly one definition, and a PHI merges versions where control flow joins. It answers one question cheaply: "walking backwards from this load, what is the nearest thing that may have written its memory?" That thing is called the **clobber**.

Important limit: if the answer is a `MemoryPhi` in a loop header, it means "something, possibly in an earlier iteration, may have written it". MemorySSA does not tell you which iteration or how far away.

| Item | Value |
|---|---|
| Name for `opt` | analysis [`memoryssa`](../../llvm/lib/Passes/PassRegistry.def#L384); printers [`print<memoryssa>`](../../llvm/lib/Passes/PassRegistry.def#L538) and [`print<memoryssa-walker>`](../../llvm/lib/Passes/PassRegistry.def#L539) |
| Entry point | [`MemorySSAAnalysis::run`](../../llvm/lib/Analysis/MemorySSA.cpp#L2025) |
| Main files | [MemorySSA.cpp](../../llvm/lib/Analysis/MemorySSA.cpp), [MemorySSAUpdater.cpp](../../llvm/lib/Analysis/MemorySSAUpdater.cpp), [MemorySSA.h](../../llvm/include/llvm/Analysis/MemorySSA.h) |
| Kind | Function analysis (can also be built for a single `Loop`: [`MemorySSA(Loop &L`](../../llvm/lib/Analysis/MemorySSA.cpp#L1122)) |
| Default pipeline | Not a pipeline step; computed on demand. Requested for example by EarlyCSE ([`EarlyCSEPass`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L383)), and by loop pipelines built with [`UseMemorySSA=*/true`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L460) |

## Diagram 1: High-level architecture

```mermaid
flowchart TD
  AN["MemorySSAAnalysis::run<br/>MemorySSA.cpp:2025"] --> M["class MemorySSA<br/>MemorySSA.h:692"]
  M -.-> D["class MemoryDef<br/>MemorySSA.h:372"]
  M -.-> U["class MemoryUse<br/>MemorySSA.h:316"]
  M -.-> P["class MemoryPhi<br/>MemorySSA.h:476"]
  M --> W["getWalker<br/>MemorySSA.cpp:1262"]
  M --> SW["getSkipSelfWalker<br/>MemorySSA.cpp:1275"]
  W -.-> CW["CachingWalker<br/>MemorySSA.cpp:892"]
  SW -.-> SS["SkipSelfWalker<br/>MemorySSA.cpp:930"]
  CW --> B["ClobberWalkerBase<br/>MemorySSA.cpp:869"]
  SS --> B
  B --> C["ClobberWalker<br/>MemorySSA.cpp:369"]
  UPD["insertDef / MemorySSAUpdater<br/>MemorySSAUpdater.cpp:422"] -.-> M
```
Legend: solid = calls or constructs; dashed = owns, returns or edits.

- A **MemoryDef** is an instruction that may write memory (store, most calls). Ordered or volatile loads are also defs, because [`isOrdered`](../../llvm/lib/Analysis/MemorySSA.cpp#L1416) accesses must keep their order.
- A **MemoryUse** only reads. A **MemoryPhi** merges memory versions at a join, such as a loop header. The special def `liveOnEntry` means "whatever was in memory before the function".
- The graph alone is cheap but imprecise. The **walker** adds precision by asking alias analysis about each def on the way up.
- Transforms must not leave the graph stale; they edit it through `MemorySSAUpdater`.

## Diagram 2: Execution flow

### 2a. Building the graph

```mermaid
flowchart TD
  R["MemorySSAAnalysis::run<br/>MemorySSA.cpp:2025"] --> C["constructor MemorySSA<br/>MemorySSA.cpp:1103"]
  C --> B["buildMemorySSA<br/>MemorySSA.cpp:1190"]
  B --> N["createNewAccess<br/>MemorySSA.cpp:1429"]
  N --> MR["AAP getModRefInfo<br/>MemorySSA.cpp:1477"]
  B --> P["placePHINodes<br/>MemorySSA.cpp:1166"]
  P --> IDF["ForwardIDFCalculator<br/>MemorySSA.cpp:1169"]
  B --> RP["renamePass<br/>MemorySSA.cpp:1018"]
  RP --> RB["renameBlock<br/>MemorySSA.cpp:996"]
  RP --> RS["renameSuccessorPhis<br/>MemorySSA.cpp:970"]
  B --> UR["markUnreachableAsLiveOnEntry<br/>MemorySSA.cpp:1068"]
  C --> GW["getWalker<br/>MemorySSA.cpp:1262"]
```
Legend: solid = direct call.

This is the classic SSA construction algorithm with one variable. First every instruction is classified as def, use or neither. Then PHIs are placed on the **dominance frontier** (the blocks where a definition stops being the only possible one). Finally a walk over the dominator tree fills in the operands. Uses are not disambiguated during construction: a fresh `MemoryUse(2)` just names the nearest dominating def or phi, even one that cannot alias.

### 2b. Answering a clobber query

```mermaid
flowchart TD
  Q["getClobberingMemoryAccess<br/>MemorySSA.cpp:910"] --> B["getClobberingMemoryAccessBase<br/>MemorySSA.cpp:2185"]
  B --> F["findClobber<br/>MemorySSA.cpp:810"]
  F --> W1["walkToPhiOrClobber<br/>MemorySSA.cpp:436"]
  W1 --> S["BatchAACrossIterationScope<br/>MemorySSA.cpp:462"]
  W1 --> IC["instructionClobbersQuery<br/>MemorySSA.cpp:174"]
  F --> T["tryOptimizePhi<br/>MemorySSA.cpp:642"]
  T --> A["addSearches<br/>MemorySSA.cpp:476"]
  A --> UD["upward_defs_begin<br/>MemorySSA.h:1323"]
  UD --> FI["fillInCurrentElem<br/>MemorySSA.h:1279"]
  FI --> TV["PHITransAddr translateValue<br/>MemorySSA.h:1293"]
  T --> GB["getBlockingAccess<br/>MemorySSA.cpp:505"]
  GB --> W1
```
Legend: solid = direct call (`upward_defs_begin` reaches `fillInCurrentElem` through the iterator constructor).

The walk goes up through defs until alias analysis says "this one may write it" or it meets a phi. At a phi, `tryOptimizePhi` starts one search per incoming edge, including the loop **backedge** (the edge from the loop bottom back to the header). If every path reaches the same point above the phi with no clobber, the phi is skipped. If any path finds a clobber, the answer is the phi itself.

### 2c. Keeping it up to date

```mermaid
flowchart TD
  CR["createMemoryAccessInBB<br/>MemorySSAUpdater.cpp:1521"] -.-> IU["insertUse<br/>MemorySSAUpdater.cpp:353"]
  CR -.-> ID["insertDef<br/>MemorySSAUpdater.cpp:422"]
  IU --> GP["getPreviousDef<br/>MemorySSAUpdater.cpp:252"]
  ID --> GP
  GP --> GI["getPreviousDefIterative<br/>MemorySSAUpdater.cpp:41"]
  ID --> FX["fixupDefs<br/>MemorySSAUpdater.cpp:571"]
  ID --> RN["MSSA renamePass<br/>MemorySSAUpdater.cpp:553"]
  RM["removeMemoryAccess<br/>MemorySSAUpdater.cpp:1399"] --> TR["tryRemoveTrivialPhi<br/>MemorySSAUpdater.cpp:323"]
  MV["moveToPlace<br/>MemorySSAUpdater.cpp:1294"] --> MT["moveTo<br/>MemorySSAUpdater.cpp:1260"]
  MT --> ID
  MT --> IU
```
Legend: solid = direct call; dashed = the order in which a client calls them (see [`createMemoryAccessInBB`](../../llvm/lib/Transforms/Scalar/LICM.cpp#L1943) then [`insertUse`](../../llvm/lib/Transforms/Scalar/LICM.cpp#L1946) in LICM).

Adding a load needs two steps: create the access, then call `insertUse` so it finds its defining access. Adding a store uses `insertDef`, which may also create new phis. When deleting a load, call `removeMemoryAccess` before erasing the instruction.

## Diagram 3: Decision flow

```mermaid
flowchart TD
  S["query for a load or store"] --> PH{"MemoryPhi passed in?<br/>getClobberingMemoryAccessBase<br/>MemorySSA.cpp:2190"}
  PH -->|yes| RP["return it unchanged"]
  PH -->|no| OP{"isOptimized already?<br/>MemorySSA.cpp:2209"}
  OP -->|yes| RC["return cached getOptimized"]
  OP -->|no| LE{"isUseTriviallyOptimizableToLiveOnEntry<br/>MemorySSA.cpp:2224"}
  LE -->|yes| RL["liveOnEntry"]
  LE -->|no| WK["walk to next def or phi"]
  WK --> BD{"UpwardWalkLimit used up?<br/>MemorySSA.cpp:459"}
  BD -->|yes| RD["give up: return this def"]
  BD -->|no| AL{"instructionClobbersQuery<br/>MemorySSA.cpp:463"}
  AL -->|may write| RD2["return this def"]
  AL -->|no, next is a def| WK
  AL -->|no, next is a phi| TR["translate address per edge, widen size<br/>unless IsGuaranteedLoopInvariant<br/>MemorySSA.h:1303"]
  TR --> CL{"any incoming path clobbered?<br/>getBlockingAccess<br/>MemorySSA.cpp:687"}
  CL -->|yes| RPH["return the MemoryPhi"]
  CL -->|no| UP["continue above the phi"]
  UP --> WK
```
Legend: arrows are control flow. Simplified: `invariant.group` loads and fences exit early too ([`getInvariantGroupClobberingInstruction`](../../llvm/lib/Analysis/MemorySSA.cpp#L2193), [`isFenceLike`](../../llvm/lib/Analysis/MemorySSA.cpp#L2219)).

- The budget is [`memssa-check-limit`](../../llvm/lib/Analysis/AnalysisOptions.td#L390), default 100. When it runs out, the answer is conservative but still correct, so "clobbered" does not always mean "aliases".
- The widening step is the key fact for loops. After crossing a phi, an address that may vary with a loop gets size "anything before or after this pointer" ([`beforeOrAfterPointer`](../../llvm/include/llvm/Analysis/MemorySSA.h#L1306)). That covers all iterations at once, but loses all distance information.
- Consequence: any store to the **same underlying object** in the loop blocks the walk, even if it can never touch the loaded bytes.
- For pointer locations the `MayBeCrossIteration` flag is *not* set; the source has a [TODO saying it should be](../../llvm/include/llvm/Analysis/MemorySSA.h#L1304). It is set only for calls ([`MayBeCrossIteration = true`](../../llvm/include/llvm/Analysis/MemorySSA.h#L1311)).

### Which answers hold across iterations?

| Answer you get | Valid across iterations? |
|---|---|
| Clobber is outside the loop, or `liveOnEntry` | Yes. The walk went round the backedge with a widened address, so no def on that path may write it |
| Clobber is a header `MemoryPhi` | Only says "maybe". No distance, no culprit |
| Clobber is a `MemoryDef` inside the loop | A may-write between the header and the load, in the same iteration |

**Two cautions.**
- LICM has a [comment](../../llvm/lib/Transforms/Scalar/LICM.cpp#L2203) warning that for `load a[i]; store a[i]` the load sees no clobber, because the walk "does phi translation, and will check aliasing against" the previous iteration. In this source version the widening hides that case: on `same.ll` (`carried` with the store changed to `%p0`) the walker reports the `MemoryPhi`. Do not rely on either behaviour to reason about stores *below* a load; check them directly.
- `inferred:` the walk keeps the load's alias metadata when crossing a phi (only pointer and size are replaced, [`getWithNewPtr`](../../llvm/include/llvm/Analysis/MemorySSA.h#L1297)), so `!noalias` scopes that are valid for one iteration only are not filtered here, unlike in LoopAccessAnalysis.

## Diagram 4: Dependencies

```mermaid
flowchart LR
  AA["AAManager<br/>MemorySSA.cpp:2028"] --> M["MemorySSAAnalysis<br/>MemorySSA.cpp:2023"]
  DT["DominatorTreeAnalysis<br/>MemorySSA.cpp:2027"] --> M
  BA["BatchAAResults<br/>MemorySSA.cpp:1113"] -.-> M
  PT["PHITransAddr<br/>MemorySSA.h:1289"] -.-> M
  M -.-> L["LICM getClobberingMemoryAccess<br/>LICM.cpp:2188"]
  M -.-> G["GVN MemorySSAAnalysis<br/>GVN.cpp:1208"]
  M -.-> LP["LoopPassManager MemorySSAAnalysis<br/>LoopPassManager.cpp:219"]
```
Legend: solid = analysis requested through the analysis manager; dashed = utility used, or client.

- [`Result::invalidate`](../../llvm/lib/Analysis/MemorySSA.cpp#L2032) drops MemorySSA when it is not preserved, or when AA or the dominator tree is invalidated.
- Inside a loop pipeline that uses MemorySSA, **every** pass must preserve it. Otherwise the pass manager stops with a fatal error ([`reportFatalUsageError`](../../llvm/lib/Transforms/Scalar/LoopPassManager.cpp#L297)).
- Debug aid: `-verify-memoryssa` ([`VerifyMemorySSAX`](../../llvm/lib/Analysis/MemorySSA.cpp#L78)).

## Diagram 5: IR in, analysis result out

Input `loop.ll` (two functions, `f` and `carried`):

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

define void @carried(ptr noalias %a, i64 %n) {
entry:
  br label %loop
loop:
  %iv = phi i64 [ 0, %entry ], [ %iv.next, %loop ]
  %iv.next = add nuw nsw i64 %iv, 1
  %p0 = getelementptr inbounds i32, ptr %a, i64 %iv
  %p1 = getelementptr inbounds i32, ptr %a, i64 %iv.next
  %x0 = load i32, ptr %p0, align 4      ; a[i]
  %s = add i32 %x0, 1
  store i32 %s, ptr %p1, align 4        ; a[i+1]
  %c = icmp slt i64 %iv.next, %n
  br i1 %c, label %loop, label %exit
exit:
  ret void
}
```

`build/bin/opt -passes='print<memoryssa-walker>' -disable-output loop.ll` (real output, loop bodies only, arithmetic lines removed):

```llvm
; @f
; 2 = MemoryPhi({entry,liveOnEntry},{loop,1})
; MemoryUse(liveOnEntry) - clobbered by liveOnEntry
  %x0 = load i32, ptr %p0, align 4
; MemoryUse(liveOnEntry) - clobbered by liveOnEntry
  %x1 = load i32, ptr %p1, align 4
; 1 = MemoryDef(2)->2 - clobbered by 2 = MemoryPhi({entry,liveOnEntry},{loop,1})
  store i32 %s, ptr %q, align 4

; @carried
; 2 = MemoryPhi({entry,liveOnEntry},{loop,1})
; MemoryUse(2) - clobbered by 2 = MemoryPhi({entry,liveOnEntry},{loop,1})
  %x0 = load i32, ptr %p0, align 4
; 1 = MemoryDef(2)->2 - clobbered by 2 = MemoryPhi({entry,liveOnEntry},{loop,1})
  store i32 %s, ptr %p1, align 4
```

```mermaid
flowchart TD
  LOE["liveOnEntry"] --> PHI["2 = MemoryPhi in header"]
  PHI --> DEF["1 = MemoryDef: store"]
  DEF -->|backedge| PHI
  PHI -.->|"carried: a[i] stops here"| U2["load a[i] in carried"]
  LOE -.->|"f: walker skips the phi"| U1["loads a[i], a[i+1] in f"]
```
Legend: solid = memory version flow; dashed = clobber result for each load.

- In `f`, `b` is `noalias`, so the store cannot touch `a`. Both loads are optimized past the phi to `liveOnEntry`: the array `a` is never written in this loop.
- In `carried`, `a[i+1]` written in one iteration is `a[i]` in the next, so the load is stuck at the phi. This is correct, but the output does not say "distance 1".
- `print<memoryssa>` on `f` shows `MemoryUse(2)` for both loads. Only the walker gives the precise answer.

**A false positive worth knowing.** In `field.ll` the loop loads `s[i].x` and `s[i+1].x` and stores `s[i].y` (an array of `{i32, i32}`). The fields never overlap, yet the walker reports:

```llvm
; MemoryUse(2) - clobbered by 2 = MemoryPhi({entry,liveOnEntry},{loop,1})
  %v0 = load i32, ptr %x.i, align 4
```

The cause is the size widening described above. On the same file, GVN with [memdep](memory-dependence-analysis.md) does remove the load.

## Relevance to predictive commoning

- **Use it as a fast filter.** If the clobber of every load in a chain is outside the loop, no store in the loop may write that memory. This is cheap.
- **Do not reject on a header `MemoryPhi`.** It cannot tell a harmless store (`s[i].y`) from a real one, and gives no distance. Ask [LoopAccessAnalysis](loop-access-analysis.md) or [DependenceAnalysis](dependence-analysis.md) instead.
- **Check stores after the load too.** Your value stays alive from iteration i to i+k, so stores anywhere in the loop matter, including below the load.
- **You must maintain it** if you run in a `loop-mssa` pipeline: for each load put in the preheader use `createMemoryAccessInBB` + `insertUse`, and `removeMemoryAccess` for each deleted load. The new value PHIs need no memory access, because they are not memory operations.

## Key source locations

| Function | Role |
|---|---|
| [`MemorySSAAnalysis::run`](../../llvm/lib/Analysis/MemorySSA.cpp#L2025) | New pass manager entry point |
| [`buildMemorySSA`](../../llvm/lib/Analysis/MemorySSA.cpp#L1190) | Build defs, uses, phis |
| [`createNewAccess`](../../llvm/lib/Analysis/MemorySSA.cpp#L1429) | Decide def / use / none for an instruction |
| [`getClobberingMemoryAccessBase`](../../llvm/lib/Analysis/MemorySSA.cpp#L2185) | Query for an access, with caching |
| [`getClobberingMemoryAccessBase`](../../llvm/lib/Analysis/MemorySSA.cpp#L2107) | Query for an arbitrary `MemoryLocation`, not cached |
| [`findClobber`](../../llvm/lib/Analysis/MemorySSA.cpp#L810) | Core of the walk |
| [`walkToPhiOrClobber`](../../llvm/lib/Analysis/MemorySSA.cpp#L436) | Straight-line part of the walk |
| [`tryOptimizePhi`](../../llvm/lib/Analysis/MemorySSA.cpp#L642) | Try to look through a phi |
| [`instructionClobbersQuery`](../../llvm/lib/Analysis/MemorySSA.cpp#L174) | The actual alias question |
| [`fillInCurrentElem`](../../llvm/include/llvm/Analysis/MemorySSA.h#L1279) | Phi translation and size widening |
| [`IsGuaranteedLoopInvariant`](../../llvm/lib/Analysis/MemorySSA.cpp#L2295) | Decides whether widening is needed |
| [`insertUse`](../../llvm/lib/Analysis/MemorySSAUpdater.cpp#L353) / [`insertDef`](../../llvm/lib/Analysis/MemorySSAUpdater.cpp#L422) | Add an access |
| [`removeMemoryAccess`](../../llvm/lib/Analysis/MemorySSAUpdater.cpp#L1399) | Delete an access |
| [`updateForClonedLoop`](../../llvm/lib/Analysis/MemorySSAUpdater.cpp#L773) | Update after cloning a loop |
