# Integrations

How to configure NixSAST and run it in CI, before commits, and as a Nix check ([ADR-0007](../decisions/0007-output-formats-and-integrations.md) §4–6). What each rule checks, its severity per profile, and how to fix or suppress it: the [rule reference](../rules/README.md).

> [!IMPORTANT]
> The project will be published as [`ElnurBDa/nixsast`](https://github.com/ElnurBDa/nixsast) (flake `github:ElnurBDa/nixsast`, container image `ghcr.io/elnurbda/nixsast`). **The repository is not public yet** and nothing has been released: publishing waits on the maintainer's R7 (employer OSS policy) and trademark checks. Until then the references below do not resolve.

| Where | What runs | Evaluates Nix? |
|---|---|---|
| [GitHub Actions](#github-actions) (two-stage or single job) | Whole repository, SARIF to code scanning | Yes, in the bubblewrap sandbox (falls back to source-only) |
| [pre-commit](#pre-commit) `nixsast-source` | Changed `.nix` files | No |
| [pre-commit](#pre-commit) `nixsast-eval` | Whole repository (`pre-push`, `manual`) | Yes, sandboxed |
| [git-hooks.nix](#git-hooksnix) | Changed `.nix` files | No |
| [`nix flake check`](#nix-flake-check-pattern-a) | Whole source tree | No (Pattern A) |
| [`nix flake check`, Pattern B](#evaluation-snapshots-pattern-b) | Source tree + a snapshot of `nixosConfigurations` (with their Home Manager users), `homeConfigurations` and `darwinConfigurations` | Your own evaluation, no sandbox needed (trusted: your flake) |
| [flake-parts](#flake-parts) | Pattern A or B as `checks.<system>.nixsast` | As above |
| [GitLab CI](#gitlab-ci) | Whole repository, Code Quality and SARIF | No (source-only on docker executors) |
| [Editors](editors.md) (`nixsast lsp`) | Open buffers; on save the whole workspace (opt-in) | Tier 2 only: opt-in, trusted workspace, sandboxed |

## Configuration (`nixsast.toml`)

Put a `nixsast.toml` in the repository root. [`nixsast.example.toml`](nixsast.example.toml) shows every key; the format is specified in [finding-model.md](../design/finding-model.md) §7.2 and [`schemas/nixsast-config.v1.schema.json`](../../schemas/nixsast-config.v1.schema.json).

- **Discovery:** the scan root and its parents, stopping at the repository root (`.git`, `.hg`, `.jj`). `--config FILE` names a file; `--no-config` uses the built-in defaults. A discovered `nixsast.toml` that is a symlink, larger than 1 MiB, or invalid stops the scan with exit `2`.
- **Checking:** `nixsast config verify` validates the file (unknown keys, unknown rules, bad globs, forbidden-rule conflicts: exit `2`, with line and column). `nixsast config dump` prints the effective result as JSON.
- **Selection** (which rules run): by default the `default` tier. `[rules] select` replaces that set; `extend-select` adds to it. Selectors are rule IDs, slugs or aliases, tiers (`default`, `strict`, `compliance`, `experimental`), `all`, ID prefixes (`NXS-SSH`), slug globs (`ssh/*`) and `category:<name>`. On the command line, `--select` replaces the file's `select`, while `--extend-select` and `--ignore` add to the file. Rules that are not selected produce no findings and are not listed in the report; unselected eval rules are not evaluated at all. The `NXS-META-*` suppression-hygiene rules are always selected.
- **Suppression** (the rule runs, and its findings are reported as suppressed with `tier: config`): `[rules.per-path-ignores]` (globs on repository-relative paths; `*` stays within one directory, `**` crosses directories) and `[rules] ignore`. Suppressed findings stay in JSON and SARIF, and in text output with `--show-suppressed`.
- **Tests, fixtures and examples:** NixSAST does not skip them by default. They often hold deliberately weak configuration (snakeoil keys in NixOS VM tests, fixture secrets). In the M1.8 calibration they produced about half of the source-rule false positives. Suppress them explicitly, so they remain visible as suppressed:
  ```toml
  [rules.per-path-ignores]
  "**/tests/**" = ["category:secrets", "NXS-AUTH-001", "NXS-SUP-008"]
  "**/examples/**" = ["category:secrets", "NXS-SUP-001", "NXS-SUP-005"]
  ```
  Flake templates are left out on purpose: users copy them.
- **`forbidden_rules`** always run and can never be suppressed or deselected, whether by an inline directive, the file, or `--ignore`.
- **Profiles:** `--profile` wins over `[profiles.targets."<target>"]`, which wins over detection from the configuration, which wins over `profiles.default`. `network_perimeter = "external"` lowers perimeter-firewall rules (for example `NXS-NET-001`) to `info` for that target, and the message records the reason and reference. A Home Manager user inside a host is the sub-target `"<host>/home-manager.users.<user>"` (for example `"nixosConfigurations.laptop/home-manager.users.alice"`); its entry applies to that user's findings and falls back to the host's. Standalone Home Manager configurations are targets of their own (`"homeConfigurations.<name>"`, default profile `desktop`).
- **Evaluation limits** (`eval_budget`, `max_eval_targets`): they can only lower `--eval-budget` and `--max-eval-targets` (see [Limits per scan](#limits-per-scan)). The file is part of the scanned repository, so a larger value, or `0` (unlimited), is ignored with a note (`nixsast.toml cannot raise --eval-budget`). `nixsast config dump` shows the command-line value, the file's and the effective one.
- **Source-literal fallback** (`--source-fallback` or `source_fallback = true`, opt-in, default off; [ADR-0009](../decisions/0009-source-literal-fallback.md)): when no target is evaluated (source-only mode, no sandbox, gate rejection or failure), 18 scalar-setting eval rules run on the literal values written in each file. Only options literally set in that file are reported, never defaults. These findings have `detection: source`, confidence `low`, and a message saying the value is the literal, not the evaluated configuration.
- **Deprecated aliases** still work, with a warning, in the file, on the command line and in directives.

> [!WARNING]
> `nixsast.toml` and `nixsast-waivers.yaml` are part of the scanned repository. In CI, a pull request could add or change them to quiet its own findings. The GitHub template below scans pull requests with the **base branch's** copies of both and posts a notice when a pull request changes either. Use `forbidden_rules` for rules that must never be silenced.

## Waivers and baselines (Tier 3)

Both are specified in [finding-model.md](../design/finding-model.md) §7.3, with precedence in §7.4: a waiver outranks inline directives and `nixsast.toml`, and the baseline is the lowest tier. Neither can ever suppress a rule in `forbidden_rules`. Suppressed findings stay in the report (`--show-suppressed` in text output; SARIF `suppressions[]` with `kind: external`).

**Expiring waivers, `nixsast-waivers.yaml`.** This is an owned, ticketed, time-boxed acceptance of a finding; [`nixsast-waivers.example.yaml`](nixsast-waivers.example.yaml) shows every key, and [`schemas/nixsast-waivers.v1.schema.json`](../../schemas/nixsast-waivers.v1.schema.json) gives the format.

- **Location:**
  - By default, `nixsast-waivers.yaml` in the scanned directory or a parent, up to the repository root (like `nixsast.toml`). A discovered file must not be a symlink and is capped at 1 MiB.
  - With `--config FILE`, only a waiver file next to `FILE` is used, never one in the scanned tree. CI that pins the base branch's configuration therefore can't be undercut by a waiver the pull request adds.
  - With `--no-config`, none. `--waiver-file FILE` always wins.
- **Matching:** `id` (rule ID, slug or alias), optionally narrowed by `targets` (exact target names; a repository-relative file for source findings), `option_path` and `fingerprint` (the finding's `fingerprints.primary`). When several match, the most specific wins: fingerprint, then target plus option path, then rule only.
- **Required keys:** `owner`, `justification` (at least 8 characters) and `created_at`. `expires_at` is required for rules whose severity is high or critical. A waiver without one never suppresses a finding that a profile or severity override raised to high or critical.
- **Expiry:** a waiver applies through its `expires_at` day (UTC) and stops suppressing the next day. The finding is reported again, and `NXS-META-004` points at the expired entry. `active: false` keeps a waiver in the file without applying it.
- **Fail closed:** any schema problem, unknown key or rule, impossible date, or waiver on a forbidden rule stops the scan with exit `2` and a `file:line:col` message. YAML anchors, aliases, tags and multiple documents are rejected.

**Baseline, `.nixsast-baseline.json`.** This records the accepted, pre-existing findings so that only new ones fail; the format is in [`schemas/nixsast-baseline.v1.schema.json`](../../schemas/nixsast-baseline.v1.schema.json).

```sh
nixsast scan . --create-baseline            # write .nixsast-baseline.json (current unsuppressed findings), commit it
nixsast scan . --baseline .nixsast-baseline.json                              # only new findings fail
nixsast scan . --baseline .nixsast-baseline.json --fail-on-unpruned-baseline  # also fail on entries whose finding is gone
nixsast scan . --baseline .nixsast-baseline.json --prune-baseline             # drop those entries
```

- **Explicit only:** the baseline applies only with `--baseline FILE`, and `--prune-baseline` / `--fail-on-unpruned-baseline` require it (exit `2` otherwise). It is never discovered, so a repository can't baseline its own new findings.
- **In CI, use the reviewed copy:** for a pull request, pass the *base branch's* baseline, not the one in the pull request (which could add its own new findings). The GitHub template fetches it alongside `nixsast.toml` and `nixsast-waivers.yaml`; on push to the default branch it uses the committed file.
- **Never written through a symlink:** `--create-baseline` refuses a symlinked or non-regular `.nixsast-baseline.json` in the scanned tree, and every baseline write is atomic (temporary file, then rename).
- **Matching:** by the finding's `primary` fingerprint, which doesn't depend on line numbers (finding-model §6).
- **Contents:** entries hold the fingerprint, rule, target, option path, severity, `first_seen` and `pass` (`source` or `eval`). There is no evidence and no value. A secret finding's fingerprint is keyed on the secret's kind and length bucket, never on the secret.
- **Pruning:** an entry is stale only when this scan could have found it, meaning:
  - its rule ran;
  - for `eval` entries, evaluation completed without errors;
  - for `source` entries, the file was read.

  A skipped evaluation, or a scan of a few files, never prunes or flags the rest.
- **Not baselined:** the `NXS-META-*` hygiene rules and forbidden rules.
- **Re-creating** keeps each entry's original `first_seen`.

`nixsast config verify` also validates the waiver file and a baseline at the repository root.

## Exit codes and evaluation modes

| Exit | Meaning |
|---:|---|
| `0` | Nothing at or above `--fail-on` (or `--exit-zero`) |
| `1` | A finding at or above `--fail-on`; with `--strict`, also any directive problem (`NXS-META-*`) |
| `2` | Usage or configuration error, or an internal error |
| `3` | Evaluation incomplete (partial or failed, including targets skipped by `--max-eval-targets` or `--eval-budget`), or evaluation was requested explicitly and could not run |

Evaluation that cannot run (no sandbox, a gate rejection) is always visible: `eval_status: "skipped"`, a structured `eval_errors` entry, and SARIF `executionSuccessful: false`. It exits `3` only when evaluation was asked for explicitly, with `--mode sandboxed-eval`, `--mode trusted-eval`, `--eval-json FILE`, or `mode = "sandboxed-eval"` in `nixsast.toml` ([ADR-0008](../decisions/0008-incomplete-evaluation-exit-code.md)). `--eval-errors warn` never exits `3`. `--eval-json` with `--mode source-only` is a usage error (exit `2`). When no eval rule is selected (for example `--select NXS-SUP-008`), there is nothing to evaluate: `eval_status` is `skipped` with no `eval_errors`, and the scan never exits `3`.

`--mode trusted-eval` evaluates with host `nix`, **without** the sandbox, for repositories you trust (your own configuration, or macOS where there is no sandbox). It keeps the safe-evaluation flags (no import-from-derivation, no flake `nixConfig`, no unsafe native code, no builders or substituters), the Nix version gate and the root refusal, and fetches inputs into your own store. It is accepted only on the command line and is never used as a fallback.

### Limits per scan

`--max-eval-targets N` (default `1000`) and `--eval-budget DURATION` (default `2h`) bound one scan's evaluation (security review S3-8); `0` means unlimited for both.

- **Targets:** a target is one top-level configuration: each `nixosConfigurations.<host>`, standalone `homeConfigurations.<name>` and `darwinConfigurations.<host>`. Home Manager users inside a NixOS host belong to that host. Targets are taken in that order, each kind sorted by name, and the first `N` are evaluated.
- **Budget:** the wall-clock time of the whole evaluation pass, pre-fetch included, measured from its start. Once it is spent no new target starts, and every run that does start (pre-fetch, first attempt, store-write retry, bisection steps) has its timeout shortened to the time left, so a scan overruns the budget by little more than the rule and report work. `DURATION` is `0`, seconds (`300`), or a whole number with `s`, `m` or `h` (`90s`, `45m`, `2h`).
- **Reporting:** a target that was not evaluated is never dropped silently. Each one gets an `eval_errors` entry naming it, with stage `eval`, `fell_back_to_source_only: true` and the code `target-cap` (past `--max-eval-targets`) or `eval-budget` (the budget was spent). A run cut short by the shortened timeout is handled like a timeout (the whole target falls back to source-only), with the code `eval-budget`; options still pending in a bisection when the budget runs out are listed with their `option_path`. `eval_status` becomes `partial`, or `failed` when nothing could be evaluated. The scan exits `3` unless `--eval-errors warn`, SARIF has `executionSuccessful: false`, and the text formats end with a count, for example `evaluation partial: target-cap; 5 targets not evaluated (5 over --max-eval-targets)`.
- **`nixsast.toml`** can only lower both limits (see [Configuration](#configuration-nixsasttoml)).
- **`--eval-json`** snapshots (Pattern B) evaluate nothing in NixSAST, so neither limit applies to them. `--mode trusted-eval` follows both limits, and the language server's evaluation on save runs `nixsast scan` with them ([editors](editors.md)).

## Command reference

`nixsast scan [PATH]...` scans a repository directory (default `.`), or individual `.nix` files (source rules only, for example from pre-commit). `nixsast scan --help` prints the same list.

| Flag | Default | Meaning |
|---|---|---|
| `--format F` | `pretty` on a terminal, else `compact` | `pretty`, `grouped`, `compact`, `json`, `sarif`, `junit`, `gitlab-codequality` (see [Output formats](#output-formats)) |
| `-o`, `--output FILE` | stdout | Write the report to a file. Never through a symlink: an existing symlink at `FILE`, or a symlinked directory on the way inside the scanned tree, is an error (exit 2), so a repository cannot redirect the report; the same holds for `--report` and `--dump-inputs` |
| `--mode M` | `sandboxed-eval` | `sandboxed-eval`, `source-only` or `trusted-eval` (see [Exit codes and evaluation modes](#exit-codes-and-evaluation-modes)) |
| `--fail-on S` | `medium` | Exit 1 on an unsuppressed finding at or above `info`, `low`, `medium`, `high` or `critical` |
| `--strict` | off | `NXS-META-*` directive problems also exit 1 |
| `--exit-zero` | off | Exit 0 whenever the scan itself succeeded |
| `--eval-errors fail\|warn` | `fail` | `warn`: partial or failed evaluation is reported but never exits 3 |
| `--profile P` | detected per target (`server` for source rules) | `server`, `desktop`, `vm`, `container`, `installer`, `builder`, `all`; repeatable, strictest severity wins |
| `--select`, `--extend-select`, `--ignore` | `nixsast.toml`, else the `default` tier | Rule IDs, slugs, tiers, `all`, `NXS-SSH`, `ssh/*`, `category:<name>` |
| `--config FILE` / `--no-config` | discovered `nixsast.toml` | Use this configuration file / built-in defaults only |
| `--waiver-file FILE` | discovered `nixsast-waivers.yaml` | Expiring waivers (see [Waivers and baselines](#waivers-and-baselines-tier-3)) |
| `--baseline FILE`, `--create-baseline`, `--prune-baseline`, `--fail-on-unpruned-baseline` | no baseline | Baseline handling; the baseline is never discovered |
| `--disable-inline-suppressions` | off | Ignore `# nixsast-ignore` comments |
| `--show-suppressed` | off | Also list suppressed findings in text formats |
| `--no-group-targets` | off | Text formats list a finding that several targets share once per target, instead of once with its targets (see [Findings on several targets](#findings-on-several-targets)) |
| `--group-targets` | off | Also group shared findings in `sarif`, `gitlab-codequality` and `junit` (new fingerprints, so alerts are tracked anew once); conflicts with `--no-group-targets` |
| `--scan-companions` | off | Also scan companion files (`.envrc` only so far) |
| `--fix` | off | Apply the machine-applicable fixes, scan again until nothing is left to fix (at most 4 passes), and report what remains (see [Autofix](#autofix---fix)) |
| `--unsafe-fixes` | off | With `--fix`, `--dry-run` or `--diff`: also maybe-incorrect fixes (they can lock someone out or change what the configuration does) |
| `--dry-run` | off | List the fixes on stderr; write no source file |
| `--diff` | off | Print the fixes as a unified diff on stdout instead of the report (secret-like lines redacted); write no source file; conflicts with `--dry-run` |
| `--allow-input-host HOST` | none | Also allow flake inputs from `HOST` (repeatable; see below) |
| `--eval-timeout SECONDS` | `60` | Wall-clock limit per sandboxed evaluation |
| `--prefetch-timeout SECONDS` | `600` | Wall-clock limit for pre-fetching the locked inputs |
| `--eval-jobs N` | half the CPUs, at most 4 | Targets evaluated in parallel; each evaluation may use up to 4 GiB |
| `--eval-budget DURATION` | `2h` | Total evaluation time per scan, pre-fetch included; `0` is unlimited. Targets not started in time are reported as skipped (`eval-budget`); `nixsast.toml` can only lower it (see [Limits per scan](#limits-per-scan)) |
| `--max-eval-targets N` | `1000` | Most targets evaluated per scan; `0` is unlimited. The others are reported as skipped (`target-cap`); `nixsast.toml` can only lower it |
| `--eval-json FILE` | none | Run the eval rules on a Pattern B snapshot instead of evaluating (the two limits above do not apply) |
| `--dump-inputs DIR` | none | Write each evaluated target's secret-safe rule input to `DIR/<host>.input.json` (for rule authors) |
| `--sarif-profile github\|strict` | `github` | `github` adds a physical file location to findings that only have a logical one |
| `--sarif-category NAME` | derived from the scanned path | `runs[].automationDetails.id` becomes `nixsast/NAME/` |
| `--color auto\|always\|never` | `auto` | `auto`: only on a terminal and without `NO_COLOR` |

**Input hosts.** Before anything is fetched, the pre-fetch gate accepts flake inputs only from these hosts: `github.com`, `api.github.com`, `codeload.github.com`, `gitlab.com`, `gitlab.gnome.org`, `gitlab.freedesktop.org`, `git.sr.ht`, `codeberg.org`, `channels.nixos.org`, `releases.nixos.org`, `flakehub.com` and `api.flakehub.com`. An input from any other host is a gate rejection (`gate-rejected:host-not-allowed`), and evaluation is skipped. If you trust a host, for example your own forge, pass `--allow-input-host git.example.org`. Only the operator can extend the list; `nixsast.toml` cannot, because it comes from the scanned repository.

Other commands:

- `nixsast list [--format text|json]`: the built-in rules.
- `nixsast explain <ID|slug>`: one rule in detail.
- `nixsast config verify`: validate `nixsast.toml` (exit 2 on any problem).
- `nixsast config dump`: print the effective configuration as JSON (`--eval-budget` and `--max-eval-targets` are accepted here too, to show the effective limits).
- `nixsast spec`: the option-extraction specs (`hosts`, `homes`, `darwins`) that Pattern B snapshots must be made with.
- `nixsast lsp`: the language server (see [editors](editors.md)).

### Autofix (`--fix`)

*(M3.2, 2026-12-29; design: [proposals/autofix.md](../design/proposals/autofix.md), proposed.)* A fix replaces one literal of the binding a finding points at, keeping wrappers, comments and layout: `networking.firewall.enable = lib.mkForce false;` becomes `lib.mkForce true`. Fixes follow `rustc`'s tiers:

- **`--fix` applies only `machine-applicable` fixes.** Today these are `NXS-DAEM-006` (`nix.settings.accept-flake-config`) and `NXS-DAEM-008` (`nix.settings.allow-unsafe-native-code-during-evaluation`).
- **`--unsafe-fixes` also applies `maybe-incorrect` ones.** These edits can lock someone out or change what a working configuration does: `NXS-SSH-001`, `NXS-SSH-002`, `NXS-SSH-004`, `NXS-DAEM-003`, `NXS-DAEM-004`, `NXS-AUTH-001`, `NXS-NET-001` and `NXS-BOOT-001`. Review them with `--diff` first.

Without `--unsafe-fixes`, `--fix` lists the maybe-incorrect fixes it skipped and says why each one is unsafe. After writing, `--fix` scans again with the same flags (in evaluation mode, a second evaluation). If a fixed finding is still reported at the same line, NixSAST restores the file and exits 2.

What is never edited:

- **Findings that are not active user settings.** Suppressed or baselined findings are left alone, and so is a binding that another target's waiver covers. Upstream defaults, third-party modules and companion files have no binding of yours to edit.
- **Values that are not a single literal.** Computed values (variables, `if`, functions, interpolations) are left alone, and so are values that several definitions set at the same priority.
- **Files it should not touch.** Generated files (`@generated`, or "generated … do not modify") are skipped, and so is `flake.lock`. A file reached through a symlink, a file with several hard links, and a file that changed since it was scanned are skipped too. Each skip prints a note.

A file is written atomically (a new file with the same permission bits, renamed over the old one). Secret rules have no fixes. `--fix` refuses `--eval-json` (a snapshot cannot be rescanned) and `--create-baseline` / `--prune-baseline` (exit 2).

## GitHub Actions

### Two-stage (forks)

Copy [`github/nixsast.yml`](github/nixsast.yml) and [`github/nixsast-upload.yml`](github/nixsast-upload.yml) to `.github/workflows/`.

1. **`nixsast.yml`** runs on `pull_request` and `push` with `contents: read` and no secrets, so it is safe for forks. Pull requests are scanned with the base branch's `nixsast.toml`. It writes `nixsast.sarif` and uploads it as an artifact, even when the scan fails the job (exit `1` findings, exit `3` incomplete evaluation).
2. **`nixsast-upload.yml`** runs on `workflow_run`. It downloads the artifact, checks it as untrusted data (regular file, size, SARIF 2.1.0 JSON, and a pull request number that must point at the scanned commit), and uploads it with `security-events: write`. It never checks out pull request code. `pull_request_target` is not used.

A pull request can still edit `nixsast.yml` itself, so treat pull request results as advisory. The scan of the default branch on `push` uses only reviewed code and configuration.

### Single job (no forks)

[`github/nixsast-trusted.yml`](github/nixsast-trusted.yml) scans and uploads in one job with `security-events: write`. Use it only where pull requests come from branches of the same repository: the job does not run for pull requests from forks.

Both GitHub templates scan with `--mode sandboxed-eval` explicitly, so under [ADR-0008](../decisions/0008-incomplete-evaluation-exit-code.md) a skipped evaluation (sandbox unavailable, gate rejection) fails the job with exit `3` instead of passing on source rules alone; add `--eval-errors=warn` (or drop `--mode`) to accept source-only results. The GitLab template is source-only on purpose: its docker executors run as root without user namespaces, where the sandbox cannot run.

Every action is pinned to a full commit SHA, with the release in a comment. The pins come from each project's latest release on 2026-12-27.

> [!NOTE]
> The templates are linted by `actionlint` (`checks.<system>.actionlint`) but have not run on GitHub yet. That happens at the first push.

## pre-commit

[`.pre-commit-hooks.yaml`](../../.pre-commit-hooks.yaml) defines two hooks. Both use `language: unsupported`, so `nixsast` must already be on `PATH`.

```yaml
repos:
  - repo: https://github.com/ElnurBDa/nixsast
    rev: <tag>
    hooks:
      - id: nixsast-source        # every commit: changed .nix files, no evaluation
      - id: nixsast-eval          # pre-push / manual: whole repository, sandboxed
```

`nixsast scan FILE…` scans only the given files, using source rules. Paths that are symlinks or lie outside the current directory are skipped. The `nixsast.toml` in the current directory (or a parent) applies.

`nixsast-eval` passes `--mode sandboxed-eval` explicitly, so under [ADR-0008](../decisions/0008-incomplete-evaluation-exit-code.md) it fails (exit `3`) when evaluation cannot run — no sandbox (macOS, no user namespaces), offline, or a gate rejection — instead of silently checking source rules only. For best effort, add `args: [--eval-errors=warn]` to the hook: the skip is still reported, and the exit code depends on findings only.

## git-hooks.nix

```nix
# flake.nix, with cachix/git-hooks.nix
pre-commit-check = git-hooks.lib.${system}.run {
  src = ./.;
  hooks.nixsast = nixsast.lib.gitHook pkgs;
};
```

## `nix flake check` (Pattern A)

```nix
checks.${system}.nixsast = nixsast.lib.mkCheck {
  inherit pkgs;
  src = ./.;
  failOn = "medium";   # optional
};
```

This runs `nixsast scan --mode source-only`. It only reads files, so it is safe in any build sandbox, including Garnix, nixbot and Hydra. The compact report is the check's output. NixSAST checks itself this way (`checks.<system>.dogfood`).

## Evaluation snapshots (Pattern B)

Inside your own flake, `nix flake check` evaluates your configurations anyway. Pattern B uses that evaluation: `nixsast.lib.mkEvalSnapshot` runs NixSAST's option extractor (`crates/nixsast-eval/nix/extract.nix`, the same code and specs as the sandbox) on the targets the sandboxed scan evaluates and writes the secret-safe result to a JSON file:

- each `nixosConfigurations.<host>`, with the Home Manager users of hosts that use `home-manager.nixosModules.home-manager` (`home-manager.users.<user>`);
- each standalone `homeConfigurations.<name>`;
- each `darwinConfigurations.<name>`.

`nixsast scan --eval-json FILE` then runs the eval rules on it hermetically: no sandbox, no network, no Nix. Each target gets the rules, profiles and provenance of the sandboxed scan (the same code runs on both): NixOS and nix-daemon rules on hosts, Home Manager rules on users and homes, nix-darwin and nix-daemon rules on darwin hosts. It works wherever `nix flake check` runs, including macOS and CI containers without user namespaces.

```nix
checks.${system}.nixsast = nixsast.lib.mkEvalCheck {
  inherit pkgs self;          # self: your flake
  configurations = [ "web" ]; # optional; default: every nixosConfigurations host
  homes = [ "alice" ];        # optional; default: every homeConfigurations entry
  darwins = [ ];              # optional; default: every darwinConfigurations host
  failOn = "high";            # optional
};
```

- The report says `eval_mode: trusted-eval`: the values were evaluated by your Nix, outside NixSAST's sandbox ([ADR-0006](../decisions/0006-analysis-architecture.md) §2). Only use it on your own flakes; for code you do not trust, use `nixsast scan` (sandboxed).
- Nothing is built: the snapshot keeps no references to derivations your configurations mention. Secrets are redacted by the extractor before anything is written, as in the sandbox. darwin hosts are only evaluated, so a Linux check runner can snapshot them.
- `mkEvalSnapshot` takes the sets and the names to include separately: `nixosConfigurations` / `configurations`, `homeConfigurations` / `homes`, `darwinConfigurations` / `darwins` (sets default to your flake's, names to `null`, meaning all). `mkEvalCheck` and the flake-parts module take the name lists.
- A configuration whose evaluation throws (failed assertions, `throw`) fails only its own target (`eval_errors`: `snapshot-target-failed`); the other targets are still checked. Unlike the sandboxed scan, Pattern B cannot isolate a single failing option. An error Nix cannot catch (`abort`, a type error) still fails the evaluation of `nix flake check`; leave that configuration out with the name lists.
- A snapshot is tied to the NixSAST version that made it: `nixsast spec` prints the specs it must be made with (`hosts`, `homes`, `darwins`). A snapshot made for another rule set makes the evaluation `partial` (exit 3 with `--eval-errors fail`) instead of silently missing findings. Snapshots of the first format (`schema_version` 1, `nixosConfigurations` only) are still read, as `partial`: they lack the Home Manager users.
- `--eval-budget` and `--max-eval-targets` do not apply: `nixsast scan --eval-json` evaluates nothing, and every target in the snapshot is checked. The evaluation that made the snapshot is bounded by `nix flake check` and your CI job instead. `--dump-inputs` writes each target's rule input, as in the sandboxed scan.
- `checks.<system>.pattern-b` in this repository checks that Pattern B finds exactly what the sandboxed evaluation finds on the fixture targets (NixOS hosts, the Home Manager users of a host, standalone homes, darwin hosts), that no planted secret reaches the snapshot, and that a configuration that throws fails only its own target. [M2.3 Pattern B parity](../../experiments/M2.3-pattern-b-parity/README.md) compares the two in full: identical rule inputs and findings, provenance included.

## flake-parts

```nix
{
  inputs.nixsast.url = "github:ElnurBDa/nixsast";
  outputs = inputs: inputs.flake-parts.lib.mkFlake { inherit inputs; } {
    imports = [ inputs.nixsast.flakeModules.default ];
    perSystem.nixsast = {
      mode = "eval-snapshot";        # or "source-only" (default, Pattern A)
      failOn = "high";               # info | low | medium | high | critical
      profile = [ "server" ];        # optional; default: detected per host
      configurations = null;         # hosts to snapshot; null means all
      homes = null;                  # homeConfigurations to snapshot; null means all
      darwins = null;                # darwinConfigurations to snapshot; null means all
      extraArgs = [ "--ignore" "NXS-LOG-001" ];
    };
  };
}
```

This adds `checks.<system>.nixsast` (`flakeCheck = false` leaves it out). For Hydra, the top-level `nixsast.hydraJobs = true;` also adds `hydraJobs.nixsast.<system>`, the same derivation. It is off by default because flake-parts does not merge two definitions of `flake.hydraJobs`. A flake that defines its own `hydraJobs` adds `nixsast = lib.mapAttrs (_: c: c.nixsast) self.checks;` to it instead. [`experiments/fixtures/flake-parts`](../../experiments/fixtures/flake-parts) is a working consumer: `nix build ./experiments/fixtures/flake-parts#hydraJobs.nixsast.x86_64-linux`.

## GitLab CI

[`gitlab/nixsast.gitlab-ci.yml`](gitlab/nixsast.gitlab-ci.yml) adds two jobs:

- `nixsast:reports`: one scan that writes Code Quality (`--format gitlab-codequality`, for `artifacts:reports:codequality`, shown in the merge request widget on every tier, including Free) and native SARIF (`--report sarif=…`, for `artifacts:reports:sarif`, Ultimate, GitLab 19.2 or later).
- `nixsast:gate`: fails the pipeline on findings at or above `--fail-on`.

GitLab drops report artifacts from jobs that exit non-zero, even with `allow_failure`, so the report jobs pass `--exit-zero` and the gate is a separate job. The template runs source rules only, because GitLab's docker executors normally run as root without unprivileged user namespaces, so the sandbox would be skipped anyway; use a shell runner as an unprivileged user, or Pattern B, for the eval rules. In merge request pipelines the jobs fetch the target branch and scan with its `nixsast.toml`, `nixsast-waivers.yaml` and `.nixsast-baseline.json` (regular files only), never the merge request's, so a merge request cannot disable rules or waive its own findings; a job log line names any of these files the merge request changes. Branch pipelines use the committed files. `checks.<system>.gitlab-template` runs `yamllint`, a structural test, and the pinning script against a synthetic merge request; the template has not run on GitLab itself yet.

## Binaries

`packages.<system>.static` is a fully static (musl) build for `x86_64-linux` and `aarch64-linux`. `packages.aarch64-darwin.default` is the native macOS build. The manual [release workflow](../../.github/workflows/release.yml) builds all three, checks that the Linux binaries are static, and keeps them, with SHA-256 checksums, as workflow artifacts. It publishes nothing.

## Output formats

`--format pretty` (terminal default), `grouped` (by file or target, then rule, with each rule's fix), `compact` (one line per finding; default when not on a terminal), `json`, `sarif` (`--sarif-profile github|strict`), `junit` and `gitlab-codequality`. `--report FORMAT=PATH` (repeatable) writes further formats from the same scan, e.g. `--format compact --report sarif=nixsast.sarif --report json=nixsast.json`: one evaluation, every output. SARIF carries the compliance mappings ([`controls/`](../../controls)) as `runs[].taxonomies[]` (CWE, DISA NixOS STIG, CIS IDs only, NIST SP 800-53), referenced from each rule's `relationships` and each result's `taxa`. Each finding cites only the frameworks that cover its surface: nix-darwin and Home Manager findings carry no DISA NixOS STIG IDs, and its remediation is the variant for its platform and branch ([rule-format.md §3.1](../design/rule-format.md)).

Incomplete evaluation (partial, failed, or skipped for a recorded reason) is visible in every format, so a report never looks clean when the eval rules did not run:

| Format | How |
|---|---|
| `json` | `eval_status` and `eval_errors[]` |
| `sarif` | `executionSuccessful: false`, plus one `toolExecutionNotifications[]` entry per `eval_errors` item (property `nixsast/evalErrorCode`), level `error` for partial or failed evaluation, `warning` for a skip |
| `pretty`, `grouped` | the summary line ends with `evaluation partial: <codes>` (or `failed`, `skipped`) |
| `compact` | a final line `nixsast: evaluation partial: <codes>`; it does not match `file:line:col:`, so quickfix and grep consumers skip it |
| `junit` | an `<error>` or `<skipped>` test case per evaluation error |
| `gitlab-codequality` | one `info` issue `nixsast/evaluation-incomplete` at the entry file, with a fixed fingerprint (Code Quality has no run-level status) |

A value that no line of yours sets (an upstream default, or a value a module from a flake input sets) is shown at its anchor line, which does not set it. The formats say so: `pretty` and `grouped` print `no line sets this; anchored at <file:line:col>`, `compact` names the option and target, and SARIF and Code Quality messages end with `(upstream default; no line in your files sets it)` or `(set by flake input <name>; …)`. A value that a nixpkgs module sets is labelled `nixpkgs module` in the text formats. SARIF rule help ends with the rule's example and `Details: nixsast explain <ID>`; Code Quality descriptions end with the fix.

### Findings on several targets

The same finding on several targets, such as one line of a module that 28 hosts import or one upstream default that every host inherits, is one finding per target in `json`, because fingerprints, profiles, waivers and baselines are per target. The other formats can show it once (decision pending maintainer confirmation; see [finding-model.md](../design/finding-model.md) §6.1 for the exact rule):

| Format | Default | With the flag |
|---|---|---|
| `pretty`, `grouped`, `compact` | grouped: one entry `on 3 hosts: a, b and c` (first three names, then `and N more`); the summary line says `69 findings, 65 distinct` | `--no-group-targets`: one entry per target; a line that repeats names its target |
| `sarif`, `gitlab-codequality`, `junit` | one result per finding | `--group-targets`: one result per entry, listing its targets (SARIF: one logical location per target and `properties["nixsast/targets"]`; JUnit: the case is in the first target's suite, the others get a `<skipped>` case pointing to it) |
| `json` | one finding per target | never grouped |

Findings are only grouped when they are the same in everything that matters: rule, origin, file and position (or, for a value no line sets, its option and upstream declaration), value, severity, suppression, redaction and message. A finding suppressed on one host is never merged with the same finding on another host, and upstream defaults whose anchors differ per host are listed per anchor. `--group-targets` gives SARIF results and Code Quality issues new, group fingerprints, so GitHub and GitLab close the old alerts and open new ones once when you turn it on.

Not done yet: the `nixsast-docker` hook (M2.2), the GitLab SAST schema format (deferred by ADR-0007), and `--files-from` / `--changed-since` / `--new-from-rev` and evaluation caching (rest of M2.6).
