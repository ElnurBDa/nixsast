# Draft: rowan `NodeCache` quadratic rehash

**Repository:** `rust-analyzer/rowan` · **Type:** issue, then a pull request · **Status:** draft, not filed

---

## Issue

**Title:** `NodeCache` re-hashes whole subtrees on table growth, making deep trees quadratic to build

**Body:**

`NodeCache` interns nodes with at most 3 children. When inserting, it passes `|n| node_hash(&n.0)` as the hasher to `insert_with_hasher` (`src/green/node_cache.rs`, `master` at `e3640be`). hashbrown calls that hasher for **every entry** whenever the table resizes, and `node_hash` recurses through the entry's entire subtree. For a deep chain of small nodes, each resize therefore costs the sum of all subtree sizes. Building the tree becomes O(n²), and the rehash also recurses n frames deep.

The hash that was used to look the entry up is already known at insertion time. It is computed from the same child hashes, so it equals `node_hash(&node)`.

**Reproducer (rowan only):**

```rust
// rowan = "=0.17.0"
use rowan::{GreenNodeBuilder, SyntaxKind};
use std::time::Instant;

fn main() {
    for n in [2_000usize, 4_000, 8_000, 16_000] {
        let t = Instant::now();
        let mut b = GreenNodeBuilder::new();
        for _ in 0..n { b.start_node(SyntaxKind(1)); }
        b.token(SyntaxKind(2), "x");
        for _ in 0..n { b.finish_node(); }
        let green = b.finish();
        println!("n={n:>6}: build {:?}", t.elapsed());
        std::mem::forget(green); // keep drop out of the timing
    }
}
```

**Output** (release, x86_64-linux, rustc 1.99.1): about 4× per doubling.

```
n=  2000: build 70.7ms
n=  4000: build 247.7ms
n=  8000: build 985.8ms
n= 16000: build 4.09s
```

Through `rnix` 0.15.1 (which uses rowan 0.17.0), `[[[ … 1 … ]]]` with 64k levels takes **130.7 s** to parse. Adding one whitespace child per node pushes it past the 3-child threshold, and the same nesting then parses linearly. That confirms the cache is the cause. The recursive rehash also uses about 352 KiB of stack for a 10k-deep chain, which is hidden recursion during what otherwise looks like an iterative build.

**Impact:** any tool built on rowan that parses untrusted input (language servers, formatters, CI linters) can be slowed to minutes by a few hundred KB of nesting. It is a denial-of-service only.

---

## Pull request

**Title:** `NodeCache`: store the interned hash instead of recomputing it on resize

**Body:**

Fixes #<issue>. Keep the hash computed for the lookup next to each interned entry, and return it from the `insert_with_hasher` hasher. A resize then no longer walks every subtree. This costs 8 bytes per interned node or token and changes no hash values: the stored hash is the value already used to find the entry.

**Validation, against rowan 0.17.0 through rnix 0.15.1:**
- **Identical output:** the order-sensitive tree digest is the same (`51d8eaa95db2f68f`) over all 45,714 `.nix` files in nixpkgs, 34.8M elements.
- **Throughput:** 24.6 MB/s → 28.3 MB/s across all of nixpkgs (118.9 MB).
- **64k nested lists:** 130.7 s → 55 ms.
- **Stack:** the build needs ≤16 KiB for a 10k-deep chain, down from 352 KiB.

```diff
--- a/src/green/node_cache.rs
+++ b/src/green/node_cache.rs
@@
-struct NoHash<T>(T);
+struct NoHash<T>(T, u64); // .1 = interned hash, reused on table resize
@@
-                entry.insert_with_hasher(hash, NoHash(node.clone()), (), |n| node_hash(&n.0));
+                entry.insert_with_hasher(hash, NoHash(node.clone(), hash), (), |n| n.1);
@@
-                entry.insert_with_hasher(hash, NoHash(token.clone()), (), |t| token_hash(&t.0));
+                entry.insert_with_hasher(hash, NoHash(token.clone(), hash), (), |t| t.1);
```

`node_hash` and `token_hash` become unused after this change; the PR deletes them.

> **Before filing (maintainer):** the tested patch, written against the 0.17.0 release, is [experiments/M0.5-rnix/patches/](../../experiments/M0.5-rnix/patches/rowan-0.17.0-nodecache-stored-hash.patch). Rebase it onto rowan `master`, delete the two unused functions, and run rowan's own test suite before opening the PR. The diff above is abbreviated and is not a ready-to-apply patch.
