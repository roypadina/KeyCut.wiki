# Name popup and gestures

## Show its name when I press it

<img src="https://github.com/roypadina/KeyCut/raw/main/docs/screenshots/name-hud.png" alt="The name popup" width="345">

Tick **Show its name when I press it** on any kept shortcut, in New Shortcut…, Edit… or Remember…, or right-click it and choose **Show Name When Used**. A small popup with its description and keys appears low on the screen, with the pointer, for about a second each time you press it.

- It never takes a click or the keyboard.
- It shows over full-screen apps.
- VoiceOver reads it.
- A new press replaces it.

If a Global shortcut has an owner app ([Belongs to](Clashes)), the popup reads "App: Description".

## Kept ⌥ shortcuts

KeyCut drops key presses without ⌘ or ⌃ before it reads the key. For shortcuts you kept that use ⌥ or ⌥⇧, it compares the press with your kept ones and counts it only if it matches. A ⌥ press is never offered in [Review](Review).

## Modifier-only gestures

Some shortcuts have no key:

- **Hold**: exactly these modifiers down with no key, for at least 0.4 seconds, like ⇧⌘ held for push to talk. It fires on release.
- **Double tap**: with other modifiers held, one modifier goes down twice within 0.4 seconds, like ⌘ held and ⇧ tapped twice.

A key press or mouse click cancels what is in progress, so ⇧⌘-click is no push to talk. A double tap never also fires a hold.

To tell these from typing, KeyCut watches the modifier keys and whether a key or mouse button went down, never which one. See [Permissions and Privacy](Permissions-and-Privacy).

You can add one from the command line: `keycut shortcuts add --keys cmd+shift --name "Push to Talk" --global`. See [Command line for agents](Command-line-for-agents).
