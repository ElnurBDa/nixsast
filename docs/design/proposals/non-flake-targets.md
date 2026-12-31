---
title: Non-flake configurations pinned with npins or niv
status: proposed
date: 2026-12-29
nixpkgs_ref: nixos-26.11@a70507a5bf7d
nix_ref: 2.34.9
---

# Non-flake configurations pinned with npins or niv

> **Status: proposal (design first, maintainer-approved work item 2026-12-29).** The evaluation part deviates from ADR-0006's mandatory `pure-eval true` and is decided by [ADR-0013](../../decisions/0013-non-flake-evaluation.md) (accepted 2026-12-30, with its threat analysis), which also made unsafe pins skipped rather than rejecting the repository. The static gate for pins (`nixsast_discovery::pins`), entry-point discovery, the pins pre-fetch and the non-flake evaluation call (`nixsast_eval::nonflake`) are implemented and tested on their own. Wiring them into `eval_pass` waits for WP-2 to merge. Until then `gate::check_repo` still rejects every non-flake repository (`gate-rejected:not-a-flake`).

## TL;DR

- **Scope.** A repository without `flake.nix` whose inputs are pinned in `npins/sources.json` (npins) or `nix/sources.json` (niv). Channel-only configurations (`<nixpkgs>` from the user's channels, no pins) stay source-only with their own reason, `gate-rejected:channel-only`.
- **Pins are data.** `sources.json` is parsed by NixSAST as JSON; the repository's `npins/default.nix` / `nix/sources.nix` is never evaluated with network. Each pin goes through the flake gate's rules: `https` only, allowlisted host, no IP literal, port or user info, a `sha256` hash required, no submodules, no LFS, no local or `file://` pins, and no whitespace in the URL. A pin that fails is **skipped** with a note (maintainer decision 2026-12-30); the rest is evaluated.
- **Pre-fetch** runs NixSAST's own `builtins.fetchTarball`/`fetchurl { name; url; sha256; }` for each pin in the existing network sandbox (job store, `pasta` network namespace, size watchdog and job-store cap, S3-8 budget clamp), with the store name the pin's loader uses, so the repository's loader later finds each path already valid.
- **Evaluation** is offline in the existing sandbox, with `restrict-eval` on, `pure-eval` **off** (non-flake code needs `builtins.currentSystem` and `<…>` lookups), `nix-path` empty, `-I` binding each pin name (and `<nixpkgs>`) to its pre-fetched store path, and `allowed-uris` set to exactly the gate-approved pin URLs. Measured on Nix 2.34.9: a pinned `fetchTarball`/`fetchurl` then returns the pre-fetched path without any download, and anything else fails.
- **Targets:** `<file>` for a NixOS configuration file (`configuration.nix`, `hosts/web/configuration.nix`), `hive.nix#<node>` for colmena nodes ([colmena-targets.md](colmena-targets.md)).
- **Expected coverage gain is small** (round 3: 1 of the 5 not-a-flake repositories, Freifunk-Rhein-Neckar, has npins; rounds 1–2: Infinisil, whose nixpkgs is patched with an import from derivation). The value is that pinned non-flake configurations are no longer blind spots.

## Pin files seen in the dogfood clones (source analysis only)

`[V]` read in `~/.cache/nixsast-public-dogfood/` (nothing evaluated on the host).

| Tool / format | Repositories | Pin kinds | Hash |
|---|---|---|---|
| npins `version` 8 | Freifunk-Rhein-Neckar, NobbZ (flake sidecar), jakehamilton, vringar, erdfern, xieby1 | `Git` (GitHub, GitLab, Forgejo, plain git), `GitRelease`, `Channel` | SRI `sha256-…` |
| npins `version` 7 | Infinisil | `Git` (GitHub) | SRI |
| npins `version` 3 | foo-dogsquared (two subprojects) | `Git` (GitHub) | nix32 |
| niv | alexpeits (round 4) | `tarball` (builtin) | nix32 `sha256` |

Not npins/niv, stay source-only: philpax (a `pins/flake.lock` read through flake-compat with `<nixos>`), justinas (`builtins.fetchGit` with `rev` but no hash), and the `tack` flakes (`gate-rejected:eval-time-pins`: JManch, fufexan, gvolpe).

## How the loaders fetch (`[V]`, the generated files in the clones)

| Pin | Loader call | Store name |
|---|---|---|
| npins `Git`/`GitRelease` with `url` and `submodules` false/absent | `builtins.fetchTarball { url; sha256 = hash; }` | `source` |
| npins `Channel`, v7 `Tarball` (`locked_url` or `url`), v8 `Url`/`MutableUrl` with `unpack` | `builtins.fetchTarball` | `source` |
| npins v8 `Url`/`MutableUrl` without `unpack`, v8 `PyPi` | `builtins.fetchurl { name = "source"; url; sha256; }` | `source` |
| npins `Git` with `url: null` (plain git) or `submodules: true` | `builtins.fetchGit { url = repository.url; rev; narHash; name; }` | `<repo>-<rev7>` |
| npins v3–v7 `PyPi` | `builtins.fetchurl { url; sha256; }` | the URL's base name |
| npins `Container` | `pkgs.dockerTools.pullImage` | – (needs nixpkgs, a derivation) |
| niv `tarball` (`builtin` true/absent) | `builtins.fetchTarball { name; url; sha256; }` | `sanitizeName name + "-src"` |
| niv `file` (`builtin` true/absent) | `builtins.fetchurl { name; url; sha256; }` | `sanitizeName name + "-src"` |
| niv `builtin = false` | `pkgs.fetchzip` / `pkgs.fetchurl` | – (a derivation) |
| niv `git` | `builtins.fetchGit { url = repo; rev; ref; }` | – (no hash) |
| niv `local` | the path itself | – |

niv's `sanitizeName`: strip leading dots, replace every run of characters outside `[A-Za-z0-9+._?=-]` with `-`.

## Gate rules for pins

All decided statically from `sources.json` (`nixsast_discovery::pins`), read like `flake.lock`: a regular file inside the repository (a symlink only when its target stays inside), at most 8 MiB.

**Skipped (maintainer decision 2026-12-30, [ADR-0013](../../decisions/0013-non-flake-evaluation.md)):** a pin with any of the problems below is not fetched, not bound and not in `allowed-uris`, and gets a note with its class; the other pins are evaluated. Code that uses it fails as `missing-pin` (its fetch is refused by restricted mode, or its `<name>` lookup is unbound), never by fetching it. Only the pin file's own problems (marked *file*) reject the repository (`gate-rejected:malformed-pins`). Flakes keep the whole-repository rule.

| Problem | Class |
|---|---|
| *file:* `sources.json` not valid JSON, not an object, unsupported npins `version` (supported: 3–8), more than 1000 pins, not a regular file inside the repository, over 8 MiB | `malformed-pins` (rejects the repository) |
| a pin name outside `[A-Za-z0-9._+-]` (1–128 characters, not starting with `.`) | `malformed-pins` |
| no hash, or not a sha256 (`sha256-<base64>` SRI, 52 nix32 or 64 hex characters) | `unhashed-pin` |
| a URL that is not `https://`, with user info, an IP literal or a custom port | `scheme-not-allowed` / `url-not-allowed` |
| a host outside the allowlist (`--allow-input-host` extends it, as for flakes) | `host-not-allowed` |
| whitespace or control characters in a URL (`allowed-uris` is space-separated: a URL with a space would allow a second prefix) | `url-not-allowed` |
| `submodules: true`, `lfs` | `submodules` / `lfs` |
| niv `local` or a `file://` / path URL | `path-escape` |
| niv `git` (no hash) | `unhashed-pin` |
| an unknown pin type | `input-type` |

**Not pre-fetched, with a note (the pin is safe but its loader cannot be served offline):** npins plain-git pins (`url: null`; their `repository.url` must still pass the URL rules), v3–v7 `PyPi`, `Container`, niv `builtin = false`. Measured: `builtins.fetchGit` with a valid `narHash` path in the store still tries to fetch (`Failed to fetch git repository`), so pre-fetching a git pin would not help. Evaluation that uses such a pin fails offline (`restrict_eval`, the URI is not allowed) and is reported like any other failure.

## Pre-fetch

`nixsast_eval::nonflake::prefetch_pins` (same structure as the flake pre-fetch, `architecture.md` §4.3 step 2):

1. One pure `nix eval --json` in the network sandbox (no repository bound, `PREFETCH_FLAGS`, `--store local?root=/job`, `pasta` when available) of
   `builtins.mapAttrs (_: p: if p.unpack then builtins.fetchTarball { inherit (p) name url sha256; } else builtins.fetchurl { inherit (p) name url sha256; }) (builtins.fromJSON "<our JSON>")`,
   split into runs below the argument limit like the flake fetch. Nix verifies every hash; a mismatch is `hash-mismatch`. The size watchdog, the post-run size check, `RLIMIT_FSIZE` (the job-store cap, `--prefetch-store-cap`), the cgroup memory cap and the budget clamp apply unchanged.
2. Every returned path must be a store path whose name is the expected store name and which exists in the job store (`bad-output` otherwise).
3. The repository is copied into the job store offline, as for flakes (tracked files only for a git work tree).
4. The result is an ordinary `Prefetched`: `flake` is the root copy, `overrides` maps each pin name to its store path (so provenance classifies pin files as `third_party_module` with the pin name, and a pin that holds `nixos/modules` as nixpkgs, G32), plus a `non_flake` part with the lookup paths and allowed URIs.

## Entry points

From the source pass, never by evaluating to find them:

1. **`hive.nix` at the root**: a colmena hive ([colmena-targets.md](colmena-targets.md)); its nodes are the targets.
2. **NixOS configuration files**: every `configuration.nix`, and every other `.nix` file that binds `system.stateVersion`, unless another file of the repository imports it (`imports = [ ./… ]`, the source pass's import list) or it is `hive.nix`/`default.nix` of a pin directory. `system.stateVersion` marks a machine configuration (set once per host); without the import exclusion a shared module would be evaluated alone and report nixpkgs defaults that the real hosts override.
3. **Not in this slice (proposed next):** `default.nix` that evaluates to an attribute set of systems (`{ web = import <nixpkgs/nixos> { configuration = ./web; }; }`): listed by evaluating `builtins.attrNames` of it in the offline sandbox and keeping values with `config` and `options`; target `default.nix#<attr>`.

A NixOS file target is evaluated as `nixos-rebuild` would with `NIXOS_CONFIG` set, through nixpkgs' own entry point `[V]` (`nixos/default.nix` at `a70507a5bf7d`): `import <nixpkgs/nixos> { configuration = <nixsast-root> + "/<file>"; }`, which calls `nixos/lib/eval-config.nix { system = builtins.currentSystem; modules = [ configuration ]; }` (`nixpkgs.system` is only a `mkDefault`, so a host's `nixpkgs.hostPlatform` wins). The entry file's path is NixSAST's discovery output, restricted to `[A-Za-z0-9._+@/-]` without `..`, and passed as an escaped Nix string.

## `<nixpkgs>` and other lookup paths

| Lookup | Bound to |
|---|---|
| every pin name (`<home-manager>`, `<agenix>`, …) | its pre-fetched store path (`-I <name>=/nix/store/…`) |
| `<nixpkgs>` | the pin named `nixpkgs`; else the only pin whose tree has `nixos/lib/eval-config.nix`; else unbound |
| `<nixos-config>` | the target's entry file |
| `<nixsast-root>` | the root copy (NixSAST's own name, for the wrapper expression) |
| anything else, `NIX_PATH`, the host's channels | nothing: `--option nix-path ""`, so `builtins.nixPath` holds only the bindings above (measured: with `nix-path ""` a `NIX_PATH` in the environment is ignored) |

An unbound lookup fails as `lookup-path` (new code, from `was not found in the Nix search path`), so a channel-only repository mistaken for a pinned one is visible, not `other`.

## Evaluation flags ("pure-ish")

`SAFE_EVAL_FLAGS` with one change, `pure-eval false`, plus `--option nix-path ""`, the `-I` bindings, `allowed-uris` = the pin URLs (space-separated, exact), and the `flakes` experimental feature off (`experimental-features = nix-command`): with `pure-eval` off, `builtins.getFlake` accepts unlocked references and, measured, tried to read `path:/etc` past restricted mode's path check, so it must not exist ([ADR-0013](../../decisions/0013-non-flake-evaluation.md) threat analysis). Measured on Nix 2.34.9 with NixSAST's own synthetic data in a scratch store (`[V]`, 2026-12-29):

| Check | Result |
|---|---|
| `fetchTarball { url; sha256; }`, path already valid, `allowed-uris ""` | `access to URI '…' is forbidden in restricted mode`: the URI check comes before the store lookup |
| same, `allowed-uris` = that URL (SRI or nix32 hash, with or without a `name`) | the valid store path, no download |
| same with `pure-eval true` | also works (kept off only for `currentSystem` and lookups) |
| `fetchurl { name; url; sha256; }`, path valid, URL allowed | the valid store path |
| an allowed URL with a different hash | Nix tries to download (`unable to download …`): only the sandbox's missing network stops it, which is why `allowed-uris` is never the sole guard |
| `builtins.fetchGit { url; rev; narHash; }`, path valid | still fetches: git pins are not served |
| `-I nixpkgs=<store path>` then `import <nixpkgs>` | works under `restrict-eval` |
| a store path literal not bound by `-I` | `access to absolute path … is forbidden in restricted mode` |
| `builtins.getEnv "FOO"` / `builtins.currentSystem` (`pure-eval false`, `restrict-eval true`) | `""` / `"x86_64-linux"` |

So with `pure-eval` off, restricted mode still blanks the environment and confines file access to the bound store paths, the network is absent (bwrap without a network namespace), IFD is off, and `--offline --read-only` as before. What `pure-eval false` adds is `builtins.currentSystem`, `builtins.currentTime` and lookup paths, none of which reach outside the sandbox. Evaluations reuse the read-only job store (the pins are valid paths in its database), with the store-write retry and S3-9 cap unchanged.

## Target naming

- `configuration.nix`, `hosts/web/configuration.nix`: the entry file, repository-relative. A repository has either flake targets or non-flake targets, so the names cannot collide; a source finding's target is also its file, which is intended (a waiver on a file covers both legs).
- `hive.nix#<node>`: a colmena node of the root hive (`<node>` quoted like other attribute segments when needed).
- Sub-targets (`<target>/home-manager.users.<user>`) are split at the last `/home-manager.users.` instead of the first `/` (main.rs, at integration). `nixsast.toml` `[profiles.targets."hosts/web/configuration.nix"]` works as is (the config schema only requires a `.` in the name).

## S3-8 and limits

- The pins pre-fetch is the pre-fetch: under `--prefetch-timeout`, the job-store cap and the `--eval-budget` clamp.
- One target per entry file or hive node, counted against `--max-eval-targets` after the flake target kinds (a repository has either), in name order.
- Bisection, timeouts, memory and store-write caps per target as for flakes.

## Failure codes

| Stage / code | Meaning |
|---|---|
| `prefetch` / `gate-rejected:channel-only` | no `flake.nix` and no `npins/sources.json` / `nix/sources.json` (replaces `not-a-flake` for these) |
| `prefetch` / `gate-rejected:malformed-pins` | the pin file itself is unusable |
| (note) `<file>: pin <name> skipped: <reason>` | a pin the gate refused; its class (`unhashed-pin`, `host-not-allowed`, …) is in the reason |
| `eval` / `missing-pin` | code used a skipped or not-fetched pin: its fetch was refused or its lookup is unbound |
| `prefetch` / `hash-mismatch`, `size-cap`, `timeout`, `private_or_unreachable`, `eval-budget` | as for flake inputs |
| `eval` / `lookup-path` | a `<name>` lookup that is no pin at all |
| `eval` / `no-entry` (on `.`) | pins pass, but no entry point was found (no `hive.nix`, no configuration file): nothing to evaluate |

## Tests

- Unit (`nixsast_discovery::pins`): npins v3/v7/v8 and niv parsing; adversarial pins: missing hash, a short or non-sha256 hash, a disallowed host, an IP literal, `http://`, `ssh://`/`git+ssh://`, a `file://` URL, a niv `local` path, a URL with a space or newline, submodules, an unknown type, a 9 MiB `sources.json`, `sources.json` as a symlink to a file outside the repository or to `/dev/zero`, a directory named `sources.json`, an unsupported version, hostile pin names. Entry discovery: imported modules and `stateVersion`.
- Unit (`nixsast_eval::nonflake`): the pre-fetch expression and the eval arguments (`allowed-uris` exactly the URLs, `nix-path ""`, no `pure-eval true`).
- Sandboxed (`NIXSAST_NET_TESTS=1`): the synthetic repro [`repros/npins-config`](../../../experiments/M1.9-public-dogfood/repros/npins-config) pins the fixture nixpkgs `a70507a5bf7d` from GitHub with its NAR hash; its own minimal loader (`npins/default.nix`) calls `fetchTarball`; a `configuration.nix` and a `hive.nix` node are evaluated through the extractor; a pin with a wrong hash fails the pre-fetch as `hash-mismatch`; a config that uses an unpinned `fetchTarball` fails as `restrict_eval`; the leak and secret canaries run on its output.
