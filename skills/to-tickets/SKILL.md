---
name: to-tickets
description: Publish implementation tickets for the vertical slices in a pstack execution plan. Each ticket links to the product spec and execution plan.
disable-model-invocation: true
---

# To Tickets

Turn a settled pstack execution plan into implementation tickets. This skill does not create the product spec or execution plan, and it does not redesign either one.

Read the configured tracker in `docs/agents/planning-tracker.md`, the execution plan, and its linked product spec. Stop when either link is missing or inaccessible. Restore the two-way links before creating tickets.

## Process

1. Find the execution plan's vertical slices. Keep their sequence and real dependencies unless new evidence makes the plan incorrect.
2. Draft one implementation issue per meaningful slice. Name the work delivered now, nearby work left to other tickets, shared rules, acceptance evidence, and the blockers that actually prevent it from starting.
3. When the requested granularity is uncertain, resolve it with the user. Otherwise, publish the tickets without an extra approval step. Do not split work merely to create more tickets.
4. Publish tickets in dependency order. Reuse existing issues for their matching slices when resuming. Use the parent and blocking modes in `docs/agents/planning-tracker.md`. For `body`, record clear links in the issue description.
5. Link every ticket directly to both the product spec and execution plan. Make the execution plan the ticket's parent when the configured parent mode is `native`.
6. Re-read the published bodies and check them against the final drafts. Check that every link resolves, each parent relation is correct, and each listed blocker exists. Complete the handoff check below for substantive multi-ticket work.

Use vertical slices that deliver observable behavior. A prerequisite that only enables the next slice is acceptable when the next slice consumes it. Do not prescribe an expand-and-contract compatibility period. Follow pstack-codex's clean-break migration rule when a migration is required.

## Scope

Describe the scope as work a new implementer can recognize. State what this ticket delivers and which nearby work belongs to named later tickets. Carry forward constraints needed to understand this ticket, and link the exact parent sections for detailed shared rules. Keep the full design in the execution plan.

If the plan leaves ownership or completion criteria genuinely undecided, return that specific gap to pstack-codex `plan-work`; do not silently allocate it while writing the ticket. Keep settled choices. Ordinary code lookup and runtime checks do not create missing product decisions.

## Handoff check

For a substantive multi-ticket handoff, give one fresh reader the final spec, plan, and affected tickets without the earlier conversation. In Codex, use `fork_turns: "none"`. One reader covers the related batch. Ask it to explain delivered and deferred work, required closing checks, and contradictory or missing ownership.

Verify the reader's concerns against the sources and correct confirmed gaps in the document that owns them. Recheck affected tickets after late edits. Reader questions are findings to verify, not automatic blockers. This check does not add a user approval step.

## Ticket body

Use this shape when the configured tracker does not provide fields for the same information. Omit scope entries that do not apply:

```markdown
## Product spec

<URL>

## Execution plan

<URL>

## Outcome

<The observable behavior this slice delivers.>

## Scope

- Deliver now: <Concrete behavior and responsibilities.>
- Left to later tickets: <Work and its owner, where relevant.>
- Shared rules: <Decisive constraints and exact parent-section links.>

## Acceptance evidence

- [ ] <Evidence that proves the behavior works.>

## Blocked by

<Linked ticket URLs, or `None`>
```
