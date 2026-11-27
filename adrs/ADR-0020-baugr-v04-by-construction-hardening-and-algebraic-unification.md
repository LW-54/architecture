---
id: ADR-0020
title: Baugr v0.4 — By-Construction Hardening, Event-Horizon Vertex Cut, Type-Safe Static Discharge, and Algebraic Unification
type: adr
status: accepted
created: 2026-11-27
updated: 2026-11-27
domain: foundations
tags: [adr, baugr, promise-theory, event-horizon, static-discharge, algebra, lean4, rust]
rfd: null
assumptions: []
supersedes: []
superseded_by: null
summary: Amends ADR-0019 (baugr v0.3 -> v0.4.0 @ c42600d) via a strict elegance-and-purity audit applying eight by-construction rectifications while intentionally omitting exogenous Cond::Premise(X) to stay true to Burgess's Promise Theory ontology: (1) unifies BodySpec into orthogonal Body<Spec<P, O, R>, Spec<P, U, R>> with canonical deduplicated BTreeSet<Obs<P>>; (2) hardens recursive Russian-doll opaque boundaries (visibleInterior = strictAncestor ∧ noOpaqueWall) and autonomy-guards condDeps/obsDeps, unlocking Lean 4's Topological Event-Horizon Vertex-Cut Theorem (opaque_no_direct_causal_crossing, opaque_event_horizon_cut) and unconditional Law I (autonomy_unaccepted_offer_inert); (3) adds channel-sharp DeriveAlgebra::may_overlap / ruleCompat to eliminate spurious cross-protocol derived cycles; (4) enforces compile-time StaticUpperBound::discharge<L: DownwardClosedLaw> backed by Lean List.Sublist (activeBindings_sublist_staticMax, budget_downward_closed); (5) collapses redundant laws/monoids into 4 orthogonal laws (BudgetBy, DisjointBy, AgreementBy, CardinalityBy) + monoid top-completion Cap<R> (R^⊤); and (6) hardens Hierarchy reparenting, kind-filtered SST sources/sinks, lint() diagnostics, and allocation-free resolution, verified by 37/37 zero-sorryAx Lean 4 theorems and 500/500 DRT (0 divergences in 0.20s).
---

<!-- abstract:start -->
## Executive Abstract

Amends [`ADR-0019`](ADR-0019-baugr-v03-value-derived-promises-and-static-discharge.md) (`baugr` v0.3 → **v0.4.0**, commit `c42600d`) following a strict elegance, soundness, and purity audit of the entire Rust + Lean 4 kernel:
1. **Omission of `Cond::Premise(X)` (True to Burgess)**: Rejects exogenous black-box predicates; every conditionable fact remains an explicit agent/promise in $\Phi(\mathcal{S})$ with visibility scope $\sigma$, complete-information auditing, and causal light cones.
2. **Orthogonal Promise Representation**: Replaces 4-variant `BodySpec` with `Body<Spec<P, O, R>, Spec<P, U, R>>` (polarity encoded once, fixed-vs-derived once) and deduplicated `BTreeSet<Obs<P>>` (making duplicate `Obs` double-counting and order-dependence structurally unrepresentable).
3. **Recursive Event-Horizon Vertex Cut & Unconditional Law I**: Enforces `visibleInterior = isStrictAncestor ∧ noOpaqueWall` on `Interior` (closing nested opaque-wall piercing by enclosing ancestors) and autonomy-guards `condDeps`/`obsDeps`, unlocking Lean 4's **Topological Event-Horizon Vertex-Cut Theorem** (`opaque_no_direct_causal_crossing`, `opaque_event_horizon_cut`) and unconditional `autonomy_unaccepted_offer_inert`.
4. **Channel-Sharp `DeriveAlgebra::may_overlap` / `ruleCompat`**: Prevents false `UnstratifiableCycle` rejections and collapsed light cones in multi-protocol derived systems (`Request → Grant → Ack`), while gating runtime overlap on `mayBind` for 100% soundness.
5. **Compile-Time `DownwardClosedLaw` + `List.Sublist` Discharge & Minimal Orthogonal Law Basis**: Replaces unsound `ResolutionView` static discharge with `StaticUpperBound::discharge<L: DownwardClosedLaw>` backed by Lean `activeBindings_sublist_staticMax` and `budget_downward_closed`; deletes 5 redundant wrappers (`ValencyLaw`, `QuorumLaw`, `UniqueProviderLaw`, `MaxOne`, `Unbounded`) in favor of **4 orthogonal laws** (`BudgetBy`, `DisjointBy`, `AgreementBy`, `CardinalityBy`) + **1 monoid top-completion `Cap<R>` ($R^\top$)**.
6. **By-Construction Edge-Case Hardening**: Rejects silent reparenting in `Hierarchy::contain` (`AlreadyContained`), strictly kind-filters `SstGraph::{sources,sinks}`, expands `lint()` (`OpaqueWallBlocked`, `UnknownTargetAgent`, `AtLeast` null-potency), eliminates per-iteration `BTreeMap::clone()` in `resolve()`, and upgrades `F0` to **37/37** zero-`sorryAx` Lean 4 theorems + **500/500** DRT (`0` divergences in `0.20 s`).
<!-- abstract:end -->

# ADR-0020: `baugr` v0.4 — By-Construction Hardening, Event-Horizon Vertex Cut, Type-Safe Static Discharge, and Algebraic Unification

## 1. Context & Strict Audit Findings

After shipping `baugr` v0.3.0 (`ADR-0019`), we audited every definition, invariant, theorem statement, and public type across `src/` and `lean/` with strict focus on **fixing root causes by construction rather than ad-hoc guards**:

### Four Real Soundness & Edge-Case Flaws Uncovered
1. **Nested Opaque-Wall Piercing via `Interior`**: Under nested superagents `datacenter -> opaque(cluster) -> replica`, `Cond::Interior` / `Obs::Interior` only checked `is_strict_ancestor(datacenter, replica)`, letting an enclosing ancestor bypass `cluster`'s opaque wall! Moreover, unguarded `condDeps`/`obsDeps` could emit phantom `+LeadsTo` edges across opaque walls or from structurally dead references, preventing a clean graph-theoretic vertex-cut theorem and requiring a syntactic side-condition on Law I.
2. **Unsound Static Discharge Surface & Set-vs-Multiset Gap**: In v0.3, `sys.static_upper_bound()` returned a plain `ResolutionView`, allowing callers to accidentally run upward-closed laws (e.g., `QuorumLaw`) on $B_{\max}(\mathcal{S})$ and obtain false-positive proofs. Simultaneously, Lean's `activeBindings_subset_staticMax` proved set inclusion (`∀ x ∈ B₁, x ∈ B₂`), which could not prove `BudgetBy` downward-closed because duplicates break monoidal sums.
3. **Coarse `mayBind` Over-Approximation on Multi-Protocol Derived Systems**: Treating any derived promise as potentially overlapping *every* opposite-polarity promise caused false `UnstratifiableCycle` rejections and bloated light cones whenever an agent participated in multiple derived protocols (e.g., `Request` vs. `Grant` vs. `Ack`).
4. **Mutation & Query Edge Cases**: `Hierarchy::contain` silently overwrote an agent's existing parent instead of rejecting reparenting; `SstGraph::{sources,sinks}` returned `Thing`/`Concept` nodes when querying `LinkKind::LeadsTo` (which only admits `Event`s); `SstGraph::reachable_along` returned the start node even when unregistered; and `lint()` missed `OpaqueWallBlocked` and `UnknownTargetAgent`.

### Four Algebraic Redundancies & Representational Weaknesses
5. **Non-Orthogonal `BodySpec` & Ordered `Vec<Obs<P>>`**: `BodySpec` duplicated polarity × static/derived across 4 variants, and storing `Vec<Obs<P>>` allowed duplicate `Obs` entries (double-counting sums) and order-dependent equality.
6. **Redundant `law/` Surface**: `ValencyLaw` was just `BudgetBy` grouped by `offer_id`; `QuorumLaw` and `UniqueProviderLaw` were special cases of a grouped cardinality interval `[min, max]`; `MaxOne` was `Cap::Bounded(1)` (`u64`); and `Unbounded` was an isolated unit type that could not coexist with bounded capacities (`#1600W` + `#∞`) in a single budget pass.
7. **Unnecessary Allocation & Trait Bounds in `resolve()`**: Every fixed-point iteration cloned the entire `BTreeMap` state (`O(|P|)` clones per step) and required `O: PartialEq, U: PartialEq` even though flat `StateLe` monotonicity guarantees once quenched in a stratum, a promise's body never changes!
8. **Why `Cond::Premise(X)` Was Deliberately Omitted**: Adding exogenous predicates `Cond::Premise(X)` would break Burgess's core ontological discipline ("every conditionable fact is an autonomous agent or explicit promise") by injecting invisible external truths that bypass visibility scope $\sigma$, complete-information auditing, and causal light cones $J^-/J^+$ in $\Phi(\mathcal{S})$.

## 2. Eight By-Construction Rectifications Ratified (`v0.4.0`, `c42600d`)

1. **Unified `Body<Spec<P, O, R>, Spec<P, U, R>>` + `BTreeSet<Obs<P>>`**:
   - Polarity lives **once** (`Body::Offer` / `Body::Use`); payload mode lives **once** (`Spec::Fixed(T)` / `Spec::Derived { obs: BTreeSet<Obs<P>>, rule: R }`), mirrored identically in Lean 4 (`Spec` + `dedupList`).
   - `Promise::derive_offer` / `derive_use` accept `impl IntoIterator<Item = Obs<P>>`, deduplicating canonically at construction time.
2. **Recursive Event-Horizon Law II (`visibleInterior` + Guarded `promiseDeps`)**:
   - `visibleInterior h me sub := isStrictAncestor h me sub && noOpaqueWall h me sub`.
   - `condDeps` and `obsEntryDeps` guard every atom on its exact static ownership, polarity, and `visibleInterior` predicates.
   - Unlocks Lean 4's **Topological Event-Horizon Vertex-Cut Theorem** (`noOpaqueWall_refl`, `opaque_no_direct_causal_crossing`, `opaque_event_horizon_cut`) AND **unconditional** Law I (`autonomy_unaccepted_offer_inert` with zero syntactic side-conditions).
3. **Channel-Sharp `DeriveAlgebra::may_overlap` / Lean `ruleCompat`**:
   - Optional method `fn may_overlap(&self, offer: SpecRef<'_, O, R>, use_: SpecRef<'_, U, R>) -> bool` (defaulting to `true`).
   - `runtimeOverlap` always gates on `mayBind` (which calls `may_overlap`), preserving 100% soundness of Laws I–IV and static upper-bound inclusion.
4. **Compile-Time `StaticUpperBound` + `DownwardClosedLaw` & Lean `List.Sublist`**:
   - `PromiseSystem::static_upper_bound()` returns a distinct `StaticUpperBound` type whose `discharge<L: DownwardClosedLaw>` and `discharge_{valency,budget,disjoint,agreement}` methods reject upward-closed laws at **compile time**.
   - Lean 4 strengthens set inclusion to multiplicity-preserving `List.Sublist` (`activeBindings_sublist_staticMax`, `[propext]`) and proves `budget_downward_closed` (**zero axioms**), unifying `BudgetBy`, `DisjointBy`, and `AgreementBy` under `static_discharge_universal`.
5. **Minimal Orthogonal `law/` Basis + Monoid Top-Completion `Cap<R>` ($R^\top$)**:
   - **4 orthogonal laws**: `BudgetBy`, `DisjointBy`, `AgreementBy` (all `DownwardClosedLaw`), plus `CardinalityBy` (runtime, explicitly storing `bounds: BTreeMap<G, (usize, Option<usize>)>` so `0`-binding groups cleanly trigger `CardinalityError` when `min >= 1`).
   - **1 monoid top-completion**: `Cap<R>` (`Bounded(R) | Unbounded`, proved in Lean 4 `ResourceMonoid (Cap R)`), seamlessly mixing `#1`, `#1600W`, `#∞`, and Cartesian `(CPU, RAM)` ceilings in a single pass.
   - Deleted redundant `ValencyLaw`/`ValencyDeficit`, `QuorumLaw`/`QuorumShortfall`, `UniqueProviderLaw`/`ProviderCardinalityError`, `MaxOne`, `Unbounded`; retained concise shorthands (`check_valency`, `check_quorum`, `check_unique_provider`, `discharge_*`).
6. **By-Construction Structural & Diagnostic Hardening**:
   - `Hierarchy::contain` checks `Cycle` first, is idempotent on identical parent, and rejects silent reparenting with `HierarchyError::AlreadyContained { child, existing_parent, attempted_parent }`.
   - `SstGraph::{sources,sinks}` filter strictly by `LinkKind::allows_node`; `reachable_along` returns an empty set for unregistered nodes.
   - `lint()` adds `OpaqueWallBlocked` and `UnknownTargetAgent`, and checks `AtLeast(k, cs)` null-potency (`k > cs.len()`).
   - `resolve()` drops `O: PartialEq, U: PartialEq` and per-iteration `BTreeMap::clone()`, updating in place via `pending: Vec<(P, Body<O, U>)>` (driving 500-case DRT down from `0.68 s` to `0.20 s` — a `3.4×` speedup!).

## 3. Verification
Full reproducible evidence logged in [`EXP-0020`](../experiments/EXP-0020-baugr-v04-event-horizon-37-theorems-and-drt.md):
- **37/37** audited Lean 4 theorems (`0` warnings, `0 sorryAx`, zero `Mathlib`).
- **500/500** mixed static+derived Rust↔Lean DRT with randomized `may_overlap` channel masks and `T7c` zero-crossing check (`0` divergences in `0.20 s`).
- **7/7** hermetic `nix flake check` gates GREEN (`fmt`, `clippy`, `doc`, `test` 10+1+4, `lean-audit`, `drt`, 16-page `paper`).
