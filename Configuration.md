# Configuration

Cursor Wrap has two settings. Both take effect immediately, with no need to
restart the shell.

| Setting | Default | Effect |
| --- | --- | --- |
| **Wrap horizontally** | On | The far-left edge wraps to the far-right edge, and back. |
| **Wrap vertically** | Off | The top edge wraps to the bottom edge, and back. |

Only the **outer** edges of the whole monitor layout wrap. Edges between
adjacent monitors (seams) behave normally.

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

Turning both settings off stops the extension from tracking the pointer at
all, so it does no work until you turn one back on.

## Tips

- On an ultrawide or a wide multi-monitor row, horizontal wrapping alone saves
  the most travel; leave vertical off unless you want it.
- If a dock or panel on a wrapping edge becomes awkward to reach, see the
  note under [Known Limitations](Known-Limitations). Moving a dock to the
  bottom avoids the clash with horizontal wrapping.
