---
id: ADR-0025
title: Baugr v0.8 Bilateral Promise Law, Conditional Promise Enforcement, and Clean Target/Scope Separation
type: adr
status: accepted
created: 2026-11-28
updated: 2026-11-28
domain: foundations
tags: [adr, baugr, promise-theory, bilateral-binding, polarity, target, scope, lean4, rust]
rfd: null
assumptions: []
supersedes: []
superseded_by: null
summary: Amends ADR-0024 (baugr v0.8.0 @ 7a280d9, EXP-0026): mechanically enforces Bergstra-Burgess Promise Theory's Bilateral Promise Law (canDepend) in both Rust and Lean 4 so Polarity::{Plus, Minus} and target are real kernel laws rather than advisory conventions. Cross-agent causal dependencies now require canObserve(scope, noOpaqueWall) AND either inBoundary (own promise / superagent interior emergence per Burgess Lemma L1975) OR bilateralBinding (opposite polarities + mutual target). Strengthens Lean 4 Law I with two non-tautological [propext]-only theorems (autonomy_unaccepted_offer_inert & autonomy_untargeted_imposition_inert, 27/27 zero-sorryAx theorems total), keeps PromiseGraph snapshot-pure and baugr strictly L0-core, adds ergonomic .with_scope(BTreeSet<A>) defaulting scope = target, and passes 500/500 non-boolean DRT in 0.35s (0 divergences) and 7/7 hermetic Nix flake checks.
---

<!-- abstract:start -->
## Executive Abstract

Amends [`ADR-0024`](ADR-0024-baugr-v07-concrete-open-body-promise-and-handles.md) (`baugr` v0.8.0, commit `7a280d9`, verified in [`EXP-0026`](../experiments/EXP-0026-baugr-v08-bilateral-law-27-theorems-and-drt.md)), closing the primary-paper audit finding that v0.6–v0.7 left `polarity` and `target` unenforced inside Lean 4 and `deps`:
1. **Bilateral Promise Law (`canDepend`)**: Splits epistemic observation (`canObserve = inScope && noOpaqueWall`) from operational causal binding (`canDepend`): cross-agent dependencies require `d != p ∧ canObserve` **and** either `inBoundary(a, b)` (`a == b` or visible containing superagent `a ≺⁺ b`, Burgess Lemma L1975) or `bilateralBinding(p, d)` (`polarity p != polarity d ∧ a ∈ target d ∧ b ∈ target p`).
2. **True Non-Coercion & Target Enforcement (27/27 Lean 4 Theorems, `0 sorryAx`)**: Adds two non-tautological `[propext]`-only theorems in `Baugr/Thm/Autonomy.lean` holding even when `observes = fun _ _ => true`: `autonomy_unaccepted_offer_inert` (external same-polarity impositions are unconditionally inert, enforcing the Conditional Promise Law `+b | -c`) and `autonomy_untargeted_imposition_inert` (external promises lacking mutual `target` are unconditionally inert, blocking `scope \ target` hijacks while preserving passive auditing via `can_observe`).
3. **Snapshot Purity, L0 Discipline & Ergonomics**: Keeps `PromiseGraph` snapshot-pure (no fragile in-place mutation), keeps `baugr` strictly L0-core (declarative TOML/Nix and cross-device wire protocols stay in L1 `verft`), and simplifies `Promise::fixed`/`Promise::new` to default `scope = target.clone()` with plain `.with_scope(BTreeSet<A>)`.
<!-- abstract:end -->

# ADR-0025: `baugr` v0.8 Bilateral Promise Law & Target Enforcement

## 1. Theoretical Motivation (Bergstra–Burgess Primary-Paper Audit)

Auditing v0.7 against the seven Bergstra & Burgess papers (`RES-0027` — `0810.3294v5`, `1401.3381v1`, `1411.5563`, `1505.01716v1`, `2606.08552v1`) showed that `polarity` and `target` were never inspected by `deps` or any Lean 4 theorem. Consequently, `+` offers could silently depend directly on external `+` offers without declaring `-` acceptances (violating the Conditional Promise Law), and passive listeners in `scope \ target` could hijack bindings addressed to other agents if an `observes` closure forgot a target check.

Enforcing one 2-line predicate in both `lean/Baugr/Promise.lean` and `src/promise/mod.rs` resolves both gaps with zero DSL bloat:
```lean
def canDepend (g : PromiseGraph A P B V) (p d : P) : Bool :=
  (d != p) && canObserve g (g.promiser p) d &&
    (inBoundary g (g.promiser p) (g.promiser d) || bilateralBinding g p d)
```

---

## 2. Practical Impact & Architectural Boundaries Locked

- **Every field of `PromiseGraph` is now mathematically load-bearing**: `scope` governs epistemic visibility (`can_observe`, $\alpha$, Complete Information, passive auditing); `target` + `Polarity` govern bilateral operational binding (`can_depend`).
- **Cleaner user code**: `observes` closures drop repetitive polarity/target boilerplate (`|other| other.body_is::<PowerRequest>()`), and `microgrid.rs` / `tenancy.rs` realize true Conditional Promise Law (`-sense_mains`, `-recv_reqs` declared once, feeding `+priority_grant` / `+exclusive_grant`).
- **Snapshot purity & L0 scope ratified**: No fragile in-place `replace_promise` mutation on `PromiseGraph`; `baugr` remains the pure L0 mathematical/Rust/Lean core while L1 `verft` owns declarative TOML/Nix schemas and multi-device wire protocols.

---

## 3. Verification (`EXP-0026`)

- `nix flake check -L /home/lw/workspace/baugr`: **7/7** hermetic checks PASS (`fmt`, `clippy`, `doc`, `test` `8/8` + `0.07 s` property test + `3/3` doctests, `lean-audit` **`27/27` `0 sorryAx`**, `drt` `500/500` bilateral + non-boolean `V = usize` in `0.35 s` with `0` divergences, visually verified 14-page `paper`), plus `alejandra --check` and all 3 examples (`microgrid`, `raft`, `tenancy`).
