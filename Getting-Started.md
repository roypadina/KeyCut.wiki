# Getting started

## Install

```bash
brew install --cask roypadina/tap/keycut
```

Requires macOS 14 or later.

## First launch (not notarized)

KeyCut is self-signed. It has no paid Apple Developer ID, so macOS may block the first launch. Do one of these:

- Open **System Settings → Privacy & Security**, scroll down and click **Open Anyway**.
- Or clear the quarantine flag once:

```bash
xattr -dr com.apple.quarantine /Applications/KeyCut.app
```

Open **KeyCut** from `/Applications` or from Raycast. A menu bar icon appears.

## The Welcome window

<img src="https://github.com/roypadina/KeyCut/raw/main/docs/screenshots/welcome.png" alt="The Welcome window with its four steps" width="460">

On a new install, Welcome opens first. It has four steps:

1. **Let KeyCut notice shortcuts.** Click **Allow Input Monitoring…**. See [Permissions and Privacy](Permissions-and-Privacy).
2. **Pick keys that open your list.** Record the quick-list hotkey. There is no default. You can also record an optional hotkey for the Shortcuts window.
3. **Find what's already on this Mac.** **Scan This Mac…** lists the shortcuts your apps and macOS already use. See [Clashes](Clashes).
4. **Open at Login** starts KeyCut when you log in.

Below the steps:

- **I'm new to the Mac. Show the basic shortcuts too.** Switches to the New to Mac preset. See [Library](Library).

Icon hidden? Open KeyCut again from Applications or Raycast.

## The KeyCut Guide: six steps

The Guide opens once by itself, after Welcome on a new install. Every page has a picture and a **Skip** button.

1. **KeyCut lives in the menu bar.** A dot on its icon means shortcuts wait in Review. Click the icon, or press your quick-list keys, to see your list from any app, most used first. ⋯ › Sort Quick List picks Recently Used, or your own order by drag.
2. **Shortcuts wait in Review.** Press a ⌘ or ⌃ shortcut KeyCut doesn't know and it waits in Review, folded into one row. **Remember…** keeps it with a few words, **Dismiss** asks again next time, **Ignore Forever** never asks, and **Undo** takes any of them back.
3. **Your list, by app.** The Shortcuts window lists what you keep by app, with Global, Not Used Lately, Library and Ignored in the sidebar. Open it from the quick list or with your window keys.
4. **Find any shortcut.** Search by name, app or keys, like `hyper+c`. The ⌘ button opens the key filter: pick modifiers and a key to see everything on them. Find a Free Shortcut shows keys nothing uses yet.
5. **See what's already on this Mac.** Scan This Mac lists the shortcuts your apps and macOS already use, and where two of them clash. Allow Accessibility if you want app menus too. KeyCut reads only names and keys.
6. **Make it yours.** Presets switch what shows: New to Mac adds the basics with their PC keys, Only Mine shows just your own. The eye shows or hides a built-in shortcut, and "Show its name when I press it" pops up a reminder.

## Open the Guide and What's New again

- **KeyCut Guide**: the **?** button in the quick list and the Shortcuts window, **Help › KeyCut Guide**, the menu bar menu, or **Settings › General**.
- **What's New in KeyCut**: **Help › What's New in KeyCut**, or the menu bar menu. After an update that brings new features, a short What's New shows just those, once. It is always on. If your Mac started KeyCut at login, a **New** badge waits in the menu instead.

Next: [Features](Features).
