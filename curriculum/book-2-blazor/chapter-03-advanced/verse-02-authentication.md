# B2.C3.V2 — Authentication

> **Syllabus ref:** B2.C3.V2
> **Track:** Blazor Development
> **Prereqs:** B2.C3.V1

---

## The Blazor Auth Model

Blazor WASM uses the browser's standard OIDC flow:

```
User clicks Login → Redirect to IdP → Token returned → Stored in browser → Sent with API calls
```

The `Microsoft.AspNetCore.Components.WebAssembly.Authentication` package handles this.

---

## What We'll Add

- Login / logout buttons in the nav
- `[Authorize]` protection on the dashboard route
- The current user's name displayed in the header
- Server-side JWT validation on the API

---

## Key Components (Built-In)

| Component | Purpose |
|-----------|---------|
| `AuthorizeView` | Show/hide UI based on auth state |
| `AuthorizeRouteView` | Protect entire routes |
| `RedirectToLogin` | Auto-redirect unauthenticated users |
| `LoginDisplay` | User name + logout button |

---

## The Prompt We Used

```
Add OIDC authentication to PasBlazorAi using Microsoft.AspNetCore.Components.WebAssembly.Authentication.
Use a local development identity provider (we'll use the built-in .NET dev certs for now).
Protect the /dashboard route. Add LoginDisplay to MainLayout.razor.
Add [Authorize] to TasksController so unauthenticated API calls return 401.
Show me all file changes before applying them.
```

---

## The 15-Minute Exercise

This verse is heavier — the exercise spans two sessions:

**Session 1 (today):**
1. Run the prompt and review the proposed changes
2. Apply and verify the login redirect works

**Session 2 (next time):**
1. Add a real OIDC provider (Azure AD, Auth0, etc.)
2. Test role-based access

---

> **Next:** [B2.C3.V3 — Performance & Deployment](./verse-03-performance.md)
> **Prev:** [B2.C3.V1 — JavaScript Interop](./verse-01-js-interop.md)
