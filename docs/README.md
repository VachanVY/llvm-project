# LLVM middle-end architecture notes

Written from the LLVM source at commit `6cf9aa55a2af`, for work on **predictive commoning**: reusing values loaded in earlier loop iterations
to remove load instructions. Line numbers drift as LLVM changes; search for the function name if a link is off.

**Start here:** [predictive-commoning](transforms/predictive-commoning.md) (what exists, what is missing, suggested design), then
[pipeline](transforms/pipeline.md) (what runs when).

## Suggested reading order

```mermaid
flowchart LR
  A["predictive-commoning"] --> B["pipeline"]
  B --> C["loop-info<br/>scalar-evolution"]
  C --> D["loop-access-analysis<br/>dependence-analysis<br/>alias-analysis"]
  D --> E["loop-load-elimination<br/>gvn"]
  E --> F["loop-versioning<br/>loop-vectorize"]
```

*Arrows are reading order only.*

## Analyses (read the IR, change nothing)

| Theme | Pages |
|---|---|
| Loop shape | [loop-info](analysis/loop-info.md), [dominator-tree](analysis/dominator-tree.md), [loop-nest-analysis](analysis/loop-nest-analysis.md), [must-execute](analysis/must-execute.md) |
| Addresses and induction | [scalar-evolution](analysis/scalar-evolution.md), [iv-descriptors](analysis/iv-descriptors.md), [iv-users](analysis/iv-users.md), [delinearization](analysis/delinearization.md) |
| Memory dependence | [loop-access-analysis](analysis/loop-access-analysis.md), [dependence-analysis](analysis/dependence-analysis.md), [data-dependence-graph](analysis/data-dependence-graph.md), [memory-ssa](analysis/memory-ssa.md), [memory-dependence-analysis](analysis/memory-dependence-analysis.md), [alias-analysis](analysis/alias-analysis.md) |
| Cost and profitability | [target-transform-info](analysis/target-transform-info.md), [loop-cache-analysis](analysis/loop-cache-analysis.md), [block-frequency-branch-probability](analysis/block-frequency-branch-probability.md) |
| Value facts | [lazy-value-info](analysis/lazy-value-info.md), [demanded-bits](analysis/demanded-bits.md) |
| **Every registered analysis** | [catalog](analysis/catalog.md) |

## Transformations (change the IR)

| Theme | Pages |
|---|---|
| Reuse of loaded values | [loop-load-elimination](transforms/loop-load-elimination.md), [hexagon-vector-loop-carried-reuse](transforms/hexagon-vector-loop-carried-reuse.md), [gvn](transforms/gvn.md), [new-gvn](transforms/new-gvn.md), [early-cse](transforms/early-cse.md), [licm](transforms/licm.md) |
| Loop preparation | [loop-simplify-lcssa](transforms/loop-simplify-lcssa.md), [loop-rotate](transforms/loop-rotate.md), [indvars](transforms/indvars.md), [loop-versioning](transforms/loop-versioning.md) |
| Loop restructuring | [loop-interchange](transforms/loop-interchange.md), [loop-distribute](transforms/loop-distribute.md), [loop-fusion](transforms/loop-fusion.md), [loop-flatten](transforms/loop-flatten.md), [simple-loop-unswitch](transforms/simple-loop-unswitch.md), [loop-unroll](transforms/loop-unroll.md), [loop-unroll-and-jam](transforms/loop-unroll-and-jam.md) |
| Other loop passes | [loop-idiom](transforms/loop-idiom.md), [loop-deletion](transforms/loop-deletion.md), [loop-sink](transforms/loop-sink.md), [loop-strength-reduce](transforms/loop-strength-reduce.md), [loop-predication](transforms/loop-predication.md), [loop-versioning-licm](transforms/loop-versioning-licm.md), [minor-loop-passes](transforms/minor-loop-passes.md) |
| Vectorization | [loop-vectorize](transforms/loop-vectorize.md), [slp-vectorizer](transforms/slp-vectorizer.md), [load-store-vectorizer](transforms/load-store-vectorizer.md), [vector-combine](transforms/vector-combine.md) |
| Memory cleanup | [sroa-mem2reg](transforms/sroa-mem2reg.md), [dead-store-elimination](transforms/dead-store-elimination.md), [memcpyopt](transforms/memcpyopt.md), [merged-load-store-motion](transforms/merged-load-store-motion.md), [gvn-hoist-sink](transforms/gvn-hoist-sink.md) |
| Scalar cleanup | [instcombine](transforms/instcombine.md), [simplifycfg](transforms/simplifycfg.md), [scalar-cleanup-passes](transforms/scalar-cleanup-passes.md) |
| **Every registered transform** | [catalog](transforms/catalog.md) |

## How to read the diagrams

Unless a legend under the diagram says otherwise: a **solid** arrow is a direct call found in the source; a **dashed** arrow is a data or
conceptual dependency; a label starting with **inferred:** was reasoned, not confirmed. In decision-flow diagrams, solid arrows are control flow.

Analyses do not change IR, so their fifth diagram shows input IR and the printed analysis result.

## How the example output was made

Examples were run with `build/bin/opt`, which reports revision `3350eda9837c`, not the documented commit. The two were compared: the analysis,
transform, IR and pipeline sources behind these pages are identical, apart from formatting comments in x86's `X86TargetTransformInfo.cpp`.
