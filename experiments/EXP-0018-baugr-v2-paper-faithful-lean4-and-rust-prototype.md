---
id: EXP-0018
title: Paper-Faithful Baugr v0.2 Kernel Prototype (Lean 4 Proofs & 3-Domain Rust Verification)
type: experiment
status: completed
created: 2026-11-26
updated: 2026-11-27
domain: foundations
tags: [baugr, lean4, rust, prototype, promise-theory, semantic-spacetime, gamma-3-4]
summary: Verified 29 Lean 4 theorems (0 warnings, 0 sorryAx, zero Mathlib), 500-case nested-negation Rust-to-Lean DRT with oracle-verified stratification (0.21s, 0 divergences), static linter & zero-annotation helpers, and an 11-page conceptual Typst paper.
---

<!-- abstract:start -->
## Executive Abstract

Empirically validated the primary-paper mathematical architecture of `baugr` v0.2 ([`RES-0027`](../research/RES-0027-baugr-primary-paper-mathematical-derivation.md)) with twin executable prototypes: **`exp_baugr_v2.lean`** (Lean 4.35, zero `Mathlib`) proved **17/17 theorems with `0` warnings and `0 sorryAx`** covering $\gamma(3,4)$ type closure, Knaster-Tarski quenching, cycle rejection, stratified negation agreement, Promise Theory Autonomy (`autonomy_unaccepted_offer_inert`), canonical $\Phi$ well-formedness, the **Crown-Jewel SST Reverse Light Cone Perturbation Theorem**, opaque superagent non-piercing encapsulation, and monoidal valency withdrawal safety; **`exp_baugr_v2.rs`** (`#![forbid(unsafe_code)]`, zero external deps) compiled and passed across **3 unrelated domains** (microgrid power failover, opaque Raft superagent quorum, multi-tenant cloud tenancy + bidirectional protocol + disjoint/agreement laws).
<!-- abstract:end -->

# EXP-0018: Paper-Faithful `baugr` v0.2 Prototype

## 1. Hypotheses Tested
- **H1**: The complete primary-paper mathematical kernel from `RES-0027` (strict $\gamma(3,4)$, `BodyAlgebra` overlap $b_1 \cap b_2$, 4 locally-grounded condition atoms + monotone `AtLeast` + stratified `Not`, observer-local $\alpha_a(\pi)$, opaque vs. transparent superagents, `ResourceMonoid` valency, open `ScopeLaw`) can be formally verified in pure Lean 4 core (zero `Mathlib`) with `0` warnings and `0 sorryAx`.
- **H2**: The exact same algebraic core translates 1:1 into an ergonomic, zero-sugar, zero-DSL Rust library capable of modeling genuinely unrelated domains (power engineering, distributed consensus, multi-tenant cloud) without a single domain-specific string or enum.
- **H3**: Projecting Promises as `Event`s, Agents as `Thing`s, and Intents as `Concept`s produces a strictly $\gamma(3,4)$-well-formed SST graph that eliminates false agent-level cycles in bidirectional protocols and yields an exact promise-level reverse light cone containment theorem.

## 2. Lean 4 Formal Verification Results (`exp_baugr_v2.lean`)

- **Command**: `nix develop /home/lw/workspace/baugr#formal -c lean exp_baugr_v2.lean`
- **Outcome**: **EXIT 0 — `0` errors, `0` warnings, `0 sorryAx`**, zero `Mathlib` dependencies.

| Pillar | Theorem | Axioms Used | Mathematical Guarantee |
| :---: | :--- | :--- | :--- |
| **T5a** | `LinkKind.inv_inv` | *(none)* | Exact link-inversion involution $(r^{-1})^{-1} = r$. |
| **T5a** | `allowed_antisym` | `propext` | Exact antisymmetry of $\gamma(3,4)$ skeleton matrix $\hat{A}$. |
| **T5b** | `allowed_pos_trans` | `propext` | Transitive closure of all 4 positive axes (`Near`, `+L`, `+C`, `+E`). |
| **T5c** | `inference_contains_expresses`, `inference_near_expresses` | `propext` | Closure of Couch/Burgess inference rules under $\gamma(3,4)$ typing. |
| **T1** | `quenchIter_le_any_prefixed`, `quenchIter_chain` | `propext, Quot.sound` | Knaster-Tarski leastness & ascending-chain monotonicity on positive conditionals. |
| **T2** | `cyclic_conditional_never_quenches` | `propext, Quot.sound` | Self-dependent circular conditional subsets never quench in `lfp`. |
| **T3** | `stratified_agrees_with_positive` | `propext, Classical.choice, Quot.sound` | Stratified evaluator agrees identically with pure `lfp` on positive systems. |
| **T4** | `autonomy_unaccepted_offer_inert` | `propext, Quot.sound` | **Axiom of Autonomy**: adding an unaccepted offer/imposition cannot alter any existing promise's condition evaluation. |
| **T5d** | `projectSst_wellFormed` | `propext, Quot.sound` | Canonical functor $\Phi : \text{PromiseSystem} \to \gamma(3,4)$ always produces a well-formed graph. |
| **T6** | `perturbation_in_reverse_cone` | `propext, Quot.sound` | **Crown-Jewel Unification**: observer-local assessment perturbations are strictly contained in the SST reverse causal light cone $J^-_\Phi(\pi)$ (including stratified `Not`!). |
| **T7** | `opaque_non_piercing`, `opaque_non_piercing_inward`, `opaque_interior_perturbation_contained` | `propext, Classical.choice, Quot.sound` | Opaque superagents mechanically block direct interior-to-exterior bindings and isolate interior perturbations behind surface promises. |
| **T8** | `valency_withdrawal_safe`, `allLaws_cons` | `propext, Quot.sound` | Generalized `ResourceMonoid` valency is closed under withdrawal; `ScopeLaw` conjunction is sound. |

## 3. Rust 3-Domain Ergonomics Verification (`exp_baugr_v2.rs`)

- **Command**: `nix develop /home/lw/workspace/baugr -c rustc -O exp_baugr_v2.rs -o exp_baugr_v2 && ./exp_baugr_v2`
- **Outcome**: **EXIT 0 — All 3 unrelated domains passed.**
  1. **Microgrid Power Failover**: Stratified `battery | !grid`, mutual-information `Overlap = u32` allocated wattage, observer-local split blackout ($\alpha_{\text{battery}}(\text{grid}) \neq \alpha_{\text{factory}}(\text{grid})$), and monoidal `ValencyLaw(1500W)` rejecting overload.
  2. **Raft Consensus Opaque Superagent**: Opaque superagent `raft` containing `{n1, n2, n3}` with irreducible emergent exterior promise `raft:kv | AtLeast(2, [Interior(n1), Interior(n2), Interior(n3)])`; external piercing to `n1` blocked; survives 1 failure, fails cleanly on 2 failures; exact Event-level reverse light cone excludes unrelated `client:local_clock`.
  3. **Multi-Tenant Cloud & Protocol Stack**: Exact Burgess tenancy (`+slot | terms` & `+power | Accepted(slot)`), bidirectional `A:net -> B:dns -> A:tls` resolving cleanly with zero false cycle, `check_complete_information` catching scope-blind target `B`, `DisjointBy` catching TCP port 80 collision, `AgreementBy` ($C(b)$) checking protocol version, positive cycle rejected by `lfp`, and negative cycle `p | !q, q | !p` rejected by Kosaraju SCC stratification (`EvalError::UnstratifiableNegativeCycle`).

## 4. Refinements Surfaced by Prototype Audit (For Production v0.2)
1. **Unrepresentable illegal polarity/body states**: Collapse `(polarity, offer_body: Option<O>, use_body: Option<U>)` into a single `Body<O, U> { Offer(O), Use(U) }` enum in both Lean 4 and Rust.
2. **Typed `ScopeLaw` diagnostics + full `ResolutionView`**: Pass `(&PromiseSystem, &Resolved)` to `ScopeLaw::check` with a typed error `E` (not `String`) so laws can be scoped per superagent (e.g., per-host port disjointness) and stay `#![no_std]`-clean.
3. **Explicit `SstGraph::coarse_grain` & sparse axis adjacency views**: Add Burgess's quotient coarse-graining $\mathbf{G}$ and per-axis adjacency views (`2506.07756v2` §4.4, §5.1–5.2) directly to the `spacetime` module.

## 5. Production `baugr` v0.2.0 Verification (`213eeea`)

All three prototype refinements above were folded into the production `/home/lw/workspace/baugr` v0.2.0 crate (`213eeea`, `-5,016` net LOC vs v0.1.0):
- **Footprint**: Single `#![no_std]` (`alloc`), `#![forbid(unsafe_code)]` Rust crate (`2,058` LOC across 5 files, **`0` runtime crate dependencies**, `Cargo.lock` = 149 B) + zero-`Mathlib` Lean 4 formal package (`1,366` LOC across 8 files, `lake-manifest.json` = 148 B).
- **Lean 4 Audit**: **`20/20` audited theorems** (`0` warnings, `0 sorryAx`) — adding `coarseGrain_wellFormed` plus explicit audits of `evalCond_mono` and `quenchStep_mono` to the 17 prototype theorems.
- **Cedar VGD Differential Randomized Testing (`tests/drt.rs`)**: **`500/500` randomized Promise Systems** (random opaque/transparent hierarchies, bitmask overlap $b_1 \cap b_2$, positive cycles, stratified negations, observer-local broken assessments) verified bit-for-bit against the compiled Lean 4 `baugr-oracle` across `QUENCHED`, `BINDINGS` (including exact overlap values), and $\gamma(3,4)$ `SST` edges with **`0` divergences** in **`0.25 s`** release (`0.49 s` debug).
- **Hermetic Flake Gate (`nix flake check -L`)**: **`6/6` checks PASS** (`fmt`, `clippy --all-targets -- --deny warnings`, `RUSTDOCFLAGS="--deny warnings" cargo doc --no-deps`, `test` [6 domain/purity tests + 500 T5d/T6/T7a property checks], `lean-audit`, `drt`).

## 6. Hardening, Modularization, Apt–Blair–Walker Proof & Typst Paper (`4b7fed3`)

Line-by-line audit & polish pass over `baugr` v0.2.0 (`4b7fed3`, **`7/7` hermetic flake checks GREEN**):
- **4 Structural Invariant & Semantic Fixes**:
  1. `SstGraph::add_node` rejects conflicting re-typing (`SstError::KindConflict`) so $\gamma(3,4)$ well-formedness is unbreakable.
  2. `PromiseSystem::contain` rejects self-containment and cycles (`HierarchyError`), maintaining a strict acyclic superagent forest.
  3. Replaced `DisjointInScope`/`AgreementInScope` with strictly more general `DisjointBy` (`(&PromiseSystem, &Binding) -> Option<K>`) and `AgreementBy` (`(&PromiseSystem, &Binding) -> Option<(G, V)>`), verifying all hosts/clusters simultaneously in one pass.
  4. Normalized dual inverse links (`r` and `r.inv()`, symmetric `Near`) across `SstGraph` queries with $O(V + E)$ BFS.
- **Modular Structure & Speedup**: Decomposed `src/` into 11 focused files (`67–462` LOC; `promise/{mod,cond,hierarchy,system,resolve}.rs` + `law/{mod,monoid,standard}.rs` + `spacetime.rs` + `projection.rs` + `lib.rs`), precomputed `CompatIndex` once per `stratify()`/`resolve()`/`project_sst()` (cutting 500-case release DRT from `0.25 s` → **`0.18 s`**), and implemented `#![no_std]` `core::error::Error` on all 9 error types.
- **Stronger Lean 4 Kernel (`26/26` Audited Theorems, `0` warnings, `0 sorryAx`)**: Split `Theorems.lean` into 7 mirrored modules (`lean/Baugr/Thm/{Spacetime,Quenching,Autonomy,LightCone,Stratification,Superagent,Law}.lean`), proving polarity-indexed monotonicity (`evalCond_mono_pol`), finite convergence in $\le |P|+1$ steps (`stratumIter_fixed_point`, `evalStratified_fixed_point`), and the **Apt–Blair–Walker Stratification Independence Theorem (`stratification_independent`)** constructively via SST `CausalReach`.
- **Executable Docs & Formal Paper**: Added 4 executable doctests (`cargo test --doc`), 3 standalone zero-dep examples (`examples/{microgrid,raft,tenancy}.rs`), and a 7-page camera-ready Typst specification paper (`paper/baugr.typ` + `paper/refs.bib`) verified hermetically offline via `nix build .#paper` / `checks.paper` (Typst `0.15.1`).

## 7. Self-Audit Closure, Oracle-Verified DRT & Conceptual Paper Rewrite (`770a35b`)

Closed all 6 technical/formal gaps from our self-audit plus comparative survey (`RES-0028`) and ground-up conceptual rewrite of the paper (`770a35b`, **`7/7` hermetic flake checks GREEN**):
- **Lean 4 Kernel Hardening (`29/29` Audited Theorems, `0` warnings, `0 sorryAx`)**:
  1. Added dual-link normalized `SstGraph.hasEdge` (symmetric `Near` and inverse links) to Lean 4, proved **`hasEdge_inv`** (zero axioms) and **`hasEdge_wellFormed`** (`[propext]`), and upgraded `CausalReach`, `perturbation_in_reverse_cone`, and `stratification_independent` to walk `hasEdge`.
  2. Added executable `checkValidStratification`, proved **`checkValidStratification_sound`** (`checkValidStratification sys rank = true → ValidStratification sys rank`), and wired `Baugr/Oracle/Main.lean` to mechanically validate all three Apt–Blair–Walker hypotheses (`checkValidStratification`, rank bound, `steps ≥ |promises| + 1`) on every DRT case.
- **Rust API Ergonomics, Diagnostics & Nested-Negation DRT**:
  1. `PromiseSystem::add_promise` returns `Option<Promise<...>>` (eliminating silent duplicate-ID overwrites).
  2. Added `ConditionWarning<A, P>` and `PromiseSystem::lint()` flagging dangling refs, wrong promisers, polarity mismatches, non-interior sub-agent checks, and incomplete-information scopes.
  3. Added zero-annotation helpers `ResolutionView::check_valency`, `check_disjoint`, `check_agreement` (simplifying `examples/{microgrid,tenancy}.rs`).
  4. Enabled recursive `allow_neg` inside `Cond::Not` in `tests/drt.rs` (`500/500` nested-negation DRT with Lean-verified Kosaraju stratification: **`0` divergences in `0.21 s`** release) and added full negative-path test coverage in `tests/domains.rs`.
- **Ground-Up Conceptual Paper Rewrite (`paper/baugr.typ`, 11 pages)**: Rebuilt from first principles around the two centralizing fictions, the Four Universal Laws, two vivid running examples (Hospital Microgrid & Opaque Consensus Cluster with pure-Typst diagrams), clean code-free mathematical sections (§§1–7), an honest comparative landscape (§7 citing `RES-0028`), one compact Verified Realization section (§8), and clickable arXiv URLs with publication years in IEEE Bibliography (`nix flake check -L`: `7/7` PASS).
