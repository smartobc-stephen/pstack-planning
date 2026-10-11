# Adapt Matt's planning skills for pstack-codex

## Outcome

Install a small planning add-on beside pstack-codex. For each code repository, choose Linear as the planning and ticket tracker when the client permits the connection. Choose that repository's GitHub Issues when the client does not. GitHub remains the code, branch, PR, and CI home in both cases.

The two trackers use the same document headings and links. A tracker choice is configuration for a repository, not an automatic switch when a service call fails.

## Why the skills change

Matt's [skills repository](https://github.com/mattpocock/skills) supplies useful stages, but its published plugin installs a larger workflow. This fork exposes only the planning stages used here. Keep the upstream Git history and MIT notice so a maintainer can review later changes against Matt's work.

| Source behavior | Adapted behavior | Reason |
| --- | --- | --- |
| `grill-with-docs` invokes `grilling` and `domain-modeling`, which can write a glossary and ADRs. | Read existing product and repository context, ask the questions needed to settle product design, and record decisions in the active discussion or decision issue. Update local domain docs only when the repository uses them and the decision warrants it. | Product questions must be answered before a spec; mandatory local documents would add another planning home. |
| `wayfinder` creates a map and decision tickets, then calls several other Matt skills and stops after one ticket. | Keep the map, decision tickets, and clear handoff to a product spec. Use available research or prototypes when a decision needs them, without requiring Matt's other skills or a fixed one-ticket session rule. | The map organizes long work. The forced skill chain and stop rule do not serve this add-on. |
| `to-spec` puts product and implementation decisions in one issue and marks it ready for implementation. | Publish a product spec issue. Record outcomes, behavior, constraints, acceptance, and decisions already made. Link a separate pstack execution plan issue when it exists. | The user chose two linked issues; pstack `plan-work` owns architecture, program design, and slice order. |
| `to-tickets` splits a spec or chat into slices and can prescribe an expand-and-contract compatibility period. | Read the approved execution plan and its product spec, then publish implementation tickets for the plan's vertical slices. Keep real blocker links. Do not introduce a compatibility path that pstack forbids. | Tickets must carry the settled plan into work without redesigning it or weakening the clean-break rule. |

## Artifact contract

1. For a large, uncertain goal, `wayfinder` maintains one map issue with child **decision issues**. A finished map links to the product spec. Skip the map when the product decision fits one session.
2. `grill-with-docs` resolves product questions against existing documents and code. It can be used directly or while working through a map.
3. `to-spec` publishes one **product spec issue**. It does not invent open decisions or code design.
4. pstack-codex `plan-work` publishes one linked **execution plan issue** for work that needs a durable plan. It retains product design, system architecture, program design, and vertical slices where applicable. Small plans remain in chat.
5. `to-tickets` creates **implementation issues** under the execution plan. Each ticket names the behavior it delivers, acceptance evidence, and real blockers. The product spec and plan remain separate issues.

The spec and plan link to each other by URL. Tickets link to both through their parent plan and a direct spec link. Use tracker-native parent and blocking relations where available. Do not duplicate the same issue in both trackers.

## Repository configuration

Each code repository records one tracker in `docs/agents/planning-tracker.md`: `linear` or `github`. For Linear, record the workspace, team, and project identifiers plus the GitHub repository URL and whether the client approved the Linear GitHub integration. For GitHub Issues, record the repository URL. Do not store tokens in this file. The setup skill checks the selected tracker and permissions before it publishes anything.

When Linear is selected and its GitHub integration is approved, include the Linear issue identifier in the branch or PR title so the PR links back to the ticket. Do not require Linear code-review access. When GitHub Issues is selected, link the PR to the GitHub ticket. Keep merge and deployment verification distinct.

## File ownership and implementation order

1. **Fork and scope.** Preserve the upstream commit and license. Set the plugin manifest to install only the four planning skills and a narrow tracker setup skill. Remove inherited issue and release workflows, issue templates, and unused release packaging so they cannot act on the fork. Update the fork README and installation instructions. Verify that unselected skills are not exposed after installation.
2. **Tracker setup.** Adapt upstream setup for a repository-wide Linear choice and GitHub Issues fallback. Define the issue create, read, link, child, and blocking operations used by the four skills. Check the real Linear connector or API before promising specific fields. Verify both configurations with dry examples.
3. **Planning stages.** Adapt `grill-with-docs`, `wayfinder`, `to-spec`, and `to-tickets` to the artifact contract. Keep their names and source paths where practical so upstream diffs remain readable. Update their human-facing docs and the fork's routing instructions.
4. **pstack handoff.** Make the smallest change to pstack-codex `plan-work` and its planning docs so a durable plan can be published as the execution plan issue under the configured tracker. Do not make the base plugin depend on the add-on for ordinary chat plans.
5. **Proof.** In a test repository, create a product spec and linked execution plan, then publish one slice ticket using Linear. Repeat against GitHub Issues. Check parent links, blockers, and the GitHub PR link. If no Linear credentials are available, validate the templates and report that live publication remains unproved.

The add-on writer owns the fork. The lead owns changes in pstack-codex, integration review, and final verification. Do not edit client repositories during development.

## Current limit

The Linear MCP server is not connected in this session. Validate the skill and tracker configuration now, then verify publication in a permitted test repository when the Linear connection is available.
