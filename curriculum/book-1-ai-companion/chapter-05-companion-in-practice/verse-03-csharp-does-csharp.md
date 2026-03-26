# B1.C5.V3 — Letting C# Do C# Things

## What You'll Learn

What belongs in the C# API, why, and how the architecture stays clean as the
platform grows.

---

## The Principle

Every language has things it does natively well. The rule is simple:

**Put code in the language that has the best tooling for the job.**

| Job | Best language | Why |
|-----|--------------|-----|
| SQL Server data access | C# | Microsoft.Data.SqlClient is the authoritative driver |
| Service Broker messaging | C# | ADO.NET RECEIVE/SEND, transactional |
| File system operations | C# | System.IO, no ceremony |
| MCP protocol | TypeScript | The SDK is Node.js-first |
| Ollama HTTP calls | TypeScript | Pure HTTP, no driver needed |
| Blazor UI | C# | It's Blazor |
| Neo4j queries | C# | Official .NET driver |

The MCP shell and API servers are TypeScript because the MCP SDK is Node.js.
Everything behind the HTTP boundary is C# because that's what this project is.

---

## The C# API Structure

```
src/
  PasCompanion.Api/
    Program.cs                  ← Kestrel host, route registration
    Endpoints/
      TasksEndpoints.cs         ← /tasks routes
      DocumentsEndpoints.cs     ← /documents routes
      MemoryEndpoints.cs        ← /memory routes
      QueueEndpoints.cs         ← /queue routes (Service Broker)
    Data/
      SqlConnectionFactory.cs   ← connection pooling
      TaskRepository.cs
      DocumentRepository.cs
      MessageQueueRepository.cs ← Service Broker RECEIVE/SEND
    BlobStore/
      FileBlobStore.cs          ← file share read/write (ADR-0002)
    Migrations/
      001_init.sql              ← same migration, run from C# startup
```

Minimal API, no MVC overhead. Each endpoint file registers its own routes.

---

## Why Dapper, Not EF Core

Entity Framework Core is powerful but adds ceremony for what we need here:
raw SQL control, stored procedure calls, Service Broker RECEIVE with conversation handles.

Dapper maps query results to C# objects with one line:

```csharp
var tasks = await conn.QueryAsync<Task>(
    "SELECT * FROM Tasks WHERE status = @status",
    new { status });
```

If we need migrations and schema tracking, that's a separate concern (FluentMigrator
or the raw SQL files we already have).

---

## The Startup Pattern

`Program.cs` starts Kestrel, wires routes, and optionally runs pending migrations:

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddSingleton<SqlConnectionFactory>();
builder.Services.AddSingleton<FileBlobStore>();

var app = builder.Build();

app.MapTasksEndpoints();
app.MapDocumentsEndpoints();
app.MapMemoryEndpoints();
app.MapQueueEndpoints();

app.Run("http://localhost:5000");
```

The `session-start.sh` hook checks if port 5000 is listening and starts the API if not:

```bash
if ! curl -sf http://localhost:5000/health >/dev/null 2>&1; then
  dotnet run --project src/PasCompanion.Api &
fi
```

---

## What This Gives the Curriculum

The Blazor Task Management Dashboard in Book 2 is built on this same C# API.
The dashboard is a Blazor WebAssembly app that calls the same endpoints the
MCP tools call. One API, two clients: the AI companion (via MCP) and the human
(via Blazor).

This is not an accident. The curriculum demonstrates that AI-assisted development
and human development use the same backend. The companion helps build the thing
that powers the companion.

---

## The Prompt We Used

> "the api could be c# rest api for all I care, kestrel could be used to host
> the api, the mcp shell shouldn't care."

That line — written in frustration at a spinning AI — defined the entire backend
architecture of this project.

---

## 15-Minute Exercise

Open `src/PasCompanion.Api/` (it doesn't exist yet — you're going to design it).

1. Create a file `src/PasCompanion.Api/Endpoints/TasksEndpoints.cs` as a stub —
   just the class, the route registrations, and empty method bodies
2. Define `GET /tasks`, `POST /tasks`, `PATCH /tasks/{ghId}/status`
3. For each route, write one sentence in a comment: what SQL query does this call?

You're not implementing it yet. You're making the contract explicit so the AI
companion knows exactly what to build when you give it the task.
