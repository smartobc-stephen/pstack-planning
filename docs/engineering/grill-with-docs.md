# Grill with docs

## What it does

`grill-with-docs` resolves the product questions that would change a product spec. It reads the existing product and repository context, asks only the questions that remain, and records the resulting decisions in the active discussion or wayfinder decision issue.

It does not force a glossary, ADR, or local planning document. It updates existing domain documentation only when a durable decision belongs there.

## When to reach for it

Run `/grill-with-docs` when you can settle a change's product decisions in one conversation. Use `/wayfinder` when several sessions are needed to discover and resolve the decisions.

Run it before `/to-spec`. Do not use it to decide system architecture, program design, or implementation slices. pstack-codex `plan-work` handles those after the product spec is ready.

## Common questions

**Where do decisions go?**

When the work has a wayfinder decision issue, write the decision there. Otherwise, keep it in the active discussion until `/to-spec` publishes the product spec.

**Does it create repository documentation?**

Only when the repository already uses local domain documentation and the decision needs to live there. The tracker is the durable planning home for this add-on.

## It's working if

- The product outcome and acceptance evidence are clear.
- The remaining questions are small and necessary.
- The record says what was decided, why, and what remains open.
- The next step is a product spec or a wayfinder decision issue.
