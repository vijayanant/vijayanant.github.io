---
title: "Locking the Boundary"
seo_title: "Locking Architectural Boundaries with Visibility and Scope Control"
slug: "locking-the-boundary"
subtitle: "Moving Architectural Boundaries from Human Eyes to the Compiler and Build Graph"
date: 2026-01-25
draft: false
aliases:
  - "/posts/codifying-your-architecture/the-directory-is-the-diagram/"
  - "/posts/codifying-your-architecture/the-formal-contract/"
series: ["Codifying Your Architecture"]
series_order: 2
categories: ["Software Architecture"]
tags: ["information-hiding", "encapsulation", "enforceable-architecture", "modularity"]
description: "How to keep swappable subsystems sealed using compiler visibility, opaque handles, and build-graph boundaries, and where local scope stops."
featured_image: "featured.jpg"
pillar: craft
pillar_role: deep_dive
level: "Advanced"
---

{{< figure
    src="featured.jpg" alt="Close-up of a gray chain-link metal fence cut open in the center"
    caption="Photo by [Calvin Ma](https://unsplash.com/@mkwcalvin?utm_source=unsplash&utm_medium=referral&utm_content=creditCopyText) on [Unsplash](https://unsplash.com/photos/selective-focus-photography-of-gray-metal-fence-sCrnFwDYMFs?utm_source=unsplash&utm_medium=referral&utm_content=creditCopyText)"
    lazy="false"
    width=800
>}}

We have all experienced this. We agree to keep `storage` and `planner` separate so we can swap out the disk format next year without rewriting the query planner. Everyone nods in the design review, and we organize the source tree to match.

Six months later, we try to replace the write-ahead log, and half of `planner` fails to compile. Someone imported an internal WAL struct during an incident hotfix, and nobody caught it in the diff.

That is how a [load-bearing design decision]({{< ref "/posts/codifying-your-architecture/turning-decisions-into-constraints" >}}) quietly rots: not because anyone ignored the architecture, but because nothing in the build stopped them from crossing the line.

Inside a single class, basic hygiene (marking helpers `private`, keeping names tidy) works fine.

At subsystem scale, basic hygiene breaks down. Code layout only polices human eyes, and an IDE auto-import doesn't care how cleanly your packages are arranged. Worse, once a subsystem spans multiple files, most languages nudge you toward making things public just to get internal files talking to each other.

## What You Are Actually Protecting

Every internal type or helper that leaks across that line becomes a constraint you no longer own alone. You lose the ability to guarantee your own invariants without auditing every caller, and the **cost of change** spikes the next time you need to swap out a load-bearing decision. That is the whole idea behind [Parnas's information hiding]({{< ref "/posts/modular-by-design/achieving-modularity" >}}) (and Liskov and Zilles's Abstract Data Types): callers can only rely on a boundary if they are physically stopped from naming what sits behind it.

Making one helper `private` inside a file is easy. Keeping a multi-file subsystem sealed while `storage` and `planner` evolve independently is where toolchains start fighting you. To codify that boundary (moving it from a reviewer catching a bad import to the compiler rejecting it outright), you first have to see the four places where local visibility quietly leaks.

## Four Ways Scope Boundaries Break

Most toolchains nudge us toward "Public by Default." IDEs generate `public` classes and `export` statements to eliminate friction in the moment. Even when teams intentionally try to keep internals hidden, boundaries usually erode through four leaks.

### Hierarchy Mismatches

Real subsystems rarely fit in one file. `storage` splits internally into `wal/` and `buffer/`.

In languages with flat package visibility (like standard Java without JPMS), `storage.wal` and `storage.buffer` are treated as unrelated peers. So if `buffer` needs to call `wal`, we mark `wal` public, and just like that `wal` is exposed to `planner` too.

So swapping internal pieces like `wal` doesn't force edits across `planner`, our visibility unit has to match our architectural unit. Different toolchains solve this in different ways:

{{< tabs >}}
{{< tab "Rust" >}}
```rust
// storage/src/lib.rs
// `wal` and `buffer` collaborate freely inside `storage`,
// while `planner` only sees the curated `pub use` surface.
pub(crate) mod wal;
pub(crate) mod buffer;

pub use api::{PageHandle, StorageEngine};
```
{{< /tab >}}
{{< tab "Go" >}}
```text
query-engine/
├── storage/
│   ├── api.go                # Public storage contract
│   └── internal/
│       └── wal/
│           └── segment.go    # Callable by `storage`, rejected in `planner`
└── planner/
    └── optimizer.go          # Compile error: use of internal package not allowed
```
{{< /tab >}}
{{< tab "Java (JPMS)" >}}
```java
// storage/src/main/java/module-info.java
module com.engine.storage {
    // Only the subsystem root is visible to other modules.
    // `wal` and `buffer` share public types internally
    // without exposing them to `planner`.
    exports com.engine.storage.api;
}
```
{{< /tab >}}
{{< /tabs >}}

### Representation Leaks

I've made this mistake more than once: we seal every internal module, then return a raw primitive or add a convenience conversion, and leak the representation anyway. If `storage` exposes a `PageHandle` as a raw `u64` byte offset, callers in `planner` can do arithmetic on offsets or pass forged numbers back in. The day `storage` moves to object storage, `planner` breaks.

We prevent that coupling at the boundary with an **opaque handle**: the type name is public, while its inner fields stay private to the subsystem:

{{< tabs >}}
{{< tab "Rust" >}}
```rust
// storage/src/api.rs
// Callers can hold and pass `PageHandle`,
// but cannot inspect or forge the underlying byte offset.
#[derive(Clone, Copy, PartialEq, Eq, Hash, Debug)]
pub struct PageHandle(u64);
```
{{< /tab >}}
{{< tab "Haskell" >}}
```haskell
-- Exporting `PageHandle` without `(..)` hides the data constructor.
-- `planner` can pass handles around, but cannot pattern-match on them.
module Storage.Api
  ( PageHandle
  ) where

newtype PageHandle = PageHandle Word64
  deriving (Eq, Show)
```
{{< /tab >}}
{{< tab "Java" >}}
```java
package com.engine.storage.api;

public final class PageHandle {
    private final long offset;

    // Package-private constructor: only `storage` can create one.
    PageHandle(long offset) {
        this.offset = offset;
    }
}
```
{{< /tab >}}
{{< /tabs >}}

`planner` can hold a `PageHandle`, pass it back to `storage`, and check equality. It cannot forge an offset or couple itself to disk layout.

{{< note type="log" title="Log · Akshara: The Trait-Impl Trap" >}}
Even with an opaque handle, language rules can punch an unexpected hole in the wall. In [Akshara](https://github.com/vijayanant/akshara) (the cryptographic state engine from Post 1), to keep wire-addressing canonical and independent of third-party CID libraries, the `aadhaara` kernel wraps `cid::Cid` inside `pub struct Address(Cid);` and marks its accessor `pub(crate) fn as_cid(&self) -> &Cid`. Its byte decoders also enforce a strict CIDv1 check. Now suppose, just for test convenience, we add a single trait block:

```rust
// aadhaara/src/base/address.rs
// Trait implementations in Rust are always public.
// Even with `Address(Cid)` and `pub(crate) fn as_cid`,
// adding this exposes `cid::Cid` on the crate's public API.
impl From<Cid> for Address {
    fn from(cid: Cid) -> Self {
        Self(cid)
    }
}
```

In Rust, trait implementations cannot be marked `pub(crate)`; they are always public. Adding that one convenience block would quietly re-expose the third-party `Cid` type in `aadhaara`'s public contract and let any caller construct an `Address` without hitting the CIDv1 validation check. Sealing a representation means auditing trait and interface implementations, not just struct fields (and as we'll see shortly, test convenience is one of the fastest ways holes like this appear).
{{< /note >}}

### Polite Conventions

In languages without compiler-enforced module privacy, teams often mistake a polite sign for a lock. Python's `__all__` only controls `from storage import *`, and TypeScript barrel files (`index.ts`) don't hide underlying files on disk. An IDE auto-import will happily bypass the barrel and pull the internal file straight in:

```python
# storage/__init__.py
__all__ = ["PageHandle", "StorageEngine"]

# planner/optimizer.py: runs without error, bypassing __all__ completely
from storage.wal.segment import raw_append
```

When the language won't enforce a swap boundary, we move the lock up to the **build graph or package edge**. In Node/TypeScript, an explicit `exports` map turns unexported subpaths into module-resolution failures; in Haskell (Cabal) or Rust (Cargo workspaces), only `exposed-modules` or crate-root items cross the package line:

{{< tabs >}}
{{< tab "Node / TypeScript" >}}
```json
// packages/storage/package.json
{
  "name": "@engine/storage",
  "exports": {
    ".": "./dist/index.js"
  }
}
```
{{< /tab >}}
{{< tab "Haskell (Cabal)" >}}
```cabal
library
  exposed-modules: Storage.Api
  -- Internal modules compile inside `storage`,
  -- but cannot be imported by `planner`.
  other-modules:   Storage.Wal
                 , Storage.Buffer
```
{{< /tab >}}
{{< tab "Cargo Workspace" >}}
```toml
# storage/Cargo.toml
# Only `pub` items in src/lib.rs leave the crate boundary.
# `pub(crate)` stays sealed inside `engine-storage`.
[package]
name = "engine-storage"
```
{{< /tab >}}
{{< /tabs >}}

That build-graph lock isn't free, though. Unlike flipping a method to `private`, splitting subsystems into separate packages or crates means extra build manifests, slower cross-boundary refactors, and new toolchain rules to fight (like Rust's orphan rule across crates or JPMS split-package headaches). We pay a real tooling tax for those harder walls.

### "Visible for Testing" Leaks

Automated tests are machine-enforced invariant checks, and we want them guarding internals. But the fastest way teams punch holes in a subsystem boundary is test convenience. We need to verify an internal WAL checksum invariant, hit a private symbol, and flip it to `public` with a `// visible for testing` comment. Production callers don't obey comments, though. Within a few months, `planner` is calling that method too.

Most toolchains let tests verify private invariants without widening the production contract:

{{< tabs >}}
{{< tab "Rust" >}}
```rust
#[cfg(test)]
mod tests {
    use super::wal::verify_checksum;
    // Tests internal invariants without marking `wal` public.
}
```
{{< /tab >}}
{{< tab "Go" >}}
```go
// storage/wal_test.go
// Same package name (`storage`): tests internal invariants directly,
// while `package storage_test` files verify only the exported contract.
package storage

import "testing"

func TestWalChecksum(t *testing.T) { /* ... */ }
```
{{< /tab >}}
{{< tab "Java" >}}
```java
// src/test/java/com/engine/storage/api/PageHandleTest.java
// Mirrors the production package: accesses package-private
// constructors without marking them `public`.
package com.engine.storage.api;

class PageHandleTest { /* ... */ }
```
{{< /tab >}}
{{< /tabs >}}

{{< note type="log" title="Log · Akshara: Crossing the Crate Wall" >}}
Single-package test rules work cleanly, but in a multi-crate workspace, `#[cfg(test)]` stops at the crate wall.

In Akshara, the `akshara` SDK sits in a separate crate from the `aadhaara` math kernel. When `akshara` runs integration tests for sync and reconciliation, it needs realistic test identities and graphs without duplicating `aadhaara`'s internal setup code. `aadhaara` can't mark those helpers `pub`, and `#[cfg(test)]` won't export them across crate boundaries.

So `aadhaara` gates `pub mod test_utils;` behind `#[cfg(any(test, feature = "test-utils"))]`, and `akshara` enables `features = ["test-utils"]` strictly under `[dev-dependencies]`. That keeps the default production build sealed, at the cost of a new risk: if another crate in the workspace accidentally turns on `test-utils` in `[dependencies]`, Cargo's feature unification quietly compiles test scaffolding into production too, breaking our rule that the kernel's public surface stay minimal and production-only.
{{< /note >}}

## What Scope Control Locks Down

| Architectural Invariant Codified | Mechanism | What It Still Leaves Open |
| :--- | :--- | :--- |
| Internal sub-modules can collaborate without becoming part of the public surface. | **Scoped visibility** (`pub(crate)`, `internal/`, JPMS) | Cycles between public APIs across subsystems. |
| Callers can pass domain handles without coupling to their underlying representation. | **Opaque handles** (private fields, unexported constructors) | Behavioral or temporal assumptions in public methods. |
| Subsystem boundaries fail at resolution or build time even in permissive languages. | **Build-graph locks** (`exports`, Cabal, Cargo crates) | Shared external state (DB tables, caches, event buses). |
| Test verification never widens the production contract. | **Scoped test access** (`#[cfg(test)]`, `_test`, mirror packages) | Cross-subsystem integration and contract drift. |

## Where Local Scope Stops

Protecting a subsystem's internals with visibility and scope control is one of the cheapest ways to preserve independent modifiability, turning architectural seams into compile-time and build-time errors.

It still leaves two hard blind spots.

Visibility is **local, not topological**. Sealing `storage`'s internals stops `planner` from touching raw WAL offsets or buffer pools, but it says nothing about which way *public* dependencies are allowed to point. Nothing in `pub(crate)` or `package.json` `exports` stops an internal sub-module from forming a cycle, or stops two "well-encapsulated" subsystems from importing each other's public APIs into a tangled knot.

Visibility also governs **symbols, not behavior or data semantics**. If a public method exposes a leaky abstraction or assumes synchronous execution across a boundary that needs to stay asynchronous, the architecture can still rot while every private symbol stays locked.

{{< newsletter type="simple" >}}
