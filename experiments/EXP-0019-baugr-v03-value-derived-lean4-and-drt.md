---
id: EXP-0019
title: Baugr v0.3.0 — Value-Derived Conditional Promises, 33 Lean 4 Theorems, and 500-Case Mixed Static/Derived DRT
type: experiment
status: completed
created: 2026-11-27
updated: 2026-11-27
domain: foundations
tags: [baugr, lean4, rust, drt, derived-promises, static-discharge, verification]
summary: Hermetically verified baugr v0.3.0 (6f41f5e, ADR-0019) across all 7 Nix flake checks: 33/33 audited Lean 4 theorems (0 warnings, 0 sorryAx, zero Mathlib, 37s), 500/500 mixed static + value-derived Rust↔Lean DRT cases with Lean-verified Kosaraju stratification (0 divergences in 0.68s), 9/9 domain & purity tests + 4/4 doc-tests, 0 clippy/rustdoc warnings, Alejandra style compliance, and all 3 runnable cross-domain examples plus the 15-page Typst paper.
---

<!-- abstract:start -->
## Executive Abstract

Hermetically verified **`baugr` v0.3.0 (`6f41f5e`, [`ADR-0019`](../adrs/ADR-0019-baugr-v03-value-derived-promises-and-static-discharge.md))** under `nix flake check -L /home/lw/workspace/baugr`:
- **Lean 4 Formal Kernel (`baugr-oracle` / `lean-audit`)**: **33/33** audited theorems (`0` warnings, `0 sorryAx`, zero `Mathlib`, 29 Lake jobs in `37 s`), proving all four Universal Laws over full value-carrying states `State : P → Option (Body O U)` plus 4 Universal Static Discharge theorems (`activeBindings_subset_staticMax`, `static_discharge_universal`, `disjoint_downward_closed`, `agreement_downward_closed`).
- **Value-Derived Rust↔Lean DRT (`drt`)**: **500/500** randomized mixed static + value-derived systems (XOR/OR derivation rules over all 4 `Obs` kinds, nested `Not`, opaque/transparent walls, broken `α`) with Lean-verified Kosaraju stratification -> **`0` divergences in `0.68 s`**.
- **Rust Quality, Purity & Examples**: `7/7` hermetic checks PASS (`fmt`, `clippy --all-targets -- --deny warnings` in `2.91 s`, `doc` in `1.33 s`, `test` `9/9` integration + `1/1` property + `4/4` doc-tests, `lean-audit`, `drt`, `paper` 15-page Typst PDF), `alejandra --check` PASS, and all 3 runnable examples (`microgrid`, `raft`, `tenancy`) verified end-to-end.
<!-- abstract:end -->

# EXP-0019: `baugr` v0.3.0 Verification Report (`6f41f5e`)

## 1. Hypotheses Verified
- **H1 (Value-Derived Formal Preservation)**: Upgrading quenching state from `P → Bool` to `P → Option (Body O U)` with strict `Obs` stratification preserves all four Universal Laws (Autonomy, Opaque Encapsulation, Reverse Light-Cone Locality, Order Independence) in pure Lean 4 (`0 sorryAx`, zero `Mathlib`).
- **H2 (Bit-for-Bit Rust ↔ Lean Value Equivalence)**: Rust's `DeriveAlgebra` + Kosaraju SCC stratification agrees bit-for-bit with Lean 4's executable oracle across resolved promise bodies, active bindings (including runtime overlap values), and projected $\gamma(3,4)$ edges over 500 randomized mixed static+derived systems.
- **H3 (Universal Static Discharge & Zero-Scheduler Resource Allocation)**: Voluntary Request→Grant allocation, peer-to-peer residual splitting, dynamic emergent superagent wattage, grouped cross-offer `BudgetBy`, and `static_upper_bound()` universal discharge work cleanly in `#![no_std]` + `alloc` Rust with zero runtime dependencies and zero domain leakage.

## 2. Hermetic `nix flake check -L` Matrix (`6f41f5e`)

Command: `nix flake check -L /home/lw/workspace/baugr` (plus `alejandra --check /home/lw/workspace/baugr/flake.nix`) — **EXIT 0 (`all checks passed!`)**.

| Check | Scope | Result | Timing / Evidence |
| :--- | :--- | :---: | :--- |
| `fmt` | `cargo fmt -- --check` | **PASS** | Clean formatting across all `src/`, `tests/`, `examples/` |
| `clippy` | `cargo clippy --release --locked --all-targets -- --deny warnings` | **PASS** | `2.91 s`, `0` warnings (`unsafe_code = "forbid"`, `pedantic = "deny"`) |
| `doc` | `cargo doc --release --locked --no-deps` | **PASS** | `1.33 s`, `0` rustdoc warnings |
| `test` | `cargo test --release --locked` | **PASS** | `9/9` domain/purity tests (`0.01 s`), `1/1` property test (`0.06 s`), `4/4` doc-tests (`0.01 s`) |
| `lean-audit` | Lake build + `#print axioms` (`Audit.lean`) | **PASS** | `29` jobs (`37 s`), **`33/33` theorems**, `0` warnings, **`0 sorryAx`** |
| `drt` | `cargo test --release --locked --test drt` vs compiled `baugr-oracle` | **PASS** | **`500/500` mixed static+derived cases, `0` divergences in `0.68 s`** |
| `paper` | Hermetic `typst compile paper/baugr.typ` | **PASS** | 15-page v0.3 paper compiled cleanly with zero errors/warnings |
| `alejandra` | `alejandra --check flake.nix` | **PASS** | Compliant Nix formatting |

## 3. Lean 4 Audited Axiom Ledger (33/33 Theorems, `0 sorryAx`)

All 33 theorems audited via `lean/Baugr/Audit.lean` (`lean4 4.35.0`, zero `Mathlib`):
- **Zero axioms (4)**: `LinkKind.inv_inv`, `hasEdge_inv`, `disjoint_downward_closed`, `agreement_downward_closed`.
- **`[propext]` only (6)**: `allowed_antisym`, `hasEdge_wellFormed`, `allowed_pos_trans`, `inference_contains_expresses`, `inference_near_expresses`, `valency_withdrawal_safe`.
- **`[propext, Quot.sound]` (17)**: `coarseGrain_wellFormed`, `evalCond_mono`, `evalCond_mono_pol`, `quenchStep_mono`, `quenchIter_le_any_prefixed`, `quenchIter_chain`, `cyclic_conditional_never_quenches`, `checkValidStratification_sound`, `stratumStep_mono`, `autonomy_unaccepted_offer_inert`, `projectSst_wellFormed`, `perturbation_in_reverse_cone`, `noOpaqueWall_symm`, `opaque_interior_perturbation_contained`, `allLaws_cons`, `activeBindings_subset_staticMax`, `static_discharge_universal`.
- **`[propext, Classical.choice, Quot.sound]` (6)**: `stratified_agrees_with_positive`, `stratumIter_fixed_point`, `evalStratified_fixed_point`, `stratification_independent`, `opaque_non_piercing`, `opaque_non_piercing_inward`.

## 4. End-to-End Cross-Domain Example Outputs

Executed via `cargo run --example {microgrid,raft,tenancy}`:
- **`examples/microgrid.rs`**:
  - `Partial outage (2/3 cells = 1600W): hosp=Some(Power { voltage: 230, watts: 1000 }), clinic=Some(Power { voltage: 230, watts: 600 }), aux_residual=Some(Request { watts: 200, priority: 1 }), pierce_blocked=true`
  - `Strict clinic (min 800W): shared(600W)->diesel=true, solo(800W)->diesel=false`
  - `Spacetime & Superagent: J^-(clinic:req_aux)=11 nodes, bank dir=3 interior/4 surface`
- **`examples/raft.rs`**:
  - `2/3 replicas up -> app ready: true`, `1/3 replicas up -> app ready: false`, exact opaque `CoarseGrainingDirectory` and 6-node `J⁻(client:app)` excluding unrelated `metrics:obs`.
- **`examples/tenancy.rs`**:
  - `Tenancy statically discharged for all α: 7 promises quenched, 3 active bindings.` (verifying `ValencyLaw`, `DisjointBy`, and `AgreementBy` on `sys.static_upper_bound()`).

## 5. Conclusions
All three hypotheses (`H1`, `H2`, `H3`) are **VALIDATED**. `baugr` v0.3.0 (`6f41f5e`) closes every oversight surfaced in the v0.2 audit while preserving strict L0 purity (`0` runtime deps, `#![no_std]` + `alloc`, `#![forbid(unsafe_code)]`, `0` domain strings).
