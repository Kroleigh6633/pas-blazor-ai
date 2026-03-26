# B2.C2.V3 — API Integration

> **Syllabus ref:** B2.C2.V3
> **Track:** Blazor Development
> **Prereqs:** B2.C2.V2

---

## The Hosted Model Advantage

Because we used `--hosted`, we already have an ASP.NET Core backend.
The client and server share `PasBlazorAi.Shared` — same models, no translation layer.

---

## Building the API Controller

```csharp
// PasBlazorAi.Server/Controllers/TasksController.cs
[ApiController]
[Route("api/[controller]")]
public class TasksController : ControllerBase
{
    private static readonly List<TaskItem> _tasks = [];

    [HttpGet]
    public IActionResult GetAll() => Ok(_tasks);

    [HttpPost]
    public IActionResult Create(TaskItem task)
    {
        task.Id = _tasks.Count + 1;
        _tasks.Add(task);
        return CreatedAtAction(nameof(GetAll), task);
    }
}
```

*(In-memory for now — we'll add a real store in B2.C3.)*

---

## Wiring Up the Client

The client's `HttpClient` is pre-configured to call the Server's base URL in the hosted model.
`TaskService` already uses `HttpClient` — no changes needed there.

---

## Error Handling Pattern

```csharp
public async Task<List<TaskItem>> GetTasksAsync()
{
    try
    {
        return await _http.GetFromJsonAsync<List<TaskItem>>("api/tasks") ?? [];
    }
    catch (HttpRequestException ex)
    {
        Console.Error.WriteLine($"Failed to load tasks: {ex.Message}");
        return [];
    }
}
```

---

## The Prompt We Used

```
Create a TasksController in PasBlazorAi.Server/Controllers/ with GET and POST endpoints.
Use an in-memory static list for now. Follow the existing controller patterns in the project.
Make sure the route matches what TaskService is calling.
Then test: run the app, add a task via the form, confirm it appears after refresh.
```

---

## The 15-Minute Exercise

1. Run the prompt, let Claude create the controller
2. `dotnet run` the server project
3. Add a task — confirm it round-trips through the real API
4. Refresh the page — confirm tasks persist (in-memory, so only for this session)

---

> **Next:** [B2.C3.V1 — JavaScript Interop](../chapter-03-advanced/verse-01-js-interop.md)
> **Prev:** [B2.C2.V2 — Forms & Validation](./verse-02-forms-and-validation.md)
