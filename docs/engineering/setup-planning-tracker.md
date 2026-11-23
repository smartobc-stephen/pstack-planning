# Setup planning tracker

## What it does

`setup-planning-tracker` configures one planning tracker for one code repository. It writes `docs/agents/planning-tracker.md`, which the tracker-backed skills read.

It records no credentials. The configuration stores the code repository URL and the non-secret tracker identifiers that future sessions need.

## When to reach for it

Run `/setup-planning-tracker` when you begin planning work in a repository. If you choose Linear in Codex, [connect its MCP server](https://linear.app/docs/mcp) first. Run setup again to refresh configuration, migrate a legacy glossary, or make an intentional tracker change. A refresh preserves the selected tracker and identifiers.

Choose Linear when the client permits the Linear GitHub integration. Choose GitHub Issues when client policy does not permit it or the client does not grant access.

## Common questions

**Why is the tracker configured per repository?**

Client policy and integration access differ by repository. A repository uses one planning tracker so the product spec, execution plan, and tickets stay in one place.

**Does GitHub stop being the code home when Linear is selected?**

No. GitHub still holds the code, branches, pull requests, and CI. Linear holds planning artifacts when it is selected.

**What happens if a tracker operation fails?**

The skills do not switch trackers. Fix access, use a documented body-link fallback, or make an intentional configuration change.

**What if the code repository has no remote?**

Setup gets the repository URL and adds a remote without replacing an existing one. It confirms the intended repository with `gh repo view` and checks the selected tracker's access before writing configuration.

**What happens to an old `CONTEXT.md` glossary?**

Setup offers to rename legacy glossary files to `GLOSSARY.md` / `GLOSSARY-MAP.md` and update existing references. It preserves general context documents and asks before reconciling an existing destination file.

## It's working if

- `docs/agents/planning-tracker.md` names `linear` or `github`.
- `gh repo view` identifies the intended code repository before configuration is written.
- The configuration has the code repository URL and the selected tracker's identifiers.
- The selected tracker can create, read, and update issues. The configuration records whether parent and blocker links use native relations or body links.
