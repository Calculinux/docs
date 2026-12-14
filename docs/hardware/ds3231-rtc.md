# DS3231 Real-Time Clock

The DS3231 is an I²C real-time clock with a coin-cell backup, so the PicoCalc
knows the time before the network comes up. It is the RTC the image expects:
the `ds3231-rtc` overlay is shipped, and the kernel binds it as `rtc0`.

## Hardware

- DS3231 module (the common breakout with a CR2032 holder)
- Four wires to the PicoCalc I²C pins
- A CR2032 cell, so the clock keeps running while the board is off

| DS3231 | Connect to | Notes |
|---|---|---|
| **VCC** | 3.3 V | 3.3 V only — the SoC pins are not 5 V tolerant |
| **GND** | GND | |
| **SDA** | I²C2 SDA — RM_IO11 (GPIO0 RK_PB3) | shared with the keyboard MCU |
| **SCL** | I²C2 SCL — RM_IO10 (GPIO0 RK_PB2) | |
| **SQW/INT** | optional GPIO | only needed for alarms (see below) |

The DS3231 answers at address **0x68**.

![DS3231 wiring on the PicoCalc header](../assets/images/ds3231-gpio-wiring.png)

## Enable the overlay

```shell
sudo sh -c 'grep -qx ds3231-rtc /etc/device-tree-overlays.conf || \
    echo ds3231-rtc >> /etc/device-tree-overlays.conf'
sudo reboot
```

The merge service rebuilds the boot image as soon as the file changes; the new
tree is what U-Boot loads on the next boot. See
[Device Tree Overlays](device-tree-overlays.md) for how that works and for the
ConfigFS route if you want to try it without rebooting.

## Check that it is there

```shell
i2cdetect -y 2
# 60: -- -- -- -- -- -- -- 68 -- -- -- -- -- -- -- --
```

The address shows as `68` before a driver binds and as `UU` afterwards.

```shell
dmesg | grep -i rtc
# rtc-ds1307 2-0068: registered as rtc0
# rtc-ds1307 2-0068: setting system clock to 2026-12-13T23:15:08 UTC
ls -l /dev/rtc*
# /dev/rtc -> rtc0 ; /dev/rtc0
```

`timedatectl` reports it as `RTC time`, and the image keeps it in UTC
(`RTC in local TZ: no`), so changing the time zone does not touch it.

## How the clock is kept right

Two things write it, and they cover different cases:

- the **kernel** reads the RTC at boot and sets the system clock from it;
- **`hwclock-save`** writes the system clock back — ten minutes after boot,
  once a day, and at shutdown — so the RTC tracks reality instead of drifting
  from whenever it was last set.

With the network up, `systemd-timesyncd` corrects the system clock and the next
`hwclock-save` run propagates that to the RTC.

If you want to do it by hand:

```shell
sudo hwclock --show --utc           # read the RTC
sudo hwclock --systohc --utc        # write the system clock to it
sudo hwclock --hctosys --utc        # set the system clock from it
```

`--utc` matters: without it, `hwclock` reads `/etc/adjtime`, which this image
does not keep.

## Alarms

The DS3231 can raise an interrupt at a set time, which `rtcwake` can use to
wake the system. Using it needs the SQW/INT pin wired to a free GPIO and an
interrupt added to the overlay's RTC node (the shipped overlay carries a
commented-out example):

```dts
&i2c2 {
    rtc@68 {
        compatible = "maxim,ds3231";
        reg = <0x68>;
        interrupt-parent = <&gpio0>;
        interrupts = <RK_PA0 IRQ_TYPE_EDGE_FALLING>;
    };
};
```

Waking the *PicoCalc's* STM32 from a deep sleep is a different problem — that
is the keyboard firmware's job, and the
[custom PicoCalc firmware](https://forum.clockworkpi.com/t/custom-picocalc-bios-keyboard-firmware/17292)
supports it.

## Troubleshooting

| Symptom | Check |
|---|---|
| No `68` in `i2cdetect -y 2` | Wiring, 3.3 V, and that the bus itself works (the keyboard at `0x1f` shows as `UU`) |
| `68` but no `rtc0` | The overlay is not in the merged tree: `journalctl -u merge-dt-overlays-boot.service`, then `dmesg \| grep -i ds1307` |
| Time wrong after being powered off | The CR2032 is flat — replace it, then `sudo hwclock --systohc --utc` |
| Time wrong after every boot with the network up | Not the RTC: check `timedatectl` and that `systemd-timesyncd` is active |

## Related

- [Device Tree Overlays](device-tree-overlays.md)
- [System Configuration: clock and NTP](../user-guide/configuration.md#clock-and-ntp)
- [DS3231 datasheet](https://datasheets.maximintegrated.com/en/ds/DS3231.pdf)
