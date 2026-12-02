## Mandatory agent handoff

Before every implementation or review delegation, the lead/planner must:

- Create a separate, task-specific `agent-handoffs/<task-slug>.md` in this project. Keep it concise and self-contained: goal, acceptance criteria, relevant files and constraints, expected deliverable, and reporting format.
- Delegate with the handoff path and a short prompt. Do not pass the planner conversation, unrelated history, full logs, or broad repository summaries. Tell the worker to read the handoff and inspect only relevant project files.
- Give the reviewer the same handoff and current diff; request findings with severity and file/line references, without editing.
- Use separate handoffs for concurrent tasks, and make each handoff accessible to agents using separate checkouts.
