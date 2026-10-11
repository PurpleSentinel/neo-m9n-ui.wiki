# FAQ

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

**Is there a Flatpak?**
Not yet. It's tracked in [#31](https://github.com/PurpleSentinel/neo-m9n-ui/issues/31).
