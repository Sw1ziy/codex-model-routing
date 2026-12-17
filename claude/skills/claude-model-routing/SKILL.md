---
name: claude-model-routing
description: Route coding work in Claude Code with Sonnet as the lead, Opus as an occasional advisor, and Haiku for small verifiable tasks. Use when delegation can help a software task or the user requests this routing pattern.
---

# Claude model routing

The main conversation owns implementation, integration, and final verification. This setup is intended for a Sonnet main conversation. Respect the user's selected model; loading this skill does not switch it. Apply this routing to the current coding task without creating a coordinator subagent.

- Work inline for small or tightly coupled tasks. Every subagent adds context and usage.
- Consult `opus-advisor` for one difficult architecture decision, stubborn bug, or consequential review. Send the exact question, relevant evidence, and what has already been tried. Use the advice to decide the next action yourself.
- Delegate to `haiku-worker` only when the task has a small scope, a concrete output, and a clear check. Examples include locating callers, summarizing a short log, or making a mechanical edit. Give exact file ownership for edits and verify the returned result.
- Keep implementation requiring substantial judgment in the main conversation. Do not assign it to Haiku merely to use every role.
- Use only the context each assignment needs. Avoid sending the whole conversation or asking multiple agents to repeat the same investigation. Reuse an existing agent when following up on its work.
- If a worker is blocked or its output cannot be verified, inspect the issue before assigning more work. Do not automatically repeat failed assignments or increase model effort.
- If a named role or its model is unavailable, state the limitation and continue inline where feasible. Do not claim that a particular model ran without evidence from the client.
- Do not promise token or cost savings without measurements. The selected main model, subagent overhead, effort, and speed settings all affect usage.
