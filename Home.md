# panes-in-sync.wezterm

**Type once, run in every pane, and move panes around freely.** panes-in-sync is a
[WezTerm](https://wezterm.org) plugin that adds synchronized input (like tmux
`synchronize-panes`, MobaXterm MultiExec or iTerm2 Broadcast Input) and a set of pane
management tools: send and bring panes between tabs and windows, gather tabs, automatic
layouts, disband, a zoom indicator, and a file compare between two panes.

<picture><source media="(prefers-color-scheme: dark)" srcset="images/sync-on-dark.png"><img src="images/sync-on-light.png" alt="Three synced panes: red window border and split lines, ⟳ mark on the tab, SYNC badge in the status bar"></picture>

*Shown with `sync_border = true` and `sync_tab_icon = true`; both are off by default.*

## Features at a glance

| Feature | What it does | Page |
|---|---|---|
| Synced input | Every key goes to all panes of the tab, each tab with its own color | [Synced input](Synced-Input) |
| Exclude a pane | Leave one pane out of the sync while it stays visible | [Synced input](Synced-Input#exclude-a-pane) |
| Pane mover | Send this pane away, or bring any pane here, from one filterable list | [Pane mover](Pane-Mover) |
| Gather tabs | Pull the tabs on the right into this tab, arranged automatically | [Pane mover](Pane-Mover#gather-the-tabs-on-the-right) |
| Layouts | Two columns, side by side, stacked, grid, main left, main top | [Layouts](Layouts) |
| Disband | Every other pane goes to its own tab | [Layouts](Layouts#disband) |
| Pane count and zoom | Shows how many panes a tab has, and when a zoomed pane is hiding the others | [Zoom indicator](Zoom-Indicator) |
| Compare files | Diff a file between two servers that can't reach each other | [Compare files](Compare-Files) |
| Notices and dimming | Short status-bar messages, dimmed inactive panes | [Notices and dimming](Notices-and-Dimming) |

## Start here

1. [Installation](Installation): add the plugin and the two small hooks.
2. [Use cases](Use-Cases): how people actually use it, step by step.
3. [Configuration](Configuration): keys and options.
4. [Keyboard layouts](Keyboard-Layouts): national characters (ç ğ ı ö ş ü …) in sync.

## Default keys

| macOS | Windows / Linux | Action |
|---|---|---|
| `Cmd+Shift+E` | `Ctrl+Shift+E` | Sync input on/off for this tab |
| `Cmd+Shift+X` | `Ctrl+Shift+O` | While syncing: exclude / include this pane |
| `Cmd+Shift+J` | `Ctrl+Shift+J` | Pane mover: send / bring / gather / layouts |
| `Cmd+Shift+P` | `Ctrl+Shift+P` | Command palette (a sync-safe list while syncing) |

## Status

- **macOS:** used and tested daily.
- **Linux and Windows:** supported, but not yet tested on real machines. See [Platforms](Platforms).

Something not working? See [Troubleshooting](Troubleshooting).
