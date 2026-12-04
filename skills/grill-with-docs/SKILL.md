---
name: grill-with-docs
description: Use when the user explicitly asks for a product interview grounded in existing docs and code. Runs pstack-codex shape-work.
disable-model-invocation: true
---

# Grill with Docs

Read and run pstack-codex **shape-work**. Give it the proposed outcome, relevant product material, and any linked Wayfinder decision issue. Return its product decisions in the conversation or to the calling Wayfinder workflow.

If **shape-work** is unavailable, report that this command requires pstack-codex. Use **to-spec** only when the request includes publishing the settled decisions.
