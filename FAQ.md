# FAQ

## Why didn't KeyCut ask about ⌘C?

It already knows the shortcuts every Mac has and never asks about them. They are in the **Library**. Right-click one and choose **Offer When Pressed** if you want to be asked. See [Review](Review) and [Library](Library).

## Does it work with Hebrew or other keyboard layouts?

Yes. A shortcut is the physical key plus ⌃⌥⇧⌘, never the typed character, so every layout gives the same entry. Key equivalents read from other apps are mapped with the US layout.

## What is Hyper?

All four modifiers, ⌃⌥⇧⌘, shown as **Hyper**. Caps Lock set up as Hyper counts too. You can type `hyper+c` in search.

## Why isn't one of my shortcuts seen?

- **Secure Input.** Password fields hide key presses from every app.
- **Input Monitoring is off.** Check **Settings → General**.
- **Only ⌘ and ⌃ combos are seen.** Keys without them are dropped by design. Your kept ⌥ shortcuts are the one exception.
- **Another app owns it.** If a global hotkey is taken by another app, the press may never reach the app you are in. Check with `--probe` below.
- **Globe (fn) shortcuts** aren't listed.

## How do I check what KeyCut sees?

```bash
/Applications/KeyCut.app/Contents/MacOS/KeyCut --probe 20
```

It prints each ⌘ or ⌃ combo it sees for 20 seconds, with the frontmost app's bundle id, nothing else. Started from a terminal, macOS may check Input Monitoring for the terminal app, not for KeyCut.

## Does it send anything?

No. The only network use is the Sparkle update check, and only with your permission. See [Permissions and Privacy](Permissions-and-Privacy).

## How do I back up or move my list?

Quit KeyCut and copy `~/Library/Application Support/KeyCut/` to the other Mac, in the same place. `kept.json` is your list, `ignored.json` your ignores and `presets.json` your presets.

## Can I use it from a script?

Yes. See [Command line for agents](Command-line-for-agents).

## Why isn't it notarized?

Notarization needs a paid Apple Developer account. KeyCut is open source and self-signed. See [Getting started](Getting-Started).

## How do I uninstall it?

```bash
brew uninstall --zap --cask keycut
```

Or quit it, drag `/Applications/KeyCut.app` to the Trash, and remove `~/Library/Application Support/KeyCut`.

## The menu bar icon is missing.

Open KeyCut again from Applications or Raycast. That opens the Shortcuts window. If you use a menu bar manager, check it hasn't hidden the icon.
