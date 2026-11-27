---
id: ADR-0019
title: Baugr v0.3 — Value-Dependent Conditional Promises (+f(obs) | C), Consistent Self-Assessment, Grouped Budgets, and Universal Static Discharge
type: adr
status: accepted
created: 2026-11-27
updated: 2026-11-27
domain: foundations
tags: [adr, baugr, promise-theory, derived-promises, resource-allocation, static-discharge, lean4, rust]
rfd: null
assumptions: []
supersedes: []
superseded_by: null
summary: Amends ADR-0018 (baugr v0.2 -> v0.3) by rectifying five foundational oversights surfaced during resource-overdraw co-design and a full kernel audit: (1) upgrades State from boolean (P -> Bool) to value-carrying partial maps (P -> Option(Body O U)) realizing Mark Burgess's value-dependent conditional promises (+f(obs) | C and -f(obs) | C, arXiv:1505.01716v1 §4.1) via the exact 4 autonomy-grounded Obs selectors and pure-data DeriveAlgebra (zero overhead R = Infallible default for static systems), enabling arbitrary voluntary resource allocation (priority, leftover, proportional, FCFS, strict reject-all, peer-residual, emergent superagent capacity) with zero kernel schedulers; (2) enforces consistent self-assessment α(me, own) across Assisted, Accepted, Obs, and activeBindings; (3) generalizes single-offer valency to grouped cross-offer budgets (BudgetBy) and proves Universal Static Discharge (static_discharge_universal over B_max) in Lean 4; (4) expands complete-information and null-potency lint() across Cond and Obs; and (5) upgrades the pure Lean 4 formal kernel to 33 audited zero-sorryAx theorems plus 500-case value-derived Rust↔Lean DRT (0 divergences).
---

<!-- abstract:start -->
## Executive Abstract

Amends [`ADR-0018`](ADR-0018-baugr-v02-minimal-formal-promise-theory-and-sst-library.md) (`baugr` v0.2 → **v0.3.0**) to close five mathematical and engineering oversights uncovered when analyzing limited-resource allocation/overdraw from first principles and auditing every line of `src/` and `lean/`:
1. **Value-Dependent Conditional Promises (`+f(obs) | C` / `-f(obs) | C`)**: Upgrades quenching state from `State : P → Bool` to flat value maps `State : P → Option<Body<O, U>>` ordered by `StateLe`, realizing Burgess's functional tenancy law `+f(C, R) | -R` (`arXiv:1505.01716v1` §4.1). Derived promises observe strictly through the same 4 autonomy-grounded selectors (`Obs::{SelfPromise, Assisted, Accepted, Interior}`) and evaluate pure-data rules via `DeriveAlgebra<A, P, R>` (with blanket `R = Infallible` zero-boilerplate impl for static systems). Every `Obs` edge is marked strict in Kosaraju stratification (`rank(dep) < rank(p)`), keeping per-stratum monotonicity exact while enabling provider-side Request→Grant allocation (priority, leftover, proportional, FCFS, strict), peer-to-peer consumer residual demands, and true emergent superagent capacity with **zero** special-cased allocators in L0.
2. **Consistent Self-Assessment `α(me, own)`**: Fixes the v0.2 asymmetry where `SelfPromise` checked `α(me, q)` while `Assisted`, `Accepted`, and `activeBindings` omitted `α(me, own)`.
3. **Grouped Cross-Offer Budgets (`BudgetBy`) & Universal Static Discharge (`static_upper_bound`)**: Unifies single-offer valency with cross-offer shared pools (e.g., an agent's total grants across multiple offers or shared host RAM across services), and proves in Lean 4 (`static_discharge_universal`) that any downward-closed `ScopeLaw` passing on $B_{\max}(\mathcal{S})$ holds universally across **all** observer-local assessments $\alpha$ (closing the blind spot where optimistic $\alpha \equiv \top$ misses failover overdraw).
4. **Complete-Information & Null-Potency Static Diagnostics (`lint()`)**: Extends `check_complete_information()` to every surface dependency across both `Cond` and `Obs` (preserving opaque `Interior` hiding), adds `Obs` structural validation, and flags permanently null-potent `AtLeast(k, cs)` thresholds (`k > cs.len()`) via `ConditionWarning::UnsatisfiableMinCount`.
5. **Upgraded Formal Pillar (`F0`)**: All **33/33** audited Lean 4 theorems (`0 sorryAx`, zero `Mathlib`, `0` warnings) now hold over full value-derived `Option(Body O U)` states—including strengthened Laws I–IV and 4 new static-discharge theorems—locked to Rust by a **500-case value-derived Rust↔Lean DRT** (`0` divergences).
<!-- abstract:end -->

# ADR-0019: `baugr` v0.3 — Value-Dependent Conditional Promises, Consistent Self-Assessment, Grouped Budgets, and Universal Static Discharge

## 1. Context & Problem Statement

During review of `baugr` v0.2's handling of finite resources and overdraw (e.g., a 1500 W microgrid battery serving a 1000 W hospital and an 800 W clinic):
- In `v0.2`, `ValencyLaw` could only **post-hoc detect** overdraw on a resolved snapshot; it could not model autonomous agents **resolving** resource contention cleanly (priority grants, leftover shares, proportional splits, FCFS, strict reject-all, residual secondary requests, or dynamic emergent capacity of healthy sub-cells).
- A naive single-offer `BodyAlgebra::allocate(offer, candidates)` hook was explored and **rejected**: it baked an asymmetric 1-to-$N$ special case into L0 that still could not express cross-offer agent pools, consumer-side splitting, or emergent superagent wattage.
- Returning to Promise Theory first principles (`arXiv:1505.01716v1` §4.1 `+f(C, R) | -R`) revealed the true missing primitive: **boolean-only quenching (`State : P → Bool`) had discarded value dependence**, forcing every promise body to be a static constant!
- A subsequent line-by-line audit of `src/` and `lean/` surfaced four additional subtle oversights in `v0.2`.

## 2. Five Rectifications Ratified

### 2.1 Value-Dependent Conditional Promises (`+f(obs) | C` / `-f(obs) | C`)
- **State lattice**: Replace `State : P → Bool` with `State : P → Option (Body O U)` under the flat information order:
  $$S_1 \le S_2 \iff \forall p, b,\; S_1(p) = \text{some}(b) \implies S_2(p) = \text{some}(b).$$
- **Autonomy-grounded observations (`Obs<P>`)**: Exactly four observation selectors mirroring `Cond<P>`:
  - `Obs::SelfPromise(q)` — promiser's own active & locally-kept promise body.
  - `Obs::Assisted(u)` — offers bound to promiser's own active & locally-kept `Use` promise `u`, including runtime `Overlap`.
  - `Obs::Accepted(o)` — uses accepting promiser's own active & locally-kept `Offer` promise `o` visible in scope, including runtime `Overlap`.
  - `Obs::Interior(q)` — strict sub-agent's active & locally-kept promise body inside a superagent.
- **Pure-data `DeriveAlgebra<A, P, R>` (zero `Box<dyn Fn>`, `#![no_std]` + `alloc`)**:
  - `Promise<A, P, O, U, R = Infallible>` and `PromiseSystem<A, P, D, R = Infallible>` default `R = Infallible`, with a blanket `impl<A, P, D: BodyAlgebra> DeriveAlgebra<A, P, Infallible> for D {}` so static systems incur zero boilerplate and zero breaking syntax friction.
  - Derived promises carry `BodySpec::DerivedOffer { obs, rule }` / `BodySpec::DerivedUse { obs, rule }` with `Clone + Debug + Eq` pure-data rules.
- **Unified stratification (`promiseDeps = condDeps ∪ obsDeps`)**:
  - Because arbitrary value derivation `f(obs)` can be non-monotonic (e.g., leftover `cap - hosp_watts`), every `Obs` edge is marked **strict** (`rank(dep) < rank(p)`), unified with odd-parity negated `Cond` edges into `EvalError::UnstratifiableCycle`.
  - Within each stratum $s$, every `Obs` input lies strictly below $s$ and is frozen; hence `evalRule` is constant throughout stratum $s$ and `stratumStep` remains strictly monotone under `StateLe`, converging in $\le |P| + 1$ steps.
  - Every `Obs` edge also projects to a `+LeadsTo` causal edge in $\Phi(\mathcal{S}) \in \gamma(3,4)$, preserving **Law III (Reverse Light-Cone Containment)** and **Law IV (Stratification Independence)** verbatim over full `Option (Body O U)` states.
- **Liar-paradox boundary**: An offer cannot condition its own body on its own active bindings (cyclic `Obs` is rejected as `UnstratifiableCycle`); instead, Request→Grant separates cleanly into strata (`Requests` Stratum 0 → `Computed Grants` Stratum 1 → `Consumer Uses` Stratum 0/2 → `Local Failover / Residual Requests` Stratum 2/3).

### 2.2 Consistent Self-Assessment `α(me, own)`
- In `v0.2`, `SelfPromise(q)` verified `α(me, q) = true`, whereas `Assisted(u, k)`, `Accepted(o, k)`, and `activeBindings` checked only the partner's assessment and forgot `α(me, own)`.
- In `v0.3`, `α(me, own)` is checked uniformly across `Self`, `Assisted`, `Accepted`, `buildLocalObs`, and `activeBindings` in both Lean 4 and Rust: if an agent assesses its own sensor or receiver promise as broken, it cannot claim assistance or acceptance through it.

### 2.3 Grouped Cross-Offer Budgets (`BudgetBy`) & Universal Static Discharge (`static_upper_bound`)
- **Grouped budgets**: Adds `BudgetBy` / `BudgetDeficit` and `ResolutionView::check_budget` alongside `DisjointBy` and `AgreementBy`, mapping each active binding to `Option<(Group, Demand)>` and enforcing cumulative demand $\le \text{capacity}(g)$ per group across arbitrary sets of offers (e.g., total wattage granted by `bank` across `grant_hosp` + `grant_clinic`, or shared host RAM across multiple service offers).
- **Universal static discharge**: Checking a safety law under `resolve_optimistic()` ($\alpha \equiv \top$) is unsound under failover negations (a backup battery draws 0 W while mains is healthy and only overdraws during a blackout). `PromiseSystem::static_upper_bound()` constructs $B_{\max}(\mathcal{S})$ (all statically compatible fixed-body offer–use pairs ignoring conditions and $\alpha$). Lean 4 proves `activeBindings_subset_staticMax`, `static_discharge_universal`, `disjoint_downward_closed`, and `agreement_downward_closed`: any downward-closed `ScopeLaw` passing on $B_{\max}(\mathcal{S})$ holds universally for **all** $\alpha$.

### 2.4 Expanded Complete-Information & Null-Potency `lint()` + SSOT `Resolved`
- `check_complete_information()` now inspects **all** surface dependencies (`SelfPromise`, `Assisted`, `Accepted`) across both `Cond` and `Obs` (preserving opaque `Interior` encapsulation rather than demanding external visibility of hidden sub-agents).
- `lint()` validates `Obs` references (dangling IDs, wrong promiser, polarity mismatch, non-interior target) and flags permanently null-potent thresholds `AtLeast(k, cs)` with `k > cs.len()` via `ConditionWarning::UnsatisfiableMinCount`.
- `Resolved` stores `bodies: BTreeMap<P, Body<O, U>>` as a single source of truth (eliminating duplicate boolean `quenched` storage), exposing `is_quenched`, `body`, `offer`, `use_body`, `quenched_count`, and `quenched_ids`.

### 2.5 Intentionally Deferred Boundaries (Scope Discipline)
Three ideas were evaluated and explicitly kept **outside** `baugr` L0 to preserve maximal Ousterhout depth and minimal type parameters:
1. **Exogenous `Cond::Premise(X)`**: Adding an extra external premise type parameter bloats `PromiseSystem`; external world facts are already cleanly expressed as observer-assessed promises or zero-dependency offers.
2. **Multi-step temporal queuing / two-sided iterative matching (Gale–Shapley)**: Multi-round convergence over time belongs in temporal layers (Quint/TLA+) invoking `baugr` per step.
3. **Unstratified negative/derivation cycles**: Remain explicitly rejected (`UnstratifiableCycle`) so every accepted system has a unique canonical model (Law IV).

## 3. Formal & Empirical Verification
Full evidence logged in [`EXP-0019`](../experiments/EXP-0019-baugr-v03-value-derived-lean4-and-drt.md):
- **33/33** audited Lean 4 theorems (`0` warnings, `0 sorryAx`, zero `Mathlib`).
- **500/500** randomized mixed static+derived Rust↔Lean DRT cases (`0` divergences across resolved bodies, active bindings, overlap values, and projected $\gamma(3,4)$ edges).
- **7/7** hermetic `nix flake check` gates green (`fmt`, `clippy`, `doc`, `test`, `lean-audit`, `drt`, `paper`).
