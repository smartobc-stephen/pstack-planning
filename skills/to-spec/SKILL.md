---
name: to-spec
description: Publish a settled product spec to the configured tracker and link it to a separate pstack execution plan when the work needs one.
disable-model-invocation: true
---

# To Spec

Turn settled product decisions into one product spec issue. Do not interview the user again, redesign the system, or invent missing decisions. If a material product question is still open, return to `/grill-with-docs` or the relevant wayfinder decision issue.

Read `docs/agents/planning-tracker.md` before publishing. It names the tracker and the checked relation modes. Inspect the available tracker tools before each write. Use established terms from `GLOSSARY.md` when it exists. If an accepted decision settles a new term, use `domain-modeling` to update the glossary before publishing.

## Product spec

Write the spec for people who need to understand what the product must do. Include only the sections that clarify this work. A product spec commonly covers:

- the problem and intended outcome;
- users and affected workflows;
- required behavior, constraints, and failure behavior;
- accepted decisions and their reasons;
- acceptance evidence; and
- out-of-scope work and open questions.

Do not put system architecture, program design, source paths, or slice order in the product spec. pstack-codex `plan-work` records those in the execution plan when the work needs a durable plan.

## Publish and link

1. Publish the product spec as one issue in the configured tracker.
2. If a pstack execution plan already exists, add its URL to the product spec and add the product spec URL to the execution plan. Confirm that both links resolve before reporting success.
3. If the work needs a durable execution plan but none exists, hand off to pstack-codex `plan-work`. Do not create an implementation plan in this skill.
4. Keep the product spec and the execution plan as separate issues. Do not copy either issue into another tracker.

Small, fully settled work can remain in chat. Publish a product spec when the work needs a durable shared record or must hand off to a later planning or implementation session.
