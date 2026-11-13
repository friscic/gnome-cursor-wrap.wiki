# How It Works

## Why a GNOME Shell extension

On Wayland, ordinary applications are not allowed to move the mouse pointer.
That is why older X11 tools such as `encircle` and `xdotool`, which call
`XWarpPointer`, have no effect on a Wayland session. The compositor is the only
component that may move the pointer. In GNOME the compositor is GNOME Shell, so
the wrapping has to run as part of it, which is what this extension does.

## What happens on each pointer move

1. The extension listens to Mutter's cursor tracker, which emits a signal on
   every pointer motion. On X11 sessions (GNOME 48 and 49 only) that signal is
   not delivered to extensions, so it polls the pointer position every 10 ms
   instead.
2. To avoid doing work many times per frame, it checks the pointer at most
   once per frame.
3. It checks the live monitor layout. Left and right wraps start at the
   outermost sides of the layout. Top and bottom wraps start where there is
   no adjacent monitor at the pointer's horizontal position.
4. In the next release, the individual edge switch and optional modifier
   determine whether a wrap can start. With the edge delay enabled, a
   one-shot timer rechecks the pointer and modifier after 200 ms.
5. It moves the pointer to a spot 3 pixels inside the destination edge.

Seams between adjacent monitors behave normally.

## Monitors of different sizes

When the opposite side of the layout has a monitor at the pointer's current
height, the pointer keeps that height. When it does not (for example a short
monitor opposite a tall one, or monitors at different vertical offsets), the
pointer lands on the nearest point of the monitor that is there. This keeps the
pointer on a real screen instead of dropping it into empty space.

## Wrapping once per edge visit

Each time the pointer reaches a wrapping edge, it wraps at most once. It has to
leave the edge before it can wrap again. This matters in two cases:

- If a game or another program confines the pointer, the warp may be blocked.
  Without this rule the extension would try to warp on every frame.
- Right after a warp, the pointer may still be reported at the old edge for a
  frame. This rule stops an immediate wrap back.

## No wrapping while a button is held

While any mouse button is down, the extension does not wrap. Dragging a window
to a screen edge to tile it, drag and drop, and selecting text all need the
pointer to stay put at the edge. After a drag that ends at an edge, move away
from the edge once and wrapping resumes.

## Working around GNOME's pointer barriers

Mutter applies pointer barriers to warps, the same way it does to normal
motion. GNOME Shell places barriers near the top of each monitor: the hot
corners, and the barrier at the right end of the top bar on the primary
monitor. A straight warp that crosses one of those stops at the barrier instead
of reaching the far edge.

To avoid that, a warp is done as a few short straight moves along a row that is
clear of those barrier bands, rather than one diagonal jump. The pointer still
ends up exactly where intended; it just takes a barrier-free path to get there.

## Source

The whole extension is a single file, `extension.js`, about 300 lines. See it
in the [repository](https://github.com/friscic/gnome-cursor-wrap/blob/master/extension.js).
