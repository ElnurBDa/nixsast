---
id: ADR-0004
title: Implementation stack and distribution
status: accepted
date: 2026-12-26
deciders: maintainer
---

# ADR-0004: Implementation stack and distribution

## Context

NixSAST must parse Nix losslessly (with comments and pipe operators), invoke Nix evaluation safely inside a sandbox without breaking on Lix or Determinate Nix, embed a Rego v1 rule engine, serve a fast standalone LSP (`nixsast lsp`), and distribute cleanly as a static binary and flake app. Phase 3 measured startup, memory, closure size, and ecosystem fit across Rust, Go, and Python ([implementation-stack.md](../research/03-feasibility/implementation-stack.md), [parsing.md](../research/03-feasibility/parsing.md), [evaluation.md](../research/03-feasibility/evaluation.md), [safe-evaluation.md](../research/03-feasibility/safe-evaluation.md), [editor-integration.md](../research/04-product/editor-integration.md), [Phase 3 Summary](../research/03-feasibility/SUMMARY.md)).

Key measured facts (`2026-12-26`):
- **Nix ecosystem fit:** `42.9%` Rust vs. `21.3%` Go in the Nix Community Survey; Nix core tooling (`statix`, `deadnix`, `nil`, `flake-checker`) is predominantly Rust.
- **Startup & footprint:** Rust (`deadnix`/`statix`/`nil`) starts in `~0.00 s` / `3.0–3.8 MB` RSS (`48.5–83.2 MiB` closures) vs. Go `opa` `0.03 s` / `31.0 MB` (`80.4 MiB`) vs. Python `0.18 s` / `15.5 MB` (`214.8 MiB`, no static binary).
- **Evaluator reality:** Upstream Nix's `libexpr-c` is unstable, Lix (`14.8%` survey share) lacks `libexpr-c`, and `GHSA-25vp-6h23-hj3g` / `CVE-2026-110449` fires in plain `nix eval`. Even `nixd` isolates evaluation in a worker subprocess.
- **Platform reality:** `nixos-26.11` dropped `x86_64-darwin` (`rl-2611.section.md:122-128`), while `x86_64-linux`, `aarch64-linux`, and `aarch64-darwin` cover `97.5%+` of survey respondents.

## Decision

1. **Language:** Implement NixSAST in **Rust (`edition = "2024"`, `#![forbid(unsafe_code)]` where feasible)**.
2. **Parser:** **`NixOS/rnix-parser` (`v0.15.1`, `rowan 0.17`, `MIT`)** as the single lossless CST parser (whitespace, comments, error recovery, pipe operators `|>`/`<|`, zero CGo / `cc` build dependency).
3. **Evaluator adapter:** Drive **batched, targeted `nix eval --json` as an isolated subprocess** behind an internal evaluator trait (supporting CppNix `87.5%`, Lix `14.8%`, and Determinate Nix `9.8%` without ABI coupling). Use `valueMeta.configuration.options` / `valueMeta.attrs.<k>.configuration.options` for submodule provenance. Default Linux mode is **`sandboxed-eval`** (unprivileged `bubblewrap --unshare-all` minimal-store + safe-eval flags + `timeout`/`prlimit`/cgroup), auto-falling back to **`source-only`**.
4. **Rule engine:** Hardened **`regorus` (`v0.15.0`, `default-features = false`, omitting `http`/`net`/`opa-runtime`)** per [ADR-0003](0003-rule-engine.md), vendored via `cargoHash` (absent from `nixos-26.11`).
5. **LSP:** Ship standalone **`nixsast lsp`** inside the main binary using **`lsp-server` (`0.10.0`)** or **`tower-lsp-community/tower-lsp-server` (`0.23.0`)** (avoiding dormant `ebkalderon/tower-lsp`), with isolated async eval workers.
6. **Distribution:** Package via **`rustPlatform.buildRustPackage`** + **`flake.nix` app** targeting **`x86_64-linux`, `aarch64-linux`, and `aarch64-darwin`**. Provide static musl release binaries and evaluate CI cross-compiled tarballs (or `nixos-26.05` fallback) for the `2.5%` Intel Mac tail.

## Consequences

- Single static binary with `<10 ms` startup for instant `<50 ms` Tier 1 LSP source diagnostics and fast pre-commit hooks.
- Zero C compiler/CGo toolchain friction across Linux and Apple Silicon macOS.
- Clean isolation from `CVE-2026-110449`-class memory bugs and CppNix/Lix/Determinate C-API divergence.
- Maintainers must track `regorus` OPA parity (`v1.2.0` vs upstream `v1.23.3`) and `cargoHash` updates during nixpkgs packaging.
- Python remains acceptable solely for offline research scripts (e.g., Phase 5 analysis).

## Alternatives considered

- **Go (`Trivy`/`Conftest`/`Kubescape` precedent):** Strong native `open-policy-agent/opa` embedding (`v1.23.3`), but requires CGo for `tree-sitter-nix` (no pure-Go lossless Nix CST), has half the Nix community survey share (`21.3%` vs. `42.9%`), and weaker alignment with `statix`/`deadnix`/`nil`. Revisit only if full upstream OPA `v1.23+` builtins become mandatory.
- **Python (`Checkov` precedent):** High survey share overall, but no native embedded OPA runtime, dead PyPI `tree-sitter-nix 0.1.0`, `214.8 MiB` minimal closure, `0.18 s` startup overhead, and no single static binary.
- **Embedding Nix C API (`libexpr-c` / `nix-bindings-rust`):** Unstable API, breaks Lix (`14.8%`), introduces `LGPL-2.1` coupling, and collapses process-isolation boundaries against evaluator memory bugs (`CVE-2026-110449`).

## Related

- [ADR-0001: Project direction](0001-project-direction.md)
- [ADR-0003: Rule engine and rule language](0003-rule-engine.md)
- [Track 3.7: Implementation stack & distribution](../research/03-feasibility/implementation-stack.md)
- [Track 3.1: Parsing](../research/03-feasibility/parsing.md)
- [Track 3.2: Evaluation & option extraction](../research/03-feasibility/evaluation.md)
- [Track 3.3: Provenance](../research/03-feasibility/provenance.md)
- [Track 3.4: Safe evaluation](../research/03-feasibility/safe-evaluation.md)
- [Track 4.4: Editor / LSP integration](../research/04-product/editor-integration.md)
