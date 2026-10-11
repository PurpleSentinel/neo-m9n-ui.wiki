# Release History

## [v2.0.0](https://github.com/PurpleSentinel/neo-m9n-ui/releases/tag/v2.0.0): 2026-10-11

The first release as the **NEO-M9N Monitor** desktop application. It replaces the 1.x command-line tool.

- **New:** a GTK 4 / libadwaita window with six pages (Dashboard, Satellites, Receiver, Messages, Test, Host) and a session setup sidebar with saved settings and validation.
- **Same evidence as before:** raw RX capture, JSONL snapshot log, application log and test report (report schema unchanged), now with timestamped names.
- **Adaptive layout:** pages use one to three columns depending on their width; the sky plot moves and grows.
- **Guaranteed clean exit:** every way a session ends releases the receiver and completes the evidence files. Suspend is inhibited during sessions.
- **Packaging:** desktop entry, AppStream metadata and icons; `scripts/install-user.py` (with `--uninstall`); a wheel attached to the release.
- **Breaking:** the `list`, `doctor`, `watch`, `test`, `demo` and `replay` commands are gone, and scripted use through exit codes and stdout JSON is no longer possible. See [[Migrating from 1.x]].
- **Validated** on a real NEO-M9N (SPG 4.04, PROTVER 32.01).

Full notes: [CHANGELOG.md](https://github.com/PurpleSentinel/neo-m9n-ui/blob/main/CHANGELOG.md).

## 1.x

The original `neo-m9n-cli` terminal tool. It is superseded by 2.0.
