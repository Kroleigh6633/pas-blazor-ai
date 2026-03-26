# B1.C1.V2 — How to Think About Prompting

> **Syllabus ref:** B1.C1.V2
> **Track:** AI Companion
> **Prereqs:** B1.C1.V1

---

## The Problem with "Just Asking"

Most people start by treating AI like Google:

```
❌  "how do I make a blazor component"
```

This works, but produces generic answers. You want *specific* results for *your* codebase.

---

## The Three Ingredients

Every effective prompt has three layers:

### 1. Context
*What does the AI need to know about your situation?*

```
I'm building a Blazor WASM app with .NET 9.
The project is in /src/PasBlazorAi.
We use MudBlazor for UI components.
```

### 2. Intent
*What exactly do you want to happen?*

```
Create a new reusable TaskCard component that displays a task title,
due date, and status badge.
```

### 3. Constraints
*What rules must the output follow?*

```
Follow the existing component patterns in /src/PasBlazorAi/Components/Shared/.
Use MudCard as the wrapper. Keep the component parameter-only (no internal state).
```

---

## Putting It Together

```
I'm building a Blazor WASM app with .NET 9 using MudBlazor.

Create a reusable TaskCard component that displays a task title,
due date, and status badge.

Follow the existing patterns in /src/PasBlazorAi/Components/Shared/.
Use MudCard as the wrapper. Keep it parameter-only, no internal state.
```

Compare that to the "bad" version. Same ask — completely different output quality.

---

## The Iteration Loop

You rarely get it perfect on the first try. That's fine. The pattern is:

```
Prompt → Review → Refine → Repeat
```

Don't try to write the perfect prompt upfront. Start rough, then tighten.

---

## What to Avoid

| Avoid | Because |
|-------|---------|
| Vague nouns ("make it better") | The AI can't read your mind |
| No file references | It won't know what to look at |
| Giant multi-part asks | Break into smaller prompts |
| Not reviewing the output | AI makes mistakes |

---

> **Next:** [B1.C1.V3 — Anatomy of a Great Prompt](./verse-03-anatomy-of-a-prompt.md)
> **Prev:** [B1.C1.V1 — What Is Claude Code?](./verse-01-what-is-claude-code.md)
