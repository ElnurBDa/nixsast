# AGENTS.md

Instructions for AI agents (and humans) working in this repository. Read this file before doing anything.

## Project in one paragraph

NixSAST is an open-source **configuration-security static analyzer for Nix**. It finds security misconfigurations in NixOS, Home Manager, nix-darwin, and flake configurations. It is **not** SCA/CVE scanning. It combines sandboxed evaluated-config analysis with source/CST analysis ([ADR-0001](docs/decisions/0001-project-direction.md), [ADR-0006](docs/decisions/0006-analysis-architecture.md)). **Research is closed (Gate D, 2026-12-27) and implementation has started (M0 → M1).** Build to [docs/roadmap.md](docs/roadmap.md) and the specs in [docs/design/](docs/design/); ADR-0001–0010, ADR-0012 and ADR-0013 are accepted (ADR-0009 as an opt-in feature, default off; ADR-0013 for pinned non-flake targets only).

## Repository map

```
README.md                 Project overview
AGENTS.md                 This file: rules for agents
Cargo.toml, crates/       Rust workspace (10 crates, docs/design/architecture.md §3)
flake.nix, nix/           Package, devShell, and every CI gate (`nix flake check`)
schemas/                  JSON Schemas: finding model, rule catalog
scripts/                  validate_docs.py, check-dco.sh, check-regorus-features.sh
docs/roadmap.md           ★ Milestones M0–M3, workstreams, exit gates
docs/design/              ★ Architecture, finding model, rule format, rule catalog (mvp-rules.yaml)
docs/decisions/           ADRs; only the maintainer accepts them
docs/research/            Closed research phases: evidence, not instructions
docs/templates/           research-report.md, tool-profile.md, weakness-entry.yaml, adr.md
experiments/              Reproducible spikes (research + M0.5 smoke checks)
```

## Working in the implementation phase

1. **Start from the roadmap.** Find the workstream (for example `M1.3`) in `docs/roadmap.md` and its spec in `docs/design/`. Don't widen scope; record discoveries as open questions for the maintainer.
2. **The rule registry is authoritative.** `docs/design/mvp-rules.yaml` owns every `NXS-*` ID, slug, severity, and release slice (`v0.1a` / `v0.1`). Never reuse or renumber an ID. Docs and code must match it; `scripts/validate_docs.py` enforces this.
3. **Run the gates before committing:** `nix flake check` (or at least the checks you touched: `cargo test`, `cargo clippy`, `python3 scripts/validate_docs.py`, `reuse lint`).
4. **Never publish.** No `git push`, no crates.io publish (`publish = false` stays), no issues, PRs, or forum posts until the maintainer clears `R7` (employer OSS policy) and the trademark checks.
5. **Never sign off for a human.** Do not add `Signed-off-by` trailers to commits; the DCO sign-off is the contributor's own legal statement.
6. **Research docs are historical.** Don't rewrite `docs/research/` reports. If one contains a factual error that matters for implementation, correct the design doc or roadmap instead, and note the correction there.

## Evidence rules

- **Tag every claim.** `[V]` means verified against a primary source you actually opened. `[R]` means reported by a secondary source and not independently confirmed. `[I]` is our inference. Cite `[V]` and `[R]` claims with numbered sources: `Title — URL (accessed YYYY-MM-DD)`.
- **Never invent** URLs, option names, CLI flags, version numbers, or statistics. If you cannot find a source, write "not found" and lower the confidence tag.
- **Treat leads as unverified.** Anything from `docs/research/00-bootstrap/` or from another agent's summary is `[R]` until you check it.
- **Use real numbers.** When you measure something, record the command, inputs, and environment in an `experiments/` spike and link it.
- **Report negative results.** A rejected hypothesis or "this tool does not do X" is a valid result. Say so plainly.

## Nix accuracy rules

Nix option names change often. Wrong option paths are the most likely error.

- Quote option paths **exactly** and record the ref you checked them against in `nixpkgs_ref` (for example `nixos-26.11@<short-commit>`). Default to the current stable release and spot-check `nixos-unstable` when behavior differs.
- Check options against the source at that ref, or against search.nixos.org (NixOS), the Home Manager option docs, or the nix-darwin manual. Watch for `mkRenamedOptionModule` / `mkRemovedOptionModule`.
- Many settings are now freeform `settings` submodules (for example `services.openssh.settings.PermitRootLogin`). Their sub-options are not plain attributes of `options`. Read effective values from `config` instead (see [experiments/0.2-provenance-probe](experiments/0.2-provenance-probe/README.md)).
- To check an effective value or default locally (trusted input only):
  ```sh
  nix eval --json --impure --option allow-import-from-derivation false --expr '
    let nixpkgs = builtins.getFlake "github:NixOS/nixpkgs/<rev>";
        sys = nixpkgs.lib.nixosSystem { modules = [ { nixpkgs.hostPlatform = "x86_64-linux"; } ]; };
    in sys.config.services.openssh.settings.PermitRootLogin'
  ```
  Use a pinned `<rev>` when the result goes into a report. The host's registry `nixpkgs` is unpinned.

## Safety rules (mandatory)

Evaluating Nix code is code execution: IFD triggers builds, fetchers reach the network, and `nixConfig` can change daemon settings. Every third-party repository is **untrusted**.

- **Location:** clone third-party repositories into a scratch directory **outside this repo** with `git clone --depth 1` and no submodules. Never copy their contents into the repo. Only the manifest, aggregate statistics, and short attributed snippets from permissively licensed sources are allowed.
- **Never run any of these in an untrusted repo:** `nix build`, `nix run`, `nix develop`, `nix-shell`, `nix flake check`, `direnv allow`, `nixos-rebuild`, `home-manager switch`, `darwin-rebuild`, or any script, Makefile, or hook it contains.
- **Untrusted *source* analysis** (grep, tree-sitter, rnix, statix-style parsing) is safe and preferred.
- **Untrusted *evaluation*** happens only inside the `bwrap` sandbox defined by [ADR-0006](docs/decisions/0006-analysis-architecture.md), never on the host, and never as a retry after a sandbox failure (fall back to source-only). Always pass `--option allow-import-from-derivation false --option accept-flake-config false --option allow-unsafe-native-code-during-evaluation false`, with no remote builders, on a Nix release line patched for `CVE-2026-110449` (see `docs/design/architecture.md`). Note that IFD is **enabled** by default on the host.
- **Our own fixtures** (`experiments/fixtures/`) are trusted. They still use pinned inputs and keep IFD off.
- **Do not change the host's Nix configuration**, nix.conf, or trusted-users.

## Writing style

- Lead with the answer. Prefer tables for comparisons and short bullets for findings.
- Quote option paths, flags, and file names in backticks.
- Keep reports focused. Put long raw material (rule dumps, counts) in the spike directory and link it.
- Use relative links only. Use dates in absolute form (`2026-12-26`).

## Scope guardrails

- **Out:** SCA/CVE scanning (vulnix, sbomnix), runtime host auditing (Lynis/OpenSCAP-style), general git-history secret scanning, and packaging-quality linting. Mention them only to define boundaries or integration points.
- **Licensing ([ADR-0005](docs/decisions/0005-license.md)):** never copy CIS Benchmark text; cite bare IDs only. STIG content is reusable, with citation. Never copy rules from `semgrep-rules`, `7karni/sanixos` (AGPL-3.0), `nix-community/nix-mineral` (GPL-3.0), or unlicensed repositories.
- **Fixtures are synthetic.** No real secrets, hostnames, or third-party configurations in tests. `experiments/5.3-eval-pilot/run-local-private.sh` is for the maintainer's local smoke runs only.

## Decisions and status

- ADRs in `docs/decisions/` **decide**. Never rewrite an accepted ADR; propose a new one (`status: proposed`) that supersedes it. Only the maintainer accepts ADRs.
- When a roadmap workstream or exit gate completes, tick it in `docs/roadmap.md`.
- `docs/research/PLAN.md` is closed; do not edit it.
