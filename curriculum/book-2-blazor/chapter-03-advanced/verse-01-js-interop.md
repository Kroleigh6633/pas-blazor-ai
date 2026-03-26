# B2.C3.V1 — JavaScript Interop

> **Syllabus ref:** B2.C3.V1
> **Track:** Blazor Development
> **Prereqs:** B2.C2.V3

---

## When You Need JS Interop

Blazor handles most UI needs natively, but some things still live in JavaScript:
- Browser APIs (clipboard, geolocation, notifications)
- Third-party JS libraries
- DOM manipulation Blazor can't reach

---

## Calling JS from C#

```csharp
@inject IJSRuntime JS

private async Task CopyToClipboard(string text)
{
    await JS.InvokeVoidAsync("navigator.clipboard.writeText", text);
}
```

---

## JS Module Pattern (Recommended)

Isolate your JS in a module rather than dumping it in `index.html`:

```javascript
// wwwroot/js/tasks.js
export function showToast(message) {
    // your toast logic
}
```

```csharp
private IJSObjectReference? _module;

protected override async Task OnAfterRenderAsync(bool firstRender)
{
    if (firstRender)
        _module = await JS.InvokeAsync<IJSObjectReference>(
            "import", "./js/tasks.js");
}

private async Task Notify(string msg)
    => await _module!.InvokeVoidAsync("showToast", msg);
```

---

## Calling C# from JS

```javascript
// In JS, call a [JSInvokable] C# method
dotNetHelper.invokeMethodAsync('RefreshTasks');
```

```csharp
[JSInvokable]
public async Task RefreshTasks() => await LoadTasksAsync();
```

---

## The Prompt We Used

```
Add a "Copy link" button to TaskCard that copies a task URL to the clipboard
using IJSRuntime. Use the JS module pattern — create wwwroot/js/tasks.js.
Don't modify any other components.
```

---

## The 15-Minute Exercise

1. Run the prompt
2. Click the "Copy link" button
3. Paste somewhere to confirm the clipboard value
4. Open DevTools → Network — notice no network call was made

---

> **Next:** [B2.C3.V2 — Authentication](./verse-02-authentication.md)
> **Prev:** [B2.C2.V3 — API Integration](../chapter-02-patterns/verse-03-api-integration.md)
