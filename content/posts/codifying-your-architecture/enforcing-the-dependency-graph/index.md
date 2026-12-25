---
title: "Enforcing the Dependency Graph"
seo_title: "Enforcing Architectural Dependency Graphs in Code"
slug: "enforcing-the-dependency-graph"
subtitle: "Turning Dependency and Isolation Decisions into Automated Build Checks"
date: 2026-02-08
draft: false
series: ["Codifying Your Architecture"]
series_order: 3
categories: ["Software Architecture"]
tags: ["dependency-graph", "enforceable-architecture", "modularity", "blast-radius"]
description: "Why compiler visibility stops at the module wall, and how to turn dependency direction and isolation invariants into automated build checks."
featured_image: "featured.jpg"
pillar: craft
pillar_role: deep_dive
level: "Intermediate"
---

{{< figure
    src="featured.jpg" alt="Two black and white One Way street signs mounted on the same pole pointing in opposite directions"
    caption="Photo by [Brendan Church](https://unsplash.com/@bdchu614?utm_source=unsplash&utm_medium=referral&utm_content=creditCopyText) on [Unsplash](https://unsplash.com/photos/white-and-black-one-way-printed-road-signages-pKeF6Tt3c08?utm_source=unsplash&utm_medium=referral&utm_content=creditCopyText)"
    lazy="false"
    width=800
>}}

We made a load-bearing decision early on: keep `planner` independent of how data is stored, so swapping local disk storage for object storage next year stays cheap and localized. To protect it, we [locked down `storage`'s internals]({{< ref "/posts/codifying-your-architecture/locking-the-boundary" >}}) so `planner` can't touch raw WAL structs.

Everything looks solid until we try to write a fast unit test for `planner` without touching disk or network. We wire up the test, hit build, and run into a surprise: `planner` won't even compile unless we also pull in `s3_sdk` and an async runtime.

Nothing broke local visibility and no private struct leaked. Instead, `planner`'s public call into `storage` dragged `s3_sdk` along behind it, and `storage` was importing `planner`'s public `FilterExpr`.

Why was `storage` reaching back up into `planner`? Loading whole tables into memory just to discard rows was too slow. Pushing `FilterExpr` down to disk fixed the query speed in ten lines, and quietly tied both subsystems into a knot.

That wasn't just an annoying test setup. It broke our **blast radius** and **cost of change** while every visibility rule stayed green. To protect decisions like that, we have to codify the codebase's **dependency graph**, turning dependency direction and isolation rules into automated build checks.

{{< note type="info" title="From the -ilities to Load-Bearing Decisions" >}}
Why did we decide to keep `planner` independent of `storage` in the first place? Because of the [**"-ilities"** (our architectural drivers)]({{< ref "/posts/from-patterns-to-practice/deriving-your-drivers" >}}) we needed from the system: **modifiability** (swapping local disk storage for object storage next year without a rewrite) and **testability** (unit-testing `planner` without touching disk or network).

The `-ilities` are the requirements; the decision to keep `planner` decoupled from `storage` is the **architecture** we designed to meet them. Codifying those dependency rules is simply how we make sure day-to-day edits don't quietly undo that decision.
{{< /note >}}

## Reading the Graph Before It Breaks

Every box-and-arrow diagram we sketch for a system is really a wish about its **dependency graph**: which subsystems are allowed to rely on which. When we look at the real graph the codebase actually builds, we don't need to memorize academic metrics to spot a load-bearing wall about to crack. We only need to ask two things: *are volatile details pointing inward toward stable rules?* And *is a shared utility turning into a gravity well?*

Every codebase has parts that rarely change (core business or query-planning rules) and parts that change on someone else's schedule (database drivers, HTTP clients, UI frameworks, cloud SDKs). Arrows should point from volatile adapters toward stable rules, never the other way around. When `planner` points at `storage`, every driver upgrade, async runtime shift, or schema tweak shakes `planner` too, even when query-planning rules haven't changed at all. That is how a low-level infrastructure change turns into a system-wide refactor.

The second check is for the shared helper package (`common` or `utils`) that almost every repo grows. On its own, sharing a string formatter or an error type looks harmless. The catch is **fan-in**: once ten modules depend on that single package, anything `common` pulls in quietly becomes a dependency of all ten. It stops being a convenience package and turns into a quiet tunnel that carries dependencies straight across boundaries we meant to keep apart.

{{< figure src="dependency-graph-drift.svg" alt="Query engine dependency graph highlighting a planner-storage cycle and a three-hop leak through common." caption="The dependency graph our codebase actually grew: a FilterExpr cycle with storage and a three-hop leak through common." >}}

Every time I look back at an architecture diagram I drew six months earlier, it only shows the clean arrows I *intended*, never the arrow creeping back from `storage` or the three-hop tunnel through `common`. Those diagrams record what we hoped the system would look like, not what the code actually grew into. Codifying the dependency graph is how we can stop those two from drifting apart before a convenient shortcut draws an arrow we never meant to allow.

## Untangling the Graph, and the Edges We Still Miss

So we fix the obvious problem first with **dependency inversion**: we move the storage interface (and its `FilterExpr` predicate) into `planner`, and have `storage` implement it. Now the arrow only points one way (`storage -> planner`), the cycle is gone, and our in-memory unit test compiles cleanly without `s3_sdk`.

If we stop there, though, two quieter dependency leaks sneak right past us.

### Transitive Leaks Through Shared Modules

A few weeks later, `planner` needs a small retry or metrics helper from `common`, a shared utility package both `planner` and `storage` already use. Nothing in `planner` imports `storage` or `s3_sdk` directly. Yet three hops down (`planner -> common -> metrics -> http_client`), `planner` is suddenly dragging an async HTTP stack into unit tests again. Checking only direct imports misses the real blast radius; the rule has to walk **transitive reachability (`->*`)**.

### Invariant Leaks with Zero New Edges

Even if we lock down every package and module edge, an invariant can still break without adding a single import. Say `planner` has to emit deterministic plan hashes so identical queries cache the same way on every node. Someone reaches for a standard hash map while serializing the plan. Not a single manifest or `import` line changed. Yet because standard hash maps randomize iteration order per process, the serialized bytes shift on every run and silently break determinism. To protect that invariant statically, the rule can't only inspect module edges; it has to ban the offending symbol or type itself (forcing an ordered map over a hash map).

{{< note type="log" title="Log · Akshara: Keeping the Kernel Pure" >}}
In [Akshara](https://github.com/vijayanant/akshara), the `aadhaara` math kernel has to stay free of async runtimes and system I/O so every device computes bit-identical state hashes. Yet `aadhaara`'s own integration tests still need `tokio` to run async checks. Putting `tokio` in `[dependencies]` would leak an async runtime to every downstream crate three hops away, so `aadhaara` isolates `tokio` strictly inside `[dev-dependencies]`, keeping the production dependency graph pure.
{{< /note >}}

Now we know which decisions we're guarding (decoupled subsystems, isolated blast radius, and deterministic cores), expressed as three rules: no cycles, no forbidden transitive paths, and no banned side-effect or non-deterministic symbols inside pure modules. Next, we have to make the build enforce all three automatically.

## Turning Arrows into Build Checks

To enforce those three rules in CI, we have to match the check to the granularity of the boundary:

- **Isolation and determinism** call for package and symbol rules, policing what a package or module can pull in transitively and which stdlib types or functions are banned inside pure code.
- **Independent modifiability** calls for module-graph rules, policing imports *inside* a single service or repository to catch cycles and forbidden edges between internal modules or packages.

{{< note type="info" title="Wait: Doesn't My Compiler Already Ban Cycles?" >}}
Some toolchains (like Go packages or separate Rust crates) do reject direct package-level cycles at compile time. Most don't: inside the same crate, Java module, TypeScript app, or Python package, modules can form cycles freely, and almost **no** compiler blocks a one-way transitive pull (`planner -> storage -> s3_sdk`). In our query engine, the main build compiled cleanly the whole time; we only stumbled onto the problem when we tried to test `planner` without `s3_sdk`.
{{< /note >}}

Different ecosystems express these rules as either test suites or static config:

{{< tabs >}}
{{< tab "Rust (cargo-deny + Clippy)" >}}
```toml
# deny.toml: keeps planner free of s3/async I/O so it stays swappable and unit-testable
[bans]
deny = [
    { name = "aws-sdk-s3", wrappers = ["storage"] },
    { name = "tokio", wrappers = ["storage"] },
]
```

```toml
# clippy.toml: bans non-deterministic stdlib types in pure crates
disallowed-types = [
    { path = "std::collections::HashMap", reason = "Use BTreeMap for deterministic order" },
]
```
{{< /tab >}}
{{< tab "Java (ArchUnit)" >}}
```java
// Runs as a standard JUnit test in CI
@ArchTest
static final ArchRule planner_stays_pure =
    noClasses().that().resideInAPackage("..planner..")
        .should().dependOnClassesThat()
        .resideInAnyPackage("..storage..", "java.nio.file..");

@ArchTest
static final ArchRule no_subsystem_cycles =
    slices().matching("com.engine.(*)..")
        .should().beFreeOfCycles();
```
{{< /tab >}}
{{< tab "TypeScript (dependency-cruiser)" >}}
```js
// .dependency-cruiser.js
module.exports = {
  forbidden: [
    {
      name: "no-cycles",
      severity: "error",
      from: {},
      to: { circular: true }
    },
    {
      name: "planner-no-storage",
      severity: "error",
      from: { path: "^src/planner" },
      to: { path: "^src/storage|^node_modules/@aws-sdk/client-s3" }
    }
  ]
};
```
{{< /tab >}}
{{< tab "Python (import-linter)" >}}
```ini
# .importlinter
[importlinter]
root_package = engine

[importlinter:contract:forbidden-storage]
name = Planner must not import storage or boto3
type = forbidden
source_modules =
    engine.planner
forbidden_modules =
    engine.storage
    boto3
```
{{< /tab >}}
{{< /tabs >}}

The quickest way to write these rules is a path regex like `^src/storage`. The catch is that a path glob silently passes as a green no-op the day someone renames `src/storage` to `src/persistence`. We can avoid that quiet failure by anchoring rules to real package or module names, and enabling "fail on unmatched rule" checks so a rename breaks loudly instead of silently disabling your modifiability guardrail. Notice the timing trade-off too: unlike compiler errors, test-runner tools like `ArchUnit` only run *after* the code compiles, so if we skip them locally they only catch violations in CI.

## The Dependency Ratchet: Stopping Drift in Legacy Codebases

We could turn these checks on as hard errors on day one. In any codebase older than six months, though, that immediately lights up forty pre-existing violations and blocks every PR in the queue. Most teams end up doing one of two things: stall product work for two weeks to untangle old imports, or turn the check off and promise to fix it later. Neither works. Most of those violations weren't deliberate choices either; a casual import simply sat there until the rest of the codebase leaned on it and turned it into a load-bearing wall. We can't knock it down overnight without bringing the ceiling with it.

{{< quote type="pull" >}}
Architecture is just the load-bearing decisions in a system. If we don't choose and guard them intentionally, a random shortcut will become one by accident, and we end up paying the price forever.
{{< /quote >}}

The practical fix is a **ratchet**. Instead of demanding zero violations immediately, we freeze today's violations into a checked-in baseline file. CI checks every PR against that baseline:

- If a PR introduces a **new** illegal edge, the build fails immediately.
- If a PR touches old code and **removes** a violation, we update the baseline downward so the rule never slips backward.

Most graph tools support this directly: ArchUnit ships `FreezingArchRule`, `dependency-cruiser` supports `--ignore-known`, and Python's `import-linter` lets us maintain explicit `ignore_imports` lists that shrink over time.

{{< note type="log" title="Log · Akshara: Isolating an In-Flight Workspace Split" >}}
When Akshara split its pure kernel (`aadhaara`) and client SDK (`akshara`) out of an older `core` crate, `relay` still carried legacy imports pointing to the old `sovereign_core` and `sovereign_wire` modules. Rather than weakening `aadhaara`'s zero-I/O purity rules or blocking work on `aadhaara` and `akshara`, the workspace `Cargo.toml` temporarily detached `relay` behind an explicit `# TODO` until its dependencies could be migrated. Containing that [deliberate debt]({{< ref "/posts/bad-code-is-not-tech-debt" >}}) kept the active graph clean while the migration finished.
{{< /note >}}

In practice, I've found we only want to lock down the cross-subsystem seams (`planner -> storage`) and side-effect boundaries, leaving the *inside* of each subsystem fluid. Banning every internal file-to-file import inside `planner` won't protect architecture; it just turns everyday refactoring into CI bureaucracy.

## Where the Dependency Graph Goes Blind

At this point, our dependency graph is clean. There are no cycles, no forbidden transitive libraries, no hash maps inside deterministic code, and no new legacy edges sneaking past CI.

And yet a spotless dependency graph still leaves three blind spots where our load-bearing decisions can break:

{{< figure src="graph-blind-spots.svg" alt="Three panels showing indirection through a registry, shared external database state, and leaky public signatures passing static dependency checks." caption="Three ways load-bearing decisions break even when every module import in the graph is valid." >}}

In the first case (**indirection**), `planner` resolves a storage backend through a runtime plugin registry, reflection, or a dependency-injection container (just like `billing` emitting an `OrderPaid` event for `fulfillment` in a backend). There is zero static `import` arrow between the two modules, yet **blast radius** and runtime **replaceability** are still broken.

In the second (**shared external state**), two modules with zero code edges between them still break each other because both read and write the same external store. In a typical backend, `billing` and `fulfillment` can have zero imports between them while both query the same `orders` table (or read the same Redis key prefix): rename one column in `billing`, and `fulfillment` breaks in production without a single compiler or dependency-graph warning, quietly breaking **independent modifiability**.

In the third (**leaky public signatures**), the dependency arrow points the right way, yet the dependency graph never inspects *what* travels across that edge. In Akshara, for instance, a `Legislator` key (allowed to revoke devices) and an `Executive` key (only allowed to sign data) are both 32-byte Ed25519 keys. Nothing in a dependency graph stops a function from accepting the wrong key if both share the same primitive type, leaving the **authority invariant** unprotected.

Architectural and integration tests are one way to catch these failures, though they run later in the cycle and only cover the paths we thought to test. The dependency graph tells us **which modules are allowed to talk**; it cannot tell us **what they are allowed to say** or what happens behind runtime indirection. To stop these violations earlier and across every path, we have to move from the graph of modules to the **type system**.

{{< newsletter type="simple" >}}
