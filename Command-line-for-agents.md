# Command line for agents

`keycut` manages everything in KeyCut from a terminal, a script or an AI agent such as a Claude Code session: shortcuts, Review, the Library, presets, ignored shortcuts, clashes, Scan This Mac and every setting.

## Set it up

It ships inside the app. Link it onto your PATH:

```bash
ln -s /Applications/KeyCut.app/Contents/Helpers/keycut ~/.local/bin/keycut
```

KeyCut must be running. `keycut` never starts it. It talks to the app over a local socket, `~/Library/Application Support/KeyCut/agent.sock`, that only your user can open. It never uses the network.

The app applies every change, so its windows update, ⌘Z in KeyCut undoes it, and nothing edits the JSON files behind its back.

`keycut help` and `keycut <command> --help` print every command.

## Output and exit codes

Text by default. Add `--json` to any command for JSON, errors too.

| Code | Meaning |
|---|---|
| 0 | ok |
| 1 | failed (for example, those keys are already in your list there) |
| 2 | usage error (unknown command or option, bad keys, missing `--name`) |
| 3 | KeyCut is not running |
| 4 | not found, or ambiguous (give the id or `--in`) |

## Keys

Modifiers first, joined by `+`: `cmd`, `ctrl`, `opt` (or `alt`), `shift`, `hyper`. Symbols work too: `opt+m` and `⌥M` are the same. `cmd+shift` means ⇧⌘ held with no key. See [Name popup and gestures](Name-popup-and-gestures).

## A short tour

```bash
# your shortcuts
keycut shortcuts list --json
keycut shortcuts list --search notetaker
keycut shortcuts add --keys opt+m --name "Start Notetaker" --global --owner "Wispr Flow" --show-name on
keycut shortcuts rename opt+m --name "Start Notetaker"
keycut shortcuts remove cmd+shift+s --in Safari

# Review
keycut review list
keycut review remember hyper+u --name "Open Ghostex" --global
keycut review dismiss hyper+u
keycut review ignore-forever ctrl+cmd+n

# Library and presets
keycut library list
keycut library show --category general
keycut library offer cmd+shift+t on
keycut presets switch "Only Mine"

# clashes and scan
keycut clashes list
keycut scan run --json

# order and settings
keycut order move opt+m --before cmd+shift
keycut settings set sort manual-by-app
keycut settings set source.raycast off
```

## The full list

Every command, option and setting key, with examples: [docs/agents.md](https://github.com/roypadina/KeyCut/blob/main/docs/agents.md).
