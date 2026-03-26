# Syllabus — PAS Blazor AI

Reference this file during sessions to navigate curriculum by `B#.C#.V#` address.

---

## Book 1 — Your AI Companion

### Chapter 1: Getting Started

| Ref | Title | Key Takeaway |
|-----|-------|-------------|
| B1.C1.V1 | [What Is Claude Code?](./curriculum/book-1-ai-companion/chapter-01-getting-started/verse-01-what-is-claude-code.md) | Installation, the REPL, modes |
| B1.C1.V2 | [How to Think About Prompting](./curriculum/book-1-ai-companion/chapter-01-getting-started/verse-02-prompt-thinking.md) | Intent, context, constraints |
| B1.C1.V3 | [Anatomy of a Great Prompt](./curriculum/book-1-ai-companion/chapter-01-getting-started/verse-03-anatomy-of-a-prompt.md) | The prompt template pattern |

### Chapter 2: Tools

| Ref | Title | Key Takeaway |
|-----|-------|-------------|
| B1.C2.V1 | [Built-in Tools](./curriculum/book-1-ai-companion/chapter-02-tools/verse-01-builtin-tools.md) | Read, Write, Edit, Bash, Glob, Grep |
| B1.C2.V2 | [Web Tools](./curriculum/book-1-ai-companion/chapter-02-tools/verse-02-web-tools.md) | WebSearch, WebFetch |
| B1.C2.V3 | [The Agent Tool](./curriculum/book-1-ai-companion/chapter-02-tools/verse-03-agent-tool.md) | Parallel subagents, delegation |

### Chapter 3: Custom Skills & Slash Commands

| Ref | Title | Key Takeaway |
|-----|-------|-------------|
| B1.C3.V1 | [What Are Skills?](./curriculum/book-1-ai-companion/chapter-03-skills/verse-01-what-are-skills.md) | Skills vs built-in commands |
| B1.C3.V2 | [Building Your First Skill](./curriculum/book-1-ai-companion/chapter-03-skills/verse-02-building-your-first-skill.md) | File format, triggers, scope |
| B1.C3.V3 | [Practical Skill Examples](./curriculum/book-1-ai-companion/chapter-03-skills/verse-03-skill-examples.md) | /commit, /review-pr, /scaffold |

### Chapter 4: MCP Servers

| Ref | Title | Key Takeaway |
|-----|-------|-------------|
| B1.C4.V1 | [What Is MCP?](./curriculum/book-1-ai-companion/chapter-04-mcp/verse-01-what-is-mcp.md) | Protocol overview, why it matters |
| B1.C4.V2 | [Using Existing MCP Servers](./curriculum/book-1-ai-companion/chapter-04-mcp/verse-02-using-mcp-servers.md) | Configuration, built-in servers |
| B1.C4.V3 | [Building a Custom MCP Server](./curriculum/book-1-ai-companion/chapter-04-mcp/verse-03-building-mcp-server.md) | Node/Python SDK, tools, resources |

### Chapter 5: Working With Your AI Companion

| Ref | Title | Key Takeaway |
|-----|-------|-------------|
| B1.C5.V1 | [KISS: Stopping the Spin](./curriculum/book-1-ai-companion/chapter-05-companion-in-practice/verse-01-kiss.md) | Recognize over-engineering; redirect early |
| B1.C5.V2 | [The MCP Shell Is Just HTTP](./curriculum/book-1-ai-companion/chapter-05-companion-in-practice/verse-02-mcp-shell-is-http.md) | MCP tools call REST; the shell doesn't care what answers |
| B1.C5.V3 | [Letting C# Do C# Things](./curriculum/book-1-ai-companion/chapter-05-companion-in-practice/verse-03-csharp-does-csharp.md) | Data access lives in C#/Kestrel; TypeScript stays thin |

---

## Book 2 — Blazor Development

### Chapter 1: Fundamentals

| Ref | Title | Key Takeaway |
|-----|-------|-------------|
| B2.C1.V1 | [Project Setup](./curriculum/book-2-blazor/chapter-01-fundamentals/verse-01-project-setup.md) | `dotnet new`, solution structure |
| B2.C1.V2 | [Components & Razor Syntax](./curriculum/book-2-blazor/chapter-01-fundamentals/verse-02-components-and-razor.md) | .razor files, lifecycle, parameters |
| B2.C1.V3 | [Data Binding](./curriculum/book-2-blazor/chapter-01-fundamentals/verse-03-data-binding.md) | @bind, one/two-way, events |

### Chapter 2: Real-World Patterns

| Ref | Title | Key Takeaway |
|-----|-------|-------------|
| B2.C2.V1 | [Services & Dependency Injection](./curriculum/book-2-blazor/chapter-02-patterns/verse-01-services-and-di.md) | Scoped vs singleton, Program.cs |
| B2.C2.V2 | [Forms & Validation](./curriculum/book-2-blazor/chapter-02-patterns/verse-02-forms-and-validation.md) | EditForm, DataAnnotations, FluentValidation |
| B2.C2.V3 | [API Integration](./curriculum/book-2-blazor/chapter-02-patterns/verse-03-api-integration.md) | HttpClient, typed clients, error handling |

### Chapter 3: Advanced Topics

| Ref | Title | Key Takeaway |
|-----|-------|-------------|
| B2.C3.V1 | [JavaScript Interop](./curriculum/book-2-blazor/chapter-03-advanced/verse-01-js-interop.md) | IJSRuntime, module imports |
| B2.C3.V2 | [Authentication](./curriculum/book-2-blazor/chapter-03-advanced/verse-02-authentication.md) | OIDC, role-based auth, Blazor auth state |
| B2.C3.V3 | [Performance & Deployment](./curriculum/book-2-blazor/chapter-03-advanced/verse-03-performance.md) | Rendering modes, lazy loading, publish |

---

## Prompt Library Cross-Reference

| Topic | File |
|-------|------|
| Scaffolding new features | [prompts/library/scaffolding.md](./prompts/library/scaffolding.md) |
| Debugging & diagnosis | [prompts/library/debugging.md](./prompts/library/debugging.md) |
| Code review | [prompts/library/review.md](./prompts/library/review.md) |
| Task decompose → validate → implement | [prompts/library/task-workflow.md](./prompts/library/task-workflow.md) |
