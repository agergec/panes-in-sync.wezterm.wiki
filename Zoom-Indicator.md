# Split tabs and zoom indicator

## Mark on split tabs

A tab with several panes looks like any other tab in the tab bar, so it's easy to miss.
panes-in-sync puts a grid icon in front of its title. While one of its panes is zoomed, the
grid turns into a focus icon. Tabs with a single pane get no mark.

<picture><source media="(prefers-color-scheme: dark)" srcset="images/tab-marks-dark.png"><img src="images/tab-marks-light.png" alt="Tab bar: a plain tab, a split tab with a grid, a zoomed tab with a focus icon, and the same two on synced tabs in their session colors"></picture>

From left: one pane (no mark), several panes, a zoomed tab, then a split and a zoomed tab
that are synced.

To see the number of panes instead (a boxed digit, 9+ for 10 or more), or no mark at all
except the focus icon:

```lua
pis.apply_to_config(config, { pane_count_mark = 'count' }) -- boxed number
pis.apply_to_config(config, { pane_count_mark = false })   -- focus icon only
```

## Zoom indicator

WezTerm can zoom a pane (`TogglePaneZoomState`) so it fills the tab and hides the other
panes. WezTerm itself shows nothing for it, so it's easy to forget there are hidden panes.
panes-in-sync shows it in two places:

<picture><source media="(prefers-color-scheme: dark)" srcset="images/zoom-dark.png"><img src="images/zoom-light.png" alt="A zoomed tab: the focus icon on the tab and the ZOOM 1/3 badge at the right"></picture>

| Where | What |
|---|---|
| Tab bar | A focus icon in front of the tab title (with `'count'`: before the number), visible from every tab |
| Status bar | The same icon and `ZOOM 1/3`: 1 of 3 panes is visible |

Both appear only for tabs with 2 or more panes, and disappear when you unzoom. On a synced
tab the focus icon has the session color, and the ZOOM badge comes before the SYNC badge.

While a pane is zoomed, sync sends keys only to that pane, because the others are hidden.

## Show it at once

The status bar redraws once per `status_update_interval` (1 second by default). To see the
badge the moment you zoom, bind your zoom key to the plugin's action:

```lua
{ key = 'Enter', mods = 'CMD|SHIFT', action = pis.actions.zoom_toggle },
```

It zooms or unzooms exactly like `TogglePaneZoomState`, then redraws the status bar. The
sync-safe command list uses it too.

## In your tab title

`pis.tab_mark(tab_id)` returns the mark cells **and their width**. Subtract the width when
you truncate the title, so a tab that is both synced and zoomed doesn't overflow:

```lua
local mark, width = pis.tab_mark(tab.tab_id)
if mark then
  table.insert(mark, { Text = wezterm.truncate_right(title, max_width - width) })
end
```
