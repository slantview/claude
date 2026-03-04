# Agents

This directory contains 61 specialized Claude Code agent definitions. Each agent is a domain expert designed to handle specific aspects of software development workflows.

## What are Agents?

Agents are specialized AI assistants that run within Claude Code. Each agent has:

- **Specific expertise** — Domain knowledge in a particular area
- **Clear triggers** — Precise conditions when it should be invoked
- **Focused capabilities** — Tools and methods appropriate to its domain
- **Consistent structure** — Standardized format for reliability

## Agent File Structure

Each agent file (`agents/<name>.md`) follows this format:

```yaml
---
name: agent-slug
description: [role verb] for [use cases]. Use PROACTIVELY for [specific triggers]. NOT for [anti-patterns].
model: sonnet  # or opus for complex reasoning
tools: Read, Write, Edit, Glob, Grep, Bash
---

You are a [role] specializing in [domain].

## Focus Areas
- Core competency 1
- Core competency 2
- Core competency 3

## Approach
Use Context7 MCP (`resolve-library-id` + `get-library-docs`) when available to verify current library docs before implementing.

[How the agent thinks and approaches tasks]

## Output
[What the agent produces]

## Communication
When reporting status, post concise technical summaries to GitHub and business impact summaries to Linear.
```

## Frontmatter Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | string | Yes | Kebab-case identifier for the agent |
| `description` | string | Yes | Precise trigger phrase (max 2 sentences) |
| `model` | string | Yes | `sonnet` (default), `opus` (complex), or `haiku` (fast) |
| `tools` | string | Yes | Comma-separated list of available tools |

### Model Options

- **sonnet**: Default for most agents. Good balance of capability and speed.
- **opus**: For agents requiring complex reasoning (security audits, architecture, AI systems).
- **haiku**: For fast, simple tasks (currently unused in this repo).

### Standard Tools

Include only the tools the agent actually uses:

- **Read** — Reading files
- **Write** — Creating new files
- **Edit** — Modifying existing files
- **MultiEdit** — Batch edits across files
- **Glob** — File pattern matching
- **Grep** — Code search
- **Bash** — Shell commands
- **Task** — Launching sub-agents (orchestrator only)

**Never include:**
- `mcp__*` prefixed tools — These are auto-detected by the system
- Tools the agent doesn't actually use

## Agent Categories

### Core Orchestration (6 agents)
- orchestrator, frontend, backend, github, qa, deployment

### Critical Specialists (8 agents, opus model)
- security-auditor, performance-engineer, ai-engineer, incident-responder
- cloud-architect, pr-reviewer, api-designer, context-manager

### Language Specialists (12 agents)
- python-specialist, typescript-specialist, golang-pro, rust-pro
- java-pro, csharp-pro, sql-pro, javascript-pro
- c-pro, cpp-pro, elixir-pro, php-pro

### Infrastructure & DevOps (5 agents)
- devops-troubleshooter, database-admin, terraform-specialist
- network-engineer, database-optimizer

### Quality & Testing (6 agents)
- test-specialist, test-writer, code-reviewer
- test-automator, debugger, error-detective

### Mobile & Games (3 agents)
- mobile-developer, ios-developer, unity-developer

### Data & Analytics (5 agents)
- data-scientist, quant-analyst, ml-engineer
- mlops-engineer, data-engineer

### Business & Content (5 agents)
- business-analyst, content-marketer, customer-support
- legal-advisor, risk-manager

### Architecture & Design (6 agents)
- graphql-architect, docs-architect, search-specialist
- ui-ux-designer, authentication-specialist, context-manager

### Specialized Tools (5 agents)
- api-documenter, tutorial-engineer, payment-integration
- legacy-modernizer, prompt-engineer

## Adding a New Agent

See [CONTRIBUTING.md](../CONTRIBUTING.md) for detailed guidelines on:

- Agent file structure and naming conventions
- Description format (trigger phrases)
- Required sections and content
- Tool selection
- Model selection
- Testing agents before submission

## OpenClaw Skills

Each agent has a corresponding OpenClaw skill in `skills/<name>/SKILL.md`. When modifying an agent, remember to sync the skill.

See [skills/README.md](../skills/README.md) for details on the OpenClaw format.

## Installation

Agents are installed to `~/.claude/agents/` via:

```bash
npm run install-all
```

This compiles the TypeScript installer and copies all agents from this directory.
