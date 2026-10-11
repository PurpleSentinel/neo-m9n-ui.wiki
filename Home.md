# NEO-M9N Monitor

**NEO-M9N Monitor** is a GNOME desktop application (GTK 4 + libadwaita) that tests a **u-blox NEO-M9N GNSS receiver** (such as the SparkFun boards) connected directly over **USB**, and shows live GNSS data.

It gives explicit evidence for:
- USB/serial failures and unavailable diagnostics
- loss of fix and frozen navigation epochs
- checksum failures
- receiver-reported RF, antenna or firmware errors

![Session setup and live dashboard](https://raw.githubusercontent.com/PurpleSentinel/neo-m9n-ui/main/docs/screenshots/setup-dashboard.png)

**Latest release: [v2.0.1](https://github.com/PurpleSentinel/neo-m9n-ui/releases/tag/v2.0.1)**: adds the **Vehicle** page, with large gauges for speed, heading, trip and altitude on the move. v2.0.0 was the first release as a desktop app, replacing the 1.x command-line tool.

## At a glance

- **Linux only.** Targets Fedora 40+ (Workstation/Server); needs Python 3.10+, GTK ≥ 4.12, libadwaita ≥ 1.5.
- **No pip runtime dependencies**, no cloud services, no gpsd, no u-center.
- **Read-only:** the receiver only ever gets empty-payload UBX diagnostic polls, and **Passive** mode sends nothing at all. The app never changes GNSS configuration, resets the receiver or writes flash.
- **Live pages:** Dashboard, Satellites (sortable table and sky plot), Receiver (RF/antenna/jamming/spoofing), **Vehicle** (speed gauge, compass, trip and altitude for use on the move), Messages, Test and Host.
- **Device test:** a timed PASS / WARN / FAIL / INTERRUPTED assessment with a JSON report.
- **Evidence files:** an exact raw UBX capture, a JSONL snapshot log, the application log and the test report.
- **Clean exit:** every way a session ends releases the tty and completes the evidence files.
- **No hardware needed to try it:** a synthetic demo with simulated faults, and replay of saved captures.

## Wiki pages

| Page | For |
| --- | --- |
| [[Installation]] | Installing on Fedora, USB permissions, uninstalling |
| [[Getting Started]] | Your first session and device test |
| [[Using the App]] | Every page, the setup sidebar, evidence files, shortcuts |
| [[Vehicle Page]] | Speed, compass, trip and altitude for use on the move |
| [[Device Test Results]] | What PASS, WARN, FAIL and INTERRUPTED mean, check by check |
| [[Troubleshooting]] | Symptoms, likely causes and what to try next |
| [[FAQ]] | Common questions |
| [[Migrating from 1.x]] | How the old command-line options map to the app |
| [[Development]] | Running from a checkout, tests, CI, contributing |
| [[Release History]] | Releases and what changed |

The repository docs are the detailed reference: [user guide](https://github.com/PurpleSentinel/neo-m9n-ui/blob/main/docs/USER-GUIDE.md), [Fedora setup](https://github.com/PurpleSentinel/neo-m9n-ui/blob/main/docs/FEDORA.md), [troubleshooting](https://github.com/PurpleSentinel/neo-m9n-ui/blob/main/docs/TROUBLESHOOTING.md), [hardware](https://github.com/PurpleSentinel/neo-m9n-ui/blob/main/docs/HARDWARE.md), [protocol and data contract](https://github.com/PurpleSentinel/neo-m9n-ui/blob/main/docs/PROTOCOL.md), [validation](https://github.com/PurpleSentinel/neo-m9n-ui/blob/main/docs/VALIDATION.md), [architecture](https://github.com/PurpleSentinel/neo-m9n-ui/blob/main/ARCHITECTURE.md).
