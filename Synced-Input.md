# Synced input

Press `Cmd+Shift+E` (`Ctrl+Shift+E` on Windows/Linux) and everything you type goes to every
pane of the current tab. Press it again to stop.

<picture><source media="(prefers-color-scheme: dark)" srcset="images/sync-on-dark.png"><img src="images/sync-on-light.png" alt="Three synced panes running the same command"></picture>

## What gets mirrored

- Letters, digits and punctuation, including national letters (ç ğ ı ö ş ü …) and the
  Shift and Option/AltGr characters of your [keyboard layout](Keyboard-Layouts).
- Ctrl keys: `Ctrl+C` stops the command in every pane, `Ctrl+D`, `Ctrl+R` …
- Enter, Tab, Backspace, Escape, arrows, Home/End, Page Up/Down, F-keys.
- Paste, and your own `SendString` shortcuts from `config.keys`.

Each pane receives a **real keystroke**, not pasted text, and encodes it for its own mode.
That is why vim, less, readline and bracketed paste behave correctly in every pane.

## How you can tell sync is on

Each sync session gets its own color: red, blue, green, yellow, purple, cyan. Colors are
unique across all windows, so two synced tabs never share one. The color shows in four
places:

| Where | What |
|---|---|
| Window border | Only with `sync_border = true`: drawn in the session color while the synced tab is active. It takes its space from `window_padding`, so the panes keep their size (with a padding thinner than 0.4 cell at the sides or 0.2 cell at the top and bottom they shrink a little) |
| Split lines | The lines between panes take the session color |
| Tab bar | The tab title in the session color; with `sync_tab_icon = true` also a `⟳` mark in front of it |
| Status bar | A `⟳ SYNC` badge in the session color |

<picture><source media="(prefers-color-scheme: dark)" srcset="images/two-sessions-dark.png"><img src="images/two-sessions-light.png" alt="Two synced tabs with different colors in the tab bar"></picture>

Sync is **per tab**. You can sync several tabs at once; switching tabs switches the colors
and the key table to that tab.

## Exclude a pane

While syncing, press `Cmd+Shift+X` (`Ctrl+Shift+O` on Windows/Linux) in a pane to leave it
out. It stops receiving typed keys and gets a tinted background (mixed from your theme's
red, so it follows light/dark). Press the key again to include it.

With the mouse: `Cmd+Shift+click` (`Ctrl+Shift+click` on Windows/Linux) on any pane of the
synced tab excludes or includes that pane, without moving to it first. Shift makes the click
reach WezTerm even over programs that use the mouse (vim, htop).

### Sync only the panes you pick

With sync off, `Cmd+Shift+click` a pane (or press `Cmd+Shift+X` in it): sync starts on that
pane alone, and the other panes start out excluded, with the tinted background. Each pane you
click next joins. Keys typed in a chosen pane go to all chosen panes; keys typed in another
pane go only there. If you exclude the last chosen pane, sync turns off. `Cmd+Shift+E` turns
sync off as usual. Set `sync_select_start = false` to keep the key and click inactive without
sync.

<picture><source media="(prefers-color-scheme: dark)" srcset="images/sync-exclude-dark.png"><img src="images/sync-exclude-light.png" alt="One excluded pane with a tinted background; the badge shows SYNC 2/3"></picture>

The badge tells you what happens to your next keystroke:

| Badge | Meaning |
|---|---|
| `⟳ SYNC` | All panes receive keys |
| `⟳ SYNC 2/3` | 2 of the 3 panes receive keys (one is excluded) |
| `⟳ SYNC · excluded` | You are in an excluded pane: keys go only here |
| `⟳ SYNC PAUSED · swap` | The pane picker for a swap is open; keys go to the focused pane only |

Typing in an excluded pane goes only to that pane. This is handy for checking something on
one host without leaving the synced tab.

## Scrolling

- The **mouse wheel** scrolls all synced panes together, so you can compare output side by
  side.
- **Typing** jumps every pane back to the bottom first.

## Command palette while syncing

WezTerm's command palette can't be typed into while sync is on. So the palette key opens a
**sync-safe command list** instead: the plugin's commands, your own palette entries and the
common WezTerm commands (split, zoom, new tab, search, copy mode, font size …). Type to
filter, Enter to run, Esc to close.

The list has **swap with another pane** too. WezTerm's pane picker can't be typed into while
sync is on either, so:

- in a tab with 2 panes the two swap at once, and sync stays on;
- with 3 or more panes, sync pauses and the badge shows `⟳ SYNC PAUSED · swap` while the pane
  picker is open. Sync resumes as soon as the panes have swapped. If you close the picker
  with Esc, it resumes at the latest 10 seconds after the picker opened: until then, keys go
  to the focused pane only.

<picture><source media="(prefers-color-scheme: dark)" srcset="images/sync-palette-dark.png"><img src="images/sync-palette-light.png" alt="The sync-safe command list"></picture>

## When keys go to one pane only

Sync steps aside, and keys go only to the focused pane, when:

- an overlay has the focus (search, copy mode, a selector, the launcher);
- a pane of the tab is [zoomed](Zoom-Indicator), because the other panes are hidden;
- the focused pane is excluded.

## Limits

WezTerm has no "any key" hook, so sync works with a key table that lists every key worth
mirroring. A key that isn't in the table reaches only the focused pane. For layouts other
than the presets, see [Keyboard layouts](Keyboard-Layouts).
