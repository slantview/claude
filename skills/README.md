# OpenClaw Skills

This directory contains OpenClaw-compatible versions of all 61 Claude Code agents. Each skill preserves the same logic and capabilities as its agent counterpart, but uses OpenClaw's metadata format.

## What are OpenClaw Skills?

OpenClaw skills are specialized AI assistants that run in the OpenClaw workspace environment. They differ from Claude Code agents only in their metadata format — the actual system prompts and capabilities are identical.

## Installation

Install all skills to your OpenClaw workspace:

```bash
npm run install-skills
```

This copies all skills from `skills/` to `~/.openclaw/workspace/skills/`.

Manual installation:
```bash
cp -rn skills/* ~/.openclaw/workspace/skills/
```

## Skill Format

Each skill lives in `skills/<name>/SKILL.md` with this structure:

```yaml
---
name: agent-slug
description: [role verb] for [use cases]. Use PROACTIVELY for [specific triggers]. NOT for [anti-patterns].
metadata:
  {"openclaw": {"model": "sonnet", "tools": "Read, Write, Edit, Glob, Grep, Bash"}}
---

[Same content as corresponding agent in agents/<name>.md]
```

### Frontmatter Fields

- **name**: Kebab-case identifier matching the agent name
- **description**: Exact same as agent description — precise trigger phrase
- **metadata.openclaw.model**: `sonnet` (default), `opus` (complex reasoning), or `haiku` (fast/cheap)
- **metadata.openclaw.tools**: Comma-separated list of available tools

### Differences from Claude Code Agents

| Feature | Claude Code Agent | OpenClaw Skill |
|---------|-------------------|----------------|
| Location | `agents/<name>.md` | `skills/<name>/SKILL.md` |
| Frontmatter | YAML with separate fields | YAML with nested metadata object |
| Tools field | `tools: Read, Write, Edit` | `metadata.openclaw.tools: "Read, Write, Edit"` |
| Model field | `model: sonnet` | `metadata.openclaw.model: "sonnet"` |
| Body content | System prompt | Identical system prompt |

## How Skills are Generated

Skills are generated from agents using a conversion script that:

1. Reads each agent in `agents/`
2. Extracts frontmatter (name, description, model, tools)
3. Reformats metadata for OpenClaw
4. Preserves the entire agent body
5. Writes to `skills/<name>/SKILL.md`

## Agent-Skill Sync

When modifying an agent, always regenerate the corresponding skill:

```bash
# After editing agents/<name>.md
npm run sync-skills  # or your sync script
```

Or manually ensure `skills/<name>/SKILL.md` has:
- Same `description` as the agent
- Same `model` value (in `metadata.openclaw.model`)
- Same `tools` list (in `metadata.openclaw.tools`)
- Identical body content

## Available Skills

All 61 skills are available:

- **Core orchestration**: orchestrator, frontend, backend, github, qa, deployment
- **Critical specialists** (opus): security-auditor, performance-engineer, ai-engineer, incident-responder, cloud-architect, pr-reviewer, api-designer, context-manager
- **Language specialists**: python-specialist, typescript-specialist, golang-pro, rust-pro, java-pro, csharp-pro, sql-pro, javascript-pro, c-pro, cpp-pro, elixir-pro, php-pro
- **Infrastructure**: devops-troubleshooter, database-admin, terraform-specialist, network-engineer, database-optimizer
- **Quality & testing**: test-specialist, test-writer, code-reviewer, test-automator, debugger, error-detective
- **Mobile & games**: mobile-developer, ios-developer, unity-developer
- **Data & analytics**: data-scientist, quant-analyst, ml-engineer, mlops-engineer, data-engineer
- **Business**: business-analyst, content-marketer, customer-support, legal-advisor, risk-manager
- **Architecture**: graphql-architect, docs-architect, search-specialist, ui-ux-designer, authentication-specialist
- **Specialized**: api-documenter, tutorial-engineer, payment-integration, legacy-modernizer, prompt-engineer

See [README.md](../README.md) for the full agent table with descriptions.

## Contributing

When adding a new agent:

1. Create the agent in `agents/<name>.md`
2. Generate the skill in `skills/<name>/SKILL.md`
3. Ensure metadata format matches OpenClaw spec
4. Test the skill in OpenClaw workspace

See [CONTRIBUTING.md](../CONTRIBUTING.md) for full guidelines.
