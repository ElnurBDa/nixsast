# Glossary

## Security & analysis

| Term | Meaning here |
|---|---|
| **SAST** | Static Application Security Testing: finding weaknesses by analyzing code or config without running the system. For NixSAST, the "application" is the system a Nix configuration describes. |
| **SCA** | Software Composition Analysis: finding known-vulnerable dependencies (CVEs). Out of scope. vulnix and sbomnix do this for Nix. |
| **IaC** | Infrastructure as Code (Terraform, Kubernetes manifests, Ansible…). The closest prior art for config SAST. |
| **Misconfiguration / weakness** | A configuration state that weakens security: an insecure value, a missing hardening, an exposure. Catalogued as `NXW-NNN`. |
| **Rule** | A shipped, executable check that detects one or more weaknesses. Has its own ID scheme (decided in Phase 4/6). |
| **Finding** | One rule match at one location, with severity, confidence, and remediation. |
| **Source analysis** | Analysis of `.nix` files as syntax (AST/CST) without evaluating them. Fast and safe, but blind to defaults, merges, and imports. |
| **Eval analysis** | Analysis of the **evaluated** configuration: the resolved values of module options after all modules are merged. |
| **Hybrid analysis** | Eval analysis for effective values, plus source analysis for positions and for source-only weaknesses. |
| **Provenance** | Where a resolved value came from: user file:line, a nixpkgs default, or a third-party module. |
| **Context profile** | A deployment context (server, desktop, VM, container, installer) that changes which rules apply. |
| **Suppression** | Marking a finding as accepted, either inline in the source or in a config or baseline file. |
| **Baseline** | A recorded set of existing findings, so CI only fails on new ones. |
| **Fingerprint** | A stable hash identifying a finding across runs, used for dedup and suppression. |
| **SARIF** | Static Analysis Results Interchange Format (OASIS, v2.1.0). JSON format consumed by GitHub code scanning and others. |
| **OSCAL** | NIST's Open Security Controls Assessment Language: machine-readable controls and assessment results. |
| **STIG** | DISA Security Technical Implementation Guide. A NixOS STIG (authored with Anduril) exists. |
| **CIS Benchmark** | Center for Internet Security hardening benchmarks. Restrictive content license; cite IDs only. |
| **CWE** | Common Weakness Enumeration: a taxonomy of weakness types (e.g. CWE-798 hard-coded credentials). |
| **Rego / OPA** | The policy language and engine of the Open Policy Agent, used by Trivy, KICS, and Conftest. |
| **LSP** | Language Server Protocol: how editors receive diagnostics. |

## Nix

| Term | Meaning here |
|---|---|
| **Nix store** | `/nix/store`: content-addressed, **world-readable** storage for build inputs and outputs. Any secret that reaches it is readable by every local user. |
| **Derivation** | A build recipe. Realizing it produces store paths. |
| **Evaluation** | Running the Nix language to produce values or derivations. It can execute arbitrary code (via IFD, fetchers, or unsafe builtins), so untrusted input needs a sandbox. |
| **IFD** | Import From Derivation: evaluation that depends on a built output, so evaluating triggers builds. |
| **Module system** | The nixpkgs mechanism (`lib.evalModules`) that merges many modules into one `config`, with option declarations, types, and priorities. |
| **Option declaration / definition** | A *declaration* (`mkOption`) defines an option's type, default, and description. A *definition* sets a value. Multiple definitions merge by type and priority. |
| **Priority** | `mkDefault` / `mkForce` / `mkOverride N`: which definition wins. |
| **`definitionsWithLocations`** | Per-option list of `{ file, value }` for each definition. It records the file but **no line or column** (observed on 26.11 in the bootstrap probe). By contrast, `declarationPositions` has line and column. |
| **Flake** | A `flake.nix` with pinned `inputs` (`flake.lock`) and standardized `outputs` (`nixosConfigurations`, `homeConfigurations`, `darwinConfigurations`, `devShells`, `checks`…). |
| **`nixConfig`** | A flake attribute that suggests nix.conf settings (substituters, keys). Applied only when `accept-flake-config` is enabled, which is a security-relevant setting. |
| **NixOS** | A Linux distribution configured entirely through the module system (`nixosConfigurations`). |
| **Home Manager (HM)** | A module system for user environments. Runs standalone (`homeConfigurations`) or as a NixOS/darwin module. |
| **nix-darwin** | A module system for macOS system configuration (`darwinConfigurations`). |
| **nix-daemon** | The privileged daemon that performs builds for multi-user installs. `trusted-users` are effectively root. |
| **Substituter** | A binary cache. Trust comes from `trusted-public-keys` and `require-sigs`. |
| **devShell** | A development environment (`nix develop`). Its `shellHook` runs on entry. |
| **Surface** | One of the four configuration targets: NixOS, Home Manager, nix-darwin, flake-level. |
