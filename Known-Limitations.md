# Known Limitations

These follow from the design. Where there is a workaround, it is noted.

## Edge targets become harder to reach

Anything you reach by pushing the pointer hard against a wrapping edge becomes
harder to hit, because overshooting now sends the pointer to the opposite
side. Examples:

- a dock on the left or right edge;
- the scrollbar of a maximized window on the far right;
- the Activities hot corner (top-left; Ubuntu turns hot corners off by
  default).

**Workaround:** move a dock to the bottom of the screen, which does not clash
with horizontal wrapping, or turn off the direction that gets in the way.

## Only the outer bounding box wraps

Wrapping happens on the outer edges of the rectangle that encloses all
monitors. In a staggered or L-shaped arrangement, a monitor edge that faces
empty space but is not on that outer rectangle does not wrap.

## Barriers from other extensions can stop a wrap

Mutter applies pointer barriers to warps. GNOME Shell's own barriers (hot
corners and the top bar) are routed around, but a barrier added by another
extension is not. A dock set to auto-hide with "push to reveal" on the inner
edge of a middle monitor is the usual cause: the warp stops at that monitor's
edge.

**Workaround:** change that dock's reveal setting, or place it where its
barrier is not on the warp path.

## Pointer confinement by games

A game that confines the pointer to its window keeps it confined during a
warp too, because the compositor applies the confinement to the warp. The
pointer will not wrap out of such a window. This is usually what you want while
playing.

## Dragging windows does not wrap

While a mouse button is held, the pointer does not wrap, so you cannot drag a
window from one far edge to the other in a single motion. This keeps
drag-to-edge tiling, drag and drop, and text selection working. Wrapping a
dragged window on purpose is being considered as an opt-in setting for a future
release; see the [issue tracker](https://github.com/friscic/gnome-cursor-wrap/issues).
