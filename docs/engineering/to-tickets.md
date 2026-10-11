# To tickets

## What it does

`to-tickets` publishes implementation issues for the vertical slices in a pstack execution plan. Every ticket links directly to the product spec and execution plan.

It preserves the plan's real ordering and dependencies. It does not redesign product behavior or create a parallel implementation plan.

## When to reach for it

Run `/to-tickets` after a product spec and its linked pstack execution plan exist. Run `/setup-planning-tracker` first.

The implementation issues live in the same configured tracker as the product spec and execution plan. The code, branches, pull requests, and CI remain on GitHub.

## Common questions

**How much work belongs in one ticket?**

One meaningful vertical slice that delivers observable behavior. A small prerequisite is valid when the next slice consumes it.

**Do tickets need an extra approval step?**

No. Invoking the skill authorizes ordinary publication. Resolve product, permission, or policy questions before publishing when they remain open.

**How are blockers stored?**

Use the tracker's parent and blocking relations when they are available. Otherwise, link the related issues in the ticket body.

## It's working if

- Every ticket names an outcome and acceptance evidence.
- Every ticket links directly to the product spec and execution plan.
- Dependencies correspond to actual blockers.
- The tracker shows the parent and blocking relations where it supports them.
