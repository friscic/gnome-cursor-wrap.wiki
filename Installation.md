# Installation

Cursor Wrap needs GNOME Shell 48, 49, 50, or 51. Check your version:

```bash
gnome-shell --version
```

> **Wayland note:** GNOME Shell loads extension code only when your session
> starts. After installing (or updating) the extension on a Wayland session,
> log out and back in before it can run. A reboot works too. On X11 you can
> instead restart the shell with `Alt+F2`, type `r`, and press Enter.

## Option 1: from a release zip (recommended)

1. Download `cursor-wrap@friscic.github.io.shell-extension.zip` from the
   [Releases page](https://github.com/friscic/gnome-cursor-wrap/releases), or
   grab the newest directly:

   ```bash
   wget https://github.com/friscic/gnome-cursor-wrap/releases/latest/download/cursor-wrap@friscic.github.io.shell-extension.zip
   ```

2. Install it:

   ```bash
   gnome-extensions install --force cursor-wrap@friscic.github.io.shell-extension.zip
   ```

3. Log out and back in.

4. Enable it:

   ```bash
   gnome-extensions enable cursor-wrap@friscic.github.io
   ```

   Or use the toggle in the **Extensions** app or **Extension Manager**.

## Option 2: from extensions.gnome.org

Once the extension is published there, you will be able to install it from the
website or the Extensions app and get automatic updates. This page will be
updated with the link when it is live.

## Option 3: from source

Needs `git` and `make`; `gnome-extensions` ships with GNOME Shell.

```bash
git clone https://github.com/friscic/gnome-cursor-wrap.git
cd gnome-cursor-wrap
make install
```

`make install` builds the same zip a release ships and installs it with
`gnome-extensions install`. Log out and back in, then enable it as above.

For live development that picks up edits at each login, use `make link`
instead; see [Contributing](Contributing).

## Verify

```bash
gnome-extensions info cursor-wrap@friscic.github.io
```

`State: ACTIVE` means it is running. If it is not listed, log out and back in.
If it still is not working, see [Troubleshooting](Troubleshooting).

## Update

Install the newer zip the same way and log out and back in. `--force`
overwrites the previous version.

## Uninstall

```bash
gnome-extensions uninstall cursor-wrap@friscic.github.io
```

If you installed from source with `make link`, run `make uninstall` in the
source directory instead; do not run `gnome-extensions uninstall` on a linked
install (see [Contributing](Contributing) for why).
