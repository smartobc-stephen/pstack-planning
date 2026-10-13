# pstack-planning repository instructions

This repository is a fork of `mattpocock/skills`. Preserve the upstream Git ancestry and the MIT `LICENSE`.

Both plugins ship the same six skill directories. Claude Code lists them in `.claude-plugin/plugin.json`; Codex discovers them directly under `skills/` through the root `plugin.json`:

- `skills/domain-modeling`
- `skills/grill-with-docs`
- `skills/setup-planning-tracker`
- `skills/to-spec`
- `skills/to-tickets`
- `skills/wayfinder`

Keep only the six shipped skill directories in this fork. Review other upstream skills through Git history or the `upstream` remote. Do not add a skill just because it is useful; check its planning purpose and overlap with pstack-codex first.

The shipped skills work with pstack-codex. They keep product discovery, product specs, and implementation tickets on the configured tracker. `domain-modeling` maintains agreed terminology in `GLOSSARY.md` and does not create ADRs. pstack-codex `plan-work` owns execution-plan content, including applicable system architecture, program design, and vertical slices.

For each code repository, `docs/agents/planning-tracker.md` selects either `linear` or `github`. Use Linear when the client permits the Linear GitHub integration. Use GitHub Issues if client policy does not permit it or the client will not grant access. Never switch automatically after an operation fails. Do not store credentials in the repository.

Keep the product spec and execution plan as separate linked issues. They must link to each other by URL. Implementation tickets link directly to both. Do not require a rigid execution-plan template. pstack `plan-work` includes only the design views that the work needs.

After changing plugin metadata, run `claude plugin validate .` and test Codex marketplace discovery. Confirm that both plugin formats expose exactly the six shipped skills. Claude validation reports one root `CLAUDE.md` context warning.

No em dashes appear in prose. Use the repository's real skill names and paths. Keep human-facing documentation concise and accurate.
