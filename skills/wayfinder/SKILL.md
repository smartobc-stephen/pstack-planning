---
name: wayfinder
description: Organize a long, uncertain product effort as a map issue and focused decision issues until it is ready for a product spec.
disable-model-invocation: true
---

# Wayfinder

Use wayfinder for an uncertain product effort that needs several sessions. It organizes decisions before implementation. Use pstack-codex **shape-work** when one conversation can settle the product questions.

Read `docs/agents/planning-tracker.md` for the selected tracker and checked relation modes. Load an existing map and its decision issues when resuming. Check authorization and available tracker tools before each write.

## Artifacts

Create one map issue and only the decision issues that are clear enough to state now. The map names the destination, records decisions already made, and links to the product spec when the map is complete. A decision issue contains one question that changes the product direction, scope, or acceptance evidence.

Use the parent and blocking modes in `docs/agents/planning-tracker.md`. For `body`, link the decision issue from the map body and name its blockers in the issue body. Do not create implementation tickets in a wayfinder map.

## Process

1. Define the destination. Name the product decision or product spec that ends the map.
2. Inspect existing product material and repository context. Ask broad questions to find the decisions that block the destination.
3. Publish or update the map and its immediately actionable decision issues when authorized. Otherwise keep the proposed updates in the conversation. Leave future questions in the map until they can be stated precisely.
4. Work one decision issue at a time unless independent investigations make parallel work useful. Use pstack-codex **shape-work** with the issue and its evidence to settle the question. Record the decision, reason, evidence, and effects on other issues. Close the issue after recording its resolution.
5. Update the map as decisions change what remains. Add newly clear decision issues. Close work that falls outside the destination.
6. When no material product decisions remain, use **to-spec** to publish the settled spec and link it from the map when publication is authorized. Return the settled decisions and any spec link to the calling workflow.

The map does not require a fixed body template. Keep it short enough that a later session can find the destination, open decisions, resolved decisions, and the next useful question.
