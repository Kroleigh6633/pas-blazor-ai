# B1.C4.V1 — What Is MCP?

> **Syllabus ref:** B1.C4.V1
> **Track:** AI Companion
> **Prereqs:** B1.C3.V3

---

## The Problem

Built-in tools cover files, shell, and the web.
But what about **your** data? Your database? Your internal APIs? Your CI system?

MCP (Model Context Protocol) is the answer.

---

## What Is MCP?

MCP is an open protocol that lets you expose **tools and resources** to Claude
from any external system. Think of it as a plugin system — except the plugins
work with any MCP-compatible AI, not just Claude Code.

```
Your App ──(MCP Server)──► Claude Code ──► User
```

---

## What an MCP Server Can Expose

| Type | What It Is | Example |
|------|-----------|---------|
| **Tool** | A function Claude can call | `query_database`, `deploy_to_staging` |
| **Resource** | A data source Claude can read | Your schema, a config file, a doc store |
| **Prompt** | A pre-built prompt template | A structured report generator |

---

## Why This Changes Everything

Without MCP, you paste database output into the chat.
With MCP, Claude *queries your database directly* when it needs data.

Without MCP, you describe your API to the AI.
With MCP, Claude reads your OpenAPI spec as a resource and calls your endpoints.

---

## The 15-Minute Exercise

Think about your day-to-day work. What data do you constantly copy and paste
into AI prompts? That's your MCP opportunity.

Write down 3 candidates. We'll build one of them in B1.C4.V3.

---

> **Next:** [B1.C4.V2 — Using Existing MCP Servers](./verse-02-using-mcp-servers.md)
> **Prev:** [B1.C3.V3 — Practical Skill Examples](../chapter-03-skills/verse-03-skill-examples.md)
