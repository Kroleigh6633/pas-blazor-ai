# B2.C1.V3 — Data Binding

> **Syllabus ref:** B2.C1.V3
> **Track:** Blazor Development
> **Prereqs:** B2.C1.V2

---

## One-Way vs Two-Way

| Type | Syntax | Direction |
|------|--------|-----------|
| One-way | `@value` | Data → UI |
| Two-way | `@bind-Value="myField"` | Data ↔ UI |
| Event | `@onclick="Handler"` | UI → Data |

---

## One-Way Binding

```razor
<MudText>@currentUser.Name</MudText>
```

Updates when `currentUser.Name` changes and `StateHasChanged` is called.

---

## Two-Way Binding

```razor
<MudTextField @bind-Value="searchText" Label="Search" />

@code {
    private string searchText = string.Empty;
}
```

`searchText` updates as the user types. No event handler needed.

---

## Event Binding

```razor
<MudButton OnClick="HandleAdd">Add Task</MudButton>

@code {
    private void HandleAdd()
    {
        // runs when button is clicked
    }
}
```

---

## Cascading Parameters

Pass values deep into a component tree without threading them through every level:

```razor
@* Parent *@
<CascadingValue Value="currentUser">
    <TaskList />
</CascadingValue>

@* Deeply nested child *@
@code {
    [CascadingParameter] private UserInfo? CurrentUser { get; set; }
}
```

---

## The Prompt We Used

```
Add a search bar to Index.razor that filters the list of TaskCard components
as the user types. Use two-way binding with @bind-Value.
Do not add any service calls yet — filter the hardcoded list in memory.
```

---

## The 15-Minute Exercise

1. Add a search input to Index.razor
2. Bind it to a `searchText` field
3. Filter the task list using LINQ: `tasks.Where(t => t.Title.Contains(searchText))`
4. Observe the live filter as you type

---

> **Next:** [B2.C2.V1 — Services & Dependency Injection](../chapter-02-patterns/verse-01-services-and-di.md)
> **Prev:** [B2.C1.V2 — Components & Razor Syntax](./verse-02-components-and-razor.md)
