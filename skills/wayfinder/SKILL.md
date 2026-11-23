---
name: wayfinder
description: Organize a long, uncertain product effort as a map issue and focused decision issues until it is ready for a product spec.
disable-model-invocation: true
---

# Wayfinder

Use wayfinder for an uncertain product effort that needs several sessions. It organizes decisions before implementation. Use `/grill-with-docs` when one conversation can settle the product questions.

Read `docs/agents/planning-tracker.md` before publishing. It names the tracker and the checked relation modes. Inspect the available tracker tools before each write.

## Artifacts

Create one map issue and only the decision issues that are clear enough to state now. The map names the destination, records decisions already made, and links to the product spec when the map is complete. A decision issue contains one question that changes the product direction, scope, or acceptance evidence.

Use the parent and blocking modes in `docs/agents/planning-tracker.md`. For `body`, link the decision issue from the map body and name its blockers in the issue body. Do not create implementation tickets in a wayfinder map.

## Process

1. Define the destination. Name the product decision or product spec that ends the map.
2. Inspect existing product material and repository context. Ask broad questions to find the decisions that block the destination.
3. Publish the map and the immediately actionable decision issues. Leave future questions in the map until they can be stated precisely.
4. Work one decision issue at a time unless independent investigations make parallel work useful. Record the question, evidence, decision, reason, and effects on other issues. When the decision settles a domain term, use `domain-modeling` to update `GLOSSARY.md`. Close the issue after recording its resolution.
5. Update the map as decisions change what remains. Add newly clear decision issues. Close work that falls outside the destination.
6. When no material product decisions remain, publish a product spec with `/to-spec` and link it from the map.

## Facts and delegation

Look up discoverable facts instead of asking the user to supply them. Inspect files and tools directly for small checks. Use authoritative documentation or runtime probes for external APIs and live capabilities; source descriptions alone do not prove an integration works. A prototype may answer a specific decision question.

Invoke pstack-codex `how` directly for an explanation of existing subsystem behavior or structure; it already delegates, so do not wrap it in another subagent. Use `why` for historical rationale and tradeoffs, not every factual interpretation or Git lookup. No separate research skill, research branch, or local findings document is required.

Delegate a bounded investigation when separate context or independent work is useful. Start every investigation worker, including `how`'s worker, with fresh context. In Codex, use `fork_turns: "none"`. Supply the question, target repository and revision, relevant settled decisions, source pointers, allowed probes, and the evidence and uncertainty to return.

An investigation in progress is an unresolved prerequisite. Continue independent decision questions while it runs; wait for its result before asking or settling dependent questions. The lead reconciles findings with accepted decisions and records the evidence, uncertainty, and effects on the map in the relevant decision issue. Product choices remain with the user.

The map does not require a fixed body template. Keep it short enough that a later session can find the destination, open decisions, resolved decisions, and the next useful question.
