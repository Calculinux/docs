# u-blox NEO-M8N GPS

The NEO-M8N overlay turns on **UART5**, which is wired to the RMII1 test pads,
so a NEO-M8N module's NMEA output can be read from `/dev/ttyS5`. The module
talks at 9600 baud by default and needs no configuration to start emitting
sentences once it has a fix.

## Hardware

- NEO-M8N module (or a compatible u-blox module that speaks NMEA over UART)
- Four wires to the RMII1 test pads
- An antenna with a clear view of the sky — indoors, expect no fix at all

| NEO-M8N | Connect to | Signal |
|---|---|---|
| **VCC** | 3.3 V | |
| **GND** | GND | |
| **TX** | GPIO3_B3 (Pin 29) | UART5_RX on the SoC |
| **RX** | GPIO3_B4 (Pin 28) | UART5_TX on the SoC |

TX and RX cross over: the module's transmit goes to the SoC's receive.

## Enable the overlay

```shell
sudo sh -c 'grep -qx neo-m8n-gps /etc/device-tree-overlays.conf || \
    echo neo-m8n-gps >> /etc/device-tree-overlays.conf'
sudo reboot
```

The SX1262 overlay deliberately leaves these two pins alone, so GPS and LoRa
can be enabled together.

## Read it

```shell
# NMEA sentences, once the module has a fix
cat /dev/ttyS5
```

If nothing arrives, check the port is the right one (`ls -l /dev/ttyS5`) and
that the module is powered — a cold start can take a minute outdoors.

A quick sanity check on the stream:

```shell
timeout 5 cat /dev/ttyS5 | head -5
```

You are looking for lines starting `$GNGGA`, `$GNRMC` or `$GPGSV`; the last
gives satellite signal strengths.

### gpsd is not packaged

`gpsd` is not in the image or in the feed, so `opkg install gpsd` fails. Until a
recipe exists, read the NMEA stream directly, or run your own parser over
`/dev/ttyS5`. Tools such as `gpsmon` and `cgps` are part of the same package
and are equally unavailable.

## Notes

- The overlay sets the port to 9600 baud. If you have reconfigured the module
  to a faster rate with u-blox's tooling, change the rate on the port too
  (`stty -F /dev/ttyS5 115200`), or set it back on the module.
- Fix quality depends on the antenna far more than on anything in software. A
  passive antenna indoors will not work; a window or an active antenna will.

## Troubleshooting

| Symptom | Check |
|---|---|
| `/dev/ttyS5` missing | Overlay not in the merged tree: `journalctl -u merge-dt-overlays-boot.service`, then `dmesg \| grep -i uart` |
| Port exists, no data | TX/RX swapped, or the module is not powered; check with a scope or a USB-serial adapter |
| Data but no fix | Antenna and sky view; `$GPGSV` lines show which satellites are heard |
| Garbled text | Baud rate mismatch — `stty -F /dev/ttyS5` shows what the port is set to |

## Related

- [Device Tree Overlays](device-tree-overlays.md)
- [SX1262 LoRa](sx1262-lora.md) — the other module on these pads
- [u-blox NEO-M8N](https://www.u-blox.com/en/product/neo-m8-series)
