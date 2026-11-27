---
id: EXP-0021
title: Baugr v0.4.0 Pure Kernel — 3 Irreducible Modules, 30 Lean 4 Theorems, Symmetric ±f(obs) Examples, and 500-Case DRT
type: experiment
status: completed
created: 2026-11-27
updated: 2026-11-27
domain: foundations
tags: [baugr, lean4, rust, drt, purity, symmetry, verification]
summary: Hermetically verified the law-free pure baugr v0.4.0 kernel (0d2673e, ADR-0021, net -1,246 LOC) across all 7 Nix flake checks: 30/30 audited Lean 4 theorems (0 warnings, 0 sorryAx, zero Mathlib, 25 Lake jobs in 40s), 500/500 channel-sharp Rust↔Lean DRT + T7c (0 divergences in 0.25s), 9/9 domain/purity tests + 3/3 doc-tests, 0 clippy/rustdoc warnings, all 3 runnable examples demonstrating symmetric +f(obs) | C and -f(obs) | C without external law wrappers, and visually inspected 15-page Typst paper.
---

<!-- abstract:start -->
## Executive Abstract

Hermetically verified the pure, law-free **`baugr` v0.4.0 (`0d2673e`, [`ADR-0021`](../adrs/ADR-0021-baugr-v04-pure-symmetric-conditions-and-law-removal.md), net `-1,246` LOC)** via `nix flake check -L /home/lw/workspace/baugr`:
- **Lean 4 Formal Kernel (`baugr-oracle` / `lean-audit`)**: **30/30** audited core theorems (`0` warnings, `0 sorryAx`, zero `Mathlib`, 25 Lake jobs in `40 s`), covering strict $\gamma(3,4)$, Knaster–Tarski value quenching, Apt–Blair–Walker light-cone order independence, unconditional Law I, Event-Horizon Vertex-Cut Law II, and Reverse Light-Cone Locality Law III.
- **Rust↔Lean DRT (`drt`)**: **500/500** randomized mixed static + symmetric `±f(obs) | C` systems with randomized `may_overlap` channel masks, nested opaque walls, Lean-verified Kosaraju stratification, and `T7c` zero-crossing check -> **`0` divergences in `0.25 s`**.
- **Rust Quality, Purity, Examples & Paper**: `7/7` hermetic checks PASS (`fmt`, `clippy` `3.11 s` 0 warnings, `doc` `0.99 s` 0 warnings, `test` `9/9` domain/purity + `1/1` property + `3/3` doc-tests, `lean-audit`, `drt`, visually inspected 15-page `paper`), and all 3 runnable examples (`microgrid`, `raft`, `tenancy`) express budgets, residual draws (`-f(obs)`), exclusive port leases, and quorums purely via autonomous conditions.
<!-- abstract:end -->

# EXP-0021: Pure Law-Free `baugr` v0.4.0 Verification Report (`0d2673e`)

## 1. Hermetic `nix flake check -L` Matrix (`0d2673e`)

Command: `nix flake check -L /home/lw/workspace/baugr` — **EXIT 0 (`all checks passed!`)**.

| Check | Scope | Result | Timing / Evidence |
| :--- | :--- | :---: | :--- |
| `fmt` | `cargo fmt -- --check` | **PASS** | Clean formatting across all 8 `src/` files, `tests/`, `examples/` |
| `clippy` | `cargo clippy --release --locked --all-targets -- --deny warnings` | **PASS** | `3.11 s`, `0` warnings (`unsafe_code = "forbid"`, `pedantic = "deny"`) |
| `doc` | `cargo doc --release --locked --no-deps` | **PASS** | `0.99 s`, `0` rustdoc warnings |
| `test` | `cargo test --release --locked` | **PASS** | `9/9` domain/purity tests (`0.00 s`), `1/1` property test (`0.07 s`), `3/3` doc-tests (`0.01 s`) |
| `lean-audit` | Lake build + `#print axioms` (`Audit.lean`) | **PASS** | `25` jobs (`40 s`), **`30/30` theorems**, `0` warnings, **`0 sorryAx`** |
| `drt` | `cargo test --release --locked --test drt` vs compiled `baugr-oracle` | **PASS** | **`500/500` channel-sharp mixed static + `±f(obs)` cases + `T7c`, `0` divergences in `0.25 s`** |
| `paper` | Hermetic `typst compile paper/baugr.typ` | **PASS** | 15-page v0.4 paper (9 sections) compiled cleanly & visually verified page-by-page |

## 2. Lean 4 Audited Axiom Ledger (30/30 Theorems, `0 sorryAx`)

All 30 theorems mechanically audited via `lean/Baugr/Audit.lean` (`lean4 4.35.0`, zero `Mathlib`):
- **Zero axioms (2)**: `LinkKind.inv_inv`, `hasEdge_inv`.
- **`[propext]` only (5)**: `allowed_antisym`, `hasEdge_wellFormed`, `allowed_pos_trans`, `inference_contains_expresses`, `inference_near_expresses`.
- **`[propext, Quot.sound]` (17)**: `coarseGrain_wellFormed`, `evalCond_mono`, `evalCond_mono_pol`, `quenchStep_mono`, `quenchIter_le_any_prefixed`, `quenchIter_chain`, `cyclic_conditional_never_quenches`, `checkValidStratification_sound`, `stratumStep_mono`, `autonomy_unaccepted_offer_inert`, `projectSst_wellFormed`, `perturbation_in_reverse_cone`, `noOpaqueWall_refl`, `noOpaqueWall_symm`, `opaque_interior_perturbation_contained`, `opaque_no_direct_causal_crossing`, `opaque_event_horizon_cut`.
- **`[propext, Classical.choice, Quot.sound]` (6)**: `stratified_agrees_with_positive`, `stratumIter_fixed_point`, `evalStratified_fixed_point`, `stratification_independent`, `opaque_non_piercing`, `opaque_non_piercing_inward`.

## 3. End-to-End Cross-Domain Example Outputs (Zero External Laws)

Executed via `cargo run --example {microgrid,raft,tenancy}`:
- **`examples/microgrid.rs`** (symmetric `+f(obs) | C` priority grants on `bank` + `-f(obs) | C` residual draw on `clinic`):
  - `Partial outage (2/3 cells = 1600W): hosp=Some(Power { voltage: 230, watts: 1000 }), clinic=Some(Power { voltage: 230, watts: 600 }), aux_draw=Some(DrawPower { voltage: 230, min_watts: 200, max_watts: 200 }), pierce_blocked=true`
  - `Strict clinic (min 800W): shared(600W)->diesel=true, solo(800W)->diesel=false, solo_aux=None`
  - `Spacetime & Superagent: J^-(clinic:draw_aux)=11 nodes, bank dir=3 interior/4 surface`
- **`examples/raft.rs`**:
  - `2/3 replicas up -> app ready: true`, `1/3 replicas up -> app ready: false`, exact opaque `CoarseGrainingDirectory` and 6-node `J⁻(client:app)`.
- **`examples/tenancy.rs`** (pure exclusive port leasing & `Cond::accepted` power-up):
  - `Exclusive tenancy resolved: lease_t1=Some(PortLease { port: 80, proto_ver: 2 }), lease_t2=None, power_on=true`

## 4. Conclusions
Removing `src/law/` and `StaticUpperBound` shed `1,246` net lines across Rust and Lean while proving that passive monitors, exclusive port leases, protocol alignment, quorums, and symmetric provider/consumer resource splitting (`±f(obs) | C`) all express cleanly inside the 3-module core (`promise`, `spacetime`, `projection`) with **30/30** zero-`sorryAx` theorems and **7/7** hermetic checks green.
