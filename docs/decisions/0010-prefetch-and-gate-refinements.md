---
id: ADR-0010
title: Pre-fetch without flake resolution, and unhashed fetchers as findings rather than gate rejections
status: accepted
date: 2026-12-28
deciders: maintainer
---

# ADR-0010: Pre-fetch without flake resolution, and unhashed fetchers as findings rather than gate rejections

> **Accepted by the maintainer on 2026-12-29.**
>
> This ADR was filed as `proposed` because only the maintainer accepts ADRs. It records three deviations from the accepted [ADR-0006](0006-analysis-architecture.md) §2 (`sandboxed-eval` bullet) that the implementation made during M1 and that the second spec-conformance audit flagged (gap `G20`). Until now they were recorded only in [architecture.md](../design/architecture.md) §4.3 and in code comments. If it is accepted, it refines ADR-0006 §2 and does not replace it. If it is rejected, the three behaviors must be reverted to ADR-0006's text. ADR-0009 is reserved for the source-only fallback work.

## Context

ADR-0006 §2 specifies the `sandboxed-eval` pipeline as follows:

- a static pre-fetch gate that rejects, among other things, unhashed fetchers;
- a host-side pre-fetch with `nix flake archive --no-write-lock-file` and a NAR-hash check, within a `2 GiB` / `120–240 s` budget;
- offline `nix eval` in `bwrap`.

Implementation and review changed three parts of this:

1. **Unhashed builtin fetchers.** Gating on them skipped evaluation of whole repositories because of files that are never evaluated, such as source fixtures, `shell.nix` nixpkgs pins and nested flakes. It disabled evaluation of NixSAST's own fixture flake and of the Layer 3 rule flake, losing every eval finding there [I]. Evaluation is offline (`--offline`, `restrict-eval`, `allowed-uris ""`), so a fetcher that an evaluated module really uses fails inside the sandbox, where it is visible and isolated by bisection.
2. **`nix flake archive` is an SSRF past the gate.** Security review H1 (2026-12-28) showed that `nix flake archive` first resolves, and therefore fetches, an input that `flake.nix` declares but `flake.lock` lacks, or whose URL differs from the locked one. It does this even with `--no-update-lock-file`, and only then refuses the lock change. The gate checks `flake.lock`, so a hostile `flake.nix` could make the pre-fetch fetch any URL.
3. **The `120–240 s` pre-fetch budget is too small.** It was measured on the Phase 5.3 pilot. On a real NixOS flake with 23 inputs, the maintainer's own configuration scanned locally on 2026-12-27, the sandboxed pre-fetch took `287 s` at about `1.8 MB/s`. It needed a `652 MiB` job directory and peaked at `1.8 GiB` of cgroup memory. Under `240 s` that evaluation would have been skipped. Commit `a987ac3` recorded the measurement when it raised the defaults. Slower links take longer.

## Decision

Refine ADR-0006 §2 as follows. Everything else in ADR-0006 stands.

1. **Unhashed fetchers are findings, not gate rejections.** `NXS-SUP-004` reports them, and the scan adds a note that names them. Evaluation proceeds, offline as always. The other gate rejections are unchanged:
   - a missing lock or a non-flake repository;
   - `http://`, `ssh://` or `git+ssh://` inputs;
   - escaping `path:` and `file:///` inputs;
   - hosts outside the allowlist.
2. **Untrusted pre-fetch never resolves `flake.nix`.** NixSAST parses `flake.lock` itself, gates it, and fetches exactly the gate-approved locked nodes. It does this with one pure `nix eval` of `builtins.fetchTree`, run in `bwrap` with the network shared but no host files bound, not even the repository. `narHash` is mandatory and Nix checks it. The root source is copied into the job store in a separate offline sandbox. The `--override-input` pairs come from NixSAST's walk of the lock graph. A `flake.nix` that disagrees with its lock fails in the offline evaluation as `lock-mismatch`. Regression test: a loopback canary sees zero requests for an unlocked input or a changed input URL.
3. **The pre-fetch budget is `600 s` by default**, configurable with `--prefetch-timeout`, with a `4 GiB` cgroup memory cap. Nix's fetcher cache lives on disk in the job directory: on the sandbox's tmpfs it was charged to the memory cgroup and killed the pre-fetch as `oom`. The `2 GiB` size cap is unchanged (`RLIMIT_FSIZE` plus a job-store watchdog). So are the evaluation limits: `60 s` per evaluation (`--eval-timeout`) and `4 GiB`.

`--mode trusted-eval` stays as ADR-0006 describes it: host `nix`, the user's own repository. Its pre-fetch uses `nix flake archive --no-update-lock-file` on the host, so a scan never resolves an input that is missing from the lock and never rewrites `flake.lock`. Audit `G7` added a test for this.

## Consequences

- A repository with an unrelated `fetchTarball` or `fetchGit` pin is still evaluated. The pin is reported as `NXS-SUP-004` instead of silently costing every eval finding.
- The pre-fetch network surface is limited to what `flake.lock` locks, after the gate. This is stronger than ADR-0006, which ran the pre-fetch on the host.
- **Residual risk:** the fetch sandbox shares the host network namespace, so the host loopback is reachable, and there is no egress proxy. A redirect or DNS rebinding from an allowlisted host to a private address is mitigated only by the allowlist. A separate network namespace (for example `pasta`) is M2 hardening.
- The pre-fetch can take up to `600 s` before evaluation is skipped. CI jobs need a timeout above that.
- [architecture.md](../design/architecture.md) §4.3 and the roadmap (M1.1) describe these behaviors and point here.

## Alternatives considered

- **Keep gating on unhashed fetchers, but only in evaluated files.** Rejected for now: which files an evaluation reads is known only after evaluating. A static import-graph approximation would be wrong both ways.
- **Keep `nix flake archive` and add an egress proxy.** Rejected: the proxy does not exist yet, and resolving `flake.nix` at all puts the untrusted file's URLs, not the gated lock, in charge of fetching.
- **Keep `120–240 s`.** Rejected: a real 23-input flake needed `287 s`, and a skipped evaluation costs every eval finding.

## Related

- [ADR-0006](0006-analysis-architecture.md) §2 (refined), [ADR-0008](0008-incomplete-evaluation-exit-code.md) (what a skipped evaluation exits with)
- [architecture.md](../design/architecture.md) §4.3, M1.3 implementation status table
- [safe-evaluation.md](../research/03-feasibility/safe-evaluation.md), [eval-pilot.md](../research/05-corpus/eval-pilot.md)
