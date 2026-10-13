---
name: domain-modeling
description: Create and maintain GLOSSARY.md for settled product and business terms. Use when terminology is ambiguous, disputed, or changed.
---

# Domain Modeling

Use this skill when a term's meaning affects product behavior or when people use different words for the same domain concept. Reading an existing glossary for vocabulary does not require this skill. This skill maintains terminology, not ADRs, product specs, or execution plans.

1. Read the repository instructions and the relevant `GLOSSARY.md`, if one exists. Check the term against the applicable accepted product or decision issue and the current code. If those sources disagree, surface the conflict. Do not infer intended product meaning from legacy code alone.
2. Ask for the intended meaning when it remains unclear. Use a concrete edge case if it helps distinguish two meanings. Do not invent a canonical term to avoid a question.
3. Once the term is settled, update the glossary in the same work session. For a read-only request, report the proposed entry instead of editing. Keep product decisions and their reasons in the active issue or discussion.
4. Preserve the existing glossary's structure and unrelated entries. If no glossary exists, create `GLOSSARY.md` at the repository root when the first term is settled. If `GLOSSARY-MAP.md` exists, follow it to the right context; ask when the context is unclear. Do not create a map speculatively.
5. For a request to scaffold an existing repository, gather candidate terms from accepted material and confirm any uncertain meaning before writing. Define each term in one or two sentences. Add rejected synonyms under `_Avoid_` when they help prevent confusion. Keep implementation details, acceptance criteria, and design decisions out of the glossary. Check the edited entry against its source and the surrounding terms.

For a new glossary, a small starting shape is enough:

```markdown
# <Project> Glossary

## Language

**Term**:
One or two sentences defining the concept.
_Avoid_: Rejected synonym
```
