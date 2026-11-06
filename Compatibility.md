# Compatibility

## Supported GNOME versions

Cursor Wrap supports GNOME Shell 48, 49, 50, and 51. Each release is tested on
all four in continuous integration, in containers built from the
distributions below.

| GNOME | Example distributions | Tested on |
| --- | --- | --- |
| 51 | Ubuntu 26.10, Fedora 45, Arch Linux | 51.1 (Fedora 45) |
| 50 | Ubuntu 26.04 LTS, Fedora 44 | 50.1 (Ubuntu 26.04) |
| 49 | Fedora 43 | 49.10 (Fedora 43) |
| 48 | Debian 13 (trixie) | 48.7 (Debian 13), Wayland and X11 |

Check your version with `gnome-shell --version`.

## Session type

- **Wayland:** fully supported, and the main target. Most current
  distributions default to Wayland.
- **X11:** supported on GNOME 48 and 49, which still offer an X11 session,
  through a fallback that polls the pointer position. GNOME 50 removed X11
  sessions, so there is nothing to support there.

Check your session type with `echo $XDG_SESSION_TYPE`.

## Other desktops

Cursor Wrap is a GNOME Shell extension and runs only in GNOME Shell. It does
not work on KDE Plasma, Xfce, Cinnamon, or other desktop environments.

## Monitor setups

Tested with one, two, and three monitors, including portrait monitors,
ultrawides, mixed sizes, and monitors at different vertical offsets. The
extension reads the live layout and follows changes when you add, remove, or
rearrange displays.

## How testing is done

A headless GNOME Shell is started with virtual monitors and a virtual mouse,
and pointer motion is driven through Mutter's real input handling. See
[Contributing](Contributing) for how to run the tests yourself.
