# Using the App

The window has a **session setup sidebar** (**F9**) and eight pages. A *session* reads from one source until:
- you stop it
- its duration ends
- the receiver disconnects

Only one session runs at a time. Launching the app again brings the existing window forward, so two copies never compete for the receiver.

Pages adapt to the space they get:
- **Dashboard, Receiver, Test and Host** lay their groups out in up to three columns, and one column at phone width. Hiding the sidebar widens the page, so it can gain a column.
- **Satellites:** the sky plot sits beside the table when both fit, and grows on large screens.

## Keyboard shortcuts

| Keys | Action |
| --- | --- |
| F5 | Start or stop the session |
| Ctrl+T | Run a device test |
| F9 | Show or hide session setup |
| Ctrl+E | Export the track as GPX |
| M | Mark the position (not while typing in a text field) |
| F11 | Fullscreen |
| Ctrl+? | Keyboard shortcuts |
| Ctrl+Q | Quit (asks first while a session runs) |

## Appearance and night mode

**Main Menu → Appearance** has four choices:
- **Follow System** (default)
- **Light**
- **Dark**
- **Automatic by Sun:** dark from civil dusk to civil dawn at the receiver's position. It checks once a minute using GNSS time, with a little hysteresis so it doesn't flicker at dusk.

The moon button on the Vehicle and Map pages is a one-tap **night mode**: it switches between light and dark, and leaves *Automatic by Sun* if that was on. The choice is saved. Everything the app draws, including offline maps, follows the appearance. Online OpenStreetMap squares stay light.

## Coordinate format

**Main Menu → Coordinate Format**, or the **⋮** button on the Dashboard's Position group (which shows an example of each), chooses how positions are shown:

| Format | Example |
| --- | --- |
| **Decimal Degrees** (default) | 54.1667070° N, 4.4503420° W |
| **Degrees and Minutes** | 54° 10.002′ N, 4° 27.021′ W |
| **Degrees, Minutes, Seconds** | 54° 10′ 00.1″ N, 4° 27′ 01.2″ W |
| **British National Grid** | SC 40131 77319, short form SC 401 773 |
| **UTM** | 30U 405314 6003041 |

It applies to the Dashboard and the Marks list, and **Copy coordinates** copies the text as shown. The British National Grid covers Great Britain and the Isle of Man and is **approximate (±5 m)**. UTM includes the Norway and Svalbard zones. Logs, JSONL, reports and GPX files always keep decimal WGS 84. The choice is saved.

## Pages

| Page | What it shows |
| --- | --- |
| **Dashboard** | Fix status (Valid Fix / No Fix / Stale Navigation / Waiting), active issues, position, altitude, accuracy, speed, course, DOP, GNSS UTC, sample and epoch age, **Sun** (sunrise, sunset, day length, civil twilight and sun elevation for the receiver's position, in the computer's time zone, calculated with no network), firmware identity, stream counters. Positions in your [coordinate format](#coordinate-format). Copy coordinates or the whole snapshot as JSON. |
| **Satellites** | Every NAV-SAT satellite: constellation, SV, C/N0, elevation, azimuth, used in solution, signal quality, health. Sortable by any column; sky plot with used satellites filled in. |
| **Receiver** | MON-RF antenna status and power, jamming state, CW suppression, noise, AGC, POST. NAV-STATUS TTFF, uptime and spoofing indication. Freshness of every diagnostic message; unanswered and rejected polls; the computer clock's offset from GNSS time. |
| **Vehicle** | Speed gauge, course-over-ground compass, distance, average and max speed, moving time and an altitude profile, in large instruments for use on the move. See [[Vehicle Page]]. |
| **Map** | Live position (an arrow when moving), accuracy circle and the trip's track, following you. Off (grid, default), Offline (a local map file, no internet) or Online (OpenStreetMap, opt-in). See [[Map Page]]. |
| **Messages** | Receiver INF/TXT notices and parser errors, and the application log (with debug: RX/TX hex). Filter by level, search, copy, save. |
| **Test** | Device test progress, then the report with every check. Save or copy the JSON. |
| **Host** | Read-only host checks: selected port, access, `cdc_acm`, port owners, gpsd, ModemManager, USB serial devices, raw `lsusb` / `udevadm` / `fuser` / `systemctl` output. **System Clock:** how far the computer's clock is from GNSS time during a session (*in step (±0.2 s)*, *1.3 s fast*, *42 s slow*; green under 0.5 s, amber up to 5 s, red beyond), so you know how far to trust log timestamps. Save as JSON. Never opens the receiver's tty and never changes the clock. |

![Satellites page](https://raw.githubusercontent.com/PurpleSentinel/neo-m9n-ui/main/docs/screenshots/satellites.png)

![Receiver page](https://raw.githubusercontent.com/PurpleSentinel/neo-m9n-ui/main/docs/screenshots/receiver.png)

Values the receiver hasn't provided read *unknown*; they're never guessed.

## Session setup

| Setting | Notes |
| --- | --- |
| **Source** | USB receiver, Synthetic demo (with an optional simulated fault, or *Moving vehicle* to drive a loop) or Replay capture |
| **Receiver** | *Automatic*, a discovered device (listed by its stable `/dev/serial/by-id/` name), or *Other path…* |
| **Mode / Duration** | *Watch* (0 = until stopped) or *Device test* (seconds observed, default 60) |
| **Baud rate** | Only matters for a USB-to-UART adapter; native USB needs none |
| **Passive** | Listen only: send no diagnostic polls |
| **Refresh interval** | Seconds between snapshots (default 1). This is not the receiver's measurement rate. |
| **Stale after** | Navigation counts as stale when nothing new, or no advancing epoch, arrives for this long (default 5 s) |

Invalid settings are marked on their row, and **Start** stays disabled until they're fixed. Settings are saved to `~/.config/neo-m9n/settings.json`.

## Evidence files

| File | Name | Behaviour |
| --- | --- | --- |
| Raw RX capture | `m9n-YYYYmmdd-HHMMSS.ubx` | Exact received bytes; never overwritten; USB source only; replayable |
| JSONL snapshot log | `….jsonl` | One JSON snapshot per refresh plus the final snapshot or test report |
| Application log | `….log` | The app's log; add *Debug logging* for RX/TX hex and decoded messages |
| Test report | `…-report.json` | Final report of a device test |

Files go to the chosen folder (default `Documents/NEO-M9N`) with one shared timestamp per session. The save button on a row pins that output to a specific file instead, for example to keep appending to one JSONL log. The formats are described in [PROTOCOL.md](https://github.com/PurpleSentinel/neo-m9n-ui/blob/main/docs/PROTOCOL.md).

## Ending a session

All of these end a session the same way:
- **Stop**, closing the window or **Ctrl+Q**
- SIGINT, SIGTERM or SIGHUP
- an unexpected error
- unplugging the receiver

In each case the app releases the tty, finishes the report (a running test becomes INTERRUPTED) and closes every evidence file. Suspend and logout are inhibited while a session runs. After an unplug a banner says so. Reconnect and start a new session; there is no automatic reconnect.

Full reference: [docs/USER-GUIDE.md](https://github.com/PurpleSentinel/neo-m9n-ui/blob/main/docs/USER-GUIDE.md).
