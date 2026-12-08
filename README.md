# subagent-designer

A Claude Code skill for creating, editing and auditing subagents.

Claude Code removed its `/agents` wizard in v2.1.198. Now you ask Claude to write agent files for you. This skill makes sure Claude does that well: it checks whether you need a new agent at all, asks a few short questions, and writes an agent that does one job and reports back briefly.

## What it does

**Create**
- Checks what already exists (built-in Explore and Plan agents, your agents, and skills that already delegate) and tells you if the job is already covered.
- Asks at most five questions: the job, write access, extra tools, automatic or on-request, and every project or just this repo.
- Writes the agent file, shows it to you, and saves it once you approve.

**Edit**
- Changes an existing agent, and lists any house-rule fixes separately so you can turn them down.

**Audit**
- Reviews all your agents for vague descriptions, overlaps, too much access (including connector tools they don't need, and Bash without a rule against changing files), model mismatches, missing report formats and name collisions.
- Offers fixes one at a time and never deletes an agent without asking.

## House rules (defaults)

| Rule | Default |
|---|---|
| Model | `haiku` for summarizing, `sonnet` for reasoning, `opus` for agents that write code |
| Access | Read-only and diagnosing agents get an explicit `tools:` allow list (`Read, Grep, Glob`, plus `Bash` or web tools only if needed, and MCP tools only by exact name) instead of `disallowedTools`, because a block list still inherits every connector tool. Any agent with `Bash` is told never to run commands that change files |
| Separation | Agents that diagnose don't fix. Fixes happen in your main chat, where you see the diff |
| Output | Every agent ends with a short "Report back" section, with no full logs |
| Triggering | "Use proactively" only if you ask for it |

To change these, edit the **House rules** section in `SKILL.md`.

## Install

**Claude Code**

```bash
git clone https://github.com/notaarryan/subagent-designer.git /tmp/subagent-designer && mkdir -p ~/.claude/skills && cp -R /tmp/subagent-designer/skills/subagent-designer ~/.claude/skills/
```

Restart Claude Code, or run `/reload-skills`.

**Claude app (claude.ai)**

Zip the `subagent-designer` folder and upload it as a skill in the app's skill settings. Skills on your Claude account also sync to Claude Code.

**As a plugin** (the command becomes `/subagent-designer:subagent-designer`):

```
/plugin marketplace add notaarryan/codebase-setup
/plugin install subagent-designer@notaarryan
```

## Usage

Just ask:

```
make me a subagent that runs the tests and tells me why they failed
```

```
audit my subagents
```

```
change my docs-researcher agent to use haiku
```

Example result:

```markdown
---
name: test-runner
description: Runs tests, builds and type checks, and investigates any failures. Use when tests or a build need to run.
model: sonnet
tools: Bash, Read, Grep, Glob
---
You are a test runner. Run the project's tests and diagnose failures without changing any files.
...
Report back:
- Pass/fail counts in one line
- For each failure: test name, file:line, root cause, suggested fix
Keep it under 15 lines. Never paste full logs.
```

## License

MIT
