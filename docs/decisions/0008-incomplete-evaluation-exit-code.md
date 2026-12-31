---
id: ADR-0008
title: Exit code 3 covers failed evaluation and explicitly requested evaluation that was skipped
status: accepted
date: 2026-12-27
deciders: maintainer
---

# ADR-0008: Exit code 3 covers failed evaluation and explicitly requested evaluation that was skipped

> **Accepted by the maintainer on 2026-12-29.**
>
> The maintainer chose this option on 2026-12-27, when the spec audit raised it (gap `C4`). It is filed as `proposed` because only the maintainer accepts ADRs. Accepting it refines [ADR-0007](0007-output-formats-and-integrations.md) §1 and [finding-model.md](../design/finding-model.md) §9.2. It does not replace them.

## Context

ADR-0007 §1 and finding-model §9.2 define exit `3` as "partial eval / unreadable option(s)" under `--eval-errors=fail`. The specs leave three other cases open:

| Case | Example | Behaviour before this ADR |
|---|---|---|
| Evaluation **partial** | One option is isolated by bisection with an uncatchable type error. One host's extraction fails while others succeed. | Exit `3` |
| Evaluation **failed** | Pre-fetch times out, a private input is unreachable, OOM, every host fails | Exit `3` (not covered by the spec text) |
| Evaluation **skipped** | No `bwrap`, macOS, the root refusal, or a gate rejection (allowlist, missing lock, unhashed fetcher) | Exit `0`/`1`, with only a note |

ADR-0006 requires that "skipped eval rules never appear as a clean scan", but it doesn't say how. With a skip that exits normally, a CI job that relies on eval rules can pass while checking only source rules. With a skip that always exits `3`, every macOS user and every runner without user namespaces fails by default.

## Decision

Under `--eval-errors=fail` (the default):

1. **Partial or failed evaluation exits `3`.** Every evaluation that ran but didn't fully succeed is incomplete. `eval_status` is `partial` or `failed`, and `eval_errors[]` names the stage and code.
2. **A skipped evaluation exits `3` only when `--mode sandboxed-eval` was passed explicitly** on the command line (or set in `nixsast.toml`). A job that asks for evaluation fails closed.
3. **A skipped evaluation under the default mode** (no `--mode`) exits `0`/`1` as findings dictate. It must still be visible:
   - `eval_status: "skipped"`;
   - a structured `eval_errors[]` entry with `fell_back_to_source_only: true` and the reason code;
   - SARIF `invocations[0].executionSuccessful: false`, so forges don't close eval-rule alerts as fixed.
4. `--exit-zero` still overrides everything (GitLab report ingestion), and `--eval-errors=warn` drops 1 and 2 to `0`/`1` while keeping the SARIF flag.
5. `--mode source-only` never evaluates and never exits `3`.

## Consequences

- CI that opts into evaluation (`--mode sandboxed-eval`) can't pass silently on a broken sandbox, a gate change, or a flaky network.
- Local and default runs on macOS or restricted runners keep working. They report the skip in every output format.
- The `nixsast-eval` pre-commit hook passes `--mode sandboxed-eval`. It therefore fails when offline, which suits a `pre-push` or `manual` stage. Users who want best effort can add `--eval-errors=warn`.
- finding-model §9.2 needs a row for "failed" and a note for "skipped". The CLI needs to know whether `--mode` was given explicitly (clap value source, or a config key).

## Alternatives considered

- **Exit `3` for partial or failed evaluation only; skips always exit `0`/`1`.** This was rejected because a CI job that explicitly requests evaluation could still pass on a broken sandbox.
- **Exit `3` for partial evaluation only (the literal spec text).** Rejected because a fully failed evaluation (timeout, OOM, unreachable input) would pass a security gate on source rules alone.
- **Exit `3` for every skip.** Rejected because it breaks macOS and every runner without user namespaces by default, and it contradicts the automatic source-only fallback in ADR-0006 §2.

## Related

- [ADR-0006](0006-analysis-architecture.md) §2 (source-only fallback, never retry unsandboxed)
- [ADR-0007](0007-output-formats-and-integrations.md) §1 (exit codes)
- [finding-model.md](../design/finding-model.md) §9.2
