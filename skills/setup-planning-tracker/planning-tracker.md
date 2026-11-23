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

Use `gh` from this repository for issue operations. Check the relevant command's `--help` before using a relation flag. GitHub CLI 2.94+ supports the native parent and blocker flags below; older versions can use the API. Use native relations when the repository supports them and the configuration selects `native`; otherwise, add clear issue-body links.

- **Create and read:** `gh issue create`; `gh issue view <number> --json number,title,body,labels,comments`.
- **Parent:** `gh issue create --parent <parent> ...` or `gh issue edit <parent> --add-sub-issue <child>`. Older CLI: `gh api --method POST 'repos/{owner}/{repo}/issues/<parent>/sub_issues' -F sub_issue_id=<child-db-id>`.
- **Blocking:** `gh issue create --blocked-by <blocker>,<blocker> ...` or `gh issue edit <child> --add-blocked-by <blocker>`. Older CLI: `gh api --method POST 'repos/{owner}/{repo}/issues/<child>/dependencies/blocked_by' -F issue_id=<blocker-db-id>`. For both API operations, obtain the numeric database id with `gh api 'repos/{owner}/{repo}/issues/<number>' --jq .id`; issue numbers and node ids are different identifiers.
- **Count open blockers:** for native relations, `gh api 'repos/{owner}/{repo}/issues/<number>' --jq .issue_dependencies_summary.blocked_by`. Alternatively, `gh issue view <number> --json blockedBy --jq '[.blockedBy.nodes[] | select(.state == "OPEN")] | length'`. The latter includes closed blockers unless filtered. For `body` relations, read the linked blockers and count those still open. A ticket is unblocked when every blocker is closed.
- **Close with an explanation:** first post it with `gh issue comment <number> --body-file <file>`, then run `gh issue close <number>` only after the comment succeeds. On an already-closed issue, `gh issue close --comment` omits the comment while returning success.
- **Read a pull request:** `gh pr view <number>`, then `gh pr view <number> --comments`, and `gh pr diff <number>` when the diff is needed. With piped or redirected output, `--comments` prints only comments, omitting the body.

Replace angle-bracket placeholders before running commands. Keep `{owner}/{repo}` as written so `gh api` resolves the current repository.

Link the pull request to its GitHub implementation issue. GitHub remains the code, branch, pull request, and CI home.

## Artifact links

Keep the same relationships in both trackers:

- The product spec issue and execution plan issue link to each other by URL.
- Each implementation issue links directly to both the product spec and execution plan.
- A map links to its decision issues, and a completed map links to its product spec.
- A child or blocking relation uses the selected tracker's native relation when available. Otherwise, record the link in the issue body.

Do not copy one artifact into both trackers. Do not switch trackers because an operation fails. Fix access, choose a body-link fallback, or make an intentional configuration change.
