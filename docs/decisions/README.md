# Decisions (ADRs)

Architecture Decision Records capture *what* we decided and *why*. Research reports recommend; ADRs decide. Only the maintainer moves an ADR to `accepted`.

- Use the [ADR template](../templates/adr.md).
- File name: `NNNN-kebab-title.md`, numbered sequentially and never reused.
- Never rewrite an accepted ADR. Supersede it with a new one and update both statuses.

| ADR | Title | Status | Date |
|---|---|---|---|
| [0001](0001-project-direction.md) | Project direction | accepted | 2026-12-26 |
| [0002](0002-surface-priority-order.md) | Surface priority order | accepted | 2026-12-26 |
| [0003](0003-rule-engine.md) | Rule engine and rule language | accepted | 2026-12-26 |
| [0004](0004-implementation-stack.md) | Implementation stack and distribution | accepted | 2026-12-26 |
| [0005](0005-license.md) | Open-source license and governance | accepted | 2026-12-26 |
| [0006](0006-analysis-architecture.md) | Hybrid analysis architecture and safe-evaluation trust model | accepted | 2026-12-27 |
| [0007](0007-output-formats-and-integrations.md) | Output formats and integrations | accepted | 2026-12-27 |
| [0008](0008-incomplete-evaluation-exit-code.md) | Exit code 3 covers failed evaluation and explicitly requested evaluation that was skipped | accepted | 2026-12-27 |
| [0009](0009-source-literal-fallback.md) | Opt-in source-literal fallback for eval rules when nothing is evaluated | accepted | 2026-12-28 |
| [0010](0010-prefetch-and-gate-refinements.md) | Pre-fetch without flake resolution, and unhashed fetchers as findings rather than gate rejections | accepted; decision 3's `2 GiB` cap superseded by [0012](0012-prefetch-store-cap.md) | 2026-12-28 |
| [0012](0012-prefetch-store-cap.md) | Pre-fetch job-store cap of 4 GiB, settable with `--prefetch-store-cap` (supersedes 0010 decision 3 in part) | accepted | 2026-12-30 |
| [0013](0013-non-flake-evaluation.md) | Sandboxed evaluation of non-flake configurations pinned with npins or niv, with `pure-eval` off (non-flake targets only; refines 0006 §2) | accepted | 2026-12-30 |
