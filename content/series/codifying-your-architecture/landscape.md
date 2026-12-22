---
title: "Codifying Architecture: First-Principles Landscape"
build:
  render: never
  list: never
---

# Codifying Architecture: First-Principles & Historical Landscape

## Core Definition

Architecture is a set of **constraints** designed to protect **Cost of Change (Reversibility)**, **Blast Radius (Isolation)**, and **System-Wide Invariants** (determinism, auditability, trust, protocol safety). Unlike functional requirements (which govern *what* the system computes and are verified by behavioral tests), architectural constraints govern *what the system is allowed to be* so it stays evolvable and safe over time.

Normally, those constraints live in prose, diagrams, and human memory (whiteboards, ADRs, code reviews).

**Codifying architecture** means translating those constraints from *social agreements* into *machine-verifiable artifacts*, so that violating an architectural decision triggers an automated failure rather than silent rot.

---

## The 6-Layer Enforcement Spectrum

Each layer emerged to solve the blind spots of the layer before it:

| Layer | Mechanism | What It Governs | Key Concepts & Tools | Where It Hits a Wall |
| :--- | :--- | :--- | :--- | :--- |
| **1. Visibility & Scope** | Compiler / linker / build-graph symbol control | Who can name a symbol | Parnas (1972) *Information Hiding*; Liskov & Zilles (1974) ADTs; Java `package-private` & JPMS; Go `internal/`; Rust `pub(in ...)`; Node `exports` / Cargo / Bazel `visibility` | Local only. Cannot express global topology (e.g., acyclicity) or prevent transitive type leaks. |
| **2. Static Topology** | Querying AST / bytecode / import graphs | Dependency direction, cycles, layering, placement | Dependency Structure Matrices (Steward 1981, Lattix); *Architectural Fitness Functions* (Ford, Parsons, Kua 2017); ArchUnit, NetArchTest, `import-linter`, `dependency-cruiser`, Semgrep | Blind to indirection (DI, reflection, event buses) and shared external state (DB tables, Redis keys). |
| **3. Types, Effects & Contracts** | Encoding invariants into signatures & wire schemas | Data shapes, state transitions, side-effect capabilities, API edges | ADTs, GADTs, Phantom Types, Effect Systems (`IO`, ZIO, Koka), DTOs/Value Objects, Protobuf/OpenAPI, Schema Registry, Pact | Ergonomic/boilerplate tax in mainstream stacks; blind to cross-cutting operational intent. |
| **4. Runtime & Platform Gates** | Observing actual execution & infra policies | Runtime isolation, query/span limits, deployment/network rules | Per-module DB schemas/roles, OpenTelemetry span/SQL assertions in tests, OPA/Rego, K8s admission controllers | Late feedback (integration/CI/prod); only covers executed paths. |
| **5. Formal Verification** | Exhaustive state-space exploration & mathematical proofs | Protocol safety, liveness, concurrency, math/crypto invariants | *Model Checking:* TLA+/PlusCal, Alloy, Spin, FizzBee. *Deductive/Bounded:* Lean 4, Coq, Dafny, F*, Liquid Haskell, Kani/Verus | **Model-Code Gap** (for TLA+/Alloy); state-space explosion and cost make it prohibitive for general app code. |
| **6. Semantic / AI Gates** | Retrieving & evaluating cross-cutting ADR intent against code | Semantic invariants that syntax and types cannot express | Custom semantic linters, *Executable Documentation*, *Compiled Intent* (AST-scoped invariant retrieval for coding agents) | Probabilistic; depends on clear specs and accurate retrieval. |

---

## Key Distinctions (What Is *Not* Codifying)

* **Organizational Patterns (Conway's Law / Team Topologies):** Socio-technical design, not a codified mechanism—except for thin repo-level ownership gates like `CODEOWNERS`.
* **Manual Governance Boards:** Human review committees are the opposite of codifying. Only *automated* checks (e.g., Schema Registries, automated migration linters) belong here.
