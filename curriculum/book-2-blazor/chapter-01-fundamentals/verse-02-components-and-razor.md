# B2.C1.V2 — Components & Razor Syntax

> **Syllabus ref:** B2.C1.V2
> **Track:** Blazor Development
> **Prereqs:** B2.C1.V1

---

## The Mental Model

In Blazor, everything is a component. A component is a `.razor` file that combines:
- **HTML markup** — what it renders
- **C# code** — in an `@code { }` block
- **Parameters** — what you pass in

---

## Anatomy of a Component

```razor
@* TaskCard.razor *@

<MudCard>
    <MudCardHeader>
        <MudText Typo="Typo.h6">@Title</MudText>
        <MudChip Color="@StatusColor">@Status</MudChip>
    </MudCardHeader>
    <MudCardContent>
        <MudText>Due: @DueDate.ToShortDateString()</MudText>
    </MudCardContent>
</MudCard>

@code {
    [Parameter] public string Title { get; set; } = string.Empty;
    [Parameter] public string Status { get; set; } = "Open";
    [Parameter] public DateTime DueDate { get; set; }

    private Color StatusColor => Status switch {
        "Open"   => Color.Warning,
        "Done"   => Color.Success,
        _        => Color.Default
    };
}
```

---

## Lifecycle Methods Worth Knowing

| Method | When It Runs |
|--------|-------------|
| `OnInitialized` | Once, on first render |
| `OnInitializedAsync` | Once, async (load data here) |
| `OnParametersSet` | Each time parameters change |
| `StateHasChanged` | You call this to force a re-render |

---

## The Prompt We Used

```
Read the existing components in /src/PasBlazorAi.Client/Components/Shared/.
Create a new TaskCard component following the same pattern.
It should accept Title (string), Status (string), and DueDate (DateTime) as parameters.
Use MudBlazor. Keep it purely presentational — no data fetching.
```

---

## The 15-Minute Exercise

1. Let Claude create `TaskCard.razor` using the prompt above
2. Add it to `Index.razor` with hardcoded test data
3. Modify one parameter — observe how re-render works

---

> **Next:** [B2.C1.V3 — Data Binding](./verse-03-data-binding.md)
> **Prev:** [B2.C1.V1 — Project Setup](./verse-01-project-setup.md)
