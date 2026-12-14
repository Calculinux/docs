# Running Calculinux in the Emulator

`calculinux-emulator` is a self-contained AppImage that boots a Calculinux
system image in QEMU. It contains QEMU, U-Boot, and an image launcher, so you
do not need to install QEMU on the host.

The emulator is the quickest way to try Calculinux without a PicoCalc. It is
also useful for testing packages, updates, boot scripts, and the overlay and
RAUC flows without touching hardware.

!!! note "Not a PicoCalc simulator"

    The emulator runs the same distribution and packages on QEMU's Arm `virt`
    board (`calculinux-qemuarm`). It does not emulate the PicoCalc LCD,
    keyboard MCU, PWM audio, or Wi-Fi. It also uses the `linux-yocto` kernel
    instead of the Lyra's `linux-rockchip` kernel. Display, input, audio,
    Wi-Fi, and other hardware-specific changes still need a real device.

## What runs in the emulator

| | Luckfox Lyra | calculinux-qemuarm |
|---|---|---|
| CPU / RAM | RK3506, 3x Cortex-A7, 128 MiB | `virt`, 3x Cortex-A7, 128 MiB |
| Package architecture | `cortexa7t2hf-neon-vfpv4` | same, and the opkg feed is shared |
| Kernel | `linux-rockchip` 6.1 | `linux-yocto` |
| Disk | SD card, GPT `ROOT_A` / `ROOT_B` / `SWAP` / `OVERLAY_DATA` | virtio disk, same labels |
| U-Boot environment | GPT `ubootenv` partition | second pflash bank (`/dev/mtd0` in Linux) |
| Display | 320x320 SPI LCD | 320x320 virtio-gpu (`video=Virtual-1:320x320`) |
| RAUC compatible | `calculinux-luckfox-lyra` | `calculinux-qemuarm` |

The boot chain is the same one the device uses: U-Boot runs the Calculinux
boot script, boots the FIT from `/boot`, starts Linux with
`init=/sbin/preinit`, and mounts the overlayfs root from `/data`. This means
the emulator can exercise boot, packaging, update, and overlayfs changes even
though the hardware is different.

## Requirements

- A Linux host with an x86_64 or aarch64 CPU. Use the AppImage that matches
  the host architecture (`uname -m`).
- FUSE for AppImage execution. Without FUSE, run the AppImage with
  `APPIMAGE_EXTRACT_AND_RUN=1`.
- A graphical display for the launcher and the guest window, or
  `--nographic` for a serial-console-only session.
- Network access to download the AppImage and system images. Each downloaded
  image is a few hundred megabytes (the current `main` image is about
  450 MB), and its overlay grows as you change the guest.
- No QEMU installation. QEMU is bundled in the AppImage.

## Download the emulator

Download the AppImage from the same SDK tree as the cross-compilation SDK.
The current `main` build is published under `walnascar/continuous`:

```shell
mkdir -p "$HOME/opt/calculinux-emulator"
cd "$HOME/opt/calculinux-emulator"

ARCH=$(uname -m)
BASE="https://opkg.calculinux.org/sdk/walnascar/continuous/${ARCH}"

curl -fLO "${BASE}/calculinux-emulator-${ARCH}.AppImage"
curl -fLO "${BASE}/calculinux-emulator-${ARCH}.AppImage.sha256"
sha256sum -c "calculinux-emulator-${ARCH}.AppImage.sha256"

chmod +x "calculinux-emulator-${ARCH}.AppImage"
```

The remaining examples use the `x86_64` filename. On an aarch64 host, replace
`x86_64` with `aarch64` in the commands.

Use `develop/continuous` or `walnascar/release` only if the corresponding
directory contains an AppImage for your architecture; not every feed
publishes one. Tagged releases may publish a versioned file such as
`calculinux-emulator-x86_64-<tag>.AppImage`, and may attach the AppImage to
the GitHub release. Check the directory listing for the AppImage; `--list`
shows the system images the launcher can boot.

!!! tip "Check the host architecture"

    The AppImage runs on the host; it is not the target image. An `x86_64`
    AppImage will not run on an aarch64 host, and the other way around. Use
    `uname -m` to pick the matching file.

## Start the emulator

Run the AppImage without arguments to open the launcher:

```shell
./calculinux-emulator-x86_64.AppImage
```

![Calculinux emulator launcher](../assets/emulator-launcher.png)

The launcher lists the published images and their download status. Select an
image and press ++enter++ to download it if needed and boot it. The image you
used last time is preselected, so pressing ++enter++ again boots the same
image.

| Key | Action |
|---|---|
| ++up++ / ++down++ | Select an image |
| ++enter++ | Download the selected image if needed, then boot it |
| ++delete++ | Delete the selected image and its saved state |
| ++f5++ | Refresh the image list |
| ++esc++ | Quit without booting |

The launcher also has buttons to download without booting, discard the
selected image's saved changes, delete the image, and quit. The SSH checkbox
controls the guest SSH forward; the default is localhost port 2222.

After the image starts, the guest display opens in a 640x640 window (the
320x320 guest display at the default scale of 2) and the serial console is
shown in the terminal that started the AppImage. Press ++ctrl+a++ then ++x++
to quit QEMU.

Log in on the serial console as `root` with password `root`, or as `pico`
with password `calc`. SSH uses the `pico` account (`pico`/`calc` by
default); root password login is disabled:

```shell
ssh -p 2222 pico@localhost
```

!!! tip "Use the serial console for boot problems"

    If the graphical window is blank or the guest does not finish booting,
    watch the serial console in the starting terminal. It shows U-Boot and
    kernel messages that the 320x320 window cannot.

## Command-line usage

The launcher covers the common case, but every action is also available from
the command line. Run `--help` for the complete list:

```shell
./calculinux-emulator-x86_64.AppImage --help
```

| Command or option | What it does |
|---|---|
| `--list` | List published images, versions, sizes, and whether each is downloaded |
| `--select ID` | Boot a published image by ID, downloading it first if needed |
| `--no-launcher` | Boot the image used last time, without opening the launcher |
| `--image FILE` | Boot a local image (qcow2, qcow2c, or raw `.wic`) instead of a published one |
| `--download ID` | Download a published image and exit |
| `--remove ID` | Delete a downloaded image and its saved state |
| `--update-image` | Download a newer build of the image, if one was published |
| `--nographic` | Do not open a window; use the serial console only |
| `--scale N` | Open the window at N times the 320x320 display (default 2) |
| `--ssh-port PORT` | Forward `localhost:PORT` to the guest SSH (default 2222, `off` for none) |
| `--reset` | Discard the image's saved changes and U-Boot environment |
| `--help` | Show the built-in help |

Examples:

```shell
# See what is available and what is already downloaded
./calculinux-emulator-x86_64.AppImage --list

# Boot the downloaded main image without opening the launcher
./calculinux-emulator-x86_64.AppImage --select continuous-main

# Boot the image used last time
./calculinux-emulator-x86_64.AppImage --no-launcher

# Boot a build from your own Yocto checkout
./calculinux-emulator-x86_64.AppImage \
    --image build/tmp/deploy/images/calculinux-qemuarm/calculinux-image-calculinux-qemuarm.rootfs.wic.qcow2c

# Serial console only, and turn off the SSH forward
./calculinux-emulator-x86_64.AppImage --nographic --ssh-port off

# Start over from the read-only base image
./calculinux-emulator-x86_64.AppImage --reset
```

`--select` reuses a downloaded image without checking for a newer build.
Add `--update-image` to fetch one first; replacing an image discards its saved
changes.

Use `--` to pass extra arguments to QEMU.

## Images and image IDs

The launcher fetches its image list from:

```text
https://opkg.calculinux.org/emulator/calculinux-qemuarm/index.json
```

An image ID is either a release tag (for example `v1.0.0`) or one of the
continuous channels:

- `continuous-main` — the latest build of the `main` branch.
- `continuous-develop` — the latest build of the `develop` branch.

The index is rebuilt when an emulator image is published. If the index cannot
be fetched, the launcher still offers images that are already downloaded and
uses its cached `index.json` for their labels. `CALCULINUX_EMULATOR_INDEX_URL`
overrides the index location and accepts a `file://` URL. `--list` is the
source of truth for what your launcher can currently see.

Downloads are compressed qcow2 files checked against their `.sha256`. A
download in progress is kept in `.part` files, so an interrupted download
resumes instead of starting over.

## Saved state and disk changes

The emulator keeps its state in:

```text
~/.local/share/calculinux-emulator
```

Set `CALCULINUX_EMULATOR_HOME` to use another directory. Each image gets its
own subdirectory under `images/<id>/`:

```text
images/<id>/
  base.qcow2              downloaded, read-only base image
  base.qcow2.sha256       checksum for the base image
  base.qcow2.part         download in progress
  base.qcow2.part.meta    metadata for the partial download
  meta.json               image metadata
  disk.qcow2              overlay with the changes you make in the guest
  uboot-env.img           saved U-Boot environment (RAUC slot state)
  image-id                written when the image was started
```

Because each image has its own overlay and U-Boot environment, switching
between images keeps the changes made in each one. Updating an image to a
newer build starts a new base and discards its old overlay, because the
overlay only fits the base it was created on. `--reset` does the same
deliberately; `--remove` deletes the image and its state.

`--image FILE` uses a separate `local/` state directory, so a local build does
not overwrite the state of a downloaded release. `--reset` also resets that
local state.

A state directory from an older AppImage layout is converted on first run.

## Environment variables

| Variable | Effect |
|---|---|
| `CALCULINUX_EMULATOR_HOME` | State directory |
| `CALCULINUX_EMULATOR_INDEX_URL` | Image index URL (`file://` works) |
| `CALCULINUX_EMULATOR_IMAGE_URL` | Boot the image at this URL directly, without the launcher |
| `CALCULINUX_EMULATOR_LAUNCHER_SCALE` | Launcher UI scale, instead of the display's |
| `SSL_CERT_FILE`, `CURL_CA_BUNDLE` | CA certificates, instead of the host's |
| `APPIMAGE_EXTRACT_AND_RUN` | Extract the AppImage instead of using FUSE |

## Boot your own build

If you build the `calculinux-qemuarm` image yourself, pass the deployed image
to `--image`. Run this from the workspace root, the directory that contains
`meta-calculinux` and `build`:

```shell
make -C meta-calculinux qemu-image

"$HOME/opt/calculinux-emulator/calculinux-emulator-x86_64.AppImage" \
    --image build/tmp/deploy/images/calculinux-qemuarm/calculinux-image-calculinux-qemuarm.rootfs.wic.qcow2c
```

`--image` accepts a qcow2 or qcow2c image or a raw `.wic`. The emulator uses
`local/` for that image's overlay, so you can rebuild the image and start
again with `--reset` without touching downloaded images.

For the image build, see [Building Calculinux](building.md). For a direct
QEMU run from a kas shell, without the AppImage, see
[QEMU.md](https://github.com/Calculinux/meta-calculinux/blob/main/docs/QEMU.md)
in the meta-calculinux repository.

## Limitations

- **No PicoCalc hardware.** The emulator has no LCD, keyboard MCU, PWM audio,
  Wi-Fi, I2C, SPI, or GPIO devices from the PicoCalc. Test those on a Lyra.
- **A different kernel.** `calculinux-qemuarm` uses `linux-yocto`; the Lyra
  uses `linux-rockchip`. A change that works in the emulator can still fail on
  the device because of a driver or device-tree difference.
- **A different disk and network.** The guest uses a virtio disk and QEMU's
  user-mode network (`slirp`), not an SD card or a Wi-Fi adapter.
- **It is not a performance benchmark.** The CPU is emulated and the display
  is a virtio-gpu surface, not the SPI LCD, so timings do not represent the
  Lyra.
- **It is not a substitute for hardware testing.** Use it to shorten the
  development loop, then verify hardware-specific behavior on a PicoCalc.

## Troubleshooting

### The AppImage does not start

Check that the file is executable and that FUSE is available. If FUSE is not
installed or not permitted in your environment, extract and run it:

```shell
chmod +x calculinux-emulator-x86_64.AppImage
APPIMAGE_EXTRACT_AND_RUN=1 ./calculinux-emulator-x86_64.AppImage --help
```

### The launcher opens but there is no guest window

The launcher needs a working display. For a serial-only session, skip the
launcher and the window:

```shell
./calculinux-emulator-x86_64.AppImage --nographic --select continuous-main
```

### The image list is empty or cannot be refreshed

The launcher needs the image index on first use. Check network access and any
proxy or CA settings. `SSL_CERT_FILE` and `CURL_CA_BUNDLE` can point at the
host's CA bundle. If the index is unreachable, already downloaded images are
still offered; `--list` shows them. To use a local index, set
`CALCULINUX_EMULATOR_INDEX_URL`.

### The download fails or the checksum does not match

Retry the download first; an interrupted download resumes from its `.part`
files:

```shell
./calculinux-emulator-x86_64.AppImage --select continuous-main
```

If the checksum still fails, the launcher discards the partial file and you
can retry. `--remove continuous-main` deletes the image **and its saved guest
changes**, so use it only after backing up anything you need from the guest:

```shell
./calculinux-emulator-x86_64.AppImage --remove continuous-main
./calculinux-emulator-x86_64.AppImage --select continuous-main
```

If the disk is full, remove an image you no longer need with `--remove`, or
clear the state directory.

### SSH connection refused

Wait until the guest has finished booting and the login prompt appears on the
serial console. Confirm that the SSH forward is enabled (`--ssh-port 2222` or
another free port, not `off`) and that nothing else is using the port. If SSH
is not available, use the serial console instead.

### My changes disappeared after an update

An image update replaces the base image and discards the overlay that was
created on the old base. This is expected. Use a separate image ID or keep a
release image for work you want to preserve, and use `--reset` only when you
want to start over.

### The first boot is slow

The first boot has to initialize the overlay and complete the first-boot
setup, and the emulator is slower than the device. Subsequent boots are
faster. For a smaller window,
use `--scale 1`; for the fastest feedback, use `--nographic`.

## See also

- [Using the Yocto SDK](sdk.md) — build applications for the target and the guest.
- [Building Calculinux](building.md) — build the qemuarm image and the AppImage.
- [Calculinux in QEMU](https://github.com/Calculinux/meta-calculinux/blob/main/docs/QEMU.md) —
  the build, boot-test, and CI details behind the emulator.
- [calculinux-emulator-launcher](https://github.com/Calculinux/calculinux-emulator-launcher) —
  the launcher source and its command-line reference.
