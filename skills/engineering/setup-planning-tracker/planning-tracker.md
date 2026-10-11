# Planning Tracker

This file configures planning work for one code repository. It stores no credentials.

## Tracker

- **Type:** `<linear|github>`
- **Reason for this choice:** `<client policy and access decision>`

## Relationship support

- **Parent:** `<native|body>`
- **Blocking:** `<native|body>`

Set each value after checking the connected client's current tools. `body` means that the issue description names and links the related issues. Recheck tool support when publishing; the connection may change after setup.

## Code repository

- **GitHub repository:** `<https://github.com/owner/repository>`

## Linear configuration

Complete this section only when **Type** is `linear`.

- **Workspace:** `<workspace name or identifier>`
- **Team:** `<team name or identifier>`
- **Project:** `<project name or identifier, when used>`
- **GitHub integration approved:** `<yes|no>`

Use the connected Linear MCP server to create, read, and update map, decision, product spec, execution plan, and implementation issues. Inspect its available tool signatures before each write. If it cannot set a native parent or blocker, use the configured body-link form. Do not guess field names or API capabilities.

When GitHub integration is approved, include the Linear issue identifier in the branch or pull request title. GitHub remains the code, branch, pull request, and CI home.

## GitHub Issues configuration

Complete this section only when **Type** is `github`.

- **Repository:** `<https://github.com/owner/repository>`

Use `gh` from this repository for issue operations. Create and read issues with `gh issue create` and `gh issue view`. Use GitHub sub-issues and issue dependencies when the repository enables them. If either relation is unavailable, add clear issue-body links instead. Check `gh issue --help` before using a relation command.

Link the pull request to its GitHub implementation issue. GitHub remains the code, branch, pull request, and CI home.

## Artifact links

Keep the same relationships in both trackers:

- The product spec issue and execution plan issue link to each other by URL.
- Each implementation issue links directly to both the product spec and execution plan.
- A map links to its decision issues, and a completed map links to its product spec.
- A child or blocking relation uses the selected tracker's native relation when available. Otherwise, record the link in the issue body.

Do not copy one artifact into both trackers. Do not switch trackers because an operation fails. Fix access, choose a body-link fallback, or make an intentional configuration change.
