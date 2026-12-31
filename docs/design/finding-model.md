---
title: Finding Model Specification (v1)
phase: 6
step: 6.4
status: living
date: 2026-12-27
nixpkgs_ref: nixos-26.11@a70507a5bf7d
schema_version: 1
---

# Finding Model Specification (`v1`)

> **Status:** Implementation-ready design specification consolidating Phase 4 Tracks 4.1–4.4 and reconciling all 7 cross-track inconsistencies recorded in [Phase 4 SUMMARY](../research/04-product/SUMMARY.md). Implemented in `crates/nixsast-core` and `schemas/finding-model.v1.schema.json` (M1). ADR-0001–0010 are accepted, including [ADR-0008](../decisions/0008-incomplete-evaluation-exit-code.md) (exit code 3 for incomplete evaluation, 2026-12-29).

## 1. Reconciliation of Phase 4 cross-track contradictions

This spec and [rule-format.md](rule-format.md) are authoritative for implementation, resolving all 7 Phase 4 inconsistencies:

| # | Topic | Conflicting Phase 4 drafts | Authoritative resolution |
|---|---|---|---|
| **1** | **Rule ID format** | 4.1: `NXS-<DOMAIN>-NNN` + `<ns>/<slug>`; 4.2: `NXS001`/`NXS154`; 4.4: `NXS012` | **Dual domain-prefixed scheme** (`NXS-<DOMAIN>-NNN` + `<ns>/<slug>`) everywhere (CLI, JSON, SARIF, LSP, waivers, baselines). |
| **2** | **Native JSON fields & enums** | 4.1: `ScanReport`/`Finding` (`origin` snake_case, `weakness_ids[]`, `fingerprints.{primary,structural}`, `remediation`, `active_profiles[]`, `location`); 4.2: kebab-case `origin`, `catalog_id`, `fingerprint`, `fix`, `context_profile`, `primary_location`, `run_metadata` | **4.1 `ScanReport` / `Finding` schema** (§10) is authoritative for `--format json`. Kebab-case or camelCase keys appear only inside external adapters (e.g., SARIF `properties`). |
| **3** | **Inline suppression grammar** | 4.1: `# nixsast-(ignore\|expect\|ignore-file): <ID> reason: <text>`; 4.2: `# nixsast: ignore/expect`; 4.4: `# nixsast-ignore: <id> -- <reason>` | **4.1 grammar** (§7.1) across parser, CLI, and LSP quickfix. |
| **4** | **Exit codes** | 4.2: `0`/`1`/`2`; 4.3: `0`/`1`/`2` + optional `3` | **`0`/`1`/`2`/`3`** (§9.2), keeping `3` distinct for partial-eval / unreadable-option errors (`--eval-errors=fail`) and pairing `--eval-errors=warn` with SARIF `executionSuccessful: false`. |
| **5** | **CLI verb & flag names** | 4.3: `nixsast scan`, `--include-companion`; 4.1: `--scan-companions`, `--disable-inline-suppressions`; 4.4: `nixsast check`, `disable-inline-suppressions = true` | **`nixsast scan`** (§9.1), **`--scan-companions`** (default `false`), **`--disable-inline-suppressions`** (`suppression_policy.allow_inline = false`), **`--eval-errors=fail\|warn`**. |
| **6** | **GitHub `locations[]` & GitLab staging** | 4.3: `1,000`/`100` limit, `codequality` + native `sarif` (M2); 4.2: flags `github/docs` conflict (`1,000`/`100` vs `max 10`, index `0` only), `gitlab-sast` `v15.2.5` + `codequality` (v1.x) | Always emit **1 primary `location`** + `relatedLocations[]`. Target **`gitlab-codequality`** (Free) + **native GitLab `sarif`** (Ultimate GA 19.2+, `--exit-zero`); defer `gitlab-sast` `v15.2.5` unless pre-19.2 self-managed demand warrants it. |
| **7** | **Sample severities & placeholder URIs** | 4.1: `PermitRootLogin = "yes"` on `server` = `critical` (`9.5`), `$id` `https://nixsast.org/...`; 4.2: `NXS001` = `7.5` (`high`), `https://example.invalid/nixsast` | Align all severities with the **§3 matrix** (`PermitRootLogin = "yes"` on `server` → `critical` / `9.5`). Keep **placeholder URIs** (`https://example.invalid/nixsast/...`) until domain ownership clears trademark & employer checks ([ADR-0005](../decisions/0005-license.md)). |

---

## 2. Dual rule IDs, namespaces & lifecycle

Every shipped rule carries two immutable user-facing identifiers printed together (`[NXS-SSH-001] ssh/permit-root-login`), separate from Phase 2 research taxonomy IDs (`NXW-001`–`NXW-217` in [weakness-catalog.yaml](../research/02-taxonomy/weakness-catalog.yaml)):

- **`id` (`RuleCode`):** Domain-prefixed immutable code (`NXS-<DOMAIN>-NNN`), matching:
  `^(NXS-(AUTH|SSH|SEC|NET|DAEM|SUP|BOOT|SND|TLS|LOG|CTR|FS|DSK|META)-[0-9]{3}|SC[0-9]{4}|STX-[0-9]{3})$`
- **`slug` (`RuleSlug`):** Human-readable namespaced slug (`<ns>/<slug>`), matching `^[a-z][a-z0-9-]*/[a-z][a-z0-9-]*$`.
- **`aliases[]`:** Prior IDs/slugs accepted automatically by suppressions, configs, and waivers (with deprecation warning) and exported to SARIF `reportingDescriptor.deprecatedIds`.
- **`weakness_ids[]`:** One-to-many or many-to-one traceability back to `NXW-NNN` catalog entries.
- **`lifecycle`:** `active | experimental | deprecated | removed`. When `deprecated`, `superseded_by` is required. Retired codes are **never reused**.
- **`tier`:** `default` (on out of the box), `strict` (opt-in hardening), `compliance` (benchmark-driven), or `experimental` (incubating).

| Prefix | Slug namespace | Scope / Phase 2 category |
|---|---|---|
| `NXS-AUTH-NNN` | `auth/<slug>` | `authentication` (non-SSH auth: sudo, PAM, `users.*`) |
| `NXS-SSH-NNN` | `ssh/<slug>` | OpenSSH server (`services.openssh.*`) and HM client (`programs.ssh.*`) |
| `NXS-SEC-NNN` | `secrets/<slug>` | `secrets` (store-bound plaintext, `*File` vs value, `types.path`) |
| `NXS-NET-NNN` | `network/<slug>` | `network-exposure` (firewall, `openFirewall`, wildcard binds) |
| `NXS-DAEM-NNN` | `nix-daemon/<slug>` | `nix-daemon` (`trusted-users`, `allowed-users`, `sandbox`, substituters) |
| `NXS-SUP-NNN` | `supply-chain/<slug>` | `supply-chain` (flakes, fetchers, `nixConfig`, `flake.lock`, companion files) |
| `NXS-BOOT-NNN` | `kernel-boot/<slug>` | `kernel-boot` (bootloader, sysctls, kernel params, initrd) |
| `NXS-SND-NNN` | `sandbox/<slug>` | `service-sandboxing` (systemd units, `DynamicUser`, wrappers) |
| `NXS-TLS-NNN` | `crypto-tls/<slug>` | `crypto-tls` (TLS versions, ciphers, ACME, Postfix/nginx) |
| `NXS-LOG-NNN` | `logging-audit/<slug>` | `logging-audit` (`auditd`, `journald`, `timesyncd`) |
| `NXS-CTR-NNN` | `containers/<slug>` | `containers-virt` (NixOS containers, Docker, Podman, libvirt) |
| `NXS-FS-NNN` | `filesystem/<slug>` | `filesystem` (mount options, `tmpfiles`, `environment.etc` modes) |
| `NXS-DSK-NNN` | `desktop/<slug>` | `desktop` (display manager, `autoLogin`, X11, darwin GUI defaults) |
| `NXS-META-NNN` | `meta/<slug>` | Meta-diagnostics (`001` unused/stale directive, `002` malformed directive, `003` missing/short `reason:`, `004` expired waiver) |
| `SC####` | `shellcheck/<slug>` | Reserved for delegated `ShellCheck` findings |
| `STX-NNN` | `statix/<name>` | Reserved for delegated `statix` AST findings |

> **Policy vs. security note (`NXW-215` split):** Do not conflate licensing policy (`allowUnfree = true`) with security misconfigurations (`permittedInsecurePackages`, `NXW-122`). Policy advisories belong at `info` / `strict` (or `other`), keeping `default` findings security-focused (Phase 5 finding, [Phase 5 SUMMARY](../research/05-corpus/SUMMARY.md)).

---

## 3. Severity, risk score, confidence, categories & CWE

NixSAST separates *severity if exploited* from *analyzer certainty*.

### 3.1 Five-level `severity`

| Value | Definition | Representative NixSAST examples |
|---|---|---|
| `critical` | Direct remote/local root or system takeover, plaintext prod secret/private key in `/nix/store`, disabled build signatures (`require-sigs = false`) or build sandbox (`nix.settings.sandbox = false`), or password-enabled root SSH (`PermitRootLogin = "yes"`) on a `server` | `NXS-SSH-001` (`"yes"` on `server`), `NXS-DAEM-001` (non-root `trusted-users` on `server`), `NXS-DAEM-003` (`sandbox = false`), `NXS-DAEM-004` (`require-sigs = false`), `NXS-SEC-003` (`readFile`/path-literal secret) |
| `high` | Major privilege-escalation enabler, disabled firewall on exposed host, SSH password/kbd-interactive auth, unpinned RCE in `flake.nix`/`shellHook`, `nix.settings.sandbox = "relaxed"`, `allowed-users = ["*"]` (default/multi-user) | `NXS-DAEM-002` (`allowed-users = ["*"]`, multi-user), `NXS-DAEM-009` (`sandbox = "relaxed"`), `NXS-NET-001` (`firewall.enable = false`) |
| `medium` | Defense-in-depth weakening, missing audit/logging, permissive `allowed-users = ["*"]` on standard server, key-only root SSH (`"prohibit-password"`), weak ciphers, incomplete systemd sandboxing | `NXS-SSH-001` (`"prohibit-password"`), `NXS-BOOT-001` (`systemd-boot.editor = true` on `server`) |
| `low` | Minor hardening gap or small-blast-radius convenience setting in context | `NXS-AUTH-002` (`users.mutableUsers = true` on `server`), `NXS-NET-002` (SSH `openFirewall` on `vm`), `NXS-BOOT-001` on `vm` |
| `info` | Advisory/policy note or finding downgraded by context profile (`installer`, `builder`/`ci`, or `network_perimeter = "external"`) | `trusted-users = ["builder"]` on `builder`, `allowUnfree = true` |

### 3.2 `likelihood`, `impact`, and derived `risk_score` (`0.0`–`10.0`)

- `likelihood`: `high | medium | low` (reachability by the rule's threat persona P1–P5 from [threat-model.md](../research/02-taxonomy/threat-model.md)).
- `impact`: `high | medium | low` (worst-case CIA impact across STRIDE boundaries TB1–TB8b).
- Deterministic `risk_score` lookup (`[0.0, 10.0]`, 1 decimal place; rules may specify an explicit override such as `10.0` for verified root key leakage or `0.0` for pure `info`):

| `likelihood` \ `impact` | `low` | `medium` | `high` |
|---|---|---|---|
| **`high`** | `4.5` (`medium`) | `7.5` (`high`) | `9.5` (`critical`) |
| **`medium`** | `2.5` (`low`) | `5.5` (`medium`) | `8.0` (`high`) |
| **`low`** | `1.0` (`info`/`low`) | `3.5` (`low`) | `6.0` (`medium`) |

Every `Finding` records both `default_severity` (from `RuleMetadata`) and `effective_severity` (after context profile and `nixsast.toml` overrides).

### 3.3 `confidence`, `subcategory`, 13 `categories`, and active `cwe`

- **`confidence`:** `high` (exact evaluated option value, missing `flake.lock`, confirmed store path literal), `medium` (hybrid heuristic, freeform `sshd_config`/`extraConfig` parsing, AST-scoped entropy), or `low` (partial source-only fallback when eval skipped/failed, unresolved `mkIf` guard).
- **`subcategory`:** subset of `["vuln", "audit", "secure-default"]`.
- **`category` (13 exact Phase 2 values):** `authentication`, `containers-virt`, `crypto-tls`, `desktop`, `filesystem`, `kernel-boot`, `logging-audit`, `network-exposure`, `nix-daemon`, `other`, `secrets`, `service-sandboxing`, `supply-chain`.
- **`cwe`:** unique array matching `^CWE-[1-9][0-9]*$`, containing **active MITRE CWE IDs only**. Deprecated CWEs (e.g., `CWE-377`, [compliance-mapping.md](../research/02-taxonomy/compliance-mapping.md)) are rejected by CI schema validation.
- **Compliance frameworks:** `cwe` lives directly on `RuleMetadata`; `stig`, `cis` (**IDs only, zero verbatim prose**), `nist_800_53`, and optional/post-MVP frameworks (`srg`, `anssi`, `nis2`, `dora`, `cra`, `iso_27001`) are decoupled into `controls/*.yaml` (see [rule-format.md](rule-format.md)) and materialized into `Finding.compliance[]` at scan time.

---

## 4. Six context profiles (`H9`)

Per Phase 2/4 validation and Gate A approval, NixSAST ships **6 context profiles** plus **`all`** (unfiltered union/default):

| Profile | Description | Advisory auto-detection hint (`nixos-26.11@a70507a5bf7d`) |
|---|---|---|
| `server` | Headless production or homelab host exposed to LAN/Internet | Default fallback when no other hint matches |
| `desktop` | Personal workstation / laptop (GUI, untrusted Wi-Fi, theft risk) | `config.services.displayManager.enable == true` |
| `vm` | Hypervisor-managed guest VM | Explicit config (no single safe default heuristic) |
| `container` | OCI/Docker/LXC/NixOS declarative container | `config.boot.isContainer == true` |
| `installer` | Live ISO / rescue media (`profiles/installation-device.nix`) | `config.system.nixos.variant_id == "installer"` |
| `builder` *(alias: `ci`)* | Dedicated remote builder / CI runner (`profiles/nix-builder.nix`) | `virtualisation.darwin-builder` defined or `nix.sshServe.enable == true` |

### 4.1 Representative severity matrix

Verified against `nixos-26.11@a70507a5bf7d` (`installation-device.nix`, `nix-builder.nix`) and `nix-darwin-26.11@3b80bdb26e9d`:

| Option / weakness | `server` | `desktop` | `vm` | `container` | `installer` | `builder` / `ci` |
|---|---|---|---|---|---|---|
| `services.openssh.settings.PermitRootLogin = "yes"` | `critical` (`9.5`) | `high` | `medium` | `medium` | `n/a` | `high` |
| `users.users.<name>.initialHashedPassword = ""` | `critical` | `high` | `medium` | `low` | `n/a` | `high` |
| `security.sudo.wheelNeedsPassword = false` | `high` | `high` | `medium` | `low` | `n/a` | `medium` |
| `services.getty.autologinUser` / `displayManager.autoLogin.enable = true` | `high` | `high` | `low` | `n/a` | `n/a` | `info` |
| `boot.loader.systemd-boot.editor = true` | `medium` | `high` | `low` | `n/a` | `n/a` | `low` |
| `nix.settings.trusted-users` non-root | `critical` | `high` | `medium` | `high` | `n/a` | `info` *(for `"builder"` only; `high` if `*` / other)* |
| `nix.settings.allowed-users = ["*"]` | `medium` *(`high` multi-user)* | `low` | `low` | `medium` | `info` | `high` |
| `nix.settings.sandbox = false` *(note `nix-darwin` default `false`!)* | `critical` | `high` | `high` | `high` | `high` | `critical` |
| `nix.settings.accept-flake-config = true` | `critical` | `high` | `high` | `high` | `high` | `critical` |
| `networking.firewall.enable = false` | `critical` *(see §4.2)* | `high` | `medium` | `low` | `high` | `high` |
| `security.auditd.enable = false` | `medium` | `low` | `low` | `n/a` | `n/a` | `medium` |
| Store-bound secrets | `critical` | `critical` | `high` | `critical` | `info` | `critical` |

### 4.2 Composition & `network_perimeter = "external"`

1. **Strictest-wins multi-role composition:** When a target declares multiple profiles (e.g., `profiles = ["desktop", "server"]`):
   $$\text{severity}_{\text{eff}} = \max_{p \in \text{profiles}} \text{severity}(r, p)$$
   A rule is `n/a` **only** if `n/a` in **every** active profile.
2. **Sub-target overrides:** Declarative containers (`containers.<name>`) or embedded Home Manager users (`home-manager.users.<name>`) may declare scoped overrides in `nixsast.toml` (e.g., `profiles.targets."nixosConfigurations.prod/containers.untrusted"`).
3. **`network_perimeter = "external"`:** Downgrades perimeter-firewall rules (`external_firewall_sensitive: true`, e.g., `networking.firewall.enable = false`, `networking.applicationFirewall.enable`) from `critical`/`high` → `info` (keeping them visible as an acknowledged assumption with `external_firewall_applied: true`, plus `network_perimeter_ref` and `network_perimeter_reason`). **Never** suppresses service-level auth, TLS, wildcard bind, or `openFirewall` hygiene rules.

---

## 5. Origins, dual-location upstream defaults & secret redaction

### 5.1 Four authoritative `origin` values

Classified longest-prefix-first after path normalization (`posixpath.normpath`) and stripping `, via option ...` suffixes (`lib/types.nix:1996`, [provenance.md](../research/03-feasibility/provenance.md)):

| `origin` | Meaning | Location fields | Who fixes it |
|---|---|---|---|
| `user_config` | Defined in scanned repository (`.nix`, `flake.nix`, `flake.lock`) | `file` (required) + `span` (`line:col` via `rnix-parser` CST) | Repo author; inline suppression permitted |
| `third_party_module` | Defined in a flake input or imported external module (non-`nixpkgs` store prefix checked *before* `self`) | `input_name`, `input_rev`, `file` (resolved via consumer `flake.nix` AST fallback when `modulesLocation` misattributes to `nixpkgs/flake.nix`) | Override in `user_config` or report upstream; Tier 2/3 suppression |
| `nixpkgs_default` | Inherited upstream default (`highestPrio >= 1000`, e.g., `1500` `mkOptionDefault`) — no user line | **Dual-location:** `declared_at` (upstream `declarationPositions[0]` + `ref`) **+** user host anchor (`file` + optional `span`, e.g., `nixos/weak.nix:1:1` or sibling `enable` line) | Add explicit hardening setting in `user_config`; Tier 2/3 suppression |
| `companion_file` | Found in opt-in non-`.nix` file (`.envrc`, CI YAML, `Makefile`/`justfile`, `*.sh`) when `--scan-companions` is enabled | `file` (required) + `span` | Fix in companion file |

*Note on `nixpkgs_module` merges (`highestPrio < 1000`, e.g., `nix.settings.trusted-users` merging `nix.nix` `["root"]` + user `["@wheel"]`):* the winning `Finding.location.origin` is `user_config` when any winning definition lies in `self`, with the `nixpkgs` contributor recorded in `evidence.override_chain[]`. Each chain entry may carry the defining `span` in a repository file when provenance knows it (maintainer decision D3, 2026-12-29; additive, `schema_version` 1); for list options merged from several user files, the finding itself points at the definition that holds the reported element when exactly one does (M2 item 4).

### 5.2 Hard secret-redaction invariant

Plaintext secrets (passwords, private keys, API tokens, `hashedPassword` strings) **must never leave Nix evaluation or appear in any output format** (CLI, JSON, SARIF, LSP hover, `.nixsast-baseline.json`, caches, or test logs):

1. Inside the Nix extractor ([rule-format.md](rule-format.md) §1.1), sensitive options emit structural booleans/metadata only (`isSet`, `valueType`, `isEmpty`, `isInStore`, `startsWithRunSecrets`, `hasInlineSecretKey`, `hashScheme`, and `length`, which the extractor always emits as `null`: a length would narrow brute-forcing) and **drop `d.value`** from `definitionsWithLocations`.
2. In the JSON Schema (§10), `Evidence` enforces a hard invariant:
   ```json
   {
     "if": { "properties": { "redacted": { "const": true } } },
     "then": { "not": { "required": ["actual_value"] } }
   }
   ```
3. CI tests fail if any finding with `redacted: true` contains `actual_value` or if any redacted fixture emits raw sentinel tokens.

---

## 6. Dual line-independent SHA-256 fingerprints

Every `Finding` carries two versioned SHA-256 digests (`^sha256:[0-9a-f]{64}$`, `version: "v1"`), plus optional `legacy[]` during rule-rename migration windows:

| Finding class | `primary` pre-image (dedup, baselines, waivers) | `structural` pre-image (cross-host / refactor grouping) |
|---|---|---|
| **Eval (`user_config`, `nixpkgs_default`, `third_party_module`)** | `v1\|eval\|<rule_id>\|<target>\|<canonical_option_path>\|<norm_value_digest>` | `v1\|eval\|<rule_id>\|<canonical_option_path>\|<norm_value_digest>` |
| **Hybrid (eval + AST span)** | Same as **eval**; append `\|<ast_anchor_key>` when one option emits multiple items (`environment.etc."foo".text`, `users.users.<name>.password`) | Omit `<target>` |
| **Source-only (`.nix`)** | `v1\|src\|<rule_id>\|<repo_rel_path>\|<ast_scope_path>\|<norm_snippet_digest>\|<ordinal>` | `v1\|src\|<rule_id>\|<norm_snippet_digest>` |
| **Companion file** | `v1\|comp\|<rule_id>\|<repo_rel_path>\|<logical_anchor>\|<norm_snippet_digest>\|<ordinal>` | `v1\|comp\|<rule_id>\|<norm_snippet_digest>` |

**Normalization invariants:**
- No raw line or column numbers appear in either pre-image.
- Eval-backed fingerprints omit defining `.nix` paths so moving options across modules preserves `primary`.
- Values use RFC 8785 / JCS canonical JSON before hashing; attribute paths are canonicalized across dotted, nested, `with`, and quoted keys.
- `<ordinal>` (`0`, `1`, …) is sorted by AST scope order within identical `(file, scope, snippet_digest)` tuples.
- **Secret-digest hygiene (baseline safety):** Do **not** store unkeyed `sha256(secret)` or `secret_digest_prefix` for short/low-entropy values inside committed `.nixsast-baseline.json` files (prevents offline dictionary brute-forcing of leaked passwords). For redacted secret findings, omit `secret_digest_prefix` from baselines and key `norm_value_digest` on `<kind>\|<length_bucket>` (or a repo-local HMAC key when configured for non-committed local runs).
- **Source snippets carry the identifying value (implemented 2026-12-28).** `<norm_snippet_digest>` hashes the sink *and* the non-secret value that identifies the weakness, so replacing one trusted cache, key, sudo grant or remote reference with another yields a new `primary` instead of staying suppressed by a baseline or waiver keyed on the old one. This was found in the M1.8 calibration: seven repositories shared one `NXS-SUP-001` fingerprint. Per rule:

  | Rule | Snippet adds |
  |---|---|
  | `NXS-SUP-001` | the value, whitespace-collapsed; list items sorted, so reordering does not count as a change. `access-tokens` adds **no** value |
  | `NXS-AUTH-001` | `extraRules`: the grant's principals (`users`/`groups`/`runAs`) and its command entry; `extraConfig`: the `NOPASSWD` lines |
  | `NXS-SEC-004` | the path literal (inline `writeText` content is never included) |
  | `NXS-SEC-005` | the helper's file-name argument (never the text) |
  | `NXS-SEC-006` | the secret-like key name (never the value) |
  | `NXS-SUP-005` | the offending command, with URLs stripped of credentials; nothing when the same line also holds a secret |
  | `NXS-SUP-006` | the remote flake reference, with credentials stripped |

  Already value-bearing: `NXS-SEC-003` (path), `NXS-SUP-003` (search path), `NXS-SUP-004` and `NXS-SUP-007` (sanitized URL), `NXS-SUP-008` (attribute and placeholder kind). **Secrets never enter a pre-image.**
- **Hybrid rules: one fingerprint per leg (audit `C10`).** The source leg of a hybrid rule uses the **source** pre-image, and the eval leg uses the **eval** pre-image. A source finding has no evaluated target and no normalized evaluated value, so it cannot be computed in the eval form. When both legs see the same weakness, the CLI keeps only the eval finding: a source finding inside the binding span that an eval finding of the same rule points to is dropped. Consequences for baselines and waivers:
  - A target scanned with evaluation and then without it (e.g. the sandbox became unavailable) changes the finding's `primary`, so the source-only run's finding is new. Waivers that should hold in both modes should key on `rule_id + option_path` (Tier 3 precedence §7.4) rather than on `fingerprint`.
  - `structural` is likewise per leg.

### 6.1 Grouping across targets (implemented 2026-12-29; defaults pending maintainer confirmation, D1)

The same weakness on several targets (one line of a module that many hosts import, or one upstream default that every host inherits) is one finding per target in the report, because `primary`, profiles, waivers and baselines are per target (§§4, 6, 7). Reporters can show such findings once, as an **entry** with the list of its targets (public dogfooding G28; the M2 item 4 audit's option A, plus its option B behind a flag). `structural` alone is not a grouping key: its eval pre-image omits the defining file, so it would merge one value set on different lines, or a user line with an upstream default.

| Finding has | Group key |
|---|---|
| a file (`user_config`, source and companion findings) | `rule_id`, `origin`, `location.file`, `span.start_line`, `span.start_col`, `structural`, `effective_severity`, suppression state, `message` |
| no file (`nixpkgs_default`, `third_party_module`) | `rule_id`, `origin`, `option_path`, `structural`, `declared_at.file`, `input_name`, `effective_severity`, suppression state, `message` |

- **Suppression state** is whether the finding is active plus its whole `suppression` record (tier, kind, status, source, reason, owner, ticket, expiry), so a waiver on one host never hides, or is shown for, another host's finding.
- Three **safety components** only ever split entries: `evidence.redacted`, so an entry never carries another host's redaction state; `remediation.summary`, so per-surface fixes (decision D2) are never shown for the wrong platform; and `compliance[]` *(2026-12-29)*, so one line shared by a NixOS and a nix-darwin host is two entries when only the NixOS finding cites STIG IDs (decision D4).
- An entry holds **at most one finding per target**, so "on N hosts" always counts N findings. Upstream defaults are grouped even when their `user_anchor` differs per host; the anchors are then listed per host.
- Not normalized: the Home Manager user prefix. `home-manager.users.alice.home.file…` on a NixOS host and `home.file…` on a standalone home have different option paths, so different `structural` digests, and stay two entries even on the same line; the text formats then name each entry's target (open question for the maintainer: strip the prefix in the key).
- **Where:** `pretty`, `grouped` and `compact` group by default (`--no-group-targets` lists every target's finding). `sarif`, `gitlab-codequality` and `junit` keep one result per finding unless `--group-targets` is passed (the two flags conflict). `json` is never grouped and its schema is unchanged.
- **Group fingerprint** (`--group-targets` only): `sha256("v1|group|<structural>|<file>")`, where `<file>` is `location.file`, else `declared_at.file`, else empty. Like the other fingerprints it does not depend on lines, nor on which or how many targets share the entry. Entries that would still collide (one value on two lines of one file, or one line suppressed on some hosts only) get `|<n>` appended in a fixed order (active first, then the most severe, then by position and message), so a suppressed entry never shares a fingerprint with an active one. Turning `--group-targets` on changes every SARIF and Code Quality fingerprint once, so GitHub and GitLab close the old alerts and open new ones.

---

## 7. Three-tier suppressions & precedence

### 7.1 Tier 1 — Inline Nix comments (authoritative grammar)

```nix
# Single binding (applies to immediately following attribute/expression)
# nixsast-ignore: NXS-SSH-001 reason: Break-glass bastion; restricted by WireGuard ACL
services.openssh.settings.PermitRootLogin = "prohibit-password";

# Self-cleaning expectation (emits NXS-META-001 once the weakness is gone)
# nixsast-expect: ssh/password-auth reason: Legacy vendor deploy until 2027-03-01 (SEC-412)
services.openssh.settings.PasswordAuthentication = true;

# Multiple IDs (comma-separated) or trailing same-line comment
nix.settings.trusted-users = [ "root" "@wheel" ]; # nixsast-ignore: NXS-DAEM-001 reason: Single-user workstation

# File-wide scope (before first top-level Nix expression, after optional doc comment)
# nixsast-ignore-file: NXS-SEC-004, NXS-SUP-002 reason: Synthetic test fixture
```

Formal grammar (case-sensitive, single optional space after `#`):
```text
directive := "#" " "? "nixsast-" ("ignore" | "expect" | "ignore-file") ":" SP id_list SP "reason:" SP text
id_list   := rule_ref ("," SP? rule_ref)*
rule_ref  := RuleCode | RuleSlug          # aliases accepted with deprecation warning; bare `all` forbidden by default
text      := non-empty string (min_len >= 8 chars default)
```

- **Meta-diagnostics (never fail silently):**
  - `NXS-META-001` (`meta/unused-directive`): unused `nixsast-ignore:` or unmatched `nixsast-expect:` (`warn` by default, `error` in `--strict`, auto-removable via `--fix` once autofix lands, M3.2).
  - `NXS-META-002` (`meta/malformed-directive`): bad syntax, unknown rule ID, or forbidden bare wildcard `all`.
  - `NXS-META-003` (`meta/missing-reason`): missing or too-short `reason:` (`warn` in dev; `error` on `high`/`critical` in `--strict` or when `require_reason = true`).
  - `NXS-META-004` (`meta/expired-waiver`): active waiver past `expires_at` (stops suppressing immediately).
- **Stacked comments:** Consecutive `# nixsast-*:` lines directly above a binding all apply to that binding.
- **CI lockdown:** `--disable-inline-suppressions` (or `suppression_policy.allow_inline = false`) disables all Tier 1 comments.
- **No user line?** `nixpkgs_default` and `third_party_module` findings have no user line to annotate; suppress them via Tier 2 or Tier 3.

### 7.2 Tier 2 — `nixsast.toml`

Single repo-root TOML file (discovered upward, overridable via `--config`, validated by `nixsast config verify`):

```toml
schema_version = 1
mode = "sandboxed-eval"          # or "source-only"; never "trusted-eval" (command line only)
scan_companions = false
source_fallback = false          # ADR-0009 (opt-in): eval rules on source literals when nothing is evaluated
eval_budget = "1h"               # can only lower --eval-budget (default "2h"); 0 = unlimited is ignored
max_eval_targets = 200           # can only lower --max-eval-targets (default 1000)
prefetch_store_cap = "2GiB"      # can only lower --prefetch-store-cap (default "4GiB"); always positive

[profiles]
default = ["server"]

[profiles.targets."nixosConfigurations.laptop"]
profiles = ["desktop", "server"]

[profiles.targets."nixosConfigurations.cloud-web"]
profiles = ["server"]
network_perimeter = "external"
network_perimeter_ref = "infra/terraform/sg.tf#aws_security_group.web"
network_perimeter_reason = "Ingress restricted to CloudFront/ALB SG in OpenTofu."

[rules]
select = ["default"]             # replaces default set (explicit)
extend-select = ["strict"]       # merges with select
ignore = []

[rules.severity]
"NXS-LOG-001" = "low"

[rules.per-path-ignores]
"tests/fixtures/**/*.nix" = ["NXS-SEC-001", "NXS-AUTH-002"]

[suppression_policy]
allow_inline = true
require_reason = true
unused_directive = "warn"        # "off" | "warn" | "error"
allow_wildcard = false
forbidden_rules = ["NXS-DAEM-004"]   # require-sigs-disabled must never be suppressed
```

CLI `--ignore` / `--extend-select` **extend** `nixsast.toml` rather than clobbering it.

**Implementation (M1.1, 2026-12-27; `crates/nixsast-policy/src/config.rs`).** Where this section left behaviour open, the implementation decides as follows:

| Topic | Behaviour |
|---|---|
| Selection vs. suppression | `select` / `extend-select` and CLI `--select` / `--extend-select` / `--ignore` decide which rules run (§7.4 level 2); unselected rules produce no findings and are not listed in `report.rules`. `rules.ignore` and `per-path-ignores` are **suppressions** (level 5): the rule runs and its findings are kept with `suppression.tier = "config"` (SARIF `kind: "external"`). CLI `--select` replaces the file's `select`; `--extend-select` and `--ignore` add to the file. |
| Default selection | The `default` tier. `strict`, `compliance` and `experimental` rules run only when selected. `NXS-META-*` are always selected unless named in `--ignore`. |
| Selectors | Rule ID, slug or alias; tier; `all`; ID prefix (`NXS-SSH`); slug glob (`ssh/*`); `category:<name>`. A selector that names no rule in the running build is an error. Aliases work with a deprecation warning (§2). |
| `forbidden_rules` | Always selected; `--ignore`, `rules.ignore` or `per-path-ignores` naming one is an error (exit `2`); an inline directive naming one suppresses nothing for it and raises `NXS-META-002`. |
| Strictness | `schema_version = 1` is required; unknown keys, unknown profiles or severities, bad globs, and `network_perimeter` values other than `"external"` are errors with line and column. A discovered file that is a symlink or over 1 MiB is refused. Discovery stops at the repository root. Schema: [`schemas/nixsast-config.v1.schema.json`](../../schemas/nixsast-config.v1.schema.json). |
| Profiles | `--profile` > `profiles.targets."<target>"` > detection from the evaluated configuration > `profiles.default` > `server`. |
| `unused_directive = "error"` | An active `NXS-META-001` fails the scan (exit `1`) whatever `--fail-on` says. |
| `network_perimeter = "external"` | Findings of rules with `external_firewall_sensitive: true` on that target become `info` with `external_firewall_applied: true`; the reason and reference are appended to the message (the finding schema has no separate fields for them). Applied after `[rules.severity]`. |
| `eval_budget`, `max_eval_targets` *(2026-12-29, security review S3-8)* | Scan-wide evaluation limits (§9.1 `--eval-budget`, `--max-eval-targets`). `eval_budget` is whole seconds or a string with an `s`, `m` or `h` suffix; `0` means unlimited for both. The file can only **lower** a limit: the effective value is the smaller of the command-line value (or default) and the file's, and a file value that would raise it, `0` included, is ignored with a note (`nixsast.toml cannot raise --eval-budget (2h)`), because the file belongs to the scanned repository and is untrusted in pull-request scans. `nixsast config dump` shows each limit as `{cli, config, effective}`. |
| `prefetch_store_cap` *(2026-12-29, maintainer decision)* | The pre-fetch job-store cap (§9.1 `--prefetch-store-cap`): bytes, or a whole number with a binary `K`, `M`, `G` or `T` unit (optionally `iB`/`B`, any case). It must be positive: there is no unlimited value, because it bounds the disk a repository's inputs can fill, so `0` is a configuration error. Like the S3-8 limits the file can only **lower** it; a larger value is ignored with a note (`nixsast.toml cannot raise --prefetch-store-cap (4GiB)`), and `config dump` shows `{cli, config, effective}`. |

### 7.3 Tier 3 — Expiring waivers & committed baseline

- **3a. Expiring waivers (`nixsast-waivers.yaml`, `--waiver-file`):**
  ```yaml
  schema_version: 1
  waivers:
    - id: NXS-DAEM-002
      targets: ["nixosConfigurations.legacy-app"]
      option_path: nix.settings.allowed-users
      fingerprint: "sha256:0000000000000000000000000000000000000000000000000000000000000000"
      owner: "@platform-sec"
      ticket: "SEC-1482"
      justification: "Shared build node awaiting per-user migration."
      created_at: "2026-12-27"
      expires_at: "2027-06-30"   # mandatory for critical/high
      active: true
  ```
  Malformed dates or schemas fail closed with exit code `2`. Expired waivers stop suppressing and emit `NXS-META-004`.
- **3b. Committed baseline (`.nixsast-baseline.json`):** Stores `{ fingerprint, rule_id, target, option_path, severity, first_seen }` — **never raw secrets and no unkeyed `secret_digest_prefix` for short values** (see §6). Managed via `--create-baseline`, `--baseline <path>`, `--prune-baseline`, and `--fail-on-unpruned-baseline`.

> **Implementation notes (M2.6, 2026-12-28):** `crates/nixsast-policy/src/{waivers,baseline}.rs`, `crates/nixsast-cli/src/tier3.rs`; schemas `schemas/nixsast-{waivers,baseline}.v1.schema.json`; user docs in [docs/integrations/README.md](../integrations/README.md).
> - Waivers require `owner`, `justification` (≥ 8 characters, like inline `reason:`) and `created_at`. `ticket` is optional. `targets` match exact target names; for source findings that is the repository-relative file.
> - A waiver applies through its `expires_at` day (UTC) and expires the next day.
> - A waiver without `expires_at` never suppresses a finding raised to high/critical by a profile or `[rules.severity]`, even when the rule's default severity is lower.
> - The waiver file sits next to the configuration. With `--config FILE`, only a waiver file next to `FILE` is used (never the scanned tree's), `--no-config` disables discovery, and `--waiver-file` always wins.
> - The baseline is read only from `--baseline` and is never discovered, so a scanned repository cannot baseline its own new findings.
> - Baseline entries add a `pass` field (`source` / `eval`). `--prune-baseline` and `--fail-on-unpruned-baseline` count an entry as stale only when its rule ran and its pass covered it: a completed evaluation, or a read file. A skipped evaluation never prunes eval entries.
> - `NXS-META-*` and forbidden rules are never baselined.

### 7.4 Six-level precedence (highest → lowest)

1. `suppression_policy.forbidden_rules` / `--disable-inline-suppressions`
2. Explicit CLI `--select` / `--ignore` (never overrides `forbidden_rules`)
3. Active Tier 3a waiver (`fingerprint` > `rule_id + target + option_path` > `rule_id`)
4. Tier 1 inline directive (`ignore-file` > stacked/block `ignore`/`expect` > same-line)
5. Tier 2 `nixsast.toml` (`per-path-ignores` > `rules.ignore`)
6. Tier 3b baseline (`.nixsast-baseline.json`, matched by `primary` fingerprint)

Suppressed findings remain counted (and viewable via `--show-suppressed`).

---

## 8. Four-level autofix applicability (`rustc` model)

| `applicability` | Meaning | `--fix` (default) | `--fix --unsafe-fixes` | LSP Quick Fix / `source.fixAll` |
|---|---|---|---|---|
| `MachineApplicable` | Semantically safe, syntax-preserving, no user choice | Applied | Applied | Enabled & included in `source.fixAll` |
| `MaybeIncorrect` | Valid Nix edit, may alter behavior or lock out access (e.g., `PermitRootLogin = "no"`, `sandbox = true` on `nix-darwin`) | Skipped (hint shown) | Applied (opt-in) | Offered with warning label (excluded from `source.fixAll`) |
| `HasPlaceholders` | Contains `<PATH>` / `<KEY>` markers requiring human input | Never applied | Never applied | Snippet insertion only |
| `Unspecified` | Manual/architectural remediation (rotate key, external firewall) | Never applied | Never applied | Docs link only |

Safety guardrails: lossless CST byte-span edits only (`rnix-parser`), applied **bottom-up** (highest byte offset to lowest), followed by **rescan verification**; never auto-fix suppressed or baselined `(fingerprint, rule_id)` pairs; support `--dry-run` and `--diff`.

**As built (M3.2, 2026-12-29; [proposals/autofix.md](proposals/autofix.md), proposed):**

- **Effective tier.** A fix's effective tier is the more conservative of its own rating and the rule's `remediation.applicability`. Of the ten fixes, `NXS-DAEM-006` and `NXS-DAEM-008` are `MachineApplicable`. `NXS-SSH-004` and `NXS-DAEM-004`, which the registry rates `MachineApplicable`, are rated `MaybeIncorrect`, because they can lock out SSH users or remote deployments (open question 1 of the proposal).
- **Suppressions.** A suppressed finding also blocks the fix of the same rule at the same binding for every other target.
- **Rescan.** The rescan is a full scan with the same flags, at most 4 passes. A fixed finding still reported at the same line restores its file and exits `2`.
- **Report formats.** JSON `remediation.edits` and SARIF `fixes[]` stay empty for now.

---

## 9. Authoritative CLI contract & exit codes

### 9.1 Subcommands & canonical flags

Rows marked *(planned, Mx)* are specified but not implemented yet (audit G27). [integrations/README.md](../integrations/README.md#command-reference) lists what the CLI accepts today, with defaults.

| Command / flag | Default | Purpose |
|---|---|---|
| `nixsast scan [PATH]` | `.` | Primary scanning verb (replaces `check`) |
| `nixsast lsp` | — | Standalone LSP server over stdio ([ADR-0007](../decisions/0007-output-formats-and-integrations.md)) |
| `nixsast explain <ID\|SLUG>` | — | Offline rule explanation |
| `nixsast list [--format text\|json]` | `text` | List rules, tiers, surfaces, and linked controls |
| `nixsast config verify` | — | Validate `nixsast.toml` and the waiver file (exit `2` on any problem) |
| `nixsast config dump` | — | Print the effective configuration (after defaults and CLI flags) as JSON |
| `nixsast spec` | — | Print the option-extraction specs that Pattern B snapshots must be made with: `hosts` (`nixosConfigurations`, including their Home Manager users), `homes` (`homeConfigurations`), `darwins` (`darwinConfigurations`) |
| `--mode <sandboxed-eval\|source-only\|trusted-eval>` | `sandboxed-eval` | Trust mode; a sandbox failure falls back to `source-only`, never unsandboxed. `trusted-eval` evaluates with host `nix` **without** the sandbox (still with the safe-evaluation flags, the Nix version gate and the root refusal; no pre-fetch gate) and is accepted only on the command line, never from `nixsast.toml` and never as a fallback. Where no sandbox exists (macOS) the default mode records a structured skip |
| `--eval-json <FILE>` | — | Consume pre-evaluated secret-safe JSON snapshot (`flake-parts` Pattern B) |
| `--eval-errors <fail\|warn>` | `fail` | `fail`: exit `3` on partial eval failure; `warn`: best-effort + SARIF `executionSuccessful: false` |
| `--eval-budget <DURATION>` / `--max-eval-targets <N>` *(2026-12-29, security review S3-8)* | `2h` / `1000` | Scan-wide evaluation limits; `0` is unlimited. The budget is the wall-clock time of the whole evaluation pass, pre-fetch included: no target starts once it is spent, and each run that starts has its timeout clamped to the time left. A target is one top-level configuration (`nixosConfigurations.<host>`, standalone `homeConfigurations.<name>`, `darwinConfigurations.<host>`; HM users inside a host belong to it), taken in that order and the first `N` evaluated. Every target not evaluated gets an `eval_errors` entry (`target-cap` / `eval-budget`, §9.2), so `eval_status` is `partial` (or `failed`) and the scan exits `3` under `--eval-errors fail`. `nixsast.toml` can only lower them (§7.2); `--eval-json` evaluates nothing and is not limited |
| `--prefetch-store-cap <SIZE>` *(2026-12-29, maintainer decision)* | `4GiB` | Cap on the pre-fetch job store (fetched inputs, the repository copy, Nix's fetcher cache), enforced by a size watchdog, a check after each pre-fetch run and `RLIMIT_FSIZE`; past it the scan's evaluation fails as `prefetch` / `size-cap` (exit `3`). Always positive (`0` is a usage error). Raised from 2 GiB, which stopped 5 of 81 public dogfooding repositories. `nixsast.toml` `prefetch_store_cap` can only lower it (§7.2). No effect under `--mode trusted-eval` (no job store) |
| `--scan-companions` | `false` | Opt-in scanning of companion files: `.envrc` today; CI YAML, `Makefile`/`justfile`, `*.sh` *(planned, M2.7)* |
| `--disable-inline-suppressions` | `false` | Ignore all Tier 1 inline comments |
| `--format <pretty\|grouped\|compact\|json\|sarif\|junit\|gitlab-codequality>` | `pretty` (TTY) / `compact` | Staged per [ADR-0007](../decisions/0007-output-formats-and-integrations.md); `gitlab-sast` (deferred) and `oscal-ar` *(planned, M3.3)* |
| `--sarif-profile <strict\|github>` | `github` | `strict`: OASIS pure `logicalLocations`; `github`: adds entry-file line 1 fallback & `primaryLocationLineHash` |
| `--no-group-targets` / `--group-targets` *(2026-12-29; defaults pending maintainer confirmation, D1)* | text grouped, machine formats not | §6.1: `pretty`, `grouped` and `compact` show a finding that several targets share once, with its targets, unless `--no-group-targets`; `--group-targets` also groups `sarif`, `gitlab-codequality` and `junit` (group fingerprints). `json` is never grouped. The flags conflict |
| `--output <FILE>` / `-o` | stdout | Write report before exiting non-zero |
| `--fail-on <severity>` | `medium` | Exit `1` when unsuppressed finding ≥ threshold |
| `--exit-zero` | `false` | Force exit `0` on findings (mandatory for GitLab `artifacts:reports:sarif`/`sast`) |
| `--profile <name[,name...]>` | auto / `server` | Override active context profiles; `all` is profile-agnostic (every rule at its default severity). The report-level `active_profiles` is the union of the profiles applied (source pass and each evaluated target); each finding carries its own |
| `--config <FILE>` / `--waiver-file <FILE>` | auto | Explicit config / expiring waivers path |
| `--baseline <FILE>` / `--create-baseline` / `--prune-baseline` / `--fail-on-unpruned-baseline` | — | Baseline lifecycle |
| `--files-from <FILE\|->` / `--changed-since <REV>` / `--new-from-rev <REV>` *(planned, M2.6)* | — | Diff-aware source & eval scanning |
| `--fix` / `--unsafe-fixes` / `--diff` / `--dry-run` *(2026-12-29, M3.2)* | `false` | CST-safe autofix controls (§8). `--unsafe-fixes` needs one of the others. `--diff` prints the diff instead of the report on stdout and conflicts with `--dry-run`. `--fix` refuses `--eval-json`, `--create-baseline` and `--prune-baseline` (exit `2`). Exit codes apply to the findings left after fixing |
| `--show-suppressed` / `--strict` / `--color <auto\|always\|never>` | `false` / `false` / `auto` | Visibility; `--strict` makes every active `NXS-META-*` finding fail the scan (exit `1`) whatever `--fail-on` says; `NO_COLOR`-respecting ANSI output |

### 9.2 Exit codes (`0`/`1`/`2`/`3`)

| Code | Meaning | Notes |
|---:|---|---|
| **`0`** | Clean (no unsuppressed findings ≥ `--fail-on`) or `--exit-zero` | Required for GitLab `artifacts:reports:sarif`/`sast` ingestion. |
| **`1`** | Unsuppressed findings ≥ `--fail-on` (or `--strict` meta-rule error / `--fail-on-unpruned-baseline`) | Report is always written to `--output` before exit. |
| **`2`** | CLI usage, config/waiver schema error, or fatal internal/runtime failure | Distinct from findings so broken CI never looks like a clean scan. An internal error (panic) prints one `nixsast: internal error: …` line and exits `2`. |
| **`3`** | Evaluation incomplete (`--eval-errors=fail`): partial or failed; or evaluation requested explicitly but skipped | See the evaluation outcomes below ([ADR-0008](../decisions/0008-incomplete-evaluation-exit-code.md)). Under `--eval-errors=warn`, exit code drops to `0`/`1`; SARIF keeps `invocations[0].executionSuccessful: false` so forge UIs do not auto-close open alerts. |

**Evaluation outcomes and the exit code** (implemented in `crates/nixsast-cli/src/contract.rs`, per the maintainer's choice recorded in ADR-0008):

| `eval_status` | `eval_errors` | Exit under `--eval-errors=fail` | SARIF `executionSuccessful` |
|---|---|---|---|
| `ok`, or `skipped` with nothing to evaluate (no `nixosConfigurations`, no eval rule selected, `--mode source-only`) | none | `0`/`1` from findings | `true` |
| `partial` / `failed` (including targets skipped by `--max-eval-targets` / `--eval-budget`) | stage + code per failure (`target-cap`, `eval-budget` per skipped target) | `3` | `false` |
| `skipped` because evaluation could not run (gate rejection, sandbox unavailable, root, explicit file arguments) | `gate-rejected:<class>`, `sandbox-unavailable:<class>`, `not-applicable:explicit-files` | `3` if evaluation was requested explicitly (`--mode sandboxed-eval`/`trusted-eval` or `--eval-json FILE` on the command line, or `mode = "sandboxed-eval"` in `nixsast.toml`); otherwise `0`/`1` | `false` |

`--exit-zero` always exits `0`; `--mode source-only` never exits `3` (and is a usage error together with `--eval-json`).

**Evaluation error codes** (`eval_errors[].message`; codes only — raw Nix or regorus text reaches the operator's terminal only with `NIXSAST_DEBUG_SANDBOX=1`):

| Stage | Code | Meaning |
|---|---|---|
| `prefetch` (skip) | `gate-rejected:<class>` | The static gate refused the repository; `<class>` is one of `not-a-flake`, `no-lock`, `malformed-lock`, `host-not-allowed`, `url-not-allowed` (user info, IP literal, custom port), `submodules`, `lfs`, `unlocked`, `path-escape`, `input-type`, `eval-time-pins` (inputs pinned with npins/niv/tack and fetched during evaluation), `other` |
| `sandbox` (skip) | `sandbox-unavailable:<class>` | No usable sandbox: `not-linux`, `missing-tool` (bwrap, prlimit, nix), `version-refused` (unpatched Nix), `sandbox-broken` (e.g. restricted user namespaces), `other` (e.g. running as root) |
| `sandbox` (skip) | `eval-unavailable:<class>` | The same classes for `--mode trusted-eval` (host Nix) |
| — (skip) | `not-applicable:explicit-files` | Explicit file arguments: only source rules run |
| `prefetch` / `eval` | `timeout`, `cpu-limit`, `oom`, `size-cap`, `output-cap` | A resource limit stopped the process (wall clock, CPU time across threads, cgroup memory, job-store size or an evaluation's store writes, output size) |
| `prefetch` / `eval` | `lock-mismatch` | `flake.nix` declares inputs the lock does not have, or the lock changed: nothing outside the approved lock is fetched |
| `prefetch` / `eval` | `private_or_unreachable`, `no-ca-bundle`, `sandbox-start`, `job-store`, `bad-output` | Fetch failures and runner errors |
| `prefetch` | `hash-mismatch` | A locked input's URL now serves other content (a mutable `file` or `tarball` URL): the lock must be refreshed |
| `eval` | `input-name` | `--mode trusted-eval` only: an input name outside Nix's flake-id grammar (`[a-zA-Z][a-zA-Z0-9_-]*`, e.g. `_1password-shell-plugins`) cannot be passed to `--override-input`; nothing is evaluated. The sandbox reads such inputs through a reference lock (public dogfooding G29) |
| `eval` | `restrict_eval`, `ifd_rejected`, `max_call_depth`, `type_error`, `abort`, `missing_attr`, `other` | Nix evaluation errors (a failing option path is isolated by bisection and carries `option_path`). A failed listing of one output type is its own entry with that type as `target` (`darwinConfigurations`), and the other output types are still evaluated (EV-1) |
| `eval` | `syntax-error`, `file-unreadable`, `file-missing`, `infinite-recursion` | The evaluated repository itself is broken (EV-2), classified from Nix's final error only: a file that does not parse (e.g. truncated at the pinned commit), a file that cannot be opened or read as a Nix string (an encrypted blob given to `readFile`), a file that is not committed (`path '…' does not exist`), code that recurses forever. Like the other evaluation errors, they are bisected to an `option_path` where one option is to blame |
| `eval` | `bisection-budget` | Bisection stopped at its step budget (64 evaluations after the first failure, a count so the result does not depend on machine load); the remaining paths are reported as failed |
| `eval` | `empty-extraction` | A NixOS target whose `config` could not be evaluated at all (every option read as absent), also as a Pattern B snapshot entry; no rules ran on it |
| `eval` | `target-cap` | The target was not evaluated: it is past `--max-eval-targets` / `max_eval_targets` (one entry per target, `fell_back_to_source_only: true`) |
| `prefetch` / `eval` | `eval-budget` | The scan's evaluation budget (`--eval-budget` / `eval_budget`) was spent: on a target without `option_path`, it was not started, or a run cut short by the clamped timeout stopped it (handled like `timeout`); with `option_path`, that option was still pending in a bisection; on `.`, the budget ran out during the pre-fetch or the listing of targets |
| `project` | `rule_timeout:<ID>`, `rule_type_error:<ID>`, `rule_error:<ID>`, `rule_bad_violation:<ID>` | One Rego rule failed on a target (the evaluation becomes partial) |
| `project` | `rule_input_too_large`, `rule_input_invalid`, `rule-compile` | The rule input or the compiled rule set could not be used |
| `project` | `snapshot-unreadable`, `snapshot-too-large`, `snapshot-invalid`, `snapshot-spec-mismatch`, `snapshot-host-invalid` | `--eval-json` (Pattern B) snapshot problems; a spec mismatch makes the run partial (a `schema_version` 1 snapshot always mismatches: it lacks the Home Manager users) |
| `eval` | `snapshot-target-failed` | `--eval-json`: the configuration threw while `lib.mkEvalSnapshot` extracted it (caught with `builtins.tryEval`, e.g. failed Home Manager assertions); no rules ran on that target (`fell_back_to_source_only: true`) |

---

## 10. Authoritative Draft 2020-12 JSON Schema (`v1`)

Covers `RuleMetadata`, `Finding`, and `ScanReport`. Placeholder `$id` uses `example.invalid` per §1 (#7).

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://example.invalid/nixsast/schemas/finding-model.v1.schema.json",
  "title": "NixSAST Finding Model and Rule Metadata (v1)",
  "description": "Authoritative Draft 2020-12 JSON Schema for RuleMetadata, Finding, and ScanReport.",
  "oneOf": [
    { "$ref": "#/$defs/RuleMetadata" },
    { "$ref": "#/$defs/Finding" },
    { "$ref": "#/$defs/ScanReport" }
  ],
  "$defs": {
    "RuleCode": {
      "type": "string",
      "pattern": "^(NXS-(AUTH|SSH|SEC|NET|DAEM|SUP|BOOT|SND|TLS|LOG|CTR|FS|DSK|META)-[0-9]{3}|SC[0-9]{4}|STX-[0-9]{3})$"
    },
    "RuleSlug": {
      "type": "string",
      "pattern": "^[a-z][a-z0-9-]*/[a-z][a-z0-9-]*$"
    },
    "Severity": {
      "type": "string",
      "enum": ["critical", "high", "medium", "low", "info"]
    },
    "Level3": {
      "type": "string",
      "enum": ["high", "medium", "low"]
    },
    "Surface": {
      "type": "string",
      "enum": ["nixos", "flake", "home-manager", "nix-darwin", "nix-daemon"]
    },
    "Category": {
      "type": "string",
      "enum": [
        "authentication",
        "containers-virt",
        "crypto-tls",
        "desktop",
        "filesystem",
        "kernel-boot",
        "logging-audit",
        "network-exposure",
        "nix-daemon",
        "other",
        "secrets",
        "service-sandboxing",
        "supply-chain"
      ]
    },
    "Detection": {
      "type": "string",
      "enum": ["eval", "source", "hybrid"]
    },
    "Engine": {
      "type": "string",
      "enum": ["rego_v1", "rnix_cst", "hybrid", "companion"]
    },
    "Origin": {
      "type": "string",
      "enum": ["user_config", "third_party_module", "nixpkgs_default", "companion_file"]
    },
    "ContextProfile": {
      "type": "string",
      "enum": ["all", "server", "desktop", "vm", "container", "installer", "builder"]
    },
    "EvalMode": {
      "type": "string",
      "enum": ["sandboxed-eval", "source-only", "trusted-eval"]
    },
    "ProfileAdjustment": {
      "type": "object",
      "additionalProperties": false,
      "properties": {
        "severity": { "$ref": "#/$defs/Severity" },
        "applicable": { "type": "boolean" },
        "reason": { "type": "string", "minLength": 1 }
      }
    },
    "Applicability": {
      "type": "string",
      "enum": ["MachineApplicable", "MaybeIncorrect", "HasPlaceholders", "Unspecified"]
    },
    "ComplianceRef": {
      "type": "object",
      "additionalProperties": false,
      "required": ["framework", "control_id"],
      "properties": {
        "framework": {
          "type": "string",
          "enum": ["stig", "cis", "nist_800_53", "srg", "anssi", "nis2", "dora", "cra", "iso_27001"]
        },
        "version": { "type": "string" },
        "control_id": { "type": "string", "minLength": 1 },
        "level": { "type": "string" }
      }
    },
    "TextSpan": {
      "type": "object",
      "additionalProperties": false,
      "required": ["start_line", "start_col", "end_line", "end_col"],
      "properties": {
        "start_line": { "type": "integer", "minimum": 1 },
        "start_col": { "type": "integer", "minimum": 1 },
        "end_line": { "type": "integer", "minimum": 1 },
        "end_col": { "type": "integer", "minimum": 1 },
        "start_byte": { "type": "integer", "minimum": 0 },
        "end_byte": { "type": "integer", "minimum": 0 }
      }
    },
    "FixEdit": {
      "type": "object",
      "additionalProperties": false,
      "required": ["file", "span", "replacement"],
      "properties": {
        "file": { "type": "string", "minLength": 1 },
        "span": { "$ref": "#/$defs/TextSpan" },
        "replacement": { "type": "string" }
      }
    },
    "Remediation": {
      "type": "object",
      "additionalProperties": false,
      "required": ["summary", "rationale", "applicability"],
      "properties": {
        "summary": { "type": "string", "minLength": 1 },
        "rationale": { "type": "string", "minLength": 1 },
        "steps": { "type": "array", "items": { "type": "string" } },
        "example_snippet": { "type": "string" },
        "safe_alternative_option": { "type": "string" },
        "applicability": { "$ref": "#/$defs/Applicability" },
        "edits": { "type": "array", "items": { "$ref": "#/$defs/FixEdit" } },
        "fix_paths": { "type": "array", "items": { "type": "string" } },
        "delete_paths": { "type": "array", "items": { "type": "string" } }
      }
    },
    "RemediationKey": {
      "description": "Branch key a deny entry names (`remediation_key`) to select a remediation variant.",
      "type": "string",
      "pattern": "^[a-z0-9]+(-[a-z0-9]+)*$",
      "maxLength": 64
    },
    "RemediationCondition": {
      "description": "When a remediation variant applies: every condition given holds. `host` needs `surface: home-manager`.",
      "type": "object",
      "additionalProperties": false,
      "minProperties": 1,
      "properties": {
        "surface": { "type": "string", "enum": ["nixos", "nix-darwin", "home-manager"] },
        "host": { "type": "string", "enum": ["nixos", "nix-darwin", "standalone"] },
        "key": { "$ref": "#/$defs/RemediationKey" }
      },
      "dependentSchemas": {
        "host": { "required": ["surface"], "properties": { "surface": { "const": "home-manager" } } }
      }
    },
    "RemediationVariant": {
      "description": "Remediation for findings that meet `when`; omitted fields are the default remediation's.",
      "type": "object",
      "additionalProperties": false,
      "required": ["when", "summary"],
      "properties": {
        "when": { "$ref": "#/$defs/RemediationCondition" },
        "summary": { "$ref": "#/$defs/Remediation/properties/summary" },
        "rationale": { "$ref": "#/$defs/Remediation/properties/rationale" },
        "steps": { "$ref": "#/$defs/Remediation/properties/steps" },
        "example_snippet": { "$ref": "#/$defs/Remediation/properties/example_snippet" },
        "safe_alternative_option": { "$ref": "#/$defs/Remediation/properties/safe_alternative_option" },
        "applicability": { "$ref": "#/$defs/Applicability" }
      }
    },
    "RuleRemediation": {
      "description": "A rule's remediation (metadata.yaml): the default plus optional variants by surface, Home Manager host and deny branch. Findings carry one plain Remediation.",
      "type": "object",
      "additionalProperties": false,
      "required": ["summary", "rationale", "applicability"],
      "properties": {
        "summary": { "$ref": "#/$defs/Remediation/properties/summary" },
        "rationale": { "$ref": "#/$defs/Remediation/properties/rationale" },
        "steps": { "$ref": "#/$defs/Remediation/properties/steps" },
        "example_snippet": { "$ref": "#/$defs/Remediation/properties/example_snippet" },
        "safe_alternative_option": { "$ref": "#/$defs/Remediation/properties/safe_alternative_option" },
        "applicability": { "$ref": "#/$defs/Applicability" },
        "edits": { "$ref": "#/$defs/Remediation/properties/edits" },
        "fix_paths": { "$ref": "#/$defs/Remediation/properties/fix_paths" },
        "delete_paths": { "$ref": "#/$defs/Remediation/properties/delete_paths" },
        "variants": { "type": "array", "items": { "$ref": "#/$defs/RemediationVariant" } }
      }
    },
    "RuleMetadata": {
      "type": "object",
      "additionalProperties": false,
      "required": [
        "schema_version",
        "id",
        "slug",
        "title",
        "description",
        "lifecycle",
        "tier",
        "engine",
        "surfaces",
        "category",
        "detection",
        "default_severity",
        "likelihood",
        "impact",
        "risk_score",
        "confidence",
        "cwe",
        "remediation",
        "profiles"
      ],
      "properties": {
        "schema_version": { "const": 1 },
        "id": { "$ref": "#/$defs/RuleCode" },
        "slug": { "$ref": "#/$defs/RuleSlug" },
        "aliases": {
          "type": "array",
          "items": { "type": "string", "minLength": 1 },
          "uniqueItems": true
        },
        "weakness_ids": {
          "type": "array",
          "items": { "type": "string", "pattern": "^NXW-[0-9]{3}$" },
          "uniqueItems": true
        },
        "title": { "type": "string", "minLength": 1, "maxLength": 120 },
        "description": { "type": "string", "minLength": 1, "maxLength": 1024 },
        "lifecycle": {
          "type": "string",
          "enum": ["active", "experimental", "deprecated", "removed"]
        },
        "superseded_by": { "$ref": "#/$defs/RuleCode" },
        "tier": {
          "type": "string",
          "enum": ["default", "strict", "compliance", "experimental"]
        },
        "engine": { "$ref": "#/$defs/Engine" },
        "rust_module": { "type": "string", "minLength": 1 },
        "rego_package": { "type": "string", "minLength": 1 },
        "surfaces": {
          "type": "array",
          "minItems": 1,
          "uniqueItems": true,
          "items": { "$ref": "#/$defs/Surface" }
        },
        "category": { "$ref": "#/$defs/Category" },
        "subcategory": {
          "type": "array",
          "uniqueItems": true,
          "items": { "type": "string", "enum": ["vuln", "audit", "secure-default"] }
        },
        "tags": {
          "type": "array",
          "maxItems": 10,
          "uniqueItems": true,
          "items": { "type": "string", "minLength": 1 }
        },
        "nix_unique": { "type": "boolean" },
        "detection": { "$ref": "#/$defs/Detection" },
        "options": { "type": "array", "items": { "type": "string" } },
        "sensitive": { "type": "boolean", "default": false },
        "default_severity": { "$ref": "#/$defs/Severity" },
        "likelihood": { "$ref": "#/$defs/Level3" },
        "impact": { "$ref": "#/$defs/Level3" },
        "risk_score": { "type": "number", "minimum": 0.0, "maximum": 10.0 },
        "confidence": { "$ref": "#/$defs/Level3" },
        "cwe": {
          "type": "array",
          "uniqueItems": true,
          "items": { "type": "string", "pattern": "^CWE-[1-9][0-9]*$" }
        },
        "external_firewall_sensitive": { "type": "boolean", "default": false },
        "profiles": {
          "type": "object",
          "additionalProperties": false,
          "properties": {
            "server": { "$ref": "#/$defs/ProfileAdjustment" },
            "desktop": { "$ref": "#/$defs/ProfileAdjustment" },
            "vm": { "$ref": "#/$defs/ProfileAdjustment" },
            "container": { "$ref": "#/$defs/ProfileAdjustment" },
            "installer": { "$ref": "#/$defs/ProfileAdjustment" },
            "builder": { "$ref": "#/$defs/ProfileAdjustment" }
          }
        },
        "remediation": { "$ref": "#/$defs/RuleRemediation" },
        "nixpkgs_version_range": { "type": "string" },
        "surface_versions": {
          "type": "object",
          "additionalProperties": { "type": "string" }
        },
        "docs_url": { "type": "string", "format": "uri" },
        "references": {
          "type": "array",
          "items": { "type": "string", "format": "uri" }
        }
      },
      "if": { "properties": { "lifecycle": { "const": "deprecated" } } },
      "then": { "required": ["superseded_by"] }
    },
    "Location": {
      "type": "object",
      "additionalProperties": false,
      "required": ["origin", "target"],
      "properties": {
        "origin": { "$ref": "#/$defs/Origin" },
        "target": { "type": "string", "minLength": 1 },
        "file": { "type": "string" },
        "span": { "$ref": "#/$defs/TextSpan" },
        "option_path": { "type": ["string", "null"] },
        "priority": { "type": "integer" },
        "input_name": { "type": "string" },
        "input_rev": { "type": "string" },
        "declared_at": {
          "type": "object",
          "additionalProperties": false,
          "required": ["file"],
          "properties": {
            "file": { "type": "string" },
            "span": { "$ref": "#/$defs/TextSpan" },
            "ref": { "type": "string" }
          }
        },
        "user_anchor": {
          "type": "object",
          "additionalProperties": false,
          "required": ["file"],
          "properties": {
            "file": { "type": "string" },
            "span": { "$ref": "#/$defs/TextSpan" }
          }
        }
      },
      "if": {
        "properties": { "origin": { "enum": ["user_config", "companion_file"] } }
      },
      "then": { "required": ["file"] }
    },
    "Evidence": {
      "type": "object",
      "additionalProperties": false,
      "required": ["redacted"],
      "properties": {
        "redacted": { "type": "boolean" },
        "actual_value": {
          "type": ["string", "number", "boolean", "array", "object", "null"]
        },
        "expected_condition": { "type": "string" },
        "secret_kind": { "type": "string" },
        "secret_length": { "type": "integer", "minimum": 0 },
        "override_chain": {
          "type": "array",
          "items": {
            "type": "object",
            "additionalProperties": false,
            "required": ["file", "priority"],
            "properties": {
              "file": { "type": "string" },
              "priority": { "type": "integer" },
              "origin": { "$ref": "#/$defs/Origin" },
              "span": { "$ref": "#/$defs/TextSpan" }
            }
          }
        }
      },
      "if": { "properties": { "redacted": { "const": true } } },
      "then": { "not": { "required": ["actual_value"] } }
    },
    "Suppression": {
      "type": "object",
      "additionalProperties": false,
      "required": ["tier", "kind", "status", "source"],
      "properties": {
        "tier": { "type": "string", "enum": ["inline", "config", "waiver", "baseline", "context_profile"] },
        "kind": { "type": "string", "enum": ["inSource", "external"] },
        "status": { "type": "string", "enum": ["accepted", "underReview", "expired", "unused"] },
        "source": { "type": "string", "minLength": 1 },
        "reason": { "type": "string" },
        "owner": { "type": "string" },
        "ticket": { "type": "string" },
        "expires_at": { "type": "string", "format": "date" }
      }
    },
    "Fingerprints": {
      "type": "object",
      "additionalProperties": false,
      "required": ["version", "primary", "structural"],
      "properties": {
        "version": { "const": "v1" },
        "primary": { "type": "string", "pattern": "^sha256:[0-9a-f]{64}$" },
        "structural": { "type": "string", "pattern": "^sha256:[0-9a-f]{64}$" },
        "legacy": {
          "type": "array",
          "items": { "type": "string", "pattern": "^sha256:[0-9a-f]{64}$" }
        }
      }
    },
    "EvalError": {
      "type": "object",
      "additionalProperties": false,
      "required": ["target", "stage", "message"],
      "properties": {
        "target": { "type": "string" },
        "stage": { "type": "string", "enum": ["prefetch", "sandbox", "eval", "project", "provenance"] },
        "option_path": { "type": "string" },
        "message": { "type": "string" },
        "fell_back_to_source_only": { "type": "boolean" }
      }
    },
    "Finding": {
      "type": "object",
      "additionalProperties": false,
      "required": [
        "schema_version",
        "rule_id",
        "rule_slug",
        "message",
        "surface",
        "category",
        "detection",
        "default_severity",
        "effective_severity",
        "likelihood",
        "impact",
        "risk_score",
        "confidence",
        "active_profiles",
        "cwe",
        "compliance",
        "location",
        "evidence",
        "fingerprints",
        "remediation"
      ],
      "properties": {
        "schema_version": { "const": 1 },
        "rule_id": { "$ref": "#/$defs/RuleCode" },
        "rule_slug": { "$ref": "#/$defs/RuleSlug" },
        "weakness_ids": {
          "type": "array",
          "items": { "type": "string", "pattern": "^NXW-[0-9]{3}$" },
          "uniqueItems": true
        },
        "message": { "type": "string", "minLength": 1 },
        "surface": { "$ref": "#/$defs/Surface" },
        "category": { "$ref": "#/$defs/Category" },
        "detection": { "$ref": "#/$defs/Detection" },
        "default_severity": { "$ref": "#/$defs/Severity" },
        "effective_severity": { "$ref": "#/$defs/Severity" },
        "likelihood": { "$ref": "#/$defs/Level3" },
        "impact": { "$ref": "#/$defs/Level3" },
        "risk_score": { "type": "number", "minimum": 0.0, "maximum": 10.0 },
        "confidence": { "$ref": "#/$defs/Level3" },
        "active_profiles": {
          "type": "array",
          "minItems": 1,
          "uniqueItems": true,
          "items": { "$ref": "#/$defs/ContextProfile" }
        },
        "external_firewall_applied": { "type": "boolean", "default": false },
        "cwe": {
          "type": "array",
          "uniqueItems": true,
          "items": { "type": "string", "pattern": "^CWE-[1-9][0-9]*$" }
        },
        "compliance": {
          "type": "array",
          "items": { "$ref": "#/$defs/ComplianceRef" }
        },
        "location": { "$ref": "#/$defs/Location" },
        "evidence": { "$ref": "#/$defs/Evidence" },
        "fingerprints": { "$ref": "#/$defs/Fingerprints" },
        "suppression": { "$ref": "#/$defs/Suppression" },
        "remediation": { "$ref": "#/$defs/Remediation" }
      }
    },
    "ScanReport": {
      "type": "object",
      "additionalProperties": false,
      "required": ["schema_version", "tool_version", "eval_mode", "findings", "rules"],
      "properties": {
        "schema_version": { "const": 1 },
        "tool_version": { "type": "string", "minLength": 1 },
        "nixpkgs_ref": { "type": "string" },
        "eval_mode": { "$ref": "#/$defs/EvalMode" },
        "eval_status": { "type": "string", "enum": ["ok", "partial", "skipped", "failed"] },
        "active_profiles": {
          "type": "array",
          "items": { "$ref": "#/$defs/ContextProfile" }
        },
        "targets": { "type": "array", "items": { "type": "string" } },
        "duration_ms": { "type": "integer", "minimum": 0 },
        "eval_errors": {
          "type": "array",
          "items": { "$ref": "#/$defs/EvalError" }
        },
        "findings": {
          "type": "array",
          "items": { "$ref": "#/$defs/Finding" }
        },
        "rules": {
          "type": "object",
          "additionalProperties": { "$ref": "#/$defs/RuleMetadata" }
        },
        "summary": {
          "type": "object",
          "additionalProperties": false,
          "properties": {
            "total": { "type": "integer", "minimum": 0 },
            "unsuppressed": { "type": "integer", "minimum": 0 },
            "suppressed": { "type": "integer", "minimum": 0 },
            "stale_suppressions": { "type": "integer", "minimum": 0 },
            "errors": { "type": "integer", "minimum": 0 }
          }
        }
      }
    }
  }
}
```

**Notes (2026-12-29).**

- *Decision D2, additive, `schema_version` stays 1.* `RuleMetadata.remediation` is a `RuleRemediation`: the `Remediation` fields plus optional `variants[]`, each a `when` condition (`surface`, Home Manager `host`, deny-branch `key`) and the fields it replaces (`summary` required). `Finding.remediation` keeps the `Remediation` shape: the variant selected for the finding's target surface and branch, over the default ([rule-format.md §3.1](rule-format.md)). A deny entry names its branch with the optional `remediation_key` (rule-format §1.2). Consumers of the JSON report's `rules` section see every variant.
- *Decision D4.* `Finding.compliance[]` holds only the frameworks that cover the finding's surface: `controls/disa-nixos-stig-v1r3.yaml` lists `platforms: [nixos]`, so nix-darwin and Home Manager findings carry NIST SP 800-53 (and `cwe`) but no STIG IDs. Source findings, whose surface is unknown, keep every reference. No schema change.

---

## 11. Authoritative NixSAST → SARIF 2.1.0 mapping (`strict` vs `github`)

Targets **OASIS SARIF v2.1.0 Plus Errata 01**. Two emission profiles govern `nixpkgs_default` / `third_party_module` findings with no user line:

- **`--sarif-profile strict`:** omits `physicalLocation` when no user line exists, supplying `logicalLocations[]` (with unbroken `parentIndex` chain in `runs[].logicalLocations[]`).
- **`--sarif-profile github`:** retains `logicalLocations[]` **and** attaches a fallback `physicalLocation` pointing to `location.user_anchor.file` (e.g., `flake.nix` or `configuration.nix`, `startLine: 1`), plus `partialFingerprints.primaryLocationLineHash` and `properties["security-severity"]`.

| NixSAST field | SARIF 2.1.0 target | Authoritative mapping |
|---|---|---|
| Schema / version | `$schema`, `version` | Errata 01 URI, `"2.1.0"` |
| Tool identity | `runs[].tool.driver.{name,semanticVersion,informationUri}` | `"NixSAST"`, SemVer, `"https://github.com/ElnurBDa/nixsast"` (maintainer decision 2026-12-27; repository not public yet) |
| Matrix run ID | `runs[].automationDetails.id` | `"nixsast/<surface>-<target>/"` |
| Column indexing | `runs[].columnKind` | `"unicodeCodePoints"` |
| Repo root URI | `runs[].originalUriBaseIds["%SRCROOT%"].uri` | `file://` URI (symlinks resolved) |
| Rule ID / slug / aliases | `rules[].id`, `rules[].name`, `rules[].deprecatedIds[]` | `NXS-SSH-001`, `ssh/permit-root-login` (≤255 chars), `aliases[]` |
| Descriptions / help | `shortDescription.text`, `fullDescription.text`, `help.{text,markdown}` | Non-empty; ≤1,024 chars each |
| Effective level | `defaultConfiguration.level`, `results[].level` | `critical`/`high` → `"error"`, `medium` → `"warning"`, `low`/`info` → `"note"` |
| Security score | `rules[].properties["security-severity"]` | String `risk_score`: e.g., `critical` `"9.5"`, `high` `"7.5"`, `medium` `"5.5"`, `low` `"2.5"`; omit for `info` |
| Confidence / tags | `rules[].properties.{precision,tags[]}` | `high`/`very-high`/`medium`/`low`; ≤**10** tags (`"security"`, surface, category, CWE) |
| Taxonomies & controls | `runs[].taxonomies[]`, `rules[].relationships[]`, `results[].taxa[]` | `CWE`, `DISA-NixOS-STIG`, `CIS-DIL-v2.0.0` (**IDs only**), `NIST-800-53-r5` |
| Primary location | `results[].locations[0]` (**always exactly 1 entry**) | `physicalLocation` (relative URI + `uriBaseId: "%SRCROOT%"` + 1-based `region`) and/or `logicalLocations[]` |
| Override / upstream chain | `results[].relatedLocations[]` | `declared_at` + `override_chain[]` referenced by `[label](id)` in `message.text` |
| Origin / target | `results[].properties["nixsast/origin"]`, `["nixsast/target"]` | Snake_case enum (`user_config`, `third_party_module`, `nixpkgs_default`, `companion_file`) |
| Fingerprints | `results[].partialFingerprints` + `results[].fingerprints` | `primaryLocationLineHash` (GitHub dedup) + `nixsast/primary/v1` + `nixsast/structural/v1` |
| Suppressions | `results[].suppressions[]` | **Always emit array on every result** (`[]` when unsuppressed); `kind`: `"inSource"` / `"external"`, `status`, `justification` |
| Fixes | `results[].fixes[]` | `artifactChanges[].replacements[]` + `properties["nixsast/applicability"]` |
| Partial eval failure | `runs[].invocations[0].executionSuccessful` | `false` on partial eval (`--eval-errors=warn`) + `toolExecutionNotifications[]` |

### 11.1 GitHub & GitLab ingestion limits

| Limit | GitHub Code Scanning | GitLab native SARIF (GA 19.2, Ultimate) | NixSAST safeguard |
|---|---:|---:|---|
| Artifact size | **10 MB** (gzip) | **10 MB** (`ci_max_artifact_size_sarif`) | Compress/warn above 8 MB |
| Runs per file | **20** | **20** | One run per scan / matrix target |
| Results per run | **25,000** (top **5,000** shown) | **5,000** (first N kept) | Prioritize by `risk_score` descending |
| Rules per run | **25,000** | **25,000** | Well above rule catalog |
| Locations per result | **1,000**/top **100** *vs* doc conflict max **10** (index `0` only) | — | **Always emit 1 primary `location`** + `relatedLocations[]` |
| Tags per rule | **20** (top **10** shown) | **10** | Schema enforces `maxItems: 10` |
| String caps | `name` ≤255, `short`/`fullDescription` ≤1,024 | `name` ≤255, `short` ≤1,024, `full`/`message` ≤2,048, `helpUri` ≤2,048 | Schema enforces `maxLength: 1024` on `description` |

### 11.2 Aligned minimal `github`-profile SARIF 2.1.0 example

Demonstrates `NXS-SSH-001` (`critical` / `"9.5"` on `server`, `user_config`) and `NXS-DAEM-002` (`default_severity: high`, `effective_severity: medium` / `"warning"` on `server`, `nixpkgs_default` with `user_anchor` fallback at `flake.nix:1`):

```json
{
  "$schema": "https://docs.oasis-open.org/sarif/sarif/v2.1.0/errata01/os/schemas/sarif-schema-2.1.0.json",
  "version": "2.1.0",
  "runs": [
    {
      "tool": {
        "driver": {
          "name": "NixSAST",
          "semanticVersion": "0.1.0",
          "informationUri": "https://github.com/ElnurBDa/nixsast",
          "rules": [
            {
              "id": "NXS-SSH-001",
              "name": "ssh/permit-root-login",
              "shortDescription": { "text": "SSH permits root login" },
              "fullDescription": {
                "text": "Allowing direct root SSH login removes per-user accountability and exposes root to remote attack."
              },
              "defaultConfiguration": { "level": "error" },
              "help": {
                "text": "Set services.openssh.settings.PermitRootLogin = \"no\"; and use a named sudo user.",
                "markdown": "Set `services.openssh.settings.PermitRootLogin = \"no\";` and use a named sudo user."
              },
              "properties": {
                "tags": ["security", "nixos", "authentication", "CWE-250", "CWE-1188"],
                "precision": "very-high",
                "security-severity": "9.5",
                "nixsast/weaknessIds": ["NXW-001"]
              }
            },
            {
              "id": "NXS-DAEM-002",
              "name": "nix-daemon/allowed-users-unrestricted",
              "shortDescription": { "text": "Unrestricted nix.settings.allowed-users" },
              "fullDescription": {
                "text": "Default allowed-users [\"*\"] lets any local user connect to the nix-daemon socket."
              },
              "defaultConfiguration": { "level": "error" },
              "help": {
                "text": "Restrict nix.settings.allowed-users to trusted groups or users."
              },
              "properties": {
                "tags": ["security", "nix-daemon", "CWE-284", "CWE-1188"],
                "precision": "high",
                "security-severity": "7.5",
                "nixsast/weaknessIds": ["NXW-154"]
              }
            }
          ]
        }
      },
      "originalUriBaseIds": {
        "%SRCROOT%": { "uri": "file:///workspace/infra/" }
      },
      "automationDetails": { "id": "nixsast/nixos-web01/" },
      "columnKind": "unicodeCodePoints",
      "logicalLocations": [
        { "name": "nixosConfigurations", "kind": "namespace" },
        { "name": "web01", "kind": "object", "parentIndex": 0 },
        { "name": "nix", "kind": "object", "parentIndex": 1 },
        { "name": "settings", "kind": "object", "parentIndex": 2 },
        {
          "name": "allowed-users",
          "fullyQualifiedName": "nixosConfigurations.web01.nix.settings.allowed-users",
          "kind": "property",
          "parentIndex": 3
        }
      ],
      "results": [
        {
          "ruleId": "NXS-SSH-001",
          "ruleIndex": 0,
          "kind": "fail",
          "level": "error",
          "message": {
            "text": "services.openssh.settings.PermitRootLogin is \"yes\" on server profile (overrides [module](0))."
          },
          "locations": [
            {
              "physicalLocation": {
                "artifactLocation": { "uri": "hosts/web01/ssh.nix", "uriBaseId": "%SRCROOT%" },
                "region": { "startLine": 12, "startColumn": 5, "endLine": 12, "endColumn": 29 }
              }
            }
          ],
          "relatedLocations": [
            {
              "id": 0,
              "physicalLocation": {
                "artifactLocation": { "uri": "nixos/modules/services/networking/ssh/sshd.nix" }
              },
              "message": { "text": "Upstream option declaration (nixos-26.11@a70507a5bf7d)." }
            }
          ],
          "partialFingerprints": {
            "primaryLocationLineHash": "8f1e2c3a4b5d6e7f:1",
            "nixsast/primary/v1": "sha256:1111111111111111111111111111111111111111111111111111111111111111",
            "nixsast/structural/v1": "sha256:2222222222222222222222222222222222222222222222222222222222222222"
          },
          "suppressions": [],
          "properties": {
            "nixsast/origin": "user_config",
            "nixsast/target": "nixosConfigurations.web01",
            "nixsast/effectiveSeverity": "critical",
            "nixsast/riskScore": 9.5
          }
        },
        {
          "ruleId": "NXS-DAEM-002",
          "ruleIndex": 1,
          "kind": "fail",
          "level": "warning",
          "message": {
            "text": "Effective nix.settings.allowed-users is [\"*\"] (inherited upstream default from [module](0))."
          },
          "locations": [
            {
              "physicalLocation": {
                "artifactLocation": { "uri": "flake.nix", "uriBaseId": "%SRCROOT%" },
                "region": { "startLine": 1, "startColumn": 1 }
              },
              "logicalLocations": [
                {
                  "index": 4,
                  "fullyQualifiedName": "nixosConfigurations.web01.nix.settings.allowed-users",
                  "kind": "property"
                }
              ]
            }
          ],
          "relatedLocations": [
            {
              "id": 0,
              "physicalLocation": {
                "artifactLocation": { "uri": "nixos/modules/config/nix.nix" },
                "region": { "startLine": 385, "startColumn": 5 }
              },
              "message": { "text": "Upstream option default (highestPrio: 1500)." }
            }
          ],
          "partialFingerprints": {
            "primaryLocationLineHash": "3b7c9d1e5f2a4c6b:1",
            "nixsast/primary/v1": "sha256:3333333333333333333333333333333333333333333333333333333333333333",
            "nixsast/structural/v1": "sha256:4444444444444444444444444444444444444444444444444444444444444444"
          },
          "suppressions": [],
          "properties": {
            "nixsast/origin": "nixpkgs_default",
            "nixsast/target": "nixosConfigurations.web01",
            "nixsast/effectiveSeverity": "medium",
            "nixsast/riskScore": 5.5
          }
        }
      ]
    }
  ]
}
```

### 11.3 Implementation notes (M1, `crates/nixsast-report/src/sarif.rs`)

These record how the implementation resolves points the mapping above leaves open.

| Topic | Behavior | Why |
|---|---|---|
| `automationDetails.id` | Derived from the **invocation**, never from the results: `nixsast/repo-<path>/` for a repository scan (the scanned path relative to the working directory, `.` → `root`, `/` → `-`; an absolute path uses its last component), `nixsast/files/` for explicit files, and `nixsast/<NAME>/` with `--sarif-category NAME`. `<surface>-<target>` above becomes `repo-<path>` for whole-repository scans | GitHub separates analyses by this id. If it followed the results (a host added, evaluation skipped), every alert would be closed and reopened under a new analysis. `github/codeql-action/upload-sarif` only fills the id when the file has none, so the report's id wins over the `category` input |
| `partialFingerprints.primaryLocationLineHash` | Set to the **line-independent** `nixsast/primary/v1` digest, not a hash of the line text. `nixsast/structural/v1` is also emitted in `partialFingerprints` | Keeps an alert stable when code moves or is reformatted. Most eval findings have no user line to hash at all |
| Run-level `logicalLocations[]` | One table per run: target namespace (`nixosConfigurations`, `kind: namespace`) → host (`object`) → option path segments (`object`) → leaf (`property`, the only node with `fullyQualifiedName`). Parents precede children. `name` is the segment as written, quotes included (`"b.c"`), so the names along a chain joined with `.` equal the leaf's `fullyQualifiedName` (`nixosConfigurations.web01.nix.settings.allowed-users`). Results reference the leaf by `index`. Both profiles emit the table | Two hosts never collapse onto one logical location. `scripts/validate_report.py` checks the chain |
| github fallback location | No file: the `user_anchor` (its span, else line 1). No anchor either: the entry file (`flake.nix`, else the first scanned file) at line 1, column 1 | GitHub code scanning needs a physical location to show an alert. `strict` keeps logical-only locations |
| `relatedLocations[]` | `declared_at` becomes `relatedLocations[0]` with `id: 1` and a message only (upstream files are outside `%SRCROOT%`). The result message gains ` See [declaration](1).`, and when the rule message already contains `](`, its literal brackets are escaped (SARIF §3.11.6). *(2026-12-29)* The user files of `evidence.override_chain` other than the result's own file follow, with a `physicalLocation` that has an `artifactLocation` and, when the chain entry has a `span` (decision D3, 2026-12-29), a `region` at that line, linked as ` Also set in [file](2).` | Links the result to the upstream declaration and to the other definitions of a merged value without inventing a URI or a line |
| Values no line sets *(2026-12-29)* | For a finding without a file, the message gains ` (upstream default; no line in your files sets it)` (`nixpkgs_default`), ` (set by a nixpkgs module; …)` (`third_party_module` from input `nixpkgs`) or ` (set by flake input <name>; …)` before the links. GitLab Code Quality descriptions say the same | The github profile shows such findings at an anchor line, which does not set the value; the message must say so outside the terminal too |
| `help` *(2026-12-29)* | `help.text`: remediation summary, rationale, and `Details: nixsast explain <ID>`. `help.markdown` adds the rule's `example_snippet` as a fenced `nix` block, left out if it would make `help` exceed 1,024 characters. No `helpUri` until a public documentation URL exists (decision D7, after `R7`). *(Decision D2)* The remediation is the one the run's results of the rule carry; when they carry several (a fleet of NixOS and nix-darwin hosts, or several branches), each summary in turn, with one rationale when they share it and the example only when they share it; a rule without results shows the default | The offline `nixsast explain` is the only pointer that works today. A result has no `help` of its own, so the rule's `help` shows what the results need and no other platform's fix |
| Compliance *(2026-12-29, decision D4)* | `results[].taxa` are the result's own `compliance[]` (filtered by surface) and the rule's CWEs. A rule descriptor's `relationships` are the references its results carry, or the whole mapping when it has no result; `runs[].taxonomies[]` hold what those reference | A nix-darwin-only run cites no NixOS STIG ID for a reported rule |
| `--group-targets` *(2026-12-29; pending maintainer confirmation, D1)* | One result per entry (§6.1). `locations[0]` is the first target's location (by target name); its `logicalLocations[]` has one leaf per target. With the github profile, other targets' differing anchors become further `relatedLocations` (`Anchor on <targets>`). `partialFingerprints` and `fingerprints` hold the group fingerprint as `nixsast/group/v1` **and** in place of `nixsast/primary/v1` (and `primaryLocationLineHash`); the per-target primaries are in `properties["nixsast/primaries"]`, aligned with `properties["nixsast/targets"]`. `suppressions` and `level` are the entry's (all its findings share them). Off by default until `v0.5`; turning it on changes every fingerprint once | One alert per shared line instead of one per host (G28), with every host still listed. The 25,000-result cap applies to entries |
| Ordering, caps, size | Results are sorted by `risk_score` (highest first; ties keep the report's file/position order) and capped at 25,000 with a `toolExecutionNotifications` entry. Pretty output above 8 MiB is minified; if it is still larger, the run and stderr get a warning (nothing is compressed) | §11.1: consumers keep the first N results and reject files above 10 MB gzipped |
| `properties["nixsast/riskScore"]` | Emitted on every result | As in §11.2 |

## Related documents

- [Rule format specification](rule-format.md)
- [ADR-0007: Output formats and integrations](../decisions/0007-output-formats-and-integrations.md)
- [Phase 4 SUMMARY](../research/04-product/SUMMARY.md) · [Track 4.1](../research/04-product/finding-model.md) · [Track 4.2](../research/04-product/output-formats.md) · [Track 4.3](../research/04-product/ci-integration.md) · [Track 4.4](../research/04-product/editor-integration.md)
- [Track 3.3 Provenance](../research/03-feasibility/provenance.md) · [Track 5.4 Evaluation Methodology](../research/05-corpus/evaluation-methodology.md)
