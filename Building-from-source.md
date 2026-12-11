# Building from source

A Swift Package (Swift 6, runs on macOS 14+). Building needs Xcode 26.5 (Swift 6.3.2) or later, or the matching command line tools; CI uses Xcode 26.5 on the `macos-26` runner.

```bash
git clone https://github.com/roypadina/KeyCut.git
cd KeyCut
swift test                       # core logic tests (Swift Testing)
Scripts/package_app.sh           # writes dist/KeyCut.app
```

Then quit any KeyCut that is running, copy `dist/KeyCut.app` into `/Applications` (replacing the old copy) and open it
from there. On recent macOS a menu-bar app shows its icon only when it runs from `/Applications`: started from `dist/`,
it runs but you can't see it.

## Layout

| Path | What |
|---|---|
| `Sources/KeyCutCore` | Pure, tested logic: key identity, registry, conflict engine, source parsers, JSON storage, support-card rules |
| `Sources/KeyCutApp` | The AppKit and SwiftUI menu bar app. `KeyWatcher.swift` is the only file that knows the event tap |
| `Tests/KeyCutCoreTests` | Tests for the core |
| `Tests/KeyCutScreenshotTests` | Offscreen renders of the UI |
| `Assets/icons` | SVG sources plus generated icons. `Scripts/make_icons.sh` regenerates them (needs `brew install librsvg`) |
| `Scripts/package_app.sh` | Builds the `.app` bundle |

## Signing

`Scripts/package_app.sh` signs with `CODE_SIGN_IDENTITY` if set, else the first code-signing identity in your keychain, else ad-hoc.

Ad-hoc signing changes the code hash on every build, so macOS forgets the Input Monitoring grant after each rebuild. A self-signed code-signing certificate (Keychain Access → Certificate Assistant → Create a Certificate, type *Code Signing*) keeps the grant.

## Release zip

```bash
RELEASE=1 Scripts/package_app.sh
```

Also writes `dist/KeyCut.zip`.

## Screenshots

```bash
RENDER_SCREENSHOTS=$PWD/docs/screenshots swift test --filter ScreenshotRenderTests
```

## Contributing

See [CONTRIBUTING.md](https://github.com/roypadina/KeyCut/blob/main/CONTRIBUTING.md) and [Feature requests and contributing](Feature-requests-and-contributing).
