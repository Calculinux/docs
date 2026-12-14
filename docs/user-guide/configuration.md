# System Configuration

`pico-config` is a small-screen ncurses setup tool for the settings stored in
`/etc` and `/etc/default`. It fits the PicoCalc display (about 40×20 with the
unifont, 53×26 with the default cruft font); run it on the LCD console or over
SSH.

```shell
sudo pico-config
```

`calculinux-config` and `ccfg` are kept as aliases, so older notes still work.

## Menus

| Section | Actions |
|---------|---------|
| Hardware / Overlays | Toggle `/etc/device-tree-overlays.conf` (reboot to apply) |
| Hardware / LEDs | Lyra LED, keyboard backlight and LCD brightness via `/etc/default/leds` |
| Hardware / USB | Edit `/etc/default/usb-gadget-network` and restart the service |
| Console | Font (`default`, `miniwi`, `unifont`) and backend (`cruft`, `kernel`) |
| System | Hostname, passwords, **time zone**, known services |
| WiFi | Launches [`uwific`](wifi.md) |
| Feeds | Switches both the package and the update feed (see [Feeds](#feeds)) |
| Updates | [`cup`](updates.md) install / reconcile / status |

## Time zone

Use **System → Timezone**: pick the region, then the zone. The picker reads
the zones from `/usr/share/zoneinfo` and calls `timedatectl set-timezone`,
which updates `/etc/localtime`; it also writes `/etc/timezone` so tools that
read that compatibility file agree with systemd.

From a shell you can do the same by hand:

```shell
# List the available zones
timedatectl list-timezones

# Pick one and apply it (this updates /etc/localtime only)
sudo timedatectl set-timezone Europe/Berlin

# Keep the compatibility file in sync, as the picker does
echo Europe/Berlin | sudo tee /etc/timezone

# Verify the zone, the NTP service and clock synchronisation
timedatectl
```

`/etc/localtime` is the file systemd and most software read. `/etc/timezone`
is a compatibility file for the tools that still use it.

## Clock and NTP

The image ships the full `tzdata` set and `systemd-timesyncd`. Once the
network is up, time syncs automatically; `timedatectl` reports
`NTP service: active` and `System clock synchronized: yes`. If there is no
network, set the clock manually:

```shell
sudo date -s "2026-12-13 14:30:00"
```

### Hardware clock (RTC)

The PicoCalc carries a DS3231 RTC chip on the Lyra I2C bus, enabled with
the `ds3231-rtc` device-tree overlay. When it is active, the kernel binds it
as `rtc0` and restores the clock from it during boot — before the network is
up — so `dmesg` shows something like:

```text
rtc-ds1307 2-0068: registered as rtc0
rtc-ds1307 2-0068: setting system clock to 2026-12-13T23:15:08 UTC
```

`timedatectl` reports the hardware clock as `RTC time` and keeps it in UTC
(`RTC in local TZ: no`), so changing the time zone does not touch it.

The system clock is written back to the RTC by `hwclock-save`: ten minutes
after boot, then once a day, and again at shutdown. Without the `ds3231-rtc`
overlay there is no `/dev/rtc0` and the unit does nothing.

The write uses UTC (`--utc`) to match `RTC in local TZ: no`, and it keeps no
drift-correction file: `/etc/adjtime` would be a pointless write into the
overlay on a read-only root filesystem, and the network supplies the accuracy
anyway. Check it with `systemctl status hwclock-save.timer` and
`journalctl -u hwclock-save`.

To enable the overlay, add it to `/etc/device-tree-overlays.conf` (or use
**Hardware → Overlays** in `pico-config`) and reboot.

## Feeds

A Calculinux device reads from two feeds: `opkg` installs packages from
`/etc/opkg/base-feeds.conf`, and `cup` installs update bundles from the
channels listed in `/etc/calculinux-update/calculinux-update.toml`. They have
to agree — a release bundle on top of continuous packages is not a supported
combination — so **Feeds** sets both together:

| Channel | Packages (`opkg`) | Update bundles (`cup`) |
|---------|-------------------|------------------------|
| **Release** | `ipk/walnascar/release` | `update/walnascar/release` |
| **Continuous** | `ipk/walnascar/continuous` | `update/walnascar/continuous` |
| **Testing** | `ipk/walnascar/testing` | `update/walnascar/pr` |

Images ship already aligned to the feed they were built from: a release image
has **Release** enabled, a continuous image **Continuous**, and a PR/testing
image **Testing** — the same channel its package feed points at. The menu only
shows a mismatch when the two files have been edited apart, and selecting a
channel re-aligns them.

The menu marks which channel is in use and offers to run `opkg update` after
switching. The Testing channel carries unfinished pull-request builds; use it
only to try one, and switch back afterwards.

Switching changes where **new** packages and bundles come from. It does not
touch what is already installed: packages you installed while on Continuous
stay as they are after moving to Release, and `cup install` for the same
release and kernel does not reinstall them. If you are returning from Testing,
check what you installed from it and remove anything you no longer want:

```shell
opkg list-installed
sudo opkg remove <package>
```

To do the same by hand — this example changes **Continuous to Release**; edit
the two paths for any other move:

```shell
# opkg: rewrite the subfolder in every source line
sudo sed -i 's#/ipk/walnascar/continuous/#/ipk/walnascar/release/#g' \
    /etc/opkg/base-feeds.conf

# cup: in /etc/calculinux-update/calculinux-update.toml set
#   enable = true  on the channel you are moving to (its "path" must match
#                  the subfolder you used above: /update/walnascar/<channel>,
#                  or /update/walnascar/pr for the Testing packages)
#   enable = false on every other channel
sudo opkg update
```

## Other settings

The remaining menus cover the settings that live in `/etc/default` and the
systemd configuration: console font/backend, device-tree overlays, LEDs and
backlight, the USB gadget network, hostname and passwords. The tool applies
each action as soon as you choose it, except device-tree overlays, which it
merges into the next boot, as the menu states.
