---
id: ADR-0006
title: Hybrid analysis architecture and safe-evaluation trust model
status: accepted
date: 2026-12-27
deciders: maintainer
---

# ADR-0006: Hybrid analysis architecture and safe-evaluation trust model

## Context

[ADR-0001](0001-project-direction.md) commits NixSAST to hybrid analysis (evaluated configurations plus source/AST inspection) with CLI/SARIF, CI/pre-commit, LSP, and compliance outputs. Phases 2–5 established five hard empirical constraints on the `nixos-26.11@a70507a5bf7d` baseline:

1. **Neither eval-only nor source-only covers Nix configurations (`H2`, `H3` supported):** In [weakness-catalog.yaml](../research/02-taxonomy/weakness-catalog.yaml) (`217` entries), `168` (`77.4%`) require `eval`, `32` (`14.7%`) are `hybrid`, and `17` (`7.8%`) are `source`-only. In the Phase 5.3 pilot ([eval-pilot.md](../research/05-corpus/eval-pilot.md)), **`9/11` (`81.8%`)** triggered findings across `7` evaluated repos were `eval-only` (upstream defaults invisible in source), yet **`65%` (`13/20`)** of real repos could not evaluate under strict `60 s` sandboxing (`6` gated, `7` failed). Meanwhile, `definitionsWithLocations` lacks line/column and `builtins.unsafeGetAttrPos` returns `null` for `8/8` merged `config` attributes ([provenance.md](../research/03-feasibility/provenance.md)).
2. **Nix flags alone are NOT a security boundary (`H7` supported with OS-isolation caveat):** `CVE-2026-110449` / `GHSA-25vp-6h23-hj3g` triggers memory corruption in plain `nix eval` (`builtins.genList`), and upstream Nix advises not to rely solely on evaluator correctness for untrusted input ([safe-evaluation.md](../research/03-feasibility/safe-evaluation.md)). Unprivileged `bubblewrap` (`bwrap --unshare-all`) minimal-store isolation blocked all 12 probes and evaluated `nixosConfigurations.weak` cleanly (`16.50 s`, `186,400 KB` RSS), while requiring `--override-input path:/nix/store/...` under `restrict-eval = true` + `allowed-uris ""`.
3. **Secrets leak through stdout, `d.value`, stderr, caches, and `/nix/store`:** Phase 2/3 showed `305` secret `*File`/`*Path` options accept `types.path` ([secrets-and-option-mining.md](../research/03-feasibility/secrets-and-option-mining.md)), `definitionsWithLocations[].value` carries raw values ([evaluation.md](../research/03-feasibility/evaluation.md)), and Phase 5.3 Pass 1 leaked a username/hostname inside a raw Nix missing-attribute stderr message ([eval-pilot.md](../research/05-corpus/eval-pilot.md)).
4. **`builtins.tryEval` is NOT a universal safety net:** In Nix `2.34.9` (`src/libexpr/primops.cc:1204-1249`), `tryEval` catches only `AssertionError` (`throw`/`assert`) at WHNF; full `options` walks crash on uncatchable `TypeError` in `hardware.nvidia.open` (`nvidia.nix:443`), and pre-26.11 Home Manager `mkRenamedOptionModule` triggers uncatchable `abort`s ([evaluation.md](../research/03-feasibility/evaluation.md), [eval-pilot.md](../research/05-corpus/eval-pilot.md)).
5. **Upstream defaults and inline flake inputs break naive single-location reporting:** `boot.loader.systemd-boot.editor = true` (`highestPrio = 1500`) has no user line, and inline third-party flake modules are misattributed to `nixpkgs/flake.nix` (`nixpkgs/flake.nix:74` + `nixos/lib/eval-config.nix:26`) ([provenance.md](../research/03-feasibility/provenance.md)).

Full component design and diagrams live in [architecture.md](../design/architecture.md).

## Decision

1. **Hybrid analysis pipeline (`rnix` CST + `valueMeta` eval):**
   - Parse all `.nix` files with a single lossless, error-tolerant CST parser (**`rnix-parser v0.15.1`**, `rowan 0.17`, native `|>`/`<|` support) to power source/AST rules, AST-scoped `H1` secret detection, inline suppressions, CST-safe autofixes, and `file:line:col` provenance correlation.
   - Evaluate configurations via **batched, targeted `nix eval --json` subprocess calls** (never per-option calls, never `system.build.toplevel.drvPath`, never full `options` tree walks). Read effective values strictly from `config`, and extract per-sub-option metadata via **`valueMeta.configuration.options`** and **`valueMeta.attrs.<k>.configuration.options`** (stopping at the nearest ancestor with `definitionsWithLocations` for scalar `attrsOf` leaves).
   - Resolve inline third-party flake modules misattributed to `nixpkgs/flake.nix` / consumer `flake.nix` via read-only AST fallback into `<input>.nixosModules.<attr>`, attaching `consumer_anchor`.
2. **Three-tier evaluation trust model:**
   - **`sandboxed-eval` (default on Linux when `bwrap` + unprivileged userns exist):** Run a zero-eval static pre-fetch gate (reject missing locks, non-flakes, `http://`, `ssh://`/`git+ssh://`, escaping `path:`/`file:///`, unhashed fetchers), pre-fetch locked inputs (`nix flake archive --no-write-lock-file`, `NAR` hash check, `2 GiB` / `120–240 s` budget), then invoke `nix eval` inside unprivileged **`bwrap --unshare-all`** minimal-store isolation (no daemon socket, no `/nix/var/nix/db`, no `/etc`, no `/home`, no net) with `--override-input path:/nix/store/...`, all mandatory safe-eval flags (`pure-eval`, `restrict-eval`, `allowed-uris ""`, `allow-import-from-derivation false`, `accept-flake-config false`, `allow-unsafe-native-code-during-evaluation false`, `builders ""`, `substituters ""`, `max-call-depth 2000`, `eval-cache false`), `--store local?root=/tmp/eval-store`, and `timeout`/`prlimit`/cgroup v2 caps (`60 s`, `4 GiB`, `TasksMax=64`).
   - **`source-only` (automatic fallback):** Used on macOS, userns-restricted CI, static-gate rejections, missing `bwrap`, or any eval crash/timeout/OOM. **NixSAST must NEVER auto-retry unsandboxed.** Always emit an explicit `eval_status` diagnostic (`skipped | failed | timeout | oom`) so skipped eval rules never appear as a clean scan.
   - **`trusted-eval` (explicit `--mode trusted-eval` opt-in only):** Runs host `nix eval` for trusted local private/SSH configs while still defaulting `allow-import-from-derivation = false`, `accept-flake-config = false`, and `allow-unsafe-native-code-during-evaluation = false`.
3. **In-Nix secret redaction & stderr sanitization:**
   - Always drop `definitionsWithLocations[].value` inside Nix and project secret-flagged options to structural metadata only (`redacted: true`, `isSet`, `valueType`, `isEmpty`, `isInStore`, `startsWithRunSecrets`, `hasInlineSecretKey`, `length`). Never serialize plaintext secrets to stdout, caches, `/nix/store` Pattern B snapshots, baselines, JSON, or SARIF.
   - Classify and sanitize Nix stderr error messages before exporting structured diagnostics so hostnames, usernames, and private paths never leak into shared artifacts.
4. **Uncatchable `TypeError` / `abort` handling:**
   - Do not assume `builtins.tryEval` isolates arbitrary option failures. Combine targeted path selection and version-aware guards (e.g., checking `programs.ssh.enable == true` before reading `programs.ssh.settings."*"`) with **bounded subprocess batch bisection** (`O(log N)` retries) when a batch hits `TypeError`/`abort`. Report unrecoverable options explicitly as partial eval errors (`exit 3` under default `--eval-errors=fail`; SARIF `invocations[0].executionSuccessful: false` under `--eval-errors=warn`).
5. **Dual-location reporting for upstream defaults (`nixpkgs_default`):**
   - For findings originating from upstream defaults (`highestPrio >= 1000`, no user line), record **both** upstream `declarationPositions[0]` (`declared_at`) and a host-module `user_anchor` (plus explicit override snippet). In `strict` SARIF allow `logicalLocations`-only; in `github`-compatible SARIF emit a single primary fallback `physicalLocation` (entry file line 1) with `relatedLocations[]` pointing upstream.

## Consequences

**Easier:**
- Captures both invisible upstream defaults (`H2`: `81.8%` of pilot findings) and source-only weaknesses (`readFile`, path literals, unhashed fetchers, inline suppressions) with exact `file:line:col` provenance.
- Limits blast radius of `CVE-2026-110449`-class evaluator memory bugs, malicious PRs, and `nixConfig` tampering in CI and LSP workspaces.
- Eliminates plaintext secret leakage across stdout, SARIF uploads, baselines, caches, and `nix flake check` Pattern B snapshots.
- Degrades gracefully on incomplete configs, `TypeError`/`abort` nixpkgs bugs, macOS hosts, and lockless/SSH repos without hiding skipped checks.

**Harder / follow-up work:**
- Minimal-store re-hashing currently adds `~13.8 s` on small flakes and broke `4/4` flakes with `≥17` overrides under the `60 s` `bwrap` cap; M2 must implement a **read-only pre-hashed input DB / copy-on-write seeded store layer** preserving Track 3.4 isolation.
- Maintainers must track minimum safe Nix/Lix versions (`Nix >= 2.34.9`/`2.35.3`, `Lix >= 2.95.4`), guard version-specific renamed options, and handle fragment quoting for `@`/`.` keys.
- Bisecting failing batches adds bounded retry latency on broken configs; surface clearly via `eval_status` and `--eval-errors`.

## Alternatives considered

- **Source-only analysis:** Fast and safe, but misses `77.4%` (`168/217`) of catalog entries and `81.8%` of Phase 5.3 pilot findings driven by upstream defaults, merges, and `mkIf`.
- **Eval-only analysis:** Sees effective values, but loses `file:line:col` spans, inline suppressions, and source-only supply-chain/store-secret checks — and fails on `65%` of real repos that cannot evaluate in a strict sandbox.
- **Nix safe-eval flags without OS sandboxing (`bwrap`):** Rejected because `CVE-2026-110449` fires in core pure `builtins.genList` during plain `nix eval`; upstream Nix explicitly warns against relying on evaluator correctness alone.
- **Auto-retrying unsandboxed on `bwrap` failure/timeout:** Rejected because it silently collapses the trust boundary when an attacker forces a timeout, OOM, or sandbox error.
- **Forcing `system.build.toplevel.drvPath` or walking full `options`:** Rejected — `4.7×` slower / `3.1×` RAM (`12.52 s` / `622.6 MiB`), fails assertions on partial configs, and crashes on uncatchable `TypeError` (`hardware.nvidia.open`).
- **Using `builtins.unsafeGetAttrPos` instead of AST correlation:** Rejected — returned `null` for `8/8` merged `config` attrs and `lib/modules.nix:1254:9` for `options.*.value`.
- **Single-location upstream defaults:** Rejected — leaves GitHub Code Scanning unable to display findings or points users at uneditable `/nix/store/...` paths.

## Related

- [ADR-0001: Project direction](0001-project-direction.md)
- [ADR-0003: Rule engine and rule language](0003-rule-engine.md)
- [ADR-0004: Implementation stack and distribution](0004-implementation-stack.md)
- [System architecture](../design/architecture.md)
- [Track 3.1: Parsing](../research/03-feasibility/parsing.md)
- [Track 3.2: Evaluation & option extraction](../research/03-feasibility/evaluation.md)
- [Track 3.3: Provenance](../research/03-feasibility/provenance.md)
- [Track 3.4: Safe evaluation](../research/03-feasibility/safe-evaluation.md)
- [Track 3.5: Secrets & option mining](../research/03-feasibility/secrets-and-option-mining.md)
- [Track 4.1: Finding model](../research/04-product/finding-model.md)
- [Track 4.2: Output formats](../research/04-product/output-formats.md)
- [Track 4.3: CI/CD & pre-commit](../research/04-product/ci-integration.md)
- [Track 4.4: Editor / LSP integration](../research/04-product/editor-integration.md)
- [Track 5.3: Eval-level pilot](../research/05-corpus/eval-pilot.md)
