# 100 kHz I²C Overlay

The `100khz-i2c` overlay drops the I²C2 bus clock from 400 kHz to 100 kHz. The
reason to want it is the
[custom PicoCalc keyboard firmware](https://forum.clockworkpi.com/t/custom-picocalc-bios-keyboard-firmware/17292):
it drives the keyboard matrix at 100 kHz and does not answer at the faster
rate, so the keyboard looks dead until the SoC matches it.

## When you need it

- **Custom keyboard firmware** — required; without it the keyboard does not
  respond at all.
- **A 100 kHz-only device on I²C2** — most parts tolerate 400 kHz, so this is
  rare.

Stock firmware works at 400 kHz and does not need this overlay.

## Enable it

```shell
sudo sh -c 'grep -qx 100khz-i2c /etc/device-tree-overlays.conf || \
    echo 100khz-i2c >> /etc/device-tree-overlays.conf'
sudo reboot
```

This is also what the troubleshooting page recommends when a keyboard stops
responding after a firmware swap — see
[Common Issues](../troubleshooting/common-issues.md).

## Check it

The overlay only changes the bus timing, so the evidence is indirect:

```shell
# The keyboard answers
i2cdetect -y 2                 # 1f shows as UU (a driver owns it)
picocalc-kbd-test              # keys register as you press them

# No I2C errors in the log
dmesg | grep -i i2c | tail -5
```

A 400 kHz bus talking to a 100 kHz-only device usually shows up as
`i2c i2c-2: ... timeout` or `-EIO`/`-ENXIO` errors in `dmesg`, not as silence.

## Order with other overlays

The overlay patches the same I²C2 node that the DS3231 overlay adds a device
to, so it is safest to list `100khz-i2c` **after** the others — the last
overlay to touch the controller's clock wins:

```ini
m0-audio
lcd-spi-100mhz
ds3231-rtc
100khz-i2c
```

## Related

- [Device Tree Overlays](device-tree-overlays.md)
- [Custom keyboard firmware not working](../troubleshooting/common-issues.md)
- [Keyboard driver](display-input.md) — what the bus carries
