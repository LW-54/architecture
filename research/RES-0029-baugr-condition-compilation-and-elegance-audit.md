---
id: RES-0029
title: Baugr Condition Partial Evaluation, Staged Compilation, O(1) Opaque Chambers, and Full-Kernel Elegance Audit
type: research
status: active
created: 2026-11-27
updated: 2026-11-27
domain: foundations
tags: [baugr, partial-evaluation, compilers, semi-naive, datalog, threshold-gates, elegance, audit]
summary: Deep research, line-by-line audit of all 8 Rust and 9 Lean 4 files in baugr 0.4.0 (0d2673e), and Zwicky GMA design-space exploration covering (1) why rustc cannot optimize heap-allocated runtime Cond<P> ASTs without staged system compilation, (2) a new O(1) nearest-opaque-ancestor graph theorem replacing O(|opaque|*depth) wall checks, (3) 4 compilation architectures (V0..V4) benchmarked in EXP-0022 yielding 1.4x-137x one-shot and 255x-3,793x sweep speedups (with pure compile-time PE delivering 1.8x-5.4x additional speedup and 6x-10x AST compression), and (4) 8 concrete elegance/oversight findings across promise, spacetime, projection, and lean/.
---

<!-- abstract:start -->
## Executive Abstract

Conducts a complete line-by-line audit of `baugr` v0.4.0 (`0d2673e`) alongside literature synthesis (First Futamura Projection / staged partial evaluation, Soufflé semi-naive dense evaluation, AWS Cedar Lean-verified compilation, monotone $k$-of-$n$ threshold NNF) and empirical prototyping ([`EXP-0022`](../experiments/EXP-0022-baugr-condition-partial-evaluation-and-dense-bench.md)):
1. **Why `rustc`/LLVM Cannot Optimize `Cond<P>` Alone**: `Cond<P>` is a runtime heap tree (`Vec`/`Box`) evaluated over dynamic `BTreeMap<P, ...>` lookups, opaque hierarchy traversals, and user `overlap()` calls. Meanwhile, **smart constructors on `Cond` are a trap**—eagerly folding `AtLeast(3, [typo]) -> False` destroys `sys.lint()` diagnostics.
2. **Staged Partial Evaluation (`CompiledSystem = sys.compile()?`)**: Separating Stage 1 (static topology + algebraic/topological `Cond` PE + NNF + worklist dead-promise pruning + single-pass dense Kosaraju) from Stage 2 (dense `Vec` semi-naive worklist + short-circuiting + zero-re-overlap on fixed pairs) delivers **`255×–3,793×`** speedup on repeated $\alpha$ sweeps, **`1.4×–137×`** speedup even on a single one-shot call, and **`1.8×–5.4×`** pure marginal speedup from compile-time PE alone (`6×–10×` AST shrink).
3. **New $O(1)$ Opaque-Chamber Theorem**: In any strict forest $\mathcal{H}$, $\text{noOpaqueWall}(a,b) \iff \text{opaqAbove}(a)=\text{opaqAbove}(b) \lor \text{opaqAbove}(a)=\text{some}(b) \lor \text{opaqAbove}(b)=\text{some}(a)$, reducing wall checks from $O(|\text{opaque}| \cdot \text{depth})$ to 3 integer comparisons (provable in Lean 4).
4. **8 Additional Elegance & Oversight Findings**: Orphaned `staticMaxBindings` in Lean, phantom causal edges on `min_providers == 0` / `AtLeast(0, _)` / `AtLeast(k > n, _)`, missing `#[derive(Copy)]` on `Body<O, U>`, `Cond::{all,any,at_least}` taking `Vec` instead of `IntoIterator`, missing `Cond::never()`, missing `Borrow<Q>` on `SstGraph` & `PromiseSystem` lookups, noisy cascading `IncompleteInfoWarning` on wrong-promiser refs, and double-cloning in `SstGraph::reachable_along`.
<!-- abstract:end -->

# RES-0029: Condition Partial Evaluation, Staged Compilation, and Full-Kernel Elegance Audit

## 1. Why `rustc` Cannot Optimize `Cond<P>` (and Why Smart Constructors Are a Trap)

In `baugr` `0d2673e`, `Cond<P>` is a heap-allocated recursive enum (`Vec<Cond<P>>`, `Box<Cond<P>>`) inside a `PromiseSystem` whose topology, hierarchy, and `CompatIndex` are assembled dynamically (often deserialized from TOML/JSON in `verft`/`ivaldi`). Because LLVM sees neither the runtime agent forest nor which `(offer, use)` pairs overlap:
- Every `sys.resolve(alpha)` call rebuilds `CompatIndex` in $O(|P|^2)$ with $O(|\text{opaque}| \cdot \text{depth})$ wall checks and `BTreeMap<P, Vec<P>>` allocations, re-runs `BTreeMap`-based Kosaraju SCC, and iterates a naive Jacobi loop (even carrying a dead `to_remove` branch despite monotone `stratumStep_mono`!).
- Inside `eval_cond`:
  1. `AtLeast(k, cs)` never short-circuits (`cs.iter().filter(...).count() >= k`).
  2. `Assisted` / `Accepted` evaluate `runtime_overlap` **before** `alpha(me, oid)`, never short-circuit when `matched >= min` or `matched + remaining < min`, and **re-run `algebra.overlap(ob, ub)` on every iteration even for fixed–fixed pairs** already verified statically in `CompatIndex`!
  3. Static structural checks (`exists`, `promiser == me`, `is_use`/`is_offer`, `visible_interior`, `no_opaque_wall`) repeat on every iteration of every $\alpha$ scenario.
- **Why NOT Rust type-level / `const` conditions or eager smart constructors?**
  - Type-level combinators (`And<A, Not<B>>`) break heterogeneous `PromiseSystem` storage without `Box<dyn ...>` (which defeats inlining) and cannot handle runtime-loaded TOML/JSON topologies.
  - Eager smart constructors on `Cond` (e.g., folding `AtLeast(5, [typo])` to `False` during construction) **blind `sys.lint()`**, hiding user typos, `UnsatisfiableMinCount`, `WrongPromiser`, and `OpaqueWallBlocked` diagnostics!
  - Separating **Stage 1 (`PromiseSystem` source AST for `lint()` / `project_sst()`)** from **Stage 2 (`sys.compile()? -> CompiledSystem` staged partial evaluation — First Futamura Projection)** keeps diagnostics 100% intact while reducing runtime evaluation strictly to what depends on $\alpha$.

## 2. Provably Sound Compile-Time Condition Partial Evaluation Rules

All rules below preserve `evalCond` bit-for-bit across every $\alpha$ (and are straightforward to prove in Lean 4 as `evalCond_simplify`):
1. **Exact Boolean & Threshold Identities + NNF**:
   - `AtLeast(0, _)` $\to \top$; `AtLeast(k, cs)` with $k > |cs|$ $\to \bot$; `AtLeast(1, [c])` $\to c$.
   - `Not(⊤) -> ⊥`, `Not(⊥) -> ⊤`, `Not(Not(c)) -> c`.
   - **Threshold De Morgan (NNF)**: $\neg \text{AtLeast}(k, [c_1, \dots, c_n]) \equiv \text{AtLeast}(n - k + 1, [\neg c_1, \dots, \neg c_n])$ — pushes every `Not` to leaves, eliminating all internal negation nodes at runtime!
   - Constant folding inside `AtLeast(k, cs)` (each `⊤` decrements `k`, each `⊥` drops; early exit to `⊤`/`⊥`).
   - Flattening `All`-in-`All` and `Any`-in-`Any`.
   - Deduplication & complementary-literal cancellation **strictly for `All` ($k=n$) and `Any` ($k=1$)** (`All([x, x]) -> x`, `All([x, !x]) -> ⊥`, `Any([x, !x]) -> ⊤`). *(Crucial soundness guard: NEVER naively deduplicate general $1 < k < n$ thresholds because $\text{AtLeast}(2, [x, x, y]) \equiv x \neq \text{AtLeast}(2, [x, y])$!)*
2. **Topology-Aware Partial Evaluation**:
   - Dangling / wrong-promiser / wrong-polarity / `OpaqueWallBlocked` atoms $\to \bot$.
   - `Assisted(u, 0)` / `Accepted(o, 0)` $\to$ `SelfPromise(u/o)` (no phantom partner scan).
   - Null-potent `Assisted`/`Accepted` (`candidates.len() < min`) $\to \bot$.
   - Pre-split candidate lists into `fixed_partners` (runtime checks ONLY `active[p] && alpha(me, p)`, zero `overlap()` call!) vs. `dyn_partners` (checks `overlap()` only when at least one endpoint is `Spec::Derived`).
3. **$O(|V|+|E|)$ Worklist Fixed-Point Propagation**:
   - Any promise simplifying to `Const(false)` is `statically_dead`: prune it from downstream atoms & partner lists (`Atom(dead) -> false`, `Not(Atom(dead)) -> true`).
   - Any `Spec::Fixed` promise simplifying to `Const(true)` is `always_quenched`: pre-seeded into `active`/`bodies` at $t=0$ with zero runtime condition check; references to it skip `active[q]` and check ONLY `alpha(me, q)`.
   - Optional extension: one optimistic upper-bound pass per stratum also detects unguarded dead positive cycles (`p1 | Self(p2)`, `p2 | Self(p1)`), folding them to `statically_dead` too!

## 3. New $O(1)$ Opaque-Chamber Theorem (Bonus Structural Elegance)

Let $\text{opaqAbove}(x) \in \text{Option}(A)$ be the **nearest strict opaque ancestor** of agent $x$ in an acyclic forest $\mathcal{H}$. Then for all $a, b \in A$:
$$\text{noOpaqueWall}(\mathcal{H}, a, b) \iff \text{opaqAbove}(a) = \text{opaqAbove}(b) \;\lor\; \text{opaqAbove}(a) = \text{some}(b) \;\lor\; \text{opaqAbove}(b) = \text{some}(a).$$
This collapses `no_opaque_wall` from $O(|\text{opaque}| \cdot \text{depth})$ to **$O(1)$** (3 integer comparisons) and gives a crisp geometric interpretation: opaque superagents partition the agent forest into equivalence-class **chambers**, with each opaque superagent serving as the unique boundary gate between its interior chamber `Some(s)` and exterior chamber `opaqAbove(s)`.

## 4. Zwicky GMA — Design Space Exploration for Condition Compilation & Evaluation

| Dimension | Option 1 (Minimal In-Place) | Option 2 (Hidden Internal Compilation) | Option 3 (Explicit `CompiledSystem` + `resolve_dense` / `Workspace` — **Pareto Optimal**) | Option 4 (Rust Proc-Macro / Typestate) |
| :--- | :--- | :--- | :--- | :--- |
| **API Surface** | Zero new public types (`sys.resolve()` only) | Zero new public types (`sys.resolve()` compiles internally every call) | Adds 1 clean type `CompiledSystem` (`sys.compile()?`) + `ResolvedView` / reusable `Workspace`; `sys.resolve(alpha)` delegates to `compile()?.resolve(alpha)`! | Heavy macro/generic DSL |
| **One-Shot Speed** | `~2–5×` faster (micro-opts only; still `O(P²)` BTreeMap + Jacobi) | **`1.4×–137×` faster** (1-pass dense compile + worklist!) | **`1.4×–137×` faster** (same single-pass dense compile!) | Fast, but fails on runtime TOML/JSON |
| **1,000-Sweep Speed** | `~2–5×` faster (rebuilds compat + Kosaraju 1,000×) | `1.4×–137×` faster (rebuilds plan 1,000×) | **`255×–3,793×` faster** (`0.21 µs` microgrid, `4.5–12 µs` for 300–421 promises!) | N/A for dynamic inputs |
| **`lint()` Integrity** | Preserved | Preserved | Preserved (`PromiseSystem` stays exact AST) | Broken / awkward |
| **Formal Verification** | Easy (no PE theorem needed) | Clean Lean `evalCond_simplify` + DRT | Clean Lean `evalCond_simplify` + `noOpaqueWall_chamber` + 500-case DRT locking `sys.resolve == plan.resolve == lean_oracle`! | Unverifiable in Lean |

**Empirical Key Surprise from [`EXP-0022`](../experiments/EXP-0022-baugr-condition-partial-evaluation-and-dense-bench.md)**:
On `W3` (300 promises), building the output `BTreeMap<String, Body>` + cloning `String` keys into `Resolved` took **`659 µs`** while the entire dense fixed-point evaluation took **`4.5 µs`** (`99.3%` was output-map allocation/cloning!). Therefore, exposing a lightweight `CompiledSystem` whose `resolve` returns a borrowed dense resolution handle (with `O(log |P|)` `is_quenched(&id)` / `offer(&id)` / `use_body(&id)` / lazy `bindings()` iterator AND `.into_resolved()` when an owned `Resolved` is desired) is where the massive **`255×–3,793×`** real-world speedup lives!

## 5. Eight Additional Elegance & Oversight Findings (Full-Kernel Audit)

1. **Orphaned `staticMaxBindings` in `lean/Baugr/Promise.lean` (lines 455–465)** + stale `+f(obs)` doc comments in `lean/Baugr/Promise.lean` (line 50) and `lean/Baugr/Oracle/Main.lean` (line 7).
2. **Phantom causal edges on degenerate bounds**: `Assisted(u, 0)`, `Accepted(o, 0)`, `AtLeast(0, cs)`, and `AtLeast(k > cs.len(), cs)` currently emit `+LeadsTo` edges in `condDeps`/`collect_cond_deps` even though their result is independent of those sub-terms (and can cause spurious `UnstratifiableCycle` rejections!).
3. **`Body<O, U>` missing `#[derive(Copy)]`**: Adding `Copy` alongside `Clone` makes small `Copy` offer/use payloads zero-clone automatically without affecting non-`Copy` payloads.
4. **`Cond::{all, any, at_least}` require `Vec<Self>`** whereas `Promise::derive_offer`/`derive_use` accept `impl IntoIterator<Item = ...>`: switching `Cond::{all, any, at_least}` to `impl IntoIterator<Item = Self>` eliminates `vec![...]` boilerplate everywhere (while remaining compatible with `Vec`).
5. **Missing `Cond::never()`**: `Cond::always()` (`AtLeast(0, [])`) exists, but its dual `Cond::never()` (`AtLeast(1, [])`) does not.
6. **Missing `Borrow<Q>` on `SstGraph` & `PromiseSystem` lookup methods**: `Resolved` and `LocalView` allow `r.offer("foo")` when `P = String`, whereas `SstGraph::{kind_of, forward_causal_cone, reverse_causal_cone, reachable_along}`, `PromiseSystem::{parent_of, is_strict_ancestor, members_of}`, and `directory_of` force callers to pass `&String` (requiring allocation on string-keyed graphs!).
7. **Cascading `IncompleteInfoWarning` on wrong-promiser refs**: `check_complete_information()` doesn't check `pdep.promiser == pr.promiser` before warning, so a `WrongPromiser` mistake produces noisy duplicate warnings.
8. **Double cloning in `SstGraph::reachable_along`**: BFS clones each node into both `visited` and `queue`; holding `&N` references during traversal cuts cloning in half.
