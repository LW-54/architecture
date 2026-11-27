---
id: ARCH-ASSUMPTIONS
title: Architectural Assumptions Ledger
type: ledger
status: active
created: 2026-11-23
updated: 2026-11-26
domain: foundations
tags: [assumptions, hypotheses, falsification, empiricism]
summary: Central living ledger tracking every explicit architectural assumption, its risk if false, falsification/validation method, and current epistemic status.
---

<!-- abstract:start -->
## Executive Abstract

This ledger tracks every non-trivial technical and architectural assumption underlying the `nixconf` redesign. Each entry records an immutable ID (`A-NNN`), explicit falsifiable statement, affected domain(s), blast radius if false, status (`unverified` | `experimenting` | `validated` | `falsified` | `retired`), and linked evidence (`AUD-*`, `RES-*`, `EXP-*`, `RFD-*`). Assumptions are **never deleted**; when falsified or retired, their verdict and lessons learned remain permanently recorded to prevent repeating dead ends.
<!-- abstract:end -->

# Architectural Assumptions Ledger

## Status Legend
- `unverified` — Stated explicitly, not yet empirically tested or researched in depth.
- `experimenting` — Active prototype, benchmark, or deep literature review underway.
- `validated` — Confirmed via empirical measurement, proof, or authoritative primary evidence.
- `falsified` — Disproven; linked evidence explains why and what replaced it.
- `retired` — No longer applicable due to an accepted architectural decision.

---

## Ledger Summary Table

| ID | Domain | Status | Risk if False | Statement (Short) | Evidence |
| :--- | :--- | :--- | :---: | :--- | :--- |
| **A-001** | Foundations | `validated` | High | Authoring medium & Nix↔Rust seam (`ADR-0008` + `EXP-0006`): Split `*.toml` boundaries (`A2`, `5.79 ms` zero-Nix) + pure idiomatic NixOS/package `interior.nix` via Zero-IFD `builtins.fromTOML` (`S1`) yields bit-for-bit identical `.drv` outputs with 0 cache busts and syntactic `Π_ext ⊥ Interior` enforcement. | [`EXP-0001`](experiments/EXP-0001-intent-sync-multi-provider-algebra.md), [`EXP-0006`](experiments/EXP-0006-authoring-medium-and-nix-rust-seam.md), [`ADR-0008`](adrs/ADR-0008-authoring-medium-toml-boundaries-nix-interiors-and-zero-artifact-seam.md) |
| **A-002** | Foundations | `validated` | High | Multi-implementation & sub-component swapping can be modeled cleanly via typed named provider instances + declarative synchronizations without N×M glue or infinite recursion. | [`EXP-0001`](experiments/EXP-0001-intent-sync-multi-provider-algebra.md) |
| **A-003** | Foundations | `validated` | High | Standard `flake.nix` + `flake.lock` (~45 LOC plain outputs, dropping `.tack`/`flake-parts`/`import-tree`/`flake-schemas`) provides universal `nix run` portability & ecosystem/bot compatibility (`EXP-0007`, `ADR-0009`). | [`EXP-0007`](experiments/EXP-0007-entrypoints-wrappers-and-hermetic-formal-sandbox.md), [`ADR-0009`](adrs/ADR-0009-plain-flake-pure-wrappers-crane-quality-and-hermetic-formal-ci.md) |
| **A-004** | Verification | `validated` | Medium | Separating `< 6 ms` zero-Nix Rust `aky check` + cached `aky-oracle` PR DRT from path-filtered hermetic Lean 4 (`46.2s`) / Quint (`28.7s`) / VM checks enforces uniform 4-language invariants within pre-commit budget (`EXP-0006`, `EXP-0007`, `ADR-0009`). | [`EXP-0006`](experiments/EXP-0006-authoring-medium-and-nix-rust-seam.md), [`EXP-0007`](experiments/EXP-0007-entrypoints-wrappers-and-hermetic-formal-sandbox.md), [`ADR-0009`](adrs/ADR-0009-plain-flake-pure-wrappers-crane-quality-and-hermetic-formal-ci.md) |
| **A-005** | Tooling | `validated` | Medium | Unified Cargo workspace built via `crane` + stock `nixpkgs` `rustc` + `lib.fileset.toSource` passed `W1` Walking Skeleton (`EXP-0009`): `18.61 s` uncached incremental `.rs` rebuild reusing cached `buildDepsOnly`, 0 unrelated cache busts, 0 warnings on strict Clippy & `cargo-deny`. | [`AUD-0002`](audit/AUD-0002-meta-tooling-rust-deps.md), [`ADR-0009`](adrs/ADR-0009-plain-flake-pure-wrappers-crane-quality-and-hermetic-formal-ci.md), [`EXP-0009`](experiments/EXP-0009-w1-walking-skeleton-gate.md) |
| **A-006** | Networking | `validated` | High | **Validated (`EXP-0016`, KVM QEMU `43.14 s`)**: Sealed `mesh-tailscale` (`ADR-0012`, `wait-online=false`) booted cleanly offline with zero WAN/Tailscale control plane, served real TLS via `caddy-public` -> `vaultwarden` & `ntfy-sh`, and kept public HTTPS + `sshd` 100% healthy after live `systemctl stop tailscaled.service`. | [`RES-0016`](research/RES-0016-mesh-network-fabric-and-split-horizon.md), [`ADR-0012`](adrs/ADR-0012-mesh-fabric-tailscale-dual-ssh-and-split-horizon-tls.md), [`EXP-0016`](experiments/EXP-0016-ivaldi-kvm-fault-injection-and-s1-erg-l2.md) |
| **A-007** | Fleet | `validated` | High | Open arbitrary-axis orthogonal Substrate Agents + `P-Dual` profiles share one 35-line `A2+S1` realizer across bare-efi impermanent VPS, `aarch64` RPi `sdImage`, diskless WSL, bootable `Live-ISO`, and `Standalone` with zero platform conditionals (`EXP-0008`, `ADR-0010`). | [`EXP-0008`](experiments/EXP-0008-heterogeneous-substrate-polymorphism.md), [`ADR-0010`](adrs/ADR-0010-open-orthogonal-substrate-composition-impermanence-and-hjem.md) |
| **A-008** | GitOps | `validated` | High | **Validated (`EXP-0016`, KVM QEMU `74.68 s`)**: Real `verft-pull` verified Ed25519 CI/Root signatures, rejected forged Epoch 2, atomically rolled back failing-probe Epoch 2, survived a full VM reboot rejecting quarantined Epoch 2 (`0.12 s`, zero crash loop), recovered mid-switch crash Epoch 3, and committed Offline Human Root Epoch 4 (`0.29 s`). | [`RES-0017`](research/RES-0017-gitops-tuf-binary-cache-and-repo-resilience.md), [`RES-0018`](research/RES-0018-gitops-governance-agent-permissions-and-resilience.md), [`ADR-0013`](adrs/ADR-0013-gitops-tuf-pull-niks3-r2-governance-and-resilience.md), [`EXP-0016`](experiments/EXP-0016-ivaldi-kvm-fault-injection-and-s1-erg-l2.md) |
| **A-009** | Distributed | `validated` | Medium | Empirically validated via `EXP-0010` + `RES-0019` (`ADR-0014`): quorum S3/clustered systems (`Garage`, `Ceph`, `K3s`) fail writes (`PUT 0/10`) when laptops sleep, whereas `git-annex` (`0 MiB` idle), `NATS JetStream` pull workers (`20.8 MiB`, `43.8 ms` `-NAK` handoff), `harmonia` peer cache, and `nix.buildMachines` harness intermittent fleet storage & compute gracefully. | [`RES-0019`](research/RES-0019-storage-backups-and-opportunistic-compute.md), [`EXP-0010`](experiments/EXP-0010-intermittent-storage-and-nats-compute-torture-test.md), [`ADR-0014`](adrs/ADR-0014-storage-backups-intermittent-pool-and-nats-batch-compute.md) |
| **A-010** | Observability | `falsified` | Medium | **Falsified (`EXP-0011..0013`) & replaced by `ADR-0015`**: v1 `Alloy + Grafana` (`1,443 MiB` steady / `2,403 MiB` peak for 2 signals, `> 65%` zero-query noise) was NOT on the Pareto frontier. `COL-FluentNode` (`44.4 MiB`, `100%` `SIGKILL`-safe) + native cgroups v2/PSI + `VictoriaStack` (`VM+VL+VictoriaTraces`) + `UI-PersesPure` (`89.9 MiB`) + `ARC-LosslessKeepAll` delivers 3 signals + 100% lossless Parquet archival at `~525–580 MiB` (`2.6×` lighter VPS, `12.6×` lighter edge!). | [`RES-0020`](research/RES-0020-observability-sst-spine-and-ai-ops.md), [`RES-0021`](research/RES-0021-observability-first-principles-and-methodology.md), [`EXP-0011`](experiments/EXP-0011-observability-stack-rss-benchmark.md), [`EXP-0012`](experiments/EXP-0012-e2e-observability-pipeline-and-archival.md), [`EXP-0013`](experiments/EXP-0013-keep-everything-scale-and-aliasing.md), [`ADR-0015`](adrs/ADR-0015-observability-sst-spine-lossless-archival-and-ai-ops.md) |
| **A-011** | Knowledge | `validated` | Medium | For structured software/architecture repositories (tens to hundreds of docs), hierarchical progressive-disclosure Markdown + YAML metadata + `rg` outperforms naive vector RAG in precision, token efficiency, and zero-drift maintainability. | [`RES-0001`](research/RES-0001-methodology-and-knowledge-architecture.md) |
| **A-012** | Knowledge | `validated` | Low-Med | Empirically validated (`EXP-0014`, `RES-0022`, `RES-0023`, `ADR-0016`): committed generated `docs/` (`168` files, `853k` tokens) caused `75.1%` of all line churn on `main` (`55.4%` of commits); moving Reference out of Git to `mdBook 0.5.4` (`1.39 s`) while keeping a `< 800`-token `AGENTS.md`, `INDEX.md`, minimalist runbooks, and `aky --json` cuts agent entry context `103×`–`277×` and eliminates `75%` of Git churn! | [`EXP-0014`](experiments/EXP-0014-docs-churn-ssg-and-token-benchmark.md), [`RES-0022`](research/RES-0022-knowledge-docs-cli-ux-and-devshells.md), [`RES-0023`](research/RES-0023-documentation-methodology-and-information-architecture.md), [`ADR-0016`](adrs/ADR-0016-docs-methodology-agent-cli-composable-capabilities-and-devshells.md) |
| **A-013** | Portability | `validated` | High | Decoupling portable capabilities via `A2` standalone agents + `W-Std` pure `nixpkgs` wrappers (`{ package; nixos.environment.systemPackages; }`) runs identically via `nix run` anywhere and on NixOS hosts with zero Home Manager / `hjem` duplication (`EXP-0006`, `EXP-0007`, `ADR-0009`). | [`EXP-0006`](experiments/EXP-0006-authoring-medium-and-nix-rust-seam.md), [`EXP-0007`](experiments/EXP-0007-entrypoints-wrappers-and-hermetic-formal-sandbox.md), [`ADR-0009`](adrs/ADR-0009-plain-flake-pure-wrappers-crane-quality-and-hermetic-formal-ci.md) |

---

## Detailed Assumption Records

### A-001 — Nix Module System as Core Composition Algebra
- **Full statement**: Standard `nixpkgs.lib.evalModules` (with proper typing, `mkOption`, deferred modules, and fixed-point merging) is mathematically sufficient as the core composition engine; custom wrappers/primitives should only add genuinely orthogonal semantics (or be eliminated if they merely shadow `evalModules`).
- **Validation / Falsification plan**: Audit existing `primitives/` in Phase 1 (`AUD-0001`), compare `evalModules` directly against flake-parts, Dendritic, and Jackson Concept/Synchronization patterns in `RFD-0001`, and prototype a minimal algebra in `EXP-0001`.

### A-002 — Clean Multi-Implementation & Sub-Component Swapping
- **Full statement**: Supporting both single-backend swapping (e.g., proxy A vs B) and *simultaneous* multi-backend instantiation (e.g., two storage/secret/home backends active at once, or swapping sub-components) is achievable cleanly without `lib.evalModules` infinite recursion or excessive boilerplate.
- **Validation / Falsification plan**: Formalize as an interface/adapter/synchronization problem in `RFD-0001` and test concrete Nix prototypes for recursion, option collision, and eval cost.

### A-003 — Flakes vs Alternatives as Entry Point
- **Full statement**: Nix Flakes (with or without `flake-parts` or `tack`) remain the highest-leverage top-level entry point compared to pure-Nix pinning (`npins`/`lon`) or alternative evaluators (`lix`/Determinate), considering NixOS tooling, GitOps (`comin`/`autoUpgrade`), CI, and binary caching.
- **Validation / Falsification plan**: Evaluate objectively in `RFD-0001` (including cache-isolation pitfalls of `${self}` and `flake-parts` overhead vs plain flake outputs).

### A-004 — Uniform Structural Invariant Enforcement
- **Full statement**: Every layer of the repository — infrastructure config, primitives, tooling, CI, and documentation — can be subjected to the same mechanical invariant checks without violating the <15s local iteration budget.
- **Validation / Falsification plan**: Audit current gaps (notably `meta/` documentation & test coverage) in Phase 1 and benchmark unified verification architectures in `RFD-0002`.

### A-005 — Pure Nix Rust Integration Ergonomics & Performance
- **Full statement**: There exists a clean, pure-Nix Rust workflow (evaluating `rustPlatform.buildRustPackage`, `crane`, `naersk`, `fenix`, single-file `rustc`, and Nix-Rust interoperability tools like `nix-rs`/`tvix`/`harmonia`) that provides fast builds, minimal lockfile churn, and unified tooling maintenance.
- **Validation / Falsification plan**: Survey ecosystem + run real incremental build & cache-hit benchmarks on `astrolabe` in `RFD-0003`.

### A-006 — Mesh VPN Compatibility Across All Target Form Factors (`VALIDATED`)
- **Full statement**: A mesh VPN (Tailscale / Headscale / NetBird / WireGuard) can run reliably across impermanent VPS (`astrolabe`), roaming laptops, WSL, `aarch64` Raspberry Pi, and ephemeral live ISOs without breaking offline boot, DNS resolution, or public reverse-proxy traffic.
- **Verdict**: `validated` (2026-11-26) via [`RES-0016`](research/RES-0016-mesh-network-fabric-and-split-horizon.md), [`ADR-0012`](adrs/ADR-0012-mesh-fabric-tailscale-dual-ssh-and-split-horizon-tls.md), and live KVM QEMU fault-injection test `vm-offline-boot` in [`EXP-0016`](experiments/EXP-0016-ivaldi-kvm-fault-injection-and-s1-erg-l2.md) (`43.14 s`): offline boot reached `multi-user.target` without blocking on WAN/Tailscale control plane, and live `systemctl stop tailscaled.service` left `caddy-public` TLS reverse proxying (`vaultwarden`, `ntfy-sh`) and `sshd` 100% healthy.

### A-007 — Unified Host Primitives Across Exotic Targets
- **Full statement**: Full-disk NixOS (`astrolabe`, laptops), `aarch64` SBCs (Raspberry Pi), diskless WSL (`NixOS-WSL`), and Live USB ISOs can share a single clean host/capability composition model without turning host definitions into conditional spaghetti.
- **Validation / Falsification plan**: Harvest exact structural differences of WSL, ISO, and `aarch64` RPi in Phase 1; validate composition in `RFD-0001` and `RFD-0004`.

### A-008 — Pull-Based GitOps + PR Workflow Safety (`VALIDATED`)
- **Full statement**: Treating GitHub `main` as the single source of truth (agents/bots open PRs → CI tests & pushes to Attic → hosts converge via `comin` or `system.autoUpgrade`) is strictly safer and lower-maintenance than manual `nixos-rebuild switch`, including for unattended security updates like Vaultwarden.
- **Verdict**: `validated` (2026-11-26) via [`RES-0017`](research/RES-0017-gitops-tuf-binary-cache-and-repo-resilience.md), [`RES-0018`](research/RES-0018-gitops-governance-agent-permissions-and-resilience.md), [`ADR-0013`](adrs/ADR-0013-gitops-tuf-pull-niks3-r2-governance-and-resilience.md), `verft`'s Quint/TLC temporal liveness proof (`97,141` states), and live KVM QEMU fault-injection test `vm-pull-rollback` in [`EXP-0016`](experiments/EXP-0016-ivaldi-kvm-fault-injection-and-s1-erg-l2.md) (`74.68 s`): real `verft-pull` rejected forged manifests, atomically rolled back failing-probe generations, persisted quarantine across a full VM reboot (`0.12 s`, zero crash loop), recovered mid-switch crashes, and committed Offline Human Root overrides.

### A-009 — Distributed Storage & Compute Value-to-Complexity Ratio
- **Full statement**: Distributed Nix builds + shared Attic cache + selective file sync/object storage provide >80% of practical fleet value at <20% of the operational failure risk of clustered filesystems (Ceph/Gluster) or heavy orchestrators (K8s) on heterogeneous intermittent home/mobile hardware.
- **Validation / Falsification plan**: Map full morphological design space in `RFD-0006` (Ceph, SeaweedFS, Garage, MinIO, Syncthing, Rclone, Nomad, K3s, Incus, Nix remote builders) against intermittent-node failure modes.

### A-010 — Observability Stack Efficiency Frontier on 11 GiB VPS (`FALSIFIED`)
- **Full statement**: VictoriaMetrics + VictoriaLogs + Alloy + Grafana is near-optimal for RAM/disk footprint on a 6 vCPU / 11 GiB VPS, though gaps may exist in continuous profiling (eBPF/Pyroscope), distributed tracing (Tempo/VictoriaTraces/ClickHouse), or lighter query/UI tools (Perses, VictoriaUI).
- **Verdict**: `falsified` (2026-11-25) via [`EXP-0011`](experiments/EXP-0011-observability-stack-rss-benchmark.md), [`EXP-0012`](experiments/EXP-0012-e2e-observability-pipeline-and-archival.md), [`EXP-0013`](experiments/EXP-0013-keep-everything-scale-and-aliasing.md), [`RES-0020`](research/RES-0020-observability-sst-spine-and-ai-ops.md), and [`RES-0021`](research/RES-0021-observability-first-principles-and-methodology.md). While `VictoriaMetrics` (`0.47 B/sample`) and `VictoriaLogs` (`4.36 B/event`) were confirmed on the storage Pareto frontier (augmented with `VictoriaTraces` at `+17.5 MiB`), **`Alloy` (`558–811 MiB`) and `Grafana` (`458–542 MiB`) were decisively dominated**: replaced in [`ADR-0015`](adrs/ADR-0015-observability-sst-spine-lossless-archival-and-ai-ops.md) by `COL-FluentNode` (`44.4 MiB`, `100%` `SIGKILL`-safe), native cgroups v2/PSI (`8.03×` fewer series than cAdvisor), `UI-PersesPure` (`89.9 MiB`, 64 built-in plugins), and `ARC-LosslessKeepAll` (100% lossless `DuckDB` Parquet cold archive + `1h` rollups).

### A-011 — Hierarchical Progressive Disclosure vs Vector RAG (`VALIDATED`)
- **Full statement**: For a versioned engineering/architecture corpus of tens to hundreds of structured Markdown files, a 5-layer progressive-disclosure hierarchy (`INDEX.md` → YAML frontmatter/abstracts → compiled RFDs/ADRs → raw dossiers) navigated via native file tools (`rg`, sliced `read_file`) yields higher reasoning accuracy, lower token cost, and zero chunk/index rot compared to naive vector RAG.
- **Verdict**: `validated` (2026-11-23) via [`RES-0001`](research/RES-0001-methodology-and-knowledge-architecture.md); revisit only if corpus scales beyond ~500+ unstructured documents where local BM25/FTS5 hybrid search adds value.

### A-012 — Decoupling Human Generated Docs from Git Working Tree (`VALIDATED`)
- **Full statement**: Moving large auto-generated human documentation trees out of Git (e.g., publishing as a static site or CI artifact) while keeping crisp hand-authored ADRs/specs + a tiny LLM-optimized index in-repo removes commit churn without hurting developer or agent productivity.
- **Verdict**: `validated` (2026-11-25) via [`EXP-0014`](experiments/EXP-0014-docs-churn-ssg-and-token-benchmark.md), [`RES-0022`](research/RES-0022-knowledge-docs-cli-ux-and-devshells.md), [`RES-0023`](research/RES-0023-documentation-methodology-and-information-architecture.md), and [`ADR-0016`](adrs/ADR-0016-docs-methodology-agent-cli-composable-capabilities-and-devshells.md). Live audit of `main` showed committed generated `docs/` (`168` files, `3.26 MiB`, `853k` tokens) drove **`75.1%` of all repo line churn** (`55.4%` of commits), while *Gloaguen et al. (ETH Zurich, 2026)* proved bloated context docs actively degrade agent success; replacing it with out-of-Git `mdBook 0.5.4` (`1.39 s`) + `< 800`-token `AGENTS.md` + `INDEX.md` + `aky --json` cuts agent entry context `103×`–`277×` and eliminates `75%` of Git churn.
