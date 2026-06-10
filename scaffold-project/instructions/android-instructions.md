# Android scaffold

Google ships no CLI to scaffold Android projects outside Android Studio, so this stack clones **Google's official architecture template** and renames it.

## Required tools

| Tool | Check | Install |
|---|---|---|
| git | `git --version` | Preinstalled with Xcode CLI tools on macOS |
| JDK 17+ | `java -version` | `brew install --cask temurin` |

The template bundles the Gradle wrapper, so no separate Gradle install is needed. Android SDK location must be configured (`ANDROID_HOME` or `local.properties`); if missing, tell the user to install Android Studio or the command-line SDK tools and offer `brew install --cask android-studio`.

## Generation

1. Clone the official template's `base` branch (Compose + Hilt, single module):

   ```bash
   git clone --depth 1 --branch base https://github.com/android/architecture-templates.git <kebab-case-name>
   rm -rf <kebab-case-name>/.git
   ```

2. The template ships a rename script — prefer it if present:

   ```bash
   ./customizer.sh <package-id> <DataItemName> <AppName>
   ```

   Check the script's usage header first; arguments may differ between template versions.

3. If the script is absent or fails, rename manually:
   - Replace the template package (`com.example.android.template` or similar — grep for it) with the user's `<package-id>` everywhere: package declarations, imports, `namespace` and `applicationId` in `app/build.gradle.kts`, and the source directory tree under `app/src/*/java/`.
   - Set the app name in `app/src/main/res/values/strings.xml` and `rootProject.name` in `settings.gradle.kts`.

4. Remove template-repo leftovers that don't belong in a fresh project (e.g. `.github/`, template docs), keeping the license header policy if files require it.

## Generic entry view

The template ships a sample feature (a "data item" list with screen, ViewModel, repository, database, and their tests). Strip it:

- Replace the main screen's composable with a plain screen showing only the project name as a title and the description as body text — no buttons, no input, no state, no ViewModel logic.
- Delete the sample data layer (repository, database/DAO, models) and the navigation/DI wiring that referenced it, keeping Hilt set up but empty.
- Delete tests tied to the removed sample code; keep at most one trivial smoke test that the entry screen renders.

## Build verification

```bash
./gradlew assembleDebug
```

First run downloads Gradle and dependencies — allow a generous timeout.

## Run command (for the README and final report)

Open the project in Android Studio and press Run, or `./gradlew installDebug` with a device/emulator attached.
