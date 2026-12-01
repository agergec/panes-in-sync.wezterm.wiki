# Keyboard layouts

WezTerm has no "any key" hook, so sync binds every character your keyboard can type. Which
characters those are depends on the keyboard layout.

## Presets

| Preset | Layout |
|---|---|
| `turkish_q_pc` | macOS Turkish-QWERTY-PC: ç ğ ı ö ş ü, Shift+i = İ, Option characters `@ € { [ ] } ~ …` |
| `us` | macOS US / ABC. Option composes accented characters (å ∫ …), which are not mirrored |

## Automatic detection

`layout = 'auto'` (the default) reads the active layout when the config loads:

| Platform | Source |
|---|---|
| macOS | The current input source (`defaults read com.apple.HIToolbox`) |
| Linux | `setxkbmap -query` (X11 / XWayland): `us`, and `tr` → `turkish_q_pc` |
| Windows | None; falls back to `us` |

It falls back to `us` when the layout has no preset. After switching layouts, reload the
config. The lookup runs on every config load, and `wezterm cli` calls load the config too, so
once you know your layout, set it explicitly:

```lua
pis.apply_to_config(config, { layout = 'turkish_q_pc' })
```

## Custom layouts

Pass a table with the same fields as the presets (`SYNC_LAYOUTS` in `plugin/init.lua`).
Missing fields count as empty.

```lua
pis.apply_to_config(config, {
  layout = {
    unshifted = 'abcdefghijklmnopqrstuvwxyzäöü0123456789...',  -- no modifier
    capitals  = 'ABCDEFGHIJKLMNOPQRSTUVWXYZ',                   -- WezTerm drops their SHIFT
    shifted   = 'ÄÖÜ!"§$%&/()=?...',                             -- Shift characters
    option    = '@€{[]}\\~|',                                    -- Option / AltGr characters
    meta      = { 'b', 'f', 'd', '.' },                          -- left-Option readline keys
    physical  = {},                                              -- { key, mods, send } pins
  },
})
```

| Field | Contents |
|---|---|
| `unshifted` | Characters typed with no modifier |
| `capitals` | Capital letters (WezTerm reports them without SHIFT) |
| `shifted` | Other characters typed with Shift |
| `option` | Characters typed with Option (macOS) or AltGr (Linux/Windows) |
| `meta` | Keys that left-Option should send as Meta (readline word moves …) |
| `physical` | Pins for keys whose character WezTerm reports ambiguously |

Only bind a character with a modifier when your layout never types it without one. WezTerm
also matches the raw unmodified key, so a binding such as `','` + SHIFT would catch `;` on a
layout where Shift+, types `;`.

Pull requests with presets for more layouts are welcome.

## Why the Turkish preset exists

On the Turkish PC layout, the key labelled `i` types `i` and Shift+`i` types `İ`, while the
separate `ı` key types `I` with Shift. A naive key table mirrors Shift+ı as `İ`. The preset
pins these keys to their physical positions so every pane gets exactly what you typed.
