---
id: RES-0028
title: Comparative Landscape Survey of Baugr Against Promise Theory, Contract, Datalog, and Graph Formalisms
type: research
status: active
created: 2026-11-27
updated: 2026-11-27
domain: foundations
tags: [baugr, comparative-analysis, promise-theory, semantic-spacetime, assume-guarantee, datalog, alloy, catlab]
summary: Empirical comparative survey positioning baugr v0.2 against Mark Burgess's SSTorytime/CFEngine, Cisco OpFlex, Assume-Guarantee Contracts (Benveniste/Pacti), Stratified Datalog/ASP (Souffle/Clingo/Hydro/AFP), Alloy/TLA+/Quint, and Catlab C-sets, identifying exact overlaps, rival strengths, and baugr's unique verified niche.
---

<!-- abstract:start -->
## Executive Abstract

Empirically compares `baugr` v0.2 against existing implementations and adjacent formalisms across five ecosystems: (1) **Promise Theory & SST tooling** (`markburgess/SSTorytime`, `CFEngine`, `OpFlex`, crates.io async-promise crates), (2) **Assume-Guarantee Contracts** (Benveniste et al., `Pacti`), (3) **Stratified Datalog & ASP** (`Soufflé`, `Clingo`, `Dedalus`/`Hydro`, Isabelle AFP Stratified Datalog, Lean `CertifyingDatalog`), (4) **Relational & Temporal Modelers** (`Alloy`, `TLA+`/`Quint`, Lean `Lentil`/`Leslie`), and (5) **Categorical Graph Frameworks** (`Catlab.jl` C-Sets). **Finding**: No existing library or proof-assistant formalization unifies Bergstra–Burgess Promise Theory with strict $\gamma(3,4)$ Semantic Spacetime in a machine-checked kernel. Each neighboring tool dominates a distinct engineering niche (continuous CPS synthesis in `Pacti`, million-tuple analytics in `Soufflé`, search/ASP in `Clingo`, human N4L knowledge graphs in `SSTorytime`, temporal trace checking in `TLA+`/`Quint`); `baugr` uniquely occupies the minimal, `#![no_std]` formally verified *autonomy-enforcing coordination + causal-geometry* kernel.
<!-- abstract:end -->

# RES-0028: Comparative Landscape of `baugr` v0.2

## 1. Landscape Matrix

| System / Formalism | Primary Purpose | Voluntary Polarity (`+`/`-`) & Autonomy | Observer-Local Subjectivity $\alpha_a(\pi)$ | Opaque Superagents | Semantic Spacetime $\gamma(3,4)$ | Machine-Checked Proofs | Where It Beats `baugr` |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **`baugr` v0.2** | Formally verified PT + SST $\gamma(3,4)$ `#![no_std]` library | **Yes (T4)** | **Yes (T6)** | **Yes (T7)** | **Yes (T5)** | **Lean 4 (29 thms, 0 `sorryAx`) + DRT** | Minimal zero-dep verified algebraic kernel |
| **Mark Burgess `SSTorytime` / `N4L`** (Go/PG) | Human narrative & knowledge graph database | No (graph only) | No | Partial (`+C` links) | **Yes** (relaxed) | No | Full N4L text authoring, PostgreSQL persistence, fuzzy/NLP graph search |
| **`CFEngine` (`cf-promises`)** | Linux configuration management convergence | Yes (domain-specific) | Local host only | Bundles (non-formal) | No | No | Battle-tested OS convergence runtime across millions of hosts |
| **Cisco `OpFlex`** | SDN policy control protocol | Intent-inspired | No | Policy groups | No | No | Production wire protocol for network fabric controllers |
| **Assume-Guarantee Contracts (`Benveniste` / `Pacti`)** | Compositional CPS & hardware/software verification | No (global $A \Rightarrow G$ obligations) | No | Hierarchical composition $\otimes$ | No | Algebraic + polyhedral solvers | Continuous/hybrid dynamical systems, polyhedral synthesis, quotient & refinement |
| **Stratified Datalog (`Soufflé`, `Dedalus`/`Hydro`, AFP)** | High-speed relational inference & distributed compilation | No (unrestricted rules) | Must hand-encode | Must hand-encode | No | AFP Isabelle / Lean `CertifyingDatalog` (for raw Datalog) | Million-tuple C++ speed (`Soufflé`), distributed runtime codegen (`Hydro`) |
| **Answer Set Programming (`Clingo`)** | Non-monotonic constraint solving & optimization | No | Must hand-encode | Must hand-encode | No | No | Handles unstratified negative cycles (multiple stable models) & NP optimization |
| **`Alloy` (Relational Logic)** | Bounded SAT counterexample exploration | No | Must hand-encode | Must hand-encode | No | Bounded SAT only | Instant automatic counterexample search over arbitrary relational models |
| **`TLA+` / `Quint` / Lean `Lentil`/`Leslie`** | Temporal state-machine & distributed protocol verification | No | Models explicit messages | Action scoping | No | Exhaustive model check / Lean proofs | Multi-step temporal liveness, fairness, asynchronous interleavings |
| **`Catlab.jl` (C-Sets)** | Applied category theory for schemas, Petri nets, wiring | No | No | Operads / structured cospans | Encodable as a schema | No (Julia library) | General categorical data migrations, double-pushout rewriting, ODEs |

## 2. Key Structural Contrasts

### 2.1 vs. Mark Burgess's `SSTorytime` & `CFEngine`
- `markburgess/SSTorytime` (superseding `markburgess/SemanticSpaceTime`) realizes Semantic Spacetime as a PostgreSQL-backed story/knowledge graph with the N4L plain-text authoring language. It focuses on *knowledge representation and human graph exploration* rather than conditional promise quenching, observer-local assessment, or interactive theorem proving.
- `CFEngine` pioneered Promise Theory in production OS management (`cf-promises`), but its semantics are inseparable from host configuration promises and are not exposed as a domain-agnostic verified library.
- Existing `crates.io` crates with "promise" in their names (`poll-promise`, `promises`, `promisery`) implement JavaScript/async futures — completely unrelated to Bergstra–Burgess Promise Theory.

### 2.2 vs. Assume-Guarantee Contracts (Benveniste et al., `Pacti`)
- Assume-Guarantee Contracts $C = (A, G)$ are the closest formal-methods relative to conditional promises (`+b | -c`). Both achieve modular reasoning without global state-space explosion.
- However, A/G contracts assume a **single objective shared environment** and compose components via **obligations and refinement** (if $A$ holds, $G$ is guaranteed). Promise Theory rejects obligation in favor of **voluntary bilateral alignment** (`+b` offer + `-b` acceptance with mutual-information overlap $b_1 \cap b_2$) and **observer-subjective assessment** $\alpha_a(\pi)$ (two observers can legitimately disagree on whether a promise is kept during a partition). Conversely, `Pacti` solves continuous polyhedral control problems and computes algebraic contract quotients that lie outside `baugr`'s discrete coordination scope.

### 2.3 vs. Stratified Datalog (`Soufflé`, `Clingo`, `Hydro`, Isabelle AFP)
- Operationally, `baugr`'s stratified quenching fixed point *is* an instance of Apt–Blair–Walker stratified logic programming (formalized in general for raw Datalog in Isabelle/HOL AFP by Schlichtkrull, Hansen, & Nielson 2024 and explored in Lean via `CertifyingDatalog`).
- The crucial difference is **grammatical discipline**: raw Datalog allows any rule to inspect any tuple globally, breaking autonomy and superagent boundaries. `baugr` *restricts* conditions to four autonomy-grounded local atoms (`SelfPromise`, `Assisted`, `Accepted`, `Interior`), turning Autonomy (T4), Opaque Non-Piercing (T7), and Reverse Light-Cone Perturbation Containment (T6) into **universal theorems** that hold for *every* expressible system without per-model proof effort.
- Where unstratified negative cycles (multiple stable equilibria) or million-fact analytical joins are required, `Clingo` and `Soufflé` remain strictly superior.

### 2.4 vs. Temporal & Relational Modelers (`TLA+`, `Quint`, `Alloy`)
- `baugr` models *quasi-static voluntary intent, conditional activation, and causal geometry* at any observer-local assessment snapshot $\alpha$. It does **not** verify multi-step asynchronous message interleavings, network partitions over time, or temporal liveness — that is where `TLA+` and `Quint` shine (and why the broader ecosystem pairs `baugr` at L0 with `Quint/TLC` at L1).
- `Alloy` excels at rapid bounded counterexample finding during design; `baugr`'s Lean 4 proofs establish universal theorems valid for *all* finite graphs of arbitrary size.

## 3. Conclusion: `baugr`'s Distinct Niche
No prior library combines: (a) a zero-dependency `#![no_std]` implementation of Bergstra–Burgess conditional Promise Theory and strict $\gamma(3,4)$ Semantic Spacetime, (b) 29 zero-`sorryAx` zero-`Mathlib` Lean 4 theorems unifying operational quenching with causal spacetime geometry (including Apt–Blair–Walker stratification independence proved via SST light cones), and (c) Cedar-VGD differential randomized testing with an oracle-verified stratification checker locking the Rust engine bit-for-bit to Lean 4.
