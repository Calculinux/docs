# System Configuration

`calculinux-config` (`ccfg`) is a small-screen ncurses setup tool for the
settings stored in `/etc` and `/etc/default`. It fits the PicoCalc display
(about 40×20 with the unifont, 53×26 with the default cruft font); run it on
the LCD console or over SSH.

```shell
sudo calculinux-config
# or
sudo ccfg
```

## Menus

| Section | Actions |
|---------|---------|
| Hardware / Overlays | Toggle `/etc/device-tree-overlays.conf` (reboot to apply) |
| Hardware / LEDs | Lyra LED, keyboard backlight and LCD brightness via `/etc/default/leds` |
| Hardware / USB | Edit `/etc/default/usb-gadget-network` and restart the service |
| Console | Font (`default`, `miniwi`, `unifont`) and backend (`cruft`, `kernel`) |
| System | Hostname, passwords, **time zone**, known services |
| WiFi | Launches [`uwific`](wifi.md) |
| Updates | Launches [`cup`](updates.md) |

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

Note that the image masks `hwclock.service`, so the system time is **not**
written back to the RTC. A running system with NTP stays accurate, but the
RTC itself drifts; after a long powered-off period expect the boot clock to
be off until NTP corrects it.

To enable the overlay, add it to `/etc/device-tree-overlays.conf` (or use
**Hardware → Overlays** in `calculinux-config`) and reboot.

## Other settings

The remaining menus cover the settings that live in `/etc/default` and the
systemd configuration: console font/backend, device-tree overlays, LEDs and
backlight, the USB gadget network, hostname and passwords. The tool applies
each action as soon as you choose it, except device-tree overlays, which it
merges into the next boot, as the menu states.
