# Prompt Library — Scaffolding

Reusable prompts for creating new Blazor artifacts. Copy, adapt, and use.

---

## New Component

```
Read an existing component in /src/PasBlazorAi.Client/Components/Shared/.
Create a new [COMPONENT_NAME] component following the same structure.
Parameters: [LIST PARAMETERS AND TYPES].
Use MudBlazor for all UI. Keep it purely presentational — no service injection.
Place it in /src/PasBlazorAi.Client/Components/Shared/.
```

---

## New Page

```
Create a new Blazor page at route /[ROUTE].
It should display [DESCRIPTION].
Use ITaskService to load data in OnInitializedAsync.
Follow the layout and style of the existing pages in /src/PasBlazorAi.Client/Pages/.
```

---

## New Service

```
Create an interface I[SERVICE_NAME]Service in PasBlazorAi.Shared/Interfaces/.
Methods: [LIST METHOD SIGNATURES].
Implement it in PasBlazorAi.Client/Services/[SERVICE_NAME]Service.cs using HttpClient.
Register it as Scoped in Program.cs following the existing pattern.
```

---

## New API Controller

```
Create a [ENTITY]sController in PasBlazorAi.Server/Controllers/.
Implement GET (list), GET (by id), POST, PUT, DELETE.
Follow the existing controller patterns. Add [Authorize] if the endpoint is protected.
Use [ENTITY] from PasBlazorAi.Shared/Models/.
```

---

## New Model

```
Create a [MODEL_NAME] model class in PasBlazorAi.Shared/Models/.
Fields: [LIST FIELDS WITH TYPES].
Add DataAnnotations for validation: [LIST RULES].
Follow the style of existing models in the same folder.
```
