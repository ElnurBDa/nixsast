# Upstream fixes

Bugs NixSAST found in its dependencies. The maintainer authorized fix pull requests to public repositories (2026-12-27); the four below were opened from the maintainer's account. The drafts in this folder are the original write-ups; the pull requests are authoritative.

| Draft | Project | Kind | Status |
|---|---|---|---|
| [rowan-quadratic-node-cache.md](rowan-quadratic-node-cache.md) | `rust-analyzer/rowan` | Pull request: store interned hash | open: [rust-analyzer/rowan#228](https://github.com/rust-analyzer/rowan/pull/228) |
| [rowan-recursive-drop.md](rowan-recursive-drop.md) | `rust-analyzer/rowan` | Pull request: iterative drop | open: [rust-analyzer/rowan#229](https://github.com/rust-analyzer/rowan/pull/229) |
| [rnix-parser-depth-limit-bypass.md](rnix-parser-depth-limit-bypass.md) | `NixOS/rnix-parser` | Pull request: depth limit on all paths | open: [NixOS/rnix-parser#206](https://github.com/NixOS/rnix-parser/pull/206) |
| [rnix-str-util-assertion.md](rnix-str-util-assertion.md) | `NixOS/rnix-parser` | Pull request: `Str::parts` skips error nodes | open: [NixOS/rnix-parser#207](https://github.com/NixOS/rnix-parser/pull/207) (2026-12-28); NixSAST also isolates the panic per file |

## Decisions (maintainer, 2026-12-27)

- **Public bug reports**, not private disclosure. All three are denial-of-service bugs (crash or slowdown on hostile input), with no code execution or data exposure. Neither project has a `SECURITY.md` or GitHub private vulnerability reporting enabled (checked 2026-12-27), so there is no private channel.
- **Rowan quadratic parse:** NixSAST uses unmodified rowan plus a parse-work cap, and offers the fix upstream. It does not carry a patched rowan ([architecture.md](../design/architecture.md) §4.2).

## Miri finding (not filed)

While validating #229 under Miri (nightly 2026-12-25), rowan `master` itself showed aliasing-model reports in existing code: Stacked Borrows flags `Deref for HeaderSlice<H, [T; 0]>` (`src/arc.rs:268`) whenever node children or token text are read (e.g. the existing test `covering_element_skips_zero_width`), and Tree Borrows flags `GreenNodeData::to_owned` → `ThinArc::clone`. #229 adds no new reports under Tree Borrows. This is disclosed in #229; a separate rowan issue is the maintainer's call.

## Suggested order (historical)

1. File the rowan quadratic-hash issue, then open the pull request that references it.
2. File the rowan recursive-drop issue.
3. File the rnix issue, linking both rowan issues (rnix users hit all three).
4. Put the issue URLs into the table above.

## When fixes are released

- **rowan quadratic fix released and rnix picks it up:** bump the dependency and remove the work cap. Keep the pre-parse guard as defense in depth.
- **rowan drop fix or rnix depth fix released:** keep the guard and the 16 MiB threads anyway. They protect against bugs we haven't found yet.

All measurements: [experiments/M0.5-rnix](../../experiments/M0.5-rnix/README.md). The minimal reproducers in each draft were re-run independently on 2026-12-27 (x86_64-linux, rustc 1.99.1, release builds).
