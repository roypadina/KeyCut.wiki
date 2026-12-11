# Clashes

## Duplicate warnings

A ⚠ shows on a kept shortcut when it clashes with:

- another kept shortcut,
- macOS system shortcuts,
- [NtfyBar](https://github.com/roypadina/NtfyBar) topic hotkeys,
- [MaccyPlus](https://github.com/roypadina/maccyplus) hotkeys and rule shortcuts.

Hover the icon to see who else uses the keys, and for what.

## Clash or may be shadowed

- Two global shortcuts on the same keys are a **clash**.
- A global shortcut over an app's own shortcut only **may shadow** it. It gets a softer mark.
- A kept entry that documents one other app's own shortcut shows that app's name instead of a warning.

## Settings → Sources

Each source can be turned off in **Settings → Sources**. KeyCut reads them, read-only, for duplicate warnings, to name new shortcuts and to list what you set up under On This Mac. See [Permissions and Privacy](Permissions-and-Privacy).

<img src="https://github.com/roypadina/KeyCut/raw/main/docs/screenshots/settings-sources.png" alt="Settings, Sources pane" width="560">

## Scan This Mac and On This Mac

**Scan This Mac…** is in the status menu, the File menu, Welcome and **Settings → Sources → Scan Again**. It lists what is already set up: App Shortcuts and Services you gave a shortcut, macOS shortcuts you changed, Siri, global hotkeys other apps store in their preference files (Raycast, Rectangle and more), skhd, Karabiner, VS Code and Ghostty bindings. With Accessibility allowed it also reads the menu shortcuts of open apps.

The **On This Mac** page shows them by app, with clashes first. Filters: All, Global, Apps You Use, Not in My List. Tick a row to put it in your list, or use **Add All** per app. Every tick is undoable. When you press one, it arrives in Review with its name filled in.

<img src="https://github.com/roypadina/KeyCut/raw/main/docs/screenshots/window-found.png" alt="On This Mac, grouped by app" width="820">

## Find a Free Shortcut

Pick modifiers (Hyper, ⌃⌥⌘, ⌥⌘, ⌃⌘, ⇧⌘ or Custom) and where it should work. Free keys are plain. Taken keys carry their owner's icon, and may-be-shadowed and standard keys are marked. Type what it's for ("clipboard") and its free letters come first. **Use Hyper+L…** keeps one before you assign it in the target app.

## The key filter

The ⌘ button next to a search field opens a key filter. Click the ⌃ ⌥ ⇧ ⌘ chips (or Hyper) and, if you like, type one key or pick a special one (Space, arrows, F1–F20…). You get everything on exactly those modifiers and that key: your entries with any clash, built-in commands (hidden ones labelled), what you set up, and presses waiting in Review, with a count. Nothing is pressed as a shortcut, so nothing fires in other apps. It works with the text search. Typing `=⇧⌘K` in search also means exactly those keys.

<img src="https://github.com/roypadina/KeyCut/raw/main/docs/screenshots/panel-key-filter.png" alt="The key filter with ⇧ and ⌘ picked" width="572">

## Belongs to (owner app)

A Global shortcut that another app provides (an app's ⌥M, for example) can name that app under **Belongs to** in the editor. It then lists under the app's icon and name, the app filter offers the app, and its name popup reads "App: Description". Search matches app names too.

Next: [Sorting the quick list](Sorting-the-quick-list).
