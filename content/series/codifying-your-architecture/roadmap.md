---
title: "Codifying Your Architecture: Series Roadmap"
build:
  render: never
  list: never
---

# Series Roadmap: Codifying Your Architecture

> **Living Plan:** Maps the 6-layer enforcement spectrum from [`landscape.md`](./landscape.md) into focused posts. Every post answers the same core question from a deeper altitude: how do we enforce **Cost of Change (Reversibility)**, **Blast Radius (Isolation)**, and **System-Wide Invariants** in code (and where does each mechanism go blind)?

## Narrative Arc

1. **Turning Decisions into Constraints** *(Drafted — `turning-decisions-into-constraints`)*
   - **Subtitle:** Why Prose Isn't Enough to Protect Your Design, and Why Every Automated Gate Has a Blind Spot
   - **Layer:** Anchor (Why codify + matching constraints to decisions)
   - **Core Idea:** Why passive architecture fails; why normal hygiene misses architectural guarantees; matching each decision to the cheapest, earliest constraint that can actually hold it.

2. **Locking the Boundary** *(Drafted — `locking-the-boundary`, will redirect `the-directory-is-the-diagram` & `the-formal-contract` via `aliases`)*
   - **Subtitle:** Moving Architectural Boundaries from Human Eyes to the Compiler and Build Graph
   - **Layer:** 1 (Compiler & Build-Graph Symbol Control)
   - **Core Idea:** Briefly contrasts `types/`/`utils/` camouflage vs. boundary-shaped trees, then locks down representation independence and surface area via scoped visibility (`pub(in ...)`, `internal/`, JPMS), opaque handles (`SnapshotId`), build-graph locks (`exports`, Cabal, Cargo), and scoped test access.
   - **The Wall:** Local symbol control only; cannot prevent global dependency cycles or behavioral/data-semantic leaks.

3. **Enforcing the Dependency Graph** *(Drafting — `enforcing-the-dependency-graph`)*
   - **Subtitle:** Capping Blast Radius and Protecting Cost of Change at Build Time
   - **Layer:** 2 (Static Graph Rules)
   - **Core Idea:** Capping blast radius, protecting stability/cost of change, and catching transitive invariant leaks on the static dependency graph (ArchUnit, `import-linter`, Cargo DAG + Clippy `disallowed_methods`, `dependency-cruiser`)—plus ratcheting legacy violations (`FreezingArchRule` / baselines).
   - **The Wall:** Blind to indirection (DI, reflection, event buses), shared external state, and leaky public signatures.

4. **Making Leaks Unrepresentable** *(New)*
   - **Subtitle:** Encoding Boundary and Capability Invariants in Types
   - **Layer:** 3a (Internal Semantics)
   - **Core Idea:** Stopping logic and schema leaks (`@Entity` leaks, primitive obsession) via boundary DTOs, state-machine/phantom types, and capability/effect discipline.
   - **The Wall:** Ergonomic/boilerplate tax in mainstream stacks; blind to cross-cutting operational intent.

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

8. **Semantic & AI Gates** *(Published — `compiled-intent`)*
   - **Layer:** 6 (Semantic Intent)
   - **Core Idea:** Where deterministic tools (Layers 1–5) hit their ceiling, cross-cutting ADR intent begins—and how AST-scoped invariant retrieval enforces it for both humans and coding agents.

---

## Maintenance Notes
* Keep `making-boundaries-visible/` until `locking-the-boundary` is finalized, then remove `making-boundaries-visible/`, `the-blueprint/`, and `the-formal-contract/` and add old URLs to `aliases` on `locking-the-boundary`.
* **Series Wrap-Up Note:** Revisit the tension between preventing *accidental load-bearing walls* and *over-codifying* into rigid bureaucracy (codify cross-subsystem seams & side-effect boundaries, leave the inside of each subsystem fluid for "thinking through doing").
