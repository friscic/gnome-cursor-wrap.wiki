# Cursor Wrap

**Cursor Wrap** is a GNOME Shell extension that wraps the mouse pointer around
the outer edges of your monitor layout. Push the cursor off the far-left edge
and it reappears on the far-right edge, and the other way round. Top-to-bottom
wrapping is optional.

It works on Wayland, where classic X11 tools such as `encircle` or `xdotool`
cannot move the pointer, on GNOME Shell 48 to 51.

This wiki is the longer-form documentation. For a quick overview and the
download link, see the
[project README](https://github.com/friscic/gnome-cursor-wrap#readme).

## Pages

- **[Installation](Installation)** — release zip, source, and
  extensions.gnome.org, with log-out notes for Wayland.
- **[Configuration](Configuration)** — wrapping settings and how to change them
  from the preferences window or the command line.
- **[How It Works](How-It-Works)** — what the extension does on each pointer
  move, and why warps take a detour around GNOME's pointer barriers.
- **[Troubleshooting](Troubleshooting)** — fixes for the common problems and
  how to collect logs for a bug report.
- **[Known Limitations](Known-Limitations)** — cases the design does not cover,
  and the reasons.
- **[Compatibility](Compatibility)** — supported GNOME versions and the
  distributions that ship them.
- **[Contributing](Contributing)** — building, linting, testing, and cutting a
  release.
- **[FAQ](FAQ)** — short answers to common questions.

## Quick start

```bash
gnome-extensions install --force cursor-wrap@friscic.github.io.shell-extension.zip
# log out and back in (Wayland loads new extensions only at login)
gnome-extensions enable cursor-wrap@friscic.github.io
```

See **[Installation](Installation)** for where to get the zip and other
methods.

## Links

- [Releases](https://github.com/friscic/gnome-cursor-wrap/releases)
- [Issues](https://github.com/friscic/gnome-cursor-wrap/issues)
- [Source code](https://github.com/friscic/gnome-cursor-wrap)
- License: GPL-3.0-or-later
