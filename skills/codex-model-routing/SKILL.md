---
name: codex-model-routing
description: Route coding work in Codex with Sol as the main implementer, Astra as an occasional advisor, and Luna for small verifiable subagent tasks. Use for software tasks where model delegation could help; not for ordinary text writing or simple questions.
---

# Codex model routing

The main thread owns the user's goal, implementation, integration, and final verification. This setup is intended for a Sol main thread. A skill cannot switch the model of an active thread; respect any model the user selected.

- Work directly for small or tightly coupled tasks. A subagent adds its own context and token use.
- Ask the `advisor` agent (`gpt-6.2-astra`, medium) one focused question when architecture, a stubborn failure, or a consequential review needs stronger judgment. Give it only the relevant evidence. The main thread decides and implements after reading the advice.
- Give `luna_worker` (`gpt-6-luna`, medium) a bounded, repeatable task when the scope, output, and verification are clear. Suitable examples are locating files, summarizing a small set of results, or a mechanical edit with an independent check. The main thread checks the answer before using it.
- Avoid spawning Luna merely because a task is easy: if the handoff costs more than doing it inline, work inline. Do not delegate a chain of workers for one small task.
- For a task that needs implementation judgment but is too large for Luna, the main thread keeps it or uses another suitable agent only when the user asks for parallel work. Never pass it to Luna just to keep the three-role pattern.
- Keep advisor calls and Luna tasks narrow. If a worker is blocked or produces weak evidence, inspect the issue and decide whether another attempt is useful.
- When the tool supports named custom agents, use `advisor` and `luna_worker` from `~/.codex/agents/`. When it supports only per-spawn model selection, pass the same model and reasoning effort explicitly with a self-contained assignment.
- Do not claim a particular percentage of saved tokens or credits without measurements. Fast mode and root model choice are separate settings.
