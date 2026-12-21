# Configuration

All options go to `apply_to_config`:

```lua
pis.apply_to_config(config, {
  layout = 'turkish_q_pc',
  sync_toggle_key = { key = 'E', mods = 'CMD|SHIFT' },
  extra_palette_entries = my_palette_entries,
  refresh_status = function(window, pane) render_status(window, pane) end,
})
```

## Options

| Option | Default | |
|---|---|---|
| `layout` | `'auto'` | `'auto'`, `'turkish_q_pc'`, `'us'` or a custom table; see [Keyboard layouts](Keyboard-Layouts) |
| `sync_toggle_key` | `Cmd+Shift+E` / `Ctrl+Shift+E` | Sync on/off for this tab |
| `sync_exclude_key` | `Cmd+Shift+X` / `Ctrl+Shift+O` | Exclude / include this pane |
| `pane_move_key` | `Cmd+Shift+J` / `Ctrl+Shift+J` | Pane mover |
| `compare_key` | `Cmd+Shift+K` / `Ctrl+Shift+Y` | [Compare files](Compare-Files); `false`: no key |
| `command_palette_key` | `Cmd+Shift+P` / `Ctrl+Shift+P` | An existing binding is redirected, or one is added |
| `sync_mouse_wheel` | `true` | The wheel scrolls all synced panes |
| `sync_exclude_click` | `{ mods = 'CMD\|SHIFT' }` / `CTRL\|SHIFT` | While syncing, a click with these mods excludes / includes the clicked pane; `false`: off |
| `sync_select_start` | `true` | With sync off, the exclude key / click starts sync on that pane only, and more clicks add panes; `false`: they do nothing without sync |
| `command_palette` | `true` | Register `augment-command-palette` |
| `extra_palette_entries` | `{}` | Your own palette entries, listed between the Sync and Pane groups |
| `pane_count_mark` | `'grid'` | mark on tabs with 2+ panes: `'grid'` = a grid, replaced by the focus icon while zoomed; `'count'` (or `true`) = boxed pane count; `false` = focus icon only |
| `sync_tab_icon` | `false` | `true`: also put a `⟳` mark in front of a synced tab's title (the title has the session color either way) |
| `sync_border` | `false` | `true`: draw a window border in the session color while the active tab is synced |
| `inactive_pane_hsb` | `{ saturation = 0.7, brightness = 0.65 }` | `false` keeps yours |
| `refresh_status` | `nil` | `function(window, pane)` for immediate status redraws |

Keys use the form `{ key = 'E', mods = 'CMD|SHIFT' }`. The first default is macOS, the second
Windows/Linux. Exclude uses O there because `Ctrl+Shift+X` is WezTerm's copy mode.

## Exported API

| Name | Use |
|---|---|
| `pis.apply_to_config(config, opts)` | Set everything up; call last |
| `pis.tab_mark(tab_id)` | Tab-title mark cells and their width, or nil |
| `pis.status_cells(window, pane)` | Notice + ZOOM + SYNC badge cells |
| `pis.reconcile(window, pane)` | Follow tab switches; call from `update-right-status` |
| `pis.after_overrides_change(window)` | Call after your own `set_config_overrides` |
| `pis.notice(window, text)` | Show a status-bar notice |
| `pis.actions.sync_toggle` | Action: sync on/off |
| `pis.actions.sync_exclude_toggle` | Action: exclude / include |
| `pis.actions.pane_move` | Action: the pane mover |
| `pis.actions.gather_right` | Action: gather the tabs on the right |
| `pis.actions.layout_picker` | Action: the layout list |
| `pis.actions.zoom_toggle` | Action: zoom / unzoom and redraw the status |
| `pis.actions.compare_file` | Action: compare a file with another pane |
| `pis.actions.swap_with_active` | Action: swap with a picked pane (sync-safe) |
| `pis.actions.swap_keep_focus` | Action: swap with a picked pane, focus stays here (sync-safe) |
| `pis.apply_layout(window, pane, kind, gather_right)` | Apply a layout by name: `two_columns`, `side_by_side`, `stacked`, `grid`, `main_left`, `main_top`, `disband` |
| `pis.palette_entries(extra)` | The palette entries, with yours added |
| `pis.palette_only_entries()` | Only the plugin's entries |

## Examples

Your own key for a layout:

```lua
table.insert(config.keys, {
  key = 'G', mods = 'CMD|SHIFT|ALT',
  action = wezterm.action_callback(function(window, pane)
    pis.apply_layout(window, pane, 'grid')
  end),
})
```

Different sync key, no wheel sync:

```lua
pis.apply_to_config(config, {
  sync_toggle_key = { key = 'S', mods = 'CTRL|ALT' },
  sync_mouse_wheel = false,
})
```
