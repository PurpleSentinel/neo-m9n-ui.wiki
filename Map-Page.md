# Map Page

The **Map** page (between Vehicle and Messages) shows where you are and where you've been. It was added in [v3.0.0](https://github.com/PurpleSentinel/neo-m9n-ui/releases/tag/v3.0.0).

![Map page with an offline map](https://raw.githubusercontent.com/PurpleSentinel/neo-m9n-ui/main/docs/screenshots/map.png)

## What it shows

- **Position marker:** an orange arrow pointing along your course when moving, a blue dot when stationary.
- **Accuracy circle:** the receiver's own estimate of its horizontal accuracy (the ~2–5 m you see on the Dashboard).
- **Track:** this trip's path, coloured by speed (green slow, red fast). **Reset Trip** on the Vehicle page, or starting a new session, clears it.
- **Marks:** numbered magenta pins for the positions you marked. See [Marks](#marks) below.
- **Follow mode:** the map keeps you centred. Pan it and it stops following; the **Re-centre** button (bottom right) brings it back.
- **Honest states:** without a valid, current fix the marker dims and the page says **No Fix**, **Stale** or **Waiting**.
- **Controls:** a scale bar, zoom buttons, **Export Track** (GPX; hidden at phone width, so use the Vehicle page or Ctrl+E; see [[Vehicle Page]]), **Night mode** (moon button; offline maps switch to their dark style) and **Fullscreen** (F11). The screen is kept on while a session runs on this page.

## Marks

**Mark** (the blue button floating over the map, the same button on the Vehicle page, or the **M** key) records where you are as a numbered point. One tap is enough on the move; a note can be added later.
- **Recorded:** number, GNSS time, latitude, longitude, height and the accuracy estimate.
- **Undo:** the *Mark 3 saved* toast has **Undo** for a mistaken tap.
- **Marks list** (the bookmark button beside Mark): newest first, with **Copy coordinates**, **Show on map** (the map stops following until Re-centre), **Delete** (with Undo) and a **note** field. A deleted mark's number is never reused.
- **No fix:** the button is disabled and its tooltip says *Needs a position fix*.
- **Kept until** Reset Trip or the next session. After Stop they stay and are exported with the track as GPX waypoints (*Mark 1*, *Mark 2*…, the note as the description). With the JSONL log on, each change is recorded there too.
- **Privacy:** marks stay in memory and in files you choose to write; nothing is sent.

## Map modes

| Mode | Network | You see |
| --- | --- | --- |
| **Off** (default) | None | Your track on a coordinate grid |
| **Offline** | None | A real map from an offline map file you made |
| **Online** | OpenStreetMap, after you agree | A live OpenStreetMap map |

## Offline map files

The way to get a real map in a vehicle without internet. You make a file for your region once, at home; the app reads it locally and never goes online for it.

1. **Make the file:** from the checkout, run:
   ```bash
   scripts/make-offline-map.sh isle-of-man      # quick to try
   scripts/make-offline-map.sh great-britain    # or wales, scotland, england, …
   ```
   - **What it is:** a free converter (Planetiler) that turns OpenStreetMap's *data* for the area into a map file. It runs in a Podman container (included in Fedora Workstation; otherwise `sudo dnf install podman`). You don't need a server or an account.
   - **What it contacts:** before starting, it lists every site it will contact and asks you to confirm: the container registry and the data download sites (Geofabrik, osmdata.openstreetmap.de, Natural Earth, GitHub). They see your IP address and the area you chose.
   - **Size and time:** a county or small country takes minutes. Great Britain takes longer and needs several GB of free memory and 10–20 GB of free disk while building. The finished file is much smaller.
   - **Progress:** short steps on screen; Planetiler's full output goes to `~/.cache/neo-m9n/offline-map-build/planetiler.log`, and a failed build shows its end.
   - **Options:** `--dry-run` shows the plan and downloads nothing. `--list` explains area names. `--keep-downloads` makes rebuilds faster. `--verbose` shows Planetiler's full output.
   - **Output:** the file goes to `Documents/NEO-M9N/maps/<area>.mbtiles`.
2. **Choose it:** on the Map page, open **Map storage** (the disk button), then **Offline map file → Choose…**.
3. **Use it:** select **Offline**. The page shows *Offline: <name>, data <date>*.

**What you get:**
- **Detail:** roads with names, places, water, parks and buildings, in light or dark to match the app, sharp at any zoom.
- **Outside the file's region:** you get the grid and *Outside offline map*.
- **Updates:** re-run the script when you want newer roads.
- **Supported files:** vector MBTiles files in the OpenMapTiles schema, the kind the script makes.

## Online maps (OpenStreetMap)

Choosing **Online** the first time shows a notice; nothing changes unless you accept. While online the page says *Online: OpenStreetMap* and shows "© OpenStreetMap contributors".

- **Only what's on screen:** tiles are requested only for the area in view, only while the Map page is showing. Nothing is fetched in the background or in advance.
- **Cache:** viewed tiles are cached in `~/.cache/neo-m9n/tiles` so they aren't downloaded again, honouring OpenStreetMap's caching rules. **Map storage** shows the size, sets a limit (default 200 MB) and has **Clear Map Cache**.
- **No offline use of OSM tiles:** OpenStreetMap doesn't allow its tiles to be saved for offline use or downloaded in advance, so the cache is only used while online. Use an offline map file for that.

## Privacy

- **Off and Offline:** make **no network requests**. Automated tests prove it.
- **Online sends** to OpenStreetMap's tile servers (run by the OpenStreetMap Foundation, and any content delivery network they use): your **IP address**, **which tiles you view** (zoomed in, that is roughly where you are), when, and the app's name.
- **Never sent:** coordinates as numbers, your track, receiver identifiers, evidence files or host diagnostics.
- **Local traces:** the online cache and your offline map files are stored on your computer and show which areas you viewed or prepared. **Clear Map Cache** empties the cache; delete map files you no longer need.
- **Uninstalling:** `install-user.py --uninstall` leaves your settings, cache and maps in place, and says where they are.

## If the map widget is missing

Maps use libshumate, GNOME's map widget: `sudo dnf install libshumate`. Without it the page still draws your track on a grid and tells you how to install it.
