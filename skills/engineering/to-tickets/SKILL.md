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
2. Draft one implementation issue per meaningful slice. A slice ticket names the behavior it delivers, the acceptance evidence, and the blockers that actually prevent it from starting.
3. When the requested granularity is uncertain, resolve it with the user. Otherwise, publish the tickets without an extra approval step. Do not split work merely to create more tickets.
4. Publish tickets in dependency order. Use the parent and blocking modes in `docs/agents/planning-tracker.md`. For `body`, record clear links in the issue description.
5. Link every ticket directly to both the product spec and execution plan. Make the execution plan the ticket's parent when the configured parent mode is `native`.
6. Re-read the published issues. Check that every link resolves, each parent relation is correct, and each listed blocker exists.

Use vertical slices that deliver observable behavior. A prerequisite that only enables the next slice is acceptable when the next slice consumes it. Do not prescribe an expand-and-contract compatibility period. Follow pstack-codex's clean-break migration rule when a migration is required.

## Ticket body

Use this shape when the configured tracker does not provide fields for the same information:

```markdown
## Product spec

<URL>

## Execution plan

<URL>

## Outcome

<The observable behavior this slice delivers.>

## Acceptance evidence

- [ ] <Evidence that proves the behavior works.>

## Blocked by

<Linked ticket URLs, or `None`>
```
