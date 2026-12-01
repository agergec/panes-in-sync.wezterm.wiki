# Platforms

| | macOS | Linux | Windows |
|---|---|---|---|
| Status | tested daily | untested | untested |
| Default modifier | Cmd+Shift | Ctrl+Shift | Ctrl+Shift |
| Pane tools run `wezterm cli` via | `/bin/sh` | `/bin/sh` | a temporary self-deleting `.cmd` file (`cmd.exe`) |
| Layout auto-detection | input source | `setxkbmap -query` (X11 / XWayland) | none, set `layout` |
| AltGr / Option characters | Option | AltGr (no modifier) | AltGr = Ctrl+Alt, bound too |

On Windows and Linux, `Cmd` is the Super/Windows key, which the desktop usually takes, so
Ctrl+Shift is the default there. Both letter cases are bound, because WezTerm reports Shift
letters differently across platforms.

Linux and Windows support is written from WezTerm's documented behavior and checked in a
simulation, not yet on real machines. Reports and fixes are very welcome: please open an
issue with your WezTerm version, OS and keyboard layout.
