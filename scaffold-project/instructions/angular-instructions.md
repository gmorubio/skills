# Angular scaffold

Uses the official Angular CLI (`ng new`).

## Required tools

| Tool | Check | Install |
|---|---|---|
| Node.js 18+ | `node --version` | `brew install node` |

Run the CLI via `npx @angular/cli@latest` — no global install needed (skip the missing-tool prompt unless Node itself is missing).

## Generation

```bash
npx @angular/cli@latest new <kebab-case-name> \
  --style=scss --ssr=false --defaults
```

- `--defaults` avoids interactive prompts; adjust flags if the user stated preferences (SSR, zoneless, etc.).
- `ng new` already runs `npm install` and `git init` with an initial commit — do **not** re-init git; amend or follow up with the README commit instead.

No bundle/package id applies to this stack.

## Generic entry view

`ng new` generates a placeholder landing page in the root component — remove it. Replace the root component's template with only the project name as a heading and the description as a paragraph (no links, no logos, no bindings beyond those two strings), clear the placeholder styles, and update the generated root component spec so it just checks the component renders the project name.

## Build verification

```bash
npm run build
```

## Run command (for the README and final report)

```bash
npm start
```

(serves on http://localhost:4200)
