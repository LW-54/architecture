---
id: EXP-0023
title: Baugr v0.5.0 Unified Minimal Theory — 31 Lean 4 Theorems, Machine-Checked Oracle Tabulation, 500-Case DRT, and 7/7 Hermetic Verification
type: experiment
status: completed
created: 2026-11-27
updated: 2026-11-27
domain: foundations
tags: [baugr, lean4, rust, drt, minimal-theory, opaque-chambers, verification]
summary: Hermetically verified baugr v0.5.0 (ececfa6, ADR-0022) across all 7 Nix flake checks after validating the design in a standalone Lean 4 + Rust 5-scenario prototype: 31/31 audited core Lean 4 theorems (0 warnings, 0 sorryAx, zero Mathlib, 25 Lake jobs in 35s) including constructive O(1) Opaque-Chamber Equivalence (noOpaqueWall_iff_sameChamberOrBorder with [propext, Quot.sound] only), plus machine-checked oracle tabulation equivalence (lookupTbl_evalStratifiedTbl_eq) accelerating 500/500 Rust↔Lean DRT (T0 + T5d + T6 + T7a/T7c, all 3 Spec variants, multi-channel Count + trivial k=0/k>max bounds, Scope::Default/Explicit) to 0.21s with 0 divergences, 10/10 domain/purity tests, 3/3 doc-tests, 0 clippy/rustdoc warnings, all 3 runnable examples, and visually verified 15-page Typst paper.
---

<!-- abstract:start -->
## Executive Abstract

Empirically validated and hermetically verified **`baugr` v0.5.0 (`ececfa6`, [`ADR-0022`](../adrs/ADR-0022-baugr-v05-unified-minimal-theory-and-opaque-chambers.md))**:
- **Pre-Implementation Prototype**: Verified the unified 2-atom `Obs`, flat 3-variant counting `Cond`, unified 3-variant `Spec`, and `noOpaqueWall_iff_sameChamberOrBorder` in standalone Lean 4 (`MinimalTheory.lean`, `0` warnings, `0 sorryAx`) and a 5-scenario Rust torture test (`Microgrid`, `Tenancy + Silent Listener`, `Raft`, `Cyclic Routing Ring A <-> B`, `Multi-Channel Quorum + Zero Phantom Edges` — `5/5` PASS).
- **Lean 4 Formal Kernel (`baugr-oracle` / `lean-audit`)**: **31/31** audited core theorems (`0` warnings, `0 sorryAx`, zero `Mathlib`, `25` Lake jobs in `35 s`), adding the constructive $O(1)$ Opaque-Chamber Equivalence (`noOpaqueWall_iff_sameChamberOrBorder`, `[propext, Quot.sound]` only) and machine-checking the oracle's tabulated evaluator (`lookupTbl_evalStratifiedTbl_eq`, eliminating exponential closure blowup).
- **Rust↔Lean DRT (`drt`)**: **500/500** randomized cases covering `T0`, `T5d`, `T6`, `T7a/T7c`, all 3 `Spec` variants, multi-channel `Cond::Count` + trivial `k=0`/`k>max` bounds, and `Scope::Default`/`Explicit` -> **`0` divergences in `0.21 s`** (`--release`).
- **Rust Quality, Examples & Paper**: `7/7` hermetic `nix flake check -L` PASS (`fmt`, `clippy` `4.22 s`, `doc` `1.11 s`, `test` `10/10` + `1/1` + `3/3`, `lean-audit`, `drt`, visually verified 15-page `paper`), `alejandra --check` clean, and all 3 examples (`microgrid`, `tenancy`, `raft`) PASS.
<!-- abstract:end -->

# EXP-0023: `baugr` v0.5.0 Unified Minimal Theory Verification (`ececfa6`)

## 1. Pre-Implementation Prototyping Results

Before touching production `baugr/`, the five unified design choices (`D1-a` + `O1` + `D3-a` + `D4-a` + `D5-a`) were tested in isolation:
1. **Lean 4 Minimal Core (`MinimalTheory.lean`)**: Proved `evalCond_mono`, `quenchStep_mono`, `autonomy_unaccepted_offer_inert`, tight zero-phantom-edge `evalCond_local`, and `noOpaqueWall_iff_sameChamberOrBorder` under `ValidForest` (`0` warnings, `0 sorryAx`).
2. **Rust 5-Scenario Torture Test**: Exercised `Microgrid` (zero `Cond`/`Obs` duplication), `Tenancy + Silent Listener` (`Scope::Explicit`), `Raft` (`Count(2, [Promise(n1..n3)])`), `Cyclic Routing Ring A <-> B` (same-stratum positive cycle via `Spec::Conditional`), and `Multi-Channel Quorum + Zero Phantom Edges` (`Count(2, [Bindings(primary), Bindings(backup)])` + `Count(0, _)` / `Count(99, _)` emitting 0 causal edges) — **`5/5` PASS**.

---

## 2. Hermetic `nix flake check -L` Matrix (`ececfa6`)

Command: `nix flake check -L /home/lw/workspace/baugr` — **EXIT 0 (`all checks passed!`)**.

| Check | Scope | Result | Timing / Evidence |
| :--- | :--- | :---: | :--- |
| `fmt` | `cargo fmt -- --check` | **PASS** | Clean formatting across all 8 `src/` files, `tests/`, `examples/` |
| `clippy` | `cargo clippy --release --locked --all-targets -- --deny warnings` | **PASS** | `4.22 s`, `0` warnings (`unsafe_code = "forbid"`, `pedantic = "deny"`) |
| `doc` | `cargo doc --release --locked --no-deps` | **PASS** | `1.11 s`, `0` rustdoc warnings |
| `test` | `cargo test --release --locked` | **PASS** | `10/10` domain/purity tests (`0.01 s`), `1/1` 500-case property test (`0.05 s`), `3/3` doc-tests (`0.00 s`) |
| `lean-audit` | Lake build + `#print axioms` (`Audit.lean`) | **PASS** | `25` jobs (`35 s`), **`31/31` theorems**, `0` warnings, **`0 sorryAx`** |
| `drt` | `cargo test --release --locked --test drt` vs compiled `baugr-oracle` | **PASS** | **`500/500` cases (incl. `T0` chamber, `Fixed`/`Conditional`/`Derived`, multi-channel `Count`, `Scope`, `T7c`), `0` divergences in `0.21 s`** |
| `paper` | Hermetic `typst compile paper/baugr.typ` | **PASS** | 15-page v0.5 paper (9 sections) compiled cleanly & visually verified page-by-page |

Also verified: `alejandra --check flake.nix` PASS and all three runnable examples (`microgrid`, `tenancy`, `raft`) execute cleanly with zero lint warnings.

---

## 3. Machine-Checked Oracle Tabulation Fix

During initial DRT testing with multi-channel nested `Cond::Count(k, 1..=3 Obs)` inside depth-2 `AtLeast`, Lean's unmemoized closure evaluator `stratumIter : Nat -> State P O U` hit exponential blowup across `steps = |P| + 2` iterations. Rather than weakening DRT inputs or trusting an unverified cache, `Baugr/Oracle/Main.lean` introduces a concrete list-tabulated evaluator `evalStratifiedTbl` backed by a **machine-checked Lean 4 extensional equivalence theorem**:
```lean
theorem lookupTbl_evalStratifiedTbl_eq ... :
    lookupTbl (evalStratifiedTbl sys α rank steps maxS) = evalStratified sys α rank steps maxS
```
This dropped 500-case Lean DRT runtime from > 60 s (hang) to **`0.21 s`** (`--release`, `0.50 s` debug) with zero trust gap against `Baugr.evalStratified`.

---

## 4. Lean 4 Audited Axiom Ledger (`31/31` Theorems, `0 sorryAx`)

All 31 core theorems mechanically audited via `lean/Baugr/Audit.lean` (`lean4 4.35.0`, zero `Mathlib`):
- **Zero axioms (2)**: `LinkKind.inv_inv`, `hasEdge_inv`.
- **`[propext]` only (5)**: `allowed_antisym`, `hasEdge_wellFormed`, `allowed_pos_trans`, `inference_contains_expresses`, `inference_near_expresses`.
- **`[propext, Quot.sound]` (18)**: `coarseGrain_wellFormed`, `evalCond_mono`, `evalCond_mono_pol`, `quenchStep_mono`, `quenchIter_le_any_prefixed`, `quenchIter_chain`, `cyclic_conditional_never_quenches`, `checkValidStratification_sound`, `stratumStep_mono`, `autonomy_unaccepted_offer_inert`, `projectSst_wellFormed`, `perturbation_in_reverse_cone`, **`noOpaqueWall_iff_sameChamberOrBorder`**, `noOpaqueWall_refl`, `noOpaqueWall_symm`, `opaque_interior_perturbation_contained`, `opaque_no_direct_causal_crossing`, `opaque_event_horizon_cut`.
- **`[propext, Classical.choice, Quot.sound]` (6)**: `stratified_agrees_with_positive`, `stratumIter_fixed_point`, `evalStratified_fixed_point`, `stratification_independent`, `opaque_non_piercing`, `opaque_non_piercing_inward`.
