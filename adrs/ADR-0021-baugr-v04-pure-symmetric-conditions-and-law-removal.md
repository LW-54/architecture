---
id: ADR-0021
title: Baugr v0.4 Purity Refinement — Removal of External Law Module & StaticUpperBound in Favor of Pure Symmetric Conditions (±f(obs) | C)
type: adr
status: accepted
created: 2026-11-27
updated: 2026-11-27
domain: foundations
tags: [adr, baugr, promise-theory, purity, symmetry, conditions, lean4, rust]
rfd: null
assumptions: []
supersedes: []
superseded_by: null
summary: Amends ADR-0020 (baugr v0.4.0 @ 0d2673e, net -1,246 LOC) by removing the external src/law/ module (BudgetBy, DisjointBy, AgreementBy, CardinalityBy, ResourceMonoid, Cap<R>, ScopeLaw, ResolutionView, StaticUpperBound, DownwardClosedLaw) and lean/Baugr/{Law,Thm/Law}.lean so baugr exposes strictly three irreducible mathematical modules (promise, spacetime, projection) and 30 zero-sorryAx Lean 4 theorems. General bindings need not be quantifiable or ordered, and domain constraints (budgets, passive monitors, exclusive leases, protocol alignment, quorums) emerge cleanly from autonomous promises, overlap, and symmetric value-derived conditional promises (±b | C and ±f(obs) | C — both derive_offer and derive_use). Also adds symmetric LocalView::interior_use and updates all examples, README, and the 15-page Typst paper end-to-end.
---

<!-- abstract:start -->
## Executive Abstract

Amends [`ADR-0020`](ADR-0020-baugr-v04-by-construction-hardening-and-algebraic-unification.md) (`baugr` v0.4.0, commit `0d2673e`, net `-1,246` LOC) to achieve strict domain-agnostic minimality and full offer/use symmetry:
1. **Deletion of External `law/` & `StaticUpperBound` (`-1,148` LOC across Rust + Lean)**: Removes `src/law/{mod,monoid,standard}.rs`, `PromiseSystem::{static_upper_bound, try_static_upper_bound}`, and `lean/Baugr/{Law,Thm/Law}.lean`. Arbitrary promise bindings need not carry numeric quantities or partial orders; forcing monoidal budgets (`sum <= cap`) or fixed-body-only `StaticUpperBound` discharge into L0 artificially narrows a general calculus and duplicates what autonomous conditions already express cleanly.
2. **Conditions & Symmetric `±f(obs) | C` as the Single Coordination Mechanism**: Budgets, exclusive port leases, passive Stratum-1 overload monitors (`Obs::accepted`), protocol alignment (`BodyAlgebra::overlap`), quorums (`Cond::assisted_quorum`), and unique-provider checks (`assisted_quorum(u, 1) && !assisted_quorum(u, 2)`) live natively inside autonomous agents and conditions—without external god-mode law wrappers.
3. **Full `+`/`-` Symmetry Everywhere**: Adds `LocalView::interior_use` alongside `interior_offer`, showcases **both** provider-side `+f(obs) | C` (`derive_offer`) and consumer-side `-f(obs) | C` (`derive_use`) in `examples/microgrid.rs`, converts `examples/tenancy.rs` to pure exclusive port leasing via `±f(obs) | C`, and updates `README.md` + the 15-page Typst paper (`paper/baugr.typ`, 9 sections, **30/30** zero-`sorryAx` Lean 4 theorems).
<!-- abstract:end -->

# ADR-0021: `baugr` v0.4 Purity Refinement — Removing External `law/` & `StaticUpperBound` in Favor of Pure Symmetric Conditions

## 1. Context & First-Principles Critique

During co-design review of `ADR-0020`, two deep purity flaws in the `src/law/` layer were identified:
1. **Artificial Numeric/Order Bias & Non-Generalizability of `StaticUpperBound`**:
   - A general mutual-information binding `b₁ ∩ b₂` in Promise Theory can be *anything* (a cryptographic capability, an agreed schema, a routing adjacency, a human consent, a physical coupling)—not necessarily a quantifiable resource with a monoidal ordering `sum <= cap`.
   - `StaticUpperBound` (`B_max(S)`) could not handle value-derived promises (`±f(obs) | C`) at all (`try_static_upper_bound()` returned `None`), produced false positives across mutually exclusive failover branches, and only applied to downward-closed predicates.
2. **Redundancy with Symmetric `±f(obs) | C` & `Cond`**:
   - Originally added in `v0.2` before `±f(obs) | C` existed, the 4 built-in law structs (`BudgetBy`, `DisjointBy`, `AgreementBy`, `CardinalityBy`) were specific post-hoc global checkers duplicating what autonomous promises and conditions now handle natively:
     - **Budgets & passive monitors**: provider Request→Grant (`+f(obs) | C`) prevents overdraw by construction, or a Stratum-1 monitor observing `Obs::accepted` detects overload without cycles.
     - **Exclusivity (`DisjointBy`)**: resource-owning agent (e.g., host owning TCP port 80) accepts lease requests and derives exclusive grants (`+f(obs) | C`).
     - **Protocol alignment (`AgreementBy`)**: enforced directly in `BodyAlgebra::overlap` (or an observer superagent).
     - **Quorums & unique provider (`CardinalityBy`)**: already native `Cond::assisted_quorum` / `!Cond::assisted_quorum` / `Cond::at_least`.
   - Callers who still want external CI assertions already have direct access to `&resolved.bindings` without L0 imposing a pre-baked law taxonomy.
3. **Symmetric `+f(obs)` / `-f(obs)` Representation**:
   - Prose and examples had drifted toward emphasizing `+f(obs) | C` over `-f(obs) | C`, and `LocalView` exposed `interior_offer` without its dual `interior_use`.

## 2. Decision Ratified (`0d2673e`)

- **Three Irreducible Modules Only**: `baugr` exposes strictly [`promise`](../../baugr/src/promise/mod.rs), [`spacetime`](../../baugr/src/spacetime.rs), and [`projection`](../../baugr/src/projection.rs) (8 `.rs` files total, `#![no_std]` + `alloc`, 0 runtime deps, `#![forbid(unsafe_code)]`), mirrored by 3 Lean 4 spec modules (`Spacetime`, `Promise`, `Projection`) and 6 proof modules (**30/30** audited zero-`sorryAx` theorems).
- **Delete `src/law/` & `lean/Baugr/{Law,Thm/Law}.lean`**: Removes `ScopeLaw`, `DownwardClosedLaw`, `StaticUpperBound`, `ResolutionView`, `ResourceMonoid`, `Cap<R>`, `BudgetBy`, `DisjointBy`, `AgreementBy`, and `CardinalityBy`.
- **Full `+`/`-` Symmetry**: Adds `LocalView::interior_use`, demonstrates provider `+f(obs) | C` (`derive_offer`) paired with consumer `-f(obs) | C` (`derive_use`) in `examples/microgrid.rs`, demonstrates pure condition-driven exclusive port leasing in `examples/tenancy.rs`, and updates all docs, `README.md`, and the 15-page Typst paper (`paper/baugr.typ`).

## 3. Verification
Full evidence logged in [`EXP-0021`](../experiments/EXP-0021-baugr-v04-pure-three-module-30-theorems-and-drt.md):
- **30/30** audited Lean 4 theorems (`0` warnings, `0 sorryAx`, zero `Mathlib`, 25 Lake jobs in `40 s`).
- **500/500** channel-sharp Rust↔Lean DRT + `T7c` zero-crossing check (`0` divergences in `0.25 s`).
- **7/7** hermetic `nix flake check` gates GREEN (`fmt`, `clippy`, `doc`, `test` 9+1+3, `lean-audit`, `drt`, visually verified 15-page `paper`).
