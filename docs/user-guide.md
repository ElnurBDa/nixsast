# NixSAST user guide

NixSAST finds security misconfigurations in Nix configurations: NixOS hosts, flakes and `devShells`, the Nix daemon settings (also on nix-darwin hosts), and Home Manager configurations. It is a configuration analyzer, not a CVE scanner. This guide covers running it; [docs/integrations](integrations/README.md) covers CI, pre-commit, editors and `nix flake check`, and [docs/rules](rules/README.md) documents every rule.

> NixSAST is not released yet. The commands below assume a `nixsast` binary on `PATH` (for example `nix build .#default` in this repository, or `nix run .# -- …`).

## First scan

```sh
nixsast scan path/to/your/flake
```

Two passes run:

1. **Source pass** — every `.nix` file is parsed (never evaluated) and checked by the source rules: secrets copied into the store, unpinned fetchers, insecure flake inputs, shellHook remote execution, `nixConfig` trust changes, …
2. **Evaluation pass** — every `nixosConfigurations.<host>` (and `homeConfigurations.<name>` for the Home Manager rules, `darwinConfigurations.<host>` for the nix-daemon rules) is evaluated inside a bubblewrap sandbox (offline, no daemon socket, no access to your files) and the rules check the *effective* option values, including NixOS defaults you never wrote down (for example `services.openssh.settings.PasswordAuthentication`).

Each finding says where the value came from: the line in your configuration (`user_config`), a flake input's module (`third_party_module`), or an upstream default (`nixpkgs_default`, shown with the line in your host's configuration that enables the service).

### Home Manager

The Home Manager rules check user environments in both layouts: each `home-manager.users.<user>` of a NixOS host that uses Home Manager's NixOS module, and standalone `homeConfigurations.<name>`. They cover secrets that end up in the world-readable store (`home.sessionVariables`, files written with `home.file`/`xdg.*File` `.text`, `programs.awscli.credentials`), Git's plaintext `store` credential helper and disabled TLS verification, the SSH client's agent forwarding to wildcard hosts, disabled host key checking, X11 forwarding and `PermitLocalCommand`, Git's `safe.directory = "*"`, the Syncthing GUI without credentials, and long gpg-agent passphrase caches ([rules](rules/README.md), release `v0.2`).

- Findings for a NixOS host's user carry option paths prefixed `home-manager.users.<user>.` and belong to the host's target. They use the host's profiles unless `nixsast.toml` sets `[profiles.targets."<host>/home-manager.users.<user>"]`.
- A standalone configuration gets the `desktop` profile unless configured otherwise (`[profiles.targets."homeConfigurations.<name>"]` or `--profile`).
- Secret values are never read out: the rules see only whether a value is a literal, a `/run/secrets` or agenix path, a store path, or a shell lookup such as `$(cat …)`.
- Only what you wrote is checked: files and session variables that Home Manager's own modules generate (`~/.ssh/config`, the Git config file) are not.
- Home Manager 26.11's list form of `programs.git.settings` (a list of fragments) is not read yet. Home Manager users of nix-darwin hosts (`home-manager.darwinModules`) are read with the host when a nix-darwin or nix-daemon rule is selected.
- A standalone configuration whose Home Manager assertions fail cannot be evaluated; it is reported as an evaluation error (in a Pattern B snapshot too, as `snapshot-target-failed`).

### When evaluation does not run

Evaluation needs Linux with unprivileged user namespaces, `bwrap`, `prlimit` and a patched Nix (2.34.9, 2.35.3 or later on each release line). It is skipped — and NixSAST says so in every output format — when:

- the repository is not a flake or has no `flake.lock`;
- an input in `flake.lock` comes from a host that is not on the allowlist (public forges by default; add one with `--allow-input-host HOST`), is unlocked, or uses submodules/LFS;
- the sandbox is unavailable (macOS, a container without user namespaces, running as root).

Only the source rules run then. `--source-fallback` additionally checks the literal values written in the source with the eval rules that read plain settings (lower confidence, opt-in; [ADR-0009](decisions/0009-source-literal-fallback.md)). If you trust the repository (your own configuration), `--mode trusted-eval` evaluates with your host `nix` instead, without the sandbox. NixSAST never does that on its own, and `nixsast.toml` cannot ask for it. In your own flake, Pattern B does the same inside `nix flake check`, also on macOS: `nixsast.lib.mkEvalCheck` snapshots the targets the sandbox would evaluate (NixOS hosts with their Home Manager users, standalone `homeConfigurations`, `darwinConfigurations`), and the eval rules run on the snapshot with the same results ([integrations](integrations/README.md#evaluation-snapshots-pattern-b)).

Hosts on an older NixOS release than the one a rule was verified for still get that rule, with confidence lowered one level and a note saying so.

### Limits per scan

A repository with many hosts, or many hosts that fail slowly, cannot make a scan run for hours:

- `--max-eval-targets N` (default `1000`) evaluates only the first `N` targets. A target is one top-level configuration: each `nixosConfigurations.<host>`, standalone `homeConfigurations.<name>` and `darwinConfigurations.<host>`, in that order and sorted by name. Home Manager users inside a NixOS host belong to that host.
- `--eval-budget DURATION` (default `2h`) is the total wall-clock time of the evaluation pass, pre-fetch included. Once it is spent no new target starts, and each evaluation that does start gets its timeout shortened to the time left. `DURATION` is `0`, seconds (`300`), or a number with `s`, `m` or `h` (`45m`).
- `0` means unlimited for both. In `nixsast.toml`, `eval_budget` and `max_eval_targets` can only lower them: a larger value, or `0`, is ignored with a note, because the file belongs to the scanned repository.
- Every target that was not evaluated is reported as skipped: an `eval_errors` entry naming it (`target-cap` or `eval-budget`), `eval_status` `partial` (or `failed` when nothing was evaluated), exit `3` (unless `--eval-errors warn`), and a count in the text formats. Nothing is dropped silently.
- `--eval-json` snapshots are not evaluated by NixSAST, so these limits do not apply to them.
- `--prefetch-store-cap SIZE` (default `4GiB`) caps the job store that holds the fetched inputs, the copy of the repository and Nix's fetcher cache. `SIZE` is bytes or a number with `K`, `M`, `G` or `T` (`3G`, `512MiB`). It must be positive: unlike the two limits above it has no unlimited value, because it bounds the disk a scanned repository's lock file can fill. Past it evaluation fails as `size-cap` (exit `3`). `prefetch_store_cap` in `nixsast.toml` can only lower it. The job store is created in the temporary directory (`TMPDIR`); keep that on disk, since on a memory-backed one the store also counts against the pre-fetch's 4 GiB memory limit. Each evaluation's own store writes are capped separately (2 GiB per evaluation).

## Reading the results

- **Severity** (`info` … `critical`) depends on the deployment context: `--profile server|desktop|vm|container|installer|builder|all` (detected per host when not given; the strictest applies).
- **Exit codes:** `0` clean, `1` findings at or above `--fail-on` (default `medium`), `2` usage/config error, `3` evaluation incomplete (partial or failed, including targets skipped by the [limits per scan](#limits-per-scan); also a skip when you asked for `--mode sandboxed-eval` explicitly). `--exit-zero` always exits `0`; `--eval-errors warn` reports incomplete evaluation without exit `3`. See [ADR-0008](decisions/0008-incomplete-evaluation-exit-code.md).
- **Formats:** `--format pretty` (terminal), `grouped`, `compact` (one line per finding), `json`, `sarif` (`--sarif-profile github|strict`), `junit`, `gitlab-codequality`; `-o FILE` writes to a file, and `--report FORMAT=PATH` (repeatable) writes more formats from the same scan.
- **Several hosts:** a finding that several hosts share (one line of a common module, or one upstream default) is shown once in the text formats, `on 3 hosts: a, b and c`; `--no-group-targets` lists it per host. `--group-targets` groups SARIF, GitLab Code Quality and JUnit output too; JSON always has one finding per host ([details](integrations/README.md#findings-on-several-targets)).
- **No line sets this:** an upstream default has no line of yours; it is shown at an anchor in your host's files, and the output says `no line sets this`.
- `nixsast explain NXS-SSH-001` explains a rule; `nixsast list` lists them (`--format json` for scripts).

## Suppressing findings

Prefer fixing the configuration; when a finding is accepted:

```nix
# nixsast-ignore: NXS-SSH-001 reason: break-glass bastion, reachable only over WireGuard
services.openssh.settings.PermitRootLogin = "yes";
```

- The directive goes directly above the binding (a blank line in between detaches it) or at the end of the same line; `ignore-file:` at the top of a file covers the whole file. A reason (8+ characters) is required.
- `# nixsast-expect:` instead of `ignore:` reports when the weakness disappears, so stale suppressions get cleaned up.
- Upstream defaults have no line of yours to annotate: set the option explicitly, or use `nixsast.toml` / a waiver.

### `nixsast.toml`

Put it at the repository root ([example](integrations/nixsast.example.toml)):

```toml
schema_version = 1

[rules]
extend-select = ["strict"]                 # also run the strict tier
ignore = ["NXS-LOG-001"]                   # suppressed, still reported as suppressed

[rules.per-path-ignores]
"tests/fixtures/**" = ["NXS-SEC-003"]

[suppression_policy]
forbidden_rules = ["NXS-DAEM-004"]         # can never be suppressed
```

`nixsast config verify` checks it (exit `2` on any problem). Rule tiers: only `default` runs unless you select `strict`, `compliance` or `experimental`.

### Waivers and baselines

- `nixsast-waivers.yaml` holds expiring, owned exceptions (`owner`, `ticket`, `expires_at`); an expired waiver stops suppressing and raises `NXS-META-004`.
- A baseline accepts today's findings so only new ones fail: `nixsast scan --create-baseline --baseline .nixsast-baseline.json`, then `--baseline .nixsast-baseline.json` in CI.

## Useful options

| Option | Purpose |
|---|---|
| `--mode source-only` | Never evaluate |
| `--source-fallback` | Check literal settings when no host could be evaluated |
| `--allow-input-host HOST` | Allow fetching flake inputs from one more host |
| `--eval-jobs N` | Targets evaluated in parallel (each may use up to 4 GiB) |
| `--eval-timeout S`, `--prefetch-timeout S` | Time limits (defaults 60 s per evaluation, 600 s for fetching inputs) |
| `--eval-budget DURATION`, `--max-eval-targets N` | Limits per scan (defaults `2h` and `1000`; `0` is unlimited; see [Limits per scan](#limits-per-scan)) |
| `--prefetch-store-cap SIZE` | Cap on the fetched inputs' job store (default `4GiB`, always positive; see [Limits per scan](#limits-per-scan)) |
| `--scan-companions` | Also check `.envrc` files |
| `--strict` | Directive problems fail the scan |
| `--select`, `--extend-select`, `--ignore` | Rule selection on top of `nixsast.toml` |
| `--dump-inputs DIR` | Write each target's (secret-safe) rule input, for writing rules (also with `--eval-json`), and, when NixSAST evaluates, `timings.json` (wall time of the pre-fetch and of each evaluated target) |
| `--eval-json FILE` | Check an evaluation snapshot from `nixsast.lib.mkEvalSnapshot` (NixOS hosts with their Home Manager users, `homeConfigurations`, `darwinConfigurations`) instead of evaluating |

## Safety

Scanning an untrusted repository is safe by design: source analysis never runs code, and evaluation happens only inside the sandbox with import-from-derivation, `accept-flake-config` and unsafe native builtins disabled, no remote builders, and only gate-approved inputs fetched. Secrets are redacted inside Nix before anything leaves the sandbox, and the text formats escape terminal control sequences from scanned files. Report security problems as described in [SECURITY.md](../SECURITY.md).
