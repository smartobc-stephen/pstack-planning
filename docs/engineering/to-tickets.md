# To tickets

## What it does

`to-tickets` publishes implementation issues for the vertical slices in a pstack execution plan. Every ticket links directly to the product spec and execution plan.

It preserves the plan's real ordering and dependencies. It does not redesign product behavior or create a parallel implementation plan.

Each ticket explains what it delivers now, which nearby work belongs to later tickets, and which shared rules apply. Detailed design stays in the linked execution plan, with links to the relevant sections.

## When to reach for it

Run `/to-tickets` after a product spec and its linked pstack execution plan exist. Run `/setup-planning-tracker` first.

The implementation issues live in the same configured tracker as the product spec and execution plan. The code, branches, pull requests, and CI remain on GitHub.

## Common questions

**How much work belongs in one ticket?**

One meaningful vertical slice that delivers observable behavior. A small prerequisite is valid when the next slice consumes it.

**What if the plan does not settle the boundary?**

Return the specific ownership or completion gap to pstack-codex `plan-work`. Do not assign it silently while drafting tickets or reopen settled choices. Code lookup and runtime checks remain implementation work.

**Do tickets need an extra approval step?**

No. Invoking the skill authorizes ordinary publication. Resolve product, permission, or policy questions before publishing when they remain open.

**How are blockers stored?**

Use the tracker's parent and blocking relations when they are available. Otherwise, link the related issues in the ticket body.

**How is the handoff checked?**

For substantive multi-ticket work, one reader with fresh context reads the final spec, plan, and affected tickets. It explains what belongs now and later, the checks needed to finish, and any missing or contradictory ownership. Verify its concerns before treating them as blockers, and correct confirmed gaps in the owning document. This adds no user approval step.

Published bodies, links, parents, and blockers are also checked. Recheck affected tickets after late edits.

## It's working if

- Every ticket names an outcome and acceptance evidence.
- Scope names concrete current work, relevant deferred owners, and shared rules with precise parent links.
- Every ticket links directly to the product spec and execution plan.
- Dependencies correspond to actual blockers.
- The tracker shows the parent and blocking relations where it supports them.
- A fresh reader can explain the substantive handoff, and confirmed scope gaps return to the document that owns them.
