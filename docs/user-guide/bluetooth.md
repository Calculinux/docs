# Bluetooth

Connect Bluetooth devices with `bluetui` and stream audio to Bluetooth headphones with BlueALSA and `switch-audio`.

!!! info "Bluetooth hardware required"
    Neither the PicoCalc nor the Luckfox Lyra has built-in Bluetooth. You need a **USB Bluetooth adapter** connected to the Lyra USB port.

    Bluetooth support is **experimental**. Pairing and audio work, but some devices and codecs still need testing. For USB adapter connection and 3.3V power notes, see [Networking & WiFi](../hardware/compatibility/networking-wifi.md).

Calculinux uses **BlueZ** (`bluetoothd`) for pairing and connections, **bluetui** as the terminal interface, and **BlueALSA** (`bluealsa.service`) for Bluetooth audio profiles such as A2DP.

## Install the Bluetooth packages

The Bluetooth packages are available from the Calculinux package feed. Run these commands on the device console as root, or prefix them with `sudo` when logged in as `pico`:

```shell
opkg update
opkg install bluez5 bluez-alsa bluez-alsa-plugins bluetui
```

| Package | Purpose |
|---------|---------|
| `bluez5` | BlueZ daemon (`bluetoothd`) and `bluetoothctl` |
| `bluetui` | Terminal UI for scanning, pairing, and connecting devices |
| `bluez-alsa` | BlueALSA daemon (`bluealsad`) for A2DP and HFP audio |
| `bluez-alsa-plugins` | ALSA `bluealsa` PCM and mixer plugins |

If you use `cmus` to play music, install it too:

```shell
opkg install cmus
```

## Check the services

BlueZ and BlueALSA run as systemd services:

```shell
systemctl status bluetooth bluealsa
```

Enable and start them if they are inactive:

```shell
systemctl enable --now bluetooth
systemctl enable --now bluealsa
```

Verify that the adapter is detected:

```shell
bluetoothctl list
```

The output should show a controller similar to:

```text
Controller 90:DE:80:3B:4F:5A picocalc [default]
```

## Pair and connect with bluetui

Start `bluetui` from the console. It talks to `bluetoothd` over the system D-Bus, so run it as root or with `sudo`:

```shell
bluetui
```

The interface has three panels: **Adapter**, **Paired Devices**, and **New Devices**. The bottom line shows the keys available for the focused panel.

1. Move to the **Adapter** panel with **Tab** or **h**/**l**.
2. Press **o** to power the adapter on if it is off.
3. Press **s** to scan, and put your headphones in pairing mode.
4. Move to **New Devices**, select the headphones, and press **Enter** or **Space** to pair.
5. Confirm the passkey or PIN on the headphones and in any bluetui prompt that appears.
6. After pairing, bluetui connects the headphones automatically. In **Paired Devices**, check the connection state; if they are disconnected, select them and press **Enter** or **Space** to connect.
7. Check whether the headphones are trusted. Press **t** only if trust is off, since **t** toggles the state and pairing may already enable trust.
8. Press **q** or **Ctrl+C** to quit.

### bluetui controls

| Key | Action |
|-----|--------|
| Tab / Shift+Tab, h / l | Move focus between panels |
| j / k, Down / Up | Move through devices |
| s | Start or stop scanning |
| o | Turn the adapter on or off (Adapter panel) |
| p | Turn pairing mode on or off (Adapter panel) |
| d | Turn discoverability on or off (Adapter panel) |
| Enter / Space | Pair in New Devices, or connect/disconnect in Paired Devices |
| t | Trust or untrust a paired device |
| f | Mark a paired device as a favorite |
| u | Unpair the selected device |
| e | Rename a device alias |
| q or Ctrl+C | Quit |

Keybindings can be customised in `~/.config/bluetui/config.toml`.

## Pair and connect with bluetoothctl

`bluetoothctl` is an interactive alternative to `bluetui`:

```shell
bluetoothctl
```

```text
[bluetooth]# power on
[bluetooth]# agent on
[bluetooth]# default-agent
[bluetooth]# scan on
[bluetooth]# pair AA:BB:CC:DD:EE:FF
[bluetooth]# trust AA:BB:CC:DD:EE:FF
[bluetooth]# connect AA:BB:CC:DD:EE:FF
[bluetooth]# quit
```

Find the device's MAC address with `bluetoothctl devices` if you do not have it.

## Check Bluetooth audio

Once the headphones are connected, list the BlueALSA audio PCMs:

```shell
bluealsa-aplay -L
```

A connected headset produces an entry similar to:

```text
bluealsa:DEV=AA:BB:CC:DD:EE:FF,PROFILE=a2dp,SRV=org.bluealsa
    WH-1000XM5, trusted audio-headset, playback
    A2DP (SBC): S16_LE 2 channel(s) 48000 Hz
```

For headphone playback, the entry must include `PROFILE=a2dp` and `playback`. A `capture` entry is the opposite direction, where a phone streams audio to the PicoCalc.

You can also inspect the BlueALSA service and its supported profiles:

```shell
bluealsactl status
```

The configured codecs include SBC, aptX, aptX-HD, LDAC (outbound only), and Opus. AAC is not enabled.

!!! note "`bluealsa-aplay` is for the reverse direction"
    The `bluealsa-aplay` command captures audio **from** a Bluetooth source, such as a phone, and plays it on a local ALSA device. To send audio **to** Bluetooth headphones, use `switch-audio`, the `bluealsa` ALSA PCM, or the cmus keybinding described below.

## Switch audio between M0 and Bluetooth

The `switch-audio` command switches the per-user ALSA default between the PicoCalc M0 audio output and Bluetooth headphones:

```shell
switch-audio status       # print m0 or bluetooth
switch-audio bluetooth    # select Bluetooth A2DP output
switch-audio m0           # select the M0 DAC
switch-audio              # toggle
```

`switch-audio` writes a per-user override to `$XDG_CONFIG_HOME/alsa/asoundrc` (normally `~/.config/alsa/asoundrc`). The system default in `/etc/asound.conf` stays on the M0 DAC.

Selecting Bluetooth succeeds only when `bluealsa-aplay --list-pcms` reports an A2DP **playback** device. If the headphones are not connected, `switch-audio` leaves the current output unchanged and exits with an error.

### Switch audio from cmus

`cmus` can run `switch-audio` from a keybinding. On PicoCalc images the **Shift+A** binding runs:

```text
shell switch-audio --cmus
```

Press **Shift+A** during playback to toggle between the M0 DAC and Bluetooth. cmus pauses briefly while it closes the old PCM and opens the selected output. The result appears in the cmus status line, for example `switch-audio: bluetooth` or an error if no A2DP headset is connected.

New cmus profiles get this binding from the package's default rc. Existing profiles can source the installed example file from `~/.config/cmus/rc`:

```text
source /usr/share/cmus/calculinux-audio.rc
```

Remove any saved `set dsp.alsa.device=...` override from `~/.config/cmus/rc`, or set it to `default`. Otherwise the static value takes precedence over `switch-audio`.

### Use BlueALSA directly

ALSA applications can open the `bluealsa` PCM directly:

```shell
aplay -D bluealsa music.wav
mpg123 -a bluealsa music.mp3
```

With multiple Bluetooth devices connected, select one by MAC address:

```shell
aplay -D bluealsa:DEV=AA:BB:CC:DD:EE:FF,PROFILE=a2dp music.wav
```

An already-running application keeps its current PCM until it stops and reopens audio. Applications started after `switch-audio` uses the new default.

To list the BlueALSA mixer controls:

```shell
amixer -D bluealsa scontrols
```

## Troubleshooting

### No adapter is listed

`bluetoothctl list` prints nothing, or `lsusb` does not show a Bluetooth adapter:

- Check that the USB adapter is connected to the Lyra USB port.
- Check `dmesg | grep -i bluetooth` for driver or firmware errors.
- Verify the adapter meets the 3.3V USB requirement in [Networking & WiFi](../hardware/compatibility/networking-wifi.md).
- Check the adapter power state with `bluetoothctl show`; turn it on with `o` in bluetui or `bluetoothctl power on`.

### Pairing fails

- Put the headphones in pairing mode and try again.
- In bluetui, check that the adapter is powered on (**o**) and visible (**d**).
- Remove an older pairing with **u** in bluetui, or `bluetoothctl remove AA:BB:CC:DD:EE:FF`, then pair again.
- Check the Bluetooth daemon logs:

```shell
journalctl -u bluetooth -b
```

### Connected, but no audio device appears

`bluealsa-aplay -L` shows no entry, or switch-audio reports no Bluetooth A2DP headphones connected:

- Reconnect the headphones in bluetui and confirm they appear under **Paired Devices** with a connected status.
- Confirm the `bluealsa` service is running:

```shell
systemctl status bluealsa
journalctl -u bluealsa -b
```

- Check that the entry from `bluealsa-aplay -L` includes `PROFILE=a2dp` and `playback`. A capture-only entry is for incoming audio and does not provide headphone output.

### Permission errors

BlueALSA allows access to `root` and members of the `audio` group. If a non-root user receives `Rejected send message` or cannot open the `bluealsa` PCM, add the user to the `audio` group and log out and back in:

```shell
usermod -aG audio pico
```

`bluetui` also needs system D-Bus access, so run it as root or with `sudo`.

### Audio stays on M0 after switching

ALSA reads the default configuration when an application opens a PCM. If playback stays on M0:

- In cmus, press **Shift+A** again and watch the status line for the result.
- For another player, stop and restart playback so it reopens the default device.
- Check the current selection with `switch-audio status`.
- Confirm `~/.config/alsa/asoundrc` contains `slave.pcm "bluealsa"` when Bluetooth is selected.

---

## See also

- [Networking](networking.md) - Connectivity overview
- [WiFi](wifi.md) - Wireless networking with `uwific`
- [Networking & WiFi](../hardware/compatibility/networking-wifi.md) - USB adapter connection and power notes
- [Applications](applications.md) - Installed and available packages
