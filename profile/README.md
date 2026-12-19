<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/lootless/.github/main/profile/hero-dark.png">
  <img src="https://raw.githubusercontent.com/lootless/.github/main/profile/hero-light.png" alt="Lootless. Get breached. Lose nothing. A secure-by-default web framework and isolation layer for Node.js." width="100%">
</picture>

Instead of promising a wall that stops every attack, Lootless is built so that code execution gained through a bug reaches as little as possible: no secrets, no network, and only the capability of the request it runs in.

```bash
npm install lootless
```

| Part | What it does |
|---|---|
| **Framework** | Schemas on every input, auto-escaped HTML, signed sessions, CSRF and host checks on by default |
| **Isolation** (experimental) | Handlers run in per-request sandboxes (WebAssembly, process, or cell tier) that hold only that request's capability |
| **Lockdown** | `lootless-start` runs the app under Node's permission model and V8 flags; one reviewed `lootless.policy.json` lists the exceptions |
| **Shield** | A hardening reverse proxy in front of an app you cannot rewrite, in any language |
| **Vault** | Per-user field encryption with keys held by a separate key server |

No npm dependencies. Releases are built in GitHub Actions with npm trusted publishing and provenance; verify them with `npm audit signatures`.

[Repository](https://github.com/lootless/lootless) · [npm](https://www.npmjs.com/package/lootless) · [Security policy](https://github.com/lootless/lootless/blob/main/SECURITY.md)
