# To spec

## What it does

`to-spec` publishes one product spec issue from decisions already settled in the discussion or a completed wayfinder map. It describes what the product must do and how success is shown.

The product spec uses established terms from `GLOSSARY.md`. If a settled decision adds a term, `domain-modeling` records it before publication. The product spec remains separate from the pstack execution plan; the two issues link to each other by URL when an execution plan exists.

## When to reach for it

Run `/to-spec` when you only need to publish a product spec from settled decisions. For a wider handoff, start with pstack-codex `plan-work` and say which artifacts you need.

Run `/setup-planning-tracker` first. `to-spec` uses the selected tracker to publish the issue.

## Common questions

**Does the product spec include architecture?**

No. The product spec covers users, behavior, constraints, accepted decisions, acceptance evidence, scope, and unresolved questions. `plan-work` decides and records the applicable architecture, program design, and vertical slices.

**What if a product question remains open?**

Resolve it with pstack-codex `shape-work` or through the relevant Wayfinder decision issue.

## It's working if

- One tracker issue states the product outcome and acceptance evidence.
- It contains no source paths or slice order that can drift.
- If an execution plan exists, the two issues link to each other.
