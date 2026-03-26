# B2.C1.V1 — Project Setup

> **Syllabus ref:** B2.C1.V1
> **Track:** Blazor Development
> **Prereqs:** B1.C1.V3 (know how to prompt), dotnet SDK installed

---

## What We're Building

A **Task Management Dashboard** — simple enough to learn from, realistic enough to matter.

By the end of Book 2 it will have:
- A component library
- A service layer with DI
- A REST API integration
- Forms with validation
- Authentication

Each verse adds one piece. This verse: the scaffold.

---

## The Prompt We Used

```
Create a new Blazor WebAssembly project with a .NET 9 hosted model.
Solution name: PasBlazorAi
Place it in /src/
Use the standard hosted template (client + server + shared).
After creating, show me the project structure.
```

---

## What Claude Did

```bash
cd /src
dotnet new blazorwasm --hosted -n PasBlazorAi
```

Then it read the generated structure and explained what each project does.

---

## The Three Projects

| Project | Role |
|---------|------|
| `PasBlazorAi.Client` | The Blazor WASM frontend |
| `PasBlazorAi.Server` | The ASP.NET Core host + API |
| `PasBlazorAi.Shared` | Shared models and interfaces |

---

## Adding MudBlazor

```
Add MudBlazor to PasBlazorAi.Client.
Follow the official installation steps: NuGet package, Program.cs registration,
_Imports.razor, and MainLayout.razor wrapper.
```

---

## The 15-Minute Exercise

1. Run the prompts above (or use Claude to run them for you)
2. Verify `dotnet run` launches the default Blazor template
3. Identify: where would a new page go? Where would a new service go?

---

> **Next:** [B2.C1.V2 — Components & Razor Syntax](./verse-02-components-and-razor.md)
> **Prev:** [B1.C4.V3 — Building a Custom MCP Server](../../book-1-ai-companion/chapter-04-mcp/verse-03-building-mcp-server.md)
