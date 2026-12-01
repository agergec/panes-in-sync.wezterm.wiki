# Zoom indicator

WezTerm can zoom a pane (`TogglePaneZoomState`) so it fills the tab and hides the other
panes. WezTerm itself shows nothing for it, so it's easy to forget there are hidden panes.
panes-in-sync shows it in two places:

<picture><source media="(prefers-color-scheme: dark)" srcset="images/zoom-dark.png"><img src="images/zoom-light.png" alt="A zoomed tab: the zoom mark on the tab and the ZOOM 1/3 badge"></picture>

| Where | What |
|---|---|
| Tab bar | A 󰊓 mark in front of the tab title, visible from every tab |
| Status bar | ` 󰊓 ZOOM 1/3 `: 1 of 3 panes is visible |

Both appear only for tabs with 2 or more panes, and disappear when you unzoom. On a synced
tab the zoom mark sits next to the `⟳` mark, and the ZOOM badge comes before the SYNC badge.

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
