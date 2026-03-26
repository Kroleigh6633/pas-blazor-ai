# B1.C2.V3 — The Agent Tool

> **Syllabus ref:** B1.C2.V3
> **Track:** AI Companion
> **Prereqs:** B1.C2.V2

---

## What Is the Agent Tool?

The Agent tool lets Claude spin up **specialized subagents** to handle complex or
parallel work autonomously. Think of it as Claude delegating to members of a team.

---

## Available Agent Types

| Type | Best For |
|------|----------|
| `general-purpose` | Multi-step research, open-ended exploration |
| `Explore` | Fast codebase searching across many files |
| `Plan` | Architecture decisions, implementation planning |
| `claude-code-guide` | Questions about Claude Code itself |

---

## Why It Matters

Some tasks are too broad for a single prompt:

```
# This is a job for an Explore agent
Find every place in the codebase where we make HTTP calls,
group them by service, and identify which ones have no error handling.
```

Instead of Claude doing this linearly (and burning your context window),
it delegates to an Explore agent that fans out across the codebase.

---

## Parallel Agents

Agents can run in parallel. For example:

```
Simultaneously:
1. Find all components that inject ITaskService
2. Find all components that inject IAuthService
3. Find all files in /src that haven't been modified this month
```

This is dramatically faster than three sequential searches.

---

## When NOT to Use It

- When you just need to read one file → use Read
- When you need a specific search → use Grep
- When the task is simple and contained → stay in main context

Agents protect your **context window**. Use them when results would be noisy
or when the task genuinely requires multi-step autonomous work.

---

> **Next:** [B1.C3.V1 — What Are Skills?](../chapter-03-skills/verse-01-what-are-skills.md)
> **Prev:** [B1.C2.V2 — Web Tools](./verse-02-web-tools.md)
