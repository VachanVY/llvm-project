# Dependence Analysis (DA)

DA takes **two memory instructions** and says whether they can touch the same address, and if so, how many iterations apart, for each loop surrounding both. It implements the tests from "Practical Dependence Testing" (Goff, Kennedy, Tseng, PLDI 1991). It works on whole loop nests, and unlike [loop-access-analysis](loop-access-analysis.md) **it does report load-to-load (input) dependences, with distances**, which is what predictive commoning needs.

| Item | Value |
|---|---|
| Analysis name | `da` ([`DependenceAnalysis`](../../llvm/lib/Passes/PassRegistry.def#L371)); print with `print<da>` or `print<da><normalized-results>` |
| Entry point | [`DependenceInfo::depends`](../../llvm/lib/Analysis/DependenceAnalysis.cpp#L2622), called by the client for each pair |
| Main files | `llvm/lib/Analysis/DependenceAnalysis.cpp`, `llvm/include/llvm/Analysis/DependenceAnalysis.h` |
| Kind | Function analysis; loop passes usually construct `DependenceInfo` directly |
| In -O2/-O3 | No slot of its own. Its default-pipeline user is [`LoopInterchangePass`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L1536) (on through [`LoopInterchange`](../../llvm/include/llvm/Passes/PassBuilder.h#L69)). [`LoopFusePass`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L1544) and [`LoopUnrollAndJamPass`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L1275) also use it but are off by default |

Terms used below:

- **Dependence kinds**: *flow* = write then read; *anti* = read then write; *output* = write then write; ***input* = read then read**. Input dependences impose no ordering, only signal reuse.
- **Subscript**: the index in one array dimension, as a formula in the loop counters.
- **Distance**: iterations from source to destination. If source runs at iteration `i` and destination touches the same address at `i'`, the distance is `i' - i`.
- **Direction**: the sign of the distance: `<` positive, `=` zero, `>` negative, `*` anything.
- **Confused**: DA found nothing out; assume the worst.

## Diagram 1: High-level architecture

```mermaid
flowchart TD
  DAN["DependenceAnalysis<br/>DependenceAnalysis.h:711"]
  DI["DependenceInfo<br/>DependenceAnalysis.h:308"]
  SUB["Subscript<br/>DependenceAnalysis.h:345"]
  DEP["Dependence, confused by default<br/>DependenceAnalysis.h:73"]
  FD["FullDependence<br/>DependenceAnalysis.h:231"]
  DV["DVEntry, one per loop level<br/>DependenceAnalysis.h:97"]
  T["ZIV, SIV, RDIV, MIV tests<br/>testZIV DependenceAnalysis.cpp:858"]
  DEL["Delinearization helpers<br/>tryDelinearize DependenceAnalysis.cpp:2387"]
  DAN -->|"returns"| DI
  DI -->|"splits address into"| SUB
  DI -->|"calls"| DEL
  DI -->|"calls"| T
  DI -->|"returns when unsure"| DEP
  DI -->|"returns when analyzed"| FD
  FD -.->|"derives from"| DEP
  FD -->|"holds vector of"| DV
  T -.->|"narrows directions, sets distance"| DV
```

*Solid = creates, calls or holds. Dashed = inheritance or data flow.*

- `DependenceInfo` is a query object. Nothing is precomputed, so each `depends()` call does the full work for one pair.
- `depends()` has three outcomes: `nullptr` (independent), a plain `Dependence` (confused), or a `FullDependence` with one `DVEntry` per common loop, outermost first.
- Each `DVEntry` starts as "any direction, unknown distance". Tests only ever *remove* possibilities.

## Diagram 2: Execution flow

```mermaid
flowchart TD
  P["Client, e.g. dumpExampleDependence<br/>DependenceAnalysis.cpp:210"] --> D["depends<br/>DependenceAnalysis.cpp:2622"]
  D --> U["underlyingObjectsAlias<br/>DependenceAnalysis.cpp:506"]
  D --> TD["tryDelinearize<br/>DependenceAnalysis.cpp:2387"]
  TD --> TF["tryDelinearizeFixedSize<br/>DependenceAnalysis.cpp:2447"]
  TD --> TP["tryDelinearizeParametricSize<br/>DependenceAnalysis.cpp:2504"]
  D --> E["establishNestingLevels<br/>DependenceAnalysis.cpp:642"]
  D --> C["classifyPair<br/>DependenceAnalysis.cpp:776"]
  D --> Z["testZIV<br/>DependenceAnalysis.cpp:858"]
  D --> S["testSIV<br/>DependenceAnalysis.cpp:1635"]
  D --> R["testRDIV<br/>DependenceAnalysis.cpp:1683"]
  D --> M["testMIV<br/>DependenceAnalysis.cpp:1697"]
```

*Solid = direct call, in top-to-bottom order; the last four are alternatives, chosen per subscript.*

DA first asks alias analysis whether the two pointers share a base object, then rewrites each address as an offset from it. It tries to recover separate array subscripts from the flat offset ([delinearization](delinearization.md)), because one test per dimension is far more precise. Each subscript pair is classified by how many loop counters it mentions and sent to the matching test. If *any* subscript can never match, the accesses are independent.

## Diagram 3: Decision flow

### 3a: Before the mathematical tests

```mermaid
flowchart TD
  A{"isLoadOrStore, both unordered?<br/>DependenceAnalysis.cpp:2633"} -->|"no"| X["confused"]
  A -->|"yes"| B{"underlyingObjectsAlias?<br/>DependenceAnalysis.cpp:2646"}
  B -->|"NoAlias"| I["nullptr, independent"]
  B -->|"MayAlias"| X
  B -->|"MustAlias, same object"| C{"Same precise access Size?<br/>DependenceAnalysis.cpp:2662"}
  C -->|"no"| X
  C -->|"yes"| D{"SrcBase equals DstBase<br/>and loop invariant?<br/>DependenceAnalysis.cpp:2679"}
  D -->|"no"| X
  D -->|"yes"| E{"isKnownMultipleOf element size?<br/>DependenceAnalysis.cpp:2710"}
  E -->|"no"| X
  E -->|"yes"| F{"Subscript value ranges overlap?<br/>SrcRange DependenceAnalysis.cpp:2787"}
  F -->|"no"| I
  F -->|"yes"| G["run tests, diagram 3b"]
```

*Solid = control flow.*

Nothing here looks at whether an access is a load or a store: a load-load pair walks the same path as any other. A confused result for two loads just means "no usable reuse information", for example two function arguments `A` and `B` without `noalias`, or a 4-byte and a 2-byte load of the same array.

### 3b: Which test runs

```mermaid
flowchart TD
  C{"classifyPair<br/>DependenceAnalysis.cpp:776"} -->|"no loop counter"| Z["testZIV<br/>DependenceAnalysis.cpp:858"]
  C -->|"one loop"| S{"testSIV: compare steps<br/>DependenceAnalysis.cpp:1635"}
  C -->|"one loop each side, different"| R["exactRDIVtest, gcdMIVtest<br/>DependenceAnalysis.cpp:1690"]
  C -->|"several loops"| M["gcdMIVtest, banerjeeMIVtest<br/>DependenceAnalysis.cpp:1702"]
  C -->|"not affine or may wrap"| N["NonLinear: skipped,<br/>direction stays *"]
  S -->|"equal steps"| SS["strongSIVtest<br/>DependenceAnalysis.cpp:903"]
  S -->|"opposite steps"| WC["weakCrossingSIVtest<br/>DependenceAnalysis.cpp:1042"]
  S -->|"one step is zero"| WZ["weakZeroSrcSIVtest, weakZeroDstSIVtest<br/>DependenceAnalysis.cpp:1384"]
  SS --> EX["exactSIVtest<br/>DependenceAnalysis.cpp:1279"]
  WC --> EX
  S -->|"other steps"| EX
```

*Solid = control flow. `exactSIVtest` runs only if the previous test did not already prove independence.*

| Class | Example pair | What it can produce |
|---|---|---|
| ZIV (zero index variables) | `A[5]`, `A[7]` | independent or not |
| **Strong SIV** (single, equal steps) | `A[i]`, `A[i+2]` | **exact distance**: `(c1 - c2) / step` |
| Weak-crossing SIV | `A[i]`, `A[99-i]` | direction; distance only in a corner case |
| Weak-zero SIV | `A[i]`, `A[0]` | direction (first or last iteration) |
| RDIV (restricted double) | `A[i]` in one loop, `A[j]` in another | independent or not |
| MIV (multiple) | `A[i+j]`, `A[i+j-1]` | mostly directions |

Only strong SIV yields the non-zero constant distances predictive commoning needs. The [`banerjee-miv`](../../llvm/lib/Analysis/DependenceAnalysis.cpp#L841) test is disabled by default because of known correctness issues. An AddRec without a no-signed-wrap flag makes the subscript `NonLinear` ([`checkSubscript`](../../llvm/lib/Analysis/DependenceAnalysis.cpp#L727)), so an `unsigned` counter that may wrap loses all precision.

## Diagram 4: Dependencies

```mermaid
flowchart LR
  AA["AAManager<br/>DependenceAnalysis.cpp:105"] -.-> DI["DependenceInfo<br/>DependenceAnalysis.h:308"]
  SE["ScalarEvolutionAnalysis<br/>DependenceAnalysis.cpp:106"] -.-> DI
  LI["LoopAnalysis<br/>DependenceAnalysis.cpp:107"] -.-> DI
  DL["delinearizeFixedSizeArray<br/>Delinearization.cpp:634"] -.-> DI
  DI -.-> INT["LoopInterchange: skips LoadInst pairs<br/>LoopInterchange.cpp:184"]
  DI -.-> FUSE["LoopFuse: isInput when invariant<br/>LoopFuse.cpp:1337"]
  DI -.-> UAJ["LoopUnrollAndJam, checks each unique_ptr Dependence<br/>LoopUnrollAndJam.cpp:708"]
  DI -.-> LCA["LoopCacheAnalysis: hasTemporalReuse<br/>LoopCacheAnalysis.cpp:203"]
  DI -.-> DDG["createMemoryDependencyEdges<br/>DependenceGraphBuilder.cpp:273"]
```

*Dashed = uses. Left side are inputs, right side are clients.*

- DA reads IR only. Its result becomes invalid with alias analysis, SCEV or loop info ([`DependenceInfo::invalidate`](../../llvm/lib/Analysis/DependenceAnalysis.cpp#L2575)).
- Clients treat input dependences differently: LoopInterchange filters them out *before* calling `depends()`, while [`hasTemporalReuse`](../../llvm/lib/Analysis/LoopCacheAnalysis.cpp#L203) calls it on any reference pair, loads included. That makes [loop-cache-analysis](loop-cache-analysis.md) the closest in-tree precedent for reading a reuse distance out of DA.

## Diagram 5: IR in, analysis result out

### One loop

`B[i] = A[i] + A[i+2]`:

```llvm
define void @readreuse(ptr noalias %A, ptr noalias %B) {
entry:
  br label %loop
loop:
  %i = phi i64 [ 0, %entry ], [ %i.next, %loop ]
  %p0 = getelementptr inbounds i32, ptr %A, i64 %i
  %l0 = load i32, ptr %p0, align 4
  %i2 = add nuw nsw i64 %i, 2
  %p2 = getelementptr inbounds i32, ptr %A, i64 %i2
  %l2 = load i32, ptr %p2, align 4
  %s = add i32 %l0, %l2
  %q = getelementptr inbounds i32, ptr %B, i64 %i
  store i32 %s, ptr %q, align 4
  %i.next = add nuw nsw i64 %i, 1
  %c = icmp eq i64 %i.next, 1000
  br i1 %c, label %exit, label %loop
exit:
  ret void
}
```

`build/bin/opt -passes='print<da>' -disable-output pc.ll` (other pairs, all `none!`, trimmed):

```text
Src:  %l0 = load i32, ptr %p0, align 4 --> Dst:  %l2 = load i32, ptr %p2, align 4
  da analyze - input [-2]!
```

With `-passes='print<da><normalized-results>'` the same pair prints:

```text
  da analyze - normalized - input [2]!
```

```mermaid
flowchart LR
  subgraph RAW["raw: input -2"]
    A0["Src l0: A at i"] -->|"-2"| A2["Dst l2: A at i+2"]
  end
  subgraph NORM["after normalize: input 2"]
    B2["Src l2: A at i+2<br/>loads first"] -->|"2"| B0["Dst l0: A at i<br/>can reuse it"]
  end
  RAW -.->|"FullDependence::normalize"| NORM
```

*Solid = dependence, source to destination. Dashed = conversion.*

The minus sign is real information. DA was asked "from `l0` to `l2`", and `l2` reads the address two iterations **earlier**, so the distance is -2. [`normalize`](../../llvm/lib/Analysis/DependenceAnalysis.cpp#L358) swaps source and destination so that the source always runs first. After it, the source is the load to keep and the destination is the one a PHI chain of length 2 can replace.

### Two loops: array dimensions matter

Reads `%a = A[i][j]`, `%b = A[i][j-1]`, `%c = A[i-1][j]`; levels print as `[outer inner]`. Excerpts of `print<da>`:

| Pair | `double A[][100]` | `double A[][m]`, `m` a parameter |
|---|---|---|
| `%a` to `%b` | `input [0 1]` | `input [* *\|<]` |
| `%a` to `%c` | `input [1 0]` | `input [* *\|<]` |
| `%b` to `%c` | `input [1 -1]` | `input [* *\|<]` |

`[0 1]` reads: same outer iteration, one inner iteration later, which is an ideal inner-loop candidate. The parametric version loses everything because the recovered subscripts cannot be proven in range. Adding `-da-delinearization-checks=false` restores the exact left-column results, but that option can give wrong answers and is not usable in a real pass.

### More load-load results from `print<da>`

| Loads | Result | Meaning |
|---|---|---|
| `A[i]`, `A[i]` | `input [0\|<]` | same iteration; `\|<` marks a loop-independent dependence |
| `A[i]`, `A[i+1]`, step 2 | `none` | never the same address |
| `A[i]`, `A[i+2]`, step 2 | `input [-1]` | distance counts **iterations**, not elements |
| `A[i]`, `A[i+2000]`, 1000 iterations | `none` | too far apart to meet |
| `A[5]`, `A[5]` | `input [S\|<]` | `S` = scalar: the loop counter is not used |
| `A[i]`, `A[i+n]` | `input [*\|<]` | distance symbolic, nothing usable |
| `A[i]` as `i32`, `A[i]` as `i16` | `confused` | access sizes differ |

## Relevance to predictive commoning

- **Best existing source of load-load distances.** Call `depends(L1, L2)`, reject null and `isConfused()`, call `normalize(SE)`, then require a constant `getDistance(innermost)` and a zero distance at every outer level. Check both, since `[1 0]` means reuse across the *outer* loop, needing a whole row of storage.
- **`isInput()` tells you it is read-read**; `isOrdered()` is false for it. After `normalize()`, use `getSrc()`/`getDst()` rather than your own variables, since they may be swapped.
- **DA does not say the value survives.** `input [2]` holds even if a store overwrites the address in between. Query every store in the loop separately, or use [loop-access-analysis](loop-access-analysis.md) or [memory-ssa](memory-ssa.md). It also says nothing about whether the source load executes in every iteration.
- **Fallback for `[* *]`.** For `A[i+j]`, `A[i+j-1]` or parametric rows, DA fails although the addresses always differ by a constant. A plain SCEV subtraction ([`getPointersDiff`](../../llvm/lib/Analysis/LoopAccessAnalysis.cpp#L2775)) divided by the inner stride suits inner-loop-only reuse better. Evidence: on the parametric nest with a store added to `%a`'s address, `print<access-info>` classifies `%b` against that store as `Backward`, so its SCEV subtraction did find the constant that DA could not.
- **`print<da>` is more optimistic than the default API.** The printer passes `UnderRuntimeAssumptions=true` ([`UnderRuntimeAssumptions`](../../llvm/lib/Analysis/DependenceAnalysis.cpp#L224)); `depends()` defaults to false. If you enable it, you must emit the returned assumptions as runtime checks.
- Cost is one query per pair, so group loads by base pointer first and cap the group size.

## Key source locations

| Function | Location | Role |
|---|---|---|
| `depends` | [`DependenceInfo::depends`](../../llvm/lib/Analysis/DependenceAnalysis.cpp#L2622) | driver for one pair |
| `isInput` | [`Dependence::isInput`](../../llvm/lib/Analysis/DependenceAnalysis.cpp#L273) | true when both sides read |
| `isOrdered` | [`isOrdered`](../../llvm/include/llvm/Analysis/DependenceAnalysis.h#L133) | output, flow or anti |
| `strongSIVtest` | [`strongSIVtest`](../../llvm/lib/Analysis/DependenceAnalysis.cpp#L903) | computes constant distance |
| `testSIV` | [`testSIV`](../../llvm/lib/Analysis/DependenceAnalysis.cpp#L1635) | picks the SIV variant |
| `gcdMIVtest` | [`gcdMIVtest`](../../llvm/lib/Analysis/DependenceAnalysis.cpp#L1770) | divisibility test over several loops |
| `isDependenceTestEnabled` | [`isDependenceTestEnabled`](../../llvm/lib/Analysis/DependenceAnalysis.cpp#L836) | disables Banerjee by default |
| `normalize` | [`FullDependence::normalize`](../../llvm/lib/Analysis/DependenceAnalysis.cpp#L358) | makes the leading direction non-negative |
| `getDistance` | [`FullDependence::getDistance`](../../llvm/lib/Analysis/DependenceAnalysis.cpp#L380) | per-level distance, null when unknown |
| `dump` | [`Dependence::dump`](../../llvm/lib/Analysis/DependenceAnalysis.cpp#L404) | output format of `print<da>` |
| `da-delinearization-checks` | [`da-delinearization-checks`](../../llvm/lib/Analysis/AnalysisOptions.td#L144) | range validation switch |
