# Draft: rowan recursive drop of deep green trees

**Repository:** `rust-analyzer/rowan` · **Type:** issue · **Status:** draft, not filed

---

**Title:** Dropping a deep green tree overflows the stack (recursive `Drop`)

**Body:**

Freeing a green tree recurses once per level. A tree that was built successfully can therefore abort the process when it is dropped: Rust stack overflows can't be caught. On a default 2 MiB thread this happens at about 26,000 levels in release builds and about 5,400 in debug builds.

**Reproducer (rowan only).** Each node has 4 children, which keeps it out of the `NodeCache` and keeps the build linear, so only the drop recurses.

```rust
// rowan = "=0.17.0"
use rowan::{GreenNodeBuilder, SyntaxKind};

fn main() {
    let n: usize = std::env::args().nth(1).and_then(|s| s.parse().ok()).unwrap_or(100_000);
    std::thread::Builder::new()
        .stack_size(2 << 20)
        .spawn(move || {
            let mut b = GreenNodeBuilder::new();
            for _ in 0..n {
                b.start_node(SyntaxKind(1));
                for _ in 0..3 { b.token(SyntaxKind(2), "x"); }
            }
            for _ in 0..n { b.finish_node(); }
            let green = b.finish();
            println!("n={n}: built");
            drop(green);
            println!("n={n}: dropped");
        })
        .unwrap()
        .join()
        .unwrap();
}
```

**Output** (release, x86_64-linux, rustc 1.99.1):

```
$ ./rowan_deep_drop 10000
n=10000: built
n=10000: dropped
$ ./rowan_deep_drop 100000
n=100000: built

thread '<unknown>' has overflowed its stack
fatal runtime error: stack overflow, aborting      (exit 134, SIGABRT)
```

**Real-world trigger:** through `rnix` 0.15.1, a left-associative chain `1 + 1 + … + 1` parses fine at 1,048,576 terms (the parser loops iteratively). Parse plus drop fails above 26,146 terms on a 2 MiB thread. That's a file of about 100 KB, small enough to arrive in a pull request.

**Suggested fix:** an iterative drop. When the last reference to a node goes away, move its child nodes onto a heap-allocated work list instead of dropping them recursively. This is the usual technique for deep linked structures.

**Impact:** a denial-of-service only. Any tool that frees rowan trees built from untrusted input can be crashed; language servers are the most exposed.
