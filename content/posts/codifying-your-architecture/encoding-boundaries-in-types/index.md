---
title: "Encoding Boundaries in Types"
seo_title: "Encoding Architectural Boundaries in Type Systems"
slug: "encoding-boundaries-in-types"
subtitle: "Using Capabilities, Restricted Types, and Wrapper Boundaries When Dependency Arrows Are Already Clean"
date: 2026-02-22
draft: false
series: ["Codifying Your Architecture"]
series_order: 4
categories: ["Software Architecture"]
tags: ["enforceable-architecture", "type-systems", "capabilities", "typestate", "invariants", "rust", "java"]
description: "Clean dependency graphs still leak through public signatures. Use capabilities, restricted types, and wrappers to enforce boundaries, and know when to stop."
featured_image: "featured.jpg"
pillar: craft
pillar_role: supporting
level: "Intermediate"
---

{{< figure
    src="featured.jpg" alt="Close-up of tightly fitted raw wooden blocks, triangles, and turned pillars interlocking edge to edge"
    caption="Photo by [Martin Woortman](https://unsplash.com/@martfoto1?utm_source=unsplash&utm_medium=referral&utm_content=creditCopyText) on [Unsplash](https://unsplash.com/photos/a-close-up-of-a-wooden-structure-made-of-wood-S_O933SHdhs?utm_source=unsplash&utm_medium=referral&utm_content=creditCopyText)"
    lazy="false"
    width=800
>}}

Our query engine's core decisions look well protected on paper. We codified keeping `storage`'s disk format replaceable behind [module visibility]({{< ref "/posts/codifying-your-architecture/locking-the-boundary" >}}), and keeping `planner` independent of storage and network code through [dependency-graph checks]({{< ref "/posts/codifying-your-architecture/enforcing-the-dependency-graph" >}}), with zero cycles in CI.

So both `planner` and `executor` talk to a shared `storage_api` interface that `storage` implements. `planner` needs table schemas and row counts to plan a query; `executor` needs to read records, write rows, and drop tables. To keep that interface tidy, let's put table access behind one public entry point:

```text
storage_api.open_table(name) -> TableHandle
```

No forbidden import was added. No cycle appeared. Both callers are allowed to depend on `storage_api`.

Looks harmless, right?

Through a signature like `TableHandle`, a helper buried three calls deep in `planner` can call `handle.write_rows()` during query planning without triggering a single linter or dependency check. And the same gap shows up in other places where imports are completely legal: we attach a live `DbConnection` or `AuthSession` inside a `QueryPlan` that gets cached on disk or sent to another worker, or we add a new `S3Store` backend that implements the storage interface and quietly drifts from the canonical record format.

If `TableHandle` exposes things `planner` shouldn't touch, why not just mark them private?

Because module visibility is binary. If `open_table` or `write_rows` is private, `executor` cannot call it either. And if it is public, every module with a legal arrow into `storage_api` sees the exact same surface.

{{< quote type="pull" >}}
Visibility and dependency graphs check who is allowed to talk to whom. They cannot check what a caller is allowed to do once it gets in.
{{< /quote >}}

Every one of those leaks compiles cleanly and keeps the dependency graph green. It is one of [three blind spots]({{< ref "/posts/codifying-your-architecture/enforcing-the-dependency-graph" >}}#where-the-dependency-graph-goes-blind) a spotless graph leaves behind (alongside runtime indirection like plugin registries or DI, and shared external state, which we'll come back to in the next post). At this point, policing module arrows isn't enough; we have to look at what the types crossing those arrows actually allow.

{{< figure src="signature-leaks-overview.svg" alt="Query engine module graph showing all static arrows clean and acyclic, with three red callouts marking AuthSession serialized in QueryPlan, TableHandle.write_rows called from planner, and put_record encoding drift between DiskStore and S3Store." caption="All dependency arrows are legal and acyclic, yet three boundary leaks still slip right through them." >}}

Inside valid arrows like these, three kinds of leaks tend to slip past both visibility and the dependency graph: authority escaping memory, over-broad access and skipped steps, and encoding drift.

## Authority Leaks

In our query engine, runtime handles like `DbConnection` and `AuthSession` belong to the live process. Compiled `QueryPlan`s, on the other hand, are supposed to be pure data that we can cache on disk or ship to another worker.

I have broken this boundary many times without realizing. Nobody writes `plan.put("session", auth_session)`. Instead, we attach a `QueryContext` to the plan so a retry loop has everything in one place. Later, we mark `QueryPlan` serializable. Without anyone noticing, process-local credentials or live sockets are now leaking onto disk or across nodes. Dependency rules stay completely silent, because `planner` is allowed to reference `QueryContext` and allowed to serialize plans.

We can leave a comment saying "keep plans pure data," and it works fine until we refactor `QueryContext` six months later. One way to push that check onto the compiler is to **withhold capabilities** from the type itself (in the spirit of Mark Miller's [object-capability model](https://en.wikipedia.org/wiki/Object-capability_model), where authority only flows through explicit operations): stripping `AuthSession` and `DbConnection` of serialization, cloning, and normal debug printing so the mistake stops compiling:

{{< tabs >}}
{{< tab "Rust" >}}

```rust
// No Serialize, no Deserialize, no Clone.
pub struct AuthSession {
    tenant_id: String,
    token: String,
}

impl AuthSession {
    pub fn authorize(&self, action: &Action) -> bool { /* ... */ }
}

impl std::fmt::Debug for AuthSession {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        f.write_str("AuthSession(<REDACTED>)")
    }
}

#[derive(Serialize)]
struct CachedPlan {
    // Compile error: `AuthSession` does not implement `Serialize`
    session: AuthSession,
}
```

{{< /tab >}}
{{< tab "Java" >}}

```java
// Does not implement Serializable; fields stay private and toString() redacts the token.
public final class AuthSession {
    private final String tenantId;
    private final String token;

    public AuthSession(String tenantId, String token) {
        this.tenantId = tenantId;
        this.token = token;
    }

    public boolean authorize(Action action) { /* ... */ }

    @Override
    public String toString() {
        return "AuthSession(<REDACTED>)";
    }
}
```

{{< /tab >}}
{{< /tabs >}}

In a trait-based type system like Rust, dropping `AuthSession` inside a serializable `CachedPlan` fails before a single test runs. (More expressive type systems push this even further: [higher-ranked types]({{< ref "/posts/higher-ranked-types" >}}), for example, can scope a sensitive handle to a single block so it cannot escape in a return value at all.)

That still leaves a couple of quiet escape hatches.

Serializers that inspect fields via reflection (like Jackson or Gson in Java) ignore a missing `Serializable` marker and can still reach `private` fields unless you explicitly block them or register a custom serializer that fails. Every language has its own version of this, and **most leaks happen by accident when we assume a keyword guarantees more than it actually does**.

The other loophole is one I've opened myself in real codebases: adding a quick `.raw_token()` getter for a helper or test. Once that exists, any caller can copy the string out and serialize *that* instead. If the type only offers `authorize(action)`, there is nothing raw left to carry across.

{{< note type="log" title="Log · Akshara: Root Entropy That Cannot Enter the State Graph" >}}
In [Akshara](https://github.com/vijayanant/akshara), state compiles into content-addressed Manifests (`0x58`) and Blocks (`0x57`) that replicate across relays and devices. [Root device authority]({{< ref "/posts/exploring-the-sovereign-web/cryptographic-identity" >}}) lives in `MasterIdentity` (inside `aadhaara`), which wraps `seed: Zeroizing<[u8; 64]>`, redacts `Debug`, and intentionally omits `Clone`, `Serialize`, and `Deserialize`. `SecretIdentity` derives `Zeroize` and `ZeroizeOnDrop` while also omitting `Serialize` and `Deserialize`.

Leaving those traits off enforces the trust-zone boundary at compile time: device-local root entropy can never enter the replicated Merkle-DAG. Notice, though, that Akshara applies this per role rather than everywhere: `SigningSecretKey` *does* derive `Serialize` and `Deserialize` so device signing keys can live in an encrypted local vault, while `MasterIdentity` stays strictly in memory.
{{< /note >}}

## Over-Broad Access and Skipped Phases

Going back to `open_table`, the goal is straightforward: `planner` needs table metadata without mutating storage, and `executor` shouldn't run a plan that skipped name resolution.

The instinctive shortcut most of us fall into at some point is a boolean flag: keep one `TableHandle` with `read_only`, and put `is_resolved` on `QueryPlan`. That holds right up until a shared helper gets refactored. Six months later, a helper inside `planner` calls a shared utility that quietly calls `write_rows()` to save a cached row count. In production, a read query either mutates storage or crashes with `ReadOnlyHandleError` on a branch no test ever hit. Same story with `is_resolved`: a new batch endpoint builds a `QueryPlan` directly, skips the resolver, and only fails at runtime on an unresolved column.

Splitting those booleans into types follows the same idea behind Yaron Minsky's [*"make illegal states unrepresentable"*](https://blog.janestreet.com/effective-ml-revisited/) and Alexis King's [*"Parse, don't validate"*](https://lexi-lambda.github.io/blog/2019/11/05/parse-don-t-validate/): we split the handle into two capabilities (`SchemaView` for reading metadata, `ReadWriteSession` for executing queries), and make `ResolvedPlan` carry proof that name resolution actually happened:

{{< figure src="capability-split.svg" alt="Comparison between a shared TableHandle leaking write access to planner versus split SchemaView and ReadWriteSession capabilities with ResolvedPlan proof." caption="A shared handle lets planner reach write methods through a valid dependency; splitting capabilities and phase proof makes the leak unrepresentable." >}}

{{< tabs >}}
{{< tab "Rust" >}}

```rust
pub trait SchemaView {
    fn table_stats(&self, name: &str) -> TableStats;
    fn schema(&self, name: &str) -> Schema;
}

pub trait ReadWriteSession {
    fn read_rows(&self, table: TableId) -> Rows;
    fn write_rows(&mut self, table: TableId, rows: Rows);
    fn drop_table(&mut self, table: TableId);
}

// Raw names from the parser
pub struct ParsedPlan { pub table_name: String, pub column: String }

// Resolved IDs; fields stay private so only `resolve()` can construct it
pub struct ResolvedPlan { table: TableId, column: ColumnId }

pub fn resolve(view: &dyn SchemaView, ast: ParsedPlan) -> Result<ResolvedPlan, ResolveError> { ... }
pub fn run(session: &mut dyn ReadWriteSession, plan: ResolvedPlan) -> Rows { ... }
```

{{< /tab >}}
{{< tab "Java" >}}

```java
public interface SchemaView {
    TableStats tableStats(String name);
    Schema schema(String name);
}

public interface ReadWriteSession {
    Rows readRows(TableId table);
    void writeRows(TableId table, Rows rows);
    void dropTable(TableId table);
}

public record ParsedPlan(String tableName, String column) {}

public final class ResolvedPlan {
    private final TableId table;
    private final ColumnId column;

    // Package-private: only Resolver in this package can construct it
    ResolvedPlan(TableId table, ColumnId column) {
        this.table = table;
        this.column = column;
    }
}
```

{{< /tab >}}
{{< /tabs >}}

With that split, `planner` can't call `write_rows()` or `drop_table()` because `SchemaView` doesn't expose them, and `executor` can't take a `ParsedPlan` that still holds raw strings instead of resolved `TableId` and `ColumnId` values.

One thing I've learned to double-check is keeping `ResolvedPlan`'s constructor private to the resolver module or package. Once any caller can construct a `ResolvedPlan` directly, we're right back to trusting everyone to call `resolve()` first. In Java, marking the class `final` and keeping the constructor package-private stops subclasses and outside packages from forging one.

Even when the compiler enforces all of this cleanly, [typestate](https://cliffle.com/blog/rust-typestate/) isn't free. (I've explored how far compile-time encoding can go before with [GADTs]({{< ref "/posts/gadts-to-eliminate-runtime-checks" >}}) and [dependent types]({{< ref "/posts/dependent-types-and-runtime-checks" >}}).)

In a large codebase, the ergonomic tax shows up fast. The moment you try to put mixed-phase objects in one queue, or thread them through shared traits, rigid phase types start fighting you.

{{< note type="log" title="Log · Akshara: Where We Paid the Type Tax, and Where We Stopped" >}}
Akshara pays the type tax where key misuse is catastrophic. [`Lockbox::create` and `Lockbox::open`]({{< ref "/posts/exploring-the-sovereign-web/privacy-at-rest" >}}) require `&EncryptionPublicKey` and `&EncryptionSecretKey`, so passing a `SigningPublicKey` or `SigningSecretKey` fails to compile.

At the same time, Akshara deliberately stopped short of encoding *every* authority and lifecycle rule in Rust types. `Legislator`, `Executive`, and `Shadow` keys are not distinct Rust structs; `SecretIdentity` carries a `derivation_path: String`, and authority is verified at runtime by the `Auditor` (which resolves shadow keys back to Executive Public Keys at traversal time) so vault storage and `AksharaSigner` stay ergonomic. Similarly, `Graph::flush()` returns `Error::NothingToFlush` at runtime rather than splitting `Graph` into `Graph<Clean>` and `Graph<Staged>` typestates.
{{< /note >}}

## Encoding Drift

In practice, `storage` ends up with multiple backends: `DiskStore`, `S3Store`, and a `MemoryStore` for tests. Once replication or integrity checks depend on identical bytes regardless of where a record lives, any drift between backends becomes a real headache.

When `StorageBackend` asks every adapter to implement `put_record(id, Record)` directly, each backend ends up owning serialization and validation. At first they look identical. Then `DiskStore` adds a custom header, `S3Store` serializes fields in a different order, and `MemoryStore` skips serialization altogether and drops the struct into a map.

Tests stay green against `MemoryStore` while `DiskStore` and `S3Store` quietly write different bytes for the same record.

Putting `put_record` as a default method on `StorageBackend` gets us halfway there, until a well-meaning PR overrides `put_record` in `S3Store` to skip a buffer copy and the drift sneaks back in. Splitting the adapter interface from the domain wrapper closes that gap:

{{< figure src="recordstore-seal.svg" alt="Comparison between a default put_record method on StorageBackend that S3Store can override versus a RecordStore wrapper owning canonical encoding above a raw-bytes RawStore interface." caption="Default methods leave an override hook open; moving canonical encoding into a wrapper gives adapters only raw bytes." >}}

{{< tabs >}}
{{< tab "Rust" >}}

```rust
pub trait RawStore {
    fn put_bytes(&self, key: &[u8], bytes: &[u8]) -> Result<(), StoreError>;
    fn get_bytes(&self, key: &[u8]) -> Result<Option<Vec<u8>>, StoreError>;
}

pub struct RecordStore<B: RawStore> {
    raw: B,
}

impl<B: RawStore> RecordStore<B> {
    pub fn put_record(&self, id: &RecordId, record: &Record) -> Result<(), StoreError> {
        let bytes = canonical_encode(record)?;
        self.raw.put_bytes(id.as_bytes(), &bytes)
    }
}
```

{{< /tab >}}
{{< tab "Java" >}}

```java
public interface RawStore {
    void putBytes(byte[] key, byte[] bytes);
    byte[] getBytes(byte[] key);
}

public final class RecordStore {
    private final RawStore raw;

    public RecordStore(RawStore raw) {
        this.raw = raw;
    }

    public void putRecord(RecordId id, Record record) {
        byte[] bytes = canonicalEncode(record);
        raw.putBytes(id.bytes(), bytes);
    }
}
```

{{< /tab >}}
{{< /tabs >}}

Because `put_record` doesn't live on `RawStore` at all, there is nothing for a backend to override, skip, or re-frame, and changing the record format comes back down to one function.

{{< note type="log" title="Log · Akshara: One Canonical Codec Behind GraphStore" >}}
In `aadhaara`, `GraphStore` separates low-level adapter hooks (`put_block_bytes`, `consume_one_time_prekey_bytes`) from default trait methods that enforce [canonical DAG-CBOR serialization](https://ipld.io/specs/codecs/dag-cbor/spec/) and strong domain types (`Block`, `Manifest`, `Lakshana`, `PreKeyBundle`). Backends only move raw bytes, while `GraphStore` protects Akshara's bit-identical Rebirth Invariant (for why even small deviations in CBOR encoding quietly break integrity checks, see [The Ghost Bit Paradox]({{< ref "/posts/the-ghost-bit-paradox" >}})). Because Rust allows default trait methods to be overridden, keeping them on one trait trades absolute sealing for `dyn GraphStore` ergonomics, which is a reminder that even within one language, you choose how strict the boundary needs to be.
{{< /note >}}

## When Types Become Accidental Load-Bearing Walls

Restricting what a caller can write is the whole point of type-level [expressiveness]({{< ref "/posts/expressiveness" >}}): it pulls the code closer to our design intent. That comes with a trade-off I keep bumping into, though: **signature rigidity**.

Look back at `RecordStore<B: RawStore>` from the previous section. Keeping `B` generic avoids dynamic dispatch, yet if `RecordStore<B>` leaks into `Executor<B>` and `QueryService<B>`, every caller ends up carrying the backend type parameter. Swapping `DiskStore` for `CachedStore<DiskStore>` stops being a local wiring change and turns into a rewrite across twenty function signatures. The constraint meant to lower cost of change quietly becomes an accidental load-bearing wall of its own.

Erasing the backend type at the subsystem boundary (holding `dyn RawStore` or an interface reference inside `RecordStore` instead of propagating `<B>` upward) usually takes the sting out of that. We pay one virtual call per storage operation, keep canonical encoding intact, and keep backend choices out of caller signatures.

{{< note type="log" title="Log · Akshara: When an Async Trait Choice Locked In a Concrete Store" >}}
In Akshara, `GraphStore` and `Vault` use `#[async_trait]` and pay a small heap-allocation tax so callers can swap storage implementations behind `dyn`. By contrast, `StagingStore` used `#[allow(async_fn_in_trait)]`, which broke object safety and ended up hardcoding `Graph` to `Arc<InMemoryStagingStore>`. A local trait-signature choice quietly locked in a concrete storage implementation.
{{< /note >}}

It comes back to the same balance from [Post 1]({{< ref "/posts/codifying-your-architecture/turning-decisions-into-constraints" >}}) and [waiting for an abstraction to earn its place]({{< ref "/posts/wait-for-the-abstraction-to-earn-its-place" >}}): I reach for the type system when a mistake has a big blast radius and the state space is small and settled. When a workflow keeps shifting every sprint, or generics start spreading into every caller, I'd rather leave the boundary plain and check the rule further down.

## Where the Type System Goes Blind

Type systems only verify what happens *inside* one compiled binary. The moment data crosses a process boundary, hits disk, or arrives over the network, static types vanish into raw bytes.

`ResolvedPlan` protects `executor` as long as `planner` and `executor` live in the same binary. The moment `planner` serializes a plan to disk or sends it over the network to a worker node, the worker is just reading bytes off a socket. Nothing in the compiler stops a stale client or corrupted cache file from deserializing into a broken state unless you validate at the boundary.

Even inside Akshara, `BlockType` uses a private `RawBlockType` custom `Deserialize` implementation so untrusted bytes off the wire cannot spoof reserved `akshara.*` system types (`AksharaIndexV1`, `AksharaDataV1`, `AksharaAuthV1`). That guard lives right on the cliff where compile-time types end and wire deserialization begins.

In the next post, we step off that cliff and look at **Contracts Across the Wire**: how we codify architectural invariants when data leaves the compiler's reach.

{{< newsletter type="simple" >}}
