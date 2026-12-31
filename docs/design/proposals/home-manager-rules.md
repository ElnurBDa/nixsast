---
title: Proposed Home Manager rule set (M2.4)
status: accepted
date: 2026-12-28
accepted: 2026-12-29
nixpkgs_ref: nixos-26.11@a70507a5bf7d
home_manager_ref: home-manager@9119e111003c
---

# Proposed Home Manager rule set (M2.4)

> **Status: accepted (2026-12-29).** The maintainer approved the rule set on 2026-12-29 ("Home Manager rules per the proposal, with all three test layers"). The rules are in the registry ([`mvp-rules.yaml`](../mvp-rules.yaml), release slice `v0.2`) under the IDs below. The IDs follow the registry's one-category-per-domain scheme and **await the maintainer's confirmation**; nothing is published, so they can still change. The rest of this document is the proposal as written on 2026-12-28, with the temporary `HM-PROP-NNN` IDs; [Implementation](#implementation-2026-12-29) records what changed on the way in. See [architecture.md](../architecture.md) §4.4 "M2.4 Home Manager status".

## Registry IDs

| Temp ID | Rule | Registry ID | Slug | Slice |
|---|---|---|---|---|
| `HM-PROP-004` | `home.sessionVariables` literal secret | `NXS-SEC-008` | `secrets/session-variables-secret` | first |
| `HM-PROP-005` | `home.file` / `xdg.*File` text secret | `NXS-SEC-009` | `secrets/home-file-text-secret` | first |
| `HM-PROP-006` | `programs.awscli` static keys | `NXS-SEC-010` | `secrets/awscli-static-credentials` | first |
| `HM-PROP-007` | git plaintext credential store | `NXS-SEC-011` | `secrets/git-credential-store` | first |
| `HM-PROP-001` | SSH agent forwarding to wildcards | `NXS-SSH-006` | `ssh/client-agent-forwarding` | first |
| `HM-PROP-002` | SSH host key verification off | `NXS-SSH-007` | `ssh/client-host-key-checking-off` | first |
| `HM-PROP-003` | git TLS verification off | `NXS-TLS-003` | `crypto-tls/git-ssl-verify-disabled` | first |
| `HM-PROP-009` | SSH X11 forwarding | `NXS-SSH-008` | `ssh/client-x11-forwarding` | second |
| `HM-PROP-010` | `PermitLocalCommand` | `NXS-SSH-009` | `ssh/client-permit-local-command` | second |
| `HM-PROP-008` | git `safe.directory = "*"` | `NXS-SUP-009` | `supply-chain/git-safe-directory-wildcard` | second |
| `HM-PROP-011` | syncthing GUI | `NXS-NET-005` | `network/syncthing-gui-exposed` | second |
| `HM-PROP-012` | gpg-agent cache TTL | `NXS-AUTH-004` | `auth/gpg-agent-cache-ttl` | second |

`HM-PROP-002` (`NXW-176`) is filed under `crypto-tls` in the research catalog; as an `NXS-SSH-*` rule it takes that domain's category, `authentication`. Likewise `HM-PROP-008` (`NXW-186`, catalog `filesystem`) becomes `supply-chain`, and `HM-PROP-009` (`NXW-187`, catalog `desktop`) `authentication`.

## TL;DR

- **Engine support is ready.** NixSAST evaluates Home Manager in both layouts:
  - **Inside NixOS hosts.** `home-manager.nixosModules.home-manager` is the common layout, about 1.48× more frequent than standalone `[R]` (roadmap M2.4).
  - **Standalone `homeConfigurations.<name>`.**
- **Provenance and redaction carry over.** Option provenance follows `home-manager.users.<user> = import ./home.nix` to `home.nix`, and HM DAG entries point at the line the user wrote. Secret redaction applies unchanged.
- **Proposal:** 12 rules from the research catalog's 21 Home Manager weaknesses (`NXW-168`–`NXW-188`), in two slices.
  - **First slice (7):** 3 critical secrets rules and 4 high rules about TLS, host keys and agent forwarding.
  - **Second slice:** 5 lower-severity rules.
- **Prototypes:** four are implemented in [`experiments/M2.4-hm-rules/`](../../../experiments/M2.4-hm-rules/) and pass on real extractor output for both layouts (`opa test` 8/8).

## How HM rules see the configuration

| | Standalone `homeConfigurations.<name>` | User of a NixOS host |
|---|---|---|
| Rule input `config` | the HM configuration (`programs…`, `home…`) | the same shape: that user's subtree |
| `surface` / `target` | `home-manager` / `homeConfigurations.<name>` | `home-manager` / `nixosConfigurations.<host>` |
| Extra field | `home_manager.nixos_module = false` | `home_manager = { user, nixos_module = true }` |
| Finding `option_path` | as the rule reports it | prefixed `home-manager.users.<user>.…` |
| Default profile | `desktop` (user environment, usually a workstation) | the host's; `nixsast.toml` sub-target `"<host>/home-manager.users.<user>"` overrides (finding-model §4) |

HM 26.11 facts that affect rule authors. Each was checked against the pinned source `[V]` [1]:

- **SSH client settings live in `programs.ssh.settings.<host-pattern>`.** This is a DAG, so the effective values are at `settings.<host>.data.<Directive>`, using OpenSSH directive names. `programs.ssh.matchBlocks` is deprecated (`visible = false`, with a warning) and converted into `settings`. The old flat options (`programs.ssh.addKeysToAgent`, `compression`, …) are `mkRemovedOptionModule` and throw when read. Rules must therefore read `settings.*.data.*` only.
- **`programs.git.settings` is a nested `attrsOf`** (`http.sslVerify`, `credential.helper`, `safe.directory`).
- **The extractor redacts by name and by sensitive path.** Session variables and file texts are free-form, so rules about them should declare those paths `sensitive: true`. Their values then reach Rego only as projections such as `isSet`, `startsWithRunSecrets` and `hasInlineSecretKey`.

## Proposed rules

`likelihood` × `impact` → severity per finding-model §3.2. Each row lists the catalog entry, its severity hint `[R]` (the research catalog), and the HM 26.11 options checked against the pinned source `[V]` [1].

### First slice (7): secrets and authentication

| Temp ID | Title | Catalog | Options (HM 26.11) | Insecure when | L × I → severity | Profiles | Prototype |
|---|---|---|---|---|---|---|---|
| `HM-PROP-004` | Literal secret in `home.sessionVariables` | NXW-179 (critical) | `home.sessionVariables.<name>` (sensitive) | A credential-like name (`*_TOKEN`, `*_SECRET`, `*PASSWORD`, `API_KEY`, …, but not `*_FILE`/`_PATH`) has a literal value, or the value holds key material | high × high → critical | desktop, server: critical | ✅ |
| `HM-PROP-005` | Secret in `home.file` / `xdg.*File` text | NXW-178 (critical) | `home.file.<name>.text`, `xdg.configFile.<name>.text`, `xdg.dataFile.<name>.text` (sensitive; secret scan like `NXS-SEC-006`) | The text holds a secret assignment, token or private key | high × high → critical | all: critical | — |
| `HM-PROP-006` | Static AWS keys in `programs.awscli.credentials` | NXW-181 (critical) | `programs.awscli.credentials.<profile>` (sensitive) | A profile sets `aws_secret_access_key` instead of `credential_process` or SSO | high × high → critical | all: critical | — |
| `HM-PROP-001` | SSH agent forwarding to wildcard hosts | NXW-168 (high) | `programs.ssh.settings.<host>.data.ForwardAgent` | `true`/`"yes"` on a pattern containing `*` or `?` | medium × high → high | desktop, server: high | ✅ |
| `HM-PROP-002` | SSH host key verification disabled | NXW-176 (high) | `programs.ssh.settings.<host>.data.{StrictHostKeyChecking,UserKnownHostsFile}` | `StrictHostKeyChecking` is `no`/`off`, or `UserKnownHostsFile = "/dev/null"` | medium × high → high | all: high | ✅ |
| `HM-PROP-003` | Git TLS verification disabled | NXW-177 (high) | `programs.git.settings.http.sslVerify` | `false` globally (a URL-scoped `http.<url>.sslVerify` stays allowed) | medium × high → high | all: high | ✅ |
| `HM-PROP-007` | Git stores credentials in plaintext | NXW-184 (high) | `programs.git.settings.credential.helper`, `programs.git.settings.credential.<url>.helper` | Helper `store` (or `store --file …`) | medium × high → high | all: high | — |

### Second slice (5): hardening

| Temp ID | Title | Catalog | Options (HM 26.11) | Insecure when | L × I → severity |
|---|---|---|---|---|---|
| `HM-PROP-008` | Git `safe.directory = "*"` | NXW-186 (medium) | `programs.git.settings.safe.directory` | `"*"` (or a list containing it) | medium × medium → medium |
| `HM-PROP-009` | SSH X11 forwarding (trusted) | NXW-187 (medium) | `programs.ssh.settings.<host>.data.{ForwardX11,ForwardX11Trusted}` | `ForwardX11Trusted` on, or `ForwardX11` on a wildcard | medium × medium → medium |
| `HM-PROP-010` | `PermitLocalCommand` / risky `ProxyCommand` | NXW-169 (medium) | `programs.ssh.settings.<host>.data.{PermitLocalCommand,ProxyCommand}` | `PermitLocalCommand` on a wildcard | low × high → medium |
| `HM-PROP-011` | Syncthing GUI unauthenticated or exposed | NXW-173 (high) | `services.syncthing.{enable,guiAddress,guiCredentials,key}` | No GUI credentials with a non-loopback `guiAddress`, or `key` in `/nix/store` | medium × high → high (low on loopback) |
| `HM-PROP-012` | gpg-agent passphrase cache too long | NXW-171 (medium) | `services.gpg-agent.{defaultCacheTtl,maxCacheTtl,defaultCacheTtlSsh,maxCacheTtlSsh}` | Over 3600 s / 28800 s | low × medium → low |

Not proposed for now:

- **`NXW-170`** (ssh-agent identity lifetime), **`NXW-172`** (gpg-agent sockets), **`NXW-175`** (direnv `silent`), **`NXW-183`** (`HashKnownHosts`), **`NXW-188`** (pinentry grab): low impact or high alert fatigue (RT-07), and better as strict-tier rules.
- **`NXW-185`** (unsigned commits): a policy choice, compliance tier at most.
- **`NXW-174`** (user services) and **`NXW-180`** (shell init secrets): need the `NXS-SEC-007`-style secret scan extended to `systemd.user.services.<name>.Service.Environment` and the shell init texts. That's a follow-up for the extractor's `secret_scan` patterns.
- **`NXW-182`** (npm/docker-cli tokens): only after verifying the settings key names for registry auth.

## Implementation notes for accepted rules

1. Add the registry entry with `surfaces: [home-manager]` and `detection: eval`. Metadata `options` are HM-relative paths, for example `programs.git.settings.http.sslVerify`. The engine prefixes `home-manager.users.*` for NixOS hosts on its own.
2. Mark free-form secret paths `sensitive: true`. Never put a value into `actual_value` for those.
3. Read SSH directives from `settings.<host>.data.<Directive>`, case as written by users (OpenSSH directives are case-insensitive; normalize with `lower()`). Accept both booleans and the `"yes"`/`"no"` strings.
4. For Layer 3, give each rule `tests/eval` cases under the `rules/` fixture flake. That needs Home Manager as an input of `rules/flake.nix`, so the maintainer must accept that input. Until then, the HM host in `experiments/fixtures` (`nixosConfigurations.hm`, `homeConfigurations.{weak,hardened}`) covers both layouts.

## Implementation (2026-12-29)

All 12 rules are implemented, each with the three test layers: `rule_test.rego` (Layer 1), the golden Home Manager inputs of `experiments/fixtures` in `rules/testdata/hm_*` (Layer 2; the weak home profile now seeds every rule), and Layer 3 cases in `rules/flake.nix`, each evaluated as a NixOS host's user and as a standalone configuration.

**Option paths, checked against Home Manager `9119e111003c` `[V]` [1]; differences from the tables above:**

| Rule | Difference |
|---|---|
| `NXS-SEC-009` | `xdg.cacheFile` and `xdg.stateFile` exist too (`modules/misc/xdg/default.nix:58`, `:129`) and are read with `configFile` and `dataFile`. |
| `NXS-SEC-010` | `programs.awscli.credentials` is a freeform INI submodule (`awscli.nix:95`), read whole; the rule also requires `programs.awscli.enable`, without which no file is written. |
| `NXS-SEC-011` | The `credential` subtree is redacted by name (an inline `!f() { … }` helper may hold a secret), so the extractor classifies each helper entry (`derived.git_credential_helpers`: `store`, `cache`, `reset`, `other`). An empty value clears the helpers before it, as in Git. |
| `NXS-SSH-006`–`009` | A block's host pattern is `programs.ssh.settings.<name>.data.header` (a declared sub-option, default `Host <name>`; names starting with `Host ` or `Match ` are literal), not the attribute name. The whole `data` block is read so directives match in any letter case; legacy `matchBlocks` `extraOptions` arrive as `data.__hmSshBlockExtraOptions`. `programs.ssh.extraOptionOverrides` (`ssh.nix:601`, global directives) is read too. |
| `NXS-SSH-007` | Blocks for loopback addresses only (`localhost`, `127.*`, `::1`) are exempt (local VMs and port forwards). |
| `NXS-SSH-009` | The "risky `ProxyCommand`" half of the title is not implemented. A `LocalCommand` (the block's own or a global one) is also required: `PermitLocalCommand` alone only enables the interactive `~C` `!command` escape, and public dogfooding found it in a real configuration. |
| `NXS-TLS-003`, `NXS-SEC-011`, `NXS-SUP-009` | `programs.git.settings` is `either gitIniType (listOf gitIniType)` (`git.nix:135`): the list-of-fragments form is not extracted (known false-negative gap). Variable names match in any letter case. |
| `NXS-SEC-008` | Values may be `str`, `path`, `int`, `float`, `bool` or `null` (`home-environment.nix:289`); only strings are projected. The projection gained `hasShellExpansion` (HM exports `NAME="value"`, so `$(cat …)` and `${VAR}` are run-time lookups) and `isUri` (a URI without credentials, such as a 1Password `op://` secret reference, found in public dogfooding). |
| `NXS-NET-005` | `services.syncthing.settings.gui` user and password count as credentials. |
| `NXS-AUTH-004` | CWE-613 (catalog) is deprecated and is not mapped; CWE-524 only. |

**Extraction:** Home Manager file texts are secret-scanned like `environment.etc` (plus netrc/msmtp `password <value>` lines), and HM file sets and session variables expand only the names a user defined, not the files and variables HM's own modules generate (`~/.ssh/config`, the Git config, `LOCALE_ARCHIVE_2_27`).

**Public triage** ([experiments/M2.4-hm-rules](../../../experiments/M2.4-hm-rules/README.md), aggregate): 24 repositories, 36 HM rule inputs from 8 of them, 7 distinct finding lines: 5 TP and 2 FP (`NXS-SEC-008` on `op://` secret references), both fixed, plus three fixes found on the way (provenance of HM modules imported through computed paths, `NXS-SSH-009` without a `LocalCommand`, HM defaults as upstream defaults).

## Open questions

- (2026-12-29) Home Manager users of nix-darwin hosts (`home-manager.darwinModules.home-manager`) are not read: one public repository uses HM only there. Supporting them means the darwin pass splitting its output per user like the NixOS pass.
  - **Done (2026-12-29, public dogfooding round 3, G33):** 21 of the 81 dogfooding repositories use HM inside darwin hosts. The darwin pass extracts `home-manager.users.*` with the host and splits it per user like the NixOS pass (`hm::nested`); the input's `home_manager` carries `darwin_module: true`. Darwin hosts are listed only when a nix-darwin or nix-daemon rule is selected, so an HM-only `--select` still skips them.

- Should a nested user inherit the host's profiles? Today it does, unless overridden. A server host's desktop users might want `desktop`.
- `homeConfigurations` evaluation fails as a whole when HM assertions fail (`moduleChecks` throws on `config`). An evaluation of the raw module without assertions would need HM internals and isn't attempted.
- `homeConfigurations` for other systems (`aarch64-darwin` HM on a Linux runner): evaluation of option values works across systems in principle. This isn't verified here.

## Sources

1. Home Manager source at the fixture's pinned revision `9119e111003c5f7bacaf5c51e554f93d8c32f1f1`: `modules/programs/ssh.nix` (`settings` at line 623, `matchBlocks` with `visible = false` at line 740, removed flat options at line 570), `modules/programs/git.nix` (`settings` at line 135), `modules/programs/awscli.nix`, `modules/services/gpg-agent.nix`, `modules/services/syncthing.nix`, `nixos/common.nix` (`users = attrsOf hmModule` at line 167). Read from the Nix store, 2026-12-28.
2. Research weakness catalog, [`weakness-catalog.yaml`](../../research/02-taxonomy/weakness-catalog.yaml) `NXW-168`–`NXW-188` (severity hints, insecure conditions, sources).
3. Extractor runs on the trusted fixtures: [`experiments/M2.4-hm-rules/`](../../../experiments/M2.4-hm-rules/) (`regen.sh`, `inputs/`).
