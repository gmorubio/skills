# Flutter scaffold

Uses the official `flutter create` generator.

## Required tools

| Tool | Check | Install |
|---|---|---|
| Flutter SDK | `flutter --version` | `brew install --cask flutter` |

After installing, `flutter doctor` reports missing platform toolchains — surface relevant issues to the user but don't block on platforms they don't need.

## Generation

```bash
flutter create --org <package-id-prefix> \
  --project-name <snake_case_name> \
  --description "<description>" \
  <kebab-case-name>
```

- `--org` takes the package id **without** the app segment (e.g. for `com.example.myapp`, pass `com.example`); `flutter create` appends the project name to form the bundle/application id.
- `--project-name` must be a valid Dart package name: lowercase snake_case (e.g. `my_recipe_app`).
- The directory name stays kebab-case per the skill's convention.

## Generic entry view

`flutter create` ships the counter demo — remove it. Rewrite `lib/main.dart` as a stateless app whose home screen shows only the project name as a title and the description as body text: no counter, no FAB, no state. Replace `test/widget_test.dart` with a single smoke test that pumps the app and finds the project name text.

## Build verification

```bash
flutter analyze && flutter test
```

Prefer this over a full platform build — it is fast and catches scaffold problems. If the user explicitly wants a platform binary verified, additionally run `flutter build ios --simulator` or `flutter build apk --debug`.

## Run command (for the README and final report)

```bash
flutter run
```
