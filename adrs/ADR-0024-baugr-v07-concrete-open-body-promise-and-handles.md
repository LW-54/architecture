---
id: ADR-0024
title: Baugr v0.7 Concrete Open-Body Promise Type — Promise<A, B, V>, PromiseGraph<A, V>, Typed PromiseHandle<B>, and Local Optimization Path
type: adr
status: accepted
created: 2026-11-28
updated: 2026-11-28
domain: foundations
tags: [adr, baugr, promise-theory, concrete-promise, open-payloads, typed-handles, lean4, rust]
rfd: null
assumptions: []
supersedes: []
superseded_by: null
summary: Amends ADR-0023 (baugr v0.7.0 @ 267eb95, EXP-0025): replaces homogeneous trait Promise + PromiseGraph<P> (which forced domains into monolithic PromiseKind and domain Body enums) with the concrete open-body type Promise<A, B, V> (Promise::fixed / Promise::new) composed inside PromiseGraph<A, V>. Each promise is implemented completely independently with its own payload type B (zero PromiseKind enum, zero GridBody enum, cross-crate composition via other.body_is::<B>() and PromiseHandle<B> -> r.get(&h) -> Option<&B>), self-observation is excluded uniformly in both Rust and Lean 4 deps (d != p), PromiseGraph::merge preserves all typed handles losslessly via opaque PromiseId, and a concrete Phase 2 local optimization path (CompiledGraph dense arena plans, TypeId-bucketed discovery, monomorphized zero-heap no_alloc codegen) stays wide open behind the exact same 25 zero-sorryAx Lean 4 theorems and 500/500 non-boolean DRT (0.39s, 0 divergences, 7/7 checks GREEN).
---

<!-- abstract:start -->
## Executive Abstract

Amends [`ADR-0023`](ADR-0023-baugr-v06-trait-promise-f1-acyclic-and-zero-body-algebra.md) (`baugr` v0.7.0, commit `267eb95`, verified in [`EXP-0025`](../experiments/EXP-0025-baugr-v07-concrete-open-body-promise-and-drt.md)):
1. **Concrete `Promise<A, B, V>` Type (Not a Homogeneous Trait)**: Eliminates the monolithic `enum PromiseKind` and monolithic domain `enum Body` that `PromiseGraph<P: Promise>` forced on multi-promise domains. Every promise is built independently via `Promise::fixed` or `Promise::new` with its own payload type `B: Send + Sync + 'static`.
2. **Open-Body `PromiseGraph<A, V>` & Typed `PromiseHandle<B>`**: Heterogeneous promises (`DcPower`, `AcPower`, `PowerRequest`, `LocalDiesel`, `AuditSummary`) compose inside one `PromiseGraph<A, V>` with lossless `PromiseGraph::merge` (via opaque auto-minted `PromiseId`) and strongly typed `resolved.get(&handle) -> Option<&B>` (zero caller downcasting).
3. **Promise-Theory-Pure Observation**: Observers filter on *what is promised* (`other.body_is::<AcPower>()`) or exact identity (`other.is(&handle)`) via `PromiseRef<'_, A>`, and read typed payloads via `Observed::body::<B>()` — never leaking `dyn Any` in public signatures or coupling to internal promiser implementation classes. Both Rust and Lean 4 exclude trivial self-observation (`d != p`) in `deps`.
4. **Verified Phase 2 Optimization Path**: Opaque `PromiseId` and the internal `Fixed | Computed` split preserve a clean local optimization trajectory (`CompiledGraph` dense topological arena plans, `TypeId`-bucketed edge discovery, and compile-time zero-heap `no_alloc` specialization) strictly behind the same proved mathematical semantics (`25/25` Lean 4 theorems `0 sorryAx`, `500/500` non-boolean DRT in `0.39 s`, `7/7` Nix flake checks GREEN).
<!-- abstract:end -->

# ADR-0024: `baugr` v0.7 Concrete Open-Body `Promise<A, B, V>` Type

## 1. Context & Problem

In `baugr` v0.6.0 (`ADR-0023`), making `PromiseGraph<P: Promise>` parametric over a single concrete type `P` forced every multi-promise domain (e.g., `examples/microgrid.rs`, `examples/tenancy.rs`) to merge unrelated promises (`CellPower`, `PriorityGrant`, `DrawPower`, `ResidualDraw`, `FailoverDiesel`) into one central `enum PromiseKind` + one central `enum GridBody` + giant `match &self.kind` blocks inside `observes` and `eval` — blocking independent per-promise and cross-crate composition.

We evaluated three alternatives before ratifying Option 1:
1. **Option 1 (Ratified) — Concrete `struct Promise<A, B, V>` + Open-Body `PromiseGraph<A, V>`**: Eliminates *both* `enum PromiseKind` and `enum GridBody`; observers match promised payload types (`other.body_is::<AcPower>()`, matching Promise Theory encapsulation) or exact handles (`other.is(&h)`); `Promise::fixed` is a 1-liner with zero trait boilerplate; `PromiseHandle<B>` gives compile-time typed `r.get(&h) -> Option<&B>`.
2. **Option 2 (Rejected) — `trait Promise` + Erased `PromiseGraph<A, V>`**: Still requires internal type erasure and `PromiseRef`/`PromiseId`, while forcing ~15–20 LOC of struct + `impl Promise` boilerplate for every trivial fixed promise.
3. **Option 3 (Rejected) — Concrete `struct Promise<A, B, V>` + Shared-Body `PromiseGraph<A, B, V>`**: Still requires a central domain `enum GridBody` and leaves `observes` unable to filter by payload kind without inventing extra tags.

---

## 2. Verified Phase 2 Optimization Path

Because user ratification explicitly required a clear optimization path for Option 1, the v0.7.0 surface preserves four local optimization levers without changing the base mathematical semantics:
1. **Dense Pre-Compiled Plans (`CompiledGraph`)**: Pre-interns agents & promises into topological `u32` slots, pre-computes `deps[i]` once (eliminating per-sweep `observes`, `BTreeSet`, and `BTreeMap` lookups), and serves `Behavior::Fixed` payloads by reference.
2. **`TypeId`-Indexed Edge Discovery**: Buckets promises by `body_type_id` during compilation to avoid $O(|P|^2)$ scans.
3. **Compile-Time Zero-Heap Specialization (`no_alloc`)**: Static topologies can lower the exact same `Promise` specifications into monomorphized straight-line Rust with zero `Arc`/`dyn Any`/heap allocation, escaping to general `PromiseGraph<A, V>` only when runtime dynamism is required.
4. **Opaque `PromiseId`**: Keeping `PromiseId` private allows swapping internal representations cleanly without breaking callers.

---

## 3. Verification (`EXP-0025`)

- `nix flake check -L /home/lw/workspace/baugr`: **7/7** hermetic checks PASS (`fmt`, `clippy` `1.79 s`, `doc` `0.61 s`, `test` `7/7` + `0.09 s` property test + `3/3` doctests, `lean-audit` `25/25` `0 sorryAx`, `drt` `500/500` non-boolean in `0.39 s` with `0` divergences, visually verified 13-page `paper`), plus `alejandra --check` and all 3 modularized examples (`microgrid`, `raft`, `tenancy`).
