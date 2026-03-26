# Prompt Library — Code Review

Prompts for reviewing and improving existing code.

---

## Pre-PR Review

```
Review all staged changes.
Check for:
1. Security issues (missing auth checks, injection risks, exposed secrets)
2. Logic errors or unhandled edge cases
3. Violations of existing patterns in the codebase
4. Missing error handling
5. Performance concerns

Output: findings grouped as [CRITICAL] [WARNING] [INFO] with file:line references.
Do not fix anything — report only.
```

---

## Component Review

```
Read [COMPONENT FILE].
Review it as a senior Blazor developer. Check:
- Is the component doing too much? (SRP)
- Are parameters well-named and documented?
- Is state managed appropriately?
- Are there unnecessary re-renders?
- Is it accessible?

Suggest improvements, but distinguish between "must fix" and "nice to have".
```

---

## Security Review

```
Review [FILE OR DIRECTORY] for security issues.
Focus on: auth bypass, injection risks, sensitive data exposure, CORS misconfiguration,
unvalidated input reaching the database or shell.
Cite each finding with file:line and severity.
```

---

## Dependency Review

```
Review our NuGet packages. Identify:
- Packages with known vulnerabilities (check via `dotnet list package --vulnerable`)
- Packages that are outdated by more than one major version
- Packages we're importing but not using

Propose a remediation plan.
```

---

## Architecture Review

```
Read the full /src directory structure.
Assess whether the project organization still makes sense given its current size.
Identify: coupling issues, missing abstractions, over-engineering.
Give 3-5 concrete recommendations ranked by impact.
```
