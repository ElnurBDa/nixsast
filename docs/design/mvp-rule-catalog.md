---
title: NixSAST M1 MVP Rule Catalog
phase: 6
step: 6.2
status: proposed
date: 2026-12-27
nixpkgs_ref: nixos-26.11@a70507a5bf7d
machine_catalog: mvp-rules.yaml
---

# NixSAST M1 MVP Rule Catalog

## TL;DR

- **45 prioritized M1 MVP rules** are specified in [mvp-rules.yaml](mvp-rules.yaml) (within the 35–45 target, strictly inside 30–50), selected from **all 217** entries in [weakness-catalog.yaml](../research/02-taxonomy/weakness-catalog.yaml) using Phase 5 empirical prevalence ([prevalence.md](../research/05-corpus/prevalence.md), [eval-pilot.md](../research/05-corpus/eval-pilot.md)) and scored explicitly via `severity_w × prevalence_w × detectability_w ÷ fp_risk_w`.
- **Gate A top surfaces covered ([ADR-0002](../decisions/0002-surface-priority-order.md)):** **`nixos` (`29`)**, **`nix-daemon` (`9`)**, and **`flake` (`7`)** — covering **`48 / 217` unique `NXW` entries** (**`37 / 51` = `72.5%`** of all Phase-5-measured M1-surface entries). **Home Manager (`21` `NXW`)** is explicitly deferred to **M2** and **`nix-darwin` (`15` `NXW`)** to **M3**.
- **Balanced hybrid engine mix ([ADR-0003](../decisions/0003-rule-engine.md)):** **`31` `eval` (`regorus`, `68.9%`)**, **`8` `source` (`7` `rnix_cst` + `1` `companion`, `17.8%`)**, and **`6` `hybrid` (`13.3%`)** — **`13 / 45` (`28.9%`)** rules exercise `rnix-parser` Rust CST (the `.envrc` rule `NXS-SUP-006` uses the non-Nix `companion` scanner). **`26 / 45` (`57.8%`)** rules target Nix-unique weaknesses (`nix_unique: true`).
- **Compliance & option-mining leverage:** Maps **`31 / 84` (`36.9%`)** checkable DISA Anduril NixOS STIG V1R3 V-IDs, **`11 / 54` (`20.4%`)** CIS DIL v2.0.0 catalog IDs (**IDs only, zero verbatim prose**), **`39`** active MITRE CWE IDs, and **`39`** NIST SP 800-53 Rev. 5 controls. Two Tier 2 metadata-driven templates (**`NXS-SEC-004`**, **`NXS-NET-004`**) cover **`299`** NixOS `types.path` secret `*File`/`*Path` options and **`193`** wildcard listen/bind defaults without rule bloat.
- **Transparency note:** `42 / 45` rules enter purely via score rank (`score_core`); `3 / 45` enter via explicit strategic overrides to ensure complete RQ12 store-secret sink coverage (`NXS-SEC-006`, `NXS-SEC-007`) and STIG V1R3 audit-rule leverage (`NXS-LOG-002`).

---

## 1. Methodology & Scoring Formula

Every candidate from [weakness-catalog.yaml](../research/02-taxonomy/weakness-catalog.yaml) (`217` entries, `nixos-26.11@a70507a5bf7d`) was filtered to the M1 Gate A surfaces (`nixos`, `nix-daemon`, `flake`) and scored using the PLAN §5 6.2 formula:

$$\text{score} = \frac{\text{severity\_w} \times \text{prevalence\_w} \times \text{detectability\_w}}{\text{fp\_risk\_w}}$$

Scores are rounded to 2 decimal places and ranked descending.

### Factor weights

| Factor | Value | Meaning / grounding |
|---|---:|---|
| **`severity_w`** | `5` | `critical` (direct root/RCE takeover, plaintext store secret, cache-sig bypass) |
| | `4` | `high` (privilege escalation, disabled firewall, password SSH, unpinned supply chain) |
| | `3` | `medium` (defense-in-depth weakening, permissive default, weak crypto, missing audit) |
| | `2` | `low` (minor hardening gap, convenience exposure) |
| | `1` | `info` (policy/advisory note) |
| **`prevalence_w`** | `5` | `high` (`≥ 25.0%` GitHub corpus `N = 250`, or Phase 5 H2 eval-pilot / implicit-default override\*) |
| | `4` | `medium` (`5.0%–24.9%` GitHub corpus `N = 250`) |
| | `3` | `low` (`1.0%–4.9%` GitHub corpus `N = 250`) |
| | `2` | `unknown` (not measured in Phase 5; conservative prior between `low` and `rare`) |
| | `1` | `rare` (`< 1.0%` observed in Phase 5, including `0.0%` when checked) |
| **`detectability_w`** | `5` | Deterministic structured `eval` option (`config.*`) or exact AST node (`lib.fakeHash`) |
| | `4` | Clean hybrid / parameterized `eval` template or scoped AST sink (`builtins.readFile`, `nixConfig`, `types.path`) |
| | `3` | Bounded embedded-text, cross-option, or companion-file check (`audit.rules`, `nix.extraOptions`, `.envrc`, `shellHook`, `etc.*.text`, `Environment=`) |
| | `2` | Complex freeform/multi-file heuristic (`pam_pwquality`, `auditd.conf`, `polkit` JS) |
| | `1` | Weak/ambiguous static proxy requiring runtime state |
| **`fp_risk_w`** | `1.0` | Very low FP risk across deployments (`sandbox = false`, `require-sigs = false`, `permittedInsecurePackages`, `PermitEmptyPasswords`) |
| | `1.5` | Low FP risk; context exceptions cleanly absorbed by the 6 profiles (`trusted-users`, `PermitRootLogin`, `firewall = false`, `cleartext password`) |
| | `2.0` | Moderate FP risk; requires scoping, allowlists, or profiles (`substituters`, `openFirewall`, `nginx forceSSL`, secret sinks, `http://`/`git://`) |
| | `3.0` | High FP risk; context-dependent or noisy heuristic (`direnv use flake`, `avahi`, `currentSystem`) |
| | `4.0` | Very high FP risk; high alert fatigue without per-app tuning |

*\*Small-sample H2 caveat:* Five `eval`-only upstream defaults (`NXW-154`, `NXW-002`, `NXW-003`, `NXW-030`, `NXW-015`) received `prevalence_hint: high` in Phase 5.3 from `n = 3` evaluated NixOS hosts (`NXW-043` `systemd-boot.editor` from `44.8%` implicit-default omission in `N = 250`, `0/3` active in pilot). Re-measure rates once Phase 6 pre-hashed store reuse scales sandboxed eval beyond `50%` of flakes.

### Rule ID, engine, tier & context conventions

- **Dual IDs (Phase 4.1 [finding-model.md](../research/04-product/finding-model.md)):** immutable code `NXS-<DOMAIN>-NNN` + readable slug `<ns>/<slug>`, linking back via `weakness_ids: [NXW-...]`.
- **Execution engine ([ADR-0003](../decisions/0003-rule-engine.md)):** metadata `engine` values follow the `RuleMetadata` schema: `rego_v1` (Rego v1 executed by `regorus`, `default-features = false`, zero `http`/`net`/`opa-runtime`); `rnix_cst` (Rust CST visitor over `rnix-parser v0.15.1`); `hybrid` (CST leg + Rego leg); `companion` (non-Nix companion files such as `.envrc`, never parsed by `rnix`).
- **Rule tiers:** `default` (enabled out of the box; includes the `NXS-SEC-*` store-secret rules, which also carry `category: secrets` and the separate secrets accuracy gate in [rule-format.md](rule-format.md) §5.2), `compliance` (opt-in STIG/CIS posture rules), `strict` (opt-in higher-noise or companion-file rules).
- **Six context profiles (H9):** Every entry in [mvp-rules.yaml](mvp-rules.yaml) declares explicit severity/applicability overrides for `server`, `desktop`, `vm`, `container`, `installer`, and `builder` (`ci`).
- **Licensing hygiene:** `references.cis` contains **bare IDs only** (zero verbatim CIS Benchmark prose). `NXW-215` is **split** — `permittedInsecurePackages` ships as `NXS-SUP-002` (`NXW-122`, `high`), while `allowUnfree = true` (`180/207` hits) is excluded from default security alerts.

---

## 2. Full Prioritized M1 MVP Rule Table (45 Rules)

Ranked descending by `total_score`. Full metadata (`options`, `source_patterns`, `default_value`, `insecure_when`, `remediation_summary`, `context_overrides`, `references`, `notes`) lives in [mvp-rules.yaml](mvp-rules.yaml).

| # | Dual ID (`id` / `slug`) | `NXW` | Surface | Mode / Engine | Tier | Sev. | Prev. (GH `N=250`) | `S×P×D÷F` | Score | STIG / CIS | Basis |
|---:|---|---|---|---|---|---|---|---:|---:|---:|---|
| 1 | `NXS-SUP-002`<br>`supply-chain/permitted-insecure-packages` | `NXW-122` | `nixos` | `eval` / `rego_v1` | `default` | `high` | `medium` (`7.6%`) | `4×4×5÷1.0` | **80.00** | 0 / 0 | `score_core` |
| 2 | `NXS-DAEM-003`<br>`nix-daemon/sandbox-disabled` | `NXW-155` | `nix-daemon` | `eval` / `rego_v1` | `default` | `critical` | `low` (`2.0%`) | `5×3×5÷1.0` | **75.00** | 0 / 0 | `score_core` |
| 3 | `NXS-DAEM-001`<br>`nix-daemon/trusted-users` | `NXW-153` | `nix-daemon` | `eval` / `rego_v1` | `default` | `critical` | `medium` (`24.0%`) | `5×4×5÷1.5` | **66.67** | 0 / 0 | `score_core` |
| 4 | `NXS-DAEM-002`<br>`nix-daemon/allowed-users-unrestricted` | `NXW-154` | `nix-daemon` | `eval` / `rego_v1` | `default` | `high` | `high`\* (`0.0%` src) | `4×5×5÷1.5` | **66.67** | 1 / 0 | `score_core` |
| 5 | `NXS-SEC-001`<br>`secrets/user-cleartext-password` | `NXW-100` | `nixos` | `eval` / `rego_v1` | `default` | `critical` | `medium` (`15.2%`) | `5×4×5÷1.5` | **66.67** | 0 / 0 | `score_core` |
| 6 | `NXS-SSH-002`<br>`ssh/password-authentication` | `NXW-002` | `nixos` | `eval` / `rego_v1` | `default` | `high` | `high`\* (`5.6%` src) | `4×5×5÷1.5` | **66.67** | 0 / 0 | `score_core` |
| 7 | `NXS-DAEM-006`<br>`nix-daemon/accept-flake-config` | `NXW-167` | `nix-daemon` | `eval` / `rego_v1` | `default` | `high` | `low` (`2.0%`) | `4×3×5÷1.0` | **60.00** | 0 / 0 | `score_core` |
| 8 | `NXS-CTR-001`<br>`containers/docker-rootful-group` | `NXW-124` | `nixos` | `eval` / `rego_v1` | `default` | `high` | `medium` (`10.8%`) | `4×4×5÷1.5` | **53.33** | 0 / 0 | `score_core` |
| 9 | `NXS-NET-001`<br>`network/firewall-disabled` | `NXW-026` | `nixos` | `eval` / `rego_v1` | `default` | `high` | `medium` (`11.2%`) | `4×4×5÷1.5` | **53.33** | 2 / 1 | `score_core` |
| 10 | `NXS-SEC-002`<br>`secrets/user-inline-password-hash` | `NXW-101` | `nixos` | `eval` / `rego_v1` | `default` | `high` | `medium` (`13.2%`) | `4×4×5÷1.5` | **53.33** | 0 / 0 | `score_core` |
| 11 | `NXS-SSH-001`<br>`ssh/permit-root-login` | `NXW-001` | `nixos` | `eval` / `rego_v1` | `default` | `high` | `medium` (`10.0%`) | `4×4×5÷1.5` | **53.33** | 1 / 1 | `score_core` |
| 12 | `NXS-BOOT-001`<br>`kernel-boot/systemd-boot-editor` | `NXW-043` | `nixos` | `eval` / `rego_v1` | `default` | `medium` | `high`\* (`0.4%` src) | `3×5×5÷1.5` | **50.00** | 0 / 0 | `score_core` |
| 13 | `NXS-DAEM-008`<br>`nix-daemon/unsafe-native-code-eval` | `NXW-160` | `nix-daemon` | `eval` / `rego_v1` | `default` | `critical` | `unknown` (`—`) | `5×2×5÷1.0` | **50.00** | 0 / 0 | `score_core` |
| 14 | `NXS-SSH-003`<br>`ssh/kbd-interactive-auth` | `NXW-003` | `nixos` | `eval` / `rego_v1` | `default` | `medium` | `high`\* (`0.0%` src) | `3×5×5÷1.5` | **50.00** | 0 / 0 | `score_core` |
| 15 | `NXS-SSH-004`<br>`ssh/permit-empty-passwords` | `NXW-004` | `nixos` | `eval` / `rego_v1` | `default` | `critical` | `unknown` (`—`) | `5×2×5÷1.0` | **50.00** | 0 / 1 | `score_core` |
| 16 | `NXS-SUP-008`<br>`supply-chain/fake-placeholder-hash` | `NXW-206` | `flake` | `source` / `rnix_cst` | `default` | `medium` | `low` (`2.4%`) | `3×3×5÷1.0` | **45.00** | 0 / 0 | `score_core` |
| 17 | `NXS-AUTH-001`<br>`auth/passwordless-sudo` | `NXW-011` | `nixos` | `hybrid` / `hybrid` | `default` | `high` | `medium` (`22.4%`) | `4×4×4÷1.5` | **42.67** | 2 / 0 | `score_core` |
| 18 | `NXS-SUP-001`<br>`supply-chain/nixconfig-privileged-keys` | `NXW-210` | `flake` | `source` / `rnix_cst` | `default` | `high` | `medium` (`11.6%`) | `4×4×4÷1.5` | **42.67** | 0 / 0 | `score_core` |
| 19 | `NXS-AUTH-003`<br>`auth/passwordless-doas` | `NXW-013` | `nixos` | `eval` / `rego_v1` | `default` | `high` | `low` (`1.6%`) | `4×3×5÷1.5` | **40.00** | 0 / 0 | `score_core` |
| 20 | `NXS-DAEM-005`<br>`nix-daemon/untrusted-substituters` | `NXW-158` | `nix-daemon` | `eval` / `rego_v1` | `default` | `high` | `medium` (`24.0%`) | `4×4×5÷2.0` | **40.00** | 0 / 0 | `score_core` |
| 21 | `NXS-DAEM-009`<br>`nix-daemon/sandbox-relaxed` | `NXW-156` | `nix-daemon` | `eval` / `rego_v1` | `default` | `high` | `unknown` (`—`) | `4×2×5÷1.0` | **40.00** | 0 / 0 | `score_core` |
| 22 | `NXS-DSK-001`<br>`desktop/display-manager-autologin` | `NXW-143` | `nixos` | `eval` / `rego_v1` | `default` | `high` | `medium` (`10.8%`) | `4×4×5÷2.0` | **40.00** | 1 / 0 | `score_core` |
| 23 | `NXS-NET-003`<br>`network/trusted-non-loopback-interfaces` | `NXW-027` | `nixos` | `eval` / `rego_v1` | `default` | `high` | `medium` (`8.4%`) | `4×4×5÷2.0` | **40.00** | 0 / 0 | `score_core` |
| 24 | `NXS-NET-002`<br>`network/openssh-open-firewall` | `NXW-030` | `nixos` | `eval` / `rego_v1` | `default` | `medium` | `high`\* (`9.6%` src) | `3×5×5÷2.0` | **37.50** | 0 / 0 | `score_core` |
| 25 | `NXS-AUTH-002`<br>`auth/mutable-users` | `NXW-015` | `nixos` | `eval` / `rego_v1` | `default` | `low` | `high`\* (`3.2%` src) | `2×5×5÷1.5` | **33.33** | 2 / 1 | `score_core` |
| 26 | `NXS-CTR-003`<br>`containers/docker-oci-port-firewall-bypass` | `NXW-131` | `nixos` | `eval` / `rego_v1` | `default` | `high` | `low` (`3.2%`) | `4×3×4÷1.5` | **32.00** | 0 / 0 | `score_core` |
| 27 | `NXS-SUP-003`<br>`supply-chain/missing-flake-lock-or-channels` | `NXW-208` | `flake` | `hybrid` / `hybrid` | `default` | `medium` | `medium` (`17.2%`) | `3×4×4÷1.5` | **32.00** | 0 / 0 | `score_core` |
| 28 | `NXS-SUP-004`<br>`supply-chain/unpinned-unhashed-fetcher` | `NXW-205` | `flake` | `source` / `rnix_cst` | `default` | `high` | `low` (`4.4%`) | `4×3×4÷1.5` | **32.00** | 0 / 0 | `score_core` |
| 29 | `NXS-TLS-001`<br>`crypto-tls/nginx-missing-force-ssl` | `NXW-091` | `nixos` | `eval` / `rego_v1` | `default` | `high` | `medium` (`10.4%`) | `4×4×4÷2.0` | **32.00** | 0 / 0 | `score_core` |
| 30 | `NXS-SEC-003`<br>`secrets/readfile-or-path-literal` | `NXW-112` | `nixos` | `source` / `rnix_cst` | `default` | `critical` | `low` (`4.8%`) | `5×3×4÷2.0` | **30.00** | 0 / 0 | `score_core` |
| 31 | `NXS-SSH-005`<br>`ssh/use-pam-disabled` | `NXW-024` | `nixos` | `eval` / `rego_v1` | `compliance` | `high` | `unknown` (`—`) | `4×2×5÷1.5` | **26.67** | 2 / 1 | `score_core` |
| 32 | `NXS-CTR-002`<br>`containers/docker-tcp-socket` | `NXW-125` | `nixos` | `eval` / `rego_v1` | `default` | `critical` | `rare` (`0.0%`) | `5×1×5÷1.0` | **25.00** | 0 / 0 | `score_core` |
| 33 | `NXS-DAEM-004`<br>`nix-daemon/require-sigs-disabled` | `NXW-157` | `nix-daemon` | `eval` / `rego_v1` | `default` | `critical` | `rare` (`0.4%`) | `5×1×5÷1.0` | **25.00** | 1 / 0 | `score_core` |
| 34 | `NXS-SEC-004`<br>`secrets/secret-file-types-path` *(Tier 2)* | `NXW-119` | `nixos` | `hybrid` / `hybrid` | `default` | `high` | `low` (`2.0%`) | `4×3×4÷2.0` | **24.00** | 0 / 0 | `score_core` |
| 35 | `NXS-SUP-007`<br>`supply-chain/insecure-input-transport` | `NXW-207` | `flake` | `source` / `rnix_cst` | `default` | `medium` | `medium` (`9.6%`) | `3×4×4÷2.0` | **24.00** | 0 / 0 | `score_core` |
| 36 | `NXS-TLS-002`<br>`crypto-tls/ssh-weak-crypto` | `NXW-096` | `nixos` | `eval` / `rego_v1` | `compliance` | `medium` | `unknown` (`—`) | `3×2×5÷1.5` | **20.00** | 2 / 3 | `score_core` |
| 37 | `NXS-DAEM-007`<br>`nix-daemon/extra-options-bypass` | `NXW-165` | `nix-daemon` | `hybrid` / `hybrid` | `strict` | `medium` | `medium` (`16.8%`) | `3×4×3÷2.0` | **18.00** | 0 / 0 | `score_core` |
| 38 | `NXS-SEC-005`<br>`secrets/writetext-inline-secret` | `NXW-114` | `nixos` | `source` / `rnix_cst` | `default` | `high` | `low` (`1.6%`) | `4×3×3÷2.0` | **18.00** | 0 / 0 | `score_core` |
| 39 | `NXS-NET-004`<br>`network/wildcard-bind-exposed` *(Tier 2)* | `NXW-031`–`034` | `nixos` | `eval` / `rego_v1` | `default` | `high` | `unknown` (`—`) | `4×2×4÷2.0` | **16.00** | 0 / 0 | `score_core` |
| 40 | `NXS-SUP-006`<br>`supply-chain/direnv-use-flake-autoload` | `NXW-213` | `flake` | `source` / `companion` | `strict` | `high` | `medium` (`23.2%`) | `4×4×3÷3.0` | **16.00** | 0 / 0 | `score_core` |
| 41 | `NXS-LOG-001`<br>`logging-audit/auditd-disabled` | `NXW-080` | `nixos` | `eval` / `rego_v1` | `compliance` | `medium` | `unknown` (`—`) | `3×2×5÷2.0` | **15.00** | 2 / 2 | `score_core` |
| 42 | `NXS-SUP-005`<br>`supply-chain/devshell-shellhook-remote-exec` | `NXW-211` | `flake` | `source` / `rnix_cst` | `default` | `critical` | `rare` (`0.0%`) | `5×1×3÷1.0` | **15.00** | 0 / 0 | `score_core` |
| 43 | `NXS-LOG-002`<br>`logging-audit/kernel-audit-rules` | `NXW-081` | `nixos` | `eval` / `rego_v1` | `compliance` | `medium` | `unknown` (`—`) | `3×2×3÷2.0` | **9.00** | 16 / 2 | `strategic_compliance` |
| 44 | `NXS-SEC-006`<br>`secrets/etc-text-inline-secret` | `NXW-113` | `nixos` | `hybrid` / `hybrid` | `default` | `high` | `rare` (`0.4%`) | `4×1×3÷2.0` | **6.00** | 0 / 0 | `strategic_rq12` |
| 45 | `NXS-SEC-007`<br>`secrets/systemd-environment-secret` | `NXW-115` | `nixos` | `hybrid` / `hybrid` | `default` | `high` | `rare` (`0.0%`) | `4×1×3÷2.0` | **6.00** | 0 / 0 | `strategic_rq12` |

*Notes:*
- `NXS-SUP-006` (`NXW-213` `.envrc` `use flake`) requires `--scan-companions` opt-in (Phase 4.1/4.3).
- `NXS-SEC-006` (`NXW-113`) must tighten `isSecretFileName` plus require content signal to eliminate Phase 5.3's `config.env` FP.
- `NXS-SUP-007` (`NXW-207`) scopes strictly to `inputs.<name>.url` and fetcher `url` attributes to eliminate Phase 5.2's raw doc/comment URL noise.
- `NXS-DAEM-004` (`NXW-157`) is recommended for `suppression_policy.forbidden_rules` in strict CI policies.

---

## 3. Coverage Summary

### By surface, detection mode, engine, tier & severity

| Dimension | Breakdown (`N = 45`) |
|---|---|
| **Surface** | `nixos`: **`29`** (`64.4%`) · `nix-daemon`: **`9`** (`20.0%`) · `flake`: **`7`** (`15.6%`) · `home-manager`: `0` (M2) · `nix-darwin`: `0` (M3) |
| **Detection / Engine** | `eval` / `rego_v1`: **`31`** (`68.9%`) · `source` / `rnix_cst`: **`7`** (`15.6%`) · `source` / `companion`: **`1`** (`2.2%`) · `hybrid` / `hybrid`: **`6`** (`13.3%`) |
| **Tier** | `default`: **`39`** (`86.7%`) · `compliance`: **`4`** (`8.9%`) · `strict`: **`2`** (`4.4%`) |
| **Severity** | `critical`: **`9`** (`20.0%`) · `high`: **`25`** (`55.6%`) · `medium`: **`10`** (`22.2%`) · `low`: **`1`** (`2.2%`) |
| **Confidence** | `high`: **`35`** (`77.8%`) · `medium`: **`10`** (`22.2%`) |
| **`nix_unique`** | `true`: **`26`** (`57.8%`) · `false`: **`19`** (`42.2%`) |
| **Autofix `applicability`** | `MaybeIncorrect`: **`26`** · `HasPlaceholders`: **`12`** · `MachineApplicable`: **`5`** · `Unspecified`: **`2`** |
| **Selection basis** | `score_core`: **`42`** (`93.3%`) · `strategic_rq12`: **`2`** (`4.4%`) · `strategic_compliance`: **`1`** (`2.2%`) |

### By category (10 of 13 Phase 2 categories in M1)

| Category | Rules | Share | Representative IDs |
|---|---:|---:|---|
| `nix-daemon` | 9 | 20.0% | `NXS-DAEM-001`–`009` |
| `authentication` | 8 | 17.8% | `NXS-SSH-001`–`005`, `NXS-AUTH-001`–`003` |
| `supply-chain` | 8 | 17.8% | `NXS-SUP-001`–`008` |
| `secrets` | 7 | 15.6% | `NXS-SEC-001`–`007` |
| `network-exposure` | 4 | 8.9% | `NXS-NET-001`–`004` |
| `containers-virt` | 3 | 6.7% | `NXS-CTR-001`–`003` |
| `crypto-tls` | 2 | 4.4% | `NXS-TLS-001`–`002` |
| `logging-audit` | 2 | 4.4% | `NXS-LOG-001`–`002` |
| `kernel-boot` | 1 | 2.2% | `NXS-BOOT-001` |
| `desktop` | 1 | 2.2% | `NXS-DSK-001` |

*(Zero M1 rules in `service-sandboxing`, `filesystem`, and `other` — deferred to M2/post-MVP; systemd unit checks integrate cleanly with `systemd-analyze security --offline=yes`.)*

### Compliance & standards coverage

| Standard | Unique IDs in M1 | Total catalog / checkable | Coverage | Notes |
|---|---:|---:|---:|---|
| **DISA Anduril NixOS STIG V1R3** | **`31`** | `84` checkable (`103` total) | **`36.9%`** | Covers **2/2 (`100%`)** Nix-specific STIG controls (`V-268152`, `V-268154`), plus `V-268078`, `V-268080`, `V-268089`–`091`, `V-268094`–`100`, `V-268119`, `V-268130`, `V-268137`–`138`, `V-268148`, `V-268155`–`159`, `V-268163`–`167`, `V-268172`, `V-268176`. Fixes V1R3 option-drift typos on canonical 26.11 paths. |
| **CIS DIL v2.0.0 (IDs only)** | **`11`** | `54` in catalog | **`20.4%`** | Bare IDs only (`3.5.3`, `4.1.2`, `4.1.3`, `4.1.18`, `5.2.10`, `5.2.11`, `5.2.13`, `5.2.14`, `5.2.15`, `5.2.20`, `6.2.1`). Zero verbatim CIS prose. |
| **MITRE CWE (active)** | **`39`** | `65` in catalog | **`60.0%`** | Zero deprecated CWEs (`CWE-377` excluded). |
| **NIST SP 800-53 Rev. 5** | **`39`** | `60` in catalog | **`65.0%`** | Includes Rev. 5 `SR-3` (withdrawn Rev. 4 `SA-12` already replaced). |

### Phase 3.5 Tier 1 / Tier 2 option-mining coverage

From [secrets-and-option-mining.md](../research/03-feasibility/secrets-and-option-mining.md) (`26,121` NixOS visible options at `nixos-26.11@a70507a5bf7d`):

| Mining tier | Phase 3.5 yield | Covered in M1 | Remaining (M1.5 / M2 / M3) |
|---|---:|---|---|
| **Tier 2 — `types.path` secret `*File`/`*Path`** | `305` total (`299` NixOS, `1` HM, `5` darwin) | **`299` NixOS** via parameterized template **`NXS-SEC-004`** (`NXW-119`) | `1` HM (M2), `5` darwin (M3) |
| **Tier 2 — Wildcard listen/bind defaults** | `193` NixOS (`0.0.0.0`, `::`, `[::]`, `*`) | **`193` NixOS** via parameterized template **`NXS-NET-004`** (`NXW-031`–`034`) | Refine per-service auth joins |
| **Tier 1 — `openFirewall = true` defaults** | `13` NixOS | `1` anchor in M1 (`NXS-NET-002` OpenSSH) | `12` remaining (`avahi`, `mosh`, `localsend`, `tailscale.derper`, etc.) — opt-in pack / M2 |
| **Tier 1 — `foo`/`fooFile` & inline store warnings** | `36` core (`42` expanded) NixOS pairs; `76` NixOS / `6` HM options total | `NXS-SEC-001`/`002` cover user passwords & inline hashes | Service-specific pairs (`NXW-102`–`110`, `117`, `120`) generated as M1.5/M2 data pack |

### Phase 5.2 empirical coverage on M1 surfaces

- **Measured M1-surface `NXW` entries covered:** **`37 / 51` (`72.5%`)**.
- **Top co-occurrence cluster covered (`4/4`):** `NXW-153` (`trusted-users`), `NXW-158` (substituters), `NXW-165` (`nix.extraOptions`), and `NXW-011` (passwordless sudo) — lift `1.91×–2.26×`.

---

## 4. Top Excluded & Deferred Candidates

`169` of `217` catalog entries remain outside M1 (`nixos`: `120`, `home-manager`: `21`, `nix-darwin`: `15`, `flake`: `7`, `nix-daemon`: `6`).

### M2 — Home Manager (`21` entries, `home-manager.nixosModules` first)

| `NXW` | Sev. | Prev. (GH `N=250`) | Title / summary | Rationale for M2 |
|---|---|---|---|---|
| `NXW-178` | `critical` | `medium` (`6.4%`) | Secrets in `home.file` / `xdg.configFile` | **#1 M2 priority**; piggybacks on NixOS eval via `home-manager.nixosModules` |
| `NXW-168` | `high` | `low` (`4.8%`) | SSH `ForwardAgent` broadly enabled | Phase 5.3 caught a real source-vs-eval disagreement on `repo-17` |
| `NXW-184` | `high` | `low` (`1.2%`) | Git `credential.helper = "store"` | Clean eval rule on `programs.git.settings` |
| `NXW-181` | `critical` | `unknown` | AWS creds in `programs.awscli.credentials` | Tier 1 HM secret pair |
| `NXW-182` | `critical` | `unknown` | Tokens in `programs.npm`/`docker-cli` | Store-secret sink (HM) |
| `NXW-173` | `high` | `unknown` | Syncthing GUI / key in store | High-impact user daemon |

### M3 — `nix-darwin` (`15` entries)

| `NXW` | Sev. | Prev. (GH / Darwin) | Title / summary | Rationale for M3 |
|---|---|---|---|---|
| `NXW-201` | `high` | `low` (`2.0%` / `6.6%` Darwin) | macOS download quarantine disabled | Surface-denominator priority inside `nix-darwin` (`76` repos) |
| `NXW-200` | `high` | `unknown` | `nix.settings.sandbox` defaults to **`false`** | Critical platform divergence vs NixOS (`true`); pairs with `NXS-DAEM-003` |
| `NXW-192` | `critical` | `unknown` | Permissive `security.sudo.extraConfig` | Reuses `NXS-AUTH-001` sudoers parser |
| `NXW-199` | `high` | `unknown` | `darwin.linux-builder` key leakage | GHSA-backed macOS builder exposure |
| `NXW-194` | `high` | `rare` (`0.4%`) | Application Firewall disabled / `null` | Unmanaged macOS default |

### M1-surface deferrals (low score, high FP, overlap, or complex embedded text)

| `NXW` | Surface | Sev. | Prev. | Rationale for deferral |
|---|---|---|---|---|
| `NXW-215` | `flake` | `medium` | `high` (`46.8%`) | **Split per Phase 5.2:** `permittedInsecurePackages` shipped as `NXS-SUP-002` (`NXW-122`); `allowUnfree = true` (`180/207` hits) is licensing policy (`info`), not security. IFD check (`3` hits) deferred to `strict`. |
| `NXW-209` | `flake` | `medium` | `medium` (`10.4%`) | High FP risk (`currentSystem` = `171` matches, mostly non-security reproducibility); defer to M2 `strict`. |
| `NXW-037` | `nixos` | `low` | `medium` (`14.0%`) | Desktop/LAN mDNS noise (`fp_risk_w = 3.0`, score `13.33`); defer to M2 `strict` / `openFirewall` pack. |
| `NXW-204` | `flake` | `high` | `rare` (`0.0%`) | `__noChroot = true` is a no-op when `nix.settings.sandbox = true`; already blocked in effect by `NXS-DAEM-003`/`009` (`score = 20.0`). |
| `NXW-036` | `nixos` | `medium` | `medium` (`5.6%`) | Samba SMB/NetBIOS — service-specific, moderate FP on home NAS; M2 pack. |
| `NXW-144` | `nixos` | `high` | `low` (`4.4%`) | Console TTY autologin — lower reach than DM autologin (`NXS-DSK-001`, `10.8%`). |
| `NXW-127` | `nixos` | `high` | `low` (`1.6%`) | Podman rootful Docker-compatible socket — lower reach than Docker (`NXS-CTR-001`, `10.8%`). |
| `NXW-035` | `nixos` | `high` | `low` (`1.6%`) | NFS exports hybrid text parser — complex syntax, low corpus reach. |
| `NXW-028` | `nixos` | `medium` | `low` (`4.0%`) | Broad firewall port ranges — subjective threshold / FP risk. |
| `NXW-162` | `nix-daemon` | `medium` | `low` (`1.6%`) | Experimental Nix features (`ca-derivations`, etc.) — often benign dev usage; defer to `strict`. |
| `NXW-151` | `nixos` | `high` | `rare` (`0.8%`) | `nixos-rebuild --target-host root@` — `0/309` CI YAML hits in Phase 5.2; defer to companion-file pack. |
| `NXW-102`, `103`, `108` | `nixos` | `critical` | `unknown` | Service-specific inline secret keys (WireGuard, `wg-quick`, BorgBackup) — ship via generated Tier 1 `foo`/`fooFile` data pack in M1.5; `./path` literals already caught by `NXS-SEC-004`. |
| `NXW-166` | `nix-daemon` | `critical` | `unknown` | `nix.sshServe.trusted` — niche remote-serve setup; M1.5 `nix-daemon` tail. |
| `NXW-016` | `nixos` | `critical` | `unknown` | Odoo `list_db = true` — narrow single-app exposure. |
| `NXW-021`, `022`, `087` | `nixos` | `medium` | `unknown` | High STIG density (`8` / `4` / `7` V-IDs), but require fragile embedded text parsing (`pwquality.conf`, PAM stacks, `auditd.conf`); defer to M2 **STIG compliance pack**. |
| `NXW-058` | `nixos` | `low` | `unknown` | `13` CIS IDs for legacy kernel module blacklists — opt-in `compliance`/`strict` pack (M2). |
| `NXW-063`–`076` | `nixos` | `low`–`high` | `unknown` | Systemd service hardening directives — integrate with `systemd-analyze security --offline=yes --json` oracle instead of duplicating rules. |

---

## 5. References & Related Documents

- Machine-readable catalog: [mvp-rules.yaml](mvp-rules.yaml)
- Weakness catalog (217 entries): [weakness-catalog.yaml](../research/02-taxonomy/weakness-catalog.yaml)
- Phase summaries: [Phase 1](../research/01-landscape/SUMMARY.md) · [Phase 2](../research/02-taxonomy/SUMMARY.md) · [Phase 3](../research/03-feasibility/SUMMARY.md) · [Phase 4](../research/04-product/SUMMARY.md) · [Phase 5](../research/05-corpus/SUMMARY.md)
- Key backing reports: [prevalence.md](../research/05-corpus/prevalence.md) · [eval-pilot.md](../research/05-corpus/eval-pilot.md) · [secrets-and-option-mining.md](../research/03-feasibility/secrets-and-option-mining.md) · [finding-model.md](../research/04-product/finding-model.md) · [compliance-mapping.md](../research/02-taxonomy/compliance-mapping.md)
- ADRs: [ADR-0001](../decisions/0001-project-direction.md) (`accepted`) · [ADR-0002](../decisions/0002-surface-priority-order.md) (`accepted`) · [ADR-0003](../decisions/0003-rule-engine.md) (`accepted`) · [ADR-0004](../decisions/0004-implementation-stack.md) (`accepted`) · [ADR-0005](../decisions/0005-license.md) (`accepted`)
