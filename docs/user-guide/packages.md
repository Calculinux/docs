# Recommended Packages

Curated software for the PicoCalc's three personas — **gaming, network hacking,
and hands-on hardware modding** — guided by three pragmatic principles:

1. **Terminal-first.** The display and RAM make GUI use impractical for most
   of what people do on this box, so this guide favors terminal tooling — and
   SDL apps that render straight to the DRM framebuffer (RetroArch, TIC-80,
   libretro cores) are a recognized second citizen. That is a matter of
   priorities, not policy: a lightweight Wayland compositor plus a few small
   apps is totally fair game. Such packages are accepted into the tree; we
   just don't curate around that path, since so far almost nobody has tried
   it on this hardware.
2. **RAM is the scarce resource; flash is not.** Big SD cards are cheap, so a
   large binary that only runs on demand is fine. Resident daemons, heavy
   desktop stacks, and idle caches are what hurt.
3. **Standard tooling.** Calculinux is moving away from busybox in favor of
   standard GNU/POSIX tools; the package feed carries the replacement set.

Those are curation notes, not boundaries. **Calculinux has no usage rules**:
whatever people manage to make this hardware do is a success, and this
document tells you where the device will struggle, not what it may be used
for. If a package works on this box and landing it in the tree doesn't
regress someone else's setup, it's welcome.

Everything a user can [`opkg install`](package-management.md) must be built
into `calculinux-image` (baked in, RAUC-managed) **or** listed in
`packagegroup-meta-calculinux-apps` (built and published to the opkg feed).
Only one of those two places actually produces installable IPKs.

## What ships in the base image

| Package | Role |
|---------|------|
| `picocom` | Serial terminal (UART for SBC bring-up, flashing, consoles) |
| `inetutils-telnet` | Standards telnet client (protocol negotiation; no busybox dependency) |
| `openssh`, `sudo` | Secure remote access in/out |
| `tmux` | Sessions that survive weak Wi-Fi |
| `gdb`, `strace` (image/feed) | Native debugging |
| `i2c-tools`, `usbutils`, `mtd-utils`, `gptfdisk` | Bus probing, USB, MTD, partitioning |
| `curl`, `wget`, `rsync`, `zip`/`unzip` | Transfer & archiving |
| `ffmpeg` | Audio decode/transcode pipelines (no video sink needed) |
| `links` (image), `amfora` (feed) | Text-mode web access |
| `less`, `nano`, `vim`, `man-db` | Reading & editing |
| `notcurses` + tools | Rich terminal UIs and demos |

`busybox` is no longer installed: the standard GNU/POSIX tools below replace
its applets. Do **not** write new tooling assumptions on busybox applets.

## Standard coreutils (the busybox replacements)

Installed in the image through `packagegroup-calculinux-base-utils` and the
image's own entries:

- `coreutils` — `cp`, `mv`, `rm`, `cat`, `ls`, `date`, `stat`, `df`, …
- `dash` — minimal POSIX `/bin/sh`
- `gawk`, `sed`, `tar`, `findutils`, `grep`, `diffutils`
- Compressors/archivers: `gzip`, `bzip2`, `xz`, `cpio`; `zstd` is in the feed
- `procps` — `ps`, `top`, `free`, `vmstat`, `watch`, `sysctl`
- `iputils-ping` — standard `ping`; `inetutils-tftp` is in the feed
- `cronie` is available in the layers; the busybox-cron replacement and the
  DHCP (`udhcpc` → systemd-networkd) and udev (`busybox-mdev` → systemd udev)
  migrations are tracked separately — dropping busybox is a configuration
  change, not just a package swap.

## Serial & hardware modding

| Package | Where | Why |
|---------|-------|-----|
| `picocom` | image | Primary serial terminal: SBC UARTs, MCU consoles, flashing helpers |
| `minicom` | feed | Scripting/logging-oriented alternative serial client |
| `ser2net` | feed | Expose a UART over TCP so `telnet host 2323` reaches the wire |
| `atftp` | feed | TFTP client: pull firmware dumps off the box over Wi-Fi (`atftpd` is the server package) |
| `libgpiod-cli` | feed | Userspace GPIO: `gpioset`, `gpioget`, `gpiofind` |
| `flashrom` | feed | EEPROM/BIOS-class flash reading & programming |
| `dfu-util` | feed | DFU (USB) device flashing |
| `openocd` | feed | JTAG/SWD debug & flashing (on demand; not a resident service) |
| `gdbserver` | feed | Debug Linux programs on the device from host `gdb`; bare-metal MCUs need `openocd`/`probe-rs` |
| `parted`, `cryptsetup` | feed | Partitioning; LUKS for an encrypted `/data` volume |
| `smartmontools`, `nvme-cli` | feed | Health probing of USB HDD/NVMe drives |
| `ltrace`, `ethtool` | feed | Trace userspace syscalls; debug USB-Ethernet links |
| `spitools`, `spidev-test` | feed | spidev userspace: `spi-config`/`spi-pipe`; `spidev_test` |

`lmsensors-sensors` (the `sensors` command for hwmon temperature/battery
readings) is in the feed. Planned recipes (want the package, need the `.bb`
first): `spi-tools` (spidev userspace), `probe-rs`, `python3-esptool`,
`bossac` — see [Roadmap](#roadmap-packages-that-still-need-recipes).

## Network & hacking

| Package | Where | Notes |
|---------|-------|-------|
| `nmap`, `tcpdump`, `socat`, `fping` | feed | Scanning, capture, raw sockets, probing (`netcat-openbsd` is in the image) |
| `bmon`, `iftop`, `iperf3` | feed | Bandwidth visibility & benchmarking |
| `wavemon` | feed | Wi-Fi signal levels, packet statistics and interface settings |
| `mosh` | feed | Session mobility over flapping handheld Wi-Fi; pairs with `openssh` |
| `openvpn` | feed | Lab VPN access (client use; runs while connected) |
| `wireguard-tools` | feed | WireGuard CLI — requires the kernel `wireguard` module |
| `dnsmasq` | feed | Small DNS/DHCP for hotspot/router experiments (small resident daemon) |
| `irssi` | feed | IRC in the terminal |
| `inetutils-tftp` | feed | Standard TFTP client (`iputils-ping` is in the image) |
| `sshfs-fuse` | feed | Mount a lab PC's filesystem over SSH (pulls fuse) |

Planned recipes: `hydra`, `radare2` (or the actively developed fork `rizin`),
`tor` + `proxychains` (Tor is a resident process, ~tens of MB — weigh it),
`john` (offline cracking; disk-cheap, on-demand).

## Firmware & reverse engineering

`python3-binwalk` (feed; provides the `binwalk` command) for firmware
extraction/carving, `hexedit` for surgical byte
editing, `gdb`/`gdbserver` for dynamic work, `strace` for observing live
targets, `python3` + `pip` for glue scripts. Disk is plentiful, so large
extracted trees belong in `/data`.

## Media (audio only)

With no display server there is no sensible video sink, so the media set is
audio-only: `mpg123` (fast MP3 playback) and `sox` (record/convert/filter).
`ffmpeg` is already in the image for decode/transcode pipelines. `mpv` was
evaluated and rejected: `--vo=drm` can render without a display server, but
full-frame video on the 320x320 framebuffer and 128 MB RAM is a poor trade;
the media set therefore stays audio-only. `wavemon` is a Wi-Fi monitor, not an
audio tool — it lives in the networking set.

## Games & entertainment

Ships or is already in the feed: `notcurses` + demos, `tic-80`, RetroArch
(`picoarch`) with the libretro core set, `dosbox-x`, `basilisk-ii`,
`bombadillo`, `circumflex`, `glkterm`/`glkcli` (interactive fiction),
`mmb4l`, `x48ng`. New from the feed: `cmatrix`
(decorative; burns CPU — a demo, not a companion).

Classic terminal games worth a small recipe each: `tetrinet` (LAN
multiplayer — two PicoCalcs on the same Wi-Fi), `bsdgames`, `fortunes`,
`cowsay`, `neofetch`, `tss`, `lolcat`.

## Development on the device

`packagegroup-core-buildessential` is in the image (GCC, make, autoconf,
automake, libtool, binutils); the feed adds `cmake`, `meson`, `ninja`,
`python3` + `pip`, `lua`, `valgrind`. Compiling on-device is a supported
workflow; keep build trees in `/data` (never the read-only rootfs) and expect
linker spikes on large C++ jobs — watch `free` while you build.

## Outside the curated focus

Observations about where this hardware struggles — not limits. The device has
no forbidden uses; if a package runs here, or a recipe lands that works here
and regresses nobody else's setup, it belongs. The notes below predict what
you'll experience, not what you're allowed.

- **Heavier graphical stacks** — Xorg, desktop environments,
  Chromium/Electron-class browsers, JVM/.NET apps can run if you can get them
  running; we just won't carry a desktop-sized stack in the curated set on a
  board whose tested configuration carries 128 MB of RAM. A small Wayland
  compositor with a few apps is the well-trodden middle path here.
- **Video playback** — `mpv --vo=drm` and SDL players can render straight to
  the framebuffer without a display server, but full-frame video on this panel
  and RAM budget is a poor trade. An SDL-based player is conceivable the way
  RetroArch is; no one has asked for one yet, and that stands to change.
- **Heavy resident daemons** (sync engines, indexing daemons) — run jobs on
  demand instead; idle RAM is the tax.
- **Swap on the SD card** — write amplification; if OOM pressure ever demands
  swap, prefer `zram` (compressed, RAM-backed).

## Roadmap: packages that still need recipes

None of these exist in the pinned layer set, so they cannot be added to the
feed until a recipe lands in `meta-calculinux-apps`:

| Package | Purpose | Expected effort |
|---------|---------|-----------------|
| `fzf` | Fuzzy finder for files/commands/history | small (cargo; Rust 1.92 already in the tree) |
| `bat` | Syntax-highlighted `cat` | small (cargo) |
| `python3-esptool` | Flash ESP8266/ESP32 boards | small (pip recipe via meta-python) |
| `probe-rs` | Flash/debug Cortex-M, RP2040, nRF via probe | medium (cargo, long build) |
| `picotool` | Flash RP2040 in BOOTSEL | small (plain tarball) |
| `bossac` | Program SAM (Atmel/Microchip) boards | small (plain tarball) |
| `tcc` | TinyCC — instant C iteration loops | small (autotools) |
| `hydra` | Online password/credential auditing | small (autotools) |
| `radare2` / `rizin` | Static RE framework | medium (autotools, sizable) |
| `tor` + `proxychains` | Anonymous outbound; route CLI tools through SOCKS | small (autotools); Tor is a resident process |
| `tetrinet`, `bsdgames`, `fortunes`/`cowsay`/`neofetch`, `tss`, `lolcat` | Terminal games & character | small (C / shell scripts) |
| `john`, `masscan`, `restic`, `mfr` | Optional: offline cracking, parallel scanning, deduped backups, Pi imaging | varies |

Conventions when adding these: recipe in the matching `recipes-*` subdirectory
of `meta-calculinux-apps` (following the existing naming like
`amfora_git.bb`), then one line in `packagegroup-meta-calculinux-apps` so CI
publishes the IPK to the feed.

That list doubles as the acceptance bar for any community-contributed
package, and it is deliberately small: it builds in the pinned layer set, it
doesn't file-conflict with what ships, and it doesn't force heavy dependency
chains onto
every image. Clear that bar and the package ships to the feed — what people
do with it afterwards is up to them.
