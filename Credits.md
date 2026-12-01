# Credits

## Authors

- **Ahmet Gökalp Ergeç** ([@agergec](https://github.com/agergec)): idea, design, daily testing on macOS
- **Claude** (Anthropic's AI assistant): pair programmer for the implementation, testing and docs; credited as co-author on the commits

## Ideas this plugin builds on

- **[tmux](https://github.com/tmux/tmux)**: `synchronize-panes`, `join-pane` / `break-pane`
  (the pane mover) and `select-layout` (the model for the layouts).
- **MobaXterm MultiExec** and **iTerm2 Broadcast Input**: the "type once, run everywhere"
  workflow for admin work across many hosts.
- **[sync-panes.wez](https://github.com/annie444/sync-panes.wez)** by Analetta Ehler: an
  earlier WezTerm plugin for synchronized input. It was studied before this one was written,
  and it shaped the key-table approach. panes-in-sync is an independent implementation,
  written for non-US keyboard layouts; no code was copied.
- **WezTerm** by Wez Furlong: `wezterm cli split-pane --move-pane-id`, key tables and
  `InputSelector` make the rest possible.

## License

MIT, see [LICENSE](https://github.com/agergec/panes-in-sync.wezterm/blob/main/LICENSE).
