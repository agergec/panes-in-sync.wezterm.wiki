# Installation

## 1. Load the plugin

```lua
local wezterm = require 'wezterm'
local config = wezterm.config_builder()
local pis = wezterm.plugin.require('https://github.com/agergec/panes-in-sync.wezterm')

-- ... your config, including config.keys ...

-- Call this LAST: the sync key table is built from the final config.keys,
-- so your own SendString / paste bindings are mirrored too.
pis.apply_to_config(config, {
  layout = 'auto',              -- or 'turkish_q_pc', 'us', or a custom table
})

return config
```

`apply_to_config` adds the default keys, the sync key table, the mouse-wheel binding, the
command palette entries and the inactive-pane dimming. Every part can be changed or turned
off; see [Configuration](Configuration).

## 2. Add the hooks

WezTerm lets only one handler set the tab title and the right status. So the plugin gives
you helper functions to call from the handlers you already have.

```lua
wezterm.on('format-tab-title', function(tab, tabs, panes, cfg, hover, max_width)
  local mark, width = pis.tab_mark(tab.tab_id) -- pane count / zoom / sync color cells and their width, or nil
  if not mark then
    return nil
  end
  table.insert(mark, { Text = wezterm.truncate_right(tab.active_pane.title, max_width - width) })
  return mark
end)

wezterm.on('update-right-status', function(window, pane)
  pis.reconcile(window, pane)                  -- follow tab switches
  local cells = pis.status_cells(window, pane) -- notice + ZOOM + SYNC badges
  table.insert(cells, { Text = ' ' .. window:active_workspace() .. ' ' })
  window:set_right_status(wezterm.format(cells))
end)
```

| Hook | Why it's needed |
|---|---|
| `pis.tab_mark` | Colors the title of synced tabs; shows the pane count and the zoom mark |
| `pis.reconcile` | Follows tab switches: split color (and window border) and key table belong to the active tab |
| `pis.status_cells` | The notice, ZOOM and SYNC badges |

## 3. Optional

- **Immediate status redraws.** Pass `refresh_status = function(window, pane) ... end` (the
  function that draws your right status) to `apply_to_config`. Notices and badges then appear
  at once instead of on the next status tick.
- **Zoom key.** Bind your zoom key to `pis.actions.zoom_toggle` so the ZOOM badge appears
  immediately. See [Zoom indicator](Zoom-Indicator).
- **Theme toggles.** If you call `window:set_config_overrides()` yourself (for example in a
  light/dark toggle), call `pis.after_overrides_change(window)` afterwards. An override
  change clears WezTerm's key table stack, and this puts the sync key table back.

## Updating

WezTerm caches plugins. To fetch a new version, run this in the
[debug overlay](https://wezterm.org/troubleshooting.html) (`Ctrl+Shift+L`):

```lua
wezterm.plugin.update_all()
```

Then reload the config.
