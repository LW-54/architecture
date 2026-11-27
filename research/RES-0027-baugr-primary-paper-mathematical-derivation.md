---
id: RES-0027
title: Primary-Paper Mathematical Derivation of Baugr (Promise Theory & Semantic Spacetime γ(3,4))
type: research
status: active
created: 2026-11-26
updated: 2026-11-26
domain: foundations
tags: [baugr, promise-theory, semantic-spacetime, gamma-3-4, burgess, bergstra, formal-math]
summary: Direct mathematical derivation of baugr's minimal Rust + Lean 4 library primitives from 7 primary arXiv TeX sources by Bergstra & Burgess (0810.3294v5, 1401.3381v1, 1411.5563, 1505.01716v1, 1608.02193, 2506.07756v2, 2606.08552v1).
---

<!-- abstract:start -->
## Executive Abstract

Derives `baugr` v0.2's minimal algebraic core **directly from the primary LaTeX sources of 7 foundational papers** by Jan Bergstra and Mark Burgess (`0810.3294v5`, `1401.3381v1`, `1411.5563`, `1505.01716v1`, `1608.02193`, `2506.07756v2`, `2606.08552v1`). Replaces every ad-hoc v0.1 approximation with the exact paper mathematics: mutual-information body overlap $b_1 \cap b_2$, exact self/assisted/tenancy/irreducible conditional quenching (`+b | c`), observer-local assessments $\alpha_a(\pi)$ with observability scope $\sigma$, generalized monoidal Promise Valency (`+b#n`) & open `ScopeLaw`s (including $C(b)$ agreement), opaque vs. transparent dressed superagents with coarse-graining directories, and strict typed $\gamma(3,4)$ Semantic Spacetime (`Event`, `Thing`, `Concept` $\times$ `Near`, `±LeadsTo`, `±Contains`, `±Expresses`) connected by a provably well-formed canonical functor $\Phi$.
<!-- abstract:end -->

# Primary-Paper Mathematical Derivation of `baugr`

## 1. Primary Literature Corpus Inspected Directly (`.tex` Sources)

| Paper | Citation | Core Mathematical Contributions Extracted |
| :--- | :--- | :--- |
| **P1** | Bergstra & Burgess (2008), *A Static Theory of Promises* (`arXiv:0810.3294v5`) | Promisee vs. Scope $\sigma$ (§3.2, L722); Relative vs. Absolute keeping (§3.2, L735–755); Subjective observer assessment $\alpha$ (§4.3, L1106–1130); Non-obligationism. |
| **P2** | Bergstra & Burgess (2014), *Promises, Impositions, and other Directionals* (`arXiv:1401.3381v1`) | Directionals; Impositions vs. Promises (§1.2, L160–216); Compliance as conditional promise (§1.5, L247, L621–623); Scope includes promiser $S \cup \{p\}$ (§4.1, L663). |
| **P3** | Burgess (2014), *Spacetimes with Semantics (I)* (`arXiv:1411.5563`) | Offer/Acceptance polarities $\pm b$ (§4.1, L2260–2276); Effective overlap $b_1 \cap b_2$ & observer scope intersection $\sigma_1 \cap \sigma_2$ (L2289–2317); Assisted conditional quenching (L2320–2332); Coordination promises $C(b)$ (L2575, L2710); Conditional dependency as causal timeline (L3062–3082). |
| **P4** | Burgess (2015), *Spacetimes with Semantics (II)* (`arXiv:1505.01716v1`) | Tensor rank & Complete Information (§2.3–2.4, L329–483); **Promise Valency `#n` & Saturation** (§2.7, L565–643, bosons vs. fermions L3008); Dressed Superagents $\langle \{A_i\}, \Pi^{\text{int}}, \Pi^{\text{ext}} \rangle$, Gauss's law, Coarse-graining $\mathbf{G}$ & Directories $\pi_{\text{directory}}$, Opaque vs. Transparent (§3.3–3.7, L1147–2480); **Lemma L1975: Irreducible superagent promises are conditional promises**; **Tenancy template** `+R#n | C` & `+f(C,R) | -R` (§4.1, L3014–3028). |
| **P5** | Burgess (2016), *Spacetimes with Semantics (III)* (`arXiv:1608.02193`) | Four irreducible quasi-transitive link types (§5.1, Table L5298–5439); Transitivity no-go (L5441); Multi-condition aggregation `+C | c1, c2, c3, c4` (L5736) and NDN routing `+F | +D, -I` (L3728). |
| **P6** | Burgess (2025), *Agent Semantics, Semantic Spacetime, and Graphical Reasoning* (`arXiv:2506.07756v2`) | Definitive **$\gamma(3,4)$** specification: **3 node meta-types** `(Event e, Thing t, Concept c)` (§3.2, L562–625) $\times$ **4 signed link meta-types** `(0 Near, ±1 LeadsTo/Follows, ±2 Contains/ContainedBy, ±3 Expresses/ExpressedBy)` (§3.1, Table 1); **Table 2 Allowed Type Transitions** (L1205–1233); Incidence factorization $\hat{I}^{(+)}\hat{I}^{(-)} = \hat{A} + \hat{C}$ & skeleton matrix $\hat{A}$ (§5.1–5.2, L1450–1547); Couch/Burgess inference rules (L1286–1291); Sources, sinks, appointed hubs, absorbing states (§4.2, §5.3). |
| **P7** | Burgess (2026), *Quantitative Promise Theory* (`arXiv:2606.08552v1`) | Overlap $b_{ij} = b_i \cap b_j$ (L616–620); Self-quenching $(+b\mid c) \land (+c) \equiv (+b)$ (L689) & Assisted quenching (L663–674, L717–724); **Observer-local assessment $\alpha_a(\pi)$ drives dynamics** — cannot substitute a godlike $\alpha_O$ (L1068–1076); Chain completion latency bounds $\max_i \Delta t_i \le \Delta t \le \sum_i \Delta t_i$ (L850–860). |

---

## 2. Exact Paper-to-Primitive Derivation Matrix

### 2.1 Promise Body Pairing (`BodyAlgebra`) — Eliminating `AttrExpr` & `Box<dyn Fn>`
- **Math (`P3` L2289–2317, `P4` L773–803, `P7` L616–620)**: Given $A_1 \xrightarrow[\sigma_1]{+b_1} A_2$ and $A_2 \xrightarrow[\sigma_2]{-b_2} A_1$, influence propagates iff the overlap $b_{12} = b_1 \cap b_2$ is non-empty, and the effective cooperative body is $b_{12}$ (visible to observers in $\sigma_1 \cap \sigma_2$).
- **Primitive**:
  - `enum Body<O, U> { Offer(O), Use(U) }` (unrepresentable illegal polarity/body states!).
  - `trait BodyAlgebra { type Offer; type Use; type Overlap; fn overlap(&self, o: &Self::Offer, u: &Self::Use) -> Option<Self::Overlap>; }`.
  - Subsumes symmetric meet-semilattices ($O = U = M = B$), typed asymmetric offer/demand filters, and boolean compatibility ($M = ()$) with zero custom DSL and zero heap closures (`#![no_std] + alloc`, `Clone + Debug + Eq + Ord`).

### 2.2 Exact Conditional Promises (`Cond<P>`) — Structurally Enforcing Autonomy
- **Math (`P3` L2320–2332, `P4` L1975 & L3024, `P5` L3728 & L5736, `P7` L651–730)**:
  - **Null-potency**: A conditional promise is inactive until quenched.
  - **4 locally grounded atomic conditions** (an agent can *never* condition directly on an unaccepted remote agent's promise):
    1. `SelfPromise(q)` (`P7` L689): self-quenching via another promise $q$ of the *same* agent.
    2. `Assisted { use_id, min_providers }` (`P3` L2325, `P7` L663): agent's *own* `Use` promise `use_id` bound to $\ge k$ quenched offers assessed `Kept` by this agent.
    3. `Accepted { offer_id, min_acceptors }` (`P4` L3024 tenancy `+f(C,R) | -R`): agent's *own* `Offer` promise `offer_id` accepted by $\ge k$ quenched `Use`s visible in scope and assessed `Kept` by this agent.
    4. `Interior(q)` (`P4` Lemma L1975): superagent's **irreducible emergent** exterior promise conditioned on interior sub-agent promise $q$.
  - **2 algebraic combinators**:
    1. `AtLeast(k, Vec<Cond<P>>)`: single monotone threshold operator unifying `Always` ($k=0$), `All` ($k=n$), `Any` ($k=1$), and $k$-of-$n$ **Quorum**!
    2. `Not(Box<Cond<P>>)`: **stratified negation** for failover/fallback (`battery | !grid`), verified cycle-free on negative edges via SCC stratification (`EvalError::UnstratifiableNegativeCycle`).
- **Semantics**:
  - Positive fragment $\implies$ unique **Knaster-Tarski least fixed point** (circular self-dependencies mechanically fail to quench!).
  - Stratified fragment $\implies$ unique canonical stratum-by-stratum fixed point agreeing identically on the positive fragment.

### 2.3 Observer-Local Assessment $\alpha_a(\pi)$ & Scope Completeness
- **Math (`P1` L722–761 & L1106, `P3` L2301–2319, `P4` L475, `P7` L1068–1076)**:
  - Assessment is observer-indexed: $\alpha : \text{AgentId} \times \text{PromiseId} \to \text{Bool}$ (or extensible verdict).
  - Static compile-time checks simply pass uniform optimistic $\alpha(\_, \_) = \text{true}$; fault-injection / split-brain passes asymmetric $\alpha$.
  - **Complete Information Check (`P4` Def. L475, `P7` L671)**: flags any conditional offer $A_1 \xrightarrow{+b \mid u} A_2$ where a promisee $A_2$ lies outside the observability scope $\sigma(u)$ of $A_1$'s assisting `Use` promise $u$.

### 2.4 Generalized Promise Valency & Composable `ScopeLaw`s
- **Math (`P4` §2.7 L565–643, L3008; `P3` L2575 `C(b)`)**:
  - Replaces the closed 4-variant `BindingDiscipline` enum (`Exclusive`, `Broadcast`, `Partitioned`, `Budgeted`) with:
    1. `trait ResourceMonoid` (Ordered Commutative Monoid, closed under Cartesian products for multi-dimensional budgets) + `ValencyLaw<R>` (`+b#C`, where $C=1$ is Exclusive/Fermionic, $C=\infty$ is Broadcast/Bosonic, $C=n$ is `#n` slots, $C=(c_1, c_2)$ is multi-resource budget!).
    2. Open `trait ScopeLaw<A, P, D>` operating on `ResolutionView<'a, A, P, D>` (both hierarchy/scopes and resolved bindings/overlaps) with typed error `E`.
    3. Standard library instances: `ValencyLaw`, `QuorumLaw`, `UniqueProviderLaw`, `DisjointInScope` (Partitioned / unique ports / CIDRs), `AgreementInScope` (Burgess $C(b)$).

### 2.5 Dressed Superagents, Opacity & Coarse-Graining $\mathbf{G}$
- **Math (`P4` §3.3–3.7, L1147–2480)**:
  - Forest hierarchy `parent: A -> Option<A>` + `is_opaque: bool`:
    - **Opaque (`is_opaque = true`)**: Hard encapsulation membrane — no binding may cross directly between a strict sub-agent and an external agent (`opaque_non_piercing`). External interfaces are declared on the superagent itself (reducible gateways or irreducible emergent promises via `Cond::Interior`).
    - **Transparent (`is_opaque = false`)**: Exposes coarse-graining directory $\pi_{\text{directory}}$ — logical grouping without artificial composability walls.

### 2.6 Strict Typed Semantic Spacetime $\gamma(3,4)$ & Canonical Functor $\Phi$
- **Math (`P6` §3.1–3.2, Table 1, Table 2, §5.1–5.2, Appendix A)**:
  - **3 Node Meta-Types**: `Event` ($e$), `Thing` ($t$), `Concept` ($c$).
  - **4 Signed Link Meta-Types** with exact involution $(r^{-1})^{-1} = r$: `Near` ($0$), `LeadsTo`/`Follows` ($\pm 1$), `Contains`/`ContainedBy` ($\pm 2$), `Expresses`/`ExpressedBy` ($\pm 3$).
  - **Strict $\gamma(3,4)$ Transition Matrix** (reconciling `P6` Rules 1–2 L615–616 & L1234–1245; eliminating the informal `(e,+E,e)` shorthand and catching the minor sign typo in `P6` eq. L1524):
    - `Near`: $(e,e), (t,t), (c,c)$ (strictly homogeneous — forbids category errors like `Concept NEAR Thing`)
    - `+LeadsTo`: $(e,e)$ ONLY (*"Only events can lead to events"*, `P6` Appendix A L2643)
    - `+Contains`: $(e,e), (e,t), (t,t)$ (things never contain events; concepts never contained)
    - `+Expresses`: $(e,c), (t,c), (c,c)$ (target strictly `Concept`; things never expressed)
    - Negative links: exact antisymmetric converse $\mathrm{allowed}(u, r, v) \iff \mathrm{allowed}(v, r^{-1}, u)$.
  - **Algebraic Bonus**: Under the strict rules, **all 4 positive link kinds are transitively closed**, AND Couch/Burgess inference (`Contains; Expresses ⊆ Expresses` and `Near; Expresses ⊆ Expresses`) is **algebraically closed**!
- **Canonical Functor $\Phi : \text{PromiseSystem} \to \gamma(3,4)$**:
  - `Agent(a) ↦ Thing (t)`, `Promise(p) ↦ Event (e)`, `Intent(p) ↦ Concept (c)`.
  - `superagent +Contains child` (`t +C t`), `promise +Contains promiser` (`e +C t`), `promiser/promise +Expresses intent` (`t/e +E c`), `dep_promise +LeadsTo promise` (`e +L e`).
  - **Key Insight**: Projecting promises (not agents!) as `Event`s obeys `P6` Appendix A strictly, eliminates false agent-level cycles in bidirectional protocols (`A:net -> B:dns -> A:tls`), and makes the **SST Reverse Light Cone Perturbation Theorem** exact to the individual promise!

---

## 3. Open Design Trade-Offs for Interactive User Co-Design

1. **Impositions**: Model impositions via standard `Offer` + voluntary conditional compliance (`2` polarities: `Offer (+)` / `Use (-)`), OR add an explicit 3rd `Imposition` directional variant? *(Recommended: 2 polarities — strictly higher depth, zero redundant machinery, and `autonomy_unaccepted_offer_inert` already proves non-coercion.)*
2. **Strict vs. Loose `e (+E) e` in $\gamma(3,4)$**: Enforce strict `P6` Rules 1–2 (`+Expresses` always targets `Concept`, giving exact antisymmetry & transitive closure), OR permit `e (±E) e`? *(Recommended: Strict — directly obeys Burgess's pedantic argument in `P6` L1234–1245 and yields clean transitive closure.)*
3. **3-Valued vs. Boolean Assessments in Core**: Keep core Lean-verified $\alpha_a(\pi) \in \{\text{Kept}, \text{NotKept}\}$ (`bool`) with optional 3-valued (`Kept | Broken | Unknown`) or quantitative wrappers layered cleanly on top, OR bake Kleene 3-valued logic into `evalCond`? *(Recommended: Boolean core in v0.2 with optional quantitative/3-valued layer — keeps Knaster-Tarski & stratified negation sharp and unambiguous; revisit only if `Unknown` semantics are explicitly needed in core.)*
