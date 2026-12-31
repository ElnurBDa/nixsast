---
id: ADR-0013
title: Sandboxed evaluation of non-flake configurations pinned with npins or niv, with pure-eval off
status: accepted
date: 2026-12-30
deciders: maintainer
---

# ADR-0013: Sandboxed evaluation of non-flake configurations pinned with npins or niv, with `pure-eval` off

> **Accepted by the maintainer on 2026-12-30**, for non-flake targets only: `restrict-eval`, offline, IFD off, no network and the `bwrap` sandbox all stay on; `<…>` lookups bind only to pre-fetched, hash-pinned pins, and the Nix search path is emptied. The maintainer also decided that a pin failing the gate is **skipped** (decision 1 below), not a reason to reject the repository. The ADR was filed as `proposed` on the same day. It refines [ADR-0006](0006-analysis-architecture.md) §2 (the gate's "reject non-flakes" and the mandatory `pure-eval true`) for non-flake targets only. Flake evaluation is unchanged. Design: [proposals/non-flake-targets.md](../design/proposals/non-flake-targets.md). Scans evaluate non-flake targets once the `eval_pass` integration lands (after WP-2).

## Context

- ADR-0006 §2 rejects non-flake repositories at the gate and makes `--option pure-eval true` one of the mandatory evaluation flags that "cannot be relaxed" ([architecture.md](../design/architecture.md) §4.3 step 3). architecture.md §4.1 (a) already foresaw an exception ("unless non-flake pinned mode explicitly enabled"), and its open question 2 asked whether to support pinned `-I nixpkgs=/nix/store/…` evaluation.
- Public dogfooding round 3: 5 of 54 repositories are not flakes, so nothing was evaluated. One (Freifunk-Rhein-Neckar) pins its inputs with npins and deploys with a colmena `hive.nix`; others in rounds 1–4 pin with npins (v3, v7, v8) or niv. Channel-only configurations cannot be evaluated reproducibly and stay out of scope.
- Non-flake code cannot run under `pure-eval`: nixpkgs' `import nixpkgs { }` and `nixos/default.nix` default `system` to `builtins.currentSystem`, which pure mode removes, and configurations use `<nixpkgs>` / `<home-manager>` lookups, which pure mode refuses. A non-flake repository also has no `flake.lock` for `--override-input`.
- The pin loaders (`npins/default.nix`, niv's `nix/sources.nix`) call `builtins.fetchTarball` / `fetchurl` / `fetchGit` at evaluation time. They are untrusted code and must never run with network.

## Decision

For a repository without `flake.nix` whose `npins/sources.json` or `nix/sources.json` passes the gate:

1. **Pins are data, gated like flake inputs** (`nixsast_discovery::pins`): read as JSON, never by evaluating the loader; `https` only, an allowlisted host (operators extend it with `--allow-input-host`), no IP literal, port or user info, no whitespace, control or non-ASCII character in the URL, a sha256 hash, no submodules or LFS, no local, `file://` or path pins, plain pin names, at most 1000 pins. **A pin that fails these checks is skipped**, with a note and a gate reason per pin (maintainer decision 2026-12-30): it is never fetched, never bound as a lookup path and never in `allowed-uris`, and the other pins are evaluated. Code that uses a skipped pin fails as a classified error (`missing-pin`: the loader's fetch of its URL is refused by restricted mode, or its `<name>` lookup is unbound), never by fetching it. Only problems with the pin file itself reject the repository (not JSON, an unsupported version, more than 1000 pins, not a regular file inside the repository, larger than 8 MiB). Flakes keep the whole-repository rule. A repository with neither `flake.nix` nor pins is `gate-rejected:channel-only`.
2. **Pre-fetch with NixSAST's own expression** (`builtins.fetchTarball` / `fetchurl { name; url; sha256; }` per pin, under the store name the loader uses) through the existing network path: the network sandbox without the repository, the `pasta` namespace, the job-store cap ([ADR-0012](0012-prefetch-store-cap.md)), the size watchdog and the scan budget. Then the offline root copy, as for flakes.
3. **Evaluation stays in the offline `bwrap` sandbox** with every mandatory flag of ADR-0006 except one:
   - `--option pure-eval false`;
   - kept: `--offline --read-only --no-write-lock-file`, `restrict-eval true`, `allow-import-from-derivation false`, `accept-flake-config false`, `allow-unsafe-native-code-during-evaluation false`, `builders ""`, `substituters ""`, `max-call-depth 2000`, `eval-cache false`, the pre-hashed read-only job store, the store-write retry under the S3-9 cap, cgroup / CPU / file-size limits, seccomp, no network, never as root, never retried outside the sandbox;
   - added: `--option nix-path ""` and an explicit `-I` for each pre-fetched pin by name, `<nixpkgs>` (the pin named `nixpkgs`, else the only pin with `nixos/lib/eval-config.nix`) and NixSAST's own `<nixsast-root>` (the root copy); for a NixOS file target also `<nixos-config>`;
   - `allowed-uris` = exactly the gate-approved pin URLs (instead of `""`), so the loader's own `fetchTarball` of a pinned URL finds the pre-fetched path;
   - the `flakes` experimental feature is **off** (`experimental-features = nix-command`), so `builtins.getFlake` and `builtins.fetchTree` are unavailable.
4. **What is evaluated is NixSAST's expression**, not a repository file chosen by the repository: `import <nixpkgs/nixos> { configuration = <nixsast-root> + "/<file>"; }` for a configuration file the source pass found, or NixSAST's colmena hive evaluator on `import (<nixsast-root> + "/hive.nix")`. Entry paths are limited to `[A-Za-z0-9._+@/-]` without `..` and passed as escaped strings.
5. Accepted on 2026-12-30: the integration is enabled when it lands in `eval_pass`.

## Threat analysis

What `pure-eval true` provides over `restrict-eval true` alone, and how each capability is handled with it off. Behaviour measured on Nix 2.34.9 with NixSAST's own synthetic data in a scratch store (2026-12-29 / 2026-12-30), plus the sandboxed tests in `crates/nixsast-eval/tests/targets.rs`. `[I]` marks reasoning that was not measured.

| Capability with `pure-eval` off | Risk | Handling | Evidence |
|---|---|---|---|
| Reading files outside the store (`import /etc/passwd`, `readFile`, `readDir /etc`) | host file disclosure | `restrict-eval` refuses every path outside the `-I` bindings and fetched store paths ("access to absolute path … is forbidden in restricted mode"); the sandbox has no host `/etc`, `/home` or host store anyway | measured: refused; `pathExists /etc/passwd` is `false`; `readDir /.` lists only `nix`, the way to the allowed store paths |
| Choosing the search path (`let __nixPath = [ { prefix = "x"; path = "/etc"; } ]; in <x/passwd>`, `builtins.findFile` with an own list) | lookups pointed at host paths | the resolved path is still checked by restricted mode | measured: refused |
| `NIX_PATH` / `nix-path` from the host | host channels reach the evaluation | `--option nix-path ""` (a `NIX_PATH` in the environment is ignored with it) and a sandbox environment set by NixSAST | measured: `builtins.nixPath` holds only the `-I` bindings |
| `builtins.getEnv` | environment disclosure | restricted mode returns `""` | measured: `getEnv "PATH"` = `""` |
| `builtins.currentSystem`, `currentTime` | nondeterminism, the host's system string | accepted: needed by `import nixpkgs { }`; the system string (`x86_64-linux`) is not secret | measured |
| Fetchers without a hash (`fetchTarball "https://…"`, `fetchurl`) | network access, SSRF | the URI must be in `allowed-uris` (only the pinned URLs), and the sandbox has no network | measured: "access to URI … is forbidden in restricted mode" |
| A pin the gate skipped (disallowed host, no hash, `file://`, …) used by the loader | fetching an unapproved source | not pre-fetched, not in `allowed-uris`, not bound: its fetch is refused before any download and its lookup is unbound, both reported as `missing-pin` | sandboxed test |
| A pinned URL with a different hash | a fresh download of an allowed URL | Nix does try to download it, so `allowed-uris` alone is not the guard: the sandbox's missing network is (`unable to download`, classified `private_or_unreachable`) | measured, sandboxed test |
| `builtins.getFlake` with unlocked references (`github:…`, `path:/etc`) | resolution and fetching from an untrusted reference; with flakes on it attempted to read `/etc` past restricted mode's path check | the `flakes` feature is off, so `getFlake` and `fetchTree` do not exist or refuse (`experimental Nix feature 'flakes' is disabled`, classified `restrict_eval`; `fetchTree` is `missing_attr`) | measured both ways; sandboxed test |
| `builtins.fetchGit` / `fetchTree` of local paths (`file:///etc`) | local repository reads | refused by `allowed-uris` (`git+file:///etc …` is not allowed); `fetchTree` is unavailable | measured |
| `builtins.storePath` | access to store paths outside the evaluation's inputs | the path must be valid in the job store's database, which holds only the root copy and the pins (Nix's own closure, bound into the sandbox, is not in it) | measured: "path … is not valid" |
| Import from derivation | build-time code execution | `allow-import-from-derivation false`, `--read-only`, no builders | measured: refused |
| `builtins.exec` | native code | `allow-unsafe-native-code-during-evaluation false` | measured: not available |
| Resource exhaustion | DoS of the host | unchanged per-run timeout, cgroup memory and tasks, CPU and file-size limits, store-write cap, scan budget | unchanged |
| A hostile loader or configuration | arbitrary Nix code in the repository | evaluated only inside the sandbox above, as flake code is today; nothing it evaluates to leaves except through the extractor's redaction | unchanged trust model |

Residual risk:

- The analysis covers Nix 2.34.9. The version gate also admits 2.35.x ≥ 2.35.3, 2.31.x ≥ 2.31.6, 2.30.x ≥ 2.30.6 and 2.28.x ≥ 2.28.8, which were not measured `[I]`. Acceptance should come with the same checks on 2.35.3: the sandboxed test `npins_config_and_hive_evaluate_offline` asserts every row above on whichever evaluator the suite runs with, so running the suite under 2.35.3 is that check.
- `pure-eval` was a second, independent layer behind `restrict-eval` for file access; with it off, restricted mode plus the `bwrap` filesystem view are the two layers left. A restricted-mode bypass in Nix would expose only what the sandbox binds: Nix's closure, the job store (the repository copy and its pins) and tmpfs.
- Evaluation is no longer reproducible across machines in the strict pure sense (`currentSystem`, `currentTime`), which matters for results, not for safety.

## Consequences

- Pinned non-flake repositories (npins, niv) and their colmena `hive.nix` are evaluated instead of falling back to source-only. Expected coverage gain is small (1 of the 5 round-3 non-flake repositories has npins); channel-only, flake-compat-over-a-lock and unhashed `fetchGit` repositories stay source-only.
- `SAFE_EVAL_FLAGS` stays as it is for flakes; the non-flake variant is a separate, tested flag set (`nixsast_eval::nonflake::eval_args`).
- New failure codes: `gate-rejected:channel-only` and `…:malformed-pins` (the pin file), `eval:missing-pin` (code that uses a skipped or not-fetched pin), `eval:lookup-path` (an unbound `<name>` that is no pin at all). Skipped pins are notes with their gate class (`unhashed-pin`, `host-not-allowed`, …), not `eval_errors`.
- `--mode trusted-eval` does not cover non-flake repositories in this slice.

## Alternatives considered

- **Keep `pure-eval true` and rewrite the configuration into a flake.** Rejected: generating a `flake.nix` around untrusted files changes what is evaluated, and `<nixpkgs>` and `currentSystem` would still fail inside it.
- **Patch the pin loader** (replace `npins/default.nix` by NixSAST's own mapping to store paths). Not chosen: it changes repository files (provenance lines), and every hand-written loader would need its own patch. Serving the loader's own fetches from the pre-fetched paths works for any loader that calls the builtin fetchers with the pinned URL and hash.
- **Evaluate the loader with network to pre-fetch.** Rejected: untrusted code with network is exactly what ADR-0010 removed for flakes.
- **Leave non-flake repositories source-only.** The current behaviour, and the outcome if this ADR is rejected; the opt-in source-literal fallback (ADR-0009) still applies to them.

## Related

- [ADR-0006](0006-analysis-architecture.md) §2 (refined for non-flake targets if accepted), [ADR-0010](0010-prefetch-and-gate-refinements.md) (pre-fetch without resolving untrusted code), [ADR-0012](0012-prefetch-store-cap.md) (job-store cap)
- [proposals/non-flake-targets.md](../design/proposals/non-flake-targets.md), [proposals/colmena-targets.md](../design/proposals/colmena-targets.md), [architecture.md](../design/architecture.md) §4.3
