---
id: ADR-0005
title: Open-source license and governance
status: accepted
date: 2026-12-26
deciders: maintainer
---

# ADR-0005: Open-source license and governance

## Context

[ADR-0001](0001-project-direction.md) commits NixSAST to open-source distribution and community rule contributions, requiring compatibility with derived compliance/security sources (DISA STIG, NIST SP 800-53/OSCAL, MITRE CWE, ComplianceAsCode, `trivy-checks`) while respecting restrictive licenses (CIS Benchmarks, Semgrep Rules License v1.0, `AGPL-3.0`, `GPL-3.0`). Phase 4 Track 4.5 ([oss-strategy.md](../research/04-product/oss-strategy.md), [Phase 4 Summary](../research/04-product/SUMMARY.md)) evaluated code licenses, rule-content compatibility, governance, trademark risks, and employer OSS obligations.

Read-only registry checks (`2026-12-26`) found zero collisions for `"NixSAST"` on GitHub repos/code, Crates.io, PyPI, npm, `nixpkgs` (`nixos-26.11@a70507a5bf7d`), and NixOS Discourse. However, the NixOS Foundation registered EUTM **`019287613`** (`"NixOS"`) on `2026-06-26` with trademark policy still pending (`NixOS/foundation#36`), and direct USPTO/EUIPO official database searches remain to be run before public v1.0 launch.

## Decision

1. **Primary license:** License NixSAST code, CLI/LSP, schemas, docs, and first-party rules under **`Apache-2.0`** (`lib.licenses.asl20`).
2. **Optional Rust library carve-out:** If standalone reusable Rust library crates are later published to `crates.io`, those crates alone may be dual-licensed **`MIT OR Apache-2.0`** (matching Rust ecosystem idiom).
3. **Repository layout:** Begin as a **monorepo** (`Apache-2.0`); revisit splitting a `nixsast-checks` repo (`trivy-checks` pattern) only when rule churn outpaces engine releases.
4. **Compliance & attribution hygiene:**
   - Adopt **REUSE 3.3** SPDX headers (`LICENSES/`, `REUSE.toml`) so license detection never falls back to `NOASSERTION`.
   - Enforce **strict clean-room exclusions:** **zero verbatim CIS Benchmark prose** (bare IDs + short original generic labels only), and never copy from `semgrep-rules` (v1.0 non-OSI), `7karni/sanixos` (`AGPL-3.0`), `nix-community/nix-mineral` (`GPL-3.0`), or unlicensed repos (`nealfennimore/nixos-stig-anduril`, `josecriane/nixos-hardening`).
   - Safe inputs with attribution/notices: DISA STIG V1R3 (U.S. Gov work, domestically public domain; no DoD/DISA seals), NIST SP 800-53 / OSCAL (`CC0-1.0`), MITRE CWE (royalty-free / ToU), `ComplianceAsCode/content` (`BSD-3-Clause`), `trivy-checks` (`MIT`).
5. **Governance & contribution model:** Start **BDFL** transitioning to a small maintainer team (3–5 reviewers + `CODEOWNERS`), **`DCO 1.1`** (`Signed-off-by` rather than a CLA), `SECURITY.md` with GitHub Private Vulnerability Reporting, `CODE_OF_CONDUCT.md`, OpenSSF Scorecard CI, and a rule-PR template attesting license provenance and zero CIS prose.
6. **Pre-public launch gates:** (a) Complete the [employer OSS policy checklist](../research/04-product/oss-strategy.md#7-employer-oss-contribution-policy-checklist) before the first public push (`Risk R7`); (b) run direct USPTO/EUIPO searches before v1.0; (c) display a NixOS Foundation non-affiliation disclaimer and avoid `brand.nixos.org` logos.

## Consequences

- Explicit irrevocable patent grant + retaliation (§3) and trademark non-grant (§6) support enterprise adoption with zero copyleft friction.
- Aligns with dominant IaC/security scanners (`Trivy`, `Checkov`, `KICS`, `Conftest`, `Kubescape`, `Terrascan`) and Nix security tools (`sbomnix`, `flake-checker`).
- `DCO 1.1` lowers contributor barrier compared to a CLA while maintaining provenance records.
- Requires ongoing CI/review discipline to prevent accidental CIS prose or GPL/AGPL rule contamination.
- Legal review is recommended prior to commercial embedding of `controls/cis.yml` mappings.

## Alternatives considered

- **`MIT`:** Simpler text and widespread, but lacks an explicit patent grant and patent retaliation clause important for security tooling adopted in enterprises.
- **`MPL-2.0`:** Weak file-level copyleft adds contributor friction and one-way reuse complications compared to `Apache-2.0`.
- **`EUPL-1.2`:** EU-oriented legal framing and `Apache-2.0` is absent from its Appendix compatibility list, creating unnecessary friction for global OSS adoption.
- **`GPL-3.0` / `AGPL-3.0`:** Rejected because copyleft blocks embedding and reuse across permissive Nix and enterprise security ecosystems (matching `ADR-0001` community-adoption goal).

## Related

- [ADR-0001: Project direction](0001-project-direction.md)
- [Track 4.5: OSS strategy & licensing](../research/04-product/oss-strategy.md)
- [Track 2.6: Compliance & standards inventory](../research/02-taxonomy/compliance-mapping.md)
- [Phase 4 Summary](../research/04-product/SUMMARY.md)
