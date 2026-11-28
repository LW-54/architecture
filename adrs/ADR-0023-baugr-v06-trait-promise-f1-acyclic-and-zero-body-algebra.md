---
id: ADR-0023
title: Baugr v0.6 Promise-Centric Minimal Rebuild — trait Promise, F1 Acyclic Stratification, Arbitrary Assessments V, Plain BTreeSet Scopes, and Zero Central BodyAlgebra
type: adr
status: accepted
created: 2026-11-28
updated: 2026-11-28
domain: foundations
tags: [adr, baugr, promise-theory, trait-promise, f1, non-boolean, containment, lean4, rust]
rfd: null
assumptions: []
supersedes: []
superseded_by: null
summary: Amends ADR-0022 (baugr v0.6.0 @ 0923a0d, net -4,331 LOC) following a second-pass first-principles simplification (RES-0031, EXP-0024): (1) centers the entire library on trait Promise with Polarity::{Plus, Minus}, plain BTreeSet<Self::Agent> target and scope, voluntary observes(&self, other), and pure eval(&self, observed) over arbitrary payload Body and arbitrary subjective Assessment V (lifting the boolean-only restriction), (2) eliminates central BodyAlgebra/DeriveAlgebra, embedded Cond/Obs/Spec ASTs, PromiseMeta, Observed, Box<dyn>, forced IDs, and AgentSet/Scope wrapper enums/aliases, (3) adopts F1 pure acyclic causal stratification (single-pass Kahn topological sort, zero closed timelike curves in γ(3,4), bidirectional agent protocols preserved on Events), (4) unifies all visibility under one zero-special-case law canObserve = inScope && noOpaqueWall, and (5) renames PromiseSystem -> PromiseGraph and Hierarchy -> Containment (25/25 zero-sorryAx Lean 4 theorems over arbitrary V, 500/500 non-boolean DRT in 0.42s, 7/7 hermetic checks GREEN).
---

<!-- abstract:start -->
## Executive Abstract

Amends [`ADR-0022`](ADR-0022-baugr-v05-unified-minimal-theory-and-opaque-chambers.md) (`baugr` v0.6.0, commit `0923a0d`, net **`-4,331 LOC`**), ratifying six user-locked first-principles simplifications from [`RES-0031`](../research/RES-0031-baugr-v06-promise-centric-f1-and-monotonicity-study.md) and verified in [`EXP-0024`](../experiments/EXP-0024-baugr-v06-25-theorems-nonboolean-drt-and-mono-asm.md):
1. **Central `trait Promise` & Zero `BodyAlgebra`**: Eliminates `BodyAlgebra`, `DeriveAlgebra`, `Cond`/`Obs`/`Spec` ASTs, `PromiseMeta`, `Observed`, `Box<dyn>`, and forced external `id` fields. Every promise directly exposes `promiser`, `polarity`, `target`, `scope`, `observes`, and `eval`.
2. **Arbitrary Subjective Assessment Space $V$**: Generalizes $\alpha : A \times P \to V$ from boolean-only to *any* user type (`bool`, continuous `f32` trust, `usize` tiers, Kleene logic); all 25 Lean 4 theorems hold polymorphically over $V$.
3. **Pure Acyclic Causal Stratification (F1)**: Single-pass topological evaluation (`Kahn`), rejecting promise-level cycles (`CycleError`, zero closed timelike curves in $\gamma(3,4)$) while keeping bidirectional agent protocols (`A:net -> B:dns -> A:tls`) acyclic on promise Events—avoiding an embedded monotonicity DSL.
4. **`Polarity::{Plus, Minus}` & Plain `BTreeSet<Self::Agent>`**: Keeps explicit `+`/`-` polarity for voluntary bilateral alignment; uses plain `BTreeSet` directly for `target` (who can act) and `scope` (who can observe), removing `AgentSet`/`Scope` wrapper enums and redundant aliases.
5. **One Uniform Visibility Law & Clean Naming**: `canObserve(obs, p) := (obs == p.promiser() || p.scope().contains(obs)) && noOpaqueWall(obs, p.promiser())` with zero special cases; renames `PromiseSystem` → `PromiseGraph` and internal `Hierarchy` → `Containment` (`ContainmentError`).
6. **Clean Separation of Phase 2 Optimization**: Defers arena IDs, bitset scopes, `no_alloc`, and LLVM/metaprogramming optimizations to Phase 2 strictly behind this pure mathematical base model.
<!-- abstract:end -->

# ADR-0023: `baugr` v0.6 Promise-Centric Minimal Rebuild

## 1. Ratified Architecture & Core Contract

| Aspect | `baugr` v0.5.0 (`ADR-0022`) | **`baugr` v0.6.0 (`ADR-0023`, `0923a0d`)** |
| :--- | :--- | :--- |
| **Core abstraction** | `Promise` struct + `PromiseSystem<P, A, B, R>` + `BodyAlgebra` + `DeriveAlgebra` | Single **`trait Promise`** (`Agent`, `Body`, `Assessment`) + **`PromiseGraph<P>`** |
| **Polarity** | `Body::Offer` / `Body::Use` | **`Polarity::Plus`** (`+`) / **`Polarity::Minus`** (`-`) |
| **Target & Scope** | `AgentSet::{All, Set}` + `Scope::{Default, Explicit}` | Plain **`BTreeSet<Self::Agent>`** directly (`target` = act, `scope` = observe) |
| **Visibility rule** | Split `Obs::Promise` (`inBoundary`) vs. `Obs::Bindings` (own-only) | **One uniform law**: `canObserve = inScope && noOpaqueWall` |
| **Evaluation semantics** | `Cond`/`Obs`/`Spec` AST + Kosaraju SCC + Tarski fixed point | **F1 pure acyclic DAG** (`Kahn`, single-pass `evalGraph`, zero monotonicity DSL) |
| **Assessment type `V`** | Fixed `bool` ($\alpha : A \times P \to \{\bot, \top\}$) | **Arbitrary generic `V`** ($\alpha : A \times P \to V$: `bool`, `f32`, `usize`, lattices) |
| **Containment naming** | `Hierarchy` / `add_agent` / `add_superagent` | Internal **`Containment<A>`** + public **`ContainmentError<A>`** + `set_opaque` + `merge` |
| **Codebase footprint** | `31` Lean theorems (incl. 914-LOC `Quenching.lean`) | **`25` Lean theorems** (`0 sorryAx`, **`-4,331` net LOC** across repo) |

---

## 2. Formal Guarantees Preserved (and Strengthened Over Arbitrary $V$)

All Four Universal Laws remain machine-checked in pure Lean 4 (`0 sorryAx`, zero `Mathlib`) and are strictly *stronger* because every theorem quantifies universally over arbitrary payload type `B` and arbitrary subjective assessment type `V`:
- **Law I (Autonomy / Non-Coercion)**: `autonomy_unobserved_promise_inert` & `autonomy_out_of_scope_inert`.
- **Law II (Boundary Integrity / Event-Horizon Cut)**: `noOpaqueWall_iff_sameChamberOrBorder`, `opaque_non_piercing`, `opaque_non_piercing_inward`, `opaque_interior_perturbation_contained`, `opaque_no_direct_causal_crossing`, `opaque_event_horizon_cut`.
- **Law III (Causal Locality)**: `projectSst_wellFormed`, `perturbation_in_reverse_cone`.
- **Law IV (Order Independence & Zero Closed Timelike Curves)**: `checkValidStratification_sound`, `evalGraph_stable`, `evalGraph_fixed_point`, `stratification_independent`, `causal_dag_no_closed_timelike_curve`.

---

## 3. Verification & Consequences

- **Verification (`EXP-0024`)**: `nix flake check -L /home/lw/workspace/baugr` passes **7/7** hermetic gates (`fmt`, `clippy` `1.55 s`, `doc` `0.65 s`, `test` `7/7` + `1/1` + `3/3`, `lean-audit` `25/25` `0 sorryAx`, `drt` `500/500` non-boolean `V = usize` in `0.42 s` with `0` divergences, visually verified 13-page `paper`), plus `alejandra --check` and all 3 realistic runnable examples (`microgrid`, `raft`, `tenancy`).
- **Consequence for Phase 2**: The base mathematical model is now maximally clean and free of premature optimization. Phase 2 can locally introduce arena interning, bitset scopes, zero-heap (`no_alloc`) execution, `rustc`/LLVM specialization, and metaprogramming while escaping to this exact general model when needed and mechanically locking every optimization against the same Lean 4 oracle.
