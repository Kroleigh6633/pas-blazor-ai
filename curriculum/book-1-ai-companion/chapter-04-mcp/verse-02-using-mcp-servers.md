# B1.C4.V2 — Using Existing MCP Servers

> **Syllabus ref:** B1.C4.V2
> **Track:** AI Companion
> **Prereqs:** B1.C4.V1

---

## Connecting an MCP Server

MCP servers are configured in `~/.claude/claude.json` (global) or `.claude/claude.json` (project-scoped).

```json
{
  "mcpServers": {
    "my-server": {
      "command": "node",
      "args": ["/path/to/server/index.js"]
    }
  }
}
```

Once connected, Claude can use the server's tools automatically.

---

## Useful Community MCP Servers

| Server | What It Does |
|--------|-------------|
| `@modelcontextprotocol/server-filesystem` | Scoped file system access |
| `@modelcontextprotocol/server-github` | Read repos, issues, PRs via Claude |
| `@modelcontextprotocol/server-postgres` | Query a Postgres database |
| `@modelcontextprotocol/server-sqlite` | Query a local SQLite file |
| `@modelcontextprotocol/server-brave-search` | Web search via Brave API |

---

## Exercise — Connect the GitHub MCP Server

```bash
npm install -g @modelcontextprotocol/server-github
```

Add to `.claude/claude.json`:

```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "your-token-here"
      }
    }
  }
}
```

Now try:
```
List the open issues in Kroleigh6633/pas-blazor-ai.
```

---

## What to Notice

Claude doesn't change how you talk to it. It just *has more capability*.
The prompt is natural language. The MCP server does the work behind the scenes.

---

> **Next:** [B1.C4.V3 — Building a Custom MCP Server](./verse-03-building-mcp-server.md)
> **Prev:** [B1.C4.V1 — What Is MCP?](./verse-01-what-is-mcp.md)
