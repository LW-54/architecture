---
id: EXP-0025
title: Baugr v0.7.0 Concrete Open-Body Promise Verification — 25 Lean 4 Theorems, 500-Case Non-Boolean DRT, Modular Examples, and 7/7 Hermetic Checks
type: experiment
status: completed
created: 2026-11-28
updated: 2026-11-28
domain: foundations
tags: [baugr, lean4, rust, drt, open-payloads, concrete-promise, verification]
summary: Hermetically verified baugr v0.7.0 (267eb95, ADR-0024) across all 7 Nix flake checks after refactoring trait Promise into the concrete open-body type Promise<A, B, V> with PromiseGraph<A, V> and typed PromiseHandle<B>: 25/25 audited Lean 4 theorems (23 jobs, 0 warnings, 0 sorryAx, zero Mathlib) with self-exclusion (d != p) in deps, 500/500 non-boolean (V = usize in 0..4) Rust↔Lean DRT in 0.39s (--release) with 0 divergences (and standalone 500-case Rust property test dropping from 0.16s to 0.09s via Copy PromiseId keys!), 7/7 domain/purity tests, 3/3 doctests, 0 clippy/rustdoc warnings, all 3 modular zero-enum examples (microgrid with live SiteAuditor, raft, continuous-f32 tenancy), alejandra clean, and visually inspected 13-page Typst paper.
---

<!-- abstract:start -->
## Executive Abstract

Hermetically verified **`baugr` v0.7.0 (`267eb95`, [`ADR-0024`](../adrs/ADR-0024-baugr-v07-concrete-open-body-promise-and-handles.md))**:
- **Lean 4 Formal Kernel (`lean-audit`)**: **25/25** audited theorems (`23` Lake jobs, `0` warnings, `0 sorryAx`, zero `Mathlib`) with exact `(d != p)` self-exclusion in `deps` mirroring Rust 1:1.
- **500-Case Non-Boolean Rust↔Lean DRT (`drt`)**: **`0` divergences across `500/500` cases in `0.39 s`** (`--release`, faster than v0.6's `0.42 s`), while the standalone 500-case Rust property test sped up **`1.78×`** (`0.16 s` → `0.09 s`) because `Copy` `PromiseId` eliminates cloning whole promise structs inside `BTreeMap` and `SstGraph`!
- **Full Hermetic Gate (`nix flake check -L`)**: **7/7** checks GREEN (`fmt`, `clippy` `1.79 s`, `doc` `0.61 s`, `test` `7/7` + `0.09 s` + `3/3`, `lean-audit`, `drt`, visually verified 13-page `paper`) + `alejandra --check` + all 3 modular zero-enum examples (`microgrid`, `raft`, `tenancy`).
<!-- abstract:end -->

# EXP-0025: `baugr` v0.7.0 Hermetic Verification (`267eb95`)

## 1. Hermetic `nix flake check -L` Matrix (`267eb95`)

Command: `nix develop /home/lw/workspace/baugr#default --command alejandra --check /home/lw/workspace/baugr/flake.nix && nix flake check -L /home/lw/workspace/baugr` — **EXIT 0 (`all checks passed!`)**.

| Check | Scope | Result | Timing / Evidence |
| :--- | :--- | :---: | :--- |
| `fmt` | `cargo fmt -- --check` | **PASS** | Clean formatting across `src/`, `tests/`, `examples/` |
| `clippy` | `cargo clippy --release --locked --all-targets -- --deny warnings` | **PASS** | `1.79 s`, `0` warnings (`unsafe_code = "forbid"`, `pedantic = "deny"`, `as_conversions = "deny"`) |
| `doc` | `cargo doc --release --locked --no-deps` | **PASS** | `0.61 s`, `0` rustdoc warnings |
| `test` | `cargo test --release --locked` | **PASS** | `7/7` domain/purity tests (`0.00 s`), `1/1` 500-case property test (`0.09 s`, `1.78×` faster vs. v0.6!), `3/3` doctests (`0.00 s`) |
| `lean-audit` | Lake build + `#print axioms` (`Baugr/Audit.lean`) | **PASS** | `23` jobs, **`25/25` audited theorems**, `0` warnings, **`0 sorryAx`** |
| `drt` | `cargo test --release --locked --test drt` vs compiled `baugr-oracle` | **PASS** | **`500/500` cases (`V = usize ∈ 0..4`, `T0`, `T5d`, `T6`, `T7a/T7c`), `0` divergences in `0.39 s`** |
| `paper` | Hermetic `typst compile paper/baugr.typ` | **PASS** | 13-page v0.7 paper (`0` Typst warnings), visually inspected PNG pages |

---

## 2. Modular Example Verification (Zero `PromiseKind` / Zero `GridBody`)

- `microgrid`: Independent payload structs (`DcPower`, `AcPower`, `PowerRequest`, `DrawnPower`, `ResidualPower`, `LocalDiesel`, `AuditSummary`), 2 merged opaque banks (`bank_east`, `bank_west`), live `SiteAuditor` (`active_grants: 3, total_granted_watts: 2100`), degraded `800 W` partial Priority-1 grant, strict diesel failover, `J^-(clinic_aux) = 12 nodes`.
- `raft`: Independent `ReplicaVote`, `DurableWrites`, `AppReady` payloads; `2/3` quorum holds, `1/3` drops, piercing blocked (`J^-(app_ready) = 5 nodes`).
- `tenancy`: Independent `PortRequest`, `PortLease`, `AcceptedLease`, `AuditRecord` payloads under continuous `V = f32` trust (`t0` at `0.35 < 0.80` rejected; `t1` wins exclusively; `sec-audit` records lease via `scope \ target`).
