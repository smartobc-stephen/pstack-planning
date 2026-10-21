# Upstream review

## Review state

- Source: [mattpocock/skills](https://github.com/mattpocock/skills), branch `main`.
- Scope: the six shipped skills and their upstream supporting material. The local `setup-planning-tracker` replaces upstream `setup-matt-pocock-skills`. Classify other upstream changes for scope without auditing their implementation.
- Reviewed through: `5beb35b040e3de97e54fa9e386d7e42d15c295c2`.
- Reviewed on: 2026-10-21.
- Initial fork revision: `49dd158d1076134a641b33efb035946536778336`.

The reviewed-through revision is the starting point for the next review. It records assessment, not wholesale adoption. Advance it only after every commit in the range has a disposition within scope. Fetching alone does not complete a review. A review that adopts nothing still advances this revision. Keep deferred items below until resolved.

## Current adaptation decisions

Keep the six-skill planning scope, deliberate tracker selection, separate linked product spec and execution plan, and glossary maintenance without ADR creation. pstack-codex owns architecture, program design, and vertical slices. See [the adaptation rationale](./README.md#why-this-fork-differs-from-upstream) and [repository scope](./SCOPE.md).

## Latest review: 2026-10-21

The live GitHub comparison of the initial fork revision with the reviewed-through revision contained one commit. No adopted skill changed.

| Upstream commit | Disposition | Reason |
| --- | --- | --- |
| [5beb35b](https://github.com/mattpocock/skills/commit/5beb35b040e3de97e54fa9e386d7e42d15c295c2) | Excluded | Adds historical wiki memory to `chief-of-staff`, which this planning add-on does not ship. |

Outcome: no skill changes adopted. No plugin version bump or runtime checks were required.

## Outstanding deferred items

None.

## Adaptation history

- `bd4fbf4`: adapted the planning stages and tracker contract from the initial fork revision.
- `678c1d2`: removed unrelated upstream workflows and shipped the focused Codex add-on.
- `fa897a8`: restored glossary-only `domain-modeling` and connected it to product discovery and spec publication.

Follow [the update procedure](./README.md#updating-from-upstream) for subsequent reviews. Keep the reviewed-through SHA here rather than duplicating it in README commands.
