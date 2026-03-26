# B1.C5.V2 — The MCP Shell Is Just HTTP

## What You'll Learn

Why the MCP shell doesn't care what's behind its tools — and how that principle
keeps the platform maintainable as it grows.

---

## The Insight

Every MCP tool call is ultimately an HTTP call. The TypeScript server receives the
call, does some work, returns JSON. What it calls to do that work is invisible to
Claude and invisible to the shell.

```
Claude  →  MCP protocol  →  shell  →  tool handler  →  HTTP  →  anything
```

"Anything" can be:

- A C# Kestrel API on `localhost:5000`
- A Python FastAPI service
- A Go binary
- A SQL stored procedure called via a thin C# proxy
- A file on the share

The shell doesn't know. The shell doesn't care. The shell routes tool calls by name
and returns results. That's all it does.

---

## Why This Matters

When the initial platform was built, the TypeScript servers used `mssql` — a Node.js
package — to talk to SQL Server directly. That brought the entire Azure SDK (~63 packages)
into the TypeScript monorepo. The test runner ran out of memory trying to scan the
dependency tree.

The fix was one sentence:

> "Use a C# library — that natively supports SQL. The MCP shell shouldn't care."

Nothing changed in the shell. Nothing changed in the MCP protocol. One TypeScript file
(`sql-client.ts`) was deleted and replaced with four HTTP functions (`api-client.ts`).
The C# API handles SQL now. The TypeScript servers are thin.

---

## The Rule

**TypeScript MCP servers make HTTP calls. They do not have drivers.**

No SQL drivers. No graph database drivers. No message broker clients.
Those all live in the C# API where the right language tooling exists for each concern.

```typescript
// What TypeScript servers look like
import { apiGet, apiPost } from '@ai-companion/utils';

export async function getTasks(args) {
  return apiGet('/tasks');
}

export async function createDocument(args) {
  return apiPost('/documents', args);
}
```

Four functions. No imports of anything database-related. The tool handler is a
thin translation layer: MCP args in, HTTP call, JSON out.

---

## What the C# API Owns

| Concern | Lives in |
|---------|---------|
| SQL queries | C# (Microsoft.Data.SqlClient) |
| Service Broker queues | C# (ADO.NET RECEIVE/SEND) |
| File share reads/writes | C# (System.IO) |
| Neo4j queries | graph-server → C# proxy or direct Bolt |
| Ollama HTTP calls | embeddings-server (TypeScript is fine here — it's just HTTP) |

---

## The Prompt We Used

> "Use a c# library, that natively supports sql. let's not over think this.
> the api could be c# rest api for all I care, kestrel could be used to host the api,
> the mcp shell shouldn't care."

That single message defined the architecture. It's now ADR-0007.

---

## 15-Minute Exercise

Look at `shared/utils/src/api-client.ts`. It has four functions. Your task:

1. Write out (on paper or in comments) what `GET /tasks` would return
2. Write out what `POST /documents` would accept as a body
3. Identify one tool in `fragment-server/src/tools.ts` that currently references
   `@ai-companion/utils` functions — trace what those would map to as HTTP endpoints
4. Note: is there anything in any server's `tools.ts` that could NOT be expressed
   as a simple HTTP call? That's a candidate for a new C# endpoint.
