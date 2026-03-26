# B1.C2.V2 — Web Tools

> **Syllabus ref:** B1.C2.V2
> **Track:** AI Companion
> **Prereqs:** B1.C2.V1

---

## WebSearch

Lets Claude query the web and synthesize results in context.

```
Search for the latest MudBlazor breaking changes in v7.
```

```
Is there a known bug with EditForm and nested components in .NET 9?
```

Useful when:
- You hit an error that might have a public fix
- You need the latest docs on a rapidly-changing API
- You want to verify something from memory is still current

---

## WebFetch

Fetches the full content of a specific URL — docs, GitHub issues, NuGet pages.

```
Fetch https://mudblazor.com/components/card#api and summarize the available parameters.
```

```
Fetch the GitHub issue at [url] and tell me if there's a workaround.
```

---

## Combining Them

```
Search for how to configure OIDC in Blazor WASM with .NET 9,
then fetch the most relevant official docs page and apply the
pattern to our Program.cs.
```

This is one of the most powerful workflows: **search → read → apply**.

---

## Practical Tips

- Be specific about *what kind* of information you want back
- Web results are synthesized, not always perfectly accurate — review before using
- Prefer fetching official docs over relying on AI memory for versioned APIs

---

> **Next:** [B1.C2.V3 — The Agent Tool](./verse-03-agent-tool.md)
> **Prev:** [B1.C2.V1 — Built-in Tools](./verse-01-builtin-tools.md)
