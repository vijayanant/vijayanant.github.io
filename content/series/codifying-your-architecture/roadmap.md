---
title: "Codifying Your Architecture: Series Roadmap"
build:
  render: never
  list: never
---

# Series Roadmap: Codifying Your Architecture

> **Living Plan:** Maps the 6-layer enforcement spectrum from [`landscape.md`](./landscape.md) into focused posts. Every post answers the same core question from a deeper altitude: how do we enforce **Cost of Change (Reversibility)**, **Blast Radius (Isolation)**, and **System-Wide Invariants** in code (and where does each mechanism go blind)?

## Narrative Arc

1. **Turning Decisions into Constraints** *(Published `2026-10-25` — `turning-decisions-into-constraints`)*
   - **Subtitle:** Why Prose Isn't Enough to Protect Your Design, and Why Every Automated Gate Has a Blind Spot
   - **Layer:** Anchor (Why codify + matching constraints to decisions)
   - **Core Idea:** Why passive architecture fails; why normal hygiene misses architectural guarantees; matching each decision to the cheapest, earliest constraint that can actually hold it.

2. **Locking the Boundary** *(Published `2026-11-08` — `locking-the-boundary`, redirects `the-directory-is-the-diagram` & `the-formal-contract` via `aliases`)*
   - **Subtitle:** Moving Architectural Boundaries from Human Eyes to the Compiler and Build Graph
   - **Layer:** 1 (Compiler & Build-Graph Symbol Control)
   - **Core Idea:** Briefly contrasts `types/`/`utils/` camouflage vs. boundary-shaped trees, then locks down representation independence and surface area via scoped visibility (`pub(in ...)`, `internal/`, JPMS), opaque handles (`SnapshotId`), build-graph locks (`exports`, Cabal, Cargo), and scoped test access.
   - **The Wall:** Local symbol control only; cannot prevent global dependency cycles or behavioral/data-semantic leaks.

3. **Enforcing the Dependency Graph** *(Published `2026-11-22` — `enforcing-the-dependency-graph`)*
   - **Subtitle:** Capping Blast Radius and Protecting Cost of Change at Build Time
   - **Layer:** 2 (Static Graph Rules)
   - **Core Idea:** Capping blast radius, protecting stability/cost of change, and catching transitive invariant leaks on the static dependency graph (ArchUnit, `import-linter`, Cargo DAG + Clippy `disallowed_methods`, `dependency-cruiser`)—plus ratcheting legacy violations (`FreezingArchRule` / baselines).
   - **The Wall:** Blind to indirection (DI, reflection, event buses), shared external state, and leaky public signatures.

4. **Encoding Boundaries in Types** *(Published `2026-12-06` — `encoding-boundaries-in-types`)*
   - **Subtitle:** Using Capabilities, Restricted Types, and Wrapper Boundaries When Dependency Arrows Are Already Clean
   - **Layer:** 3a (Internal Semantics)
   - **Core Idea:** Closing three boundary leaks inside valid arrows (**Authority Leaks**, **Over-Broad Access & Skipped Phases**, **Encoding Drift**) via restricted types, capability splits, `ParsedPlan -> ResolvedPlan`, and `RecordStore` wrappers—plus **When Types Become Accidental Load-Bearing Walls**.
   - **The Wall:** Signature rigidity and ergonomic tax; types vanish at the serialization/wire edge.

5. **Contracts Across the Wire** *(New)*
   - **Subtitle:** Protecting Service Boundaries with Schemas and Contract Tests
   - **Layer:** 3b (Process Edges)
   - **Core Idea:** Protecting boundaries across independently deployable units using Protobuf/OpenAPI, Schema Registries, and Consumer-Driven Contract Testing (Pact).
   - **The Wall:** Protects the edge, not internal behavioral intent.

6. **Boundaries at Runtime** *(New)*
   - **Subtitle:** Enforcing Data Isolation, Traces, and Policy at Execution Time
   - **Layer:** 4 (Execution & Platform Gates)
   - **Core Idea:** Catching the coupling static analysis misses: per-module DB schemas/roles, runtime trace/SQL assertions in integration tests, and Policy-as-Code (OPA/Rego).
   - **The Wall:** Late feedback and path-coverage limits.

7. **Proving the Protocol** *(New)*
   - **Subtitle:** Model Checking and Formal Verification—and the Model–Code Gap
   - **Layer:** 5 (Mathematical Proof)
   - **Core Idea:** Exhaustive state-space and protocol guarantees via Model Checking (TLA+, Alloy) and Deductive/Bounded Verification (Kani/Verus, Dafny, Lean).
   - **The Wall:** The Model–Code Gap and economic scope limits.

8. **Semantic & AI Gates** *(New — dedicated closing post linking `compiled-intent`)*
   - **Layer:** 6 (Semantic Intent)
   - **Core Idea:** Where deterministic tools (Layers 1–5) hit their ceiling, cross-cutting ADR intent begins. Covers semantic linters, LLM-assisted review, why context-stuffing fails, and probabilistic blind spots—linking *Compiled Intent* (`2026-10-10`) as one concrete approach, plus the series wrap-up on *accidental load-bearing walls vs. over-codifying*.

---

## Maintenance Notes
* Legacy drafts (`making-boundaries-visible/`, `the-blueprint/`, `the-formal-contract/`) have been removed and redirected via `aliases` on `locking-the-boundary`.
* **Series Wrap-Up Note:** Revisit the tension between preventing *accidental load-bearing walls* and *over-codifying* into rigid bureaucracy (codify cross-subsystem seams & side-effect boundaries, leave the inside of each subsystem fluid for "thinking through doing").
