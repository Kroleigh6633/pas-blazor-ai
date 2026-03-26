# B1.C1.V1 — What Is Claude Code?

> **Syllabus ref:** B1.C1.V1
> **Track:** AI Companion
> **Prereqs:** None

---

## The One-Sentence Answer

Claude Code is a CLI tool that gives you an AI software engineer in your terminal —
one that can read your files, run commands, search the web, and write code alongside you.

---

## Installation

```bash
npm install -g @anthropic-ai/claude-code
claude
```

That's it. You're in the REPL.

---

## Three Ways to Use It

| Mode | How | Best For |
|------|-----|----------|
| **Interactive REPL** | `claude` | Conversation-style development |
| **One-shot** | `claude -p "your prompt"` | Scripts, CI, automation |
| **Continue session** | `claude --continue` | Picking up where you left off |

---

## What Claude Code Can See

When you run `claude` in a project directory, it has access to:

- Your files (read, write, edit)
- Your terminal (run commands, see output)
- The web (search, fetch docs)
- Your git history

It does **not** have access to anything outside your machine unless you give it.

---

## The Key Mental Shift

Stop thinking of it as a **chatbot**. Think of it as a **junior developer** sitting next to you who:
- Never gets tired
- Reads docs instantly
- Makes mistakes you need to review
- Gets dramatically better with clear instructions

---

## Try It

```
You: Read my project structure and tell me what kind of app this is.
```

---

## Prompts Used to Build This Verse

```
Create the directory and file structure for a Blazor AI learning curriculum.
Use a book/chapter/verse organization. Start with Book 1, Chapter 1.
```

---

> **Next:** [B1.C1.V2 — How to Think About Prompting](./verse-02-prompt-thinking.md)
