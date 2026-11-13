# Contributing

The project is a single extension file plus tests and tooling. Bug reports,
fixes, and small features are welcome on the
[issue tracker](https://github.com/friscic/gnome-cursor-wrap/issues) and as
pull requests.

## Layout

| Path | What it is |
| --- | --- |
| `extension.js` | The whole extension, loaded by GNOME Shell. |
| `prefs.js` | The preferences window. |
| `metadata.json` | Extension metadata and supported versions. |
| `schemas/` | The GSettings schema. |
| `tests/` | Integration tests and their harness. |
| `.github/workflows/ci.yml` | Continuous integration. |

The release zip contains only `extension.js`, `prefs.js`, `metadata.json`, and
the schema. Everything else is development tooling.

## Develop in place

```bash
git clone https://github.com/friscic/gnome-cursor-wrap.git
cd gnome-cursor-wrap
make link
```

`make link` symlinks the source directory into the extensions folder, so your
edits are picked up at the next login.

> **Do not** run `gnome-extensions uninstall` or
> `gnome-extensions install --force` while the symlink is in place: they follow
> the link and delete the files it points at, including your working tree and
> `.git`. Use `make uninstall` to remove a linked install, and `make install`
> to switch to a normal copy.

## Lint

```bash
make lint
```

Needs Node.js and npm. It installs the pinned versions into `node_modules/`
and checks the code against GNOME's shared ESLint rules
(`eslint-config-gnome`), the same rules GNOME Shell uses for its own code.
`.vscode/settings.json` makes VS Code-based editors format in that style.

## Test

The integration tests install the packed zip into a real GNOME Shell that runs
headless, with virtual monitors and a virtual mouse, so pointer motion goes
through Mutter's real input handling (edge clamping, pointer barriers, button
state).

```bash
make test                     # on the GNOME Shell installed here
make test-container GNOME=51  # in a container with GNOME 48, 49, 50, or 51
make test-all                 # in containers for every supported version
```

`make test` is safe to run while you are logged in: each test file gets its own
headless shell with a private session bus, runtime directory, and settings, so
it does not touch your desktop. The container targets use Docker; set
`CONTAINER=podman` to try Podman (untested). Logs, results, a screenshot of the
preferences window, and the tested zip go to `test-logs/`.

| Test file | Covers |
| --- | --- |
| `wrap.test.js` | Core behaviour on two monitors: both directions, landing spots, no bounce back, button held, settings, layout changes, disable and enable. |
| `layouts.test.js` | Mixed sizes and offsets, and a push into every outer edge with hot corners on, checking that no barrier stops a wrap. |
| `prefs.test.js` | The preferences window opens without errors. |
| `x11.test.js` | X11 session with the polling fallback; runs only where GNOME Shell has an X11 session. |

The next release also tests each source edge switch, all three modifiers,
live modifier selection changes, and dwell with and without a required key.
These cases run in the Wayland `wrap.test.js` suite.

A run fails if a check fails, the shell times out, or the extension logs an
error. Header comments in each test file (`// @monitors`, `// @session`) set up
its shell; the helpers live in `tests/lib/harness.js`.

## Continuous integration

`.github/workflows/ci.yml` runs on pushes to `master`, on pull requests, and
on version tags. It lints, checks `metadata.json` and the schema, then runs the
tests on GNOME 48, 49, 50, and 51 in parallel, keeping the logs as artifacts.

## Releasing

1. Set `version-name` in `metadata.json` (for example `"1.3"`) and commit.
2. Push a matching tag:

   ```bash
   git tag v1.3
   git push origin v1.3
   ```

CI runs every check. When they pass, it attaches the zip that was tested on
GNOME 51 to the matching GitHub release, creating the release if needed. Upload
that same zip to extensions.gnome.org.

## Coding notes for reviewers and contributors

- `extension.js` creates nothing at import time; everything is set up in
  `enable()` and torn down in `disable()`.
- Every signal, timer, and frame callback created is removed again in
  `disable()`.
- The extension logs nothing during normal use.
- `Meta.is_wayland_compositor()` is called with optional chaining on purpose:
  that function exists only up to GNOME 49, so a missing function means a
  Wayland session.
