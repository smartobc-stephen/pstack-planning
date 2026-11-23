# Upstream review

## Review state

- Source: [mattpocock/skills](https://github.com/mattpocock/skills), branch `main`.
- Scope: the six shipped skills and their upstream supporting material. The local `setup-planning-tracker` replaces upstream `setup-matt-pocock-skills`. Classify other upstream changes for scope without auditing their implementation.
- Reviewed through: `59db609eb1e18aaf59b63284d0e52255aff0c63c`.
- Reviewed on: 2026-11-23.
- Initial fork revision: `49dd158d1076134a641b33efb035946536778336`.

The reviewed-through revision is the starting point for the next review. It records assessment, not wholesale adoption. Advance it only after every commit in the range has a disposition within scope. Fetching alone does not complete a review. A review that adopts nothing still advances this revision. Keep deferred items below until resolved.

## Current adaptation decisions

Keep the six-skill planning scope, deliberate tracker selection, separate linked product spec and execution plan, and glossary maintenance without ADR creation. pstack-codex owns architecture, program design, and vertical slices. See [the adaptation rationale](./README.md#why-this-fork-differs-from-upstream) and [repository scope](./SCOPE.md).

## Latest review: 2026-11-23

The [comparison from the previous review](https://github.com/mattpocock/skills/compare/5beb35b040e3de97e54fa9e386d7e42d15c295c2...59db609eb1e18aaf59b63284d0e52255aff0c63c) contains two commits.

| Upstream commit | Disposition | Reason |
| --- | --- | --- |
| [ed0de59](https://github.com/mattpocock/skills/commit/ed0de59eb5de8c2730a650cc69f588ffa64c1040) | Adopted with adaptation | Port repository reachability, legacy glossary migration, native GitHub relations, open-blocker reads, comment-before-close, and PR-body reads into `setup-planning-tracker`. Keep deliberate tracker selection and allow refresh without changing it. Exclude GitLab support, PR triage machinery, and upstream release packaging. The rewritten domain docs already explain the glossary's purpose; add migration guidance. |
| [59db609](https://github.com/mattpocock/skills/commit/59db609eb1e18aaf59b63284d0e52255aff0c63c) | Excluded | The user chose to skip the additional per-session GitHub target check and upstream-specific warning because wrong-repository issue creation has not been observed in their workflow. Our setup already verifies the intended repository and selects the `gh` default when needed; publishers read the configured tracker. This is a setup-time check, not the same per-session safeguard. Upstream issue forms, contribution rules, and release packaging are outside this add-on's scope. |

Outcome: plugin version `0.3.1`. The six-skill scope and product spec / execution plan contract are unchanged. Existing repositories receive the updated tracker guidance when setup is rerun.

Reviewing `59db609` changes only this record; it requires no further plugin release or runtime checks.

## Previous review: 2026-10-21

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
