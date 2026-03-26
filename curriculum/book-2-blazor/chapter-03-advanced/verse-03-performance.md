# B2.C3.V3 — Performance & Deployment

> **Syllabus ref:** B2.C3.V3
> **Track:** Blazor Development
> **Prereqs:** B2.C3.V2

---

## Rendering Modes (.NET 8+)

Blazor now supports multiple rendering modes on a per-component basis:

| Mode | When to Use |
|------|------------|
| `InteractiveWebAssembly` | Rich client interactivity, offline capable |
| `InteractiveServer` | Fast initial load, real-time via SignalR |
| `InteractiveAuto` | Server first, then WASM once downloaded |
| Static SSR | Read-only pages, max performance |

---

## Lazy Loading

Don't load everything upfront. Split large feature areas into lazy assemblies:

```csharp
// Program.cs
builder.Services.AddLazyAssemblyLoader();
```

```razor
@* Route the feature lazily *@
<Router AppAssembly="@typeof(App).Assembly"
        AdditionalAssemblies="@lazyLoadedAssemblies">
```

---

## Key Performance Prompts

```
Analyze the current component tree for unnecessary re-renders.
Identify components that should use ShouldRender() overrides.
```

```
Review our TaskList component. Would virtualizing the list improve performance
if we had 10,000 tasks? Show me the change using Virtualize.
```

---

## Deployment

```bash
# Publish WASM client
dotnet publish PasBlazorAi.Client -c Release -o ./publish

# The output is a static site + the server host
```

Common deployment targets:
- Azure Static Web Apps (WASM only)
- Azure App Service (hosted model)
- Docker container
- GitHub Pages (WASM only, no server)

---

## The Final Prompt

```
Review the entire PasBlazorAi project for performance issues and deployment readiness.
Check: unnecessary re-renders, missing async patterns, unhandled exceptions,
missing cancellation tokens, hardcoded config that should be in appsettings.
Give me a prioritized list.
```

---

## Course Complete

You've built a real Blazor app — with AI every step of the way.
More importantly, you know *how to keep building* with it.

**The loop:**
```
Describe what you want → Let AI scaffold → Review & understand → Refine → Ship
```

---

> **Book 2 Complete.**
> Review the full [SYLLABUS](../../../SYLLABUS.md) or explore the [Prompt Library](../../../prompts/library/).
> **Prev:** [B2.C3.V2 — Authentication](./verse-02-authentication.md)
