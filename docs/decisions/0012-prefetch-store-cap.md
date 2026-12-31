---
id: ADR-0012
title: Pre-fetch job-store cap of 4 GiB, settable with --prefetch-store-cap
status: accepted
date: 2026-12-30
deciders: maintainer
---

# ADR-0012: Pre-fetch job-store cap of 4 GiB, settable with `--prefetch-store-cap`

> **Accepted: the maintainer's decision of 2026-12-29** (coverage work, "raising the pre-fetch job-store cap (2 GiB → 4 GiB default, with a flag; `nixsast.toml` may only lower it)"), recorded here on 2026-12-30. It supersedes **in part** [ADR-0010](0010-prefetch-and-gate-refinements.md) decision 3: only its sentence "The `2 GiB` size cap is unchanged". Everything else in ADR-0010 stands, and ADR-0010 itself is not edited (the [index](README.md) points here).

## Context

- The pre-fetch fetches a repository's locked inputs and copies the repository into a private job store under a size cap (`PrefetchConfig::max_store_bytes`), enforced by a throttled watchdog and `RLIMIT_FSIZE`. ADR-0006 set it to `2 GiB` from the Phase 5.3 pilot (median job store `661.6 MB`), and ADR-0010 kept it.
- Public dogfooding stopped **5 of 81** repositories at that cap as `prefetch:size-cap`, all with many or large inputs (one with 68): Guekka, ruiiiijiiiiang and tymscar in round 3, kclejeune and wimpysworld in the rounds 1–2 rescan ([experiments/M1.9-public-dogfood/README.md](../../experiments/M1.9-public-dogfood/README.md), round 3, open gap 1). A `size-cap` costs every eval finding of the repository.
- The cap is the only bound on the disk a hostile `flake.lock` can fill during the pre-fetch; the `600 s` timeout bounds it only by bandwidth. So it cannot simply be removed.

## Decision

1. **Default `4 GiB`** (`nixsast_eval::DEFAULT_PREFETCH_STORE_BYTES`, `EvalLimits::DEFAULT.prefetch_store_bytes`).
2. **`--prefetch-store-cap SIZE`** sets it: bytes, or a whole number with a binary `K`, `M`, `G` or `T` unit (optionally `iB`/`B`, any case), at most `1 TiB`.
3. **No unlimited value.** `--prefetch-store-cap 0` is a usage error, and `prefetch_store_cap = 0` a configuration error. This differs on purpose from `--eval-budget` / `--max-eval-targets` (S3-8), where `0` is unlimited: an unlimited time budget still ends with the per-run timeouts, but an unlimited store would let one lock file fill the disk shared with the rest of the host.
4. **`nixsast.toml` `prefetch_store_cap` can only lower it.** The file usually belongs to the scanned repository, which is untrusted in pull-request scans; a value above the command-line (or default) cap is ignored with a note (`nixsast.toml cannot raise --prefetch-store-cap (4GiB)`), as for S3-8. `nixsast config dump` shows `{cli, config, effective}`.
5. **Exceeding it stays `size-cap`** (stage `prefetch`, exit `3`). The 500 ms watchdog is now backed by a size check after every successful pre-fetch run, so a fast run (a local root copy of many small files) cannot finish past the cap unseen.
6. The per-evaluation store-write cap (S3-9, `EvalConfig::max_store_write_bytes`, `2 GiB`) is unchanged and independent: the job store is the overlay's read-only lower layer and is not charged to it.

## Consequences

- Repositories with up to about twice the inputs of before are evaluated. Re-measured on 2026-12-30 ([dogfood write-up](../../experiments/M1.9-public-dogfood/README.md#pre-fetch-cap-re-measure-2026-12-30)): 4 of the 5 repositories now evaluate (25/25 NixOS hosts, 5/8 standalone Home Manager, 3/3 nix-darwin); the fifth (wimpysworld) does not fit in 4 GiB (at 600 s it fails as `prefetch:timeout`; at `--prefetch-timeout 1500` it fills past the cap and fails as `prefetch:size-cap`). The four that fit took 425–478 s to pre-fetch, close to the 600 s default timeout.
- **Disk:** the job directory peaks at the job-store cap plus `2 GiB` per parallel evaluation: `12 GiB` at `--eval-jobs 4` (was `10 GiB`). The job directory is in the host's temporary directory (`TMPDIR`), not in the sandbox's `256 MiB` `/tmp`.
- **Memory on a memory-backed `TMPDIR`:** the job store's pages are then charged to the pre-fetch cgroup (`4 GiB`), so a store close to a cap above that fails as `oom` before `size-cap` `[I]`. The user guide recommends a disk-backed `TMPDIR`.
- Without overlay support, the store-write retry's fresh store copies the inputs it reads into the `3 GiB` sandbox `/tmp`; with more than `3 GiB` of inputs in use that retry fails as `size-cap` `[I]`.
- `--mode trusted-eval` has no job store and ignores the cap.
- Tests: `nixsast-policy` (parsing, `0` refused, lower-only with notes, dump), `nixsast-cli` (flags, `config dump`, `0` as usage and configuration error), sandbox `prefetch_store_cap_is_size_cap` (one 24 MiB file at an 8 MiB cap, 48 MiB of 1 MiB files at 16 MiB, both `size-cap`).

## Alternatives considered

- **Keep `2 GiB`.** Rejected by the maintainer: it stopped 5 of 81 public repositories.
- **`0` as unlimited, like S3-8.** Rejected: see decision 3. An operator who needs more sets a larger explicit value.
- **Let `nixsast.toml` raise it.** Rejected: an untrusted repository must not widen a resource bound (the S3-8 rule).
- **A per-input cap instead of a total.** Not pursued: a lock with many medium inputs defeats it, and the total is what fills the disk.

## Related

- [ADR-0010](0010-prefetch-and-gate-refinements.md) decision 3 (superseded in part), [ADR-0006](0006-analysis-architecture.md) §2
- [architecture.md](../design/architecture.md) §4.3 (Pre-fetch and Resource limits rows), [finding-model.md](../design/finding-model.md) §7.2 and §9.1, [user guide](../user-guide.md#limits-per-scan)
- Security review S3-8 (scan-wide limits), S3-9 (store-write cap)
