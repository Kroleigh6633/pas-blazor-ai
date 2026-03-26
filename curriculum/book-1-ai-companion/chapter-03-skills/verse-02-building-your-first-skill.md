# B1.C3.V2 — Building Your First Skill

> **Syllabus ref:** B1.C3.V2
> **Track:** AI Companion
> **Prereqs:** B1.C3.V1

---

## Let's Build: `/scaffold-blazor-component`

This skill scaffolds a new Blazor component following our project's conventions.

### Step 1 — Create the file

```bash
# Project-scoped (shared with team)
mkdir -p .claude/skills
touch .claude/skills/scaffold-blazor-component.md
```

### Step 2 — Write the skill

```markdown
---
name: scaffold-blazor-component
description: Scaffolds a new Blazor component following project conventions
---

## Task
Scaffold a new Blazor component. The component name will be provided as an argument.

## Rules
- Read an existing component in /src/PasBlazorAi/Components/Shared/ first
- Follow the same structure: @page (if routable), @inject, @code block pattern
- Use MudBlazor components for all UI elements
- Parameters should have [Parameter] attribute and XML doc comments
- Place the file in /src/PasBlazorAi/Components/Shared/

## Output
1. Create the .razor file
2. Show me a summary of what was created and any follow-up steps
```

### Step 3 — Invoke it

```
/scaffold-blazor-component TaskCard
```

---

## Skill Arguments

Use natural language in the skill body to reference arguments:

```markdown
The component name or feature area will be provided as an argument to this skill.
```

Claude understands that the text after the slash command is the argument.

---

## Debugging a Skill

If the output isn't what you expected:
1. Run it once and note what went wrong
2. Add more specific rules or constraints to the skill file
3. Add an example of the desired output

Skills improve through iteration — same as prompts.

---

> **Next:** [B1.C3.V3 — Practical Skill Examples](./verse-03-skill-examples.md)
> **Prev:** [B1.C3.V1 — What Are Skills?](./verse-01-what-are-skills.md)
