---
name: subagent-designer
description: Create, edit, or audit Claude Code subagents (the Markdown files in ~/.claude/agents/ and .claude/agents/). Use only when the user explicitly asks to make, change, review, or audit a subagent. If a subagent would clearly help during other work, suggest it in one line and ask before using this skill.
---

# Subagent Designer

Builds and maintains Claude Code subagents that keep the main conversation clean: each agent does one focused job in its own context and hands back a short report.

Work out which mode the user wants from their request: **create**, **edit**, or **audit**. If it's unclear, ask.

## When not to run

- Don't start this skill on your own. If you notice mid-task that a subagent would help (for example, noisy test output keeps flooding the conversation), say so in one line, e.g. "A test-runner subagent would keep this output out of our chat. Want me to make one?", and wait for a yes.

## Step 0: Take inventory (every mode)

Before doing anything else, collect what already exists:

1. Personal agents: `find ~/.claude/agents -name '*.md' 2>/dev/null`
2. Project agents: `find .claude/agents -name '*.md' 2>/dev/null`
3. Plugin agents: the agents listed as available in this session (names like `plugin-name:agent-name`).
4. Built-in agents: **Explore** (read-only codebase search), **Plan** (research and planning), **general-purpose**.
5. Skills that already delegate to subagents, if installed. For example, Superpowers' `requesting-code-review` and `subagent-driven-development`, or Matt Pocock's `code-review`. Check the session's skill list rather than assuming.

Read the frontmatter (`name`, `description`, `model`, `tools`, `disallowedTools`) of each custom agent file.

Precedence when names collide: managed settings > `--agents` flag > project `.claude/agents/` > personal `~/.claude/agents/` > plugin agents. A project agent silently shadows a personal one with the same `name`.

## Mode: Create

### 1. Overlap check

Compare the requested job against the inventory. If something already covers it (a built-in agent, an existing agent, or a skill), stop and tell the user:

- what already covers it
- how to use it (e.g. "say 'use Explore to find where auth is handled'")

Only create the new agent if the user insists after hearing this. Fewer, sharper agents beat many overlapping ones, because every description competes for Claude's attention when it chooses who to delegate to.

### 2. Interview

Ask these in one round (use AskUserQuestion if available). Skip any the user already answered. Never ask more than five.

1. **Job**: What should the agent do, and what should it hand back?
2. **Write access**: Can it change files, or is it read-only?
3. **Extra tools**: Does it need the web or specific MCP tools?
4. **Triggering**: Should Claude use it automatically when the job comes up, or only when the user asks for it by name?
5. **Scope**: Every project (`~/.claude/agents/`) or just this repo (`.claude/agents/`)?

### 3. Write the file

Apply the house rules below and use the template. File name: `<name>.md`, where `name` is kebab-case with no `:`.

### 4. Show, then save

Show the full file and the path it will go to. Save after the user approves. Then tell them how to use it:

- plain words: "use the <name> subagent to …"
- @-mention: `@agent-<name> …`
- automatic, if they chose that in question 4

Claude Code picks up new agent files within a few seconds; if it doesn't appear, restart Claude Code.

## Mode: Edit

1. Find the agent (Step 0) and show its current frontmatter and a one-line summary of its prompt.
2. Ask what should change, if the user hasn't said.
3. Apply the change and also bring the file in line with the house rules. Point out every house-rule change separately so the user can reject it.
4. Show a before/after of the changed parts, then save after approval.

## Mode: Audit

1. Run Step 0.
2. Check every custom agent against this list:
   - **Vague description**: doesn't say *when* to use the agent
   - **Overlap**: duplicates another agent, a built-in, or an installed skill
   - **Too much access**: a read-only or diagnosing agent with no `tools:` allow list (a `disallowedTools` block list still inherits every connector/MCP tool), or with tools its job doesn't need, such as Bash when it never runs commands, WebSearch/WebFetch when it never uses the web, or MCP tools it doesn't use or that aren't named exactly; or any agent with `Bash` whose prompt doesn't forbid commands that change files
   - **Diagnose and fix in one**: an agent that finds problems also fixes them out of sight
   - **Model mismatch**: breaks the model rule below
   - **No report format**: no "Report back" section, or asks for full logs
   - **Name collision**: the same `name` exists in more than one scope
   - **Risky proactive use**: "use proactively" on an agent that changes code
3. Report a table: agent | scope | issue | suggested fix. Agents with no issues get one line saying so.
4. Offer the fixes **one at a time**. Apply each only after the user approves it.
5. Never delete an agent file without an explicit yes for that specific file. If deletion is refused or not permitted, move the file into a `_to_delete/` folder next to it and tell the user.

## House rules

Edit this section to change the defaults.

**Model**
- `haiku`: summarizing output or running simple commands
- `sonnet`: anything that needs reasoning, such as diagnosing failures, reviewing code, or research
- `opus`: agents that write or change code
- `inherit`: only if the user asks for it

**Tools**
- Read-only and diagnosing agents get an explicit `tools:` allow list, never `disallowedTools`. A block list still inherits every connector/MCP tool in the session, such as sending email, deploying, or editing docs.
  - Start from `Read, Grep, Glob`.
  - Add `Bash` only if the agent must run commands (tests, builds, `git diff`, audits).
  - Add `WebSearch, WebFetch` only if it needs the web.
  - Add an MCP tool only if the job needs it, by its exact name.
- Any agent with `Bash` can write files through the shell, so its prompt must forbid commands that change files. An agent that writes code makes its changes with Edit and Write, where the user sees them.
- An agent that diagnoses never also fixes. It reports the cause and a suggested fix, and the fix happens in the main conversation, where the user sees the diff.
- Give only the tools the job needs. Leaving out both `tools` and `disallowedTools` grants every tool, including every MCP tool.

**Output**
- Every agent's prompt ends with a **Report back** section: short, specific (file:line where relevant), no full logs, no passing output.
- "Everything passed" or "nothing found" is reported in one line.

**Description**
- Says what the agent does and *when* to use it.
- Includes "Use proactively …" only if the user chose automatic triggering.

## Template

```markdown
---
name: <kebab-case-name>
description: <What it does in one sentence>. Use when <the situation that should trigger it>.<" Use proactively …" only if automatic>
model: <haiku | sonnet | opus>
tools: Read, Grep, Glob   # read-only and diagnosing agents: add Bash only to run commands, WebSearch, WebFetch only for the web, MCP tools only by exact name; delete this line otherwise
---
You are a <role>. <One sentence on the job and its limits.>

1. <First step>
2. <Next step>
3. <Last step>

Never <the one thing this agent must not do>.
<If it has Bash:> Never run commands that change files (no redirects, `sed -i`, `rm`, `mv`, `git checkout`, installs, or formatters that write).

Report back:
- <first item, e.g. result in one line>
- <specifics, e.g. file:line and cause for each problem>
Keep it under <N> lines. Never paste full logs.
```

## Reference: frontmatter fields

- `name` (required): unique id, no `:`
- `description` (required): when Claude should delegate to this agent
- `tools`: allowlist, comma-separated or a YAML list; omitted means all tools
- `disallowedTools`: tools removed from the inherited or listed set; anything it doesn't name, including every MCP tool, is still granted
- `model`: `haiku`, `sonnet`, `opus`, a full model ID, or `inherit`
- Others: `permissionMode`, `maxTurns`, `skills`, `mcpServers`, `hooks`, `memory`, `effort`, `isolation`, `color`. Unknown fields are ignored silently, so check spelling.
