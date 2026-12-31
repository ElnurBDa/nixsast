---
id: ADR-0009
title: Opt-in source-literal fallback for eval rules when nothing is evaluated
status: accepted
date: 2026-12-28
deciders: maintainer
---

# ADR-0009: Opt-in source-literal fallback for eval rules when nothing is evaluated

> **Accepted by the maintainer on 2026-12-29, as opt-in:** the default stays off for v0.1. Dogfooding measures the precision of fallback findings separately; flipping the default needs a revised ADR backed by those measurements.
>
> Proposed by the implementation team (public-dogfooding gap G3). Only the maintainer accepts ADRs. The feature is implemented behind an opt-in flag, `--source-fallback` / `source_fallback = true`, and is off by default until this ADR is decided.

## Context

Most NixSAST rules are evaluation rules (ADR-0006): they read the effective value of an option from the sandboxed evaluation. When evaluation cannot run, the scan falls back to source-only, as ADR-0006 §2 requires. Evaluation can fail to run because:

- the gate rejects the repository (unlocked inputs, hosts off the allowlist);
- there is no sandbox (macOS, restricted runners, running as root);
- the repository is not a flake;
- evaluation fails.

In the source-only fallback, eval rules report nothing. Even an unambiguous literal weakness written in plain sight, such as `services.openssh.settings.PermitRootLogin = "yes";`, goes unreported.

Public dogfooding round 1 ([experiments/M1.9-public-dogfood](../../experiments/M1.9-public-dogfood/README.md)) found this in **8 of 12** public configurations: evaluation was skipped or failed for the whole repository, and only source and hybrid rules ran.

## Decision

Add an **opt-in source-literal fallback**, implemented in `crates/nixsast-cli/src/source_fallback.rs`.

1. **When it runs:** only if no target was evaluated in this scan, and only when asked for with `--source-fallback` or `source_fallback = true`. Evaluation isn't run when:
   - the mode is `source-only`;
   - explicit files are scanned;
   - there is no sandbox;
   - the gate rejects the repository;
   - every target fails.

   A scan in which any target was evaluated never uses it.
2. **Which rules:** only an explicit allowlist (`FALLBACK_RULES`, with a justification per rule), and only those that are selected. The allowlist holds rules whose decisive options are scalars, or literal lists, where a value written in source is meaningful on its own:
   - NXS-SSH-001..005;
   - NXS-NET-001/002;
   - NXS-BOOT-001;
   - NXS-AUTH-001/002/003;
   - NXS-DAEM-001/003/008 (from `nix.settings` only; `nix.extraOptions` text is never read);
   - NXS-SEC-001/002;
   - NXS-DSK-001;
   - NXS-CTR-002.

   Excluded:
   - rules that depend on defaults;
   - merged lists (substituters, firewall ports);
   - computed or structured inputs (provenance, `secret_scan`, store copies);
   - Home Manager rules.
3. **The approximate input**, built per file from the CST:
   - Only literal values are used: scalars, lists and attribute sets of literals. Identifiers (`let` bindings, arguments), interpolated strings, paths and calls are skipped.
   - Priorities: `mkForce` is 50, normal 100, `mkDefault` 1000, `mkOverride n` is n. A literal overridden by a stronger, unconditional, different literal in another file is dropped.
   - `mkIf false` drops the definition. `mkIf <non-literal>` keeps it, and the finding says so.
   - `*.enable = true` anywhere in the repository counts as enabled (services are usually enabled in another module).
   - `nix.settings.*` is mirrored into the derived nix.conf view.
   - User passwords and hashes are replaced by the extractor's redacted projection, so no plaintext reaches the rules.
4. **What is reported:** only violations whose option is **literally set in that file**, so a default never produces a fallback finding. Each finding has:
   - `detection: source`;
   - `confidence: low`;
   - `origin: user_config` at the binding;
   - a message suffix saying it is the value written there, not the evaluated configuration.

   A source or hybrid-leg finding of the same rule inside the binding wins (de-duplication, as for hybrids). The JSON schema is unchanged: the marker uses existing fields.
5. **Evaluation status is unchanged:** `eval_status`, ADR-0008 exit-code semantics and SARIF `executionSuccessful` still describe evaluation, which did not run.

## Consequences

Measured on the 8 public repositories where evaluation didn't run in round 1 (source-only, `--source-fallback`, binary from this change):

- **Recovered:** 21 literal findings in 7 of the 8 repositories:
  - 10 NXS-DAEM-001;
  - 4 NXS-SEC-001;
  - 2 NXS-SSH-001;
  - 1 each of NXS-AUTH-002, NXS-AUTH-003 and NXS-SEC-002.
- **Triage of all 21 against the cited lines:**
  - 20 clear true positives;
  - 1 context-dependent: `PermitRootLogin = mkForce "yes"` on an ISO host, which is normal for installer images, but the fallback cannot detect the installer profile;
  - 0 obvious false positives.
- **Redaction:** no literal secret value appeared in any report.

Trade-offs:

- **False positives** when a literal is overridden somewhere the CST can't see: computed overrides, options set through custom module options, values from other repositories or inputs, or a module that is never imported by any host. Confidence `low` and the message make this explicit.
- **False negatives** for computed values (`let`, functions, custom options that set NixOS options), which is most of a framework-based configuration. For example, the snowfall-based repository in round 1 gained nothing.
- **Host context is lost:** findings are per file, not per `nixosConfigurations` host, and profiles cannot be detected (installer images, containers).
- **Why opt-in:** it changes what a source-only scan reports, and its precision depends on how a repository is written. Default-on would surface new low-confidence findings in every CI job that lacks a sandbox, and that is the maintainer's call.

## Alternatives considered

- **Do nothing.** Literal weaknesses stay invisible whenever evaluation cannot run, which is 8 of 12 public repositories.
- **Source legs per rule (more hybrid rules).** This would turn 18 eval rules into hybrids in the registry: a registry and metadata change per rule, and duplicated logic in Rust visitors. Running the same Rego on an approximate input reuses one implementation.
- **Default on.** Rejected for now (see Consequences); the maintainer can flip the default by accepting a revised ADR.

## Related

- [ADR-0006](0006-analysis-architecture.md) §2 (source-only fallback)
- [ADR-0008](0008-incomplete-evaluation-exit-code.md) (exit codes are unchanged by this fallback)
- [docs/integrations/README.md](../integrations/README.md) (configuration)
