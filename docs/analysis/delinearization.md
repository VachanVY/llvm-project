# Delinearization

By the time LLVM optimizes a loop, `A[i][j]` has become a flat byte offset such as `800*i + 8*j`. Delinearization reverses this: from the flat formula it *guesses* the array dimensions and recovers separate subscripts `[i][j]`. It is a library of helper functions with a printer pass, not a cached analysis. It looks at **one access at a time**, so it has no notion of dependence, read-read or otherwise. It matters because it decides whether [dependence-analysis](dependence-analysis.md) can compute load-to-load distances in loop nests.

| Item | Value |
|---|---|
| Pass name | `print<delinearization>` ([`DelinearizationPrinterPass`](../../llvm/lib/Passes/PassRegistry.def#L529)); printer only |
| Entry points | [`delinearize`](../../llvm/lib/Analysis/Delinearization.cpp#L453) (parametric sizes) and [`delinearizeFixedSizeArray`](../../llvm/lib/Analysis/Delinearization.cpp#L634) (constant sizes) |
| Main files | `llvm/lib/Analysis/Delinearization.cpp`, `llvm/include/llvm/Analysis/Delinearization.h` |
| Kind | Utility functions; function pass for printing |
| In -O2/-O3 | Not in the default pipeline as a pass. Runs indirectly when [`LoopInterchangePass`](../../llvm/lib/Passes/PassBuilderPipelines.cpp#L1536) queries dependence analysis |

Terms used below:

- **SCEV / AddRec**: symbolic formula; `{8,+,800}<%outer>` means "8, plus 800 per outer iteration". Nested loops give nested AddRecs. See [scalar-evolution](scalar-evolution.md).
- **Step**: the amount added per iteration. Steps carry the information, since a row step of 800 bytes suggests rows of 100 doubles.
- **Parametric size**: a dimension known only at runtime, as in `double A[n][m]`.

## Diagram 1: High-level architecture

```mermaid
flowchart TD
  subgraph PARAM["Parametric sizes"]
    D["delinearize<br/>Delinearization.cpp:453"]
    T["collectParametricTerms<br/>Delinearization.cpp:166"]
    FD["findArrayDimensions<br/>Delinearization.cpp:272"]
  end
  subgraph FIXED["Constant sizes"]
    DF["delinearizeFixedSizeArray<br/>Delinearization.cpp:634"]
    FF["findFixedSizeArrayDimensions<br/>Delinearization.cpp:522"]
  end
  C["computeAccessFunctions<br/>Delinearization.cpp:336"]
  V["validateDelinearizationResult<br/>Delinearization.cpp:659"]
  GEP["getIndexExpressionsFromGEP<br/>Delinearization.cpp:745"]
  D --> T
  D --> FD
  D --> C
  DF --> FF
  DF --> C
  D -.->|"caller should check result with"| V
  DF -.->|"caller should check result with"| V
```

*Solid = direct call. Dashed = the caller's responsibility, not a call.*

- Two front ends differ only in how they *guess the sizes*. Both then share `computeAccessFunctions`, which divides the offset by each size to obtain subscripts.
- `validateDelinearizationResult` is separate on purpose: neither front end calls it. A guess that was not validated may be wrong.
- `getIndexExpressionsFromGEP` stands alone. It reads dimensions from the `getelementptr` type instead of the formula. Its only callers in this repository are in Polly ([`getIndexExpressionsFromGEP`](../../polly/lib/Analysis/ScopBuilder.cpp#L1576)).

## Diagram 2: Execution flow

Path taken when dependence analysis needs subscripts:

```mermaid
sequenceDiagram
  participant DA as DependenceInfo
  participant F as delinearizeFixedSizeArray
  participant P as Parametric helpers
  participant V as validateDelinearizationResult
  DA->>DA: tryDelinearize (DependenceAnalysis.cpp:2387)
  DA->>F: for Src, then Dst (DependenceAnalysis.cpp:2463)
  F->>F: findFixedSizeArrayDimensions (Delinearization.cpp:644)
  F->>F: computeAccessFunctions (Delinearization.cpp:654)
  F-->>DA: subscripts and sizes, or failure
  DA->>V: check ranges (DependenceAnalysis.cpp:2489)
  opt fixed-size attempt failed
    DA->>P: collectParametricTerms on both accesses (DependenceAnalysis.cpp:2530)
    DA->>P: findArrayDimensions once, shared sizes (DependenceAnalysis.cpp:2535)
    DA->>P: computeAccessFunctions for each (DependenceAnalysis.cpp:2538)
    DA->>V: check ranges (DependenceAnalysis.cpp:2553)
  end
  Note over DA: both failed: keep one flat subscript
```

Dependence analysis does not call `delinearize()` itself. It runs the three parametric steps by hand so that both accesses contribute terms and share **one** set of sizes, because comparing subscripts only makes sense if both use the same array shape. Failure is not fatal: the single flat subscript is still tested, usually with a much vaguer answer.

## Diagram 3: Decision flow

### 3a: Constant sizes

```mermaid
flowchart TD
  A{"ElementSize a constant?<br/>Delinearization.cpp:535"} -->|"no"| X["fail"]
  A -->|"yes"| B{"collectConstantAbsSteps:<br/>all steps constant multiples?<br/>Delinearization.cpp:538"}
  B -->|"no"| X
  B -->|"yes"| C["Sort Sizes, largest first<br/>Delinearization.cpp:561"]
  C --> D{"Each step divisible by<br/>the next, PrevSize?<br/>Delinearization.cpp:571"}
  D -->|"no"| X
  D -->|"yes"| E["computeAccessFunctions<br/>Delinearization.cpp:336"]
  E --> F{"Byte remainder isZero?<br/>Delinearization.cpp:377"}
  F -->|"no"| X
  F -->|"yes"| OK["subscripts"]
```

*Solid = control flow.*

Worked example: steps of 800 and 8 bytes with 8-byte elements become 100 and 1 element. The ratio 100 is taken as the row length. A loop reading `A[i][3*j]` in a 100-wide array has steps 100 and 3, which do not divide, so it fails; the source marks this as a TODO.

### 3b: Is the guess trustworthy?

```mermaid
flowchart TD
  A{"Inner Subscript isKnownNonNegative?<br/>Delinearization.cpp:685"} -->|"no"| X["reject"]
  A -->|"yes"| B{"Subscript below Size?<br/>Delinearization.cpp:693"}
  B -->|"no"| X
  B -->|"yes"| C{"Product of Sizes cannot overflow?<br/>MulOverflow Delinearization.cpp:725"}
  C -->|"no"| X
  C -->|"yes"| D{"Full offset cannot overflow?<br/>MaxPlusOne Delinearization.cpp:735"}
  D -->|"no"| X
  D -->|"yes"| OK["accept"]
```

*Solid = control flow. The first two checks repeat for every dimension except the outermost.*

Why this matters: if `j` may reach 100 in a 100-wide array, then `A[0][100]` and `A[1][0]` are the same address while their subscripts look different. Comparing subscripts would then miss a real conflict. The checks demand that each inner subscript stays inside its row and that the offset arithmetic never overflows, so different subscripts always mean different addresses.

## Diagram 4: Dependencies

```mermaid
flowchart LR
  SE["ScalarEvolutionAnalysis<br/>Delinearization.cpp:872"] -.-> DEL["Delinearization functions<br/>delinearize Delinearization.cpp:453"]
  DIV["SCEVDivision::divide<br/>Delinearization.cpp:360"] -.-> DEL
  LI["LoopAnalysis, printer only<br/>Delinearization.cpp:871"] -.-> PR["DelinearizationPrinterPass::run<br/>Delinearization.cpp:869"]
  DEL -.-> PR
  DEL -.-> DA["DependenceInfo::tryDelinearize<br/>DependenceAnalysis.cpp:2387"]
  DEL -.-> LCA["IndexedReference::delinearize<br/>LoopCacheAnalysis.cpp:349"]
```

*Dashed = uses.*

- The only real input is SCEV. Results are plain vectors handed back to the caller, so there is nothing to invalidate. They hold SCEV pointers and must not outlive a SCEV update.
- [loop-cache-analysis](loop-cache-analysis.md) tries constant sizes first and parametric second, as dependence analysis does. The printer tries them in the opposite order.
- Polly also uses `collectParametricTerms` ([`collectParametricTerms`](../../polly/lib/Analysis/ScopDetection.cpp#L913)).

## Diagram 5: IR in, analysis result out

Three reads in a two-level nest: `A[i][j]`, `A[i][j-1]`, `A[i-1][j]`, with `double A[][100]`:

```llvm
inner:
  %j = phi i64 [ 1, %outer ], [ %j.next, %inner ]
  %j.m1 = add nsw i64 %j, -1
  %pa = getelementptr inbounds [100 x double], ptr %A, i64 %i, i64 %j
  %a = load double, ptr %pa, align 8
  %pb = getelementptr inbounds [100 x double], ptr %A, i64 %i, i64 %j.m1
  %b = load double, ptr %pb, align 8
  %pc = getelementptr inbounds [100 x double], ptr %A, i64 %i.m1, i64 %j
  %c = load double, ptr %pc, align 8
```

`build/bin/opt -passes='print<delinearization>' -disable-output nest_fixed.ll` (`%c` trimmed):

```text
Inst:  %a = load double, ptr %pa, align 8
AccessFunction: {{808,+,800}<nuw><nsw><%outer>,+,8}<nuw><nsw><%inner>
Base offset: %A
ArrayDecl[UnknownSize][100] with elements of 8 bytes.
ArrayRef[{1,+,1}<nuw><nsw><%outer>][{1,+,1}<nuw><nsw><%inner>]
Delinearization validation: Succeeded

Inst:  %b = load double, ptr %pb, align 8
AccessFunction: {{800,+,800}<nuw><nsw><%outer>,+,8}<nuw><nsw><%inner>
Base offset: %A
ArrayDecl[UnknownSize][100] with elements of 8 bytes.
ArrayRef[{1,+,1}<nuw><nsw><%outer>][{0,+,1}<nuw><nsw><%inner>]
Delinearization validation: Succeeded
```

```mermaid
flowchart LR
  F["flat: 808 + 800 per outer<br/>+ 8 per inner"] -->|"divide by element size 8"| E["101 + 100 per outer<br/>+ 1 per inner"]
  E -->|"divide by row size 100"| S["quotient: outer subscript 1 + i'<br/>remainder: inner subscript 1 + j'"]
```

*Solid = arithmetic step; `i'` and `j'` count iterations from 0.*

`%a` and `%b` now have equal outer subscripts, and inner subscripts that differ by 1. Dependence analysis turns that into `input [0 1]`: one inner iteration apart.

**The parametric case fails.** With `double A[][m]` and `m` a function argument, the guess is right but cannot be proven:

```text
ArrayDecl[UnknownSize][%m] with elements of 8 bytes.
ArrayRef[{1,+,1}<nuw><nsw><%outer>][{1,+,1}<nuw><nsw><%inner>]
Delinearization validation: Failed
```

Dependence analysis then rejects it and reports `input [* *|<]`. Adding `n > 1 && m > 1` guards and narrowing `n` and `m` to sign-extended `i32`, or even `i16`, did not make validation succeed in our tests.

## Relevance to predictive commoning

- **Indirect but decisive.** It contains no pair logic, so read-read is not a special case here. Its success is what separates `input [0 1]` from a useless `input [* *]` in multi-dimensional code.
- **Expect failure on runtime-sized arrays**, the common shape of C stencil code with `A[i*m + j]`. A pass depending only on dependence analysis will miss them.
- **Inner-loop reuse does not need it.** For reuse within the innermost loop, only the difference between two flat addresses matters. `A[i][j]` and `A[i][j-1]` differ by exactly 8 bytes whatever `m` is, so subtracting the SCEVs works where delinearization does not (see [loop-access-analysis](loop-access-analysis.md#relevance-to-predictive-commoning)).
- Use it if you later want reuse across the *outer* loop, for example `A[i-1][j]`.
- If you call these functions directly, **always call `validateDelinearizationResult`**, and use one shared set of sizes for both accesses.

## Key source locations

| Function | Location | Role |
|---|---|---|
| `delinearize` | [`delinearize`](../../llvm/lib/Analysis/Delinearization.cpp#L453) | parametric front end |
| `collectParametricTerms` | [`collectParametricTerms`](../../llvm/lib/Analysis/Delinearization.cpp#L166) | step 1: symbols found in steps |
| `findArrayDimensions` | [`findArrayDimensions`](../../llvm/lib/Analysis/Delinearization.cpp#L272) | step 2: sizes from those symbols |
| `computeAccessFunctions` | [`computeAccessFunctions`](../../llvm/lib/Analysis/Delinearization.cpp#L336) | step 3: divide to get subscripts |
| `delinearizeFixedSizeArray` | [`delinearizeFixedSizeArray`](../../llvm/lib/Analysis/Delinearization.cpp#L634) | constant-size front end |
| `findFixedSizeArrayDimensions` | [`findFixedSizeArrayDimensions`](../../llvm/lib/Analysis/Delinearization.cpp#L522) | sizes from ratios of steps |
| `validateDelinearizationResult` | [`validateDelinearizationResult`](../../llvm/lib/Analysis/Delinearization.cpp#L659) | range and overflow proof |
| `printDelinearization` | [`printDelinearization`](../../llvm/lib/Analysis/Delinearization.cpp#L796) | output format of the printer |
| `tryDelinearize` | [`tryDelinearize`](../../llvm/lib/Analysis/DependenceAnalysis.cpp#L2387) | main consumer |
