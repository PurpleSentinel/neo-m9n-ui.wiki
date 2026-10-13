# FAQ

**Does the app connect to the internet?**
Not unless you ask it to. The only network use is the Map page's **Online** mode (OpenStreetMap), which you switch on after a notice explaining what is shared:
- **Sent:** your IP address, and which map tiles you view (zoomed in, roughly where you are).
- **Never sent:** coordinates, your track, receiver identifiers or evidence files.

**Off** (the default) and **Offline** make no network requests at all. See [[Map Page#privacy]].

**Can I have a map in a vehicle with no internet?**
Yes: make an **offline map file** at home with `scripts/make-offline-map.sh <area>`, then choose it on the Map page and select **Offline**. You don't need to run a server or have an account. OpenStreetMap's own tile servers don't allow offline use, which is why the app makes the map from OSM's data instead. See [[Map Page#offline-map-files]].

**Does the app change my receiver's configuration?**
No. It only sends empty-payload UBX *poll* requests (MON-VER, NAV-PVT, NAV-SAT, NAV-STATUS, MON-RF). It never sends configuration, reset or flash commands. **Passive** mode sends nothing at all.

**Does it work with other u-blox receivers?**
Only the NEO-M9N is tested. Automatic selection matches any u-blox USB device (vendor ID `1546`), and the decoding is standard UBX/NMEA, so other u-blox receivers that answer the same messages may show useful live data. The device test, however, checks that MON-VER reports **NEO-M9N**. Any other model gets a FAIL on *Device identity*.

**Windows or macOS?**
No. It uses Linux termios, udev and `/dev/ttyACM*`. Fedora 40+ is the target, and other recent Linux distributions with GTK 4.12+ and libadwaita 1.5+ should work.

**Can I still script it like the 1.x CLI?**
Not through exit codes or stdout. Machine-readable evidence is written to files instead: the test report JSON (which keeps `exit_code`), the JSONL snapshot log and the raw capture. The session core (`m9n.controller.SessionController`) has no GTK dependency, if you want to build a headless front end. See [[Migrating from 1.x]].

**Where are my files?**
- **Settings:** `~/.config/neo-m9n/settings.json`.
- **Evidence files:** `Documents/NEO-M9N` by default, or the folder you choose in the sidebar.

**Why does my device test say WARN for RF health?**
Usually the jamming monitor reports state 0 ("unknown or disabled"). Unknown is never treated as healthy, so the test reports WARN. The Receiver page explains when this applies.

**Why no fix indoors?**
GNSS needs sky view. Valid frames with no fix point to reception, not to broken hardware. Test outdoors, and allow a few minutes for a cold start.

**Does the refresh interval change the receiver's rate?**
No. It only controls how often snapshots are taken and shown. Every incoming frame is still processed.

**Is it safe to run while gpsd is installed?**
Yes. The Host page shows whether gpsd or ModemManager is active and whether anything holds the port. The app takes an exclusive lock on the tty, but it can't evict a process that already had the port open.

**Can I use it as a speedometer or trip computer in a vehicle?**
Yes. The [[Vehicle Page]] shows speed, heading, distance, average and maximum speed, moving time and altitude in large instruments, with fullscreen (F11), and it keeps the screen on. GNSS speed and distance are accurate to the receiver's fix quality. This is a diagnostic tool, not a certified instrument, so don't rely on it for legal speed limits.

**Can it show an Ordnance Survey grid reference, or UTM?**
Yes. Choose **Main Menu → Coordinate Format**. *British National Grid* gives a 10-figure reference (and a 6-figure short form) for Great Britain and the Isle of Man, accurate to about 5 m: fine for finding a place, but not survey grade. Degrees and minutes, degrees-minutes-seconds and UTM are there too. Logs and GPX exports always stay in decimal WGS 84. See [[Using the App#coordinate-format]].

**Is there a Flatpak?**
Not yet. It's tracked in [#31](https://github.com/PurpleSentinel/neo-m9n-ui/issues/31).
