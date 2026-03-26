# B1.C1.V3 — Anatomy of a Great Prompt

> **Syllabus ref:** B1.C1.V3
> **Track:** AI Companion
> **Prereqs:** B1.C1.V2

---

## The Prompt Template

Copy this. Adapt it. Use it every time.

```
## Role
[Optional: Set who the AI should act as]

## Context
[What you're working on. Tech stack, file paths, relevant background.]

## Task
[The specific thing you want done. Be concrete and unambiguous.]

## Rules
[Constraints, style guides, patterns to follow, things to avoid.]

## Output
[What the result should look like. File, snippet, explanation, list?]
```

---

## Real Example — Bad vs Good

### Bad
```
add authentication to my blazor app
```

### Good
```
## Context
Blazor WASM app, .NET 9, hosted model with ASP.NET Core backend.
Authentication not yet configured. Program.cs is in /src/PasBlazorAi.Client/.

## Task
Add OIDC authentication using Microsoft.AspNetCore.Components.WebAssembly.Authentication.
Protect the /dashboard route. Redirect unauthenticated users to /login.

## Rules
- Do not modify any existing components
- Follow the existing service registration pattern in Program.cs
- Add the callback and logout redirect pages using the built-in templates

## Output
Show me the exact changes to Program.cs, then create the two redirect pages.
```

---

## Patterns Worth Bookmarking

### "Read first, then do"
```
Read [file] and understand the existing pattern, then add [feature]
following that same pattern.
```

### "Show don't tell"
```
Instead of explaining, show me the code change as a diff.
```

### "One thing at a time"
```
Only change [X]. Do not refactor anything else.
```

### "Explain as you go"
```
Before writing any code, explain your approach in 3 bullet points.
If I say go, proceed.
```

---

## The Prompt Library

We keep reusable prompts in [`/prompts/library/`](../../../prompts/library/).
Reference them in your syllabus notes as you build new patterns.

---

> **Next:** [B1.C2.V1 — Built-in Tools](../chapter-02-tools/verse-01-builtin-tools.md)
> **Prev:** [B1.C1.V2 — How to Think About Prompting](./verse-02-prompt-thinking.md)
