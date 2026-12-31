---
id: ADR-0002
title: Surface priority order
status: accepted
date: 2026-12-26
deciders: maintainer
---

# ADR-0002: Surface priority order

## Context

[ADR-0001](0001-project-direction.md) places four Nix configuration surfaces in scope — NixOS system configs, Home Manager, `nix-darwin`, and flakes/`devShells` — to be delivered **in stages, most used first**, with the order set at Gate A from usage data ([ecosystem-and-demand.md](../research/01-landscape/ecosystem-and-demand.md), [Phase 1 SUMMARY](../research/01-landscape/SUMMARY.md)).

Primary usage evidence collected on `2026-12-26` (2025 Nix Community Survey, `N = 3,399`; GitHub code search, `incomplete_results: false`) shows:

| Surface | Survey / repo evidence `[V]` | GitHub code-search file counts (`2026-12-26`) `[V]` | Risk & catalog density (`weakness-catalog.yaml`) `[V]` |
|---|---|---|---|
| **NixOS system configs** | 90.0% OS running Nix / 87.1% "I use NixOS"; 52.6% home servers, 21.4% prod | `44,416` `nixosConfigurations`; `65,280` `"system.stateVersion"`; `36,320` `"nixosSystem"` | **152** `nixos` + **15** `nix-daemon` entries (root daemons, SSH, firewall, kernel, store secrets) |
| **Flakes & `devShells`** | 78.9% flake usage; 20.5% CI usage | `182,272` `flake.nix`; `117,504` `devShells` (2.65× `nixosConfigurations`) | **14** entries (13 Nix-unique: `nixConfig`, unhashed/HTTP inputs, `shellHook`, lockfile, `__noChroot`) |
| **Home Manager** | `nix-community/home-manager` 10,649★ | `26,624` `"home.stateVersion"`; `17,920` `"home-manager.nixosModules"`; `12,128` `homeConfigurations` | **21** entries (7 Nix-unique: `home.file` secrets, `programs.ssh`, tokens, Git/GPG) |
| **`nix-darwin`** | 18.1% macOS Nix; `nix-darwin/nix-darwin` 6,170★ | `7,552` `darwinConfigurations` (1/5.9 of NixOS); `4,352` `"home-manager.darwinModules"` | **15** entries (3 Nix-unique; notably `nix.settings.sandbox` defaults to `false`) |

**Caveats:** GitHub code search counts indexed default-branch **files** rather than unique repos/users, suffers from template inflation on `flake.nix`/`devShells`, overlaps across multi-OS configs, and cannot observe private/enterprise repositories (12.8% workplace adoption). Official 2024–2026 Nix Community Surveys omit direct Home Manager, `nix-darwin`, and flakes-vs-channels questions.

Working hypothesis **H5** (`NixOS > Home Manager > flake-level > nix-darwin`) was therefore **inconclusive** on the #2/#3 ordering: NixOS (#1) and `nix-darwin` (#4) are clearly settled, while Flakes/`devShells` exceed Home Manager in raw reach but carry lower per-config risk depth.

## Decision

Deliver NixSAST surface support in the following staged order:

1. **NixOS system configs** — flake-based (`nixosConfigurations`) first, plus non-flake fallback (`"system.stateVersion"` exceeds `"nixosSystem"`).
2. **Flakes & `devShells`** — maximizes reach across non-NixOS Linux (26.5%) and macOS (18.1%) users with low incremental cost on top of the AST/source path already required by [ADR-0001](0001-project-direction.md).
3. **Home Manager** — `home-manager.nixosModules` first (1.48× standalone file count, piggybacking on NixOS evaluation), followed by standalone `homeConfigurations`.
4. **`nix-darwin`** — macOS developer laptops and fleets (`darwinConfigurations`), explicitly handling platform-divergent defaults such as `nix.settings.sandbox = false`.

## Consequences

- Phase 3 feasibility spikes and Phase 5 corpus selection allocate deepest effort to **NixOS** and **Flakes & `devShells`**, with targeted feasibility checks for **Home Manager** and **`nix-darwin`**.
- The AST/source analyzer (needed for provenance, inline suppressions, and store-secret literals) pays off immediately on Stage 2 (`flake.nix`, `flake.lock`, `devShells`).
- Non-flake NixOS evaluation (`<nixpkgs/nixos>` / `configuration.nix`) remains in Stage 1 scope so non-flake deployments are not excluded.
- Home Manager user-secret exposure (`home.file`, `programs.ssh`, `home.sessionVariables`) waits until Stage 3 unless the maintainer selects the concurrent option below.

## Alternatives considered

- **Home Manager #2, Flakes & `devShells` #3 (original H5 order):** prioritizes deeper per-config risk surface (`21` HM entries vs. `14` flake entries; direct user-credential exposure) over raw file reach (`182,272` `flake.nix` / `117,504` `devShells` vs. `26,624` `"home.stateVersion"`). Deferred because flake checks reuse the AST/source engine with lower effort and serve non-NixOS users immediately.
- **Hybrid Stage 2 (`Flakes & devShells` + `home-manager.nixosModules` concurrently):** captures the majority of Home Manager usage (17,920 NixOS-module hits vs. 12,128 standalone) while reusing NixOS evaluation in Stage 1. Worth considering if MVP scope allows, at the cost of widening Stage 2 rule authoring and option-churn maintenance.
- **`nix-darwin` earlier:** rejected because usage is ~1/5.9 of NixOS in GitHub file counts (`7,552` vs. `44,416`) and macOS represents 18.1% of survey respondents.

## Related

- [ADR-0001: Project direction](0001-project-direction.md)
- [Track 1.5: Ecosystem usage and demand](../research/01-landscape/ecosystem-and-demand.md)
- [Phase 1 Summary](../research/01-landscape/SUMMARY.md)
- [Phase 2 Summary](../research/02-taxonomy/SUMMARY.md)
- [Weakness catalog](../research/02-taxonomy/weakness-catalog.yaml)
