# Use cases

## Run the same commands on several servers

The classic case: patching, checking or configuring a group of hosts.

1. Open one tab per server and `ssh` into each (or use your own SSH launcher).
2. Go to the first tab and press `Cmd+Shift+J` → **← BRING all N tab(s) on the right**.
   All servers are now panes of one tab, arranged automatically.
3. Press `Cmd+Shift+E`. The tab title and the split lines turn red, and the badge says `⟳ SYNC`.
4. Type once: `sudo apt update && sudo apt upgrade -y`. Every server runs it.
5. One server needs a different answer? Click its pane, press `Cmd+Shift+X` to exclude it,
   answer there, then press `Cmd+Shift+X` again to include it.
6. Done? `Cmd+Shift+E` turns sync off.

<picture><source media="(prefers-color-scheme: dark)" srcset="images/use-servers-dark.png"><img src="images/use-servers-light.png" alt="Four servers in one synced tab"></picture>

## Compare output side by side

Run `cat /etc/nginx/nginx.conf`, `df -h` or `systemctl status app` in all panes and scroll
with the mouse wheel: all synced panes scroll together, so the same part stays side by side.

## Check that two servers have the same config

Two servers behind a PAM gateway should have the same `app.conf`. Put them side by side
in one tab, press `Cmd+Shift+K`, type `/etc/app/app.conf`. Identical files get a notice;
otherwise a side-by-side diff opens in a new tab, tabs vs spaces and CRLF included. See
[Compare files](Compare-Files).

## Watch logs, then act on one

1. Sync a tab and run `tail -f /var/log/app.log` everywhere.
2. Spot a problem on one host. Zoom that pane (`Cmd+Shift+Enter`, or **Pane: zoom / unzoom**
   in the palette) to read it full size. The [zoom indicator](Zoom-Indicator) reminds you the
   others are hidden, and keys go only to the zoomed pane.
3. Unzoom and you're back to all of them.

## Two groups at the same time

Sync two tabs, for example web servers and database servers. Each gets its own color (red and
blue), so the tab titles, split lines and badge always tell you which group you are
typing into.

<picture><source media="(prefers-color-scheme: dark)" srcset="images/two-sessions-dark.png"><img src="images/two-sessions-light.png" alt="Two synced tabs in different colors"></picture>

## Reorganize a busy tab

- Too many panes to read? **Disband** gives every pane its own tab. Later, gather them back.
- Wrong arrangement? `Cmd+Shift+J` → type `lay` → pick **Grid** or **Main on the left**.
- A pane belongs in another window? `Cmd+Shift+J` → **→ SEND to window …**.
- Need a pane from another tab next to this one? **← BRING** it, and pick the side.

## Typing on a non-US keyboard

With a Turkish (or other) keyboard, plain broadcast tools often lose characters like `ç ğ ı ö
ş ü`, `İ`, or AltGr/Option characters such as `@ € { [ ] } ~`. panes-in-sync binds the
characters of your actual [keyboard layout](Keyboard-Layouts), so `echo "çğıöşü İ @€{}"`
arrives identically in every pane.
