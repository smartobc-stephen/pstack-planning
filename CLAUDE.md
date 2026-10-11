# pstack-planning repository instructions

This repository is a fork of `mattpocock/skills`. Preserve the upstream Git ancestry and the MIT `LICENSE`.

The plugin ships only these skill directories, listed explicitly in `.claude-plugin/plugin.json`:

- `skills/engineering/grill-with-docs`
- `skills/engineering/setup-planning-tracker`
- `skills/engineering/to-spec`
- `skills/engineering/to-tickets`
- `skills/engineering/wayfinder`

All other skill directories remain as upstream source for comparison. Do not add them to the plugin manifest or describe them as installed features. A retained source file may be updated only when an upstream merge requires it or when preserving it helps review an adaptation.

The shipped skills work with pstack-codex. They keep product discovery, product specs, and implementation tickets on the configured tracker. pstack-codex `plan-work` owns execution-plan content, including applicable system architecture, program design, and vertical slices.

For each code repository, `docs/agents/planning-tracker.md` selects either `linear` or `github`. Use Linear when the client permits the Linear GitHub integration. Use GitHub Issues if client policy does not permit it or the client will not grant access. Never switch automatically after an operation fails. Do not store credentials in the repository.

Keep the product spec and execution plan as separate linked issues. They must link to each other by URL. Implementation tickets link directly to both. Do not require a rigid execution-plan template. pstack `plan-work` includes only the design views that the work needs.

After changing `.claude-plugin/plugin.json` or `.claude-plugin/marketplace.json`, run `claude plugin validate .`. It reports one root `CLAUDE.md` context warning. Inspect the manifest's `skills` array to confirm that it exposes exactly the five shipped directories.

No em dashes appear in prose. Use the repository's real skill names and paths. Keep human-facing documentation concise and accurate.
