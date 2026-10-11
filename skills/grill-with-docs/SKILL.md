---
name: grill-with-docs
description: Resolve the product questions that could change a product spec. Read existing product and repository context first, then record the resulting decisions in the active planning artifact.
disable-model-invocation: true
---

# Grill With Docs

Use this skill when a proposed change has unresolved product questions that could change its users, behavior, scope, or acceptance evidence. It is a conversation, not a code-design phase.

Read the repository instructions and existing product material before asking questions. Read the configured planning tracker in `docs/agents/planning-tracker.md` when it exists. If the work has a wayfinder decision issue, use that issue as the durable record. Otherwise, keep the decisions in the active discussion until `/to-spec` publishes them.

## Process

1. State the proposed outcome and the evidence that would show it works.
2. Read the relevant product material, user-facing behavior, and repository constraints. Do not create a glossary, ADR, or other planning document only because this skill ran.
3. Ask the smallest set of questions that resolves the remaining uncertainty. Cover users, behavior, scope, failure cases, and acceptance evidence when they are relevant. Explain why each question matters when the reason is not obvious.
4. Record each settled decision in the active discussion or decision issue. Record the decision, its reason, and any remaining uncertainty. Do not make a decision for the user when product intent is unknown.
5. When the repository already uses local domain documentation and a durable decision needs to live there, update that documentation. Otherwise, leave the tracker issue or discussion as the record.
6. Hand off to `/to-spec` when product intent is settled. Use `/wayfinder` when the effort needs several sessions and the next questions are still unclear.

Do not write system architecture, program design, file layouts, or implementation slices here. pstack-codex `plan-work` owns those decisions after the product spec is ready.
