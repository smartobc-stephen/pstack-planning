# Start planning

Use this guide to plan a change in a fresh session. Bring a goal or a link to an existing issue and decide what you want back.

## Set up the repository

1. Open a session in the code repository with pstack-codex and pstack-planning available. See the [installation instructions](../../README.md#install-from-a-fork).
2. Read `docs/agents/planning-tracker.md` if the repository has one. Use its configured tracker.
3. If you need tracker issues and the repository has no tracker configuration, use [`setup-planning-tracker`](../engineering/setup-planning-tracker.md). Choose Linear when the client permits the Linear GitHub integration and grants access. Choose GitHub Issues if the client prohibits the integration or withholds access.

## Give the agent a goal and a stopping point

Start with `pstack-codex:plan-work`. Give it the affected workflow, the outcome you want, and any issue or evidence you already have. Say whether you want a decision, a product spec, an execution plan, or implementation issues. Say where the result should go.

> Use `pstack-codex:plan-work`. A cashier can lose the POS connection before seeing receipt confirmation. Check the existing specs and issues. Help me settle what the cashier should see on reconnect. Draft the product spec in chat and stop there.

The agent reads the relevant sources and calls the procedures the request needs. Give it a spec or plan issue when you already have one. If you want only an interview, use [`grill-with-docs`](../engineering/grill-with-docs.md) to enter `shape-work` directly.

## Pick your next page

| You want to | Read |
| --- | --- |
| See one change through discovery, planning, and ticket drafting | [Plan one change](./plan-one-change.md) |
| Decide whether to shape a product choice, run an experiment, design a change, or fix a bug | [Choose the right route](./choose-the-right-route.md) |
| Pick up a decision issue, spec, or plan in a new session | [Resume from a tracker issue](./resume-from-a-tracker-issue.md) |
