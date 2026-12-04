# Wayfinder

## What it does

`wayfinder` organizes an uncertain product effort that needs several sessions. It creates a map issue and focused decision issues, then moves those decisions toward a product spec.

The map is planning work. Its issues resolve product direction, scope, and acceptance evidence. When a decision settles a domain term, `domain-modeling` updates `GLOSSARY.md`; the issue keeps the decision and its reason. The map does not create implementation tickets.

## When to reach for it

Run `/wayfinder` when you can name the destination but cannot yet name every product decision needed to reach it. It uses pstack-codex `shape-work` to resolve individual decisions.

Run `/setup-planning-tracker` first so the map and decision issues use the configured tracker.

## Common questions

**Must the map use a fixed template?**

No. Keep enough information for the next session to find the destination, resolved decisions, open questions, and next useful question.

**What ends a map?**

The map ends when no material product decision remains. Wayfinder uses `to-spec` to publish the result when authorized and links it from the map.

**Can the map include research?**

Yes. Check small facts directly; use authoritative sources, runtime evidence, or a prototype for a specific decision question. Use pstack-codex `how` directly for subsystem explanations and `why` for historical rationale. A separate research skill, branch, or local findings document is not required.

Delegated investigations start with fresh context and a brief carrying the question, relevant decisions, sources, and expected evidence. The lead records findings in the decision issue. Independent questions continue while those depending on a pending result wait.

## It's working if

- Each decision issue asks one question that changes the product direction or scope.
- The map links to the decision issues and its final product spec.
- A resolved issue records the evidence, decision, reason, and effects.
- Investigations inform product choices without deciding them for the user or adding nested delegation.
- Implementation tickets appear only after the execution plan exists.
