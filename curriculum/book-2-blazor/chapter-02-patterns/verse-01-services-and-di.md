# B2.C2.V1 — Services & Dependency Injection

> **Syllabus ref:** B2.C2.V1
> **Track:** Blazor Development
> **Prereqs:** B2.C1.V3

---

## Why Services?

Components shouldn't know where data comes from. Services own that responsibility.
This makes components testable, reusable, and swappable.

---

## The Pattern

```
Interface (in Shared) → Implementation (in Client) → Registered in Program.cs → Injected in Component
```

---

## Step 1 — Define the Interface (Shared)

```csharp
// PasBlazorAi.Shared/Interfaces/ITaskService.cs
public interface ITaskService
{
    Task<List<TaskItem>> GetTasksAsync();
    Task AddTaskAsync(TaskItem task);
}
```

---

## Step 2 — Implement It (Client)

```csharp
// PasBlazorAi.Client/Services/TaskService.cs
public class TaskService : ITaskService
{
    private readonly HttpClient _http;

    public TaskService(HttpClient http) => _http = http;

    public async Task<List<TaskItem>> GetTasksAsync()
        => await _http.GetFromJsonAsync<List<TaskItem>>("api/tasks") ?? [];

    public async Task AddTaskAsync(TaskItem task)
        => await _http.PostAsJsonAsync("api/tasks", task);
}
```

---

## Step 3 — Register (Program.cs)

```csharp
builder.Services.AddScoped<ITaskService, TaskService>();
```

---

## Step 4 — Inject (Component)

```razor
@inject ITaskService TaskService

@code {
    private List<TaskItem> tasks = [];

    protected override async Task OnInitializedAsync()
        => tasks = await TaskService.GetTasksAsync();
}
```

---

## The Prompt We Used

```
Create an ITaskService interface in PasBlazorAi.Shared/Interfaces/.
Implement it in PasBlazorAi.Client/Services/TaskService.cs using HttpClient.
Register it as Scoped in Program.cs following the existing service pattern.
Then update Index.razor to load tasks via the service instead of hardcoded data.
```

---

## The 15-Minute Exercise

1. Run the prompt above
2. Verify Index.razor still renders (data is now coming from the service)
3. In `GetTasksAsync`, return a hardcoded list for now — we add the real API next

---

> **Next:** [B2.C2.V2 — Forms & Validation](./verse-02-forms-and-validation.md)
> **Prev:** [B2.C1.V3 — Data Binding](../chapter-01-fundamentals/verse-03-data-binding.md)
