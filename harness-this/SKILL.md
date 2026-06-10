---
name: harness-this
description: Set up the AI development harness for a project — generate the instructions markdown file (CLAUDE.md, .cursorrules, copilot-instructions.md, AGENTS.md), custom agents, skills, hooks, and MCP wiring tailored to the detected (or described) stack and AI host(s). Use when the user wants to configure their AI tooling for a project, wire up an AI dev environment, or mentions "harness this" / "set up the harness".
---

Set up the AI development harness for the current project. The harness is the AI-side tooling (config files, custom agents, skills, hooks, MCP wiring) that lets AI coding tools work well on this specific project — not the project's own scaffolding.

## Read first

Read the principle files in the `principles/` subdirectory of this skill before proposing anything. Each encodes meta-principles for one type of harness artifact, and they are stack-agnostic and host-agnostic by design — apply them to whatever stack and host(s) are in play:

- `principles/instructions-principles.md` — principles for the always-on project instructions file (`CLAUDE.md`, `AGENTS.md`, `copilot-instructions.md`, `.cursorrules`, `.clinerules`, `CONVENTIONS.md`, etc.).
- `principles/agents-principles.md` — principles for custom agents (subagents, delegated workers).
- `principles/skills-principles.md` — principles for custom skills (slash commands, named workflows).

If a principle file is missing, warn the user and proceed using your own judgment for that artifact type.

## Inputs

Work from either:
- The existing project on disk (inspect package.json / Gemfile / Cargo.toml / pyproject.toml / pubspec.yaml / etc., directory layout, frameworks present), OR
- An explicit description the user gives (for monorepos, polyglot projects, or when inspection is ambiguous).

If both are available, reconcile and ask the user to confirm any disagreements before continuing.

## Procedure

1. **Inspect the project** (or read the user's description) and identify: stack, frameworks, test runner, package manager, conventions, and anything load-bearing for AI guidance. Report what you found and ask the user to correct any wrong inferences.

2. **Detect AI host(s)** by looking for telltales (`.claude/`, `.cursor/`, `.clinerules`, `AGENTS.md`, `copilot-intructions.md`, `.aider.conf.yml`, `CONVENTIONS.md`, etc.). Show what's detected, confirm with the user, and ask whether they want to add hosts beyond what's detected. There is no fixed host list — if the user names a host you don't fully know, ask them about its config conventions and follow what they describe.

3. **Inventory existing harness artifacts.** For each detected host, enumerate what is already wired: existing skills, agents, hooks, MCP servers, slash commands, and any supporting files. Read enough of each to understand its purpose (descriptions, briefs, top-line comments). Surface this inventory to the user. Use it for two things:
   - **Avoid duplication.** If an existing skill or agent already covers a planned intent, propose referencing or extending it instead of creating a parallel artifact. Ask the user before recreating anything that overlaps with existing functionality.
   - **Wire dependencies forward.** When a new agent is going to be created, scan the inventory for skills it should call and reference them in its brief. When a new skill is going to be created, scan for agents it should delegate to and reference them in its procedure. Carry these references into the plan so the ordering rule in step 5 has them to work with.

4. **Propose an intent-first plan.** List the *intents* (e.g. "encode project conventions", "capture migration workflow", "wire Postgres MCP"), and for each, show the per-host file mapping inline: which artifact each chosen host gets, or `N/A` with a one-line reason if the host has no equivalent. Note any cross-references to existing or newly planned artifacts so dependencies are visible. Ask for approval or edits before generating anything.

5. **Walk file-by-file.** Order files by dependency — always create the referenced artifact before the one that references it. If an agent will invoke certain skills, create those skills first, then the agent. If a skill delegates work to an agent, create the agent first, then the skill. The same applies to any other reference chain (e.g. a skill that reads a sibling principles or templates file). For each file in the approved plan:
   - If the file does not exist: propose contents, summarize what you're about to write, ask the user whether they want anything specific added or changed for that file, then write.
   - If the file already exists: read it, propose a merged version that preserves the user's existing content, show the diff, and ask the user to accept / edit / skip.

6. **Validate.** After all writes:
   - Mechanical: confirm JSON/YAML files parse, referenced paths exist, MCP server references resolve.
   - Manual checklist: print a short list of prompts the user can run in a fresh session to confirm the harness behaves as intended (e.g. "open a fresh session and ask 'where do migrations live?' — the answer should reference db/migrate per CLAUDE.md").

## Boundaries

- **Emit config files only.** Do not execute installation or setup commands. If installation is required (npm/uv/brew/pip packages, env vars, directory creation, etc.), print the exact commands for the user to run themselves.
- **Do not generate project scaffolding.** No npm scripts, Makefiles, Dockerfiles, CI configs, or other project tooling. This skill targets AI-side tooling only.
- **Translate intent per host.** Same intent, host-appropriate artifacts. Do not force a Claude Code idiom (e.g. subagents, hooks) into a host that has no equivalent — mark it `N/A` in the plan with a one-line reason and move on.
