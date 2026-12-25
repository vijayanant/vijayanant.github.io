---
title: "Turning Decisions into Constraints"
seo_title: "Turning Architectural Decisions into Enforceable Constraints"
slug: "turning-decisions-into-constraints"
subtitle: "Why Prose Isn't Enough to Protect Your Design, and Why Every Automated Gate Has a Blind Spot"
date: 2026-01-10
draft: false
series: ["Codifying Your Architecture"]
series_order: 1
categories: ["Software Architecture"]
tags: ["enforceable-architecture", "architectural-drift", "decision-making", "adr", "invariants", "constraints"]
description: "Why architectural decisions quietly decay in prose and diagrams, and what it actually takes to turn design intent into machine-verifiable constraints."
featured_image: "featured.jpg"
pillar: craft
pillar_role: foundational
level: "Intermediate"
---

{{< figure
    src="featured.jpg" alt="Close-up of a railway track diverging at a switch"
    caption="Photo by [Wolfgang Rottmann](https://unsplash.com/@quadratmedia?utm_source=unsplash&utm_medium=referral&utm_content=creditCopyText) on [Unsplash](https://unsplash.com/photos/close-up-photography-of-train-railway-kGEiSgwHWgE?utm_source=unsplash&utm_medium=referral&utm_content=creditCopyText)"
    lazy="false"
    width=800
>}}

You spend two weeks debating trade-offs, [running a spike]({{< ref "/posts/from-patterns-to-practice/the-spike" >}}), and [documenting the decision]({{< ref "/posts/from-patterns-to-practice/documenting-your-decision" >}}) in an ADR. Everyone agrees and merges the PR.

Six months later, you open the codebase and find it doing the exact opposite of what you decided.

Why does that happen?

When you ask engineers *"Where does architecture live?"*, you usually get two answers. One camp says *"it lives between interacting systems."* The other gives a more textbook answer: *"it lives in documentation"* (diagrams, ADRs, C4 models, wikis).

Martin Fowler, quoting Ralph Johnson in his [Software Architecture Guide](https://martinfowler.com/architecture/), adds a third answer:

{{< quote type="block" >}}
"In most successful software projects, the expert developers working on that project have a shared understanding of the system design. This shared understanding is called 'architecture.'"

– Ralph Johnson
{{< /quote >}}

## Why Passive Architecture Fails

[Shared understanding]({{< ref "/posts/the-real-bottleneck-isnt-code" >}}) matters. Yet if that understanding only stays in diagrams, ADRs, or a senior engineer's head, it sits there passively. Every time someone touches the codebase, they still have to remember those hard-to-change decisions, look them up, and apply them by hand.

I've written those ADRs, and I've also been the tired engineer merging the hotfix during an incident that quietly broke them. Under real time pressure, nobody is going to cross-check every design doc before shipping a fix. Nobody breaks the design out of malice. Drift happens one convenient shortcut at a time, until the system quietly becomes something nobody designed.

**Codifying architecture** is how you stop relying on human memory. You take a design decision out of passive prose and turn it into a constraint that a machine checks for you, so breaking it fails loudly.

{{< note type="warning" title="What Codifying Is Not" >}}
Adding an architecture review board or a mandatory PR checklist is not codifying architecture. That's just scaling manual bureaucracy. Codifying means moving the check onto the machine so humans don't have to police it by hand.
{{< /note >}}

{{< figure src="drift-timeline.svg" alt="Timeline comparing passive ADR drift with green CI against a codified constraint failing loudly before merge." caption="Passive prose lets a shortcut spread while CI stays green; a codified constraint stops the first violation before merge." >}}

## Why Normal Hygiene Still Misses It

If we already have compilers, linters, and test suites, isn't this just another modularity tutorial?

Not really. Most teams try to solve drift by picking a linter, writing a few boundary rules, and calling it done. Even disciplined teams get blindsided, not because they were careless, but because normal engineering practices don't catch architectural guarantees.

Let me give you two examples. Simple ones.

Take determinism. In [Akshara](https://github.com/vijayanant/akshara), a local-first cryptographic state engine I'm building, the `aadhaara` math kernel has to stay pure and produce the exact same bytes for the same input on any machine. None of your normal coding practices can catch a new `created_at` field populated with `Instant.now()` inside a nested helper. Standard unit tests pass (they assert on parsed fields, not raw serialized bytes). Integration tests pass too. You didn't bypass any module boundary; private fields stayed private and public things stayed public. Yet the core guarantee just broke silently.

Here is another one: an audit invariant. The rule states that every state mutation must emit an outbox event. After a few months, someone ships a raw SQL hotfix in a background job to bulk-update expired rows. The fix compiles, the dependency graph didn't change, and CI passes. Meanwhile, the audit trail is silently missing rows.

Normal testing and modularity didn't catch either of those. Behavioral tests only verify what the system computes today. Those two rules mattered because they were **load-bearing**: decisions protecting **cost of change, blast radius, and system-wide invariants** that stay silent until it is expensive to fix them. Some walls are built load-bearing on purpose; others become load-bearing by accident once the rest of the codebase grows on top of them.

Most of these rules don't even start out labeled "architecture." You simply design for failure. In Akshara, for example, asking *"what happens if a laptop gets stolen?"* led us to [split everyday signing keys from the higher-authority key]({{< ref "/posts/exploring-the-sovereign-web/cryptographic-identity" >}}) that can revoke devices. Both are technically identical cryptographic keys, yet keeping their roles separate caps the blast radius of a lost device. That failure-containment rule became load-bearing, and this series is about enforcing rules like it automatically in code instead of leaving them in a spec.

## Matching the Constraint to the Decision

As if that wasn't already hard enough, architectural decisions are not all made of the same material. Some are structural (where code lives, what is exposed, dependency direction). Others are about data shapes, allowed side effects, and ownership. Still others only show up at runtime.

Guarding one kind of decision with a tool built for another gives you false confidence. The build stays green while the architecture drifts right under your nose.

{{< figure src="enforcement-spectrum.svg" alt="The five enforcement layers from compile-time scope and dependency graphs to runtime DB controls and formal proofs." caption="Each architectural decision belongs to the earliest layer that can actually see it break." >}}

So the real question for any invariant is:

{{< quote type="pull" >}}
What is the cheapest, earliest constraint that makes breaking it impossible, or at least loud enough for us to notice?
{{< /quote >}}

Look back at those two examples. You don't protect determinism with a better code review checklist; you ban clock and I/O calls from `aadhaara` (or pass time in explicitly) so `Instant.now()` won't even compile or pass lint. And you don't protect an outbox invariant with package visibility either, because raw SQL walks right past packages. You lock down the database role so background jobs can't mutate domain tables directly, or generate outbox rows via a database trigger or CDC rather than application code.

This series of posts is my exploration into the constraints we use to protect those decisions, along with what each one actually costs and where it stops working.

{{< newsletter type="simple" >}}
