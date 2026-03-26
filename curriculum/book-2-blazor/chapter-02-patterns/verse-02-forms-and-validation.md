# B2.C2.V2 — Forms & Validation

> **Syllabus ref:** B2.C2.V2
> **Track:** Blazor Development
> **Prereqs:** B2.C2.V1

---

## The Blazor Form Stack

```
EditForm → DataAnnotationsValidator → ValidationSummary / ValidationMessage
```

Blazor's form system is model-driven — you define rules on the model, not in the UI.

---

## The Model

```csharp
// PasBlazorAi.Shared/Models/TaskItem.cs
public class TaskItem
{
    public int Id { get; set; }

    [Required(ErrorMessage = "Title is required")]
    [MaxLength(100)]
    public string Title { get; set; } = string.Empty;

    [Required]
    public DateTime DueDate { get; set; } = DateTime.Today.AddDays(7);

    public string Status { get; set; } = "Open";
}
```

---

## The Form Component

```razor
<EditForm Model="newTask" OnValidSubmit="HandleSubmit">
    <DataAnnotationsValidator />
    <ValidationSummary />

    <MudTextField @bind-Value="newTask.Title" Label="Title" For="@(() => newTask.Title)" />
    <MudDatePicker @bind-Date="dueDate" Label="Due Date" />
    <MudButton ButtonType="ButtonType.Submit">Add Task</MudButton>
</EditForm>

@code {
    private TaskItem newTask = new();
    private DateTime? dueDate;

    private async Task HandleSubmit()
    {
        if (dueDate.HasValue)
            newTask.DueDate = dueDate.Value;
        await TaskService.AddTaskAsync(newTask);
        newTask = new(); // reset form
    }
}
```

---

## The Prompt We Used

```
Add a task creation form to Index.razor using Blazor's EditForm.
The form should create a TaskItem with Title and DueDate.
Add DataAnnotations to TaskItem in Shared: Required on Title (max 100 chars),
Required on DueDate. Show validation messages inline using MudTextField's For parameter.
On valid submit, call TaskService.AddTaskAsync and reset the form.
```

---

## The 15-Minute Exercise

1. Run the prompt, review the changes
2. Try submitting with an empty title — confirm validation fires
3. Try a title > 100 chars — confirm max length validation fires
4. Submit a valid form — confirm the task appears in the list

---

> **Next:** [B2.C2.V3 — API Integration](./verse-03-api-integration.md)
> **Prev:** [B2.C2.V1 — Services & DI](./verse-01-services-and-di.md)
