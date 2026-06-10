# Swift / iOS-macOS scaffold

Apple ships no CLI to create `.xcodeproj` files, so this stack uses **XcodeGen**: write the source structure and a `project.yml`, then generate the Xcode project from it.

## Required tools

| Tool | Check | Install |
|---|---|---|
| Xcode + CLI tools | `xcodebuild -version` | Instruct the user to install Xcode from the App Store (do not attempt to install it yourself) |
| XcodeGen | `xcodegen --version` | `brew install xcodegen` |

## Structure to create

For an iOS SwiftUI app named `<AppName>` (PascalCase of the project name) with bundle id `<bundle-id>`:

```
<kebab-case-name>/
├── project.yml
├── <AppName>/
│   ├── <AppName>App.swift        # @main App entry point
│   ├── ContentView.swift         # Generic entry view (see below)
│   └── Assets.xcassets/          # AppIcon + AccentColor stubs
└── <AppName>Tests/
    └── <AppName>Tests.swift      # One trivial Swift Testing smoke test
```

`project.yml` essentials:

```yaml
name: <AppName>
options:
  bundleIdPrefix: <bundle-id-prefix>   # bundle id minus the last segment
  deploymentTarget:
    iOS: "17.0"
targets:
  <AppName>:
    type: application
    platform: iOS
    sources: [<AppName>]
    settings:
      PRODUCT_BUNDLE_IDENTIFIER: <bundle-id>
      GENERATE_INFOPLIST_FILE: YES
      INFOPLIST_KEY_UILaunchScreen_Generation: YES
  <AppName>Tests:
    type: bundle.unit-test
    platform: iOS
    sources: [<AppName>Tests]
    dependencies:
      - target: <AppName>
```

If the user asked for a macOS app instead, use `platform: macOS` and a macOS deployment target.

Then run `xcodegen generate` in the project root to produce `<AppName>.xcodeproj`.

## Generic entry view

`ContentView.swift` must contain no functionality — only the project name as a title and the description below it, e.g. a `VStack` with a `Text(<project name>).font(.largeTitle)` and a `Text(<description>)`. No buttons, no state, no navigation.

## Notes

- Use modern Swift and SwiftUI idioms (Swift 5.10+, `@main` App, SwiftUI lifecycle, Swift Testing for tests).
- Add `*.xcodeproj` derived data and `.DS_Store` entries to `.gitignore`; the `.xcodeproj` itself is regenerable from `project.yml` but commit it anyway for convenience.

## Build verification

```bash
xcodebuild -project <AppName>.xcodeproj -scheme <AppName> \
  -destination 'generic/platform=iOS Simulator' build
```

If no simulator destination resolves, list available destinations with `xcodebuild -showdestinations` and pick one.

## Run command (for the README and final report)

Open `<AppName>.xcodeproj` in Xcode and press Run, or use `xcodebuild` with a concrete simulator destination.
