---
id: RES-0031
title: Baugr v0.6 Second-Pass First-Principles Audit — Promise-Centric Algebra, F1 Acyclic Causality vs. Monotonicity DSLs, Polarity, Plain-Set Scopes, and Non-Boolean Assessments
type: research
status: active
created: 2026-11-28
updated: 2026-11-28
domain: foundations
tags: [baugr, promise-theory, semantic-spacetime, monotonicity, datafun, lvars, f1, api-design]
summary: Second-pass first-principles critique and design-space exploration driving baugr v0.6.0 (0923a0d, ADR-0023): evaluates (1) F1 pure acyclic causal stratification vs. F2+M1 Datafun/LVar opaque-token monotonicity DSLs (proving via scratch prototype that M1 introduces an embedded 5-type DSL whereas F1 preserves zero closed timelike curves in γ(3,4) while keeping bidirectional agent protocols acyclic at the promise level), (2) eliminating central BodyAlgebra, Cond/Obs/Spec ASTs, PromiseMeta, Observed, Box<dyn>, and forced IDs in favor of a single central trait Promise with arbitrary Assessment V, (3) preserving Plus/Minus polarity for voluntary bilateral alignment and autonomy, (4) collapsing AgentSet/Scope wrapper enums into plain BTreeSet<A> for distinct target vs. scope under one uniform canObserve = inScope && noOpaqueWall law, and (5) renaming PromiseSystem -> PromiseGraph and Hierarchy -> Containment.
---

<!-- abstract:start -->
## Executive Abstract

Documents the second-pass first-principles mathematical and ergonomic audit that reduced `baugr` from v0.5.0 (`ececfa6`) to **`baugr` v0.6.0 (`0923a0d`, [`ADR-0023`](../adrs/ADR-0023-baugr-v06-trait-promise-f1-acyclic-and-zero-body-algebra.md))**, cutting **4,331 net LOC** while strictly *increasing* theoretical generality:
1. **F1 Acyclic Causality vs. F2+M1 Monotone DSL**: Prototyped Datafun/LVar-style opaque `MonoBool`/`MonoCount`/`LiveObs`/`FrozenObs` tokens in Rust (`EXP-0024`) and confirmed F2+M1 requires an embedded ~5-type DSL + dual observation views. By contrast, **F1** matches Semantic Spacetime $\gamma(3,4)$ physics (no closed timelike curves on `+LeadsTo` Events), keeps bidirectional agent protocols (`A:net -> B:dns -> A:tls`) acyclic at the promise level, eliminates Kosaraju SCC / fixed-point loops, and supports *arbitrary* host `eval` functions over *arbitrary* payload $B$ and assessment space $V$.
2. **Central `trait Promise` & Zero `BodyAlgebra`**: Eliminates `BodyAlgebra`, `DeriveAlgebra`, `Cond`/`Obs`/`Spec` ASTs, `PromiseMeta`, `Observed`, `Box<dyn>`, and forced `id` fields by centering on `trait Promise` (`promiser`, `polarity`, `target`, `scope`, `observes`, `eval`).
3. **Polarity, Plain `BTreeSet<A>`, Uniform `canObserve`, & Naming**: Keeps `Polarity::{Plus, Minus}` (voluntary alignment vs. coercion), drops `AgentSet`/`Scope` wrapper enums and aliases in favor of plain `BTreeSet<A>` (`target` = who can act; `scope` = who can observe), collapses `Self`/`Interior`/`Bindings` into one uniform `canObserve = inScope && noOpaqueWall`, and renames `PromiseSystem` → `PromiseGraph` and `Hierarchy` → `Containment`.
<!-- abstract:end -->

# RES-0031: `baugr` v0.6 Second-Pass First-Principles Audit

## 1. Critique of `baugr` v0.5.0 Accidental Complexity

Despite v0.5.0's clean `Obs`/`Cond`/`Spec` reduction (`RES-0030`), interactive scrutiny exposed six remaining layers of accidental complexity that leaked optimization or custom-DSL concerns into the base mathematical model:

1. **Central `BodyAlgebra` & `DeriveAlgebra`**: Domain compatibility (e.g., matching voltage, wattage ranges, protocol versions, continuous trust thresholds) is local to autonomous promises—not a global centralized law. Treating `BodyAlgebra` as first-class kernel machinery forced domain types into rigid `(O, U, M)` shapes and centralized matching away from the agents/promises themselves.
2. **Boolean-Only Assessments ($\alpha : A \times P \to \{\bot, \top\}$)**: Burgess's Quantitative Promise Theory (`arXiv:2606.08552v1`) explicitly models subjective assessments as probabilities, continuous trust values (`f32`), or multi-valued confidence spaces—not only binary booleans.
3. **Custom `Cond` / `Obs` / `Spec` AST + Visibility Special Cases**: Splitting observation into `Obs::Promise` (`inBoundary`) vs. `Obs::Bindings` (promiser-owned only) plus a 3-variant `Cond` AST imposed artificial restrictions (agents could not freely observe all in-scope promises regardless of polarity) purely to preserve syntactic monotonicity for same-stratum positive cycles.
4. **Wrapper Enums & Premature Optimizations (`AgentSet`, `Scope`, forced `id`)**: `AgentSet::{All, Set}` and `Scope::{Default, Explicit}` plus forced external promise IDs baked premature memory/representation assumptions into the mathematical core (even assuming a closed universe `All` that does not exist in open decentralized systems).
5. **Misleading Naming (`Hierarchy`, `PromiseSystem`)**: Calling spatial superagent containment a "Hierarchy" suggests top-down command authority—contradicting Promise Theory's Axiom of Autonomy. Calling the container `PromiseGraph` matches Bergstra–Burgess `arXiv:0810.3294v5` directly.
6. **Over-Specialized Example Logic**: The v0.5 microgrid omitted explicit voltages on requests/cells/diesel, hardcoded 2 requesters instead of general $N$-request / $N$-priority partial allocation (`wanted.min(remaining)`), and mixed all agents into one flat script rather than composing reusable agent subgraphs.

---

## 2. Deep Dive: F1 (Pure Acyclic Stratified) vs. F2 + M1 (Monotone Rust DSL)

| Axis | **F1: Pure Acyclic Stratified DAG** *(Selected)* | **F2 + M1: Datafun / LVars Opaque Monotone Tokens** |
| :--- | :--- | :--- |
| **Promise-level cycles** | Rejected (`CycleError`); zero closed timelike curves in $\gamma(3,4)$ | Allows positive same-stratum cycles (`A <-> B`) |
| **Bidirectional agent protocols** | **100% supported** (`A:net -> B:dns -> A:tls` is acyclic on Events) | Supported |
| **User `eval` language** | **Plain host Rust/Lean functions** (arbitrary logic, any `B`, any `V`) | Requires ~5 opaque wrapper types (`MonoBool`, `MonoCount`, `MonoOut`, `LiveObs`, `FrozenObs`) — effectively an embedded DSL |
| **Engine complexity** | Single-pass Kahn topological sort (`O(|P| + |E|)`) | Kosaraju SCC + per-stratum Tarski fixed-point iteration |
| **Lean 4 proof surface** | 131 LOC (`Stratification.lean`), **zero** AST monotonicity proofs (`Quenching.lean` `-914` LOC deleted!) | Requires proving every token combinator monotone + `StateLe` fixed-point machinery |
| **Generic assessment `V`** | Native — all 25 theorems hold polymorphically over **any** `V` | Only safe on `FrozenObs`; live cyclic reads restricted to lattice tokens |

**Conclusion**: Because `F2+M1` reintroduces an embedded DSL into user code purely to support cyclic same-stratum promises—which are closed timelike curves in Semantic Spacetime $\gamma(3,4)$—**F1** dominates on Ousterhout depth (`expressive power / interface surface`) for the base mathematical kernel.

---

## 3. Polarity (`Plus`/`Minus`), `target` vs. `scope`, and `trait Promise`

1. **Why retain `Polarity::{Plus, Minus}` (rather than untyped messages)?**
   In Bergstra–Burgess Promise Theory (`arXiv:1401.3381v1`), `+` (give/offer) and `-` (accept/use) distinguish an autonomous *offer/imposition* from voluntary *compliance/acceptance*. Removing polarity collapses promises into generic publish/subscribe messages and loses the structural distinction between imposing a behavior and voluntarily binding to it. `Plus`/`Minus` matches Burgess's algebra directly (`Display` prints `+`/`-`).
2. **Why keep distinct `target` and `scope` as plain `BTreeSet<A>`?**
   - `target`: who can act on / is addressed by the promise.
   - `scope`: who can observe the promise (supporting silent listeners and auditors in `scope \ target`).
   - Using plain `BTreeSet<A>` directly (no `AgentSet` alias, no `All`/`Include`/`Exclude` enums) gives union, intersection, and difference natively via standard set algebra with zero invented wrapper cases. Arena/bitset optimization stays strictly deferred to Phase 2.
3. **Why `trait Promise` beats `trait Agent` (and eliminates `PromiseMeta`, `Observed`, `Box<dyn>`)**:
   A single agent (`clinic`) makes multiple distinct promises (`+Request`, `-DrawPower`, `-ResidualDraw`, `+FailoverDiesel`) with different targets, scopes, dependencies, and rules. Centering on `trait Promise` eliminates:
   - separate `PromiseMeta` vs. `Promise` split,
   - redundant `mine` argument on `observes`/`eval` (`self` *is* the promise),
   - `Observed` wrapper struct (plain `&[(&Self, Option<&Self::Body>, Self::Assessment)]`),
   - `Box<dyn ...>` trait objects, and
   - forced external `id` fields (promises identify structurally via `Ord + Clone`).
4. **One Uniform Visibility Law**:
   $$\text{canObserve}(\mathcal{G}, \text{obs}, d) \iff (\text{obs} = \text{promiser}(d) \lor \text{obs} \in \text{scope}(d)) \land \text{noOpaqueWall}(\mathcal{C}, \text{obs}, \text{promiser}(d)).$$
   Zero special cases for self-observation, interior superagent observation, or partner bindings; opaque event horizons (`noOpaqueWall_iff_sameChamberOrBorder`, `opaque_event_horizon_cut`) remain universally enforced in $O(1)$.
