---
id: EXP-0026
title: Baugr v0.8.0 Bilateral Promise Law Verification — 27 Lean 4 Theorems, 500-Case Bilateral Non-Boolean DRT, and 7/7 Hermetic Checks
type: experiment
status: completed
created: 2026-11-28
updated: 2026-11-28
domain: foundations
tags: [baugr, lean4, rust, drt, bilateral-binding, autonomy, verification]
summary: Hermetically verified baugr v0.8.0 (7a280d9, ADR-0025) across all 7 Nix flake checks after mechanically enforcing the Bilateral Promise Law (canDepend) in Rust and Lean 4: 27/27 audited Lean 4 theorems (23 jobs, 0 warnings, 0 sorryAx, zero Mathlib) adding two [propext]-only non-tautological Law I theorems (autonomy_unaccepted_offer_inert & autonomy_untargeted_imposition_inert), 500/500 bilateral + non-boolean (V = usize in 0..4) Rust↔Lean DRT in 0.35s (--release) with 0 divergences, 8/8 domain/bilateral/purity tests (0.00s), 0.07s standalone 500-case property test, 3/3 doctests, all 3 Conditional Promise Law examples (microgrid with passive auditor + blocked hijack, raft, f32 tenancy with blocked hijack), alejandra clean, and visually inspected 14-page Typst paper.
---

<!-- abstract:start -->
## Executive Abstract

Hermetically verified **`baugr` v0.8.0 (`7a280d9`, [`ADR-0025`](../adrs/ADR-0025-baugr-v08-bilateral-promise-law-and-target-enforcement.md))**:
- **Lean 4 Formal Kernel (`lean-audit`)**: **27/27** audited theorems (`23` Lake jobs, `0` warnings, `0 sorryAx`, zero `Mathlib`), adding `[propext]`-only `autonomy_unaccepted_offer_inert` (Polarity + Conditional Promise Law) and `autonomy_untargeted_imposition_inert` (Bilateral Target Enforcement) holding unconditionally even if `observes = fun _ _ => true`.
- **500-Case Bilateral Non-Boolean DRT (`drt`)**: **`0` divergences across `500/500` cases in `0.35 s`** (`--release`), additionally checking Law I-c/I-d on every projected `+LeadsTo` edge (`inBoundary || bilateralBinding`) across all 500 randomized graphs.
- **Full Hermetic Gate (`nix flake check -L`)**: **7/7** checks GREEN (`fmt`, `clippy`, `doc`, `test` `8/8` + `0.07 s` + `3/3`, `lean-audit`, `drt`, visually verified 14-page `paper`) + `alejandra --check` + all 3 examples (`microgrid`, `raft`, `tenancy`).
<!-- abstract:end -->

# EXP-0026: `baugr` v0.8.0 Hermetic Verification (`7a280d9`)

## 1. Hermetic `nix flake check -L` Matrix (`7a280d9`)

Command: `nix develop /home/lw/workspace/baugr#default --command alejandra --check /home/lw/workspace/baugr/flake.nix && nix flake check -L /home/lw/workspace/baugr` — **EXIT 0 (`all checks passed!`)**.

| Check | Scope | Result | Timing / Evidence |
| :--- | :--- | :---: | :--- |
| `fmt` | `cargo fmt -- --check` | **PASS** | Clean formatting across `src/`, `tests/`, `examples/` |
| `clippy` | `cargo clippy --release --locked --all-targets -- --deny warnings` | **PASS** | `0` warnings (`unsafe_code = "forbid"`, `pedantic = "deny"`, `as_conversions = "deny"`) |
| `doc` | `cargo doc --release --locked --no-deps` | **PASS** | `0` rustdoc warnings |
| `test` | `cargo test --release --locked` | **PASS** | `8/8` domain/bilateral/purity tests (`0.00 s`), `1/1` 500-case property test (`0.07 s`), `3/3` doctests (`0.01 s`) |
| `lean-audit` | Lake build + `#print axioms` (`Baugr/Audit.lean`) | **PASS** | `23` jobs, **`27/27` audited theorems**, `0` warnings, **`0 sorryAx`** |
| `drt` | `cargo test --release --locked --test drt` vs compiled `baugr-oracle` | **PASS** | **`500/500` cases (`V = usize ∈ 0..4`, Law I-c/I-d, `T0`, `T5d`, `T6`, `T7a/T7c`), `0` divergences in `0.35 s`** |
| `paper` | Hermetic `typst compile paper/baugr.typ` | **PASS** | 14-page v0.8 paper (`0` Typst warnings), visually inspected PNG pages |

---

## 2. Example & Complete-Information Verification

- `microgrid`: True Conditional Promise Law (`-sense_mains`, `-recv_reqs` → `+priority_grant`), `auditor_witnessed=2100W (hijack_blocked=true)`, degraded `800 W` partial Priority-1 grant + strict diesel failover, `J^-(clinic_aux) = 14 nodes`, `bank_east dir = 3 interior / 6 surface`.
- `raft`: Superagent `inBoundary` 2-of-3 quorum emergence + bilateral external `-AppReady` + blocked opaque-wall piercing (`J^-(app_ready) = 5 nodes`).
- `tenancy`: Continuous `V = f32` trust (`-accept_requests` → `+exclusive_grant` ↔ `-accept_lease`), `auditor_observes=true, hijack_blocked=true`, `0` `lint()` warnings.
- Bonus catch during doctest verification: `lint()` + `canDepend` immediately caught a self-looping `observes` filter in the Quick Start where `"battery"`'s `-sense` matched `"battery"`'s own `+backup` `AcPower` promise—proving the real-world bug-catching power of `CompleteInformation` + F1 cycle checking!
