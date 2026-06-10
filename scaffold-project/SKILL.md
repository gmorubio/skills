---
name: scaffold-project
description: Scaffold a new software project by asking for the project name, a short description, and the technology stack, then generating the project with the official generator for that stack. Use when the user wants to create, start, or bootstrap a new project, or mentions "scaffold-project".
---

# Scaffold Project

Create a new, buildable software project from the official generator of the chosen technology stack.

**Scaffold only — no functionality.** The generated project must not contain any app functionality. Its only screen is a generic entry view that displays the project name and the project description, nothing else. Remove any demo/sample features the generator ships.

## Step 1: Gather inputs

Three inputs are required:

1. **Project name**
2. **Short description** (one or two sentences)
3. **Technology stack**

First, try to extract any of these from the invocation arguments. Then ask for ALL missing inputs conversationally in a **single message** — do not use the AskUserQuestion tool. When asking for the technology, list the supported stacks:

- Swift / iOS-macOS
- Android
- Flutter
- React Native (Expo)
- Angular

Make clear that any other technology is also accepted as free text.

**Bundle/package identifier:** if the chosen stack is iOS, Android, Flutter, or React Native, also ask for the bundle/package id (reverse-domain form, e.g. `com.example.myapp`). Ask it together with the other missing inputs when the stack is already known from the arguments; otherwise ask it as a follow-up after the stack is chosen. Do not ask for it for Angular or non-mobile stacks.

Always interact with the user in the language they are using.

## Step 2: Read the stack instructions

Derive the directory name from the project name in **kebab-case** (e.g. "My Recipe App" → `my-recipe-app`).

Read the matching file from this skill's `instructions/` directory:

| Stack | Instructions file |
|---|---|
| Swift / iOS-macOS | `instructions/ios-instructions.md` |
| Android | `instructions/android-instructions.md` |
| Flutter | `instructions/flutter-instructions.md` |
| React Native | `instructions/react-native-instructions.md` |
| Angular | `instructions/angular-instructions.md` |
| Any other stack | `instructions/other-instructions.md` |

Follow that file to generate the project.

## Step 3: Create the project

- Create the project in the **current working directory**, as `./<kebab-case-name>/`.
- If the target directory already exists and is not empty, stop and ask the user how to proceed — never overwrite.
- **Missing tools:** before running a generator, check that its CLI is installed (see the per-stack file for the check and install commands). If missing, tell the user, propose the exact install command, and run it only if they accept. Never install global software without confirmation.

## Step 4: Post-scaffold (all stacks)

After the generator finishes, always do the following inside the project directory:

1. **Generic entry view** — replace whatever the generator put at the application entry point with a single generic view that shows only the **project name** (as a title) and the **description** (as body text). Delete any sample functionality the template ships (counters, demo screens, example navigation, sample data layers). The per-stack instructions file says how. Keep at most one trivial smoke test that the entry view renders; remove tests tied to deleted sample code.
2. **README.md** — write (overwriting any generated one) with: the project name as title, the user's description, the technology stack, and how to install dependencies, run, and build the project.
3. **Git** — `git init` (skip if the generator already created a repo), then stage everything and commit with message `Initial scaffold`.
4. **Verify the build** — run the build command from the stack instructions file. If it fails, fix the errors and rebuild until it succeeds. Do not report the project as created until the build passes.

## Step 5: Report

Summarize: project path, stack and generator used, build status, and the command to run the app.
