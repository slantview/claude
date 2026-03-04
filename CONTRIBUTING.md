# Contributing

## Adding a New Agent

### 1. Create `agents/<name>.md`

Agents use kebab-case filenames. Use a verb-first, domain-specific name:
- ✅ `rust-pro.md`, `security-auditor.md`, `cloud-architect.md`
- ❌ `my-agent.md`, `helper.md`, `specialist.md`

### 2. Frontmatter schema

```yaml
---
name: <kebab-case-name>
description: <trigger phrase — see format below>
model: sonnet          # sonnet (default) | opus (complex reasoning) | haiku (fast/cheap)
tools: Read, Write, Edit, MultiEdit, Glob, Grep, Bash
---
```

**Description format** (max 2 sentences):
```
"[role] for [use cases]. Use PROACTIVELY for [specific triggers]. NOT for [anti-patterns]."
```

Example:
```
"Backend development specialist for APIs, microservices, and database design. Use PROACTIVELY for server-side development, API design, or database work."
```

### 3. Required body sections

```markdown
You are a [role] specializing in [domain].

## Focus Areas
- Bullet list of core competencies

## Approach

Brief methodology. How the agent approaches tasks, what it checks first, decision criteria.

```bash
# One short example command or code block per concept — max 1 per section
```

## Output

What the agent delivers. Format of findings/code. Where to report results.

Report concise technical summaries to GitHub and business-impact summaries to Linear.
```

### 4. Rules for agent bodies

- ✅ Keep agents under ~150 lines
- ✅ One code example per concept (short — 10-20 lines max)
- ✅ Soft tool notes: "Use Context7 MCP when available to verify current library docs."
- ❌ No `**IMPORTANT:**` boilerplate
- ❌ No mandatory/required language for external tools
- ❌ No hardcoded Linear API calls or GitHub comment templates
- ❌ No `mcp__ide__*`, `mcp__exa-global__*`, `mcp__context7-global__*` in tools list

### 5. Sync the skill

After creating or updating `agents/<name>.md`, sync the corresponding skill:

```bash
python3 scripts/sync_skills.py   # regenerates skills/<name>/SKILL.md
# or manually:
mkdir -p skills/<name>
# then write skills/<name>/SKILL.md (see skills/README.md for format)
```

## Naming Conventions

| Thing | Convention | Example |
|-------|-----------|---------|
| Agent filename | `kebab-case.md` | `api-designer.md` |
| Agent `name` field | `kebab-case` | `api-designer` |
| Model choice | `sonnet` default, `opus` for deep reasoning | `opus` for security auditor |
| Tools | Comma-separated, no `mcp__*` | `Read, Write, Edit, Bash` |

## Model Selection Guide

| Model | When to use |
|-------|-------------|
| `sonnet` | Default. Most coding, writing, analysis tasks. |
| `opus` | Complex reasoning: architecture decisions, security audits, multi-step planning. |
| `haiku` | Fast/cheap: simple lookups, formatting, classification. |

## OpenClaw Skill Format

See [skills/README.md](skills/README.md) for the full SKILL.md format spec.

## PR Checklist

Before opening a PR:

- [ ] Agent file uses kebab-case filename
- [ ] Description follows the trigger phrase format (max 2 sentences)
- [ ] Body has: opener, Focus Areas, Approach, Output sections
- [ ] No IMPORTANT boilerplate lines
- [ ] No mcp__* tools in frontmatter (only standard tools)
- [ ] No hardcoded Linear/GitHub API templates
- [ ] Agent body is under ~150 lines
- [ ] Corresponding `skills/<name>/SKILL.md` is updated
- [ ] `git commit -s` (DCO sign-off)
- [ ] No Co-Authored-By lines in commits
