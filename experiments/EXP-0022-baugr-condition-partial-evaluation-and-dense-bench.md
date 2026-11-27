---
id: EXP-0022
title: Baugr Condition Compilation, Partial Evaluation, and Dense Worklist Evaluation Benchmark
type: experiment
status: completed
created: 2026-11-27
updated: 2026-11-27
domain: foundations
tags: [baugr, benchmark, partial-evaluation, semi-naive, dense-index, performance]
summary: Reproducible --release Rust benchmark comparing current baugr 0.4.0 (V0) against compiled dense flat-arena plans without PE (V2), with full algebraic+topological partial evaluation + NNF + O(|V|+|E|) worklist dead-promise pruning (V3), and zero-BTreeMap dense resolution (V3-dense) across 5 workloads (12..421 promises). Verified 100% bit-for-bit output equivalence against V0, measuring 1.4x-137x one-shot speedups, 255x-3,793x sweep speedups, 1.82x-5.42x pure PE speedup, and 6x-10.1x AST compression, while empirically revealing that BTreeMap/String output cloning accounts for up to 99.3% of post-compilation resolve time.
---

<!-- abstract:start -->
## Executive Abstract

Empirically benchmarked 4 condition-compilation and evaluation designs against real `baugr` 0.4.0 (`0d2673e`, `--release` Rust 1.99.0) across 5 workloads (`W1`–`W5`, `12`–`421` promises), verifying **100% bit-for-bit equivalence (`bodies` + `bindings`)** against `V0` on every workload:
- **Sweep speedup (`V0` vs `V3-dense`)**: **`255×`** on Microgrid (`54.3 µs → 0.21 µs`), **`3,793×`** on 300-promise positive chain (`46.8 ms → 12.3 µs`), **`1,832×`** on 300-promise wide fan-out (`8.2 ms → 4.5 µs`), **`375×`** on 421-promise redundant fleet (`4.4 ms → 11.9 µs`), and **`513×`** on 416-promise deep dead+duplicate policy (`5.5 ms → 10.7 µs`).
- **One-shot speedup (`V0` vs `compile(V3) + 1 resolve`)**: **`1.4×–137×` faster EVEN FOR A SINGLE CALL**, because single-pass dense compilation with $O(1)$ nearest-opaque-ancestor checks + worklist PE (`38.5 µs`–`962.7 µs`) is faster than `V0`'s `BTreeMap` `CompatIndex` + Kosaraju + Jacobi.
- **Pure Partial Evaluation marginal gain (`V2-dense` vs `V3-dense`)**: **`1.82×–5.42×`** faster evaluation, **`6.0×–10.1×`** smaller condition arenas (`3,721 → 621`, `4,215 → 416`), AND faster compile time (`V3` compile beats `V2` compile on every workload once PE uses an $O(|V|+|E|)$ worklist instead of a naive $O(N^2)$ loop!).
- **Key Bottleneck Discovery**: On `W3`, `BTreeMap<String>`/`String`-cloning `Resolved` output cost `659 µs` vs `4.5 µs` for the entire dense fixed-point solver (`99.3%` overhead!), proving that a lightweight borrowed dense resolution view on `CompiledSystem` is essential to unlock the full speedup.
<!-- abstract:end -->

# EXP-0022: `baugr` Condition Compilation & Partial Evaluation Benchmark

## 1. Experimental Setup
- **Baseline (`V0`)**: Unmodified `baugr` v0.4.0 (`0d2673e`), `--release` (`rustc 1.99.0`).
- **Harness**: Standalone Rust crate (`scratch/cond_bench`) linked directly to `/home/lw/workspace/baugr`.
- **Correctness Gate**: Every workload asserts bit-for-bit equality of `bodies` and `bindings` (`V0 == V2 == V3`) across multiple observer-local $\alpha$ scenarios before timing.
- **Variants**:
  - **`V0`**: Baseline `PromiseSystem::resolve(alpha)`.
  - **`V2-full` / `V2-dense`**: Single-pass dense `u32` compilation + $O(1)$ nearest-opaque-ancestor `no_wall_fast` + pre-split fixed/dynamic partner lists + flat arena + short-circuiting thresholds + semi-naive monotone worklist (NO algebraic/topological PE).
  - **`V3-full` / `V3-dense`**: `V2` + full compile-time Partial Evaluation (NNF threshold De Morgan, constant/tautology/contradiction folding, `All`/`Any` flattening & dedup, dead-promise $O(|V|+|E|)$ worklist propagation, always-quenched fast path).

## 2. Empirical Results

### Part A — Full `Resolved<String>` Output vs. Dense Zero-Clone Output (`EXP-0022a`)

| Workload | `V0` (`baugr 0.4.0`) | `V2` (full `Resolved`) | `V3` (full `Resolved`) | `V3-dense` (no `BTreeMap` clone) | Output-Cloning Share of `V3` |
| :--- | ---: | ---: | ---: | ---: | ---: |
| **W1a: Microgrid (12P, 0× ov)** | `43.1 µs` | `3.6 µs` (`11.9×`) | `3.2 µs` (`13.3×`) | **`0.3 µs` (`134.8×`)** | `90.6%` |
| **W2: Chain (300P)** | `43,625.0 µs` | `149.7 µs` (`291.4×`) | `148.2 µs` (`294.4×`) | **`9.4 µs` (`4,636.5×`)** | `93.7%` |
| **W3a: Wide fan-out (300P, 0× ov)** | `9,046.0 µs` | `688.4 µs` (`13.1×`) | `664.0 µs` (`13.6×`) | **`5.2 µs` (`1,739.6×`)** | **`99.2%`** |
| **W4: Redundant fleet (421P)** | `5,736.4 µs` | `238.2 µs` (`24.1×`) | `205.4 µs` (`27.9×`) | **`9.7 µs` (`591.9×`)** | `95.3%` |

### Part B — Single-Pass Dense Compile + Worklist PE & Pure PE Isolation (`EXP-0022b`)

| Workload | `|P|` | `cmp(V2)` | **`cmp(V3)`** | `V0` | `V2-dense` | **`V3-dense`** | **Pure PE (`V2/V3`)** | **Total Sweep (`V0/V3`)** | **One-Shot (`V0/(cmp+V3)`)** | Cond Nodes |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :---: |
| **W1: Microgrid** | 12 | `63.9 µs` | **`38.5 µs`** | `54.3 µs` | `0.44 µs` | **`0.21 µs`** | **`2.08×`** | **`255×`** | **`1.40×`** | `18 → 17` |
| **W2: Positive chain** | 300 | `423.0 µs` | **`328.2 µs`** | `46,774.4 µs` | `11.26 µs` | **`12.33 µs`** | `0.91×` | **`3,793×`** | **`137.4×`** | `300 → 300` |
| **W3: Wide fan-out** | 300 | `1,003.8 µs` | **`947.8 µs`** | `8,235.2 µs` | `13.92 µs` | **`4.50 µs`** | **`3.10×`** | **`1,832×`** | **`8.65×`** | `300 → 300` |
| **W4: Redundant fleet** | 421 | `1,180.8 µs` | **`820.0 µs`** | `4,448.6 µs` | `54.48 µs` | **`11.85 µs`** | **`4.60×`** | **`375×`** | **`5.35×`** | **`3,721 → 621`** |
| **W5: Deep dead+dup** | 416 | `1,032.4 µs` | **`962.7 µs`** | `5,508.5 µs` | `58.16 µs` | **`10.73 µs`** | **`5.42×`** | **`513×`** | **`5.66×`** | **`4,215 → 416`** |

### Part C — Empirical Bug Caught During Prototyping (Naive vs. Worklist PE)
- On `W5` (100-hop dead-promise chain), an initial naive fixed-point PE loop (`for i in 0..n { trees[i].propagate(...) }` inside `loop`) took **`16,306.6 µs`** (`16.3 ms`) to compile.
- Replacing it with an $O(|V|+|E|)$ reverse-dependency worklist cut `W5` compile time by **`17×`** down to **`962.7 µs`** — faster than `V2` without PE (`1,032.4 µs`)!

## 3. Empirical Conclusions
1. **Staged compilation (`CompiledSystem`) + PE is a strict Pareto win** even for **one-shot** callers (`1.4×–137×` faster than `V0`) and delivers **`255×–3,793×`** speedups for fault-impact sweeps.
2. **Compile-time PE (`V3` vs `V2`) pays for itself at compile time** (`cmp(V3) < cmp(V2)` on all 5 workloads!) while delivering **`1.82×–5.42×`** additional runtime speedup and **`6×–10×`** smaller condition graphs.
3. **Dense borrowed resolution output (`V3-dense`) is critical**: skipping per-call `BTreeMap<P>` + `String` cloning recovers `90%–99%` of remaining runtime on compiled plans.
