---
title: Rule Format, Controls, and Testing Specification (v1)
phase: 6
step: 6.4
status: living
date: 2026-12-27
nixpkgs_ref: nixos-26.11@a70507a5bf7d
schema_version: 1
---

# Rule Format, Controls, and Testing Specification (`v1`)

> **Status:** Implementation-ready design specification aligning [ADR-0003](../decisions/0003-rule-engine.md) (`Rego v1` via hardened `regorus v0.15.0` + Rust CST over `rnix-parser v0.15.1`), [ADR-0004](../decisions/0004-implementation-stack.md) (Rust `edition = "2024"` + subprocess `nix eval --json`), [finding-model.md](finding-model.md), and [Track 5.4 Evaluation Methodology](../research/05-corpus/evaluation-methodology.md). Implemented in M1: `rules/`, `scripts/build_manifest.py`, `crates/nixsast-rules`.

---

## 1. `Rego v1` eval-rule contract (`regorus v0.15.0`)

Every evaluated-config rule (and the eval leg of hybrid rules) is authored in **`Rego v1`** and executed in-process by **`microsoft/regorus v0.15.0`** compiled with `default-features = false` (omitting `http`, `net`, and `opa-runtime`).

### 1.1 Input JSON envelope (option-extractor contract)

Combines Track 3.2's batched `extract.nix` ([evaluation.md](../research/03-feasibility/evaluation.md)) with Track 3.3's `valueMeta` attribution ([provenance.md](../research/03-feasibility/provenance.md)). Secrets are **projected inside Nix before JSON leaves stdout** — raw `d.value` from `definitionsWithLocations` and plaintext values of `sensitive: true` options are never serialized.

```json
{
  "schema_version": 1,
  "surface": "nixos",
  "target": "nixosConfigurations.web01",
  "nixpkgs_ref": "nixos-26.11@a70507a5bf7d",
  "eval_mode": "sandboxed-eval",
  "active_profiles": ["server"],
  "config": {
    "services": {
      "openssh": {
        "enable": true,
        "settings": { "PermitRootLogin": "yes" }
      },
      "keepalived": {
        "enable": true,
        "secretFile": {
          "redacted": true,
          "isSet": true,
          "valueType": "path",
          "isEmpty": false,
          "isInStore": true,
          "startsWithRunSecrets": false,
          "hasInlineSecretKey": false,
          "hasShellExpansion": false,
          "isUri": false,
          "hashScheme": null,
          "length": null
        }
      }
    },
    "nix": {
      "settings": {
        "trusted-users": ["root", "@wheel"],
        "allowed-users": ["*"]
      }
    }
  },
  "options": {
    "services.openssh.settings.PermitRootLogin": {
      "isDefined": true,
      "highestPrio": 100,
      "defFiles": [{ "file": "/nix/store/<self>/hosts/web01/ssh.nix" }],
      "declarationPositions": [
        { "file": "/nix/store/<nixpkgs>/nixos/modules/services/networking/ssh/sshd.nix", "line": 204, "column": 5 }
      ],
      "viaValueMeta": true
    }
  }
}
```

**Envelope invariants:**
- Effective values live under `input.config.*` (never `options.*.value`). For Home Manager 26.11 `programs.ssh.settings."*"`, extractors read `config.programs.ssh.settings."*".data.<key>` while resolving option metadata at `options.programs.ssh.settings."*"`.
- Derivations (`type == "derivation"`) are replaced with `{ "_type": "derivation-omitted", "name": "..." }`.
- Sensitive options (`sensitive: true`) replace raw values with the structural projection object shown above (`redacted: true`, never plaintext, prefixes, or unkeyed hashes). `hasShellExpansion` (added 2026-12-29 for `NXS-SEC-008`) says that a shell expands the string at run time (`$VAR`, `${…}`, `$(…)`, backticks): Home Manager exports session variables as `NAME="value"`, so such a value is a lookup, not the secret. `isUri` says the string is a URI without credentials (`op://vault/item/field`, a secret-manager reference).
- Free text is classified in `derived.secret_scan` (one entry per scanned value: `path`, `assignments[{line, key, kind}]`, `privateKey`, `tokenFormat`, `urlCredentials`, and for texts `spacedPassword`, a netrc/msmtp `password <value>` line). Scanned values: NixOS `environment.etc.<name>.text` and systemd environments (`NXS-SEC-006`/`007`), and Home Manager `home.file`/`xdg.{config,data,cache,state}File.<name>.text` (`NXS-SEC-009`). A command substitution or `${…}` expansion is a `placeholder` and a boolean or keyword value (`true`, `no`, `off`, `none`, …, as the source leg's `is_flag`) a `flag`, and a number or duration under a key naming an amount or a limit (`token_limit = 4096`, `max_tokens`, `token_ttl = "1h"`, as the source leg's `is_quantity_key`) a `quantity`, not a `literal`. `derived.git_credential_helpers` (`NXS-SEC-011`) gives the kind of each Home Manager `programs.git.settings.credential[.<url>].helper` entry (`store`, `cache`, `reset`, `other`), whose values stay redacted.
- `options.<path>.defFiles[]` strips `d.value` and strips `, via option ...` suffixes (`lib/types.nix:1996`).
- Submodule/freeform provenance uses `valueMeta.configuration.options.<subopt>` and `valueMeta.attrs.<k>.configuration.options.<subopt>` (Track 3.3). Scalar `attrsOf` leaves fall back to the nearest ancestor option + AST suffix lookup.

### 1.2 Output violation shape

Each rule package (`package nixsast.rules.<domain>.<slug>`) emits a set `deny contains violation if { ... }`. The Rust core enriches each violation with `metadata.yaml`, `controls/*.yaml`, `valueMeta` + `rnix-parser` AST `line:col`, context-profile adjustments, dual SHA-256 fingerprints, and suppressions to construct a schema-valid `Finding` ([finding-model.md](finding-model.md) §10).

| Field | Type | Required | Notes |
|---|---|---|---|
| `rule_id` | `RuleCode` string | Yes | Must match `metadata.yaml` `id` (e.g., `"NXS-SSH-001"`) |
| `option_path` | string | Yes | Canonical option path (e.g., `"services.openssh.settings.PermitRootLogin"`) |
| `message` | string | Yes | Concise finding explanation (never embeds raw secret values) |
| `redacted` | boolean | Yes | `true` for any sensitive option or store-secret rule |
| `actual_value` | JSON value | Conditional | **Forbidden** when `redacted == true` (enforced by schema invariant) |
| `expected_condition` | string | No | Human-readable safe expectation (e.g., `"\"no\""`) |
| `severity_override` | `Severity` string | No | Optional dynamic override (e.g., `"yes"` → `"critical"`, `"prohibit-password"` → `"medium"`) |
| `ast_anchor_key` | string | No | Disambiguates multi-item attrsets (e.g., `"alice"` or `"fixture-app/config.env"`) for `primary` fingerprint |
| `secret_kind` | string | No | Structural kind when `redacted == true` (e.g., `"store_path_literal"`) |
| `remediation_key` | string (`RemediationKey`: lowercase words joined by `-`, ≤ 64 chars) | No | *(2026-12-29, decision D2)* Names the deny branch for `remediation.variants` (§3.1), e.g. `"allow-no-password-login"`. A string literal in `rule.rego`; the rule never carries remediation text |

### 1.3 `regorus v0.15.0` constraints & forbidden constructs

| Constraint | Rule for NixSAST Rego authors | Rationale |
|---|---|---|
| **Negation** | `not x = val` and `not x == val` are both allowed and behave identically on `regorus v0.15.0` and OPA. Do **not** swap them for `x != val` unless you mean "defined and different". **Never** pass a possibly undefined reference straight into a negated call (`not f(input.a.b)`): bind it first (`v := input.a.b; not f(v)`) or check definedness. Type-guard before builtins inside `not` (`is_string(v); not startswith(v, "x")`). | Measured on 45 cases: `not f(<undefined>)` is undefined in OPA but `true` (a finding) in `regorus`, and builtin type errors inside `not` differ between engines. The research-era claim that `regorus` rejects `not x = val` does not hold for `v0.15.0` `[V]` ([M0.5 regorus smoke checks](../../experiments/M0.5-regorus/README.md)). |
| **Forbidden runtime capabilities** | Build `regorus` with `default-features = false` and exactly the locked feature set in `crates/nixsast-rules`. `http`, `net`, `opa-runtime`, `full-opa`, `opa-no-std`, `azure-rbac`, `azure_policy`, and `default` MUST be absent, and any feature outside the allowlist fails CI (`scripts/check-regorus-features.sh`, run over both the default and `--all-features` trees). | Prevents untrusted custom rules from touching the network or runtime metadata. |
| **Available builtins** | Lint every rule with `opa check --strict --capabilities nix/opa-capabilities.regorus-0.15.0.json` (114 builtins; `rand.intn` removed as nondeterministic). Not available: `rego.metadata.*`, `crypto.*`, `strings.split_n`, `uri.*`, `array.flatten`, `time.*`, `net.*`, `http.send`, `opa.runtime`. `glob.match` **is** available (`glob` feature); `walk` needs the `graph` feature. | `regorus` reports a missing builtin only when it is evaluated, so a rule body that never reaches it silently yields `undefined`; the capabilities file turns this into a compile error `[V]` ([M0.5 regorus smoke checks](../../experiments/M0.5-regorus/README.md)). Regenerate it whenever the `regorus` version or feature set changes. |
| **Regular expressions** | Write `\s`, `\d`, `\w` and `\b` as POSIX classes (`[[:space:]]`, `[[:digit:]]`, `[[:alnum:]_]`) or explicit sets. `scripts/build_manifest.py` rejects Perl classes in any `.rego` file under `rules/`. | `regorus` is built with `default-features = false`, so its `regex` crate lacks Unicode Perl classes: `regex.match(`\s`, …)` is an evaluation error in `regorus` while `opa check`/`opa test` accept it (Go RE2 treats them as ASCII). Found by the dual-runtime test (`crates/nixsast-rules/tests/rego_parity.rs`) on `NXS-AUTH-001`/`NXS-AUTH-003`; POSIX classes are ASCII in both engines `[V]`. |
| **Strict errors & parity** | The engine runs with `Engine::set_strict_builtin_errors(true)`. CI runs each rule's fixtures through `regorus` in both strict and non-strict mode and through `opa test` (OPA `1.21.2`, the pinned nixpkgs version, has no strict flag for `opa test`); non-strict `regorus` must match `opa test`, and any strict-mode error on a fixture is a rule bug. | Surfaces type/builtin bugs instead of silently failing to fire `[V]` ([M0.5 regorus smoke checks](../../experiments/M0.5-regorus/README.md)). |
| **CPU & memory limits** | Built-in rules: every `Engine` gets an `ExecutionTimerConfig` (500 ms per rule), default-or-tighter `PolicyLengthConfig`, and an input JSON cap of 16 MiB. Untrusted `--rules` packs: evaluate only in a child worker process with an OS wall-clock kill and a cgroup `memory.max` cap. Never enable `allocator-memory-limits` in the main binary. | The timer is cooperative: an exponential comprehension stopped at 536 ms under a 500 ms limit (16.2 s uncapped), but a single long builtin call overran a 10–50 ms limit by 739–848 ms. `allocator-memory-limits` swaps the global allocator for C mimalloc and caps the **whole process** (an unrelated 128 MiB allocation broke a tiny policy) `[V]` ([M0.5 regorus smoke checks](../../experiments/M0.5-regorus/README.md)).

### 1.4 Rego CI validation toolchain

Every PR touching `rules/**/*.rego` runs:
1. `cargo tree` check confirming `regorus` builds without `http`, `net`, or `opa-runtime`.
2. `opa check --strict --capabilities nix/opa-capabilities.regorus-0.15.0.json --ignore tests rules` (`tests/` directories hold Nix fixtures and their expectations, never Rego data; the builtins and features regorus 0.15.0 actually supports; no `http.send`, `opa.runtime`, `template_strings`).
3. `opa fmt --list rules/` (zero formatting diffs).
4. `regal lint rules/` (official Rego linter).
5. **Dual parity test:** `rule_test.rego` passes **100%** under **both** `opa test` **and** the Rust `regorus v0.15.0` test runner.

---


> **Surfaces (M2.4, M3.1).** An eval rule runs on every input of the surfaces it lists. A `nixos` or `nix-daemon` rule receives NixOS host inputs; a `nix-daemon` or `nix-darwin` rule receives nix-darwin host inputs (`darwinConfigurations.<name>`, `surface: "nix-darwin"`), so `nix-daemon` rules must hold on both platforms' `nix.settings` (nix-darwin defaults `sandbox` to `false`). A rule may list `nixos` and `nix-darwin` when its options exist in both with the same meaning (verified against the pinned nix-darwin source; options missing on darwin simply read as unset, so the rule must not fire on them). Its darwin findings report `surface: "nix-darwin"`, its NixOS findings the first listed surface. With `nix.enable = false` (`hints.nixManaged == false`) the nix.conf view is empty and `lib.nix_unmanaged` holds: rules about `nix.*` options must stay silent, because neither platform then writes nix.conf. A `home-manager` rule receives Home Manager configurations: standalone `homeConfigurations.<name>` and each `home-manager.users.<user>` of a NixOS or nix-darwin host. Its `options` are written relative to the HM configuration (`programs.git.settings.http.sslVerify`), and the engine extracts `home-manager.users.*.<path>` for hosts and re-prefixes the finding's `option_path`. The input carries `home_manager = { user, nixos_module, darwin_module }` (a standalone configuration has no `user`, and both flags `false`). Read Home Manager SSH directives from `programs.ssh.settings.<host>.data.<Directive>`: they are a DAG, `matchBlocks` is deprecated, and the old flat options throw. The block's host pattern is `data.header` (`Host *.example.org`, `Match all`), not the attribute name; `lib.hm_ssh_blocks`, `lib.hm_ssh_directive` (case-insensitive) and `lib.hm_ssh_wildcard` in `rules/lib/nixsast/util.rego` do this. For a NixOS host's user, the `derived` views keyed by path (`secret_scan`, `store_copies`, `git_credential_helpers`) are re-rooted at the user like `config`. Home Manager file sets and `home.sessionVariables` expand only the names a user defined, not those Home Manager's own modules set (as for `environment.etc`). Layer 3 evaluates every case of a `home-manager` rule twice (§5.2). The first rules shipped on 2026-12-29 (registry slice `v0.2`).

## 2. Rust CST source-rule contract (`rnix-parser v0.15.1`)

Source-only rules (and the source leg of hybrid rules, plus CST line/col correlation for eval rules) are implemented as **Rust CST visitors over `NixOS/rnix-parser v0.15.1` (`rowan 0.17`, `MIT`)** — NixSAST's **single Nix parser** (zero CGo / `cc` build dep, native `|>`/`<|` pipe-operator support, 100% lossless whitespace & comment preservation).

### 2.1 Core contracts

1. **Line/column indexing (`LineIndex`):** `rnix-parser` produces byte-offset `TextRange` spans; build one `LineIndex` per file mapping byte offsets to 1-based `(line, col)` using `unicodeCodePoints` (matching SARIF `columnKind`).
2. **Attribute-path normalizer:** Must resolve `dotted`, `nested` (61.0% of Phase 5 matches), `mixed` (10.9%), quoted keys, `lib.mkForce` / `lib.mkDefault` / `lib.mkIf` / `lib.mkMerge`, `let` bindings, and inline `with` expressions (91.2% of Phase 5 repos use `let`/`with`, [Phase 5 SUMMARY](../research/05-corpus/SUMMARY.md)).
3. **Visitor interface:** Each source rule implements a pure, read-only, non-evaluating visitor receiving `(&FileCtx, &SyntaxNode, &AttrNormalizer)` and emitting `Vec<SourceViolation>` containing `{ rule_id, span, ast_scope_path, snippet_digest, ast_anchor_key, message, redacted, fix_edits[] }`. **Source visitors never execute Nix, touch the network, or read outside the repo root.** Besides their own file, they read only through `SourceCtx::peek` (implemented 2026-12-28): the in-repository file or directory that one of their relative path literals names. `peek` follows no symlinks, opens with `O_NOFOLLOW` and `O_NONBLOCK`, and reads at most 64 KiB of a file, or 4 KiB each of at most 64 files of a directory (two levels deep). `NXS-SEC-003` and `NXS-SEC-004` use it to recognize ciphertext (sops, age, PGP, git-crypt, ansible-vault) and public key material. A caller without a root (the LSP) gets `None`.
4. **Suppression attachment:** Parse comments from the lossless CST using the authoritative grammar in [finding-model.md](finding-model.md) §7.1 (`# nixsast-(ignore|expect|ignore-file): <ID> reason: <text>`).
   - Attach consecutive stacked comments above a binding and trailing same-line comments to that node's span.
   - Parse top-of-file `# nixsast-ignore-file:` before the first top-level Nix expression (after optional doc comments).
   - Emit `NXS-META-001` (unused/stale), `NXS-META-002` (malformed/unknown/wildcard), `NXS-META-003` (missing/short `reason:`).
5. **Secret-safe AST detection (`H1` hybrid strategy):** Combine (a) sink rules (`builtins.readFile ./path`, `"${./path}"`, bare `./path` in `*File`/`*Path`, inline `.text`/`Environment=`), (b) gitleaks-style high-precision token regexes, and (c) **AST-scoped** entropy (value-side only — excluding `description`, attr keys, whitespace, and cache public keys). Recognize `sops-nix` (`config.sops.*`) and `agenix` (`config.age.*`) runtime paths (`/run/secrets/...`) as safe idioms. **Never copy raw secret text into `SourceViolation` or `FixEdit`.**
6. **Autofix edits:** Compute `FixEdit` byte spans directly against the lossless CST, enforce `rustc`'s 4-level `Applicability` enum, apply edits bottom-up, and verify rescan-to-zero ([finding-model.md](finding-model.md) §8). *As built (2026-12-29):* visitors do not compute edits. A fix is declared as data (`nixsast_policy::autofix::FIXES`: rule, option and renamed aliases, `from` → `to` literals, tier), and the planner turns a finding's binding into one literal replacement, for eval and source findings alike ([proposals/autofix.md](proposals/autofix.md) §3.2, §6). `SourceViolation` has no `fix_edits` field (item 3 lists one; the implementation never had it).
7. **Companion-file scanners (opt-in `--scan-companions`):** Separate lightweight scanners for `.envrc` (`NXW-213`), `.github/workflows/*.yml` / `.gitlab-ci.yml` (`NXW-122`, `NXW-151`, `NXW-167`, `NXW-210`), and `Makefile`/`justfile`/`*.sh` — never invoking `rnix-parser` on non-Nix files.

---

## 3. External metadata manifest contract (`metadata.yaml` → `manifest.json`)

Every rule directory contains a `metadata.yaml` validated against **`#/$defs/RuleMetadata`** in [finding-model.md](finding-model.md) §10 (compiled into a single embedded `manifest.json` bundle at build time).

Key requirements:
- `schema_version: 1`, `id` (`RuleCode`), `slug` (`RuleSlug`), `weakness_ids[]` (`NXW-NNN`), `aliases[]`.
- `engine`: `rego_v1` (requires `rego_package`), `rnix_cst` (requires `rust_module`), `hybrid` (requires both), or `companion`.
- `description` ≤ `1,024` chars and `tags` ≤ `10` items (matches GitHub/GitLab SARIF caps).
- `cwe[]`: active MITRE CWE IDs only (deprecated CWEs rejected in CI).
- `sensitive: true` required on all secret rules (enforces structural projection & redaction invariant).
- `profiles`: per-context adjustments across `server`, `desktop`, `vm`, `container`, `installer`, `builder`.
- `remediation`: `summary`, `rationale`, `applicability`, optional `safe_alternative_option` / `example_snippet`, and optional `variants` (§3.1).
- `nixpkgs_version_range` (e.g., `">=25.05"`) + optional `surface_versions` (`home-manager`, `nix-darwin`).

### 3.1 Remediation variants (decision D2, 2026-12-29)

One remediation per rule gave nix-darwin hosts NixOS-only advice and gave every branch of a multi-branch rule the same text (M2 item 4 audit, rows 13 and 14). `remediation.variants` (schema `RuleRemediation` / `RemediationVariant`, `schema_version` stays 1) adds text for one surface, Home Manager host or deny branch. `Finding.remediation` keeps its shape: each finding carries one plain `Remediation`.

```yaml
remediation:
  summary: …                 # the default: platform-neutral, for findings whose surface is unknown
  rationale: …
  applicability: MaybeIncorrect
  example_snippet: |
    …
  variants:
  - when:
      surface: nix-darwin    # nixos | nix-darwin | home-manager
    summary: …               # required
    example_snippet: |       # optional, as rationale, steps, applicability, safe_alternative_option
      …
  - when:
      surface: nixos
      key: extra-config      # a deny entry's "remediation_key"
    summary: …
  - when:
      surface: home-manager
      host: standalone       # nixos | nix-darwin | standalone (with surface: home-manager only)
    summary: …
```

- **Selection** (`crates/nixsast-rules/src/remediation.rs`). A finding's context is the surface of its evaluated target (`nixosConfigurations` → `nixos`, `darwinConfigurations` → `nix-darwin`, `homeConfigurations` → `home-manager` with host `standalone`; a Home Manager rule's finding under `home-manager.users.<user>` of a host → `home-manager` with that host) and its violation's `remediation_key`. The finding gets the most specific variant whose every condition holds: a key beats a host, a host beats a surface alone. Fields the variant leaves out are the default's (`steps: []` clears them). No variant holds: the default.
- **Unknown context.** Source findings (and the source-literal fallback, whose target is a file) have no known surface and no branch key, so they get the default. That is why the default of a multi-surface rule stays platform-neutral ("On NixOS …; on nix-darwin …"). Inferring a file's surface from the configurations that import it is not done (open question for the maintainer).
- **Checks** (`scripts/build_manifest.py`). Variants need an eval leg (`rego_v1` or `hybrid`). No two variants have the same condition, so selection never depends on their order. A `surface` must be one the rule runs on (`nix-daemon` rules run on `nixos` and `nix-darwin` hosts). The branch keys of the variants are exactly the `remediation_key` string literals in `rule.rego`, both ways. The registry's `remediation_summary` mirrors the default.
- **Outputs.** JSON findings, the text formats, GitLab Code Quality, JUnit and the LSP show the finding's own remediation. SARIF `rules[].help` shows the remediations that the run's results of the rule carry (one for a single-platform run; each in turn for a mixed fleet), or the default when the rule has no result. `docs/rules/**` and `nixsast explain` show every variant. The JSON report's `rules` section is the rule metadata, variants included. Fleet grouping never merges findings whose remediation or compliance differ (finding-model §6.1).

Shipped variants (2026-12-29): `NXS-AUTH-001` (NixOS; NixOS `extra-config` branch; nix-darwin), `NXS-AUTH-002` (three branches), `NXS-DAEM-002` and `NXS-DAEM-003` (nix-darwin; NixOS for `DAEM-003`), `NXS-NET-004` (one branch per service), `NXS-NET-005` (`store-key`), `NXS-SEC-002` (`empty-hash`), `NXS-SEC-004` and `NXS-SEC-006` (nix-darwin: no systemd credentials), `NXS-SEC-011` (Home Manager on nix-darwin hosts: `osxkeychain`), `NXS-SSH-007` (standalone Home Manager: no system `programs.ssh.knownHosts`), `NXS-SUP-003` (`channel`, `nix-path`). The other rules that run on several surfaces (`NXS-DAEM-001`, `-004`–`-009`, `NXS-SUP-002`, and the Home Manager rules on hosts and standalone) were audited and need none: their options and defaults are the same on each surface at the pins (nixpkgs `a70507a5bf7d`, nix-darwin `3b80bdb`, Home Manager `9119e111003c`).

---

## 4. Decoupled `controls/*.yaml` (`Rule → Control → Framework`)

Compliance mappings live centrally in `controls/<framework>.yaml` so updating a benchmark version never edits 150+ rule files ([compliance-mapping.md](../research/02-taxonomy/compliance-mapping.md)):

| File / framework key | Scope & ID format | Licensing / clean-room rule |
|---|---|---|
| `controls/disa-nixos-stig-v1r3.yaml` (`stig`) | DISA Anduril NixOS STIG V1R3 (`V-268137`, optional `external_rule_id: ANIX-00-000890`; `84/84` config-checkable) | U.S. Gov work (domestically public domain `[R]`); cite source, no DoD/DISA seals, verify drifted option names against `nixos-26.11@a70507a5bf7d` |
| `controls/cis-dil-v2.0.0.yaml` (`cis`; canonical name — ADR-0005 and early research call it `controls/cis.yml`) | CIS DIL v2.0.0 (`5.2.10`) | **CC BY-NC-SA 4.0 / SecureSuite — ZERO VERBATIM CIS PROSE.** Bare control IDs + short original generic labels only! |
| `controls/nist-800-53-r5.yaml` (`nist_800_53`) | NIST SP 800-53 Rev. 5 (`AC-6`, `SR-3` — **not** withdrawn Rev. 4 `SA-12`) | Public domain / `CC0-1.0` |
| `controls/srg.yaml` (`srg`, optional) | DISA OS SRG (`SRG-OS-*`) | U.S. Gov work `[R]` |
| `controls/eu-{anssi,nis2,dora,cra}.yaml` *(post-MVP)* | ANSSI BP-028, NIS2, DORA, CRA articles | Verify reuse terms per [ADR-0005](../decisions/0005-license.md) |
| `controls/iso-27001.yaml` *(post-MVP)* | ISO/IEC 27001:2022 Annex A IDs only | Proprietary — **IDs only** |

Schema features: `levels[]` with `inherits_from` (e.g., `cat2` inherits `cat1`), `inherits_controls` for cross-framework reuse (e.g., `nist_800_53:AC-6`), and CI checks blocking verbatim CIS text and non-OSI/incompatible rule sources (`semgrep-rules`, `AGPL-3.0`, `GPL-3.0`, unlicensed repos).

**Implementation (M1.6, 2026-12-27).** [`controls/`](../../controls) holds `disa-nixos-stig-v1r3.yaml`, `nist-800-53-r5.yaml`, `cis-dil-v2.0.0.yaml` and `cwe.yaml` (CWE names and MITRE's deprecated-entry list, view CWE-604), validated by [`schemas/controls.v1.schema.json`](../../schemas/controls.v1.schema.json) and `scripts/build_manifest.py`:

- Each file's `rules` must equal the registry's `references.<framework>`, in both directions. Level and `inherits_controls` references must resolve, and `inherits_from` must be acyclic.
- CIS entries carry only a short original `label`, never a `title`. Labels starting with "Ensure", ending with a period, or longer than 8 words are rejected.
- A rule or registry entry that references a deprecated CWE fails the build.
- STIG levels are `cat1`–`cat3`, from the DISA severities. NIST levels are the lowest SP 800-53B baseline that includes the control, taken from the NIST OSCAL baseline profiles (`usnistgov/oscal-content@5006f18c8047`); `CM-14` and `SR-4` are in none. CIS levels are not recorded, because they need the licensed benchmark.
- The manifest carries each finding's `compliance[]` (with `level`) and a `taxonomies` section that SARIF emits as `runs[].taxonomies[]`. CIS taxa are IDs only.
- *(2026-12-29, decision D4)* A file may list `platforms` (`nixos`, `nix-darwin`, `home-manager`): its controls are cited only on findings of those surfaces. `disa-nixos-stig-v1r3.yaml` lists `nixos`, so findings on nix-darwin hosts and Home Manager configurations drop their STIG IDs and keep NIST SP 800-53 and CWE. Findings whose surface is unknown (source findings) keep every reference. The filter uses the context of §3.1 and applies to the finding's `compliance[]`, so every format follows it: SARIF `results[].taxa` cite the result's own references, and a rule descriptor with results relates only to the references its results carry (a rule without results to its whole mapping). CIS DIL is a Linux benchmark too, but its mapped rules run on NixOS only, so it lists no `platforms` yet (open question).

---

## 5. Per-rule test-fixture layout & Track 5.4 accuracy gates

```text
rules/
  <domain>/                           # e.g., ssh, secrets, nix-daemon, network, supply-chain
    <slug>/                           # e.g., permit-root-login (matches NXS-SSH-001)
      metadata.yaml                   # Validated against #/$defs/RuleMetadata
      rule.rego                       # Present for rego_v1 / hybrid rules
      rule_test.rego                  # Layer 1: native Rego v1 unit tests (opa test + regorus)
      tests/
        positive/
          01_explicit_yes.nix
          02_mkforce_override.nix
          positive_expected_result.json
        negative/
          01_prohibit_password.nix
          02_service_disabled.nix
          03_installer_profile.nix
          04_inline_ignore.nix
        fixed/
          01_explicit_yes.fixed.nix   # Byte-for-byte golden autofix output + rescan-to-zero
        eval/                         # Layer 3 (rego_v1 / hybrid rules; as built, see §5.2)
          positive.nix                # One NixOS module per case
          default.nix
          expected.yaml               # This rule's findings per case; per-case expiring xfail
```

Pure `rnix_cst` rules omit `rule.rego` and `rule_test.rego` and run the **exact same `tests/{positive,negative,fixed}/` tree** through `cargo test`.

`positive_expected_result.json` lists `{ "file", "line" }` per finding, optionally with `"severity"` (the rule's default, or the finding's override) and the full `"message"`; the harness (`crates/nixsast-rules/tests/fixtures.rs`) checks both when present, and `NIXSAST_UPDATE_GOLDEN=1` rewrites the files from the rules' output for review (M2 item 4, 2026-12-29).

**`tests/fixed/` as built (M3.2, 2026-12-29; [proposals/autofix.md](proposals/autofix.md) §7):**

- **Layout.** Each case is a pair, the input `<case>.nix` and the expected output `<case>.fixed.nix`, for every rule with a declared fix (eval rules included).
- **Harness.** `crates/nixsast-policy/tests/autofix_golden.rs` makes one candidate per binding of the fix's option in the input, fixes it, and compares the result with `<case>.fixed.nix` **byte for byte**. Planning again on the output must find nothing (rescan to zero, idempotence).
- **Unchanged cases.** A case whose output equals its input documents a refusal, such as a computed value.
- **Pairing.** A `fixed/` directory of a rule without a declared fix, or a `.fixed.nix` without its input, fails the suite.
- **Coverage.** Rules whose registry `applicability` is `MaybeIncorrect` but that declare no fix need no `fixed/` cases (this narrows CI gate 2 of evaluation-methodology §6 until more fixes exist).
### 5.2 Layer 3 as built (2026-12-27)

`rules/flake.nix` is one fixture flake for every rule, pinned to `nixos-26.11@a70507a5bf7d`. Each `rules/<ns>/<rule>/tests/eval/<case>.nix` becomes `nixosConfigurations."<ns>--<rule>--<case>"`, a NixOS host that is that module plus `nixpkgs.hostPlatform` and `system.stateVersion`. `crates/nixsast-cli/tests/eval_rules.rs` runs **one** sandboxed `nixsast scan rules`, which pre-fetches nixpkgs once and evaluates the hosts in parallel (`--eval-jobs`). CI runs it as a release build, because the 500 ms per-rule budget (§1.3) is calibrated for what ships. It then compares each rule's findings on its own hosts with `expected.yaml`. Findings of other rules on the same host are ignored.

```yaml
# rules/ssh/permit-root-login/tests/eval/expected.yaml
positive:
  - option_path: services.openssh.settings.PermitRootLogin   # required
    severity: critical          # effective severity (server profile)
    origin: user_config         # user_config | nixpkgs_default | third_party_module
    line: 4                     # user_config only: line in the case file
    # anchor_line: 3            # nixpkgs_default: user_anchor line in the case file (RT-07)
    # message_contains: "..."   # optional substring
    # remediation_contains: "..." # optional substring of remediation.summary (the selected variant, §3.1)
negative: []
known-gap:                      # expiring xfail: must currently FAIL to match
  xfail: { reason: "provenance of nix.extraOptions", until: "2027-03-31" }
  findings: [ ... ]             # the correct expectation
```

The match is an exact multiset: every entry consumes one finding, and leftovers on either side fail. The harness also fails in these cases:
- a case file has no entry, or an entry has no case file;
- an eval-capable rule (`rego_v1` / `hybrid`) has no `tests/eval/` (exemptions must expire);
- an xfail has expired or passes unexpectedly;
- a case's plaintext password appears in the JSON or SARIF report or on stderr;
- the report fails the finding-model schema.

**Home Manager rules (2026-12-29).** `rules/flake.nix` pins Home Manager (`release-26.11@9119e111003c`, the revision of `experiments/fixtures`; its nixpkgs follows the flake's). A rule whose metadata `surfaces` lists `home-manager` has Home Manager modules as cases. Each case becomes user `alice` of `nixosConfigurations."<ns>--<rule>--<case>"` (with HM's NixOS module) and a standalone `homeConfigurations."<ns>--<rule>--<case>"`. The harness checks `expected.yaml` against both, with the nested option paths prefixed `home-manager.users.alice.`; the same lines apply. The standalone layout has the `desktop` profile and the host the `server` profile, so a rule whose severities differ between those profiles needs equal ones or separate cases. Words containing `canary` in any case file are canaries too, and no report may contain them.

This deviates from the §5 sketch in three ways. There is no per-rule `flake.nix`: one shared flake means one pre-fetch and one scan, so about 90 hosts finish in minutes. Expectations are a case map instead of `pass`/`fail` lists. Known gaps are a per-case `xfail` instead of a separate `xfail.yaml`. **Not yet covered:** primary-fingerprint stability when an option moves between files, and the nightly `nixos-unstable` run.

### 5.1 Three execution layers & 7 blocking CI gates

- **Layer 1 (sub-second, every PR):** `opa check --strict` + `opa fmt --list` + `regal lint` + **dual `opa test` & Rust `regorus v0.15.0` parity**.
- **Layer 2 (`<2 s`, every PR):** `cargo test` over `rnix-parser` CST fixtures, exact `line:col`, `NXS-META-001`–`004`, redaction invariant, `.fixed.nix` byte-for-byte match **and** rescan-to-zero.
- **Layer 3 (as built: one sandboxed scan of `rules/flake.nix`, §5.2; PRs touching rules/eval/provenance + nightly `nixos-unstable`):** pinned `nix eval --json` inside Track 3.4's `bwrap` sandbox (IFD off, `accept-flake-config false`, `allow-unsafe-native-code-during-evaluation false`), verifying `origin`, `valueMeta`, and `primary` fingerprint stability when moving an option between files.
- **7 CI gates (full spec: [evaluation-methodology.md](../research/05-corpus/evaluation-methodology.md) §6):** (1) metadata/control schema + zero-CIS + active-CWE lint; (2) fixture completeness & no-dropped-assertions diff guard; (3) `regorus` feature exclusion (`cargo tree`) + Rego lint + dual parity; (4) CST/autofix/meta/`xfail.yaml` suite; (5) Layer 3 eval & provenance suite; (6) locked `benchmarks/baseline-metrics.json` regression delta (`P` drop `≤0.02`, `R` drop `≤0.03`, `FPR` rise `≤0.01`, `J` drop `≤0.03`); (7) unpruned baseline, expired waiver (`NXS-META-004`), and weekly `nixos-unstable` option-rename canary.

### 5.2 Accuracy tier gates & blind-oracle protocol

Measured strictly on the **held-out `40%` (`100`-repo) split** of `corpus-manifest.csv` (`60%` / `150` repos for dev/tuning; `30` `nixos/tests/` entries isolated for test-context checks; maintainer private repo isolated strictly for local dogfooding/smoke regression):

| Tier / subset | Precision (`P`) | Recall (`R`) | F1 | Max FPR | Youden's `J` |
|---|---:|---:|---:|---:|---:|
| **`default`** | **`≥ 0.90`** | **`≥ 0.85`** | **`≥ 0.87`** | **`≤ 0.05`**† | **`≥ 0.80`** |
| **`strict`** | `≥ 0.80` | `≥ 0.80` | `≥ 0.80` | `≤ 0.12` | `≥ 0.68` |
| **`compliance`** | **`≥ 0.95`** | `≥ 0.90` | `≥ 0.92` | `≤ 0.03` | `≥ 0.87` |
| **`secrets`** (`category: secrets` subset, `NXS-SEC-*`; not an activation tier) | **`≥ 0.85`** *(eval `*File`: `≥ 0.95`)* | `≥ 0.75` | `≥ 0.80` | `≤ 0.05`† | `≥ 0.70` |
| **`experimental`** | `≥ 0.85` | `≥ 0.70` | `≥ 0.77` | `≤ 0.08` | `≥ 0.62` |

*†When base rate `< 10%`, `P ≥ 0.90` strictly overrides `FPR ≤ 0.05`. Phase 5.2/5.3 raw hit counts are upper-bound alert volumes, never validated accuracy.*

- **Blind 3-rater protocol:** Raw `.nix` + raw eval values only (no NixSAST labels, redacted secret markers only); 3-way label taxonomy (`true_positive`, `false_positive`, `intentional_context_exception` + `indeterminate`); require **Cohen's/Fleiss's `κ ≥ 0.80`** on pre-located triage and report GLITCH-style **`3/3` / `2/3` / `no agreement`** on whole-file recall audits.

---

## 6. `nixpkgs` version-range compatibility & `mkRenamedOptionModule` upkeep

Phase 3.5 measured **`780 (+30 With)` renames / `797` removals** in NixOS (`165 / 136` security-keyword matches), `25 (+2) / 112` in Home Manager, and `15 / 41` in `nix-darwin` ([secrets-and-option-mining.md](../research/03-feasibility/secrets-and-option-mining.md)):

1. **Automated release diffing:** On each `nixos-YY.MM` branch cut (and weekly `nixos-unstable` canary), run the eval-only option walker and diff `mkRenamedOptionModule` / `mkRemovedOptionModule` trees against the previous snapshot (`registries/option-renames.json`).
2. **Version gating:** Rules declare `nixpkgs_version_range` (e.g., `">=25.05"`) and `surface_versions` (`home-manager`, `nix-darwin`). When an option is renamed, prefer supporting canonical + prior option name inside the extractor alias map rather than forking duplicate rules. **Semantics (implemented, 2026-12-28; lead decision, reversible):** a lower bound records the release a rule was *verified* for, not where it stops applying — a host on an older release still runs the rule, with confidence lowered one level and one note per target (an option path the older release lacks reads as missing, so the rule cannot misfire on it). Only a failing upper bound or exact version (`<27.05`, `==26.11`: an option removed or changed) drops the rule. Calibration showed why: skipping every `>=26.11` rule on 24.11–26.05 hosts caused all 67 held-out false negatives.
3. **Deprecation & LSP signaling:** Replaced rules keep old `id`/`slug` in `aliases[]`, set `lifecycle: deprecated` + `superseded_by`, and emit `DiagnosticTag.Deprecated` in `nixsast lsp`.
4. **Tier-1 / Tier-2 mined registries:** Regenerate versioned JSON option lists (`82`/`88` Tier-1 options, `305` `types.path` secret `*File`/`*Path` options, `193` wildcard listen/bind defaults) per `nixpkgs` release to feed the 2 parameterized generic rules without hand-maintaining ~500 rule files.
5. **Platform-divergent defaults:** Encode surface-specific defaults explicitly (e.g., `nix.settings.sandbox` defaults `true` on NixOS vs. `false` on `nix-darwin-26.11@3b80bdb26e9d`).

---

## 7. Complete illustrative examples

> **Validation note (`2026-12-27`, updated in M1):** `opa` 1.21.2 and `regal` 0.43.0 are in the devShell and CI (`checks.<system>.rego`); every shipped rule passes `opa check --strict --capabilities nix/opa-capabilities.regorus-0.15.0.json`, `opa fmt`, `opa test`, `regal lint`, and the `regorus` parity test. The example below predates them and is illustrative; the rules under `rules/` are authoritative. All YAML and JSON blocks below were validated locally via `yq '.'` and `python3 json.load`.

### 7.1 `Rego v1` eval rule (`rules/ssh/permit-root-login/`)

**`metadata.yaml`:**

```yaml
schema_version: 1
id: NXS-SSH-001
slug: ssh/permit-root-login
aliases:
  - openssh-permit-root-login
weakness_ids:
  - NXW-001
title: SSH permits root login
description: >-
  Allowing direct root SSH login removes per-user accountability and exposes
  root to remote attack. NixOS defaults PermitRootLogin to "prohibit-password".
lifecycle: active
tier: default
engine: rego_v1
rego_package: nixsast.rules.ssh.permit_root_login
surfaces:
  - nixos
category: authentication
subcategory:
  - vuln
  - secure-default
tags:
  - security
  - nixos
  - authentication
  - ssh
  - CWE-250
  - CWE-1188
nix_unique: false
detection: eval
options:
  - services.openssh.settings.PermitRootLogin
sensitive: false
default_severity: high
likelihood: medium
impact: high
risk_score: 8.0
confidence: high
cwe:
  - CWE-1188
  - CWE-250
external_firewall_sensitive: false
profiles:
  server:
    severity: critical
    applicable: true
    reason: Direct root SSH login on network-exposed servers maximizes takeover impact.
  desktop:
    severity: high
    applicable: true
  vm:
    severity: medium
    applicable: true
  container:
    severity: medium
    applicable: true
  installer:
    applicable: false
    reason: profiles/installation-device.nix intentionally sets PermitRootLogin = "yes".
  builder:
    severity: high
    applicable: true
remediation:
  summary: Set services.openssh.settings.PermitRootLogin = "no";
  rationale: Use a named sudo/doas user with key authentication for accountability.
  steps:
    - Confirm a named admin account has working SSH key login and sudo/doas access.
    - Set services.openssh.settings.PermitRootLogin = "no"; in your NixOS config.
  example_snippet: |
    services.openssh.settings.PermitRootLogin = "no";
  applicability: MaybeIncorrect
nixpkgs_version_range: ">=23.11"
```

**`rule.rego`:**

```rego
package nixsast.rules.ssh.permit_root_login

import rego.v1

deny contains violation if {
	input.services.openssh.enable == true
	val := input.services.openssh.settings.PermitRootLogin
	val in {"yes", "prohibit-password"}
	sev := _severity_for(val)
	violation := {
		"rule_id": "NXS-SSH-001",
		"option_path": "services.openssh.settings.PermitRootLogin",
		"message": sprintf("OpenSSH PermitRootLogin is set to %q while services.openssh.enable is true", [val]),
		"redacted": false,
		"actual_value": val,
		"expected_condition": "\"no\"",
		"severity_override": sev,
	}
}

_severity_for("yes") := "critical"

_severity_for("prohibit-password") := "medium"
```

*Note:* The production runner passes `input.config` as `input` (or accesses `input.config.services.openssh...` when handing the full envelope from §1.1 to rules); pick one binding convention at engine init (binding `input.config` directly keeps rules concise while metadata/provenance stays in Rust). Both `val in {"yes", "prohibit-password"}` and `input.services.openssh.enable == true` avoid `not x =` / `not x ==` and run cleanly in `opa v1.23+` and `regorus v0.15.0`.

**`rule_test.rego` (Layer 1 unit test):**

```rego
package nixsast.rules.ssh.permit_root_login_test

import rego.v1

import data.nixsast.rules.ssh.permit_root_login

test_flags_yes_when_enabled if {
	res := permit_root_login.deny with input as {
		"services": {"openssh": {"enable": true, "settings": {"PermitRootLogin": "yes"}}},
	}
	count(res) == 1
	some v in res
	v.severity_override == "critical"
}

test_ignores_when_disabled if {
	res := permit_root_login.deny with input as {
		"services": {"openssh": {"enable": false, "settings": {"PermitRootLogin": "yes"}}},
	}
	count(res) == 0
}

test_ignores_no if {
	res := permit_root_login.deny with input as {
		"services": {"openssh": {"enable": true, "settings": {"PermitRootLogin": "no"}}},
	}
	count(res) == 0
}
```

**Decoupled `controls/disa-nixos-stig-v1r3.yaml` fragment:**

```yaml
framework: stig
id: disa-nixos-stig-v1r3
version: "V1R3"
source: "https://www.cyber.mil/stigs/"
levels:
  - id: cat1
    title: "CAT I (High)"
  - id: cat2
    title: "CAT II (Medium)"
    inherits_from: [cat1]
controls:
  - id: V-268137
    external_rule_id: ANIX-00-000890
    level: cat2
    status: automated
    rules:
      - NXS-SSH-001
    notes: "V1R3 text cites renamed services.openssh.permitRootLogin; canonical 26.11 option is services.openssh.settings.PermitRootLogin."
```

**`tests/positive/positive_expected_result.json` & `tests/eval/expected.yaml`:**

```json
[
  {
    "rule_id": "NXS-SSH-001",
    "rule_slug": "ssh/permit-root-login",
    "file": "01_explicit_yes.nix",
    "line": 4,
    "col": 3,
    "origin": "user_config",
    "option_path": "services.openssh.settings.PermitRootLogin",
    "expected_severity": "critical",
    "confidence": "high",
    "profile": "server",
    "expected_value": "\"no\"",
    "actual_value": "\"yes\"",
    "fingerprint_stable_across_move": true
  }
]
```

```yaml
nixpkgs_ref: "nixos-26.11@a70507a5bf7d"
profile: server
pass:
  - target: "nixosConfigurations.hardened"
    rule_id: "NXS-SSH-001"
fail:
  - target: "nixosConfigurations.mkforce-bad"
    rule_id: "NXS-SSH-001"
    origin: "user_config"
    option_path: "services.openssh.settings.PermitRootLogin"
    expected_severity: "critical"
```

### 7.2 Rust CST source-rule specification (`rules/secrets/readfile-or-path-literal/`)

**`metadata.yaml`:**

```yaml
schema_version: 1
id: NXS-SEC-003
slug: secrets/readfile-or-path-literal
weakness_ids:
  - NXW-112
title: Secret file copied into Nix store via builtins.readFile or path literal
description: >-
  Evaluating builtins.readFile on a secret or passing a bare path literal
  (./secret) to a types.path secret option copies plaintext into the
  world-readable /nix/store.
lifecycle: active
tier: default
engine: rnix_cst
rust_module: rules::secrets::readfile_or_path_literal
surfaces:
  - nixos
  - home-manager
  - nix-darwin
  - flake
category: secrets
subcategory:
  - vuln
tags:
  - security
  - secrets
  - nix-unique
  - world-readable
  - CWE-200
  - CWE-276
  - CWE-522
nix_unique: true
detection: source
sensitive: true
default_severity: critical
likelihood: high
impact: high
risk_score: 9.5
confidence: high
cwe:
  - CWE-200
  - CWE-276
  - CWE-522
external_firewall_sensitive: false
profiles:
  server:
    severity: critical
    applicable: true
  desktop:
    severity: critical
    applicable: true
  vm:
    severity: high
    applicable: true
  container:
    severity: critical
    applicable: true
  installer:
    severity: info
    applicable: true
    reason: Ephemeral live media only; avoid embedding persistent secrets.
  builder:
    severity: critical
    applicable: true
remediation:
  summary: Replace bare path literal / readFile with a quoted runtime path managed by sops-nix or agenix.
  rationale: Files copied into /nix/store are world-readable by any local user and persisted in backups/caches.
  safe_alternative_option: "Pass a quoted string path (e.g. \"/run/secrets/foo\") or systemd LoadCredential."
  example_snippet: |
    services.keepalived.secretFile = "/run/secrets/keepalived.env";
  applicability: HasPlaceholders
```

**Visitor contract specification (design pseudocode — not product code):**

- **Matched CST shapes (`rnix_parser::SyntaxKind`):**
  1. `NODE_APPLY` where callee `NODE_SELECT` resolves to `builtins.readFile` and argument is `NODE_PATH` matching secret-filename heuristics (excluding `*.pub`, `*.crt`, `ca.pem`, and `config.env`-style benign names flagged in Phase 5).
  2. `NODE_ATTRPATH_VALUE` where normalized option path matches the mined `types.path` secret `*File`/`*Path` registry (305 options, Track 3.5) and RHS is `NODE_PATH` (or `NODE_STRING` containing `${./...}` interpolation) rather than a quoted runtime string (`"/run/secrets/..."`).
- **Suppression check:** query attached `# nixsast-ignore:` / `# nixsast-expect:` / `# nixsast-ignore-file:` comments on the enclosing `NODE_ATTRPATH_VALUE` or `NODE_APPLY` node via `LineIndex`.
- **Emission invariant:** construct `SourceViolation` with `redacted: true`, `actual_value` **omitted**, `secret_kind: "store_path_literal"` (or `"readfile_secret"`), `ast_scope_path` (normalized enclosing attrpath), and `snippet_digest` hashing the **kind + normalized sink pattern** (never secret file contents).

## Related documents

- [Finding model specification](finding-model.md)
- [ADR-0003: Rule engine and rule language](../decisions/0003-rule-engine.md)
- [ADR-0004: Implementation stack and distribution](../decisions/0004-implementation-stack.md)
- [ADR-0007: Output formats and integrations](../decisions/0007-output-formats-and-integrations.md)
- [Track 3.2 Evaluation](../research/03-feasibility/evaluation.md) · [Track 3.3 Provenance](../research/03-feasibility/provenance.md) · [Track 3.5 Option Mining](../research/03-feasibility/secrets-and-option-mining.md) · [Track 3.6 Rule Engine](../research/03-feasibility/rule-engine.md)
- [Track 5.4 Evaluation Methodology](../research/05-corpus/evaluation-methodology.md) · [Phase 5 SUMMARY](../research/05-corpus/SUMMARY.md)
