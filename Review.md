# Review

<img src="https://github.com/roypadina/KeyCut/raw/main/docs/screenshots/panel-review-expanded.png" alt="Review opened with three waiting shortcuts and their buttons" width="572">

## How new shortcuts arrive

Press a ⌘ or ⌃ shortcut KeyCut doesn't know. It waits in the **Review** section of the quick list, folded into one row, and a dot shows on the menu bar icon. Each one says where it came from, like "in Slack" or "NtfyBar's shortcut". Open the row to see the three newest, or click **Open in Window**.

The status menu also shows **Review N Shortcuts…** while any wait.

## What the buttons do

- **Remember…** opens a small inline form. Describe it, pick where it works (Global or an app) and press Return.

<img src="https://github.com/roypadina/KeyCut/raw/main/docs/screenshots/panel-remember-inline.png" alt="The inline Remember form" width="572">

- **Dismiss** skips it until you press it again.
- **Ignore Forever** never asks about those keys again in that app.
- **Undo** takes back Remember, Edit, Delete, Ignore and removing an ignored combo. In the quick list an Undo strip appears. In the windows use **Edit → Undo** or ⌘Z.

In the Shortcuts window you can also select several waiting shortcuts and triage them in bulk.

## The Ignored page

The **Ignored** page is at the bottom of the Shortcuts window sidebar, with your count. It also opens from the status menu (**Ignored Shortcuts…**) and from the quick list's ⋯ menu (**Show Ignored…**).

Select a combo and press Delete, or right-click and choose **Stop Ignoring**, to be offered it again. ⌘Z undoes.

**Settings → Ignored** has **Reset Built-in**, which stops offering every built-in shortcut you turned on. See [Library](Library).

## What is never asked

- **Built-in catalogue.** Shortcuts every Mac has (copy, paste, tabs, screenshots, Finder, Safari and more) are known and never offered. A shortcut you set up on the same keys still arrives, except on the most common keys (⌘C, ⌘Space, ⌃A and similar). Right-click a built-in row and choose **Offer When Pressed** to be asked about it anyway.
- **Your own hotkey.** The keys that open KeyCut's quick list or window are never offered.
- **Combos without ⌘ or ⌃.** They are dropped before KeyCut reads the key. A ⌥ shortcut is only counted if it is one you kept. See [Permissions and Privacy](Permissions-and-Privacy).
- **An app's own menu commands** once Scan This Mac has read them.

Next: [Library](Library).
