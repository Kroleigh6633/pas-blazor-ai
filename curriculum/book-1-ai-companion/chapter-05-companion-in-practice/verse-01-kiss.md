# B1.C5.V1 — KISS: Stopping the Spin

## What You'll Learn

How to recognize when your AI companion is over-engineering, and how to stop it before it burns your session budget.

---

## The Pattern

AI companions are very good at making simple problems complicated. Left unchecked, a session can spend an hour on test runner configuration for a problem that doesn't exist yet. The spin looks productive — lots of files, lots of output — but the outcome is worse than where you started.

Signs you're in the spin:

- The AI is modifying the same config file three or four times in a row
- The explanation of the problem is longer than the problem itself
- A new tool, package, or framework has appeared that wasn't in the original plan
- You don't understand what the AI is doing — and you asked

The rule: **if you don't understand it, it's wrong.** Complexity you can't follow is complexity you can't maintain.

---

## What Happened in This Session

During platform setup, the AI chose `mssql` (a Node.js SQL Server package) for database access in TypeScript MCP servers. That package carries the entire Azure SDK as a dependency. When the test runner (Vite) scanned the dependency tree, it tried to bundle hundreds of Azure SDK modules and ran out of memory.

The AI's response was to try six different Vite configuration fixes over forty minutes. None worked. The actual solution took one sentence:

> "Use a C# REST API for data access. The MCP shell calls HTTP — it doesn't care what answers."

The fix removed the problem entirely rather than fighting it.

---

## The Lesson

**Match the tool to the domain.** This project builds Blazor apps in C#. SQL Server is a Microsoft product with a first-class C# driver (`Microsoft.Data.SqlClient`). Making a Node.js package speak to SQL Server is the wrong layer.

Architecture after the correction:

```
TypeScript MCP servers  →  HTTP  →  C# Kestrel API  →  SQL Server
```

- TypeScript stays thin: it makes HTTP calls
- C# handles data: it knows SQL, EF Core, and .NET idioms natively
- The MCP shell doesn't care what's behind the HTTP endpoint

This is KISS. Each layer does what it's good at.

---

## How to Stop the Spin

When you see the AI looping on a problem, say this:

> "Stop. Explain the problem in one sentence. What is the simplest thing that could work?"

If the AI can't explain the problem in one sentence, the approach is wrong. Ask it to start over with a simpler design.

---

## The Prompt We Used

> "I am not sure why Vite is looking at Azure SQL at all. Use a C# library — that natively supports SQL. Let's not overthink this."

One sentence. Redirected forty minutes of spinning into a clean architecture decision.

---

## 15-Minute Exercise

Look at the `ai-companion` MCP servers. The `shared/utils/sql-client.ts` file currently uses `mssql`. Your task:

1. Sketch (on paper or in a comment) what a `GET /tasks` endpoint would look like in a minimal C# Kestrel API
2. Sketch what `shared/utils/api-client.ts` would look like — an HTTP client that calls that endpoint
3. Note what disappears from the TypeScript codebase when you make this swap

You don't need to write the code yet. The exercise is to see how much complexity evaporates.
