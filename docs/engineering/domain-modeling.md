# Domain modeling

## What it does

`domain-modeling` creates `GLOSSARY.md` when the first product or business term is agreed. It maintains the file as later discussions clarify or replace terms. It challenges ambiguous words against accepted decisions, code, and existing definitions before writing.

The glossary holds definitions and rejected synonyms. Product decisions stay in the tracker. pstack-codex owns architecture and program design. This adaptation leaves out upstream `domain-modeling`'s ADR-writing behavior.

## When to reach for it

The skill is available to the agent when a term is disputed or newly settled. Invoke `/domain-modeling` explicitly when terminology is the main task or when automatic selection misses it. `grill-with-docs` and `wayfinder` call it only when their discussion settles a term. `to-spec` uses existing glossary terms and updates a newly settled term before publication.

Setup does not create a glossary. The first agreed term does. Existing `GLOSSARY.md` files keep their structure.

Repositories using the old glossary names `CONTEXT.md` / `CONTEXT-MAP.md` can rerun `/setup-planning-tracker` to migrate them and update existing references. General project context documents keep their names.

## It's working if

- A settled term appears in `GLOSSARY.md` during the discussion.
- An unresolved term remains a question rather than a confident definition.
- The glossary stays short and does not become a second spec or decision log.
