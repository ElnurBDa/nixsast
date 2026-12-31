# NixSAST

**Static analysis for security misconfigurations in Nix configurations.**

NixSAST reads a Nix repository and reports security weaknesses in the systems it describes. Examples: SSH root login, a disabled or overly open firewall, `trusted-users` granting root-equivalent daemon access, secrets landing in the world-readable `/nix/store`, unhashed fetchers, and insecure upstream defaults. Each finding comes with a source location, severity, remediation, and compliance references.

> **Status: unreleased; M1 implemented, calibration open; much of M2 done.** `nixsast scan` runs the 45 MVP rules for NixOS, flakes, and the Nix daemon, 12 Home Manager rules (`v0.2`), and four suppression-hygiene rules (`NXS-META-001`–`004`). Source rules run on every `.nix` file. Rego rules run on each `nixosConfigurations` host, each Home Manager user and `homeConfigurations` entry, and each `darwinConfigurations` host (nix-daemon rules and five rules extended to nix-darwin), all evaluated inside the `bubblewrap` sandbox, and findings are traced back to the defining line. With `--mode trusted-eval`, your own repository is evaluated on the host instead. Pattern B lets `nix flake check` produce a snapshot (NixOS hosts, their Home Manager users, `homeConfigurations` and `darwinConfigurations`) that is checked without any sandbox. Suppression works inline, in `nixsast.toml`, with expiring waivers, or with a baseline. Output formats: `pretty`, `grouped`, `compact`, `json`, SARIF, JUnit and GitLab Code Quality. Milestones and scope are in the **[roadmap](docs/roadmap.md)**.
>
> *This repository currently publishes the design documents, architecture decisions (ADRs), roadmap, rule catalog, JSON schemas, and compliance mappings. The Rust and Rego implementation is being published progressively.*

## What it is, and what it isn't

| NixSAST is | NixSAST is not |
|---|---|
| Configuration SAST: *is this system configured securely?* | SCA/CVE scanning of store paths: use [vulnix](https://github.com/flyingcircusio/vulnix) or sbomnix |
| Static: it never deploys or runs the configured system | A runtime host auditor like Lynis or OpenSCAP |
| Nix-aware: module merging, defaults, priorities, the store | A generic secret scanner for git history |

## Capabilities

- **Surfaces** ([ADR-0002](docs/decisions/0002-surface-priority-order.md)): NixOS (flake and non-flake), then flakes and `devShells`, then Home Manager, then nix-darwin.
- **Hybrid analysis** ([ADR-0006](docs/decisions/0006-analysis-architecture.md)): a lossless source parse for positions and source-only weaknesses, plus sandboxed evaluation into resolved option values. Untrusted code is only ever evaluated inside a `bubblewrap` sandbox; otherwise NixSAST falls back to source-only analysis.
- **Rules** ([ADR-0003](docs/decisions/0003-rule-engine.md)): Rego v1 policies (run by `regorus`) and Rust syntax-tree visitors, each with metadata, fixtures, and compliance references. Every rule is documented in the generated [rule reference](docs/rules/README.md).
- **Outputs** ([ADR-0007](docs/decisions/0007-output-formats-and-integrations.md)): `pretty`, `grouped`, `compact`, `json`, SARIF (with CWE, DISA NixOS STIG, NIST SP 800-53 and CIS mappings from [`controls/`](controls)), JUnit and GitLab Code Quality.
- **Integrations** ([integrations](docs/integrations/README.md)): GitHub Actions, GitLab CI, pre-commit, git-hooks.nix, `nix flake check` (Pattern A, and the Pattern B snapshot), a flake-parts module, and a language server, `nixsast lsp` ([editors](docs/integrations/editors.md); not yet tried in a real editor).
- **Configuration:** an optional `nixsast.toml` selects rules (by tier, ID, slug or category), suppresses findings by path or rule, overrides severities, sets per-host profiles, and forbids suppressing chosen rules. `nixsast-waivers.yaml` holds owned, expiring waivers, and `--baseline` accepts existing findings. `nixsast config verify` checks both files. See the [example](docs/integrations/nixsast.example.toml).

## Development

```sh
nix develop          # toolchain: Rust, OPA, Regal, reuse, nixfmt, schema tools
cargo build --workspace
nix flake check      # all CI gates
```

See [CONTRIBUTING.md](CONTRIBUTING.md) for sign-off (DCO) and rule-provenance rules, and [AGENTS.md](AGENTS.md) for the safety rules that apply to anyone handling untrusted Nix code.

## Repository layout

```
crates/              Rust workspace: core, discovery, syntax, eval, provenance,
                     rules, policy, report, lsp, cli
rules/               rule metadata, Rego policies, tests, reference inputs
controls/            compliance mappings (STIG, NIST 800-53, CIS IDs, CWE)
schemas/             JSON Schemas (finding model, rule catalog, nixsast.toml, controls)
scripts/             CI helper scripts (docs meta-test, DCO, regorus feature guard)
nix/                 package and flake checks
docs/
  roadmap.md         milestones M0–M3
  user-guide.md      running scans, reading results, suppressions
  design/            architecture, finding model, rule format, MVP rule catalog
  integrations/      GitHub Actions templates, pre-commit, git-hooks.nix, flake checks
  rules/             rule reference, generated from the manifest (scripts/gen_rule_docs.py)
  decisions/         architecture decision records (ADR-0001…0007 accepted; later ones proposed)
  research/          the completed research phases (evidence)
experiments/         reproducible research and smoke-test spikes
```

## License

[Apache-2.0](LICENSE). Every file is covered by [REUSE](https://reuse.software/) metadata in `REUSE.toml`. Contributions are accepted under the [Developer Certificate of Origin](DCO).

NixSAST is an independent project. It is not affiliated with, endorsed by, or sponsored by the NixOS Foundation or the NixOS project.
