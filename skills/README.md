# OpenClaw Skills

OpenClaw skills are agent definitions that run inside the OpenClaw assistant environment. They mirror the Claude Code agents in `agents/` but use the OpenClaw SKILL.md format.

## Skills vs Claude Code Agents

| | Claude Code Agents (`agents/`) | OpenClaw Skills (`skills/`) |
|--|-------------------------------|----------------------------|
| **Runtime** | Claude Code CLI | OpenClaw assistant |
| **Format** | Markdown with YAML frontmatter | SKILL.md with OpenClaw metadata |
| **Install** | `npm run install-all` | `npm run install-skills` |
| **Location** | `~/.claude/agents/` | `~/.openclaw/workspace/skills/` |

## Install

```bash
# Via npm script
npm run install-skills

# Or manually (non-destructive — won't overwrite existing skills)
cp -rn skills/. ~/.openclaw/workspace/skills/
```

## SKILL.md Format

Each skill lives in `skills/<name>/SKILL.md`:

```yaml
---
name: <agent-name>
description: <trigger phrase>
metadata:
  {"openclaw": {"model": "<model>", "tools": "<comma-separated tools>"}}
---

You are a [role] specializing in [domain].

## Focus Areas
...

## Approach
...

## Output
...
```

### Frontmatter fields

| Field | Type | Description |
|-------|------|-------------|
| `name` | string | Kebab-case identifier (matches `agents/<name>.md`) |
| `description` | string | Trigger phrase — how OpenClaw decides when to invoke this skill |
| `metadata.openclaw.model` | string | `sonnet`, `opus`, or `haiku` |
| `metadata.openclaw.tools` | string | Comma-separated tool names |

### Standard tools

```
Read, Write, Edit, MultiEdit, Glob, Grep, Bash
```

Add `Task` for the orchestrator skill (spawns sub-agents).

## Mapping to Agents

Every `agents/<name>.md` has a matching `skills/<name>/SKILL.md`. They share the same:
- `name` and `description`
- `model` and `tools`
- Body content (system prompt)

To regenerate all skills from the agents directory:

```bash
python3 scripts/sync_skills.py
```

## Directory Structure

```
skills/
├── README.md              # this file
├── ai-engineer/
│   └── SKILL.md
├── backend/
│   └── SKILL.md
├── cloud-architect/
│   └── SKILL.md
... (61 skills total)
```
