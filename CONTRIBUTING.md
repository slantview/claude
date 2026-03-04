# Contributing

## Adding a New Agent

1. Create `agents/<name>.md` with the following frontmatter:

```yaml
---
name: agent-slug
description: [role verb] for [use cases]. Use PROACTIVELY for [specific triggers]. NOT for [anti-patterns].
model: sonnet  # or opus for complex reasoning
tools: Read, Write, Edit, Glob, Grep, Bash
---
```

2. Agent body structure:

```markdown
You are a [role] specializing in [domain].

## Focus Areas
- Core responsibility 1
- Core responsibility 2
- Core responsibility 3

## Approach
Use Context7 MCP (`resolve-library-id` + `get-library-docs`) when available to verify current library docs before implementing.

[How the agent thinks and makes decisions]

## Output
[What the agent produces]

## Communication
When reporting status, post concise technical summaries to GitHub and business impact summaries to Linear.
```

### Agent Description Format

Descriptions must be precise trigger phrases, not summaries:

**Good:**
```
Security review and OWASP compliance specialist. Use PROACTIVELY for vulnerability assessments, authentication systems, or security audits. NOT for simple input validation.
```

**Bad:**
```
A security specialist who can help with security tasks and vulnerability assessments.
```

### Required Sections

Every agent must have:
- **Focus Areas** or **Core Responsibilities** — What the agent handles
- **Approach** or **Methodology** — How the agent thinks
- **Output** — What deliverables it produces
- **Communication** — Platform-specific guidance (optional but recommended)

### Model Selection

- **sonnet**: Default for most agents
- **opus**: Use only for agents requiring complex reasoning:
  - Security audits (security-auditor)
  - Performance analysis (performance-engineer)
  - Cloud architecture (cloud-architect)
  - AI systems (ai-engineer)
  - Incident response (incident-responder)
  - Code review (pr-reviewer)
  - API design (api-designer)
  - Context management (context-manager)

### Tools List

Standard tools to include in frontmatter:
- **Read** — Reading files
- **Write** — Creating new files
- **Edit** — Modifying existing files
- **MultiEdit** — Batch edits (optional, for agents doing large refactors)
- **Glob** — File pattern matching
- **Grep** — Code search
- **Bash** — Shell commands
- **Task** — Launching sub-agents (for orchestrator only)

**Never include:**
- `mcp__ide__*` — Too implementation-specific
- `mcp__linear__*` — Handled by orchestrator
- `mcp__*` prefixed tools — Let the system auto-detect MCP capabilities

### Anti-Patterns

**Don't:**
- Include boilerplate IMPORTANT blocks about markdown files or Context7
- Add hardcoded Linear GraphQL mutations
- Include hundreds of lines of code examples
- Write generic commit message templates
- Make Context7 "MANDATORY"
- Reference non-existent directories like `incoming/`
- Use time estimates anywhere

**Do:**
- Keep descriptions concise and trigger-focused
- Include 1 short code example per concept maximum
- Focus on principles and approach over implementation
- Make Context7 usage optional/conditional
- Trust that agents will use available tools appropriately

## Adding a New Command

1. Create `commands/<name>.md` with this structure:

```markdown
---
name: command-slug
description: One-line description of what this command does
---

[Command implementation details]
```

2. Commands should:
- Have clear, single-purpose scope
- Use kebab-case for names
- Begin with action verbs (run, deploy, analyze, fix)
- Coordinate agents but not duplicate agent logic

## Naming Conventions

- **Agent slugs**: kebab-case, noun or role-based (`security-auditor`, `typescript-specialist`)
- **Command slugs**: kebab-case, verb-first (`run-tests`, `analyze-figma`)
- **Descriptions**: Start with present-tense verb or role noun

## OpenClaw Skills

After creating or modifying an agent, generate the matching skill:

1. Skills live in `skills/<name>/SKILL.md`
2. Skills have the same content as agents but with different metadata:

```yaml
---
name: agent-slug
description: [same as agent description]
metadata:
  {"openclaw": {"model": "sonnet", "tools": "Read, Write, Edit, Glob, Grep, Bash"}}
---
```

3. The body is identical to the agent body

## Testing an Agent

Before submitting:

1. Install locally:
   ```bash
   npm run build
   npm run install-all
   ```

2. Test the agent in Claude Code:
   ```bash
   # Invoke the agent by name or through orchestrator
   ```

3. Verify:
   - Description accurately reflects capabilities
   - Model choice is appropriate (sonnet vs opus)
   - Tools list is minimal and relevant
   - No boilerplate or bloat
   - Structured sections (Focus/Approach/Output)

## Pull Request Checklist

- [ ] Agent has precise trigger-phrase description
- [ ] Agent includes all required sections
- [ ] No boilerplate IMPORTANT blocks
- [ ] No `mcp__*` tools in frontmatter
- [ ] Code examples are concise (1 per concept max)
- [ ] Context7 usage is optional, not mandatory
- [ ] No hardcoded communication templates
- [ ] Matching skill created in `skills/<name>/SKILL.md`
- [ ] README updated if adding new agent
- [ ] Tested locally with Claude Code

## Questions?

Open an issue for questions about contributing or agent design.
