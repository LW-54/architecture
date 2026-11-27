---
id: RES-0030
title: Baugr v0.5 First-Principles Theory Unification — 2-Atom Obs, Flat Counting Cond, Unified 3-Variant Spec, 4-Tuple Promises, and Opaque Chambers
type: research
status: active
created: 2026-11-27
updated: 2026-11-27
domain: foundations
tags: [baugr, promise-theory, semantic-spacetime, minimalism, obs, cond, lean4, zwicky-gma]
summary: First-principles mathematical audit and Zwicky GMA of baugr's core Promise Theory algebra (v0.4 -> v0.5), proving that (1) the 4+4 duplicated local observation atoms collapse cleanly into 2 irreducible Obs primitives (Obs::Promise via reflexive boundary, Obs::Bindings via automatic polarity dispatch eliminating WrongPolarity by construction), (2) Obs and Cond must remain distinct (proved via optional/zero-tolerant Derived reads and the 2+0 >= 2 cardinal-vs-boolean compositionality trap) while Cond flattens to a non-mutual 3-variant counting algebra (Count, AtLeast, Not) with tight zero-phantom-edge condDeps and multi-channel additive quorums, (3) dropping separate Promise.cond yields exact Bergstra-Burgess 4-tuple promises with unified 3-variant Spec (Fixed, Conditional, Derived), (4) Scope::Default | Explicit preserves silent listeners without allocation overhead, and (5) ValidForest implies the O(1) Opaque-Chamber Equivalence Theorem.
---

<!-- abstract:start -->
## Executive Abstract

Conducts a ground-up mathematical minimality audit of `baugr` v0.4's Promise Theory kernel across five orthogonal design axes (`D1`–`D5`) plus the structural question of whether `Obs` and `Cond` can be unified (`O1`–`O3`):
1. **Two Irreducible `Obs<P>` Primitives (`D1-a`)**: Collapses 4+4 duplicated condition/observation atoms (`Self`/`Interior`/`Assisted`/`Accepted`) into `Obs::Promise(P)` (reflexive visible boundary `inBoundary`, cardinality `0..=1`) and `Obs::Bindings(P)` (automatic polarity dispatch on `me`'s own promise, cardinality `0..∞`), making `WrongPolarity` unrepresentable by construction.
2. **Proof of `Obs` ≠ `Cond` + Flat Counting `Cond<P>` (`O1`)**: Proves that collapsing `Obs` into `Cond` fails on zero-tolerant `Derived` reads and triggers the `2 + 0 >= 2` cardinal-vs-boolean compositionality trap, while dropping `Cond` breaks same-stratum monotone positive cycles (`A <-> B`). Flat 3-variant `Cond = Count(k, Vec<Obs>) | AtLeast(k, Vec<Cond>) | Not(Box<Cond>)` eliminates mutual recursion, unlocks multi-channel additive quorums, and emits zero phantom causal edges on trivial thresholds (`k = 0` or `k > max`).
3. **Exact Bergstra–Burgess 4-Tuple + Unified 3-Variant `Spec` (`D3-a`, `D4-a`)**: Collapsing `Promise.cond` into `Spec = Fixed(T) | Conditional { value, cond } | Derived { obs, rule }` eliminates `Cond`/`Obs` duplication on derived promises while preserving `Scope::Default | Scope::Explicit` for silent listeners at zero clone cost.
4. **$O(1)$ Opaque-Chamber Theorem (`D5-a`)**: Under `ValidForest`, `noOpaqueWall(a, b) <=> chamber(a) = chamber(b) \/ chamber(a) = some(b) \/ chamber(b) = some(a)` turns wall checking into 3 comparisons.
<!-- abstract:end -->

# RES-0030: First-Principles Theory Unification for `baugr` v0.5

## 1. Critique of `baugr` v0.4's Core Primitives

Although `baugr` v0.4 (`ADR-0021`) successfully excised the external `law/` module down to three modules (`promise`, `spacetime`, `projection`), a strict Ousterhout-depth audit of `Promise`, `Obs`, and `Cond` revealed five avoidable redundancies:

1. **Duplicated 4+4 Local Observation Atoms**: Both `Cond` (`SelfPromise`, `InteriorPromise`, `Assisted`, `Accepted`) and `Obs` (`SelfPromise`, `Interior`, `Assisted`, `Accepted`) repeated four overlapping cases:
   - `Self(q)` and `Interior(q)` are literally the same intrinsic boundary read under the reflexive relation `inBoundary(a, b) := (a = b) ∨ (a ≺⁺ b ∧ noOpaqueWall(a, b))`.
   - `Assisted(u)` and `Accepted(o)` are literally the same visible opposite-polarity binding lookup on `me`'s own promise `q` — distinguishing them syntactically only created an avoidable runtime lint class (`WrongPolarity`).
2. **Duplicated `Cond` + `Obs` on Value-Derived Promises (6-Tuple Bloat)**: Classical Bergstra–Burgess promises (`0810.3294v5`) are 4-tuples `⟨promiser, target, body, σ⟩` (plus `id`). Carrying a separate `Promise.cond` field alongside `Spec::Derived(obs, f)` forced authors to list the exact same observations twice (once in `obs` for `derive_offer`/`derive_use` and again in `.when(cond)`), even though `f(obs) -> Option<T>` already governs activation!
3. **Restricted Single-Channel Cardinality & Phantom Causal Edges**: In v0.4, `Assisted(u, k)` and `Accepted(o, k)` could only count bindings on a *single* promise ID — making multi-channel quorums (e.g., *"at least 2 total power providers across `primary_draw` and `backup_draw`"*) awkward or impossible without enumerating combinatorial splits. Meanwhile, trivially constant thresholds (`min_providers = 0`, `AtLeast(0, _)`, `AtLeast(k > len, _)`) emitted phantom causal edges into stratification and light cones `J⁻`.
4. **Target-Cloning Overhead on Default Scopes**: Setting `scope = target.clone()` on every promise duplicated `BTreeSet` storage even when visibility equaled the Bergstra–Burgess default `target ∪ {promiser}`.
5. **Universal Quantifier for Opaque Walls**: Checking `∀ s ∈ opaque, ...` cost $O(|\text{opaque}| \cdot \text{depth})$ per pair rather than exploiting the forest structure of superagent hierarchies.

---

## 2. Five-Axis Zwicky GMA & Falsification of Naive Collapses

### Axis D1 — Minimal `Obs<P>` Primitives
- **D1-a (Selected)**: 2-variant `Obs<P> = Promise(P) | Bindings(P)`, with `Obs::Bindings(q)` strictly requiring `pq.promiser == me`.
- **D1-b (Rejected)**: Allowing `Obs::Bindings(q)` on interior sub-agents (`inBoundary(me, pq.promiser)`). Falsified: if a superagent inspects a sub-agent's external bindings without an extra `noOpaqueWall(me, partner)` check, an outer opaque superagent could observe across an inner opaque child's wall; adding that check weakens `Bindings` semantics and blurs surface encapsulation.

### Axis D2 / O1–O3 — Should `Obs` and `Cond` Be Merged or Dropped?

Three alternatives were evaluated mathematically and empirically (prototype in `MinimalTheory.lean` + 5-scenario Rust torture test):

| Option | Design | Result |
| :--- | :--- | :--- |
| **O1 (Selected)** | Keep 2-variant `Obs<P>` distinct; flatten `Cond<P>` to non-mutual 3-variant `Count(usize, Vec<Obs<P>>) \| AtLeast(usize, Vec<Cond<P>>) \| Not(Box<Cond<P>>)` | **Pareto-optimal**: zero mutual recursion, unlocks multi-channel additive quorums, zero compositionality traps, clean `Cond`-only static systems + `Obs`-only derived rules. |
| **O2 (Rejected)** | Merge `Obs` into `Cond` (or drop `Obs`, use `Cond` everywhere) | **Falsified by two mathematical counterexamples** (below). |
| **O3 (Rejected)** | Drop `Cond` completely; express all conditions via `Spec::Derived` closures | **Falsified**: forces every dependency to be a strict stratum barrier (`rank dep < rank p`), making same-stratum monotone positive cycles (e.g. redundant routing ring `A <-> B` with `Count(1, [Bindings(link_a), Bindings(link_b)])`) unstratifiable, and forces static / TOML-driven systems (`verft`/`ivaldi`) to invent an external `Cond` AST. |

**Two-Part Proof that `Obs` and `Cond` Must Stay Distinct**:
1. **Optional / Zero-Tolerant Reads (`Spec::Derived`)**: A passive monitor `+LoadReport(sum_watts)` or optional additive input (`solar_watts`) must read an observation even when its cardinality is `0`. A boolean condition `Cond` cannot declare a zero-tolerant read without synthetic tautologies (`Count(1, [o]) ∨ ¬Count(1, [o])`), which directly contradict tight dead-branch / phantom-edge pruning (`k = 0` emits 0 edges!).
2. **The `2 + 0 ≥ 2` Compositionality Trap**: `Obs::Bindings(q)` is **cardinal** ($0, 1, 2, \dots$), whereas `Cond` is **boolean** ($0 \mid 1$). If raw `Bindings` lived inside boolean `AtLeast(k, ...)`, then `all([Bindings(u1), Bindings(u2)])` (= `AtLeast(2, [Bindings(u1), Bindings(u2)])`) would silently evaluate to `true` when `u1` has `2` partners and `u2` has `0`, and double negation `!!Bindings(u)` would clamp `2 -> 1`. Keeping `Count(k, [Obs...])` as the exact cardinal-to-boolean threshold bridge preserves both exact multi-channel sums (`Count(2, [Bindings(primary), Bindings(backup)])`) and exact boolean composition (`AtLeast(2, [Count(1, [Bindings(u1)]), Count(1, [Bindings(u2)])])`).

### Axis D3 — Promise Tuple & Unified `Spec`
- **D3-a (Selected)**: Exact Bergstra–Burgess 4-tuple `⟨promiser, target, body, scope⟩` + `id`, with 3-variant `Spec<P, T, R = Infallible> = Fixed(T) | Conditional { value: T, cond: Cond<P> } | Derived { obs: BTreeSet<Obs<P>>, rule: R }`.
  - Zero overlap between `Cond` and `Obs` on the same promise (`Fixed`: neither; `Conditional`: `Cond` only; `Derived`: `Obs` only).
  - By-construction Rust ergonomics: `Promise::offer_when` / `accept_when` for rule-bearing systems (`R != Infallible`) prevent silently dropping `.when(...)` on a `Derived` promise, while static systems (`R = Infallible`) retain total `.when(cond)` (exhaustive empty match on `Infallible`).

### Axis D4 — Visibility Scope `σ`
- **D4-a (Selected)**: `Scope<A> = Scope::Default | Scope::Explicit(AgentSet<A>)` where `Default` means `target ∪ {promiser}`. Preserves Bergstra–Burgess silent listeners and Complete Information checks with zero `BTreeSet` cloning in the common case.

### Axis D5 — Opaque-Chamber Characterization
- **D5-a (Selected)**: Under `ValidForest h agents` (`parent_mem`, `acyclic`, `bounded` — enforced by construction in Rust `Hierarchy::contain`), define `chamber(x)` as the nearest strict opaque ancestor of `x`. Then:
  $$\text{noOpaqueWall}(a, b) \iff \text{chamber}(a) = \text{chamber}(b) \lor \text{chamber}(a) = \text{some}(b) \lor \text{chamber}(b) = \text{some}(a)$$
  Proved mechanically in Lean 4 (`noOpaqueWall_iff_sameChamberOrBorder`) and cached as `Hierarchy::chamber_map()` for $O(1)$ boundary checks.

---

## 3. Free Performance Wins Built Into the v0.5 Theory (Setting Up Phase 2)

Without complicating the mathematical kernel or adding compilation stages yet, v0.5's cleaner algebra delivers five structural performance wins for free:
1. $O(|\text{opaque}| \cdot \text{depth}) \to O(1)$ wall checks via `chamber_map()` (3 comparisons).
2. Zero `Cond` storage, zero `Vec`, and zero Jacobi iterations for unconditional `Spec::Fixed` promises; single-pass evaluation for `Spec::Derived`.
3. Zero `BTreeSet` cloning on `Scope::Default`.
4. Tight zero-phantom-edge `condDeps` shrinking stratification SCCs and light cones `J⁻`.
5. Flat leaf slice shape `Cond::Count(k, [Obs...])` directly prepares Phase 2 research into `no_alloc` / static-slice `const` representations and metaprogramming codegen.
