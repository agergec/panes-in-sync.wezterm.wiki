# Pane mover

Press `Cmd+Shift+J` (`Ctrl+Shift+J` on Windows/Linux) for one list that moves panes in both
directions. Type to filter (`send`, `bring`, `layout`, a tab title or a folder name), Enter to
run, Esc to close.

<picture><source media="(prefers-color-scheme: dark)" srcset="images/pane-mover-dark.png"><img src="images/pane-mover-light.png" alt="The pane mover list"></picture>

## → SEND: move this pane away

The pane where you pressed the key moves:

- **to a new tab**, right after the current one;
- **to a new window**;
- **to another window**, as a new tab there.

## ← BRING: pull a pane here

Every pane of every other tab and window is listed with its location, title and folder.
Pick one, then pick the side:

```
→  Right of the current pane
↓  Below the current pane
←  Left of the current pane
↑  Above the current pane
```

The pane leaves its old tab (a tab left empty closes) and appears next to yours.

## Gather the tabs on the right

**← BRING all N tab(s) on the right (auto layout)** pulls every tab to the right of the
current one into this tab and arranges them with the [two-columns layout](Layouts):

| Panes | Arrangement |
|---|---|
| 2 | side by side |
| 3 | 1 left + 2 stacked right |
| 4 | 2 × 2 |
| 5 | 2 left + 3 right |

This is the quickest way to go from "one tab per server" to "all servers in one synced tab".
See the [use case](Use-Cases#run-the-same-commands-on-several-servers).

## ⊞ LAYOUT rows

The [layouts](Layouts) are in the same list, so `Cmd+Shift+J` → type `lay` → Enter is enough
to rearrange the tab.

## It never freezes WezTerm

Moves run `wezterm cli split-pane --move-pane-id` / `move-pane-to-new-tab` as one background
script against the GUI's own socket. A failed move shows a [notice](Notices-and-Dimming)
and writes details to the log; see [Troubleshooting](Troubleshooting).
