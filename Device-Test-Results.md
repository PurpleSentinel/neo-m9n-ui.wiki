# Device Test Results

A device test observes the receiver for a set time (60 s by default; 120 s outdoors is a good diagnostic run). It then assesses the latest navigation, plus the integrity and error evidence collected during the session.

| Result | Meaning |
| --- | --- |
| **PASS** | Valid recent communication and an advancing position fix, a confirmed NEO-M9N model, diagnostic responses, and no observed integrity or error warnings |
| **WARN** | Communication and navigation work, but fix, identity or diagnostic evidence is incomplete, or RF or integrity warnings were observed |
| **FAIL** | No usable navigation or communication, stale or frozen navigation, an unexpected model, a receiver error, a disconnect or a local I/O failure |
| **INTERRUPTED** | The test was cancelled, or the app was closed or signalled, before its duration elapsed |

## Checks

| Check | Looks at |
| --- | --- |
| Communication | Bytes and valid UBX/NMEA frames received |
| Device identity | The receiver's own MON-VER model (a USB vendor ID is not proof of model) |
| Navigation | NAV-PVT/NMEA recency and whether epochs advance |
| Position fix | A valid, current fix (WARN, not FAIL, when there is none) |
| Protocol integrity | Corrupt, truncated, oversized or undecodable frames |
| NAV-SAT / MON-RF / NAV-STATUS | Whether each diagnostic poll was answered recently |
| RF health | Antenna supervisor and jamming alarms in recent MON-RF, and the NAV-STATUS spoofing indication; WARN if the monitor is unavailable or reports state 0 |
| Receiver errors | Error messages the receiver sent during the session (FAIL if any) |
| USB transport | Present on FAIL if the device disconnected or I/O failed mid-test |
| Host clock | How far the computer's clock was from GNSS time (PASS under 0.5 s, else WARN). Informational: records how far to trust the evidence timestamps, and doesn't change the result |

## Reading a WARN or FAIL

- **No fix is not proof of broken hardware.** Indoor reception, antenna placement, initial acquisition and receiver configuration can all prevent a fix. Move outdoors and run longer.
- **RF health WARN with "jamming state 0":** many boards report the jamming monitor as unknown or disabled. The test reports this as WARN rather than PASS, and the Receiver page explains it.
- **Antenna OPEN/SHORT** depends on how the board wires the antenna supervisor. Compare it with the board's schematic before blaming the antenna.
- **The spoofing detector and RF values are indications,** not certification.
- **An unanswered diagnostic message is reported as unknown,** never as healthy.

## The report

The report is JSON (`schema_version: 1`) with:
- the status and each check's result and detail
- per-message response ages
- frame counts
- poll timeout counts
- current issues

It also includes `exit_code` (0 PASS, 2 WARN, 1 FAIL, 130 INTERRUPTED), as the 1.x CLI used to return. It is never lost: if no report file was configured, or writing failed, **Save Report…** writes it on demand, and **Copy report JSON** always works. If the JSONL log is on, the report is appended to it as well.

See [[Troubleshooting]] for what to do next.
