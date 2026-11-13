# Configuration

Settings take effect immediately, with no need to restart the shell.

> The **Wrap From** and **Activation** controls below are for the next release.
> Version 1.3.1 has the two axis switches.

| Setting | Default | Effect |
| --- | --- | --- |
| **Wrap horizontally** | On | The far-left edge wraps to the far-right edge, and back. |
| **Wrap vertically** | Off | The top edge wraps to the bottom edge, and back. |

Left and right wrapping starts at the outermost sides of the whole layout.
Top and bottom wrapping applies per monitor where there is no adjacent
monitor at that horizontal position. Seams between monitors behave normally.

### Options in the next release

| Control | Default | Effect |
| --- | --- | --- |
| **Wrap From** | All four edges on | Left, Right, Top and Bottom each control where a wrap starts. The corresponding axis must also be on. Disabling an edge still lets wraps land there. |
| **Require a modifier key** | Off | Wrap only while holding the key selected under **Modifier key**. Choose Shift (the default), Alt, or Super. |
| **Wait at the edge** | Off | Wrap after 200 ms at the same edge. Moving away cancels the wait. |

You can enable both controls under **Activation**. Hold the selected modifier
until the delay finishes.

## From the preferences window

```bash
gnome-extensions prefs cursor-wrap@friscic.github.io
```

You can also open it from the **Extensions** app or **Extension Manager**:
find Cursor Wrap and click the settings button.

## From the command line

The settings are stored in GSettings under
`org.gnome.shell.extensions.cursor-wrap`. The schema ships inside the
extension, so point `gsettings` at it with `--schemadir`:

```bash
SCHEMA_DIR=~/.local/share/gnome-shell/extensions/cursor-wrap@friscic.github.io/schemas

# Read
gsettings --schemadir "$SCHEMA_DIR" get org.gnome.shell.extensions.cursor-wrap wrap-horizontal
gsettings --schemadir "$SCHEMA_DIR" get org.gnome.shell.extensions.cursor-wrap wrap-vertical

# Write
gsettings --schemadir "$SCHEMA_DIR" set org.gnome.shell.extensions.cursor-wrap wrap-vertical true
```

On a build with the new controls, these commands disable wrapping from the
right edge, require Alt, and enable the delay:

```bash
gsettings --schemadir "$SCHEMA_DIR" set org.gnome.shell.extensions.cursor-wrap wrap-right false
gsettings --schemadir "$SCHEMA_DIR" set org.gnome.shell.extensions.cursor-wrap wrap-modifier 1
gsettings --schemadir "$SCHEMA_DIR" set org.gnome.shell.extensions.cursor-wrap require-modifier true
gsettings --schemadir "$SCHEMA_DIR" set org.gnome.shell.extensions.cursor-wrap enable-dwell true
```

The modifier values are `0` for Shift, `1` for Alt, and `2` for Super.
The source edge keys are `wrap-left`, `wrap-right`, `wrap-top`, and
`wrap-bottom`. Turning off all active edges stops pointer tracking.

## Tips

- On an ultrawide or a wide multi-monitor row, horizontal wrapping alone saves
  the most travel; leave vertical off unless you want it.
- If a dock or panel on a wrapping edge becomes awkward to reach, see the
  note under [Known Limitations](Known-Limitations). With the new controls,
  turn off that source edge or enable hold-to-wrap.
