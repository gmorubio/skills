# Principles: the always-on project instructions file

These principles apply when designing the file (or files) each AI coding host injects into the model's context at the start of every session — `CLAUDE.md`, `AGENTS.md`, `copilot-instructions.md`, `.cursorrules`, `.clinerules`, `CONVENTIONS.md`, and so on. Whatever the host calls it, this file is the single highest-leverage piece of the harness: it touches every session, every research pass, every plan, and every diff the AI produces. Treat it accordingly.

These principles are stack-agnostic and host-agnostic by design.

## Why this file exists

The model is stateless. It knows nothing about your codebase when a session starts. The always-on instructions file is the only context guaranteed to enter every session, so its job is **onboarding**. Cover three things, and only these three:

- **What:** the stack, the project structure, a map of the codebase. Especially load-bearing in monorepos — say what each app/package is and where things live.
- **Why:** the purpose of the project and of its parts. What is each thing for?
- **How:** how to do meaningful work here — package manager, test runner, type-check, build, conventions for verifying a change is actually correct.

## Less is more

Frontier thinking models follow roughly 150–200 instructions with reasonable consistency. Smaller and non-thinking models follow far fewer, and their instruction-following degrades much faster. The host's own system prompt already consumes a chunk of that budget before you write a single line.

Two consequences:

- Instruction-following degrades **uniformly** as instruction count grows. Adding a thirtieth instruction doesn't only weaken the new one — it weakens all of them.
- Many hosts explicitly tell the model that this file may or may not be relevant to the current task. The more off-topic content it contains, the more the model learns to discount the file as a whole.

So: include as few instructions as you can. Every instruction in this file should be **universally applicable** to almost any task in this project. If it only matters for one feature area, it does not belong here.

## Keep it short

There is no rigorous threshold, but practical experience converges on **under ~300 lines, and shorter is better.** Well-tuned root files often sit under 60 lines.

## Progressive disclosure

You can't fit every useful instruction in a short file, so don't try. Push task-specific and area-specific guidance into separate files with self-describing names, e.g.:

```
agent_docs/
  building.md
  running_tests.md
  service_architecture.md
  database_schema.md
```

In the always-on file, list these with a one-line description each and tell the model when to read them — or instruct it to propose which ones it intends to read before reading. The model only pays the context cost when the work actually calls for it.

**Prefer pointers to copies.** Don't paste code snippets into these files — they rot fast. Reference `path/to/file.ext:line` so the model goes to the authoritative source.

## Don't make the model a linter

Don't put code style or formatting rules in the always-on file. Linters and formatters are deterministic, fast, and cheap — the model is none of those. Wire enforcement through deterministic tooling instead:

- A pre-commit or save-time hook that runs the formatter.
- A post-tool-call hook (if the host supports one) that runs the linter and surfaces errors back to the model to fix.
- A slash command or saved prompt that points the model at the current diff and asks it to address linter output.

The model picks up codebase conventions from in-context learning. A couple of searches across existing code usually do more for consistency than a list of rules.

## Don't auto-generate it

Most hosts ship an "init"-style command that scans the repo and produces an instructions file. The output is almost always bloated, generic, and dilutes the leverage of the file. Because this file affects every session and every artifact downstream, a single wrong line here multiplies into many wrong lines later. Write it by hand, deliberately. Every line should earn its place.
