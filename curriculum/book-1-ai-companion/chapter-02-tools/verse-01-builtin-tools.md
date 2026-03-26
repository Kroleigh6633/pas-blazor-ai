# B1.C2.V1 — Built-in Tools

> **Syllabus ref:** B1.C2.V1
> **Track:** AI Companion
> **Prereqs:** B1.C1.V3

---

## What Are Tools?

Tools are the actions Claude Code can take in your environment.
When you say "read that file" — it's using the **Read** tool.
When you say "run the tests" — it's using the **Bash** tool.

You don't call tools directly. You describe what you want and Claude picks the right tool.
But understanding the tools helps you write better prompts.

---

## The Core Toolkit

### Read
Reads any file. Handles code, markdown, PDFs, images, Jupyter notebooks.
```
Read /src/PasBlazorAi/Program.cs and tell me how services are registered.
```

### Write
Creates a new file from scratch.
```
Create a new file at /src/Components/Shared/TaskCard.razor with a basic MudCard wrapper.
```

### Edit
Makes a targeted change to an existing file. Safer than Write for modifications.
```
In TaskCard.razor, change the status badge color from Color.Default to Color.Primary.
```

### Bash
Runs shell commands. Build, test, CLI tools, git — anything.
```
Run dotnet build and show me any warnings.
```

### Glob
Finds files by pattern.
```
Find all .razor files under /src/Components/Shared/.
```

### Grep
Searches file contents with regex.
```
Find every place we inject ITaskService across the project.
```

---

## The Principle of Least Tool

Claude Code always prefers the **most targeted tool**:
- Read a specific file? → Read (not Bash+cat)
- Search file contents? → Grep (not Bash+grep)
- Edit part of a file? → Edit (not Write)

This makes changes auditable and reversible.

---

## Prompts That Leverage Tools Well

```
# Read before you modify — always
Read /src/Program.cs first, then add the ITaskService registration
following the same pattern as existing services.

# Let it search
Find all components that use @inject ITaskService and list them.

# Scope your bash
Run `dotnet test` and report only failing tests.
```

---

> **Next:** [B1.C2.V2 — Web Tools](./verse-02-web-tools.md)
> **Prev:** [B1.C1.V3 — Anatomy of a Great Prompt](../chapter-01-getting-started/verse-03-anatomy-of-a-prompt.md)
