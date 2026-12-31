# Draft: rnix `Str::parts` panics on unterminated strings

**Repository:** `NixOS/rnix-parser` · **Type:** pull request · **Status:** open as [NixOS/rnix-parser#207](https://github.com/NixOS/rnix-parser/pull/207) (2026-12-28), under the maintainer's 2026-12-27 authorization for upstream fix pull requests. The pull request is authoritative; this is the original write-up.

---

**Title:** `ast::Str::parts()` panics (`str_util.rs:19`) when a string contains a `NODE_ERROR`

**Body:**

On rnix 0.15.1, `Str::parts()` and `Str::normalized_parts()` panic on several kinds of malformed input. The panic is `assertion 'left == right' failed: left: NODE_ERROR, right: NODE_INTERPOL` at `src/ast/str_util.rs:19`. Parsing succeeds and returns errors as expected. The panic happens later, when a consumer reads the string's parts. Any tool that walks string literals (linters, formatters, language servers) crashes on a file a user is still typing.

**Reproducer (rnix only).** The smallest input is 2 bytes, `"\`. Any input below also panics:

```rust
// rnix = "=0.15.1", rowan = "=0.17.0"
use rowan::ast::AstNode;

fn main() {
    for src in ["\"\\", "''''$", "''\n  ''\\", "''a''${", "{ a = \"${b\"; }"] {
        let root = rnix::Root::parse(src).tree();
        for node in root.syntax().descendants() {
            if let Some(s) = rnix::ast::Str::cast(node) {
                let _ = s.normalized_parts(); // panics
            }
        }
    }
}
```

**Why.** In each case the string has no end. The tokenizer emits the rest of the string as one `TOKEN_ERROR`. Examples are a trailing `\` escape in a `"…"` string, a trailing `''$` / `''\` escape in an indented string, and `"; }` after an unterminated inner string. The parser then wraps that token in a `NODE_ERROR`, a child of `NODE_STRING`:

```
NODE_STRING@0..2
  TOKEN_STRING_START@0..1 "\""
  NODE_ERROR@1..2
    TOKEN_ERROR@1..2 "\\"
```

`Str::parts()` assumes every child node is `NODE_INTERPOL` (line 19). It also assumes every non-content token is `TOKEN_STRING_START` or `TOKEN_STRING_END` (line 15).

**Suggested fix.** Skip what is not a string part instead of asserting on it:

```rust
NodeOrToken::Token(_) => None,
NodeOrToken::Node(node) => ast::Interpol::cast(node).map(InterpolPart::Interpolation),
```

A `debug_assert!` that still lets `NODE_ERROR` through would keep the invariant visible for valid input.

---

## Notes for NixSAST

- **Found by:** held-out calibration (`experiments/M1.8-calibration`). A real repository file aborted the whole scan with exit 2. The patterns above are synthetic reproductions; no held-out file was copied.
- **Verified** `[V]` on 2026-12-28 with rnix 0.15.1, rowan 0.17.0, rustc 1.99.1, x86_64-linux. An rnix-only test tried 30 malformed-string candidates: 13 panic. The five trees dumped for inspection each have a `NODE_ERROR` inside `NODE_STRING`.
- **Upstream state** `[V]` (2026-12-28): `master` at `2be2510` (v0.15.1) still has both assertions. Open #203 rewrites `normalized_parts` in the same file but not `parts()`. No existing issue or pull request was found (`gh search` for `str_util`, `Str::parts`, `NODE_ERROR`).
- **Fix as filed:** skip non-part children (`Token(_) => None`, `Interpol::cast(node).map(..)`) and add a regression test with six inputs; the test panics without the change. The string parts of all 45,714 `.nix` files in nixpkgs `a70507a5bf7d` (1,012,373 strings) hash identically before and after.
- **Mitigation in NixSAST:** `nixsast_syntax::isolate_panic` wraps every file's parse and analysis in the CLI source pass, the eval snapshot's `flake.nix` parse, and the LSP. A panic skips that file with the note `parser error (internal), file skipped`, and the scan goes on. Regression tests:
  - `malformed_strings_never_abort` (`crates/nixsast-syntax/src/lib.rs`);
  - `parser_panics_skip_only_that_file` (`crates/nixsast-cli/tests/contract.rs`);
  - `parser_panics_skip_the_document` (`crates/nixsast-lsp/src/analysis.rs`).
- **When fixed upstream:** bump rnix. Keep the isolation anyway: it protects against parser bugs we haven't found yet.
