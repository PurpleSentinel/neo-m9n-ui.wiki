# Release History

## [v3.1.5](https://github.com/PurpleSentinel/neo-m9n-ui/releases/tag/v3.1.5): 2026-10-13

- **Coordinate formats** (#58): show positions in decimal degrees, degrees and minutes, degrees-minutes-seconds, **British National Grid** (Great Britain and the Isle of Man, approximate ±5 m) or **UTM**. Choose from **Main Menu → Coordinate Format** or the ⋮ button on the Dashboard's Position group. See [[Using the App#coordinate-format]].
  - **Where:** the Dashboard and the Marks list. Copy coordinates copies the text as shown.
  - **Unchanged:** logs, JSONL, reports and GPX keep decimal WGS 84.

## [v3.1.4](https://github.com/PurpleSentinel/neo-m9n-ui/releases/tag/v3.1.4): 2026-10-13

- **Mark position** (#56): the **Mark** button (Vehicle page and over the Map) or the **M** key records where you are as a numbered point, with **Undo**. See [[Map Page#marks]].
  - **Map:** numbered pins, and a **Marks** list to copy, show, delete or add a note to each mark.
  - **Export:** GPX waypoints with the track, and `mark` records in the JSONL log.
  - **Clearing:** Reset Trip or a new session.
- **Vehicle page at phone width:** narrower margins and unit buttons make room for Mark.

## [v3.1.3](https://github.com/PurpleSentinel/neo-m9n-ui/releases/tag/v3.1.3): 2026-10-13

- **Clock check** (#59): the Host page's **System Clock** group, and a row on the Receiver page, show how far the computer's clock is from GNSS time, e.g. *in step (±0.2 s)* or *42 s fast*. Green under 0.5 s, amber up to 5 s, red beyond. See [[Troubleshooting]] for fixing it.
  - **Read-only:** the app never changes the clock.
- **Evidence:** `host_clock` in snapshots and JSONL, and an informational *Host clock* check in device test reports. See [[Device Test Results]].
- **Demo:** follows the computer's clock, with new *clock fast* and *clock slow* faults.

## [v3.1.2](https://github.com/PurpleSentinel/neo-m9n-ui/releases/tag/v3.1.2): 2026-10-12

- **Export Track** (#55): save the trip's track as a GPX file from the Vehicle or Map page, or with Ctrl+E. See [[Vehicle Page]].
  - **Contents:** height, GNSS time, speed and course, with a new segment after gaps.
  - **Privacy:** written only where you choose and never sent anywhere.
- **At phone width:** the Vehicle page hides its fullscreen button (F11 still works), and the Map page hides Export Track.

## [v3.1.1](https://github.com/PurpleSentinel/neo-m9n-ui/releases/tag/v3.1.1): 2026-10-12

- **Night mode** (#61): a moon button on the Vehicle and Map pages switches the app between light and dark. See [[Using the App#appearance-and-night-mode]].
- **Main Menu → Appearance:** Follow System, Light, Dark, or **Automatic by Sun** (dark from civil dusk to dawn at the receiver's position).
- **Map toolbar** fits at phone width while the Online indicator shows.

## [v3.1.0](https://github.com/PurpleSentinel/neo-m9n-ui/releases/tag/v3.1.0): 2026-10-12

- **Sun** on the Dashboard (#60): sunrise, sunset, day length, civil twilight and the sun's elevation now, for the receiver's position.
  - **Time zone and date:** times are in the computer's time zone and use the GNSS date.
  - **Polar regions:** polar day and night are explained.
  - **No network:** they are calculated in the app.

## [v3.0.1](https://github.com/PurpleSentinel/neo-m9n-ui/releases/tag/v3.0.1): 2026-10-12

- `scripts/make-offline-map.sh` keeps its summary on screen (#52). It shows short progress steps, and Planetiler's full output goes to `~/.cache/neo-m9n/offline-map-build/planetiler.log`. A failed build shows the end of the log. `--verbose` shows everything. With no area, it says so.
- User guide: **Reset Trip** is on the Vehicle page (#51).

## [v3.0.0](https://github.com/PurpleSentinel/neo-m9n-ui/releases/tag/v3.0.0): 2026-10-11

Maps. See [[Map Page]].

- **Map** page (#45): your live position, accuracy circle and track, following you. Three modes:
  - **Off** (default): a grid, no network.
  - **Offline**: a local map file, no network.
  - **Online**: OpenStreetMap, after a privacy notice. Tiles are fetched only for the visible area, cached under OSM's tile policy, and never used offline.
- **Offline map files** (#46): `scripts/make-offline-map.sh` builds a region's map at home from OpenStreetMap data, using Podman and Planetiler. The app draws it with its own light and dark style.
- **Privacy:** the app makes no network connections unless you switch the map to Online.
- **Package renamed** from `neo-m9n-cli` to `neo-m9n-monitor` (#43).

## [v2.0.1](https://github.com/PurpleSentinel/neo-m9n-ui/releases/tag/v2.0.1): 2026-10-11

Adds the **Vehicle** page (#40). See [[Vehicle Page]].

- Large, colourful instruments that scale from phone width to fullscreen: a speed gauge, a course-over-ground compass, an altitude profile, and distance / average speed / max speed / moving-time tiles.
- km/h or mph, **Reset Trip**, **Fullscreen** (F11). The screen is kept awake while a session runs on the page.
- Trip statistics are computed by the session core from every navigation epoch, using GNSS time. Snapshots and the JSONL log gain a `trip` object.
- A *Moving vehicle* demo scenario.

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
