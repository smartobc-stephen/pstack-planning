---
name: setup-planning-tracker
description: Configure Linear or GitHub Issues as the planning tracker for one code repository. Linear is the default when the client permits its GitHub integration.
disable-model-invocation: true
---

# Setup Planning Tracker

Configure one planning tracker for one code repository. This plugin uses Linear by default when the client permits the Linear GitHub integration. Use GitHub Issues only when client policy does not permit that integration or access is unavailable.

The choice is deliberate. Do not switch trackers automatically because a request fails. Do not store credentials in the repository.

## Process

1. Inspect the repository remote, existing `docs/agents/planning-tracker.md`, and repository instructions. Identify the GitHub repository that holds code, branches, pull requests, and CI.
2. Ask whether the client permits the Linear GitHub integration for this repository. Recommend Linear when permission and access are available. Recommend GitHub Issues otherwise.
3. Before publishing any planning artifact, verify access to the selected tracker and record only its non-secret identifiers. If Linear access is missing in Codex, direct the user to [Linear's MCP setup](https://linear.app/docs/mcp): `codex mcp add linear --url https://mcp.linear.app/mcp`, then `codex mcp login linear`. Do not select GitHub Issues solely because the Linear connection failed.
4. Write `docs/agents/planning-tracker.md` from [planning-tracker.md](./planning-tracker.md). Replace every placeholder. Do not edit unrelated repository instructions.
5. Show the resulting configuration. Confirm that the selected tracker can create, read, and update issues. Record `native` or `body` for parent and blocking relations after checking the current tools. If relation support is unclear, use `body`.

Run this skill again only when the repository changes tracker by an intentional policy decision.

## Artifact contract

The configuration supports the same artifacts in both trackers:

- A map issue and decision issues for `/wayfinder` when the work needs several sessions.
- One product spec issue from `/to-spec`.
- One separate pstack execution plan issue when `plan-work` needs a durable plan.
- Implementation issues for the execution plan's vertical slices from `/to-tickets`.

The product spec links to the execution plan URL, and the execution plan links back to the product spec URL. Every implementation issue links directly to both. Use a native parent or blocking relation when the tracker supports it, and clear issue-body links when it does not.

For Linear, include the Linear issue identifier in the branch or pull request title when the client approved the GitHub integration. For GitHub Issues, link the pull request to the GitHub issue. A merged pull request does not prove deployment or production verification.
