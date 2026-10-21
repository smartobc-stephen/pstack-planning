# pstack-planning

`pstack-planning` is a planning add-on for pstack-codex. It keeps product discovery and durable product records in a tracker while pstack-codex owns the execution plan and code work.

The repository is a fork of [mattpocock/skills](https://github.com/mattpocock/skills). It retains upstream Git ancestry so you can compare later changes. The fork contains the six focused skills listed below.

## Shipped skills

- [`/setup-planning-tracker`](./skills/setup-planning-tracker/SKILL.md): configure Linear or GitHub Issues for one code repository.
- [`/domain-modeling`](./skills/domain-modeling/SKILL.md): settle domain terms and maintain `GLOSSARY.md` as they are agreed.
- [`/grill-with-docs`](./skills/grill-with-docs/SKILL.md): settle product questions before a product spec.
- [`/wayfinder`](./skills/wayfinder/SKILL.md): organize a long, uncertain product effort as a map and decision issues.
- [`/to-spec`](./skills/to-spec/SKILL.md): publish a product spec.
- [`/to-tickets`](./skills/to-tickets/SKILL.md): publish implementation tickets from a pstack execution plan.

## Use it with pstack-codex

1. Install pstack-codex and this add-on.
2. Run `/setup-planning-tracker` once in each code repository. Choose Linear when the client permits the Linear GitHub integration. Choose GitHub Issues when the client does not permit it or will not grant access.
3. Use `/grill-with-docs` for a change that needs product decisions. Use `/wayfinder` when the questions require several sessions. `domain-modeling` maintains `GLOSSARY.md` when either workflow settles a term.
4. Run `/to-spec` to publish the settled product spec.
5. Use pstack-codex `plan-work` when the work needs a durable execution plan. It produces a separate execution plan issue that links to the product spec, and the product spec links back.
6. Run `/to-tickets` to publish the execution plan's vertical slices. Every ticket links directly to both the product spec and execution plan.

The product spec explains what the product must do. The pstack execution plan records the applicable system architecture, program design, and vertical slices. Neither artifact replaces the other.

## Why this fork differs from upstream

The upstream skills provide useful planning stages, but their plugin installs a much broader workflow. This fork keeps the four planning stages, a narrow setup skill, and glossary maintenance. It leaves pstack-codex responsible for execution planning and implementation work.

`domain-modeling` adapts [upstream domain-modeling](https://github.com/mattpocock/skills/tree/main/skills/engineering/domain-modeling) to create and maintain the glossary when a term is settled. It does not create ADRs. `grill-with-docs` calls it for disputed or settled terms, while product decisions stay in the active discussion or issue. This keeps the glossary a vocabulary reference rather than a second product spec.

`wayfinder` still maps long, uncertain work. It no longer depends on the rest of the upstream workflow or forces a one-ticket session rule. It ends with a product spec.

`to-spec` now publishes only the product spec. A separate pstack execution plan holds the technical design and vertical slices. Keeping them apart lets product decisions stay readable while the plan changes with code evidence.

`to-tickets` reads the execution plan and creates tickets for its actual slices. It keeps real blockers, but it does not add a compatibility path or a new approval step.

## Tracker choice

The tracker is a repository setting. It does not change automatically when an operation fails.

Linear is the planning and ticket home when client policy permits the Linear GitHub integration. GitHub remains the home for code, branches, pull requests, and CI. GitHub Issues is the fallback when the client requires planning to remain in GitHub or does not grant the Linear integration access.

Both trackers use the same artifact contract. A product spec issue and an execution plan issue link to each other by URL. Implementation tickets link directly to both. The selected tracker provides parent and blocking relations when it can. Clear issue-body links are the fallback.

## Install from a fork

For Claude Code, run:

```text
/plugin install pstack-planning --marketplace smartobc-stephen/pstack-planning
```

For Codex, add this repository as a marketplace, then install the plugin:

```bash
codex plugin marketplace add smartobc-stephen/pstack-planning
codex plugin add pstack-planning@pstack-planning
```

If you select Linear, [connect Linear's MCP server](https://linear.app/docs/mcp) before running `/setup-planning-tracker`:

```bash
codex mcp add linear --url https://mcp.linear.app/mcp
codex mcp login linear
```

GitHub Issues uses `gh` instead. The setup skill checks access to the selected tracker before it writes the repository configuration.

The root `plugin.json` is the portable Codex manifest. Codex discovers the six folders directly under `skills/`. Claude Code uses `.claude-plugin/plugin.json` to install the same folders.

## Updating from upstream

1. Read the reviewed-through SHA, scope, and outstanding decisions in [UPSTREAM.md](./UPSTREAM.md), then run `git fetch upstream`.
2. List commits with `git log --reverse <reviewed-sha>..upstream/main`. Inspect relevant patches with `git show <sha>` before comparing final files. An endpoint diff alone can hide changes later reverted.
3. Compare local `skills/<name>/` with upstream `skills/engineering/<name>/`. The local `setup-planning-tracker` replaces upstream `setup-matt-pocock-skills`. Record each commit's disposition as adopted, already covered, excluded, or deferred, with its reason. Group commits when they share a decision.
4. Apply accepted changes and verify the affected behavior. For shipped changes, bump the plugin versions and validate both plugin formats as required by `CLAUDE.md`. A review that changes only its documentation needs documentation checks, without a plugin release or runtime tests.
5. Advance the reviewed-through SHA only after every commit has a disposition within scope. Record the review date and outcome, even when nothing is adopted. Keep deferred items visible with their source revisions and revisit conditions.
6. Check links and the diff, then commit the review record with any adopted changes. Push only when authorized.

The fork has no inherited issue triage or release automation. Its updates are deliberate commits.

The upstream MIT [LICENSE](./LICENSE) remains in this fork.
