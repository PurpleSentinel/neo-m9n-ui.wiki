# Installation

## Requirements

- **Linux.** Fedora 40 or newer is the target; other distributions with GTK ≥ 4.12, libadwaita ≥ 1.5 and PyGObject ≥ 3.46 should also work.
- **Python 3.10+.**
- **The `cdc_acm` kernel driver** (standard in Fedora), which exposes the receiver as `/dev/ttyACM0`.
- **Hardware:** a u-blox NEO-M9N board, a **USB data cable** and a suitable antenna. See [[Getting Started]].

There are no pip packages to install: serial I/O uses only the Python standard library.

## Fedora Workstation / Server

```bash
sudo dnf install python3 python3-gobject gobject-introspection gtk4 libadwaita libshumate
git clone https://github.com/PurpleSentinel/neo-m9n-ui.git
cd neo-m9n-ui
python3 scripts/install-user.py
```

Open **NEO-M9N Monitor** from Activities, or run `~/.local/bin/m9n`.

- **`gobject-introspection` is needed.** It provides the cairo typelib, which `python3-gobject` doesn't pull in by itself.
- **Optional host tools.** `usbutils`, `util-linux` and `psmisc` let the Host page show `lsusb` and `fuser` output. `bash scripts/install-fedora.sh` installs everything, including these, in one step.
- **Updating.** Run `git pull`, then `python3 scripts/install-user.py` again. The installer replaces the old copy and also removes a 1.x `neo-m9n-cli` install.
- **Running without installing.** Use `python3 -m m9n` from the checkout.
- **Starting `m9n` from a terminal.** You may need `export PATH="$HOME/.local/bin:$PATH"` in `~/.bashrc`.

If a dependency is missing or too old, the app says so at startup and prints the `dnf` command to fix it.

## From the release wheel

Each [release](https://github.com/PurpleSentinel/neo-m9n-ui/releases) has a wheel attached. The virtual environment must be able to see the system PyGObject:

```bash
python3 -m venv --system-site-packages ~/.venvs/m9n
~/.venvs/m9n/bin/pip uninstall -y neo-m9n-cli   # Only if you installed a 2.x wheel (old package name)
~/.venvs/m9n/bin/pip install --no-deps neo_m9n_monitor-3.0.0-py3-none-any.whl
~/.venvs/m9n/bin/m9n
```

A pip install gives you the `m9n` command but no desktop entry; use `scripts/install-user.py` for that. Don't `sudo pip install` into Fedora's system Python.

## USB access

### Desktop users

Open the **Host** page. If it reports that read/write access is denied, it shows these commands to copy (the app never runs privileged commands itself):

```bash
echo 'SUBSYSTEM=="tty", ATTRS{idVendor}=="1546", TAG+="uaccess", ENV{ID_MM_DEVICE_IGNORE}="1"' | sudo tee /etc/udev/rules.d/70-ublox-gnss.rules
sudo udevadm control --reload-rules
```

Unplug and reconnect the receiver, then press **Refresh** on the Host page. The rule:
- gives the active desktop user access to u-blox (USB vendor ID `1546`) ttys
- tells ModemManager to leave them alone

### SSH / headless users

`uaccess` only applies to the active local seat. Check which group owns the tty and join that group:

```bash
stat -c '%A %U %G %n' /dev/ttyACM0
sudo usermod -aG dialout "$USER"   # use the group shown above, then log out and back in
```

Don't `chmod 666` the device, and don't run the app as root.

## Fedora Atomic (Silverblue, Kinoite, …)

Layer the runtime with `rpm-ostree install python3-gobject gobject-introspection gtk4 libadwaita` (or use a toolbox that has them and can see the tty), then use the user installer or `python3 -m m9n`. udev rules belong on the host. Flatpak packaging is tracked in [#31](https://github.com/PurpleSentinel/neo-m9n-ui/issues/31).

## Uninstalling

```bash
python3 scripts/install-user.py --uninstall
```

This removes the app, launcher, desktop entry, metadata and icons. It leaves your settings (`~/.config/neo-m9n`) and evidence files in place. If you installed the udev rule, remove `/etc/udev/rules.d/70-ublox-gnss.rules` and reload the rules separately.

Full details: [docs/FEDORA.md](https://github.com/PurpleSentinel/neo-m9n-ui/blob/main/docs/FEDORA.md).
