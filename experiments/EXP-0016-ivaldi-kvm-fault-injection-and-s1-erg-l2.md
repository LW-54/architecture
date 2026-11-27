---
id: EXP-0016
title: Ivaldi v0.1.0 KVM QEMU Fault-Injection Gates (A-006 & A-008), SIGKILL WAL Survival & 55-Agent S1 ERG-L2 Equivalence
type: experiment
status: completed
created: 2026-11-26
updated: 2026-11-26
domain: verification
tags: [experiment, ivaldi, qemu, kvm, fault-injection, a-006, a-008, s1-equiv, fluent-bit, verft-pull]
summary: Live KVM QEMU fault-injection and hermetic S1 verification of LW-54/ivaldi v0.1.0 (c0d22ff), closing the last two open architectural assumptions A-006 (offline boot + tailscaled stop in 43.14 s) and A-008 (verft-pull TUF rollback, full VM reboot crash-loop immunity, crash recovery & Human Root override in 74.68 s) plus 50/50 Fluent Bit SIGKILL WAL recovery (41.51 s) and 0-byte Rust==Nix equivalence across 55 agents & 9 superagents.
---

<!-- abstract:start -->
## Executive Abstract

Live KVM QEMU fault-injection and hermetic `F2` verification of **`LW-54/ivaldi v0.1.0`** (`/home/lw/workspace/ivaldi` `main` @ `c0d22ff`, 110 files, 46 reusable agents, 39 strict promise schemas, 3 stateless emitters). All **8/8** `nix flake check -L` gates PASSED with zero warnings, **closing the last two open assumptions in the entire redesign ledger (`A-006` and `A-008` -> `validated`; 12 validated, 1 falsified/replaced, 0 experimenting)**:
- **`vm-offline-boot` (`A-006`, `43.14 s`)**: Headless NixOS server booted cleanly offline with zero WAN/Tailscale control plane, served real offline TLS via `caddy-public` -> `vaultwarden` & `ntfy-sh`, and kept public HTTPS + `sshd` 100% healthy after live `systemctl stop tailscaled.service`.
- **`vm-pull-rollback` (`A-008`, `74.68 s`)**: Real `verft-pull` inside KVM verified Ed25519 CI/Root signatures, rejected forged Epoch 2, atomically rolled back failing-probe Epoch 2, persisted quarantine across a **full VM reboot** (`0.12 s` rejection, zero crash loop), recovered mid-switch crash Epoch 3, and committed Offline Human Root Epoch 4.
- **`vm-sigkill-spool-and-storage` (`41.51 s`)**: Real `fluent-bit` survived hard `kill -9` with `/tmp/wal-input.log` deleted, recovering **50/50 (100%)** events strictly from its filesystem WAL in `2.27 s`, alongside verified Restic WORM (`keepDaily > wormLockDays`) and Btrfs `squota`.
- **`s1-erg-l2-equiv` + `synthetic-fleet-check` (`7.98 ms`)**: **0-byte diff** between Rust `baugr` and Pure-Nix `verft.lib.realize` across **55 agents** and **9 closed superagents** + 4 realized NixOS hosts (`x86_64-linux` & `aarch64-linux`), 6 Cedar planes, 4 negative adversarial proofs, and 0 personal data leaks.
<!-- abstract:end -->

# EXP-0016 — Ivaldi v0.1.0 KVM QEMU Fault-Injection Gates & 55-Agent `S1` Equivalence

## 1. Environment & Harness

- **Repository**: `/home/lw/workspace/ivaldi` (`main` @ `c0d22ff`, `110` files, `46` reusable agents + `9` synthetic-fleet test agents)
- **Pinned Inputs**: `nixpkgs` `1d060086d60cb76a40cf37109f979d88a5bd6396` (`nixos-unstable`), `LW-54/baugr` @ `c6fce20`, `LW-54/verft` @ `b7bf8cb`, `impermanence` @ `fa627f4`, `hjem` @ `8408642`
- **Host Virtualization**: Hardware KVM (`/dev/kvm`) running NixOS `pkgs.testers.runNixOSTest` QemuMachines
- **Command**: `nix flake check -L /home/lw/workspace/ivaldi`

---

## 2. Empirical Results Summary (8/8 Hermetic Gates GREEN)

| Gate | Target / Assumption | Result | Key Empirical Measurements |
| :--- | :--- | :---: | :--- |
| `synthetic-fleet-check` | `baugr` strict `ERG-L2` + SST + Cedar + `baugr-doc` | **PASS** | `11/11` superagents verified in **`7.98 ms`**; SST `γ(3,4)`: `182` nodes / `379` edges; 6 Cedar planes projected; `baugr-doc` generated `index.md` + `promises.md`; 2 positive + 4 negative adversarial `baugr explain` proofs passed |
| `s1-erg-l2-equiv` | `S1` Rust == Pure-Nix equivalence + NixOS realization | **PASS** | **`0`-byte diff** across **55 desugared agents** and **9 closed superagents**; realized `server-a` (`systemd-boot.bootCounting` `tries=3`, `wait-online=false`, 12 real NixOS services), `laptop-a` (`harmonia.cache`, `tpm2`), `edge-arm` (`aarch64-linux`), `live-iso`, `W-Std` `git 2.56.0`, and 3 `devShells` |
| `emitters-test` | Stateless Unix filters (`sops`, `tailscale`, `nats`) | **PASS** | `ivaldi-emit-sops` generated `.sops.yaml` w/ `recovery.sops.yaml` break-glass + passed `--audit` + failed exit 3 on drift; `ivaldi-emit-tailscale` emitted zero ambient `tag:* -> *:*`; `ivaldi-emit-nats` enforced worker-only least privilege |
| `zero-personal-leak-check` | `ADR-0017` L2 purity invariant | **PASS** | `0` matches for personal hostnames/domains/repos across `schemas/`, `policies/`, `profiles/`, `agents/`, `emitters/` |
| `nix-fmt` | Code style | **PASS** | `alejandra --check` across 41 Nix files, `0` diffs |
| **`vm-offline-boot`** | **Closes `A-006`** (`ADR-0012` offline boot & mesh decoupling) | **PASS (`43.14 s`)** | Headless offline boot to `multi-user.target` (`~39 s`, zero WAN/Tailscale control plane); `sshd`, `tailscaled`, `vaultwarden`, `ntfy-sh`, `caddy` active; real TLS HTTPS on `:443` via `caddy-public` -> `vaultwarden` (`/alive`) & `ntfy-sh` (`/v1/health`) **remained 100% healthy after live `systemctl stop tailscaled.service`** (`0.19 s` & `0.14 s` responses) |
| **`vm-pull-rollback`** | **Closes `A-008`** (`ADR-0013` TUF pull, rollback & crash recovery) | **PASS (`74.68 s`)** | Real `verft-pull` binary: committed CI-signed Epoch 1 + Prometheus textfile metrics; rejected forged Epoch 2; rolled back failing-probe Epoch 2 (`rollback_count=1`, `failed_epochs=[2]`); survived **full VM shutdown & reboot** rejecting Epoch 2 in `0.12 s` with zero crash loop; recovered mid-switch crash Epoch 3 (`crash_recovery_count=1`) and committed Offline Human Root Epoch 4 in `0.29 s` |
| **`vm-sigkill-spool-and-storage`** | `ADR-0014` & `ADR-0015` edge durability + storage guards | **PASS (`41.51 s`)** | Real `fluent-bit` (`storage.sync=full`, `storage.checksum=on`, `DB`) spooled 50 events with sink down -> **`kill -9` (`SIGKILL`)** + **`rm -f /tmp/wal-input.log`** -> restarted `fluent-bit` with sink up -> **50/50 (100%) unique events delivered strictly from WAL in `2.27 s`**; verified `restic-plan.json` (`keepDaily > wormLockDays`), `btrfs-btrbk.json` (`squota`), and `restic`/`btrbk`/`btrfs` binaries |

---

## 3. Notable Empirical Findings Caught by Real KVM Testing

1. **Real NixOS Option Validation (`notify-ntfy`)**: Running `system.build.toplevel` inside `vm-offline-boot` caught that `nixpkgs`'s `services.ntfy-sh` requires `settings.base-url` (which wasn't forced by shallow option checks). Fixed cleanly by adding `"config:domain" = true` to `agents/apps/notify-ntfy/agent.toml` and deriving `base-url = "https://ntfy.${domain}"` in `interior.nix`.
2. **Obsolete Option Elimination (`cache-harmonia-dev`)**: Nix evaluation surfaced a deprecation trace for `services.harmonia.enable` -> upgraded cleanly to `services.harmonia.cache.enable` (`0` warnings/traces).
3. **Real Offline TLS Ingress (`caddy-public`)**: Testing `caddy-public` with `services.caddy.globalConfig = "local_certs"` proved real offline HTTPS TLS termination on `:443` without ACME or WAN access, both before and after stopping `tailscaled.service`.
4. **Airtight WAL Proof**: Deleting `/tmp/wal-input.log` immediately after `kill -9` on `fluent-bit` eliminated any possibility that `tail` simply re-read the source log on restart, isolating the filesystem WAL spool as the sole survivor of all 50 events.

---

## 4. Assumptions Ledger Verdict

- **`A-006`**: `experimenting` -> **`validated`**
- **`A-008`**: `experimenting` -> **`validated`**
- **Ledger Complete**: `12 validated`, `1 falsified` (`A-010`, replaced by `ADR-0015`), `0 experimenting`, `0 unverified`.
