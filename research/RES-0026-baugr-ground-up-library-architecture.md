---
id: RES-0026
title: Ground-Up Architecture of Baugr as a Minimal Formally Verified Promise Theory & Semantic Spacetime Rust + Lean 4 Library
type: research
status: active
created: 2026-11-26
updated: 2026-11-26
domain: foundations
tags: [research, baugr, promise-theory, semantic-spacetime, conditional-promises, lean4, rust, algebra, operads]
summary: First-principles literature review and Zwicky design-space analysis rethinking Baugr from the ground up as a minimal, zero-CLI, zero-sugar, domain-agnostic Rust + Lean 4 library for Promise Theory (with true Bergstra-Burgess conditional quenching and pluggable algebraic binding laws) and Semantic Spacetime γ(3,4).
---

<!-- abstract:start -->
## Executive Abstract

First-principles literature review and morphological design-space analysis rethinking [`baugr`](../../baugr/) from the ground up as a **minimal, standalone, formally verified Rust + Lean 4 library** for **Promise Theory** (Burgess & Bergstra) and **Semantic Spacetime $\gamma(3,4)$** (Burgess & Couch, `arXiv:2506.07756`). Removes all non-core layers discovered in our v0.1.0 skeleton audit (`baugr-cli`, `baugr-doc`, `ERG-L2` `schema.rs`, `fleet.rs`, Cedar/Biscuit `Authority`, custom `AttrExpr` AST, and dead fields `stratum`/`priority`/`interiorHash`/`SoftContract`). Synthesizes four deep mathematical upgrades: (1) **pluggable `ScopeLaw` / `BoundaryLaw` + `ResourceMonoid` algebra** replacing the closed 4-cardinality enum; (2) **zero-closure native matching** (`Offer<K, O>`, `Use<K, U>`, `accepts(&U, &O) -> bool`) eliminating `AttrExpr` and `Box<dyn Fn>` simultaneously; (3) **true Bergstra–Burgess Conditional Promises (`+b | C`)** with Law 4 Assisted Quenching, Knaster–Tarski `lfp` + Apt–Blair–Walker Stratified Negation (`Unless`), live Assessment ($\alpha$) simulation, and a **machine-checked Lean 4 unification theorem** proving assessment failures stay strictly inside the SST reverse light cone (`EXP-0017`); and (4) **Cedar VGD (Lean 4 Proofs + Internal Test-Only DRT Oracle)** over Aeneas for a heavily generic Rust crate.
<!-- abstract:end -->

# RES-0026 — Ground-Up Architecture of `baugr` as a Minimal Verified Promise Theory & SST Library

## 1. Primary Literature Synthesis

### 1.1 Bergstra & Burgess Promise Theory (2005–2025)
1. **Autonomy Axiom**: Agents are strictly autonomous; an agent can only issue promises about its *own* behavior ($a_1 \xrightarrow{\pm b} a_2$). Impositions (commanding another agent) are structurally unrepresentable when promises belong exclusively to their declaring agent.
2. **Polarity Symmetry**: Every cooperation requires two voluntary intents — an **Offer** ($+b$) and a matching **Use / Acceptance** ($-b$). Neither unilaterally forces binding.
3. **Conditional Promises ($+b \mid C$) & Law 4 (Assisted Quenching)**:
   - A conditional promise $+b \mid c$ is **unquenched** (inactive) unless its condition $c$ holds.
   - **Bergstra–Burgess Law 4**: An agent $A$ issuing $+b \mid c$ cannot passively assume $c$ from thin air; $A$ must explicitly declare a matching voluntary acceptance $-c$ (or self-promise $+c$) so every dependency is autonomous and visible.
   - **Operational Semantics**: Under an observational **Assessment** $\alpha$ (mapping promises to kept/broken verdicts, or a valuation lattice $V$), positive conditional quenching is a **monotone operator** $T_\alpha$ whose unique **Least Fixed Point** ($\text{lfp}(T_\alpha)$, Knaster–Tarski) activates every causally grounded chain while **automatically rejecting circular self-justification** ($A: +x \mid y,\; B: +y \mid x \implies \text{lfp} = \emptyset$).
   - **Fallback / Degradation via Stratified Negation**: Conditional fallback promises ($+b_{\text{fallback}} \mid \neg c$, e.g. battery backup when grid fails) admit a **unique canonical Perfect Model** (Apt, Blair & Walker 1988) iff the dependency graph contains **no cycle through negation** (checked automatically; no manual `stratum` integers!).
4. **Dressed Superagents, Irreducible Promises & Non-Piercing Boundaries ($\Sigma$)**:
   - A superagent encapsulates interior agents behind an explicit exterior surface $\Pi_{\text{ext}}$; external observers see strictly $\Pi_{\text{ext}}$ (coarse-graining / renormalization).
   - Exterior offers may be **reducible** (backed by an interior offer) or **irreducible** (emergent collective capability conditional on interior cooperation, e.g. a quorum cluster).

### 1.2 Burgess & Couch Semantic Spacetime $\gamma(3,4)$ (`arXiv:2506.07756`)
- Compresses all graph relations onto **4 orthogonal spacetime link meta-types** (with inverses):
  1. `Contains` $\leftrightarrow$ `ContainedBy` (spacelike containment / superagent hierarchy $\Sigma$)
  2. `Follows` $\leftrightarrow$ `Precedes` (timelike causal precedence — induced by promise binding & conditional quenching)
  3. `Expresses` $\leftrightarrow$ `ExpressedBy` (local scalar attributes, promises, assessments)
  4. `Near` $\leftrightarrow$ `Near` (symmetric non-causal proximity / similarity)
- **4×4 Weak-Transitivity Composition Algebra**: `Contains ∘ Contains = Contains`, `Contains ∘ Expresses = Expresses`, `Follows ∘ Follows = Follows`, `Near ∘ Near = Near`; associative across all 64 triples; `Near` never forges causality or containment; `Expresses` is an absorbing endpoint.
- **Causal Light Cones & Absorbing States**: Forward/reverse traversal strictly along `Follows` computes exact causal blast radius; nodes with zero outgoing `Follows` are absorbing boundaries.

### 1.3 Compositional Algebra for Generic Binding Disciplines
- Drawing from **Spivak's Operadic Wiring Diagrams**, **Fong's Decorated Cospans**, and **Iris Resource Algebras (CMRAs)**:
  - The 4 v0.1.0 binding modes (`Exclusive`, `Broadcast`, `Partitioned`, `Budgeted`) are **NOT exhaustive** — real systems also need `Quorum(k)` (distinct promisers), `Agreement` (Burgess's coordination promise $C(b)$), `PairwiseDisjoint` (unique TCP ports, non-overlapping IP CIDRs, disjoint mount paths), `BoundedCardinality [lo, hi]`, and multi-dimensional vector budgets (Ordered Commutative Monoids `(cpu, ram, disk)`).
  - All of these factor cleanly into **pluggable `ScopeLaw` (and `BoundaryLaw`) predicates/combinators** over the quenched `(Offers, Uses)` multiset, plus a generic **`ResourceMonoid`** trait for arbitrary conservation laws!

### 1.4 Lean 4 + Rust Verification Paradigm Comparison (2025–2026)
- **Aeneas (Charon → OCaml → Lean 4)**: Direct Rust MIR translation eliminates the spec-to-code gap (used on SymCrypt, Plonky3), **but** imposes heavy friction on heavily generic/trait-polymorphic Rust crates (monomorphization per concrete instantiation, trait dictionary bloat, frequent `rustc`/Charon/OCaml toolchain drift, complex Nix packaging).
- **Cedar VGD (Lean 4 Spec & Proofs + Idiomatic Rust Library + Internal Test-Only DRT Oracle)**: Keeps the Rust crate 100% idiomatic, generic, zero-dependency, and `no_std`-friendly while Lean 4 proves universal ($\forall$) theorems (`0 sorryAx`) and a test-only DRT oracle fuzzes thousands of concrete instances across Rust ↔ Lean on every `cargo test` / `nix flake check`.
- **Verdict**: **Cedar VGD** is decisively superior for a generic, standalone Rust crate (`baugr`), while keeping `baugr`'s Lean 4 library clean and directly usable in Lean 4 too!

---

## 2. Morphological Design Space (Zwicky GMA) for `baugr` v0.2

| Dimension | Option A | Option B | Option C |
| :--- | :--- | :--- | :--- |
| **D1. Scope & Boundary** | Core + CLI + Sugar + Docs (v0.1.0 — rejected) | **Pure Library: Promise Theory + SST $\gamma(3,4)$ only (0 CLI, 0 sugar, 0 docs, 0 Authority)** *(Selected)* | Two separate repos (`baugr-pt` + `baugr-sst`) |
| **D2. Matching / Predicates** | Custom `AttrExpr` AST (v0.1.0 — rejected) | Boxed closures `Box<dyn Fn(&O) -> bool>` on `Use` (no `Clone`/`Eq`, forces `alloc`) | **Typed `(Offer<K, O>, Use<K, U>)` + native `accepts(&U, &O) -> bool` trait/fn** *(Pareto Winner!)* |
| **D3. Binding Disciplines** | Closed 4-variant `Cardinality` enum | Typed `Discipline` trait + tuple `Product<D1, D2>` | **Unified Burgess Scope + Pluggable `ScopeLaw` / `BoundaryLaw` + `ResourceMonoid` + verified stdlib laws** *(Pareto Winner!)* |
| **D4. Conditional Promises** | 3-string `SoftContract` (v0.1.0 — rejected) | Positive-only `Require` (`lfp`) | **Law 4 Assisted Quenching + Stratified `Require` / `Unless` (`Perfect Model` w/ automatic stratification & cycle rejection)** *(Pareto Winner!)* |
| **D5. Assessments ($\alpha$)** | Static ideal-world only ($\alpha \equiv \text{true}$) | **Parametric `Assessment` function (`Kept`/`Broken`, extensible to Kleene 3-valued / valuation)** *(Pareto Winner!)* | Full probabilistic Bayesian trust engine inside core |
| **D6. Lean 4 Integration** | Aeneas MIR extraction | Lean proofs only (no Rust equivalence check) | **Cedar VGD: Lean 4 Theory + Proofs (`0 sorryAx`) + Internal Test-Only DRT Oracle** *(Pareto Winner!)* |

---

## 3. Why `(Offer<K, O>, Use<K, U>, accepts(&U, &O) -> bool)` Wins Cleanly Over Closures & `AttrExpr`

1. **Zero custom boolean DSL**: Callers write ordinary native Rust `match` / `&&` / `||` / `!` expressions over their own strongly-typed domain structs/enums (`O`, `U`).
2. **Zero `Box<dyn Fn>`**: `Agent`, `Offer`, `Use`, `Scope` remain 100% `Clone`, `Debug`, `PartialEq`, `Eq`, `no_std`-compatible, and optionally `Serialize`/`Deserialize` (behind a feature flag).
3. **Typed Use-side payloads (`U`)**: Budget demands (`PowerLoad { kw: 150 }`), routing zones, and quorum requirements live directly in `U` instead of string-ID hacks.
4. **Strictly subsumes closures**: A caller who wants runtime closure predicates can still set `type Use = Box<dyn Fn(&O) -> bool>` and `accepts(u, o) = u(o)`.
5. **1:1 Lean 4 correspondence**: Every Lean 4 theorem quantifies directly over arbitrary `K O U : Type` and `accepts : U → O → Bool` — proving stronger universal theorems than any string-tag AST!
