# B1.C4.V3 — Building a Custom MCP Server

> **Syllabus ref:** B1.C4.V3
> **Track:** AI Companion
> **Prereqs:** B1.C4.V2

---

## What We'll Build

A minimal MCP server that exposes one tool: `get_task_summary`.
It reads from the Blazor app's data layer and returns a summary for Claude to use.

*This is a scaffold — we'll flesh it out fully when we have the Blazor app running in Book 2.*

---

## Minimal Server Structure (Node.js)

```javascript
import { Server } from "@modelcontextprotocol/sdk/server/index.js";
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";

const server = new Server(
  { name: "pas-blazor-ai", version: "1.0.0" },
  { capabilities: { tools: {} } }
);

server.setRequestHandler("tools/list", async () => ({
  tools: [{
    name: "get_task_summary",
    description: "Returns a summary of tasks from the app database",
    inputSchema: {
      type: "object",
      properties: {
        status: { type: "string", enum: ["open", "closed", "all"] }
      },
      required: ["status"]
    }
  }]
}));

server.setRequestHandler("tools/call", async (req) => {
  // Connect to your data source here
  return { content: [{ type: "text", text: "Summary goes here" }] };
});

const transport = new StdioServerTransport();
await server.connect(transport);
```

---

## The Pattern

1. Define your tools (name, description, input schema)
2. Handle `tools/call` — connect to your real data source
3. Return structured content
4. Register in `.claude/claude.json`

---

## Book 2 Connection

In **B2.C2.V3** we build the task API. In **B1.C4.V3** (this verse, revisited),
we wrap it with an MCP server so Claude can query live task data during development.

This is the full circle: **AI helps you build the app → the app's data feeds back to the AI**.

---

## The 15-Minute Exercise

From the list you made in B1.C4.V1, pick one data source.
Sketch the `tools/list` schema for a single tool that would expose it.
Don't build it yet — just design the interface.

---

> **Book 1 Complete.** Continue to [B2.C1.V1 — Project Setup](../../book-2-blazor/chapter-01-fundamentals/verse-01-project-setup.md)
> **Prev:** [B1.C4.V2 — Using Existing MCP Servers](./verse-02-using-mcp-servers.md)
