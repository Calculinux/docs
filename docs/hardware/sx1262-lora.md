# SX1262 LoRa (Waveshare)

The SX1262 overlay gives the Waveshare SX1262HF module a bit-banged SPI port
plus the two control lines it needs, on the RMII1 test pads. It is aimed at
[Meshtastic](https://meshtastic.org/) — `meshtasticd` is in the image — but
anything that speaks the SX1262 over spidev can use it.

## Hardware

| SX1262 | Connect to | Notes |
|---|---|---|
| **CLK** | GPIO3_B2 (Pin 30) | SPI clock |
| **MOSI** | GPIO3_B5 (Pin 27) | data to the module |
| **MISO** | GPIO3_A6 (Pin 34) | data from the module |
| **DIO1** | GPIO3_B6 (Pin 26) | interrupt, driven by `meshtasticd` |
| **BUSY** | GPIO1_D0 (Pin 115) | module busy, driven by `meshtasticd` |
| **CS** | GND | chip select tied low |
| **RESET** | 3.3 V through 10 kΩ | held high |
| **3.3V** | 3.3 V | |
| **GND** | GND | |

The SPI is done in software (`spi-gpio`), so it runs at 2 MHz and the module
appears as a spidev node. Chip select is not a GPIO here: it is tied low and
the module is the only device on that bus.

!!! note "UART5 stays free"
    The GPS pins (GPIO3_B3 and GPIO3_B4) are untouched, and the
    [NEO-M8N overlay](neo-m8n-gps.md) can be enabled at the same time.

## Enable the overlay

```shell
sudo sh -c 'grep -qx sx1262-lora /etc/device-tree-overlays.conf || \
    echo sx1262-lora >> /etc/device-tree-overlays.conf'
sudo reboot
```

`ls /dev/spidev*` should then list one more device. The overlay's node is
`spidev@0` on the generated bus, so expect a name like `spidev2.0`; read the
actual number rather than assuming it.

## Use it with Meshtastic

`meshtasticd` is installed but disabled. Its configuration needs the spidev
device and the two control pins:

```shell
sudo systemctl enable --now meshtasticd
journalctl -u meshtasticd -f
```

Point the daemon's radio configuration at the spidev node from `ls
/dev/spidev*`, and give it DIO1 (GPIO3_B6) and BUSY (GPIO1_D0). The
[meshtasticd configuration documentation](https://meshtastic.org/docs/software/linux/native/)
covers the file format; the values above are the board-specific part.

## Notes

- The module is powered from 3.3 V, and RESET is held high through a resistor
  rather than driven by a GPIO — that is what the overlay expects.
- Software SPI costs CPU on the A7 cores. It is fine for Meshtastic's packet
  rates and wrong for anything needing throughput.

## Troubleshooting

| Symptom | Check |
|---|---|
| No `/dev/spidev*` | Overlay not in the merged tree: `journalctl -u merge-dt-overlays-boot.service`, then `dmesg \| grep -i "spi-gpio"` |
| spidev exists, `meshtasticd` sees nothing | DIO1/BUSY wiring, and the GPIO numbers in its config |
| Transmit works, no receive | Antenna, and the LoRa region/frequency set in the config |
| Random failures under load | Bit-banged SPI shares the CPU with everything else; check `journalctl` for timeouts |

## Related

- [Device Tree Overlays](device-tree-overlays.md)
- [NEO-M8N GPS](neo-m8n-gps.md) — shares the same pads
- [Waveshare SX1262 module](https://www.waveshare.com/wiki/SX1262_LoRa_HAT)
