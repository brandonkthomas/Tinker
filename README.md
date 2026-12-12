<div align="center">
  <a href="https://github.com/brandonkthomas/Tinker">
    <img src="Public/AppIcon/AppIcon-256.png" alt="Tinker icon" width="128" height="128">
  </a>

  <h3 align="center">Tinker</h3>

  <p align="center">
    macOS app for hidden system settings
    <br />
    <a href="https://github.com/brandonkthomas/Tinker/releases/download/v1.0/Tinker-1.0.zip">Download v1.0</a>
    <br />
    <br />
    <a href="https://swift.org"><img alt="Swift" src="https://img.shields.io/badge/Swift-F05138?logo=swift&logoColor=white"></a>
    <a href="https://developer.apple.com/swiftui/"><img alt="SwiftUI" src="https://img.shields.io/badge/SwiftUI-F05138?logo=swift&logoColor=white"></a>
    <a href="https://www.apple.com/macos/"><img alt="macOS" src="https://img.shields.io/badge/macOS-000000?logo=apple&logoColor=white"></a>
  </p>
</div>

## About the Project

Tinker consolidates and exposes a collection of hidden macOS system settings.

Requires macOS 27.

Original foundation: [macos-deploy-helper.zsh](https://github.com/brandonkthomas/deployment-scripts)

Credits: [OnyX](https://titanium-software.fr/en/onyx.html)

### Feature Highlights

- **~120 settings**: Dock, Finder, menu bar, windows, security, login window, keyboard, screenshots, Safari, Terminal, TextEdit and more.
- **Three profiles**: Recommended, Personal and Advanced profiles are available.
- **Defaults**: any preference can be returned to the system default.
- **Search**: by name, group, or preference key.
- **System checks**: Gatekeeper, firewall, FileVault, System Integrity Protection, Remote Login, Homebrew and the Xcode Command Line Tools.

## Screenshots

<div align="center">
    <img src="Public/Screenshots/Screenshot1.png" alt="Tinker Finder tab" width="500">
    <br/>
    <img src="Public/Screenshots/Screenshot2.png" alt="Tinker Dock tab" width="500">
</div>

## Notes

- Tinker is not sandboxed because this would prevent changing other apps' preferences. It therefore will not / cannot be distributed through the Mac App Store.
- Hidden preferences are undocumented and can change at any time between macOS releases. Keys were checked on macOS 27.0.

## Releases

Release builds are signed with a Developer ID certificate and notarized by Apple.

## Permissions

Tinker works without any setup, but two kinds of setting need a permission. Both are granted once in System Settings and are listed under Settings in the app.

| Permission | Needed for | Granted in |
|---|---|---|
| Full Disk Access | Reading and changing Safari and TextEdit settings, which those apps keep in a protected folder | Privacy & Security > Full Disk Access |
| Administrator access | Settings stored for the whole Mac: login window, software updates, firewall, Gatekeeper, Remote Login, computer names | General > Login Items & Extensions |

Administrator access uses a small helper (`TinkerHelper`) that macOS runs as root only while a change is being made. It accepts requests only from Tinker, and it can only write the preference keys and run the commands compiled into it (`TinkerShared/HelperInterface.swift`). It never runs a shell or takes a command from the app.

## Build

Requires macOS 27 and Xcode 27.

```bash
git clone https://github.com/brandonkthomas/Tinker.git
```

Open `Tinker.xcodeproj`, choose your own team under Signing & Capabilities for the `Tinker` and `TinkerHelper` targets, and run the `Tinker` scheme.

To build under your own team, also change the team identifier in `TinkerShared/HelperInterface.swift`. The helper only accepts requests from an app signed by the team named there.

## Internal Structure

Every setting is documented in [`Tinker/Resources/Catalog.json`](Tinker/Resources/Catalog.json).

| Folder | Contents |
|---|---|
| `Tinker/Model` | Catalog types, preference reading and writing, profiles, system settings |
| `Tinker/Views` | The window: sidebar, dashboard, setting rows and controls |
| `TinkerShared` | Code compiled into both the app and the helper |
| `TinkerHelper` | The root helper |
| `LaunchDaemons` | The helper's launch daemon definition |
| `TinkerTests` | Unit tests |
