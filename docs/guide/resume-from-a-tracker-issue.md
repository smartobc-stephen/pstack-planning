# Resume from a tracker issue

Open a session in the code repository. Give the agent the issue URL and say what result you need. Use the tracker selected in `docs/agents/planning-tracker.md`. If you cannot open a link, check access through the configured tracker before treating the record as missing.

## Resume a Wayfinder decision

> Use `pstack-planning:wayfinder`. Resume from the map and decision issue at these URLs. Establish whether the cashier can distinguish pending confirmation from a lost connection. Draft the decision and its effect on the map in chat.

Check that the result names the evidence, remaining uncertainty, and any decision that depends on the answer. If you authorize tracker updates, Wayfinder records the resolution in the existing decision issue and updates the map.

## Plan from an accepted product spec

> Use `pstack-codex:plan-work`. Read the accepted receipt recovery spec at this URL. Draft the execution plan in chat. Carry forward the agreed behavior and evidence. Raise any technical decision that needs input before sequencing the work.

Check that the plan refers to the spec and shows what each slice delivers and how to verify it. If a plan issue already exists, give the agent its URL too. When you authorize publication, check that the spec and plan link to each other by URL.

## Draft the remaining implementation issues

> Use `pstack-codex:plan-work`. Read the execution plan at this URL, its linked spec, and any existing implementation issues. Draft the missing slice issues in chat and identify any gaps in ownership or acceptance criteria.

Use [`to-tickets`](../engineering/to-tickets.md) directly when you only need issue publication from a settled plan. Reuse issues that already cover a slice. Each implementation issue links directly to the spec and plan. Record dependencies that actually prevent a slice from starting.

## Hand off one slice for implementation

> Use Engineering Mode. Implement the slice at this issue URL. Read its linked spec and plan, then verify the behavior against the issue's acceptance checks. Stop after local verification.

For PR delivery, link the PR to the slice issue and record the verification evidence in the PR. If the issue requires production verification, keep that check open until you have production evidence.
