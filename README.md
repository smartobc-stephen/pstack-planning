# pstack-planning

`pstack-planning` is a planning add-on for pstack-codex. It keeps product discovery and durable product records in a tracker while pstack-codex owns the execution plan and code work.

The repository is a fork of [mattpocock/skills](https://github.com/mattpocock/skills). It retains upstream source files and Git ancestry so you can compare later upstream changes. The plugin ships only the five skills listed below. The retained source files are not part of the installed add-on.

## Shipped skills

- [`/setup-planning-tracker`](./skills/engineering/setup-planning-tracker/SKILL.md): configure Linear or GitHub Issues for one code repository.
- [`/grill-with-docs`](./skills/engineering/grill-with-docs/SKILL.md): settle product questions before a product spec.
- [`/wayfinder`](./skills/engineering/wayfinder/SKILL.md): organize a long, uncertain product effort as a map and decision issues.
- [`/to-spec`](./skills/engineering/to-spec/SKILL.md): publish a product spec.
- [`/to-tickets`](./skills/engineering/to-tickets/SKILL.md): publish implementation tickets from a pstack execution plan.

## Use it with pstack-codex

1. Install pstack-codex and this add-on.
2. Run `/setup-planning-tracker` once in each code repository. Choose Linear when the client permits the Linear GitHub integration. Choose GitHub Issues when the client does not permit it or will not grant access.
3. Use `/grill-with-docs` for a change that needs product decisions. Use `/wayfinder` when the questions require several sessions.
4. Run `/to-spec` to publish the settled product spec.
5. Use pstack-codex `plan-work` when the work needs a durable execution plan. It produces a separate execution plan issue that links to the product spec, and the product spec links back.
6. Run `/to-tickets` to publish the execution plan's vertical slices. Every ticket links directly to both the product spec and execution plan.

The product spec explains what the product must do. The pstack execution plan records the applicable system architecture, program design, and vertical slices. Neither artifact replaces the other.

## Why this fork differs from upstream

The upstream skills provide useful planning stages, but their plugin installs a much broader workflow. This fork keeps the four planning stages and a narrow setup skill. It leaves pstack-codex responsible for execution planning and implementation work.

`grill-with-docs` no longer creates a glossary or ADR by default. Product decisions belong in the active planning discussion or issue, unless an existing repository document needs the decision.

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

For Codex, run:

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

For another agent, install the plugin from the fork's marketplace or install the five directories in `.claude-plugin/plugin.json`. Do not install the whole `skills/` tree, because it includes retained upstream source that this add-on does not ship.

## Updating from upstream

1. Run `git fetch upstream` and compare the five shipped skill paths with `upstream/main`.
2. Adopt changes that serve this planning flow. Explain why each adopted behavior changes the fork.
3. Bump `.claude-plugin/plugin.json`'s version and run `claude plugin validate .`.
4. Review the diff, then commit and push the fork.

The fork has no inherited issue triage or release automation. Its updates are deliberate commits.

The upstream MIT [LICENSE](./LICENSE) remains in this fork.
