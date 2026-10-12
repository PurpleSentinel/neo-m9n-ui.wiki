# Troubleshooting

Start with the **Host** page, then run a **120-second outdoor device test**. If that's inconclusive, turn on *Debug logging*, the *Application log* and the *Raw RX capture* under Evidence Files and run it again.

| Symptom | Likely cause | Try |
| --- | --- | --- |
| Board powers on but isn't in `lsusb` | Charge-only cable, wrong connector, hub/power | A known **data** cable, direct to the host, the GNSS board's own USB port |
| In `lsusb` but no `/dev/ttyACM*` | Driver or enumeration | `journalctl -k -b`, `sudo modprobe cdc_acm` |
| *Permission denied* | No tty access | Host page → **Grant Access** commands, then replug ([USB access](Installation#usb-access)) |
| *Device or resource busy* | Another program holds the port | Host page → *Processes holding the port*; stop gpsd (`gpsd.service` **and** `gpsd.socket`) if it owns it |
| Several receivers, Automatic won't start | Ambiguous selection | Pick the receiver explicitly in the sidebar |
| No bytes at all | Wrong tty, USB output disabled, power | Host page evidence, another cable, the receiver's USB protocol config |
| Bytes but no valid frames | Wrong protocol or UART-bridge baud | Save a raw capture; native USB needs no baud setting |
| NMEA works, UBX polls unanswered | UBX disabled or unsupported on the port | Try a **Passive** session; check the receiver's USB protocol settings with vendor tools |
| Valid frames, no fix | Sky view, antenna, acquisition | Go outdoors, check the antenna, run longer. This is not proof of hardware failure |
| Bytes arrive but navigation is stale | Frozen epochs / stopped navigation engine | Inspect NAV-PVT epochs in a raw capture; check power-save configuration |
| Repeated checksum errors | Cable/power, competing reader, bridge setting | Check port owners, use a direct cable |
| Antenna OPEN / SHORT | Supervisor wiring, antenna type, or a real fault | Compare with the board schematic; passive antennas may not be supervised |
| Jamming state 2–3 / spoofing 2–3 | Receiver indication | Move away from noise sources; verify position independently |
| RF health WARN, "state 0" | Jamming monitor unknown/disabled on this receiver | Expected on many boards. Not a fault |
| Map page says "Maps need libshumate" | The map widget isn't installed | `sudo dnf install libshumate`, then restart the app |
| Offline isn't selectable | No offline map file chosen | Make one with `scripts/make-offline-map.sh <area>`, then Map storage → Offline map file → Choose… |
| "Outside offline map" | You're beyond the file's region | Make a map for that area too (one file at a time) |
| Online map stays blank | No internet, or a firewall blocks `tile.openstreetmap.org` | Check the connection, or use an offline map |
| System Clock amber or red (Host page) | No time sync: offline vehicle PC, NTP off, flat RTC battery | Settings → System → Date & Time → *Automatic Date & Time*, or `sudo timedatectl set-ntp true`; check with `timedatectl` / `chronyc tracking`. Evidence timestamps from that session are off by the amount shown |
| Disconnect banner | Unplug, flaky cable/hub, power dip | Check kernel logs, replug, start a new session |

## Collecting evidence for a bug report

1. On the **Host** page, choose **Save as JSON**.
2. In the setup sidebar, set *Mode: Device test* and *Duration: 120*. Under Evidence Files, turn on the raw capture, JSONL log, application log, test report and debug logging.
3. Choose **Run Device Test**. The files share one timestamp, for example `m9n-20261011-120000.ubx` / `.jsonl` / `.log` / `-report.json`.
4. [Open an issue](https://github.com/PurpleSentinel/neo-m9n-ui/issues/new) with:
   - your board and firmware
   - what you did
   - what you expected and what happened
   - the report or Host JSON

**Raw captures and debug logs contain your precise location and receiver identifiers.** Review them before attaching.

Don't disable SELinux to fix serial access, and don't run the app as root. The full table is in [docs/TROUBLESHOOTING.md](https://github.com/PurpleSentinel/neo-m9n-ui/blob/main/docs/TROUBLESHOOTING.md).
