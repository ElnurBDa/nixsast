---
id: ADR-0001
title: Project direction
status: accepted
date: 2026-12-26
deciders: maintainer
---

# ADR-0001: Project direction

## Context

Nix security tooling today is almost entirely SCA/CVE-oriented (vulnix, nix-security-tracker, Determinate Secure Packages). The bootstrap scan found no tool that detects **security misconfigurations** in Nix configurations ([initial scan](../research/00-bootstrap/initial-scan.md)). Before research starts, the maintainer set the direction.

## Decision

1. **Problem:** NixSAST is a configuration-security SAST for Nix. SCA/CVE scanning is out of scope.
2. **Surfaces:** NixOS system configs, Home Manager, nix-darwin, and flakes/devShells/packaging are all in scope. They are delivered **in stages, most used first**. The order is set at Gate A from usage data (research track 1.5).
3. **Distribution:** open-source tool, built for community adoption and outside rule contributions.
4. **Analysis strategy:** research both approaches and build a **hybrid**: evaluated-config analysis plus source/AST analysis.
5. **Outputs and integrations (all targeted):** CLI + SARIF; CI/CD and pre-commit; editor/LSP diagnostics; compliance mapping.

## Consequences

- We need a **safe-evaluation** design, because evaluating untrusted Nix runs arbitrary code (research 3.4).
- We need **provenance**: mapping resolved option values back to file:line (research 3.3).
- Rule metadata must carry compliance and CWE references from the first rule.
- All derived content must be OSS-compatible. CIS benchmark terms need checking (research 4.5).
- Editor integration means source-level rules must be fast enough for interactive use.

## Alternatives considered

- **Source-only analysis:** fast and safe, but blind to defaults, merges, and imported modules.
- **Eval-only analysis:** accurate values, but loses line positions and source-only weaknesses such as secrets copied into the store.
- **Internal-only tool:** rejected in favor of open source.

## Related

- [Research plan](../research/PLAN.md)
