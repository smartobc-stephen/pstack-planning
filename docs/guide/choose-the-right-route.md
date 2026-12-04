# Choose the right route

Start with `pstack-codex:plan-work` for a planning request. State what is known, what is undecided, and where the session should stop. A single symptom can lead to different work depending on what you already know.

| Starting point | Ask for | What the agent uses |
| --- | --- | --- |
| You only know the POS loses its connection before confirmation appears. | Establish what happens today and show the evidence. | Read-only investigation. Use `how` for subsystem behavior or `why` for the reason behind a past decision. |
| The cashier's reconnect experience is an open product decision. | Compare the viable experiences and help settle the acceptance criteria. | `shape-work`. Use [`grill-with-docs`](../engineering/grill-with-docs.md) if you want to enter the interview directly. |
| Trying two recovery interactions could tell you which one gives the cashier enough information. | Build a small comparison and show what a cashier can see and do with each option. | Prototype. An observation from the comparison informs the product decision. |
| The spec settles the experience, and the code needs a decision about who owns receipt confirmation. | Design the recovery path and record the decision in the execution plan. | `architect`. `plan-work` carries the product outcome into the design. |
| The accepted spec requires recovery after reconnect, but a confirmed receipt fails to appear. | Reproduce the failure, prove its cause, and verify the fix on the same POS flow. | Engineering Mode's Bug Fix playbook, when you request implementation and invoke Engineering Mode. |

## Keep open decisions across sessions

Use [`wayfinder`](../engineering/wayfinder.md) when the work needs several sessions to settle decisions about scope or behavior. Start a map with the intended outcome and the decisions you can name now. Give each decision issue one question. Use `shape-work` to resolve the question, then record its outcome and effects in the decision issue.

If discovery exposes a disputed term, use [`domain-modeling`](../engineering/domain-modeling.md) to clarify it. After the term is agreed, record its meaning in `GLOSSARY.md`. Keep the product decision and its reason in the conversation or issue.

When you have an accepted decision, spec, or plan, [resume from the existing issue](./resume-from-a-tracker-issue.md).
