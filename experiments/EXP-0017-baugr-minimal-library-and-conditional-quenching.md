---
id: EXP-0017
title: Baugr Ground-Up Minimal Library Prototype — Conditional Quenching, Generic Binding Laws & SST Light-Cone Soundness Proof
type: experiment
status: completed
created: 2026-11-26
updated: 2026-11-26
domain: foundations
tags: [experiment, baugr, lean4, rust, conditional-promises, semantic-spacetime, scope-law, resource-monoid]
summary: Empirical Lean 4 and Rust scratch prototypes validating Baugr's ground-up minimal library design: zero AttrExpr, Law 4 assisted quenching, stratified fallback, pluggable ScopeLaws + ResourceMonoid across two unrelated domains, and a 0-sorryAx Lean 4 proof unifying conditional quenching with Semantic Spacetime reverse light cones.
---

<!-- abstract:start -->
## Executive Abstract

Empirical Lean 4.35 and Rust prototypes validating the ground-up redesign of [`baugr`](../../baugr/) (`RES-0026`) before touching production code:
- **Lean 4 Prototype (`exp_baugr_core.lean`, `0` warnings, `0 sorryAx`)**: Mechanically proved `quenchStep_mono`, `quenchedOffers_mono`, `cyclic_conditional_never_quenches` (`A: +x|y`, `B: +y|x` yields `[]`), DR chain quenching/unquenching, and the crown-jewel unification theorem **`perturbation_contained_in_reverse_cone`** (an assessment failure at offer `x` can NEVER alter the quenched status of any offer outside `x`'s SST causal reverse cone!) — all over arbitrary native predicates `B → Bool` with **zero `AttrExpr`** and **zero `Mathlib`**.
- **Rust Prototype (`exp_baugr_rust.rs`, zero external crates, zero `unsafe`)**: Exercised pluggable `ScopeLaw`s + `ResourceMonoid` + stratified conditional quenching (`Require` + `Unless`) across two unrelated domains: (1) an electrical microgrid where battery backup (`+battery | ¬grid`) automatically activates when utility power fails while preserving a 150 kW hospital budget, and (2) a distributed cluster checking `Quorum(2)` distinct promisers, partitioned ingress, and a custom unique-TCP-port disjointness law.
- **Key Empirical Ergonomics Finding**: Putting `Box<dyn Fn(&B) -> bool>` directly inside `Use<B>` forced a string-ID lookup (`if u.id == "hospital-need"`) for budget demands and broke `Clone`/`Eq`/`Debug`. Separating `(Offer<K, O>, Use<K, U>)` with a pure `accepts(&U, &O) -> bool` trait/function eliminates both closures and `AttrExpr` cleanly!
<!-- abstract:end -->

# EXP-0017 — Baugr Ground-Up Minimal Library & Conditional Quenching Prototype

## 1. Lean 4 Formalization Results (`0` Warnings, `0 sorryAx`)

Executed under pinned Lean 4 (`nix develop /home/lw/workspace/baugr#formal --command lean ...`):

| Theorem | Axioms Used | Significance |
| :--- | :--- | :--- |
| `quenchStep_mono` | `[propext, Quot.sound]` | Monotonicity of conditional quenching operator $T_\alpha$ in both active set and assessment (Knaster–Tarski foundation). |
| `quenchedOffers_mono` | `[propext, Quot.sound]` | Monotonicity of iterated `lfp` quenching: failing an offer can never spuriously activate a positive conditional offer. |
| **`perturbation_contained_in_reverse_cone`** | **`[propext, Quot.sound]`** | **Unifies Promise Theory + Conditional Quenching + SST $\gamma(3,4)$**: flipping assessment $\alpha(x)$ leaves every offer $y \notin \text{InReverseCone}(s, x)$ strictly unchanged! |
| `cyclic_conditional_never_quenches` | *(none — kernel `decide`)* | Circular promises `A: +x|y`, `B: +y|x` evaluate to `[]` under `lfp` (no circular self-justification). |
| `dr_chain_quenches_when_usb_kept` / `_broken` | *(none — kernel `decide`)* | Grounded chain `usb -> sops -> vault` quenches cleanly when `usb` is kept and collapses cleanly to `[]` when `usb` fails. |

## 2. Rust Prototype Results (Two Unrelated Domains, Zero Dependencies)

Compiled & executed with `rustc -O`:
- **Domain 1 — Autonomous Electrical Microgrid**:
  - Normal operation (`grid-main` kept): `grid-main` active, `battery-backup` (`Unless(grid)`) dormant, hospital 150 kW $\le$ 500 kW satisfied.
  - Grid outage (`grid-main` broken): `battery-backup` automatically quenches, `resolve` rebinds `hospital-need` to `battery-backup`, budget 150 kW $\le$ 200 kW still satisfied!
  - Double blackout: both `law_budget` and `law_quorum(1)` report structured failures.
- **Domain 2 — Distributed Service Cluster**:
  - `law_quorum(2)` verified 2 distinct promisers (`node-1`, `node-2`).
  - `law_partition` verified disjoint public/mesh ingress coverage.
  - Custom 4-line `law_disjoint` caught port `8080` collision between `route-a` and `route-b` — impossible under v0.1.0's closed 4-cardinality enum!

## 3. Crucial Ergonomics Lesson Caught Empirically

Putting `accepts: Box<dyn Fn(&B) -> bool>` on `Use<B>` caused two immediate warts:
1. `Use<B>` carried no typed demand payload, forcing `if u.id == "hospital-need" { 150 }` inside `law_budget`.
2. `Box<dyn Fn>` prevents `Clone`, `Debug`, `PartialEq`, `Eq`, and `no_std`.

**Fix validated in `RES-0026`**: Parameterize promises by `(Offer<K, O>, Use<K, U>)` with a pure native domain function/trait `fn accepts(u: &U, o: &O) -> bool` — zero closures, zero `AttrExpr`, full `Clone`/`Debug`/`Eq`, and 1:1 Lean 4 isomorphism!
