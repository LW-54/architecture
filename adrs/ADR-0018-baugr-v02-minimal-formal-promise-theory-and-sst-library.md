---
id: ADR-0018
title: Baugr v0.2 — Minimal Formally Verified Promise Theory & Semantic Spacetime γ(3,4) Library
type: adr
status: accepted
created: 2026-11-26
updated: 2026-11-26
domain: foundations
tags: [adr, baugr, promise-theory, semantic-spacetime, gamma-3-4, lean4, rust, no-std, formal-methods]
rfd: null
assumptions: []
supersedes: []
superseded_by: null
summary: Ratifies the ground-up redesign of L0 Baugr (amending the baugr scope of ADR-0017 and replacing the closed 4-discipline binding enum of ADR-0003): strips CLI, baugr-doc, ERG-L2 sugar, TOML/FS loaders, AttrExpr, and Authority/Cedar out of baugr, leaving a standalone #![no_std]+alloc zero-runtime-dependency Rust + Lean 4 library derived directly from 7 Bergstra & Burgess primary papers (2 polarities Offer/Use, mutual-information overlap b1 ∩ b2, exact conditional quenching + stratified negation, observer-local boolean α_a(π), opaque/transparent superagents, generalized ResourceMonoid valency + open ScopeLaw, and strict γ(3,4) (Event, Thing, Concept) Semantic Spacetime).
---

<!-- abstract:start -->
## Executive Abstract

Ratifies the ground-up mathematical redesign of **L0 `baugr` (`v0.2.0`)** (amending the `baugr` scope of `ADR-0017` and generalizing the closed 4-discipline binding enum of `ADR-0003`), grounded in [`RES-0026`](../research/RES-0026-baugr-ground-up-library-architecture.md), [`RES-0027`](../research/RES-0027-baugr-primary-paper-mathematical-derivation.md), [`EXP-0017`](../experiments/EXP-0017-baugr-minimal-library-and-conditional-quenching.md), and [`EXP-0018`](../experiments/EXP-0018-baugr-v2-paper-faithful-lean4-and-rust-prototype.md):
1. **Strict Minimal Library Boundary**: `baugr` is a single standalone **`#![no_std]` + `alloc`**, `#![forbid(unsafe_code)]`, **zero-runtime-dependency** Rust + Lean 4 library for formally verified **Promise Theory** and **Semantic Spacetime $\gamma(3,4)$**. **Permanently OUT of `baugr`**: CLI (`baugr-cli`), doc generator (`baugr-doc`), syntactic sugar (`ERG-L2` / `schema.rs`), TOML/filesystem conventions (`fleet.rs`), custom predicate DSL (`AttrExpr`), and Authority/Cedar/Biscuit.
2. **Primary-Paper Mathematical Core (3 Ratified Choices)**:
   - **A1 (2 Polarities Only)**: `Body<O, U> { Offer(O), Use(U) }` paired via native `BodyAlgebra::overlap(&O, &U) -> Option<M>` ($b_1 \cap b_2$); impositions are modeled via `Offer` + voluntary conditional compliance (`1401.3381v1` §1.5).
   - **A2 (Strict $\gamma(3,4)$ Rules 1–2)**: Typed `(Event, Thing, Concept)` $\times$ `(Near, ±LeadsTo, ±Contains, ±Expresses)` where `+Expresses` strictly targets `Concept`, yielding exact antisymmetry and transitive closure across all 4 positive axes (`2506.07756v2` Rules 1–2 & L1234–1245).
   - **A3 (Exact Boolean Local $\alpha_a(\pi)$)**: Lean-verified core uses observer-indexed boolean assessments $\alpha_a(\pi)$, keeping Knaster-Tarski `lfp` and Kosaraju SCC stratified negation sharp, with optional 3-valued or quantitative layers cleanly composable on top.
3. **Formal Verification (Cedar VGD)**: Lean 4 core (zero `Mathlib`, `0 sorryAx`) proves all 8 mathematical theorem families (T1–T8: Knaster-Tarski quenching, cycle rejection, stratification agreement, Autonomy non-coercion, strict $\gamma(3,4)$ closure & $\Phi$ well-formedness, SST reverse light cone perturbation containment, opaque superagent non-piercing & interior isolation, and `ResourceMonoid` valency withdrawal safety), mechanically locked to the Rust crate via a dev/CI-only Rust↔Lean DRT harness (`0` divergences).
<!-- abstract:end -->

# ADR-0018: `baugr` v0.2 — Minimal Formally Verified Promise Theory & Semantic Spacetime $\gamma(3,4)$ Library

## 1. Context & Problem Statement

During bottom-up design review of the `v0.1.0` walking skeleton, an audit of `LW-54/baugr` revealed ~3,400 LOC of non-core responsibilities leaking into L0 (`baugr-cli`, `baugr-doc`, `ERG-L2` TOML sugar, `fleet.rs` filesystem loader, Cedar/Biscuit authority, custom `AttrExpr` string-key DSL) alongside critical omissions in the mathematical kernel itself:
1. No true mathematical conditional promises (`+b | c`) or quenching fixed point.
2. Closed 4-variant `BindingDiscipline` enum (`Exclusive`, `Broadcast`, `Partitioned`, `Budgeted`) instead of general composable binding laws.
3. Missing $\gamma(3,4)$ node meta-types (`Event`, `Thing`, `Concept`) and violated *"only events can lead to events"* (`2506.07756v2` Appendix A).
4. Missing observer-local assessments $\alpha_a(\pi)$ and mutual-information overlap $b_1 \cap b_2$.

## 2. Decision Outcome

### 2.1 Strict Repository & Crate Surface
`LW-54/baugr` is redesigned as a **single flat Rust crate** (`src/` + `tests/`) paired with top-level **`lean/`**:
- **Zero binaries shipped**, **zero runtime crate dependencies** (`[dependencies]` empty), **`#![no_std]` + `extern crate alloc`**, **`#![forbid(unsafe_code)]`**, strict `clippy::pedantic = "deny"` + `unwrap_used`/`expect_used`/`indexing_slicing`/`arithmetic_side_effects`/`as_conversions` = `"deny"`.
- **4 orthogonal library modules**:
  1. `baugr::promise` — `Body<O, U>`, `BodyAlgebra` (`overlap` $b_1 \cap b_2$), `AgentSet<A>`, `Cond<P>` (`SelfPromise`, `Assisted`, `Accepted`, `Interior`, monotone `AtLeast`, stratified `Not`), `Promise`, `PromiseSystem`, Kosaraju SCC stratification (`stratify`), observer-local `resolve`, and `check_complete_information` (`1505.01716v1` Def. L475).
  2. `baugr::spacetime` — `NodeKind` (`Event`, `Thing`, `Concept`), `LinkKind` (`Near`, `LeadsTo`/`Follows`, `Contains`/`ContainedBy`, `Expresses`/`ExpressedBy`), strict $\gamma(3,4)$ transition enforcement, `SstGraph<N>`, forward/reverse light cones, sources/sinks/appointed hubs, quotient `coarse_grain` $\mathbf{G}$, and per-axis sparse adjacency iterators (`2506.07756v2` §§3–5).
  3. `baugr::projection` — Canonical functor $\Phi : \text{PromiseSystem} \to \gamma(3,4)$ (`Agent ↦ Thing`, `Promise ↦ Event`, `Intent ↦ Concept`) + `CoarseGrainingDirectory` $\pi_{\text{directory}}$ (`1505.01716v1` L1736).
  4. `baugr::law` — `ResourceMonoid` (Ordered Commutative Monoid + Cartesian products), `ResolutionView<'a, A, P, D>`, open `ScopeLaw<A, P, D>` with typed errors `E`, and standard verified laws (`ValencyLaw`, `QuorumLaw`, `UniqueProviderLaw`, `DisjointInScope`, `AgreementInScope`).

### 2.2 Ratified Mathematical Choices (User-Confirmed)
- **A1 (2 Polarities Only)**: `Body<O, U> { Offer(O), Use(U) }`; impositions are expressed cleanly via `Offer` + voluntary conditional compliance (`1401.3381v1` §1.5), preserving maximal Ousterhout depth.
- **A2 (Strict $\gamma(3,4)$ Rules 1–2)**: `+Expresses` strictly targets `Concept`, yielding exact antisymmetry ($\mathrm{allowed}(u, r, v) \iff \mathrm{allowed}(v, r^{-1}, u)$), transitive closure of all 4 positive axes, and algebraic closure of Couch/Burgess inference (`Contains; Expresses ⊆ Expresses`, `Near; Expresses ⊆ Expresses`).
- **A3 (Exact Boolean Local $\alpha_a(\pi)$)**: Lean-verified core uses observer-local boolean $\alpha : A \times P \to \text{Bool}$, keeping Knaster-Tarski `lfp` and stratified negation crisp; 3-valued or quantitative assessment layers compose externally on top.

### 2.3 Formal Verification Pillar (`F0` — Cedar VGD)
- `lean/Baugr/`: Pure Lean 4.35 (zero `Mathlib`, `0` warnings, `0 sorryAx`) split cleanly into `Spacetime.lean`, `Promise.lean`, `Projection.lean`, `Law.lean`, `Theorems.lean`, `Audit.lean`, and `Oracle/Main.lean`.
- Mechanically proves all 8 theorem families (T1–T8, verified in `EXP-0018`) and locks the Lean executable specification to the Rust crate via dev/CI-only randomized differential testing (`tests/drt.rs`, `>= 500` random systems, `0` divergences).

## 3. Consequences for Downstream Layers
- `verft` (L1) and higher layers will subsequently be revisited bottom-up after `baugr` v0.2 passes all hermetic checks — Authority/Cedar, manifest loading, and realization tooling belong cleanly above `baugr`, consuming `baugr` as a pure formally verified mathematical dependency.
