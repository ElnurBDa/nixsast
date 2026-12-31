# Contributing to NixSAST

Thanks for helping. Read [AGENTS.md](AGENTS.md) first: its safety and accuracy rules apply to people as well as AI agents.

## Development setup

```sh
nix develop          # Rust toolchain, OPA, Regal, reuse, nixfmt, Python schema tools
cargo build --workspace
nix flake check      # every CI gate: build + tests, clippy, rustfmt, nixfmt, docs, REUSE, Rego, regorus features
```

## Sign your commits (DCO)

NixSAST uses the [Developer Certificate of Origin 1.1](DCO) instead of a CLA. Every commit in a pull request must carry a `Signed-off-by` trailer that matches the commit author:

```sh
git commit -s
```

By signing off you certify the statements in the [DCO](DCO). CI rejects pull requests with unsigned commits. A sign-off is a personal legal statement, so tools and AI agents must never add one on your behalf.

## Licensing and rule provenance

Everything in this repository is licensed under [Apache-2.0](LICENSE) ([ADR-0005](docs/decisions/0005-license.md)), tracked with [REUSE](https://reuse.software/) (`reuse lint` must pass).

Rules and compliance mappings have strict clean-room requirements:

- **CIS Benchmarks:** cite **bare control IDs only** (for example `5.2.10`). Never copy, paraphrase, or summarize CIS titles, descriptions, rationale, audit, or remediation text. The schema rejects anything that is not a bare ID.
- **Never copy rules or rule text** from `semgrep-rules` (non-OSI license), `7karni/sanixos` (AGPL-3.0), `nix-community/nix-mineral` (GPL-3.0), or any repository without a license.
- **Usable with attribution:** DISA STIG content, NIST SP 800-53 / OSCAL, MITRE CWE, `ComplianceAsCode/content` (BSD-3-Clause), `trivy-checks` (MIT).
- **Fixtures are synthetic.** Never commit real secrets, real hostnames, or third-party configurations. Test secrets must be obviously fake.

## Rule changes

- `docs/design/mvp-rules.yaml` is the authoritative rule-ID registry. Never reuse or renumber an ID.
- Follow [docs/design/rule-format.md](docs/design/rule-format.md): every rule needs positive and negative fixtures, and Rego rules must pass on both `opa test` and `regorus`.
- Run `python3 scripts/validate_docs.py` after touching the registry or design docs.

## Security issues

Do not file security issues publicly. See [SECURITY.md](SECURITY.md).
