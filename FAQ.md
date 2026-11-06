# FAQ

### How do I make the mouse wrap around the screen on Ubuntu or Fedora?

Install the extension (see [Installation](Installation)), log out and back in,
and enable it. The pointer then wraps from the left edge to the right edge.
Turn on **Wrap vertically** in [Configuration](Configuration) for top and
bottom too.

### Why don't encircle, xdotool, or similar tools work on Wayland?

They move the pointer with `XWarpPointer`, an X11 function. On Wayland, apps
may not move the pointer, so those tools do nothing. Only the compositor can,
and in GNOME that is GNOME Shell, where this extension runs. See
[How It Works](How-It-Works).

### Is this a PowerToys CursorWrap alternative for Linux?

Yes, for GNOME. It offers the same edge wrapping: horizontal, vertical, or
both, and it does not wrap while you drag.

### Does it work with a single monitor?

Yes. The pointer wraps from one screen edge to the opposite edge.

### Does it work with an ultrawide, or monitors of different sizes?

Yes. It reads the live layout, including portrait monitors and monitors at
different heights. If the opposite side has no monitor at the pointer's height,
the pointer lands on the nearest point of the monitor that is there.

### Why doesn't it wrap while I drag a window?

On purpose. Dragging a window to the left or right edge tiles it, which needs
the pointer to stay at the edge. After a drag ends at an edge, move away from
the edge once and wrapping resumes. See [How It Works](How-It-Works).

### Can it wrap a window I am dragging across to the other side?

Not yet. It is being considered as an opt-in setting; follow the
[issue tracker](https://github.com/friscic/gnome-cursor-wrap/issues).

### Does it work on KDE Plasma, Xfce, or other desktops?

No. It is a GNOME Shell extension and runs only in GNOME.

### Does it slow things down or drain the battery?

On Wayland it does work only when the pointer moves, and then only a little
arithmetic once per frame. On an X11 session (GNOME 48 and 49) it polls the
pointer every 10 ms while a wrap direction is on, which is still very light.

### Which GNOME versions are supported?

48, 49, 50, and 51, each tested in CI. See [Compatibility](Compatibility).
