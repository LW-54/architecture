---
id: EXP-0020
title: Baugr v0.4.0 — Event-Horizon Vertex Cut, 37 Lean 4 Theorems, Compile-Time Static Discharge, and 500-Case Channel-Sharp DRT
type: experiment
status: completed
created: 2026-11-27
updated: 2026-11-27
domain: foundations
tags: [baugr, lean4, rust, drt, event-horizon, static-discharge, verification]
summary: Hermetically verified baugr v0.4.0 (c42600d, ADR-0020) across all 7 Nix flake checks: 37/37 audited Lean 4 theorems (0 warnings, 0 sorryAx, zero Mathlib, 29 Lake jobs), 500/500 randomized mixed static+derived Rust↔Lean DRT with randomized may_overlap channel masks and T7c zero-crossing check (0 divergences in 0.20s — 3.4x faster than v0.3.0), 10/10 domain & purity tests + 4/4 doc-tests, 0 clippy/rustdoc warnings, Alejandra compliant, all 3 runnable examples verified, and visually inspected 16-page Typst paper.
---

<!-- abstract:start -->
## Executive Abstract

Hermetically verified **`baugr` v0.4.0 (`c42600d`, [`ADR-0020`](../adrs/ADR-0020-baugr-v04-by-construction-hardening-and-algebraic-unification.md))** via `nix flake check -L /home/lw/workspace/baugr`:
- **Lean 4 Formal Kernel (`baugr-oracle` / `lean-audit`)**: **37/37** audited theorems (`0` warnings, `0 sorryAx`, zero `Mathlib`, 29 Lake jobs in `57 s`), adding the **Topological Event-Horizon Vertex-Cut Theorem** (`noOpaqueWall_refl`, `opaque_no_direct_causal_crossing`, `opaque_event_horizon_cut`), unconditional Law I (`autonomy_unaccepted_offer_inert`), and `List.Sublist`-based `budget_downward_closed` (**zero axioms**).
- **Channel-Sharp Rust↔Lean DRT (`drt`)**: **500/500** randomized mixed static+derived systems with randomized `may_overlap` channel masks, nested opaque/transparent hierarchies, `BTreeSet<Obs<P>>` deduplication, Lean-verified Kosaraju stratification, and `T7c` zero direct `+LeadsTo` wall-crossing assertions -> **`0` divergences in `0.20 s`** (`3.4×` faster than v0.3's `0.68 s` after eliminating per-iteration `BTreeMap::clone()`).
- **Rust Quality, Purity, Examples & Paper**: `7/7` hermetic checks PASS (`fmt`, `clippy --all-targets -- --deny warnings` `3.68 s`, `doc` `1.27 s`, `test` `10/10` domain/purity + `1/1` property + `4/4` doc-tests, `lean-audit`, `drt`, `paper` 16-page Typst PDF visually verified page-by-page), `alejandra --check` PASS, and all 3 runnable examples (`microgrid`, `raft`, `tenancy`) verified cleanly.
<!-- abstract:end -->

# EXP-0020: `baugr` v0.4.0 Verification Report (`c42600d`)

## 1. Hypotheses Verified
- **H1 (Topological Event-Horizon Vertex Cut & Unconditional Law I)**: Enforcing `visibleInterior = isStrictAncestor ∧ noOpaqueWall` on `Interior` and autonomy-guarding `condDeps`/`obsDeps` eliminates every phantom causal edge across opaque walls, allowing Lean 4 to prove `opaque_no_direct_causal_crossing`, `opaque_event_horizon_cut`, and unconditional `autonomy_unaccepted_offer_inert` (`0 sorryAx`, zero `Mathlib`).
- **H2 (Sublist Static Discharge & `Cap<R>` Monoid Completion)**: Upgrading static inclusion to multiplicity-preserving `List.Sublist` (`activeBindings_sublist_staticMax`) proves `budget_downward_closed` with **zero axioms** alongside `ResourceMonoid (Cap R)`, while Rust's `StaticUpperBound::discharge<L: DownwardClosedLaw>` turns unsound static discharge of upward-closed laws (`CardinalityBy`) into a compile-time error.
- **H3 (Channel-Sharp `may_overlap` Soundness & Zero-Clone Resolution)**: Adding optional `DeriveAlgebra::may_overlap` / Lean `ruleCompat` keeps multi-protocol derived graphs (`Request -> Grant -> Ack`) acyclic and preserves bit-for-bit Rust↔Lean agreement across 500 randomized systems while eliminating per-iteration `BTreeMap::clone()` cuts DRT runtime by `3.4×` (`0.68 s` -> `0.20 s`).

## 2. Hermetic `nix flake check -L` Matrix (`c42600d`)

Command: `nix flake check -L /home/lw/workspace/baugr` (plus `alejandra --check /home/lw/workspace/baugr/flake.nix`) — **EXIT 0 (`all checks passed!`)**.

| Check | Scope | Result | Timing / Evidence |
| :--- | :--- | :---: | :--- |
| `fmt` | `cargo fmt -- --check` | **PASS** | Clean formatting across all `src/`, `tests/`, `examples/` |
| `clippy` | `cargo clippy --release --locked --all-targets -- --deny warnings` | **PASS** | `3.68 s`, `0` warnings (`unsafe_code = "forbid"`, `pedantic = "deny"`) |
| `doc` | `cargo doc --release --locked --no-deps` | **PASS** | `1.27 s`, `0` rustdoc warnings |
| `test` | `cargo test --release --locked` | **PASS** | `10/10` domain/purity tests (`0.01 s`), `1/1` property test (`0.05 s`), `4/4` doc-tests (`0.00 s`) |
| `lean-audit` | Lake build + `#print axioms` (`Audit.lean`) | **PASS** | `29` jobs (`57 s`), **`37/37` theorems**, `0` warnings, **`0 sorryAx`** |
| `drt` | `cargo test --release --locked --test drt` vs compiled `baugr-oracle` | **PASS** | **`500/500` channel-sharp mixed static+derived cases + `T7c`, `0` divergences in `0.20 s`** |
| `paper` | Hermetic `typst compile paper/baugr.typ` | **PASS** | 16-page v0.4 paper compiled cleanly & visually inspected (zero overflows/wraps) |
| `alejandra` | `alejandra --check flake.nix` | **PASS** | Compliant Nix formatting |

## 3. Lean 4 Audited Axiom Ledger (37/37 Theorems, `0 sorryAx`)

All 37 theorems mechanically audited via `lean/Baugr/Audit.lean` (`lean4 4.35.0`, zero `Mathlib`):
- **Zero axioms (5)**: `LinkKind.inv_inv`, `hasEdge_inv`, `budget_downward_closed`, `disjoint_downward_closed`, `agreement_downward_closed`.
- **`[propext]` only (8)**: `allowed_antisym`, `hasEdge_wellFormed`, `allowed_pos_trans`, `inference_contains_expresses`, `inference_near_expresses`, `valency_withdrawal_safe`, `activeBindings_sublist_staticMax`, `static_discharge_universal`.
- **`[propext, Quot.sound]` (18)**: `coarseGrain_wellFormed`, `evalCond_mono`, `evalCond_mono_pol`, `quenchStep_mono`, `quenchIter_le_any_prefixed`, `quenchIter_chain`, `cyclic_conditional_never_quenches`, `checkValidStratification_sound`, `stratumStep_mono`, `autonomy_unaccepted_offer_inert`, `projectSst_wellFormed`, `perturbation_in_reverse_cone`, `noOpaqueWall_refl`, `noOpaqueWall_symm`, `opaque_interior_perturbation_contained`, `opaque_no_direct_causal_crossing`, `opaque_event_horizon_cut`, `allLaws_cons`.
- **`[propext, Classical.choice, Quot.sound]` (6)**: `stratified_agrees_with_positive`, `stratumIter_fixed_point`, `evalStratified_fixed_point`, `stratification_independent`, `opaque_non_piercing`, `opaque_non_piercing_inward`.

## 4. End-to-End Cross-Domain Example Outputs

Executed via `cargo run --example {microgrid,raft,tenancy}`:
- **`examples/microgrid.rs`** (with channel-sharp `may_overlap` + heterogeneous `Cap<u32>` `check_budget`):
  - `Partial outage (2/3 cells = 1600W): hosp=Some(Power { voltage: 230, watts: 1000 }), clinic=Some(Power { voltage: 230, watts: 600 }), aux_residual=Some(Request { watts: 200, priority: 1 }), pierce_blocked=true`
  - `Strict clinic (min 800W): shared(600W)->diesel=true, solo(800W)->diesel=false`
  - `Spacetime & Superagent: J^-(clinic:req_aux)=11 nodes, bank dir=3 interior/4 surface`
- **`examples/raft.rs`**:
  - `2/3 replicas up -> app ready: true`, `1/3 replicas up -> app ready: false`, exact opaque `CoarseGrainingDirectory` and 6-node `J⁻(client:app)` excluding unrelated `metrics:obs`.
- **`examples/tenancy.rs`** (using compile-time `StaticUpperBound::discharge_{valency,disjoint,agreement}`):
  - `Tenancy statically discharged for all α: 7 promises quenched, 3 active bindings.`

## 5. Conclusions
All three hypotheses (`H1`, `H2`, `H3`) are **VALIDATED**. `baugr` v0.4.0 (`c42600d`) achieves maximal algebraic minimality (4 orthogonal laws + `Cap<R>`, orthogonal `Body<Spec<O>, Spec<U>>`, deduplicated `BTreeSet<Obs<P>>`), compile-time static discharge safety, a full Lean 4 Event-Horizon Vertex-Cut Theorem (`37/37` audited theorems, `0 sorryAx`), and a `3.4×` faster `0.20 s` 500-case Rust↔Lean DRT while keeping strict L0 purity (`0` runtime deps, `#![no_std]` + `alloc`, `#![forbid(unsafe_code)]`, `0` domain strings).
