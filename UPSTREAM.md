# Upstream review

## Review state

- Source: [mattpocock/skills](https://github.com/mattpocock/skills), branch `main`.
- Scope: the six shipped skills and their upstream supporting material. The local `setup-planning-tracker` replaces upstream `setup-matt-pocock-skills`. Classify other upstream changes for scope without auditing their implementation.
- Reviewed through: `abeeaf95660ba9e8b7c753eb38f441ca707a8823`.
- Reviewed on: 2026-11-23.
- Initial fork revision: `49dd158d1076134a641b33efb035946536778336`.

The reviewed-through revision is the starting point for the next review. It records assessment, not wholesale adoption. Advance it only after every commit in the range has a disposition within scope. Fetching alone does not complete a review. A review that adopts nothing still advances this revision. Keep deferred items below until resolved.

## Current adaptation decisions

Keep the six-skill planning scope, deliberate tracker selection, separate linked product spec and execution plan, and glossary maintenance without ADR creation. pstack-codex owns architecture, program design, and vertical slices. See [the adaptation rationale](./README.md#why-this-fork-differs-from-upstream) and [repository scope](./SCOPE.md).

The local `to-tickets` refinement in version `0.3.3` makes current and deferred work explicit, links shared rules to parent sections, and checks substantive handoffs with a fresh reader. Allocation gaps return to pstack-codex `plan-work`; ticket publication does not redesign the plan or add user approval steps.

## Latest review: 2026-11-23

The [comparison from the previous review](https://github.com/mattpocock/skills/compare/5beb35b040e3de97e54fa9e386d7e42d15c295c2...abeeaf95660ba9e8b7c753eb38f441ca707a8823) contains 13 commits, including three merges. Every commit has a disposition below; shared decisions are grouped.

| Upstream commit | Disposition | Reason |
| --- | --- | --- |
| [ed0de59](https://github.com/mattpocock/skills/commit/ed0de59eb5de8c2730a650cc69f588ffa64c1040) | Adopted with adaptation | Port repository reachability, legacy glossary migration, native GitHub relations, open-blocker reads, comment-before-close, and PR-body reads into `setup-planning-tracker`. Keep deliberate tracker selection and allow refresh without changing it. Exclude GitLab support, PR triage machinery, and upstream release packaging. The rewritten domain docs already explain the glossary's purpose; add migration guidance. |
| [59db609](https://github.com/mattpocock/skills/commit/59db609eb1e18aaf59b63284d0e52255aff0c63c) | Excluded | The user chose to skip the additional per-session GitHub target check and upstream-specific warning because wrong-repository issue creation has not been observed in their workflow. Our setup already verifies the intended repository and selects the `gh` default when needed; publishers read the configured tracker. This is a setup-time check, not the same per-session safeguard. Upstream issue forms, contribution rules, and release packaging are outside this add-on's scope. |
| [7739eae](https://github.com/mattpocock/skills/commit/7739eaed7f8f3915437a8def198a6d0d7206dbc7) | Adopted with adaptation | Require fresh context and a bounded evidence brief for investigations in `grill-with-docs` and `wayfinder`. Check small facts directly, use pstack-codex `how` for subsystem explanations and `why` for historical rationale, and continue independent questions while dependent ones wait. The lead retains synthesis and product decisions remain with the user. Exclude upstream research orchestration and changes to unshipped workflows. |
| [d1478fc](https://github.com/mattpocock/skills/commit/d1478fcb140db0b93c0c8df17bcfd311844749d0) | Excluded | Upstream version bump, changelog, and consumed changesets. This fork maintains its own plugin versions and review record. No skill behavior changes. |
| [a496f55](https://github.com/mattpocock/skills/commit/a496f5513d4a4cf889bc48e189e579f4b0bdf6aa) | Excluded | Uses fresh implementers for tickets and review fixes in upstream `implement-spec`, which this add-on does not ship. Implementation orchestration belongs to pstack-codex. |
| [5ae4816](https://github.com/mattpocock/skills/commit/5ae481693d13b37d4d2c2c92d0b66d299c93e695) | Excluded | Changes shared-wiki use and procedures in unshipped `chief-of-staff`. |
| [4ae2317](https://github.com/mattpocock/skills/commit/4ae2317ddb22b046e26455e4f9c9b3aaaf62212d), [d18183f](https://github.com/mattpocock/skills/commit/d18183fe9d96e1240105a8534e53591e9b49afd7), [5863806](https://github.com/mattpocock/skills/commit/5863806dd4e15c63174bee4e7515a4256792ecfa), [9201b96](https://github.com/mattpocock/skills/commit/9201b96da4af2d663faa13bef984095bb69059b1), [3a05171](https://github.com/mattpocock/skills/commit/3a05171775a49076900759e0dd1b3ef8e2671323) | Excluded | Adds `software-factory`, then adjusts its terminology and fixes its frontmatter, including two merges. This skill and its supporting documents are outside the six-skill planning scope. |
| [3720905](https://github.com/mattpocock/skills/commit/37209058e45b7c60b36218b7392df0ebcceb247a), [abeeaf9](https://github.com/mattpocock/skills/commit/abeeaf95660ba9e8b7c753eb38f441ca707a8823) | Excluded | Adds frontmatter validation CI and its merge. This is optional maintenance, not a required skill fix. The checker targets the `skills` installer's YAML parser and would add Node/npm tooling absent from this fork. Current Claude validation and Codex discovery pass for all six skills. |

Outcome: review complete through upstream `main` as checked on 2026-11-23. All applicable changes are integrated, with no outstanding deferred items. The review shipped plugin version `0.3.2`, adding investigation routing and fresh-context delegation to the setup fixes introduced in `0.3.1`. The final eight commits require no further shipped changes or release. The six-skill scope and product spec / execution plan contract are unchanged. Existing repositories receive the updated tracker guidance when setup is rerun.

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
- `5631786`: adapted upstream `ed0de59` into setup and tracker fixes in version `0.3.1`.
- `b2df9a1`: adapted upstream `7739eae` into factual investigation and fresh-context delegation in version `0.3.2`.

Follow [the update procedure](./README.md#updating-from-upstream) for subsequent reviews. Keep the reviewed-through SHA here rather than duplicating it in README commands.
