---
id: ADR-0003
title: Rule engine and rule language
status: accepted
date: 2026-12-26
deciders: maintainer
---

# ADR-0003: Rule engine and rule language

## Context

[ADR-0001](0001-project-direction.md) requires hybrid analysis combining evaluated NixOS/HM/darwin configurations with source/AST inspection (store secrets, unhashed fetchers, inline suppressions, exact `file:line:col`). Phase 1 ([iac-scanners.md](../research/01-landscape/iac-scanners.md)) and Phase 3 ([rule-engine.md](../research/03-feasibility/rule-engine.md), [parsing.md](../research/03-feasibility/parsing.md), [Phase 3 Summary](../research/03-feasibility/SUMMARY.md)) tested six rule engines and confirmed that **no single rule language handles both eval and source/AST rules well**.

Under Track 3.6's weighted scoring, two hybrid options tied statistically:
- **`Rego v1` via Rust `regorus` + source/AST:** **`4.36 / 5.00` (`87.2/100`)** — strongest cross-option expressiveness (`4.5/5`) and OPA/Regal tooling reuse (`4.5/5`), weaker Nix contributor familiarity (`2.25/5`).
- **`Custom YAML DSL + CEL` + source/AST:** **`4.36 / 5.00` (`87.1/100`)** — highest contributor familiarity (`4.0/5`) and metadata cohesion (`5.0/5`), weaker cross-option joins (`3.5/5`) and tooling (`3.0/5`).

Two security/compatibility constraints govern embedding `microsoft/regorus` (`v0.15.0`):
1. Its default `full-opa` Cargo feature enables `http`, `net`, and `opa-runtime` — unacceptable when running custom rules.
2. It tracks OPA `v1.2.0` conformance (behind Go `opa` `v1.23.3`), omitting `graphql`, `jwt*`, and `# METADATA` comment parsing helpers (`regometadatarule`/`regometadatachain`).

## Decision

1. **Evaluated-config rule engine:** Author evaluated rules in **`Rego v1`**, executed in-process via hardened Rust **`regorus` (`v0.15.0`)** built with **`default-features = false`**, explicitly excluding `http`, `net`, and `opa-runtime` (enforced by a CI `cargo tree` assertion).
2. **External metadata manifest:** Store rule metadata (`id`, `slug`, `severity`, `likelihood`, `impact`, `cwe`, `weakness_ids`, `context_profiles`, remediation) in a **JSON-Schema-validated external manifest** (`controls/*.yaml` decoupled for `stig`/`cis`/`nist_800_53`), avoiding `# METADATA` YAML-comment drift and `regorus` metadata-API gaps.
3. **Rule validation CI:** Run upstream **`opa check --strict`**, **`opa test`**, **`opa fmt`**, and **Regal** in CI, avoiding direct negated unification (`not x == val`) for clean `regorus` compatibility.
4. **Source/AST rule layer:** Implement v1 built-in source rules (`builtins.readFile ./path`, bare path-literal sinks, unhashed fetchers, `nixConfig`, `shellHook`, `# nixsast-ignore:` comments) directly as **Rust CST visitors over `rnix-parser` (`v0.15.1`)** — keeping a **single Nix parser** (no CGo / `cc` build dep, native pipe-operator `|>`/`<|` support).

## Consequences

- Strong cross-option join logic (e.g., wildcard bind × `openFirewall` × `networking.firewall.enable`) stays concise and unit-testable with `opa test`.
- One executable eval rule format avoids Checkov's dual-format contributor friction.
- Untrusted custom Rego rules cannot read env vars, make HTTP requests, or access the host filesystem when `http`/`net`/`opa-runtime` features are disabled.
- Contributors unfamiliar with Rego face a steeper initial curve; mitigate with clear rule templates, golden `positive`/`negative` fixtures, and `opa test` scaffolding.
- Defer `tree-sitter-nix` `.scm` queries unless external users later require declarative custom AST rules without recompiling NixSAST.

## Alternatives considered

- **Custom YAML DSL + CEL (`4.36 / 5.00`, statistical tie):** Best runner-up for contributor friendliness and metadata cohesion, but weaker on multi-option joins and lacks mature formatter/linter/test tooling (`opa fmt`, Regal, `opa test`). Revisit if Phase 5/community PR feedback shows Rego significantly slows rule contributions.
- **Nix-native rules (`3.83 / 5.00` hybrid):** Maximizes Nix contributor familiarity (`5/5`), but fails untrusted custom-rule sandboxing (`1.5/5`) and couples rule execution directly to Nix evaluation (`2.5/5`).
- **Go `opa` (`v1.23.3`) full runtime:** Full upstream OPA parity, but pulls NixSAST onto Go + CGo `tree-sitter-nix` (worse fit for Rust Nix tooling ecosystem; see [ADR-0004](0004-implementation-stack.md)).
- **CUE (`3.11 / 5.00` standalone):** Awkward for emitting structured findings and lacks a pure-Rust evaluator.
- **Semgrep:** Eliminated — zero Nix language support (`AST_nix.ml` absent) and non-OSI Semgrep Rules License v1.0.

## Related

- [ADR-0001: Project direction](0001-project-direction.md)
- [ADR-0004: Implementation stack and distribution](0004-implementation-stack.md)
- [Track 3.6: Rule engine & language](../research/03-feasibility/rule-engine.md)
- [Track 3.1: Parsing](../research/03-feasibility/parsing.md)
- [Phase 3 Summary](../research/03-feasibility/SUMMARY.md)
- [Track 1.2: IaC scanner architecture](../research/01-landscape/iac-scanners.md)
