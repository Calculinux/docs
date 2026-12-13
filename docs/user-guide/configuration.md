# System Configuration

`calculinux-config` (`ccfg`) is a small-screen ncurses setup tool for the
settings stored in `/etc` and `/etc/default`. It is designed for the
PicoCalc display (about 40x20 with the unifont, 53x26 with the default
cruft font) and runs on the LCD console or over SSH.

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

From a shell the equivalent is:

```shell
# List the available zones
timedatectl list-timezones

# Pick one and apply it
sudo timedatectl set-timezone Europe/Berlin

# Verify the zone, the NTP service and clock synchronisation
timedatectl
```

`/etc/localtime` is the file systemd and most software read. `/etc/timezone`
is a compatibility file for the tools that still use it.

## Clock and NTP

The image ships the full `tzdata` set and `systemd-timesyncd`. Once the
network is up, time syncs automatically; `timedatectl` reports
`NTP service: active` and `System clock synchronized: yes`.

The stock board has no battery-backed RTC, so without a network the clock
starts from the image default on every boot. Set it manually if needed:

```shell
sudo date -s "2026-12-13 14:30:00"
```

The optional DS3231 RTC overlay preserves the time across power cycles; see
[Hardware Modifications](../hardware/modifications.md).

## Other settings

The remaining menus cover the settings that live in `/etc/default` and the
systemd configuration: console font/backend, device-tree overlays, LEDs and
backlight, the USB gadget network, hostname and passwords. Each action is
applied immediately or, for device-tree overlays, at the next reboot, as the
menu states.
