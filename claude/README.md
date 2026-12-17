# Claude Code: Sonnet, Opus, and Haiku

This variant uses Sonnet for implementation, Opus for occasional advice, and Haiku for small tasks with a clear check. The main conversation owns the result and works alone when a handoff would add overhead.

| Role | Model alias | Responsibility |
| --- | --- | --- |
| Main conversation | `sonnet` | Implement, integrate, and verify. |
| `opus-advisor` | `opus` | Investigate one hard question and return advice. Read tools only. |
| `haiku-worker` | `haiku` | Find evidence or make a bounded change, then report verification. |

## Install

Clone this repository and run the commands below from its root. They install personal files under `~/.claude/`. Review existing files with the same names before copying; these examples assume the destination skill and agent files do not already exist.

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

For a shared project setup, copy the skill and agents into that project's `.claude/skills/` and `.claude/agents/` instead. Commit those files so teammates can review and use them.

## Use

Start a new Claude Code session with Sonnet:

```sh
claude --model sonnet
```

Use `/agents` to confirm that `opus-advisor` and `haiku-worker` loaded. Then invoke the skill with a task:

```text
/claude-model-routing Investigate and fix the failing import path in this project.
```

Claude can also select the skill when its description matches the request. To make the preference persistent for coding tasks, add the following to `~/.claude/CLAUDE.md` or your project's `CLAUDE.md`:

```text
For coding tasks, use the claude-model-routing skill. The main conversation owns implementation. Consult opus-advisor for difficult decisions and assign haiku-worker only small, verifiable tasks. Work inline when delegation adds overhead.
```

The skill does not change the main model. You can select Sonnet in an existing session with `/model sonnet`. With Opus selected as the main model, the main conversation still runs on Opus and uses its allowance. In current Claude Code versions, setting `CLAUDE_CODE_SUBAGENT_MODEL_FORCE=1` forces the configured subagent model onto every role and overrides these profiles. Leave that override off for this setup. A model explicitly selected in an Agent call can also take precedence over a role's model field; verify the model in the client's task display.

## Verification and limits

The file structure and YAML frontmatter have been checked. This variant has not been run in Claude Code here, and there are no usage benchmarks. After installation, check the loaded roles in `/agents` and the model shown for an actual delegation in your client. If a model is unavailable or your organization restricts it, review the client error and configure an allowed model.

Aliases resolve to models available through the user's provider and account; they do not pin a model version. Subagents consume their own context and usage. This setup provides routing instructions, without a guarantee of savings or delegation on every task. Haiku's Bash tool can change files and run programs subject to Claude Code permissions; Opus has only Read, Glob, and Grep.

See the official documentation for [subagents](https://code.claude.com/docs/en/sub-agents), [skills](https://code.claude.com/docs/en/skills), and [model configuration](https://code.claude.com/docs/en/model-config).
