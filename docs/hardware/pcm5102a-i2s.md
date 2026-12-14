# PCM5102A I²S DAC

The PCM5102A overlay adds a stereo I²S DAC on **SAI2**, giving the PicoCalc a
line-level output instead of the internal audio path. It is a plain codec with
no control bus — data, bit clock and word clock, nothing to configure.

## Hardware

- PCM5102A breakout (the purple GY-PCM5102 boards are the common ones)
- Wiring to the RMII1 test pads on the Lyra
- A CR2032-style 3.3 V supply is taken from the board; do not feed 5 V

| PCM5102A | Connect to | Signal |
|---|---|---|
| **VCC** | 3.3 V | |
| **GND** | GND | |
| **BCK** | GPIO3_A7 (Pin 33) | SAI2_SCLK_M0 — bit clock |
| **DIN** | GPIO3_B0 (Pin 32) | SAI2_SDO_M0 — data from the SoC |
| **LCK** | GPIO3_B1 (Pin 31) | SAI2_LRCK_M0 — word select |
| **FLT** | GND | normal latency |
| **DEMP** | GND | de-emphasis off |
| **XSMT** | 3.3 V | soft mute off |
| **SCK** | GPIO3_B6 (Pin 26), optional | SAI2_MCLK_M0 — master clock |

On the breakout's jumper headers (H1L–H4L), select 3.3 V and the standard I²S
format; the defaults on most boards already are.

!!! note "These are the RMII1 test pads"
    The same pads carry the GPS and LoRa signals — see
    [Device Tree Overlays](device-tree-overlays.md) for the full map before
    wiring more than one module.

## Enable the overlay

```shell
sudo sh -c 'grep -qx pcm5102a-i2s /etc/device-tree-overlays.conf || \
    echo pcm5102a-i2s >> /etc/device-tree-overlays.conf'
sudo reboot
```

## Check that it is there

```shell
aplay -l
# card 1: picocalc-i2s-audio [picocalc-i2s-audio], device 0: ...
```

The card appears in addition to the internal `picocalc-snd-m0` one, so its
number depends on what else is enabled — read the number from `aplay -l`
rather than assuming `hw:0,0`.

Test it:

```shell
speaker-test -D hw:1,0 -c 2 -t sine -l 1
```

Then pick that device in whatever plays audio, for example:

```shell
aplay -D hw:1,0 something.wav
```

## Notes

- The PCM5102A has no volume control of its own; volume is the digital level
  of whatever plays.
- The M0 audio path stays available, so both outputs can exist at once — useful
  for comparing, and confusing if you expect one card.
- Wiring is the RMII1 pads, not the PicoCalc's speaker pins: this is an
  external line-level output, not a replacement for the internal speaker.

## Troubleshooting

| Symptom | Check |
|---|---|
| No card in `aplay -l` | Overlay in the merged tree (`journalctl -u merge-dt-overlays-boot.service`), then `dmesg \| grep -iE "asoc\|sai2\|pcm5102"` |
| Card present, silence | BCK/DIN/LCK swapped, or XSMT not pulled high |
| Noise or dropouts | Long wires on the test pads; keep them short and share ground with the DAC |
| Card number differs from this page | Expected — read `aplay -l` |

## Related

- [Device Tree Overlays](device-tree-overlays.md)
- [Display & Input](display-input.md) — the other audio path (M0)
- [PCM5102A datasheet](https://www.ti.com/lit/ds/symlink/pcm5102a.pdf)
