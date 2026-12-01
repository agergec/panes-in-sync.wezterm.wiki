# Troubleshooting

## A pane tool does nothing

Send, bring, gather, layouts and disband run `wezterm cli` in the background. Errors go to:

- macOS / Windows: `<home>/.local/share/wezterm/pane-move-error.log`
- Linux: `$XDG_RUNTIME_DIR/wezterm/pane-move-error.log`

The WezTerm log (debug overlay, `Ctrl+Shift+L`) has the plugin's own messages.

## Pane tools fail with "pane N not found" (mux domains)

The pane tools don't work reliably when the GUI is attached to a multiplexer domain, for
example persistent sessions with `default_gui_startup_args = { 'connect', 'unix' }`, or SSH/TLS
domains.

- After a GUI restart, the GUI and the mux server number panes differently.
- WezTerm doesn't translate a moved pane's id, so the move fails.
- Even with the right ids, a move between tabs leaves a stale tab in the GUI.

These are WezTerm client-domain issues. Sync input, rotate and swap still work. With panes
owned by the GUI itself (the default local domain), everything works.

## A key isn't mirrored, or the wrong character arrives

The key isn't in the sync key table for your layout. Check which layout was picked (the log
shows `panes-in-sync: applying - layout=…`), set `layout` explicitly, or add the characters
in a [custom layout](Keyboard-Layouts#custom-layouts).

## Sync stopped after I changed the theme

`window:set_config_overrides()` clears WezTerm's key table stack. Call
`pis.after_overrides_change(window)` after your own override changes.

## The command palette shows a list instead of the palette

That's intended while sync is on: WezTerm's palette can't be typed into then, so the
[sync-safe command list](Synced-Input#command-palette-while-syncing) opens instead.

## Output disappears after dragging a split to the screen edge (zsh)

Not caused by the plugin. When a pane is squeezed to 1–3 columns and widened again, WezTerm
rewraps the text and zsh redraws its prompt on the wrong line, erasing the output above. Bash
isn't affected. Stop the drag a few columns before the edge, or use the [layouts](Layouts),
which size panes evenly. Background: the powerlevel10k README,
["Horrific mess when resizing terminal window"](https://github.com/romkatv/powerlevel10k#horrific-mess-when-resizing-terminal-window).
