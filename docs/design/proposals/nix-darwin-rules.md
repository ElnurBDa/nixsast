---
title: Proposed nix-darwin rule set (M3.1)
status: proposed
date: 2026-12-29
nixpkgs_ref: nixos-26.11@a70507a5bf7d
nix_darwin_ref: nix-darwin-26.11@3b80bdb26e9d
---

# Proposed nix-darwin rule set (M3.1)

> **Status: proposal.** Nothing in the "Proposed rules" sections is in the rule registry. This document uses temporary IDs (`DARWIN-PROP-NNN`) and *suggests* a registry ID for each one; the IDs, slugs and acceptance into [`mvp-rules.yaml`](../mvp-rules.yaml) are the maintainer's decision. `NXS-SEC-008`–`011`, `NXS-SSH-006`–`009`, `NXS-TLS-003`, `NXS-SUP-009`, `NXS-NET-005` and `NXS-AUTH-004` are reserved by the Home Manager work and are not used here. Part A (existing rules extended to nix-darwin) needed no new IDs and is implemented; see [architecture.md](../architecture.md) §4.4 "M3.1 nix-darwin evaluation status".

## TL;DR

- **Part A, done.** Five existing rules read options that nix-darwin `3b80bdb` has with the same meaning. They now run on `darwinConfigurations` hosts: `NXS-AUTH-001`, `NXS-SUP-002`, `NXS-SUP-003`, `NXS-SEC-006` and `NXS-SEC-004`. The nine `NXS-DAEM-*` rules already ran there. Every other eval rule reads options that nix-darwin lacks or defines differently; the reasons are in the table below.
- **Two false-positive fixes found on the way.**
  - A host with `nix.enable = false` gets no daemon or channel findings. That setting is the Determinate installer layout; it appears in 20 of the 80 nix-darwin repositories of the research corpus, counted in darwin-side files. On such a host nix-darwin writes no `nix.conf` `[V]` [1].
  - The extractor treats nix-darwin's own modules as upstream, so nix-darwin's generated `/etc` files are not scanned as the user's.
- **Part B, proposed.** 12 darwin-specific rules from the research catalog's darwin entries (`NXW-189`–`NXW-203`) and the pinned nix-darwin modules, ranked below.
  - **First slice (5):** download quarantine off, PAM sudo bypass, launchd environment secrets, application firewall off, automatic login.
  - **Second slice (6):** lower severity, rarer settings, or macOS behavior that still needs checking on a Mac.
  - **Strict tier (1):** casks without a checksum.
- **Evidence.** Every option path below was checked against the nix-darwin source at `3b80bdb` in the Nix store `[V]` [1]. Prevalence is a source grep of 94 public nix-darwin repositories (aggregate counts only); it is not an evaluation.

## How darwin rules see the configuration

| | `darwinConfigurations.<name>` |
|---|---|
| Rules that run | `surfaces` containing `nix-darwin` or `nix-daemon` (`crates/nixsast-cli/src/eval_pass/darwin.rs`) |
| Rule input | `config` / `options` / `derived` / `hints` as for NixOS, with `surface: "nix-darwin"`; options missing on darwin read as unset |
| Finding `surface` | `nix-darwin`; daemon rules keep `nix-daemon` |
| Defaults | nix-darwin's module defaults are upstream defaults (`nixpkgs_default`, `declared_at` in the framework input) |
| Default profile | `desktop` (override per target in `nixsast.toml`) |
| `nix.enable = false` | `hints.nixManaged = false`, empty nix.conf view, `lib.nix_unmanaged` holds |

nix-darwin 26.11 facts that affect rule authors `[V]` [1]:

- **nix-darwin imports no nixpkgs modules.** Its option tree is its own. `system.stateVersion` is declared in `modules/system/version.nix`, and the extractor finds the framework root from that declaration.
- **`system.defaults.alf.*` options are `mkRemovedOptionModule`, so reading them throws.** The firewall lives in `networking.applicationFirewall.*` (`modules/system/defaults/alf.nix`, `modules/networking/applicationFirewall.nix`).
- **Most `system.defaults.*` options are `nullOr`, default `null`, meaning "leave macOS alone".** A `null` is unmanaged, not insecure: MDM profiles often own these settings. The default-tier rules below fire on an explicit insecure value only.
- **Some defaults are per-user.** `system.defaults.LaunchServices` and `system.defaults.screensaver` are written for `system.primaryUser` only (`modules/system/defaults-write.nix`, `userDefaultsToList`). `loginwindow` and `SoftwareUpdate` go to `/Library/Preferences` (system-wide).
- **launchd job definitions end up in world-readable store files.** `launchd.{daemons,agents,user.agents}.<name>` become plist text through `generators.toPlist` and `environment.launchDaemons` / `launchAgents` / `userLaunchAgents` (`modules/launchd/default.nix`). That plist text, including `EnvironmentVariables`, is in `/nix/store`.
- **No nix-darwin options exist for Gatekeeper (`spctl`), FileVault or SIP status (negative result, grep of `modules/`).** Only free-form `system.defaults.CustomSystemPreferences` could touch them.

## Part A: existing rules on nix-darwin

Method: every option path of every rule's metadata was looked up in the fixture host's `options` tree (`darwinConfigurations.weak`, trusted, evaluated on the host with IFD off), then the module source was read for the paths that exist.

| Rule | Status | Evidence (nix-darwin `3b80bdb`) |
|---|---|---|
| `NXS-DAEM-001`–`009` | ran already | Same `nix.settings` / `nix.extraOptions`; `sandbox` defaults to `false`, `allowed-users` to `["*"]` (`modules/nix/default.nix`) |
| `NXS-AUTH-001` | **extended** | Only `security.sudo.extraConfig` (`nullOr lines`, default `null`) exists. It is written to `/etc/sudoers.d/10-nix-darwin-extra-config` (`modules/security/sudo.nix`), so the NOPASSWD / `!authenticate` leg applies. There is no `enable`, `wheelNeedsPassword` or `extraRules` |
| `NXS-SUP-002` | **extended** | `nixpkgs.config` is passed to nixpkgs as on NixOS (`modules/nix/nixpkgs.nix`: `inherit (cfg) config overlays`) |
| `NXS-SUP-003` | **extended** | `nix.channel.enable` (default `true`) and `nix.nixPath` exist. nixPath's own type merges attribute-set entries into `name=value` strings. The rule is silent when `nix.enable = false` |
| `NXS-SEC-006` | **extended** | `environment.etc.<name>.text` goes through `pkgs.writeText` and becomes the default `source` (`modules/system/etc.nix`, `modules/lib/write-text.nix`). There is no `mode` |
| `NXS-SEC-004` | **extended** | 5 template options exist with `types.path`: `services.cachix-agent.credentialsFile`, `services.github-runners.<name>.tokenFile`, `services.buildkite-agents.<name>.tokenPath`, `services.hercules-ci-agent.settings.{clusterJoinTokenPath,secretsJsonPath}` |
| `NXS-SSH-001`–`005`, `NXS-TLS-002`, `NXS-NET-002` | not extended | `services.openssh` has `enable` (`nullOr bool`, default `null`), `extraConfig`, `hostKeys` and `allowUsers` only. It has no `settings`, `openFirewall` or `ports`. See `DARWIN-PROP-010` |
| `NXS-SEC-001`, `NXS-SEC-002`, `NXS-AUTH-002` | not extended | `users.users.<name>` has no password options, and there is no `users.mutableUsers` or `security.loginDefs`: macOS manages passwords |
| `NXS-SEC-007` | not extended | No systemd. The launchd analog is `DARWIN-PROP-003` |
| `NXS-NET-001`, `NXS-NET-003` | not extended | No `networking.firewall`. The application firewall is a different mechanism (`DARWIN-PROP-004`) |
| `NXS-NET-004` | not extended | `services.postgresql.{enable,enableTCPIP,settings.*,authentication}` exist, but the rule's "exposed" half is a NixOS firewall opening, which darwin lacks. Prometheus, `redis.servers` and Ollama do not exist (darwin's Redis is `services.redis.bind`) |
| `NXS-DSK-001` | not extended | No `services.displayManager`. The darwin analog is `DARWIN-PROP-005` |
| `NXS-AUTH-003`, `NXS-CTR-*`, `NXS-TLS-001`, `NXS-BOOT-001`, `NXS-LOG-*` | not extended | No `security.doas`, `virtualisation.*`, `services.nginx`, `boot.loader` or `security.audit*` |
| Source rules (`NXS-SEC-003`, `-005`, `NXS-SUP-001`, `-004`–`-008`, `NXS-META-*`) | unchanged | They already run on every `.nix` file, darwin modules included. The source legs of the hybrid rules ran on darwin files before too |

Tests: Rego unit tests with darwin-shaped inputs for each extended rule. The darwin Layer 3 test (`crates/nixsast-cli/tests/eval_darwin.rs`) checks positives at exact lines in `darwin/weak.nix`, negatives in `darwin/hardened.nix`, and that `darwin/unmanaged.nix` gets no finding. The darwin canary is planted as an `/etc` password and must not appear in any output. `crates/nixsast-eval/tests/extractor.rs` adds a synthetic darwin system.

**Darwin defaults and false positives.**

| Default (`3b80bdb`) | Effect | Status |
|---|---|---|
| `nix.settings.sandbox = false` | `NXS-DAEM-003` fires on every darwin host where nix-darwin manages Nix and the sandbox is not enabled. Only 2 of 80 corpus repositories set `sandbox = true` in a darwin-side file, and 1 sets `"relaxed"` (0 and 3 of 14 dogfood repositories) | Maintainer decision (below) |
| `nix.settings.allowed-users = ["*"]` | `NXS-DAEM-002` on every managed darwin host | As designed (registry note) |
| `nix.enable = false` | nix.conf, channels and NIX_PATH are unmanaged (`handleUnmanaged`). The `nix.settings`, `nix.extraOptions` and `nix.nixPath` defaults throw when read (`managedDefault`) | **Fixed:** empty view, no findings, no evaluation error |
| nix-darwin's own `environment.etc` entries (`nix/nix.conf`, `sudoers.d/…`, `pam.d/sudo_local`, `ssh/*.d/…`) | Would have been scanned as user files. `nix.conf` text repeats `nix.extraOptions` | **Fixed:** upstream for user-scoped collections |
| `security.sudo.extraConfig = null`, `nix.channel.enable = true`, default `nixPath` (no URLs) | No finding | Covered by Rego tests |

## Part B: proposed darwin-specific rules

`likelihood` × `impact` → severity per finding-model §3.2. "Score" is the registry formula `severity_w × prevalence_w × detectability_w ÷ fp_risk_w` ([mvp-rule-catalog.md](../mvp-rule-catalog.md)). Prevalence tiers use the catalog thresholds applied to the 94 nix-darwin repositories (method below). Profiles not listed keep the default severity; `container` and `installer` do not apply to macOS hosts.

### Ranking

| Rank | Temp ID | Suggested ID / slug | Severity | Prevalence | Score | Slice |
|---|---|---|---|---|---|---|
| 1 | `DARWIN-PROP-001` | `NXS-SUP-010` `supply-chain/darwin-download-quarantine-disabled` | high | medium (11/94) | 53.3 | first |
| 2 | `DARWIN-PROP-002` | `NXS-AUTH-005` `auth/darwin-sudo-local-pam-bypass` (or fold into `NXS-AUTH-001`) | high | low (2/94) | 36.0 | first |
| 3 | `DARWIN-PROP-004` | `NXS-NET-006` `network/darwin-application-firewall-disabled` | medium | low (2/94) | 30.0 | first |
| 4 | `DARWIN-PROP-003` | `NXS-SEC-012` `secrets/launchd-environment-secret` | high | unknown | 16.0 | first (secrets first) |
| 5 | `DARWIN-PROP-005` | `NXS-DSK-002` `desktop/darwin-automatic-login` | high | rare | 13.3 | first |
| 6 | `DARWIN-PROP-006` | `NXS-SUP-011` `supply-chain/darwin-automatic-updates-disabled` | low | medium (5/94) | 20.0 | second |
| 7 | `DARWIN-PROP-008` | `NXS-DSK-003` `desktop/darwin-screensaver-password` | medium | unknown | 15.0 | second (verify on a Mac) |
| 8 | `DARWIN-PROP-009` | `NXS-SUP-012` `supply-chain/homebrew-tap-insecure-transport` | medium | rare | 15.0 | second |
| 9 | `DARWIN-PROP-007` | `NXS-AUTH-006` `auth/darwin-guest-login` | low | rare | 10.0 | second |
| 10 | `DARWIN-PROP-011` | `NXS-BOOT-002` `kernel-boot/darwin-sip-dependent-scripting-addition` | medium | rare | 10.0 | second |
| 11 | `DARWIN-PROP-010` | `NXS-SSH-010` `ssh/darwin-sshd-extra-config-weak-auth` | high | rare | 6.0 | second |
| 12 | `DARWIN-PROP-012` | `NXS-SUP-013` `supply-chain/homebrew-casks-without-checksum` | low | (condition) high | 16.7 | strict tier |

The first slice puts secrets first, then score. `DARWIN-PROP-003` scores low only because its prevalence cannot be measured by grep. It reuses the `NXS-SEC-007` machinery and closes a store leak, the top priority.

### First slice (5)

| Temp ID | Catalog | Options (`3b80bdb`) | Insecure when | L × I → severity | Profiles | FP risk |
|---|---|---|---|---|---|---|
| `DARWIN-PROP-001` | `NXW-201` (high) | `system.defaults.LaunchServices.LSQuarantine`; `homebrew.enable`, `homebrew.caskArgs.no_quarantine` | `LSQuarantine == false`, or Homebrew enabled with `caskArgs.no_quarantine == true`. Downloads lose the quarantine flag, so Gatekeeper's first-launch check does not run on them `[R]` | medium × high → high | desktop, server: high; builder, vm: medium | Low (1.5). The setting is deliberate but still a real weakening. Report that `LSQuarantine` covers only `system.primaryUser`'s domain `[V]`. `no_quarantine` is deprecated in Homebrew, per the nix-darwin description `[V]` |
| `DARWIN-PROP-002` | `NXW-193` (medium) | `security.pam.services.sudo_local.{enable,text}` (`enable` defaults to `true`; `text` is generated from `touchIdAuth` / `watchIdAuth` / `reattach` and user lines are appended) | `enable` is on and a non-comment `auth` line of `text` uses `pam_permit.so`: sudo without authentication | medium × high → high | all: high | Very low (1.0). `pam_tid.so`, `pam_watchid.so` and `pam_reattach.so` are not findings |
| `DARWIN-PROP-003` | `NXW-198` (high; environment part) | `launchd.{daemons,agents,user.agents}.<name>.environment.<name>`, `….serviceConfig.EnvironmentVariables.<name>` (`sensitive: true`) | A credential-like name with a literal value, or a token format, URL credentials or a private key. Same classifier as `NXS-SEC-007` (`scanEnvValue`): the plist text is in the world-readable store | medium × high → high | all: high; vm: medium | Low (1.5): references (`/run/…`, `*_FILE`) and placeholders are not reported |
| `DARWIN-PROP-004` | `NXW-194` (high) | `networking.applicationFirewall.enable` | `== false` (explicit). `null` means unmanaged (MDM, or the macOS default) and belongs to a strict-tier variant | medium × medium → medium | server: high; desktop: medium; builder, vm: low | Low (1.5). Never read `system.defaults.alf.*`, which throws |
| `DARWIN-PROP-005` | `NXW-190` (high) | `system.defaults.loginwindow.autoLoginUser` | A non-null user name (the darwin analog of `NXS-DSK-001`) | medium × high → high | desktop, server: high; builder: medium; vm: low | Low–moderate (1.5). macOS refuses auto-login while FileVault is on `[R]`, which the configuration does not show; use confidence `medium` |

### Second slice (6)

| Temp ID | Catalog | Options (`3b80bdb`) | Insecure when | L × I → severity | FP risk / note |
|---|---|---|---|---|---|
| `DARWIN-PROP-006` | `NXW-203` (medium) | `system.defaults.SoftwareUpdate.AutomaticallyInstallMacOSUpdates` | `== false` (`null` in strict tier) | low × medium → low | Moderate (2.0): change-controlled fleets and MDM defer updates on purpose; builder: info |
| `DARWIN-PROP-008` | `NXW-202` (medium) | `system.defaults.screensaver.{askForPassword,askForPasswordDelay}` | `askForPassword == false`, or `askForPasswordDelay > 5` | medium × medium → medium | Moderate (2.0): recent macOS reportedly ignores these `com.apple.screensaver` keys (screen lock moved to `sysadminctl -screenLock`) `[R]`. Verify on a Mac before accepting, or the rule reports a no-op |
| `DARWIN-PROP-009` | none (analog of `NXW-207` / `NXS-SUP-007`) | `homebrew.taps` (list of `{ name, clone_target, … }`) | `clone_target` starts with `http://`, `git://`, `ftp://` or `rsync://` | low × high → medium | Very low (1.0) |
| `DARWIN-PROP-007` | `NXW-189` (medium) | `system.defaults.loginwindow.GuestEnabled` | `== true`. For `null`, nix-darwin's description says the macOS default is `true` `[V]`, not checked on current macOS: strict tier | low × medium → low | Very low (1.0) on explicit `true`; 0 of 94 repositories set it, 11 set `false` |
| `DARWIN-PROP-011` | `NXW-197` (high) | `services.yabai.{enable,enableScriptingAddition}` | Both `true`. nix-darwin documents "SIP must be disabled for this to work" `[V]`, so this marks a host with SIP (partly) off | low × high → medium | Low (1.5): an indicator, not the change itself |
| `DARWIN-PROP-010` | `NXW-196` (high) | `services.openssh.{enable,extraConfig}` (written to `/etc/ssh/sshd_config.d/100-nix-darwin.conf`) | `enable == true` and a non-comment `extraConfig` line sets `PermitRootLogin yes`, `PasswordAuthentication yes`, `PermitEmptyPasswords yes` or `KbdInteractiveAuthentication yes` | medium × high → high | Moderate (2.0): sshd uses the first value it reads, and Apple's own `sshd_config` / `sshd_config.d` files may come first `[R]`, so the effective value is not visible to a static check. `allowUsers` is not proposed (macOS restricts Remote Login to admins by default `[R]`) |

### Strict tier (1)

| Temp ID | Catalog | Options | Insecure when | Severity | Note |
|---|---|---|---|---|---|
| `DARWIN-PROP-012` | `NXW-201` (checksum part) | `homebrew.{enable,casks}`, `homebrew.caskArgs.require_sha` | Homebrew enabled, casks listed, `require_sha != true` | low | Homebrew's default is `false` `[V]` (nix-darwin description), so this fires for nearly every cask user (53 of 94 repositories enable Homebrew): strict only. Casks with unversioned URLs have no checksum `[R]` |

### Not proposed

- **Homebrew `onActivation.{autoUpdate,upgrade,cleanup}` and `global.autoUpdate`.** None is a clear weakness. Updating brings fixes, and Homebrew is unpinned by design, outside `flake.lock`. These settings are common: `autoUpdate = true` in 24 of 94 repositories, `upgrade = true` in 21, `cleanup` in 36. They would be policy noise; an `info` note "Homebrew packages are not pinned" is the most to consider.
- **Homebrew `trusted` (tap trust).** nix-darwin defaults brews and casks to `trusted = true` and taps to `false` `[V]`. A user's explicit trust is not a finding.
- **Touch ID / Apple Watch for sudo, `sudo_local.reattach`.** Biometrics are an authentication factor. These are common (`touchIdAuth` in 42 of 94 repositories) and not weaknesses; `reattach` is low impact.
- **launchd daemons as root (`serviceConfig.UserName = null`) and `Sockets` exposure (`NXW-198`).** Most daemons need root, so the first part would be very noisy. Sockets are used in at most 1 of 94 repositories; revisit with evidence.
- **`nix.linux-builder` (`NXW-199`).** At the pinned nixpkgs the builder VM forwards SSH on `host.address = "127.0.0.1"` (`nixos/modules/profiles/nix-builder-vm.nix`) `[V]`. What remains is release-dependent, which is SCA territory and out of scope. A custom port forward would need the nested `nix.linux-builder.config` NixOS system (aarch64-linux) to be evaluated.
- **Login window user list and `>console` (`NXW-191`, low).** Compliance or strict tier at most.
- **Darwin network services (`NXS-NET-004` analog).** `services.postgresql.enableTCPIP` sets `listen_addresses = "*"`, and `services.redis.bind = null` means all interfaces (source comment) `[V]`. Without a managed packet filter, exposure depends on the application firewall and on Redis protected mode `[R]`. Rare in darwin files (`enableTCPIP` in 1 of 94). Candidate `NXS-NET-007` later.
- **`environment.variables` and `programs.ssh.extraConfig`.** Both are in the store (`set-environment` via `pkgs.writeText`; `ssh_config.d/100-nix-darwin.conf`) `[V]`, as on NixOS, where no rule covers them either. They belong in a cross-surface proposal.

## Implementation notes for accepted rules

1. **Registry entry.** Use `surface: nix-darwin`, metadata `surfaces: [nix-darwin]` and `detection: eval`. The darwin pass picks the rule up without further code. Read `system.defaults.*` with `null` meaning unmanaged; `object.get(…, null)` keeps it distinct from `false`.
2. **`DARWIN-PROP-003` needs extractor work.** Add `secret_scan` scanners for `launchd.{daemons,agents,user.agents}.*.environment.*` and `….serviceConfig.EnvironmentVariables.*`, reusing `scanEnvValue`. Add the three `launchd.*` collections to `userScoped`: nix-darwin's own jobs (`nix-daemon`, `nix-gc`, `linux-builder`, …) are upstream, and forcing them evaluates packages. A later step can scan `launchd.*.<name>.script` like `/etc` text.
3. **`DARWIN-PROP-002` and `-010` parse free text.** Skip comment lines (as `NXS-AUTH-001` does) and give them confidence `medium`. If the maintainer folds `DARWIN-PROP-002` into `NXS-AUTH-001`, add `security.pam.services.sudo_local.text` to its options and `NXW-193` to its weakness IDs.
4. **Layer 3.** Extend `experiments/fixtures/darwin/{weak,hardened}.nix` and `eval_darwin.rs`, as Part A did; `rules/flake.nix` has no nix-darwin input. Keep `unmanaged.nix` finding-free.

## Decisions for the maintainer

1. **`NXS-DAEM-003` on darwin.** nix-darwin's `sandbox = false` default makes it fire on nearly every managed darwin host, as `high` under the `desktop` profile. Options: keep it as is; lower it for darwin-default origin (`nixpkgs_default` on `nix-darwin`), since the darwin sandbox breaks some builds and is off upstream; or point darwin users to `sandbox = "relaxed"` (`NXS-DAEM-009`, also high).
2. **The `nix.enable = false` gate.** It is a lead decision and reversible. It also applies to NixOS hosts, where `nix.enable = false` likewise writes no `nix.conf` (`nixos/modules/config/nix.nix`, `config = mkIf cfg.enable`) `[V]`.
3. **Weakness IDs.** Add `NXW-192` to `NXS-AUTH-001`'s weakness IDs? `NXW-200` is already the daemon rules' darwin entry. This is a registry edit, so it was not made.
4. **Source rules' `surfaces`.** The source rules run on darwin files already. Adding `nix-darwin` to their metadata is documentation only and was not done.
5. **The IDs and slices above**, including whether `DARWIN-PROP-002` becomes its own ID or part of `NXS-AUTH-001`.

## Prevalence method

The method is a source grep over the cloned public repositories in `~/.cache/nixsast-corpus` (250 repositories, 80 with nix-darwin) and `~/.cache/nixsast-public-dogfood` (27 repositories, 14 with nix-darwin; the two sets are disjoint). It reads `.nix` files as text and never evaluates them. Only aggregate counts are recorded.

- A repository is counted for a darwin-only option when any of its files matches.
- A repository is counted for an option name shared with NixOS (`sudo.extraConfig`, `environment.etc`, …) only when a darwin-side file matches: one whose path contains `darwin`, `mac` or `macos`, or that sets darwin-only options.
- Counts are given as corpus + dogfood, for example `LSQuarantine = false` in 8/80 + 3/14.

Counts are upper bounds for presence and say nothing about the evaluated value, for example of `askForPasswordDelay`. Main counts, corpus/dogfood:

| Option or value | Count |
|---|---|
| `nix.enable = false` | 20/3 |
| `LSQuarantine = false` | 8/3 |
| `touchIdAuth` | 35/7 |
| `homebrew` enabled | 43/10 |
| `AutomaticallyInstallMacOSUpdates = false` | 3/2 |
| `applicationFirewall.enable = false` | 1/1 |
| `GuestEnabled = true` | 0/0 |
| `sudo_local.text` | 1/1 |
| `launchd` `EnvironmentVariables` | 8/4 |
| `enableScriptingAddition = true` | 1/0 |
| `services.openssh.extraConfig` in darwin files | 0/0 |

The script is not in the repository (it reads third-party clones). It can be rerun from the patterns above.

## Sources

1. nix-darwin source at the fixture's pinned revision `3b80bdb26e9ddd3fdf7490a9f5c6df329ab326b0`, read from the Nix store (`/nix/store/9d3vh1xl5qkajcjspmkmgb0j0swih2h9-source`, narHash matches `experiments/fixtures/flake.lock`), 2026-12-29. Files: `modules/networking/applicationFirewall.nix` (options at lines 19–54); `modules/system/defaults/alf.nix` (removed options); `modules/system/defaults/loginwindow.nix` (`autoLoginUser` line 28, `GuestEnabled` line 38); `modules/system/defaults/screensaver.nix`; `modules/system/defaults/SoftwareUpdate.nix`; `modules/system/defaults/LaunchServices.nix`; `modules/system/defaults-write.nix` (per-user domains, lines 16–57); `modules/homebrew.nix` (`onActivation` line 108, `global` line 243, taps line 306, `caskArgs.require_sha` / `no_quarantine` lines 478 and 485); `modules/security/pam.nix`; `modules/security/sudo.nix`; `modules/services/openssh.nix`; `modules/programs/ssh.nix`; `modules/launchd/default.nix` (plist text lines 15–18, 233–236); `modules/launchd/launchd.nix` (`UserName` line 39, `EnvironmentVariables` line 268, `Sockets` line 790); `modules/services/yabai/default.nix` line 38; `modules/nix/default.nix` (`managedDefault` line 190, `nix.enable` line 244, `channel.enable` line 480, `nixPath` line 496, `config = handleUnmanaged` line 817); `modules/nix/nixpkgs.nix` lines 91–103; `modules/nix/linux-builder.nix`; `modules/system/etc.nix`; `modules/lib/write-text.nix`; `modules/services/redis/default.nix`; `modules/services/postgresql/default.nix`; `modules/environment/default.nix`.
2. nixpkgs `a70507a5bf7d` (`/nix/store/6v4r224yjczqbklqvimrdxasdyal5y56-source`): `nixos/modules/config/nix.nix` line 432, `nixos/modules/config/nix-channel.nix` line 83, `nixos/modules/profiles/nix-builder-vm.nix` lines 23–25.
3. Research weakness catalog, [`weakness-catalog.yaml`](../../research/02-taxonomy/weakness-catalog.yaml), `NXW-189`–`NXW-203` (severity hints, insecure conditions).
4. `[R]` items are macOS and Homebrew behavior not checked on a Mac here: Gatekeeper and quarantine, FileVault versus auto-login, screensaver keys on current macOS, sshd include order, Redis protected mode, cask checksums. They are flagged where used and need verification before the affected rules are accepted.
