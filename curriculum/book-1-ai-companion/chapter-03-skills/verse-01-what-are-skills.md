# B1.C3.V1 — What Are Skills?

> **Syllabus ref:** B1.C3.V1
> **Track:** AI Companion
> **Prereqs:** B1.C2.V3

---

## The Problem Skills Solve

You find yourself typing the same kind of prompt over and over:

```
Review this PR for security issues, logic errors, and style violations.
Follow our team conventions in CONTRIBUTING.md.
```

Skills let you turn that into:

```
/review-pr
```

---

## What Is a Skill?

A skill is a **markdown file** that contains a prompt template.
When you invoke it with `/skill-name`, Claude expands it and executes it.

Skills live in:
- `~/.claude/skills/` — personal, works everywhere
- `.claude/skills/` — project-specific, shared with the team via git

---

## Anatomy of a Skill File

```markdown
---
name: review-pr
description: Reviews staged changes for security, logic, and style issues
---

Review the current staged changes. Check for:
1. Security vulnerabilities (OWASP Top 10)
2. Logic errors or edge cases not handled
3. Style violations (follow patterns in existing files)
4. Missing tests

Output a concise list of findings grouped by severity: Critical, Warning, Info.
```

---

## Skills vs Slash Commands vs Built-ins

| Thing | What It Is | Example |
|-------|------------|---------|
| Built-in command | Ships with Claude Code | `/help`, `/clear` |
| Skill | Your custom prompt template | `/review-pr`, `/scaffold-component` |
| MCP tool | External capability via protocol | A database query tool |

---

> **Next:** [B1.C3.V2 — Building Your First Skill](./verse-02-building-your-first-skill.md)
> **Prev:** [B1.C2.V3 — The Agent Tool](../chapter-02-tools/verse-03-agent-tool.md)
