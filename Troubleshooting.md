# Troubleshooting

## It is not in the extensions list after installing

GNOME Shell on Wayland loads extensions only at login. Log out and back in,
then check:

```bash
gnome-extensions info cursor-wrap@friscic.github.io
```

## It is listed but not wrapping

1. Confirm it is active (`State: ACTIVE` in the command above). If it says
   `INACTIVE`, enable it:

   ```bash
   gnome-extensions enable cursor-wrap@friscic.github.io
   ```

2. Confirm a direction is enabled. Horizontal is on by default; if you turned
   both off, nothing wraps. See [Configuration](Configuration).

3. Make sure you are not holding a mouse button. The extension never wraps
   while a button is down (this is deliberate; see
   [How It Works](How-It-Works)).

4. Check that you are pushing against the **outer** edge of the whole layout,
   not a seam between two monitors. Seams never wrap.

## The pointer stops partway instead of reaching the far edge

Another extension, often a dock set to auto-hide with "push to reveal", can
place a pointer barrier on the edge of a monitor in the middle of the layout.
The warp stops at that barrier. See [Known Limitations](Known-Limitations). To
confirm, disable the other extension and test again.

## A dock, panel, or scrollbar on a wrapping edge is hard to reach

Expected. Overshooting toward that edge now wraps the pointer away. Moving a
dock to the bottom of the screen avoids this with horizontal wrapping, or turn
off the axis that clashes. In the next release you can turn off just that
source edge, require a modifier, or enable a short delay.
See [Configuration](Configuration).

## Collecting logs for a bug report

Show recent messages from the extension:

```bash
journalctl --user -b -o cat _COMM=gnome-shell | grep -i -A5 cursor-wrap
```

Note that `-b` covers the whole boot, so it can include an earlier session
that ran a different version. To look at only the running shell:

```bash
journalctl --user -b -o cat _PID=$(pgrep -x gnome-shell) | grep -i -A5 cursor-wrap
```

A healthy session logs nothing from the extension during normal use.

## Reporting a problem

Open an issue on the
[tracker](https://github.com/friscic/gnome-cursor-wrap/issues) and include:

- `gnome-shell --version`
- `echo $XDG_SESSION_TYPE` (should be `wayland` or `x11`)
- your monitor arrangement (sizes and how they are placed)
- whether horizontal and/or vertical wrapping is on
- any extensions that add docks, panels, or pointer barriers
- the log lines from above, if any
