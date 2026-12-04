# Plan one change

In this walkthrough, you plan a change to POS receipt recovery. You start with an unsettled cashier experience and end with an example spec, execution plan, and implementation issue. Use a repository with GitHub Issues configured and keep the walkthrough drafts in chat. The issue numbers below are examples.

## 1. Settle what the cashier needs

> Use `pstack-codex:plan-work`. A cashier submits a sale. The printer responds, but the POS loses its connection before showing confirmation. Use the current workflow docs and issues to establish what happens today. Help me choose what the cashier should see and do on reconnect. Draft the product spec in chat.

If the existing product material leaves the experience open, `plan-work` uses `shape-work`. Answer the product question that remains after the agent checks the evidence. In this example, choose to show the original receipt when confirmation is available. While confirmation is pending, show that state and prevent a second print.

Check that the spec draft describes behavior you can observe. The example product spec, issue `#41`, includes this acceptance check.

> Reconnect after the printer responds and before the POS shows confirmation. When confirmation is available, the cashier sees the original receipt. While confirmation is pending, the POS shows that state and offers no second print. The printer receives one print request for the sale.

## 2. Plan the implementation

> Use the settled receipt recovery spec above. Draft a separate execution plan in chat. Identify who owns receipt confirmation and propose verifiable slices. Stop after the plan.

Check that the plan describes the boundaries and proof relevant to this change. If ownership is uncertain, the agent uses `architect`. If the work needs several verifiable increments, it can use `vertical-slices`.

The example execution plan, issue `#42`, assigns ownership and orders the slices.

> Odoo owns the confirmed receipt record. On reconnect, the POS retrieves the current receipt state for the sale. First deliver recovery of the confirmed receipt and preserve the block on a second print. Then show the cashier when confirmation is pending. Verify each slice by interrupting the connection during a sale and checking the POS display and printer requests.

## 3. Draft implementation issues

> Use the spec and execution plan drafts above to draft implementation issues in chat. Give each slice its own acceptance check and list a blocker only if it prevents the slice from starting.

Check that each draft says what it delivers, what belongs to another slice, and how an implementer will verify it. The first example implementation issue, issue `#43`, describes the confirmed receipt case.

> **Recover a confirmed receipt on reconnect.** Show the original receipt for a sale that Odoo has confirmed. The pending status display belongs to the next slice. Disconnect the POS after the printer responds, wait for confirmation, and reconnect. Check that the original receipt appears and that the printer received one print request.

When you want the real tracker records, ask the agent to publish them in the configured tracker. It uses [`to-spec`](../engineering/to-spec.md) for the product spec and [`to-tickets`](../engineering/to-tickets.md) for implementation issues. The spec and execution plan link to each other by URL. Each implementation issue links directly to both.
