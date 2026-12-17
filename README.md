# Model Routing for Codex and Claude Code

A small set of coding skills and agent profiles for Codex and Claude Code. The main model implements and verifies the result, consults a stronger model on difficult questions, and delegates small, verifiable tasks to a lighter model. It works alone when a handoff would add overhead.

This repository contains instructions and agent profiles. It does not run a background router or measure token savings.

Choose your setup: [Codex installation](#codex-installation) or [Claude Code installation](#claude-code-installation).

## Roles

| Role | Codex | Claude Code | Work |
| --- | --- | --- | --- |
| Lead | `gpt-6-sol` | `sonnet` | Owns the task, edits code, integrates results, verifies the outcome. |
| Advisor | `gpt-6.2-astra` | `opus` | Answers one difficult architecture, debugging, or review question. |
| Worker | `gpt-6-luna` | `haiku` | Handles a small, bounded task with a clear check. |

A skill does not change the main model of an active conversation. Select Sol in Codex or Sonnet in Claude Code for the intended setup. Model availability depends on your account, provider, and client.

## Codex installation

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

## Claude Code installation

From a clone of this repository, copy the Claude skill and agent files into your personal Claude Code directories. Review existing files with the same names before copying; these examples assume the destination files do not already exist.

```powershell
# Windows PowerShell
New-Item -ItemType Directory -Force "$HOME\.claude\skills", "$HOME\.claude\agents" | Out-Null
Copy-Item -Recurse .\claude\skills\claude-model-routing "$HOME\.claude\skills\"
Copy-Item .\claude\agents\*.md "$HOME\.claude\agents\"
```

```sh
# macOS or Linux
mkdir -p ~/.claude/skills ~/.claude/agents
cp -R claude/skills/claude-model-routing ~/.claude/skills/
cp claude/agents/*.md ~/.claude/agents/
```

Start Claude Code with Sonnet:

```sh
claude --model sonnet
```

Confirm that `opus-advisor` and `haiku-worker` appear in `/agents`, then start a task:

```text
/claude-model-routing Fix the failing import path in this project.
```

For automatic use on coding tasks, add this line to `~/.claude/CLAUDE.md`:

```text
For coding tasks, use the claude-model-routing skill. The main conversation owns implementation. Consult opus-advisor for difficult decisions and assign haiku-worker only small, verifiable tasks. Work inline when delegation adds overhead.
```

See the [Claude Code guide](claude/README.md) for project installation, model overrides, and verification. The format follows the official documentation for [skills](https://code.claude.com/docs/en/skills) and [subagents](https://code.claude.com/docs/en/sub-agents).

## Limits

Subagents use their own tokens and context. These setups may reduce use of a more expensive model on some tasks, but they do not guarantee lower total usage. No usage benchmarks have been collected.

The Codex profiles guide behavior and inherit the main agent's permissions. In the Claude Code profiles, Opus is limited to Read, Glob, and Grep; Haiku also has editing tools and Bash, subject to Claude Code permissions. The Claude files passed format checks but have not been run in Claude Code here.

Fast mode is a separate speed setting and can use more allowance or credits; see [Codex speed settings](https://learn.chatgpt.com/docs/agent-configuration/speed).

This pattern was prompted by [Roman Miller's Sol/Astra/Luna reel](https://www.instagram.com/reel/DgfhA60xAal/). Similar open-source orchestration skills already exist, including [Astra–Sol–Luna Orchestrator](https://github.com/RumuH/astra-sol-luna-orchestrator). This repository offers a short, inspectable setup; it makes no originality or benchmark claim.
