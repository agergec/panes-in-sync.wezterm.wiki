# Compare a file in two panes

You work on two servers that should hold the same file, but they can't reach each
other, and you can only reach them interactively: through a PAM gateway, a jump host,
or a password prompt. `scp` and `diff <(ssh a cat f) <(ssh b cat f)` don't work there.
The file can still be printed in a pane, and WezTerm can read pane text. That is enough.

<picture><source media="(prefers-color-scheme: dark)" srcset="images/compare-dark.png"><img src="images/compare-light.png" alt="A side-by-side diff of app.conf on web-01 and web-02"></picture>

## How to use it

1. Open the two servers as two panes of one tab (the [pane mover](Pane-Mover) can bring
   them together).
2. Press `Cmd+Shift+K` (`Ctrl+Shift+Y` on Windows/Linux), or pick
   **Pane: compare a file with another pane…** in the palette.
3. Type the path and press Enter.
   - Same path on both servers: `/etc/app/app.conf`
   - Different paths: `/etc/app/app.conf :: /opt/app/conf/app.conf`. The first path is
     read in the focused pane.
4. With two panes in the tab, the other one is used. With more, pick it from a list.

## What happens

The plugin types one command into each of the two panes. It prints a marker line, the
file as `base64`, and a second marker line. Then it reads both panes' text, cuts out the
part between the markers and decodes it on your machine.

base64 keeps every byte. Screen text doesn't: a tab becomes spaces, and trailing spaces
and the `\r` of Windows line endings are invisible. With base64 these differences show
up too. In the picture above, line 4 differs only by a tab.

| Result | What you see |
|---|---|
| Same bytes | Notice: `Files are identical (N bytes)` |
| Different | A new tab with the side-by-side diff. Scroll with the arrow keys, close with `q` |
| File missing or unreadable | Notice with the server's own error message |
| No answer in 30 s | Notice: the pane was probably busy (a running command, vim, less) |
| No `base64` on a server | Compared as text, not byte-exact, with a notice |

The diff uses [delta](https://github.com/dandavison/delta) when it is installed
(`brew install git-delta`), plain `diff -u` otherwise.

## Things to know

- **Both panes need a shell prompt** of a POSIX shell (sh, bash, zsh, dash, busybox; not
  fish or csh). A pane running vim, less or another full-screen program is refused with a
  notice. An sftp session or a running command can't answer either.
- **Paths:** `~/` at the start is expanded on the server. Nothing else is expanded: no
  `$VARS`, no wildcards.
- **Complete or nothing:** the server also sends the file size. If the block arrives
  incomplete (a mux client pane fetches lines late), it is read again until it is
  complete, so a partial read never shows up as a difference.
- **Works while sync is on.** The command goes only to the two chosen panes.
- **Size limit:** the file passes through the scrollback. With
  `scrollback_lines = 100000` that is about 5 MB.
- **Session recording:** a PAM gateway that records sessions records the typed command
  and the base64 output, the same as it would record a `cat`.
- **Temporary copies** of both files are kept in `~/.local/share/wezterm/compare`
  (readable only by you) while the diff tab is open, and removed when it closes.
- **If it timed out,** the command still runs once the pane is free and prints its
  block. That output is ignored.

## Change the key

```lua
pis.apply_to_config(config, {
  compare_key = { key = 'D', mods = 'CMD|ALT' },
  -- compare_key = false,  -- no key; use the palette or pis.actions.compare_file
})
```
