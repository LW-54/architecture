---
id: ADR-0022
title: Baugr v0.5 Unified Minimal Theory — 2-Atom Obs, Flat Counting Cond, 4-Tuple Unified Spec, Scopes, and O(1) Opaque Chambers
type: adr
status: accepted
created: 2026-11-27
updated: 2026-11-27
domain: foundations
tags: [adr, baugr, promise-theory, minimal-theory, obs, cond, opaque-chambers, lean4, rust]
rfd: null
assumptions: []
supersedes: []
superseded_by: null
summary: Amends ADR-0021 (baugr v0.5.0 @ ececfa6) following a first-principles mathematical minimality audit (RES-0030) and hermetic verification (EXP-0023): (1) collapses 4+4 duplicated local atoms into 2 irreducible Obs primitives (Obs::Promise via reflexive boundary, Obs::Bindings via polarity dispatch eliminating WrongPolarity by construction), (2) keeps Obs distinct from Cond and flattens Cond to 3 non-mutual variants (Count(k, Vec<Obs>), AtLeast(k, Vec<Cond>), Not(Box<Cond>)) enabling multi-channel additive quorums and zero-phantom-edge condDeps on trivial k=0/k>max bounds, (3) restores exact Bergstra-Burgess 4-tuple promises (+ id) with unified 3-variant Spec (Fixed, Conditional, Derived) eliminating Cond/Obs duplication, (4) introduces Scope::Default | Scope::Explicit preserving silent listeners with zero clone overhead, and (5) adopts the Lean-proved O(1) Opaque-Chamber Equivalence Theorem (31/31 zero-sorryAx theorems, 500/500 DRT in 0.21s, 7/7 checks GREEN).
---

<!-- abstract:start -->
## Executive Abstract

Amends [`ADR-0021`](ADR-0021-baugr-v04-pure-symmetric-conditions-and-law-removal.md) (`baugr` v0.5.0, commit `ececfa6`), locking five user-ratified first-principles theory unifications from [`RES-0030`](../research/RES-0030-baugr-v05-first-principles-theory-unification.md) and verified in [`EXP-0023`](../experiments/EXP-0023-baugr-v05-minimal-theory-31-theorems-and-drt.md):
1. **`D1-a` — Two Irreducible `Obs<P>` Primitives**: `Obs::Promise(P)` (intrinsic state within reflexive visible boundary `inBoundary`, cardinality `0..=1`) and `Obs::Bindings(P)` (visible kept opposite-polarity bindings of `me`'s own promise, cardinality `0..∞`). Eliminates `WrongPolarity` by construction.
2. **`O1` — Distinct `Obs` + Flat 3-Variant Counting `Cond<P>`**: `Cond::Count(usize, Vec<Obs<P>>)`, `Cond::AtLeast(usize, Vec<Cond<P>>)`, `Cond::Not(Box<Cond<P>>)`. Avoids optional-read and `2+0 >= 2` compositionality traps while enabling multi-channel additive quorums and tight zero-phantom-edge `condDeps` on trivial `k = 0` / `k > max` thresholds.
3. **`D3-a` — Exact 4-Tuple Promise + Unified 3-Variant `Spec`**: Drops separate `Promise.cond`; unifies `Spec = Fixed(T) | Conditional { value, cond } | Derived { obs, rule }` inside `Body<Spec<O>, Spec<U>>`, eliminating `Cond`/`Obs` duplication while keeping by-construction `offer_when`/`accept_when` (and total `.when` on static `R = Infallible`).
4. **`D4-a` — `Scope::Default | Scope::Explicit`**: Preserves Bergstra–Burgess silent listeners and Complete Information without cloning `target` on default scopes.
5. **`D5-a` — $O(1)$ Opaque-Chamber Theorem**: Machine-checked constructively in Lean 4 (`noOpaqueWall_iff_sameChamberOrBorder`, **31/31** theorems `0 sorryAx`), accelerating boundary queries via `Hierarchy::chamber_map()` and verified across **500/500** DRT (`0.21 s`, `0` divergences) and **7/7** hermetic Nix flake checks.
<!-- abstract:end -->

# ADR-0022: `baugr` v0.5 Unified Minimal Theory & Opaque Chambers

## 1. Context & Design Decisions Ratified

Following the removal of the external `law/` module in `ADR-0021`, we paused performance engineering to finalize `baugr`'s underlying mathematical calculus from first principles (`RES-0030`). Every component of the promise tuple, local observation grammar, condition algebra, scope representation, and opaque-wall predicate was audited via Zwicky GMA and verified in standalone Lean 4 and Rust prototypes before ratification:

| Decision | Ratified Choice | Key Structural Invariant / Guarantee |
| :---: | :--- | :--- |
| **`D1-a`** | 2-variant `Obs<P> = Promise(P) \| Bindings(P)` | Unifies `Self`/`Interior` via reflexive `inBoundary` and `Assisted`/`Accepted` via automatic polarity dispatch (`WrongPolarity` unrepresentable). |
| **`O1`** | Keep `Obs` distinct; flat 3-variant `Cond<P> = Count \| AtLeast \| Not` | Preserves zero-tolerant `Derived` reads and avoids the `2+0 >= 2` compositionality trap; enables multi-channel additive quorums and tight zero-phantom-edge `condDeps`. |
| **`D3-a`** | 4-tuple `Promise` (+ `id`) with unified 3-variant `Spec` (`Fixed`, `Conditional`, `Derived`) | Eliminates `Cond`/`Obs` duplication on derived promises; zero condition/Jacobi overhead on `Fixed`; preserves positive same-stratum routing rings on `Conditional`. |
| **`D4-a`** | `Scope<A> = Default \| Explicit(AgentSet<A>)` | Preserves Bergstra–Burgess witness/auditor scopes (`Default` = `target ∪ {promiser}`) without default `BTreeSet` cloning. |
| **`D5-a`** | Opaque-Chamber Equivalence (`chamber(x)`) | Proved constructively in Lean 4 (`ValidForest -> noOpaqueWall_iff_sameChamberOrBorder`), cutting wall checks from $O(\|O\| \cdot \text{depth})$ to $O(1)$ (3 comparisons). |

---

## 2. Kernel Polish Bundled in `ececfa6`

Alongside the 5 ratified theory decisions, all clean kernel-hygiene findings from `RES-0029` were folded cleanly into `ececfa6`:
- Deleted orphaned `staticMaxBindings` in Lean 4.
- Added `#[derive(Copy)]` on `Body<O, U>`, `Cond::never()`, `IntoIterator` on `Cond::{count, at_least, all, any}`, and `Borrow<Q>` lookups across `Hierarchy`, `PromiseSystem`, `SstGraph`, and `directory_of`.
- Fixed cascading false-positive `IncompleteInfoWarning` on invalid dependency references and eliminated double-cloning in `SstGraph::reachable_along`.
- Proved `lookupTbl_evalStratifiedTbl_eq` in `Baugr/Oracle/Main.lean`, locking the fast tabulated DRT oracle (`0.21 s` for 500 cases) extensionally to `Baugr.evalStratified`.

---

## 3. Verification & Consequences

- **Verification (`EXP-0023`)**: `nix flake check -L /home/lw/workspace/baugr` passes **7/7** hermetic checks (`fmt`, `clippy`, `doc`, `test`, `lean-audit` 31/31 theorems `0 sorryAx`, `drt` 500/500 `0` divergences in `0.21 s`, visually verified 15-page `paper`).
- **Next Phase (Performance & Zero-Heap Ergonomics)**: With `baugr`'s mathematical theory now minimal and sealed at v0.5.0, Phase 2 can cleanly investigate `no_alloc` / static-slice representations, `rustc`/LLVM compile-time optimization, and optional metaprogramming codegen without changing the ratified mathematical semantics.
