# Development

## Run from a checkout

```bash
sudo dnf install python3 python3-gobject gobject-introspection gtk4 libadwaita
git clone https://github.com/PurpleSentinel/neo-m9n-ui.git && cd neo-m9n-ui
python3 -m m9n
```

There's no build step. The widgets are built in Python, and the icons, desktop entry and metainfo in `m9n/gui/data/` are found from the checkout.

## Layout

| Path | Role |
| --- | --- |
| `m9n/protocol.py`, `session.py`, `state.py` | UBX/NMEA framing and decoding, the poll scheduler, receiver state, issues and the test report |
| `m9n/transport.py` | Raw termios tty with flock + `TIOCEXCL`, non-blocking queued writes |
| `m9n/controller.py` | GTK-free `SessionController`: one session's lifecycle and its evidence files |
| `m9n/hostinfo.py`, `settings.py` | Device discovery and host checks; persisted settings |
| `m9n/gui/` | The GTK 4 / libadwaita front end, which only presents controller state |

The core must stay free of GTK imports. Everything runs on one GLib main loop, with no threads. See [ARCHITECTURE.md](https://github.com/PurpleSentinel/neo-m9n-ui/blob/main/ARCHITECTURE.md).

## Tests

```bash
python3 -m unittest discover -s tests -v
M9N_REQUIRE_GUI=1 python3 -m unittest discover -s tests   # fail instead of skipping GUI tests
```

- **GUI tests** run each scenario (`tests/gui_probe.py`) in a subprocess on a private Broadway display (`gtk4-broadwayd`) and D-Bus session. They never open windows on your desktop or touch your settings.
- **Controller tests** drive real PTYs through a simulated receiver (`tests/ptysim.py`).
- **CI** (GitHub Actions) runs the full suite, including the GUI tests, in a Fedora container, plus the core tests on Python 3.10, 3.12 and 3.13.

## Screenshots

`tests/screenshot.py` renders the window to PNG on a throwaway display. Use **synthetic data only** (the demo or a generated capture):

```bash
gtk4-broadwayd :7 &
GDK_BACKEND=broadway BROADWAY_DISPLAY=:7 python3 tests/screenshot.py out.png 1024 768 dashboard win.toggle-session
```

## Contributing

- Open an issue first for larger changes. Work is delivered as one PR per issue.
- Keep receiver operations read-only. Any configuration command would need its own explicit control and documented scope.
- For new message or firmware support: cite the vendor reference, validate payload length and version, and add malformed and truncated test cases.
- Never treat unsupported or missing diagnostics as healthy.

See [CONTRIBUTING.md](https://github.com/PurpleSentinel/neo-m9n-ui/blob/main/CONTRIBUTING.md).
