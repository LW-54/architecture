---
id: EXP-0024
title: Baugr v0.6.0 Minimal Rebuild — 25 Audited Lean 4 Theorems, Non-Boolean 500-Case DRT, Monotonicity Token Prototype, and 7/7 Hermetic Verification
type: experiment
status: completed
created: 2026-11-28
updated: 2026-11-28
domain: foundations
tags: [baugr, lean4, rust, drt, f1, non-boolean, verification, monotonicity]
summary: Empirically validated and hermetically verified baugr v0.6.0 (0923a0d, ADR-0023, -4,331 net LOC vs v0.5.0): (1) prototyped Datafun/LVar opaque MonoBool/MonoCount tokens in rustc -O --emit=asm confirming zero-cost codegen but embedded-DSL ergonomics overhead (leading to F1 ratification), (2) proved all 25/25 audited Lean 4 theorems (23 Lake jobs, 0 warnings, 0 sorryAx, zero Mathlib) polymorphically over arbitrary payload B and assessment space V including causal_dag_no_closed_timelike_curve and machine-checked oracle tabulation lookupTbl_evalGraphTbl_eq, (3) passed 500/500 non-boolean (V = usize in 0..4) Rust↔Lean DRT in 0.42s (--release) with 0 divergences (after DRT immediately caught a real Kahn cycle-accounting bug on case 0!), and (4) passed 7/7 hermetic nix flake check -L gates plus alejandra, all 3 examples (voltage-aware multi-bank microgrid, raft, f32 continuous-trust tenancy), and page-by-page visually verified 13-page Typst paper.
---

<!-- abstract:start -->
## Executive Abstract

Empirically validated and hermetically verified **`baugr` v0.6.0 (`0923a0d`, [`ADR-0023`](../adrs/ADR-0023-baugr-v06-trait-promise-f1-acyclic-and-zero-body-algebra.md), net `-4,331 LOC` vs. v0.5.0)**:
- **Monotonicity Token Prototype (`mono_exp.rs`)**: Compiled Datafun/LVar-style `#[repr(transparent)]` `MonoBool`/`MonoCount`/`MonoOut` + `LiveObs`/`FrozenObs` tokens with `rustc -O --emit=asm`, confirming zero-overhead machine code while revealing ~5 embedded DSL wrapper types required on user code—empirically grounding the choice of pure acyclic **F1** (`RES-0031`).
- **Lean 4 Formal Kernel (`lean-audit`)**: **25/25** audited core theorems (`23` Lake jobs, `0` warnings, `0 sorryAx`, zero `Mathlib`) proved polymorphically over *arbitrary* payload $B$ and *arbitrary* assessment type $V$, including `causal_dag_no_closed_timelike_curve`, `autonomy_unobserved_promise_inert`, `autonomy_out_of_scope_inert`, `noOpaqueWall_iff_sameChamberOrBorder`, `opaque_event_horizon_cut`, and oracle equivalence `lookupTbl_evalGraphTbl_eq`.
- **Non-Boolean 500-Case Rust↔Lean DRT (`drt`)**: Exercised **500/500** randomized graphs with **non-boolean `V = usize` assessments (`0..4`)**, nested opaque chambers, `Plus`/`Minus` polarities, and cycle rejection → **`0` divergences in `0.42 s`** (`--release`). Crucially, DRT caught a real Kahn cycle-detection bug in `PromiseGraph::stratify()` on case 0 before commit!
- **Full Hermetic Gate (`nix flake check -L`)**: **7/7** checks GREEN (`fmt`, `clippy` `1.55 s`, `doc` `0.65 s`, `test` `7/7` + `1/1` + `3/3`, `lean-audit`, `drt`, visually inspected 13-page `paper`) + `alejandra --check` + all 3 runnable examples (`microgrid`, `raft`, `tenancy`).
<!-- abstract:end -->

# EXP-0024: `baugr` v0.6.0 Verification & Monotonicity Study (`0923a0d`)

## 1. Pre-Decision Monotonicity Prototype (`F2+M1`)

A standalone `#![no_std]` / `#![forbid(unsafe_code)]` Rust prototype (`mono_exp.rs`, 156 LOC) tested whether Rust's type system can enforce monotone cyclic evaluation without macros via `#[repr(transparent)]` opaque tokens (`MonoBool`, `MonoCount`, `MonoOut<B>`) paired with split `FrozenObs` (lower strata, arbitrary non-monotone code) and `LiveObs` (same-stratum cyclic reads).
- **Finding**: `rustc -O --emit=asm` compiled `MonoBool` / `MonoCount` combinators down to zero-abstraction scalar instructions, proving mechanical viability—*however*, exposing 5 opaque wrapper types and dual observation parameters turned user `eval` code into an embedded DSL. This empirical trade-off directly motivated ratifying **F1** (pure acyclic causal DAGs).

---

## 2. Hermetic `nix flake check -L` Matrix (`0923a0d`)

Command: `nix develop /home/lw/workspace/baugr#default --command alejandra --check /home/lw/workspace/baugr/flake.nix && nix flake check -L /home/lw/workspace/baugr` — **EXIT 0 (`all checks passed!`)**.

| Check | Scope | Result | Timing / Evidence |
| :--- | :--- | :---: | :--- |
| `fmt` | `cargo fmt -- --check` | **PASS** | Clean formatting across `src/`, `tests/`, `examples/` |
| `clippy` | `cargo clippy --release --locked --all-targets -- --deny warnings` | **PASS** | `1.55 s` (`2.7×` faster than v0.5's `4.22 s`), `0` warnings (`unsafe_code = "forbid"`, `pedantic = "deny"`) |
| `doc` | `cargo doc --release --locked --no-deps` | **PASS** | `0.65 s`, `0` rustdoc warnings |
| `test` | `cargo test --release --locked` | **PASS** | `7/7` domain/purity tests (`0.00 s`), `1/1` 500-case property test (`0.16 s`), `3/3` doc-tests (`0.01 s`) |
| `lean-audit` | Lake build + `#print axioms` (`Baugr/Audit.lean`) | **PASS** | `23` Lake jobs, **`25/25` audited theorems**, `0` warnings, **`0 sorryAx`** |
| `drt` | `cargo test --release --locked --test drt` vs compiled `baugr-oracle` | **PASS** | **`500/500` cases (`V = usize ∈ 0..4`, `T0` chamber, `Plus`/`Minus`, `observes`/`eval`, `T7c`), `0` divergences in `0.42 s`** |
| `paper` | Hermetic `typst compile paper/baugr.typ` | **PASS** | 13-page v0.6 paper (0 Typst warnings), visually verified across all 13 rendered PNG pages |

Also verified: `alejandra --check flake.nix` PASS and all three runnable examples execute cleanly:
- `microgrid`: 2 independent opaque banks (`bank_east`, `bank_west`) via `PromiseGraph::merge`, `48 V` cells → `230 V` bus, ignores `12 V` priority-0 sensor, degraded `800 W` partial Priority-1 grant (`800 W` to `hospital`), residual `200 W` `aux` draw, strict `230 V` diesel failover, silent-listener `Auditor`, blocked cell piercing (`J^-(clinic_aux) = 12 nodes`).
- `raft`: 2-of-3 emergent quorum directly in `eval`, opaque wall blocks direct `n1` piercing (`J^-(app_ready) = 6 nodes`).
- `tenancy`: continuous **non-boolean `type Assessment = f32`** trust scores (`t0` at `0.35 < 0.80` rejected; `t1` wins exclusively; silent-listener `Auditor` records lease via `scope \ target`).

---

## 3. Real Bug Caught by VGD / Lean 4 DRT

During initial DRT execution of v0.6.0, `baugr-oracle` immediately halted on case 0:
`baugr-oracle error: case 0: Rust emitted INVALID stratification rank!`
- **Root cause**: In `PromiseGraph::stratify()` (`src/promise/mod.rs`), relaxing edge `u -> v` from an acyclic predecessor `u` into a cycle node `v` inserted `v` into `strata` via `strata.entry(v).or_insert(0)` even while `in_deg[v] > 0`, making `strata.len() == self.promises.len()` falsely pass the cycle check!
- **Fix**: Tracked an explicit `processed: usize` counter incremented only when popping from Kahn's zero-in-degree queue and checking `processed < self.promises.len()`.
- **Result**: All `500/500` randomized cases immediately passed with `0` divergences in `0.42 s`.

---

## 4. Audited Lean 4 Axiom Breakdown (25/25, `0 sorryAx`)

- **Zero axioms (2)**: `LinkKind.inv_inv`, `hasEdge_inv`.
- **`[propext]` only (7)**: `allowed_antisym`, `hasEdge_wellFormed`, `allowed_pos_trans`, `inference_contains_expresses`, `inference_near_expresses`, `autonomy_unobserved_promise_inert`, `autonomy_out_of_scope_inert`.
- **`[propext, Quot.sound]` (13)**: `coarseGrain_wellFormed`, `checkValidStratification_sound`, `evalGraph_stable`, `evalGraph_fixed_point`, `causal_dag_no_closed_timelike_curve`, `projectSst_wellFormed`, `perturbation_in_reverse_cone`, `noOpaqueWall_iff_sameChamberOrBorder`, `noOpaqueWall_refl`, `noOpaqueWall_symm`, `opaque_interior_perturbation_contained`, `opaque_no_direct_causal_crossing`, `opaque_event_horizon_cut`.
- **`[propext, Classical.choice, Quot.sound]` (3)**: `stratification_independent`, `opaque_non_piercing`, `opaque_non_piercing_inward`.
