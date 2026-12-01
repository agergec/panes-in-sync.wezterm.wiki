# Notices and dimming

## Status-bar notices

macOS doesn't let WezTerm post notifications, so `window:toast_notification` shows nothing
there. The plugin shows short messages in the right status bar instead, for 4 seconds:

<picture><source media="(prefers-color-scheme: dark)" srcset="images/notice-dark.png"><img src="images/notice-light.png" alt="A notice in the status bar"></picture>

Examples:

- "This tab has only one pane"
- "No tabs on the right to gather"
- "There is no other pane or window to move to"

You can use them from your own config too:

```lua
pis.notice(window, 'Saved')
```

The notice comes first in `pis.status_cells`, before the ZOOM and SYNC badges.

## Inactive-pane dimming

WezTerm marks the focused pane only very lightly. The plugin dims the other panes more, so
the focused pane stands out, also while syncing.

<picture><source media="(prefers-color-scheme: dark)" srcset="images/dimming-dark.png"><img src="images/dimming-light.png" alt="Inactive panes dimmed, the focused pane at full brightness"></picture>

Default: `inactive_pane_hsb = { saturation = 0.7, brightness = 0.65 }`. Change it, or pass
`false` to keep your own setting:

```lua
pis.apply_to_config(config, {
  inactive_pane_hsb = { saturation = 0.8, brightness = 0.8 }, -- lighter
  -- inactive_pane_hsb = false,                                -- keep yours
})
```
