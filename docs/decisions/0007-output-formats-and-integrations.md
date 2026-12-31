---
id: ADR-0007
title: Output formats and integrations
status: accepted
date: 2026-12-27
deciders: maintainer
---

# ADR-0007: Output formats and integrations

## Context

[ADR-0001](0001-project-direction.md) targets CLI + SARIF, CI/CD and pre-commit, editor/LSP diagnostics, and compliance mapping. Phase 4 ([output-formats.md](../research/04-product/output-formats.md), [ci-integration.md](../research/04-product/ci-integration.md), [editor-integration.md](../research/04-product/editor-integration.md), [Phase 4 SUMMARY](../research/04-product/SUMMARY.md)) identified several critical ecosystem constraints:

- **GitHub Code Scanning & fork-PR security:** SARIF uploads cap at `10 MB` gzip, `20` runs, `25,000` results (top `5,000` shown), `10` effective tags, and conflict internally on `locations[]` limits (`1,000`/`100` vs. max `10`, index `0` only). Checking out untrusted fork PR code under `pull_request_target` leaks secrets and write tokens.
- **GitLab CI tier & exit-code trap:** `artifacts:reports:codequality` works on **Free**, while native `artifacts:reports:sarif` (GA in GitLab `19.2`, `10 MB` / `5,000` results) requires **Ultimate**. Crucially, GitLab **silently drops security report findings on non-zero exit codes** even with `allow_failure: true` or `exit_codes`.
- **Nix sandbox & CI shift:** `pkgs.runCommand` cannot invoke `nix eval` inside the build sandbox. `nix-community/buildbot-nix` is **archived**, replaced by `Mic92/nixbot`. `pre-commit` `4.4.0` renamed `language: system` to `language: unsupported`.
- **Editor landscape:** Neither `nix-community/nixd` nor `oxalica/nil` supports third-party diagnostic plugins `[V]`, and C++ Nix evaluation is neither fast enough nor memory-safe enough to run in-process on every keystroke.

Seven minor cross-track inconsistencies between Tracks 4.1–4.4 are reconciled in [finding-model.md](../design/finding-model.md) §1 and codified below.

## Decision

1. **Canonical CLI & exit codes (`0`/`1`/`2`/`3`):**
   - Primary scanning verb: **`nixsast scan`** (with `--scan-companions` default `false`, `--disable-inline-suppressions`, `--eval-errors=fail|warn`, `--sarif-profile strict|github`, `--fail-on <severity>`, `--exit-zero`).
   - Exit codes: **`0`** clean / `--exit-zero`; **`1`** unsuppressed findings ≥ `--fail-on` (or `--strict` meta error); **`2`** CLI/config/waiver/fatal runtime error; **`3`** partial eval / unreadable option (`--eval-errors=fail`). Under `--eval-errors=warn`, emit SARIF `invocations[0].executionSuccessful: false`.
2. **Staged output formats (one lossless IR → format adapters):**
   - **MVP (M1):**
     - `pretty` (default on TTY, `NO_COLOR`-aware, `--color auto|always|never`), `grouped`, and `compact` human output.
     - **`json` (`ScanReport`):** authoritative [finding-model.md](../design/finding-model.md) §10 Draft 2020-12 schema with hard secret-redaction invariant (`if redacted == true then not required actual_value`).
     - **`sarif` (OASIS 2.1.0 Errata 01):** two profiles — **`strict`** (allows pure `logicalLocations` for `nixpkgs_default`) and **`github`** (adds `user_anchor` line-1 fallback, `partialFingerprints.primaryLocationLineHash`, and `security-severity`). Always emit **1 primary `location`** + `relatedLocations[]`, and always emit `suppressions: []` on every result when suppression tracking runs.
     - **`junit`:** `<30 MB`/file, `<100 MB`/job (GitLab unit test tab compatibility).
   - **M2 (`v1.x`):**
     - **`gitlab-codequality`:** Code Climate JSON subset for GitLab Free MR widgets (no UTF-8 BOM, no `./` path prefix).
     - **GitLab native `sarif`:** Ultimate `19.2+` via `artifacts:reports:sarif` with mandatory **`--exit-zero`**. Defer `gitlab-sast` `v15.2.5` unless pre-19.2 self-managed demand warrants it.
   - **Post-MVP:** **`oscal-ar`** (NIST OSCAL `v1.2.3` Assessment Results) for GRC/FedRAMP/STIG pipelines.
3. **Standalone LSP (`nixsast lsp`):**
   - Embed **`nixsast lsp`** inside the main binary (`ruff server` / Kubescape pattern, [ADR-0004](0004-implementation-stack.md)).
   - Isolate Nix evaluation in **child worker processes** (`nixd` model hardened with timeout, RSS cap, crash recovery, and bounded stderr ring buffer).
   - Enforce a **3-tier latency budget:** Tier 1 in-process CST source checks on edit (`<50 ms` target), Tier 2 single-flight async eval on save (`500 ms` debounce, generation cancellation, fail-safe **stale-while-revalidate**), Tier 3 watcher refresh (`flake.lock`, `nixsast.toml`, waivers, baseline).
   - Default to **push diagnostics** (`textDocument/publishDiagnostics`), optional pull later; gate Tier 2 eval behind **workspace trust** + Track 3.4 OS sandbox; use `DiagnosticTag.{Unnecessary,Deprecated}`, `relatedInformation`, safe-only `source.fixAll`, `# nixsast-ignore:` quickfix (using [finding-model.md](../design/finding-model.md) §7.1 grammar), and non-blocking `hover` (CIS IDs only).
   - Ship thin editor packaging/recipes for **VS Code** (Marketplace + Open VSX), **Neovim 0.11+** (`nvim-lspconfig` + `mason-registry`), **Helix** (`only-features`), **Emacs** (`lsp-mode` `:add-on? t`; `eglot` via `rassumfrassum`/`rass`), and **Zed**.
4. **Pre-commit & `git-hooks.nix`:**
   - Ship **`.pre-commit-hooks.yaml`** in the main repo with `nixsast-source` (`language: unsupported` per `pre-commit` `4.4.0`, `pass_filenames: true`, `stages: [pre-commit]`), `nixsast-eval` (`pass_filenames: false`, `require_serial: true`, `stages: [pre-push, manual]`), and `nixsast-docker` (`language: docker_image`).
   - Provide a **`cachix/git-hooks.nix`** hook module defaulting to sandbox-safe source-only checks.
5. **`nix flake check`, `flake-parts` & Nix CI:**
   - Expose **`flake-parts`** helpers for **`checks.<system>.nixsast`**:
     - **Pattern A (source-only):** pure file read (`nixsast scan --mode source-only ${self}`), safe in every build sandbox.
     - **Pattern B (eval-time snapshot):** secret-safe Nix projection → JSON store artifact → hermetic CLI check (`--eval-json`, `flakeaudit.lib.mkAuditCheck` model), **never** writing plaintext secrets to `/nix/store`.
   - Pattern A/B automatically support **Garnix** (`cache.garnix.io`) and **`Mic92/nixbot`** (not archived `buildbot-nix`); expose `hydraJobs.nixsast` for self-hosted **Hydra**.
6. **Two-stage fork-PR GitHub Actions:**
   - **Never** check out or evaluate fork PR code under `pull_request_target`.
   - Stage 1 (`on: pull_request`, `permissions: contents: read`, zero secrets): runs `--mode source-only` (or Track 3.4 `sandboxed-eval`), writes SARIF, uploads artifact.
   - Stage 2 (`on: workflow_run`, `permissions: security-events: write`): downloads non-executable SARIF artifact only, validates size/JSON, and publishes via SHA-pinned `github/codeql-action/upload-sarif`. Do not share writable caches between fork PRs and default branch.

## Consequences

- Single binary serves CLI, CI, pre-commit, and LSP with zero version skew across surfaces.
- One canonical `ScanReport` IR eliminates drift between CLI, JSON, SARIF, GitLab, JUnit, and future OSCAL outputs.
- Two-stage GitHub Actions and secret-safe Pattern B snapshots protect CI tokens, caches, and `/nix/store` from untrusted PRs and leaked credentials.
- GitLab users must pass `--exit-zero` on report-upload jobs and use a separate gate step or Ultimate policy to fail MRs.
- Emacs `eglot` users require `rass` to run `nixsast lsp` alongside `nixd`/`nil`.
- Follow-up: finalize default `--sarif-profile` (`github` vs `strict`), validate GitHub `workflow_run` PR annotations on a live test repo, and test `nixos-unstable` `bwrap` availability on GitHub-hosted Ubuntu 24.04+ runners.

## Alternatives considered

- **`nixd` / `nil` plugin or fork:** Blocked — neither exposes a third-party diagnostic plugin API; forking imposes heavy upstream maintenance.
- **Generic LSP wrappers (`efm-langserver`, `none-ls.nvim`, `nvim-lint`):** Forfeit stateful eval workers, hover docs, rich code actions, and stale-while-revalidate caching. Keep only as documented zero-LSP fallbacks.
- **Single-stage `pull_request_target` GHA workflow:** Rejected — critical "pwn request" vulnerability when evaluating untrusted Nix code.
- **`gitlab-sast` `v15.2.5` as MVP primary:** Deferred — native GitLab `sarif` (GA `19.2`) reuses NixSAST's SARIF output directly, while `codequality` covers GitLab Free.
- **NIST OSCAL `v1.2.3` in MVP:** Deferred — heavy UUID/AP/SSP envelope fits GRC/FedRAMP pipelines, not day-1 developer CI.
- **`nix-community/buildbot-nix`:** Rejected as a new integration target — repository is archived; target `Mic92/nixbot` instead.

## Related

- [ADR-0001: Project direction](0001-project-direction.md)
- [ADR-0002: Surface priority order](0002-surface-priority-order.md)
- [ADR-0003: Rule engine and rule language](0003-rule-engine.md)
- [ADR-0004: Implementation stack and distribution](0004-implementation-stack.md)
- [ADR-0005: Open-source license and governance](0005-license.md)
- [Finding model specification](../design/finding-model.md)
- [Rule format specification](../design/rule-format.md)
- [Track 4.2: Output formats](../research/04-product/output-formats.md)
- [Track 4.3: CI/CD integration](../research/04-product/ci-integration.md)
- [Track 4.4: Editor / LSP integration](../research/04-product/editor-integration.md)
- [Phase 4 Summary](../research/04-product/SUMMARY.md)
