# Design

What we will build. These documents are populated in research Phase 6 from the evidence in [`../research/`](../research/PLAN.md), and become the specification for implementation.

> **Status vocabulary.** `living`: the specification in force, completed at Gate D (Phase 6) and kept in step with the implementation (implementation-status tables and dated notes record what is built). `proposed`: awaiting the maintainer's approval. Design documents are not ADRs: [decisions/](../decisions/README.md) decide, and a deviation from an accepted ADR needs a new proposed ADR.

| File | Content | Status |
|---|---|---|
| [architecture.md](architecture.md) | Components, data flow, trust boundaries of the scanner itself | living (6.3) |
| [finding-model.md](finding-model.md) | Finding schema, severity, confidence, fingerprints, suppressions, profiles | living (6.4) |
| [rule-format.md](rule-format.md) | How rules are written, tested, and versioned against nixpkgs releases | living (6.4) |
| [mvp-rule-catalog.md](mvp-rule-catalog.md) + [mvp-rules.yaml](mvp-rules.yaml) | Prioritized first rule set (45 rules) | proposed (6.2): catalog approval is open (roadmap M0) |
| [proposals/home-manager-rules.md](proposals/home-manager-rules.md) | Proposed Home Manager rules (temporary IDs; not in the registry) | proposed (M2.4) |
| [proposals/colmena-targets.md](proposals/colmena-targets.md) | Colmena hive nodes as evaluation targets (prepared and raw flake hives, `hive.nix`) | proposed (coverage, 2026-12-29) |
| [proposals/non-flake-targets.md](proposals/non-flake-targets.md) | Non-flake configurations pinned with npins or niv: pin gate, pre-fetch, offline evaluation, entry points | proposed (coverage, 2026-12-29) |
| [proposals/autofix.md](proposals/autofix.md) | `rustc`-tiered CST autofix: tiers, CLI, edit mechanics, where fixes may apply, the first ten literal fixes | proposed (M3.2) |
