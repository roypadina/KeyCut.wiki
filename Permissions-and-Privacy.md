# Permissions and Privacy

## Input Monitoring

KeyCut needs **Input Monitoring** (System Settings → Privacy & Security → Input Monitoring) to notice the shortcuts you press. The Welcome window asks for it. **Settings → General → Permissions** shows whether it is allowed and has a button that opens the right System Settings pane.

Without it the quick list and duplicate warnings still work. KeyCut just can't learn new shortcuts.

**Secure Input.** Password fields turn on Secure Input, which hides key presses from every app. Shortcuts pressed there are not seen.

## Accessibility (optional)

Only needed to read the menu shortcuts of apps you have open. Turn it on in **Settings → Sources → App menus**. KeyCut reads each command's name, keys and menu, nothing else. It never clicks, opens menus, types or changes anything in other apps, and it skips document and window names.

## Sandboxed apps (optional)

**Settings → Sources → Also read sandboxed apps' hotkeys** is off by default. When on, KeyCut also reads each installed sandboxed app's own preference file. macOS asks once. Nothing else in a container, never Group Containers. KeyCut also reads MaccyPlus's container when you open Settings → Sources.

## What KeyCut sees

- **Only ⌘ and ⌃ combos.** Every key press without ⌘ or ⌃ is dropped as the very first step, before KeyCut reads which key it was. Nothing you type is stored, logged or shown.
- **Two exceptions, only for shortcuts you kept.** A ⌥ or ⌥⇧ press is compared with your kept ⌥ shortcuts and counted only if it is one of them. Modifier-only shortcuts (hold, double tap) are told apart from typing by watching the modifier keys and whether a key or mouse button went down, never which. See [Name popup and gestures](Name-popup-and-gestures).

## What KeyCut reads and never writes

To name shortcuts and warn about duplicates, KeyCut reads:

- the system's keyboard-shortcut defaults table and `~/Library/Preferences/com.apple.symbolichotkeys.plist`
- the App Shortcuts in `.GlobalPreferences.plist`, and the apps' own preference files that System Settings lists
- `pbs.plist` (Services)
- the preference files under `~/Library/Preferences` that hold KeyboardShortcuts-library hotkeys (at most once an hour)
- Raycast's and Rectangle's preferences, NtfyBar's `config.json`, MaccyPlus's preferences
- skhd, Karabiner, VS Code and Ghostty config files

It never writes to any of them.

## Files KeyCut keeps

In `~/Library/Application Support/KeyCut/`: `kept.json`, `ignored.json`, `pending.json`, `state.json`, `known.json`, `presets.json`, `usage.json`, `order.json`, and `menus.json` if you allow app menus. Settings live in the defaults domain `com.padina.keycut`.

`usage.json` holds only a row id, a count and the last use, for each built-in or menu row the quick list shows that you pressed. `menus.json` holds app menu shortcuts with each app's version. A file that can't be read is kept as `<name>.bad-<date>.json`, never overwritten.

## What leaves your Mac

Nothing, except the Sparkle update check. KeyCut asks once, on its second launch, whether to check for updates automatically. With your yes it downloads the release feed from GitHub once a day, which sends nothing about you.
