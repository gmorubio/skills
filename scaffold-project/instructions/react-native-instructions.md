# React Native (Expo) scaffold

Uses **Expo**, the officially recommended way to start React Native apps.

## Required tools

| Tool | Check | Install |
|---|---|---|
| Node.js 18+ | `node --version` | `brew install node` |

`create-expo-app` runs via `npx`, so no global install is needed.

## Generation

```bash
npx create-expo-app@latest <kebab-case-name> --no-install
cd <kebab-case-name>
npm install
```

(`--no-install` then explicit `npm install` keeps the install step visible and retryable.)

Then set the identity in `app.json` under `expo`:

- `name`: the user's project name (display form)
- `slug`: the kebab-case name
- `description`: the user's description
- `ios.bundleIdentifier` and `android.package`: the `<package-id>` the user provided

## Generic entry view

The default template ships example tab navigation and demo components — remove them. Run the template's reset script if present (`npm run reset-project`, answering "no" to keeping the example as `app-example/`, or delete `app-example/` afterwards), then make the single remaining screen (`app/index.tsx`) render only the project name as a title and the description as body text. No tabs, no links, no example components, no state.

## Build verification

```bash
npx tsc --noEmit && npx expo-doctor
```

A full native build is not appropriate at scaffold time (Expo builds run via EAS or `expo prebuild`); type-check plus `expo-doctor` validates the scaffold. If `expo-doctor` reports fixable issues, fix them.

## Run command (for the README and final report)

```bash
npx expo start
```

(then press `i` for the iOS simulator or `a` for Android)
