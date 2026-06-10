# Other stacks (free-text technology)

For any technology not covered by a dedicated instructions file, find and use the **official generator** for that stack — do not hand-write the scaffold if an official tool exists.

## Procedure

1. **Identify the official generator.** Use your knowledge first (e.g. `cargo new` for Rust, `uv init` for Python, `dotnet new` for .NET, `npm create vite@latest` for Vite, `mix new` for Elixir, `go mod init` + standard layout for Go). If unsure or the ecosystem moves fast, search the web for the stack's current officially recommended scaffolding command.
2. **Check the tool is installed** (`<tool> --version`). If missing, propose the install command (prefer Homebrew on macOS) and run it only if the user accepts.
3. **Generate** into `./<kebab-case-name>/` in the current working directory, adapting the name to the ecosystem's naming convention where required (snake_case for Python/Rust crates, etc. — directory stays kebab-case unless the tool forbids it).
4. **Apply the description** wherever the ecosystem has a canonical field (`pyproject.toml` description, `Cargo.toml` description, `package.json` description, ...).
5. **Strip to a generic entry point.** Remove any demo functionality the generator ships. If the stack has a UI, the only screen shows the project name as a title and the description as body text; for a CLI or server, the entry point just prints (or serves at the root route) the name and description. Add no other functionality.
6. **Determine the build/verify command** for the stack (build, compile, or test command) and use it for the post-scaffold verification step.
7. If the stack targets mobile and needs a bundle/package id, ask the user for one as with the built-in mobile stacks.

If no official generator exists for the stack, tell the user so and propose creating the conventional minimal structure by hand; proceed on confirmation.
