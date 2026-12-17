# Codex Model Routing

A small Codex skill for coding tasks with a Sol lead, an Astra advisor, and a Luna worker. The lead does the implementation and verification. It calls another model only when a focused handoff is likely to help.

This repository contains instructions and agent profiles. It does not run a background router or measure token savings.

**Claude Code users:** see the [Sonnet / Opus / Haiku setup](claude/README.md) for the equivalent skill and agent profiles.

## Roles

| Role | Model in the sample setup | Work |
| --- | --- | --- |
| Lead | `gpt-6-sol` | Owns the task, edits code, integrates results, verifies the outcome. |
| Advisor | `gpt-6.2-astra` | Answers one difficult architecture, debugging, or review question. |
| Worker | `gpt-6-luna` | Handles a small, bounded task with a clear check. |

The lead works alone when a handoff would add more overhead than value. A skill cannot change the model of an active main thread. Model availability and names depend on the Codex account and client.

## Install

Copy `skills/codex-model-routing/` to `~/.codex/skills/` and the two files in `agents/` to `~/.codex/agents/`. Review existing files with the same names before copying. From a clone of this repository, run:

```powershell
# Windows PowerShell
New-Item -ItemType Directory -Force "$HOME\.codex\skills", "$HOME\.codex\agents" | Out-Null
Copy-Item -Recurse .\skills\codex-model-routing "$HOME\.codex\skills\"
Copy-Item .\agents\*.toml "$HOME\.codex\agents\"
```

```sh
# macOS or Linux
mkdir -p ~/.codex/skills ~/.codex/agents
cp -R skills/codex-model-routing ~/.codex/skills/
cp agents/*.toml ~/.codex/agents/
```

The [Codex subagent documentation](https://learn.chatgpt.com/docs/agent-configuration/subagents) explains custom agent files and their precedence.

For new chats, set Sol and standard speed in `~/.codex/config.toml` if those are the defaults you want:

```toml
model = "gpt-6-sol"
model_reasoning_effort = "medium"
service_tier = "default"

[agents]
enabled = true
max_concurrent_threads_per_session = 3
```

Merge these keys into your existing config; do not replace the file. The skill and agent files still work if you prefer another main model, but the routing pattern assumes Sol is the lead.

Start a new Codex chat and invoke the skill explicitly when you want it:

```text
$codex-model-routing Fix the failing import path in this project.
```

For automatic use on coding tasks, add this line to your personal `~/.codex/AGENTS.md`:

```text
For coding tasks, use the codex-model-routing skill. Let Sol own implementation. Consult Astra for difficult decisions and assign Luna only small, verifiable tasks. Work inline when delegation adds overhead.
```

## Limits

Subagents use their own tokens and context. This setup may reduce use of a more expensive model on some tasks, but it does not guarantee lower total usage. The advisor and worker inherit the main agent's permissions; the role files guide behavior rather than enforcing read-only access. Fast mode is a separate speed setting and can use more allowance or credits; see [Codex speed settings](https://learn.chatgpt.com/docs/agent-configuration/speed).

This pattern was prompted by [Roman Miller's Sol/Astra/Luna reel](https://www.instagram.com/reel/DgfhA60xAal/). Similar open-source orchestration skills already exist, including [Astra–Sol–Luna Orchestrator](https://github.com/RumuH/astra-sol-luna-orchestrator). This repository offers a short, inspectable setup; it makes no originality or benchmark claim.
