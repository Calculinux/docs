# SX1262 LoRa (Waveshare)

The SX1262 overlay gives the Waveshare SX1262HF module a bit-banged SPI port
plus the control lines Meshtastic needs, on the RMII1 test pads. It is aimed at
[Meshtastic](https://meshtastic.org/) — `meshtasticd` is in the opkg feed — but
anything that speaks the SX1262 over spidev can use it.

## Hardware

| SX1262 | Connect to | Notes |
|---|---|---|
| **CLK** | GPIO3_B2 (Pin 30) | SPI clock |
| **MOSI** | GPIO3_B5 (Pin 27) | data to the module |
| **MISO** | GPIO3_A6 (Pin 34) | data from the module |
| **DIO1** | GPIO3_B6 (Pin 26) | interrupt, driven by `meshtasticd` |
| **BUSY** | GPIO1_D0 (Pin 115) | module busy, driven by `meshtasticd` |
| **CS / NSS** | GPIO3_B0 (Pin 32) | chip select, driven by `meshtasticd` |
| **RESET** | GPIO3_A7 (Pin 33) | active-low reset, driven by `meshtasticd` |
| **3.3V** | 3.3 V | |
| **GND** | GND | |

CS must be a driven GPIO: the SX1262 starts every SPI transfer on the NSS
falling edge and processes the command on the rising edge, so tying CS to GND
produces no SPI response. RESET is active-low; RadioLib pulses it low then high
during radio init. An optional 10 kΩ pull-up to 3.3 V on RESET is harmless,
but do not leave RESET floating or tied to GND.

The SPI is done in software (`spi-gpio`), so it runs at up to 2 MHz and the
module appears as a spidev node.

!!! note "Pins to keep free"
    `GPIO3_B1` (Pin 31) is left spare. `GPIO3_B3` and `GPIO3_B4` stay free for the
    [NEO-M8N overlay](neo-m8n-gps.md), which can be enabled at the same time.
    GPIO3_A7/B0/B1 are also used by the optional PCM5102A I2S DAC overlay, so
    do not enable both the SX1262 and I2S overlays together.

## Enable the overlay

```shell
sudo sh -c 'grep -qx sx1262-lora /etc/device-tree-overlays.conf || \
    echo sx1262-lora >> /etc/device-tree-overlays.conf'
sudo reboot
```

`ls /dev/spidev*` should then list `/dev/spidev3.0`, which is the node the
shipped PicoCalc SX1262 profile uses (`spidev: spidev3.0`). If other SPI
overlays change the bus numbering and `ls /dev/spidev*` shows a different
node, update `spidev:` in the copied profile to match and restart the daemon.

## Meshtastic setup

Install `meshtasticd` and the CLI from the feed (they are not baked into the
image); the service ships disabled and the PicoCalc SX1262 profile lives under
`available.d`. Copy the profile into `config.d`, then start the daemon:

```shell
sudo opkg update
sudo opkg install meshtasticd meshtastic-cli
sudo cp /etc/meshtasticd/available.d/lora-lyra-picocalc-waveshare-sx1262.yaml \
        /etc/meshtasticd/config.d/
sudo systemctl enable meshtasticd
sudo systemctl restart meshtasticd
journalctl -u meshtasticd -f
```

Successful init logs `SX126x init result 0`, `sx1262 init success`, and
`API server listen on TCP port 4403`. Check with:

```shell
meshtastic --host 127.0.0.1 --info
```

Set your radio region before using the radio (replace `US` with your region
code):

```shell
meshtastic --host 127.0.0.1 --set lora.region US
```

### Contact terminal UI

Install the Contact TUI from the feed and connect it to the local daemon:

```shell
sudo opkg update
sudo opkg install contact
contact --host 127.0.0.1
```

For the PicoCalc's small screen, enable **single-pane mode** in the UI:
Settings (`` ` `` or F12) → App Settings → **Single pane mode** → `True` (also
stored as `"single_pane_mode": "True"` in Contact's `config.json`; find it
with `python3 -c 'import contact.ui.default_config as c; print(c.json_file_path)'`).

### MQTT gateway

meshtasticd connects directly to `mqtt.meshtastic.org`; leave client-proxy off
(proxy mode waits for a phone app to relay MQTT, which Contact does not do).
The firmware also requires a channel with `downlink` or `uplink` enabled, or
map reporting enabled, otherwise it disables MQTT:

```shell
meshtastic --host 127.0.0.1 --set mqtt.enabled true
meshtastic --host 127.0.0.1 --set mqtt.proxy_to_client_enabled false
meshtastic --host 127.0.0.1 --ch-index 0 --ch-set downlink_enabled true
# Optional: publish your local LongFast traffic to the public broker
# meshtastic --host 127.0.0.1 --ch-index 0 --ch-set uplink_enabled true
sudo systemctl restart meshtasticd
```

With `downlink` enabled, nodes heard over MQTT are added to the local NodeDB and
show up in Contact; restart Contact if it was already open. Verify with
`journalctl -u meshtasticd -f | grep -i mqtt` and
`meshtastic --host 127.0.0.1 --info` (`nodedbCount` grows). Region must be set
(e.g. `US`) so the topic root matches the broker (`msh/US/...`). Some
public-broker chatter logs `No suitable channel found for decoding, hash was
0x0!`; valid LongFast packets still decode.

## Notes

- The module is powered from 3.3 V. Software SPI costs CPU on the A7 cores; it
  is fine for Meshtastic's packet rates and wrong for anything needing high
  throughput.

## Troubleshooting

| Symptom | Check |
|---|---|
| No `/dev/spidev*` | Overlay not in the merged tree: `journalctl -u merge-dt-overlays-boot.service`, then `dmesg \| grep -i "spi-gpio"` |
| `getPinNum 255 isn't smaller than max` | A GPIO entry in the YAML is missing `pin:`; every map entry needs it |
| `SX126x init result -2` or cannot open SPI | CS tied to GND instead of toggling, RESET wiring, or `/dev/spidev3.0` not matching the profile's `spidev:` |
| spidev exists, `meshtasticd` sees nothing | DIO1/BUSY wiring and GPIO numbers in the YAML |
| Contact shows only own node | MQTT proxy mode left on, or no channel `downlink`/`uplink` enabled |
| Transmit works, no receive | Antenna, and the LoRa region/frequency set in the config |
| Random failures under load | Bit-banged SPI shares the CPU with everything else; check `journalctl` for timeouts |

## Related

- [Device Tree Overlays](device-tree-overlays.md)
- [NEO-M8N GPS](neo-m8n-gps.md) — shares the same pads
- [Waveshare SX1262 module](https://www.waveshare.com/wiki/SX1262_LoRa_HAT)
