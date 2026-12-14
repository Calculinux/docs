# Device Tree Overlays

Overlays add hardware to the running system without rebuilding the image: an
RTC, a DAC, a GPS receiver, a LoRa radio. They are small device-tree fragments
that change what the kernel knows about the board at boot.

Calculinux does not apply overlays from user space at boot. It merges the
selected overlays into the boot image (the FIT that U-Boot loads), one merged
image per A/B slot, so the overlays are part of the kernel handoff and cannot
be lost to a race with the display or the keyboard driver.

## Available overlays

The image ships these in `/usr/lib/firmware/overlays/` (`/lib/firmware/overlays/`
on the device); list them with `ls`:

| Overlay | What it adds |
|---|---|
| `ds3231-rtc` | DS3231 real-time clock on I²C bus 2 — [guide](ds3231-rtc.md) |
| `pcm5102a-i2s` | PCM5102A I²S DAC on SAI2 — [guide](pcm5102a-i2s.md) |
| `neo-m8n-gps` | u-blox NEO-M8N GPS on UART5 — [guide](neo-m8n-gps.md) |
| `sx1262-lora` | Waveshare SX1262 LoRa on bit-banged SPI — [guide](sx1262-lora.md) |
| `100khz-i2c` | Drops I²C bus 2 from 400 kHz to 100 kHz — [guide](100khz-i2c.md) |
| `m0-audio` | M0 core audio path (on by default) |
| `pwm-audio` | PWM audio alternative to the M0 path |
| `lcd-spi-100mhz` | Faster panel SPI clock (on by default) |
| `sx1262-lora-runtime` | SX1262 variant for runtime testing |

The list is whatever the installed `picocalc-drivers` package provides; `ls`
is the authority, not this table.

## Enabling an overlay at boot

Names live in `/etc/device-tree-overlays.conf`, one per line. Lines starting
with `#` are comments, the `.dtbo` suffix is optional, and an absolute path may
be used instead of a name:

```ini
# /etc/device-tree-overlays.conf
m0-audio
lcd-spi-100mhz
ds3231-rtc
```

Add one:

```shell
sudo sh -c 'grep -qx ds3231-rtc /etc/device-tree-overlays.conf || \
    echo ds3231-rtc >> /etc/device-tree-overlays.conf'
sudo reboot
```

`merge-dt-overlays-boot.path` watches that file (and `/etc/devicetree/`), so
the merged image is rebuilt within a second or two of the change — but it is
what U-Boot loads, so it takes effect on **the next boot**. `pico-config`'s
**Hardware → Overlays** menu edits the same file.

Older notes mention `load-dt-overlays.service` and loading `.dtbo` files from
`/boot/devicetree/` at boot through ConfigFS. Neither is how this works now;
the ConfigFS route below is only for a throwaway test.

### Where a name is looked up

A bare name is resolved in this order:

1. `/etc/devicetree/<name>.dtbo` — your overrides
2. `/boot/devicetree/<name>.dtbo`
3. `/lib/firmware/overlays/<name>.dtbo` — the shipped set

so a file in `/etc/devicetree/` shadows the shipped one of the same name, and
that is the way to test a modified overlay without touching the image.

### Checking what happened

```shell
# The merged image for this slot
ls -l /data/fit/zboot_merged_*.img

# What the merge did on the last run
journalctl -u merge-dt-overlays-boot.service -n 30

# The merged tree, as the kernel received it
dmesg | grep -iE "rtc|asoc|uart|spi|overlay"
```

## Testing an overlay without rebooting

ConfigFS is enabled, and an overlay applied there takes effect immediately —
in the running kernel only. It does not survive a reboot and is not written to
the overlay config:

```shell
sudo mkdir -p /sys/kernel/config/device-tree/overlays/ds3231
sudo sh -c 'cat /lib/firmware/overlays/ds3231-rtc.dtbo \
    > /sys/kernel/config/device-tree/overlays/ds3231/dtbo'
cat /sys/kernel/config/device-tree/overlays/ds3231/status   # 1 = applied
```

Remove it again (this can fail if a driver bound to the added node):

```shell
sudo rmdir /sys/kernel/config/device-tree/overlays/ds3231
```

Use this to check that a device appears (`i2cdetect`, `aplay -l`,
`ls /dev/ttyS5`) and then add the name to the config file for real use.

## Troubleshooting

| Symptom | Check |
|---|---|
| Device does not appear at all | `journalctl -u merge-dt-overlays-boot.service` and `/data/fit/zboot_merged_*.img` timestamps — did the merge run after your edit? |
| Merge ran, still nothing | `dmesg \| grep -i overlay`: a load failure names the fragment |
| Worked once, gone after a reboot | The name is not in `/etc/device-tree-overlays.conf`, or the file was edited on a slot whose merge cannot write `/data` |
| ConfigFS apply fails | The node already exists in the merged tree (the overlay is on at boot); check `/etc/device-tree-overlays.conf` first |

## I²C buses

The RK3506 exposes several I²C controllers; the one available on the expansion
header is **bus 2** (`/dev/i2c-2`), shared with the keyboard MCU at address
`0x1f`:

| Bus | SCL | SDA | Notes |
|---|---|---|---|
| I²C2 | RM_IO10 (GPIO0 RK_PB2) | RM_IO11 (GPIO0 RK_PB3) | 400 kHz by default; keyboard at `0x1f` |

```shell
i2cdetect -y 2
```

Addresses already in use show as `UU` (a driver owns them) rather than a
hex value.

## Related

- [Hardware Modifications](modifications.md) — physical access to the pads
- [Display & Input](display-input.md) — the drivers these overlays sit beside
- [Troubleshooting: common issues](../troubleshooting/common-issues.md)
