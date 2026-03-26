---
name: scaffold-blazor-component
description: Scaffolds a new Blazor component following PasBlazorAi project conventions
---

## Task
Scaffold a new Blazor component. The component name will be provided as an argument to this skill.

## Step 1 — Orient
Read one existing component in /src/PasBlazorAi.Client/Components/Shared/ to understand the current conventions.

## Step 2 — Create
Create the new component at /src/PasBlazorAi.Client/Components/Shared/[ComponentName].razor following:
- Same file structure as existing components
- MudBlazor components for all UI elements
- [Parameter] attribute with XML doc comments on all parameters
- No internal state unless necessary — prefer parameter-only design
- @code block at the bottom

## Step 3 — Report
Show a summary of:
1. The file created and its path
2. Parameters it accepts
3. Suggested next step (e.g., "add it to Index.razor with sample data")
