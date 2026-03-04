# Agents

Claude Code agent definitions. Each file is a markdown document with YAML frontmatter that Claude Code uses to load specialized sub-agents.

When you run `npm run install-all`, these files are copied to `~/.claude/agents/` where Claude Code picks them up automatically.

## File Format

```yaml
---
name: <kebab-case-name>
description: <trigger phrase>
model: sonnet
tools: Read, Write, Edit, MultiEdit, Glob, Grep, Bash
---

You are a [role] specializing in [domain].

## Focus Areas
...

## Approach
...

## Output
...
```

## Frontmatter Fields

| Field | Required | Description |
|-------|----------|-------------|
| `name` | yes | Kebab-case identifier. Must match the filename (minus `.md`). |
| `description` | yes | Trigger phrase — how Claude decides when to invoke this agent. Format: `"[role] for [use cases]. Use PROACTIVELY for [triggers]. NOT for [anti-patterns]."` Max 2 sentences. |
| `model` | yes | Which Claude model to use (see below). |
| `tools` | yes | Comma-separated list of tools the agent can use. |

## Model Options

| Model | Use when |
|-------|---------|
| `sonnet` | Default. General coding, writing, analysis. Most agents use this. |
| `opus` | Complex reasoning: architecture, security audits, multi-step planning. Use sparingly — slower and more expensive. |
| `haiku` | Fast and cheap: simple lookups, formatting, classification tasks. |

## Standard Tool Set

All agents use some subset of:

```
Read, Write, Edit, MultiEdit, Glob, Grep, Bash
```

The `orchestrator` agent also uses `Task` (to spawn sub-agents).

Do not add `mcp__*` tools to agent definitions — those are environment-specific and will cause errors in environments where those MCP servers aren't available.

## Adding an Agent

See [CONTRIBUTING.md](../CONTRIBUTING.md) for step-by-step instructions, naming conventions, and the PR checklist.
