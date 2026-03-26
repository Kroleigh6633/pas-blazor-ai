# B1.C3.V3 — Practical Skill Examples

> **Syllabus ref:** B1.C3.V3
> **Track:** AI Companion
> **Prereqs:** B1.C3.V2

---

## Skills We'll Build in This Course

All skills live in [`.claude/skills/`](../../../.claude/skills/).

---

### `/scaffold-blazor-component`

Scaffolds a new Blazor component following project conventions.
See [B1.C3.V2](./verse-02-building-your-first-skill.md) for the build walkthrough.

---

### `/review-pr`

Reviews staged changes before a pull request.

```markdown
Review all staged changes. Check for:
- Security issues (injection, exposure of secrets, missing auth checks)
- Logic errors or missing edge cases
- Violations of patterns established in the existing codebase
- Missing or inadequate error handling

Output findings as: [CRITICAL] [WARNING] [INFO] grouped by file.
```

---

### `/explain-component`

Explains what a Blazor component does for a new team member.

```markdown
Read the component at the path provided in the argument.
Explain it as if onboarding a junior developer:
- What does it display?
- What parameters does it accept?
- What services does it depend on?
- What events does it emit?
- Are there any gotchas?
```

---

### `/add-tests`

Generates bUnit tests for a given component.

```markdown
Read the component provided in the argument.
Generate bUnit tests covering:
- Default render (smoke test)
- Each [Parameter] with at least one value
- User interactions (button clicks, input changes)
- Edge cases visible from the component logic

Place tests in /src/PasBlazorAi.Tests/ following existing test structure.
```

---

## Team Skill Strategy

Keep project skills in `.claude/skills/` (committed to git) so every team member gets them.
Keep personal workflow skills in `~/.claude/skills/` (local only).

---

> **Next:** [B1.C4.V1 — What Is MCP?](../chapter-04-mcp/verse-01-what-is-mcp.md)
> **Prev:** [B1.C3.V2 — Building Your First Skill](./verse-02-building-your-first-skill.md)
