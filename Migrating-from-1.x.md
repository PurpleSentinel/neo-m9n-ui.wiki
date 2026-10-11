# Migrating from 1.x

Version 2.0 replaced the `neo-m9n-cli` command-line tool with the desktop app. Every capability moved into the window:

| 1.x command / option | 2.x |
| --- | --- |
| `m9n list` | Receiver list in the setup sidebar; *USB Serial Devices* on the Host page |
| `m9n doctor [--json]` | Host page; *Save as JSON* (same document) |
| `m9n watch` | *Mode: Watch*, Start (F5) |
| `m9n test --duration N --report F` | *Mode: Device test* + *Duration*, or Run Device Test (Ctrl+T); *Test report* output |
| `m9n demo --fault F` | *Source: Synthetic demo* + *Simulated fault* |
| `m9n replay FILE` | *Source: Replay capture* + *Capture file* |
| `--port`, `--baud`, `--passive` | Receiver, Baud rate, Passive |
| `--interval`, `--stale-after` | Refresh interval, Stale after |
| `--raw-log`, `--json-log`, `--log-file`, `--debug` | Evidence Files switches (pin a file to choose its exact path), Debug logging |
| `--json` stdout | Copy snapshot / report JSON; the JSONL and report files |
| `--plain` | Not applicable |
| Exit codes 0/2/1/130 | The report's `status` and `exit_code` fields (unchanged) |

## What stays compatible

- **Test report:** the format is unchanged (`schema_version: 1`, including `exit_code`).
- **JSONL log:** still holds snapshots plus the final report.
- **Raw RX captures:** still exact bytes, and 1.x captures replay in 2.x.
- **Output:** `m9n --version` still prints the version.

## Upgrading an existing install

```bash
cd neo-m9n-ui && git pull
sudo dnf install python3-gobject gobject-introspection gtk4 libadwaita
python3 scripts/install-user.py
```

The installer removes the old `~/.local/share/neo-m9n-cli` copy. The command is still `m9n`, but it now opens the window.
