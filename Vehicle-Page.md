# Vehicle Page

The **Vehicle** page (between Receiver and Messages) is built for reading at a glance on the move, for example on a laptop or tablet in a vehicle. It was added in [v2.0.1](https://github.com/PurpleSentinel/neo-m9n-ui/releases/tag/v2.0.1).

![Vehicle page](https://raw.githubusercontent.com/PurpleSentinel/neo-m9n-ui/main/docs/screenshots/vehicle.png)

## What it shows

| Instrument | Details |
| --- | --- |
| **Speed gauge** | Current speed over ground in large digits, on a green → amber → red gradient track. The scale steps up (0–60, 120, 180, 240, 300 km/h, or 0–40, 80, 120, 160, 200 mph) based on the trip's maximum, so it never pins. |
| **Compass** | North-up, with a chevron on the ring marking the **course over ground** and the direction in words (e.g. *ESE 107°*). Below about walking pace (1 m/s) GNSS course is meaningless, so it shows *Heading needs movement*. |
| **Distance** | Distance travelled this trip, in m/km or mi |
| **Average speed** | Distance ÷ moving time, so stops don't drag it down |
| **Max speed** | Highest speed reported this trip |
| **Moving time** | Time spent moving (m:ss or h:mm:ss) |
| **Altitude (MSL)** | Current altitude above mean sea level, over a gradient profile of the trip, in m or ft |

## Controls

- **km/h / mph**: switches every unit (km and m, or miles and feet). The choice is saved.
- **Mark** (blue button, or the **M** key): records where you are as a numbered point, for example a parking spot, a hazard or a survey point. A toast confirms *Mark 3 saved* with **Undo**. It needs a valid fix; otherwise the button is disabled and says why. Marks appear as numbered pins on the map, where the **Marks** list lets you copy, show, delete or add a note to each. See [[Map Page#marks]].
- **Reset Trip**: starts distance, speeds, moving time and the altitude profile again, and clears the track and marks. A new session also starts a new trip.
- **Fullscreen** (or **F11**): fills the screen; press again (or F11) to leave.
- **Export Track** (save button, or **Ctrl+E**): saves the trip's track as a **GPX** file for Google Earth, OsmAnd, QGIS, Strava and other mapping apps.
  - **Contents:** every valid position since the trip started, with height, GNSS time, speed and course, plus your marks as waypoints. A new segment starts after a gap of more than 10 s (a tunnel).
  - **Privacy:** the file contains your route. It is saved only where you choose and never sent anywhere.
  - **After Stop:** it still works, until the next session starts.
- **Night mode** (moon button): switches the app between light and dark with one tap. See [[Using the App#appearance-and-night-mode]].
- While a session runs and this page is showing, the app **keeps the screen from blanking**. It stops doing so when you switch page or stop the session.

## Layout

Everything is drawn to scale with the window:
- **Landscape:** the speed gauge is beside the compass and altitude chart, with the tiles in a row below.
- **Portrait or phone width:** the gauge is on top, the compass sits beside the altitude chart, and the tiles wrap two by two.
- **Large or fullscreen:** the tiles grow with the gauges.

Colours work in both the light and dark styles.

## When there's no fix

Without a valid, current fix the instruments dim and say **No Fix**, **Stale** or **Waiting**. The last speed is never shown as if it were live. Trip totals stay, because they describe what was already travelled.

## How the trip is measured

- The session core counts the great-circle distance between consecutive **valid, fresh** navigation epochs. It times each segment with the **receiver's GNSS time**, so it doesn't depend on the display refresh rate and is just as accurate when replaying a capture at full speed.
- **Parked:** segments below 0.5 m/s at both ends are skipped, so a stationary receiver's position wander isn't counted as travel.
- **Glitches:** a jump that would need more than 540 km/h is ignored.
- **Tunnels and gaps:** the straight line between the last fix before and the first fix after is counted.
- **Accuracy:** distances are as good as the fixes, a few metres each with a standalone receiver, and slightly short on tight bends sampled at 1 Hz. See the accuracy notes in the [[FAQ]].

The trip totals are also written to every snapshot in the JSONL log, as a `trip` object (see [PROTOCOL.md](https://github.com/PurpleSentinel/neo-m9n-ui/blob/main/docs/PROTOCOL.md)).

## Try it without hardware

In the setup sidebar choose **Source: Synthetic demo** and **Simulated fault: Moving vehicle**, then **Start**. The demo drives a 400 m loop at 11–90 km/h with a hill. It is labelled SYNTHETIC DEMO.

## Tips for in-vehicle use

- **Antenna:** put it where it can see the sky, such as a windscreen corner or the roof. A metal roof under a magnetic-mount antenna is ideal.
- **Power:** keep the laptop or tablet powered. The app inhibits screen blanking, but not your vehicle's power management.
- **Safety:** set it up before you drive, and don't operate it while driving.
