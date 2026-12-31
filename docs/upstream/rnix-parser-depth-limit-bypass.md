# Draft: rnix depth-limit bypass

**Repository:** `NixOS/rnix-parser` · **Type:** issue · **Status:** draft, not filed

---

**Title:** Stack overflow (process abort) on deep lists, `or` defaults, unary `-`/`!` and right-associative operators: these paths bypass the 512 recursion limit

**Body:**

`parse_expr` stops at depth 512 with `RecursionLimitExceeded`, which protects parentheses, attribute sets, `let`, `with`, `assert`, `if`, lambdas and string interpolation. Several other paths recurse **without** going through that counter, judging by the 0.15.1 source:

| Path | Construct |
|---|---|
| `parse_simple` | list elements `[ [ … ] ]`, `.. or <default>` |
| `parse_negate` | `- - - … x` |
| `parse_invert` | `! ! ! … x` |
| `parse_right_assoc` | `++`, `//`, `->`, `<\|` chains |

Deep input through these paths overflows the stack. A Rust stack overflow can't be caught and aborts the whole process, so a small file can crash any tool that parses untrusted Nix with rnix: formatters, linters, language servers and CI bots.

**Reproducer:**

```rust
// rnix = "=0.15.1"
fn main() {
    let n: usize = std::env::args().nth(1).and_then(|s| s.parse().ok()).unwrap_or(20_000);
    let src = format!("{}1{}", "[".repeat(n), "]".repeat(n));
    std::thread::Builder::new()
        .stack_size(2 << 20) // Rust's default for spawned threads
        .spawn(move || {
            let parse = rnix::Root::parse(&src);
            println!("n={n}: parsed, {} error(s)", parse.errors().len());
        })
        .unwrap()
        .join()
        .unwrap();
}
```

**Output** (release, x86_64-linux, rustc 1.99.1, rowan 0.17.0):

```
$ ./rnix_nested_list 5000
n=5000: parsed, 0 error(s)
$ ./rnix_nested_list 20000
fatal runtime error: stack overflow, aborting      (exit 134, SIGABRT)
```

**Measured thresholds.** These are the deepest inputs that still parse on a 2 MiB thread, in release builds; the 8 MiB main thread survives about 4× deeper.

| Construct | Levels | Approx. file size |
|---|---|---|
| `[[[ … ]]]` | 11,872 | 24 KB |
| `a.b or a.b or … a` | 11,873 | 83 KB |
| `- - - … 1` | 16,324 | 33 KB |
| `!!! … true` | 32,649 | 33 KB |
| `a ++ a ++ …` (same for `//`, `->`, `<\|`) | 32,652 | 160 KB |

**Expected:** the same `RecursionLimitExceeded` error that other nested constructs produce.

**Suggested fix:** route these recursion points through the depth counter used in `parse_expr`, incrementing before the recursive call and decrementing after. Alternatively, parse the unary and right-associative chains iteratively.

**Related:**
- Possibly related: #119, "avoid stack overflow" (closed, 2022).
- rowan has two separate problems that rnix users also hit: a recursive drop that overflows after a successful parse of a long `1 + 1 + …` chain, and quadratic build time for deep nesting. Both are filed against rowan: <links>.
