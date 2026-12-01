# Layouts

Rearrange the panes of the current tab. Open the list with `Cmd+Shift+J` (the ⊞ LAYOUT rows)
or from the command palette (**Pane: change layout of this tab…**).

<picture><source media="(prefers-color-scheme: dark)" srcset="images/layout-picker-dark.png"><img src="images/layout-picker-light.png" alt="The layout list"></picture>

The focused pane always comes first (top left), and panes get even sizes.

| Layout | Result | Like tmux |
|---|---|---|
| **Two columns** | 3 → 1+2, 4 → 2×2, 5 → 2+3: the left column gets the smaller half | — |
| **Side by side** | Equal-width columns | `even-horizontal` |
| **Stacked** | Equal-height rows | `even-vertical` |
| **Grid** | Rows, as square as possible (4 → 2 rows of 2, 6 → 2 rows of 3, 9 → 3 rows of 3) | `tiled` |
| **Main on the left** | Focused pane left, the others stacked on the right | `main-vertical` |
| **Main on top** | Focused pane on top, the others side by side below | `main-horizontal` |
| **Disband** | Every other pane to its own tab | `break-pane` |

<table>
<tr>
<td><picture><source media="(prefers-color-scheme: dark)" srcset="images/layout-two-columns-dark.png"><img src="images/layout-two-columns-light.png" alt="Two columns with 5 panes"></picture><br>Two columns, 5 panes</td>
<td><picture><source media="(prefers-color-scheme: dark)" srcset="images/layout-grid-dark.png"><img src="images/layout-grid-light.png" alt="Grid with 6 panes"></picture><br>Grid, 6 panes</td>
</tr>
<tr>
<td><picture><source media="(prefers-color-scheme: dark)" srcset="images/layout-main-left-dark.png"><img src="images/layout-main-left-light.png" alt="Main on the left with 4 panes"></picture><br>Main on the left, 4 panes</td>
<td><picture><source media="(prefers-color-scheme: dark)" srcset="images/layout-main-top-dark.png"><img src="images/layout-main-top-light.png" alt="Main on top with 4 panes"></picture><br>Main on top, 4 panes</td>
</tr>
</table>

## Disband

**Disband** sends every pane except the focused one to its own tab, placed right after the
current tab, in order. Use it to give each pane full width for a while. To put them back,
use [gather](Pane-Mover#gather-the-tabs-on-the-right) from the first tab.

## Notes

- A layout keeps the running programs; only the panes' positions and sizes change.
- With one pane, the list shows a notice instead ("This tab has only one pane").
- Layouts run in the background, so WezTerm stays responsive.
