# Getting Started

## 1. Connect the receiver

- **Use the board's own USB connector, not a microcontroller's.** A Qwiic link to a RedBoard does not expose the receiver to the host as a tty.
- **Use a USB *data* cable.** A power LED only proves power: a charge-only cable lights the board but never enumerates.
- **Connect directly**, without a hub, for the first test.
- **Fit the right antenna** and give it an open view of the sky. Indoors you may get valid frames but no fix.
- **SparkFun MicroMod Function Board:** also power its Main Board.

See [hardware notes](https://github.com/PurpleSentinel/neo-m9n-ui/blob/main/docs/HARDWARE.md) for board variants.

## 2. Check the host

Open **NEO-M9N Monitor** and go to the **Host** page. It should show:
- the u-blox receiver under *USB Serial Devices* (for example `/dev/ttyACM0`)
- *Read/write access: yes*
- the `cdc_acm` driver loaded
- no other process holding the port

If access is denied, follow the **Grant Access** commands shown on the page (see [USB access](Installation#usb-access)).

![Host page](https://raw.githubusercontent.com/PurpleSentinel/neo-m9n-ui/main/docs/screenshots/host.png)

## 3. Watch live data

Open the setup sidebar (**F9**) and keep these settings:
- **Source:** USB receiver
- **Receiver:** Automatic

Then press **Start** (**F5**).
- **Dashboard:** shows *Waiting for Navigation*, then *No Fix* or *Valid Fix*.
- **Satellites:** fills in as the receiver tracks satellites.
- **Receiver:** shows RF and antenna status.

Automatic selection picks the single u-blox receiver (USB vendor ID `1546`). If several are connected it refuses to guess, so pick one from the list.

## 4. Run a device test

Press **Run Device Test** (**Ctrl+T**). It observes the receiver for 60 seconds (change this under *Duration*) and gives a PASS / WARN / FAIL / INTERRUPTED result, with a detail line for every check. Run it outdoors for best results. See [[Device Test Results]].

![Device test result](https://raw.githubusercontent.com/PurpleSentinel/neo-m9n-ui/main/docs/screenshots/test.png)

## 5. Keep evidence (optional)

The setup sidebar's **Evidence Files** section can save:
- a raw RX capture
- a JSONL snapshot log
- the application log
- the test report

By default they go to `Documents/NEO-M9N` with timestamped names. **They contain your precise location and receiver identifiers**, so review them before sharing.

## No hardware? Try the demo

Set **Source** to *Synthetic demo*. You can add a simulated fault (no fix, RF alarm, corrupt frames, frozen epochs or a silent receiver), or pick *Moving vehicle* to drive a loop and try the [[Vehicle Page]]. Or set it to *Replay capture* and open a saved `.ubx` file. Demo and replay data are always labelled with a banner.

To exercise the real serial code path without a receiver, run:

```bash
python3 scripts/simulate-device.py --fault no-fix
```

Then enter the printed `/dev/pts/…` path under **Receiver: Other path…**.
