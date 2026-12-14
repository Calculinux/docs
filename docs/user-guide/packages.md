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
| `openssh`, `sudo` | Secure remote access in/out |
| `tmux` | Sessions that survive weak Wi-Fi |
| `gdb` | Native debugging (`strace` is in the feed) |
| `i2c-tools`, `usbutils`, `mtd-utils`, `gptfdisk` | Bus probing, USB, MTD, partitioning |
| `curl`, `wget`, `zip`/`unzip` | Transfer & archiving (`rsync` is in the feed) |
| `ffmpeg` | Audio decode/transcode pipelines (no video sink needed) |
| `links` | Text-mode web access (`amfora` is in the feed) |
| `less`, `nano`, `vim`, `man-db` | Reading & editing |
| `notcurses` + tools | Rich terminal UIs and demos |
| `netcat-openbsd` | Raw TCP/UDP sockets |

Checked against `opkg list-installed` on a 1.0.0 image; anything marked
"feed" has to be installed with `opkg install`.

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
| `libgpiod-cli` | feed | Userspace GPIO: `gpioset`, `gpioget`, `gpiofind` |
| `gdbserver` | feed | Debug Linux programs on the device from a host `gdb` |

`lmsensors-sensors` (the `sensors` command), `ltrace`, `ethtool`, `parted`,
`cryptsetup`, `smartmontools`, `nvme-cli`, `spitools`, `spidev-test`,
`openocd`, `flashrom`, `dfu-util`, `atftp`, `minicom` and `ser2net` are useful
here but are **not built** yet - see [Wanted, but not built yet](#wanted-but-not-built-yet).

## Network & hacking

| Package | Where | Notes |
|---------|-------|-------|
| `netcat-openbsd` | image | Raw TCP/UDP sockets |
| `nmap` | feed | Port scanning |
| `tcpdump` | feed | Packet capture (`opkg install tcpdump`) |
| `socat` | feed | Relay, bridge and transform byte streams |
| `inetutils-tftp` | feed | TFTP client (`iputils-ping` is in the image) |
| `mosh` | feed | Session mobility over flapping Wi-Fi; `mosh-server` is the inbound half, the client pulls Perl |

`fping`, `bmon`, `iftop`, `iperf3`, `wavemon`, `openvpn`,
`wireguard-tools`, `dnsmasq`, `irssi` and `sshfs-fuse` are not built yet; see
[Wanted, but not built yet](#wanted-but-not-built-yet).

## Firmware & reverse engineering

`gdb` and `strace` are in the image, and `gdbserver` is in the feed, so
on-device dynamic work needs nothing extra. `python3` (`python3-core`) is in the
image for glue scripts. `python3-binwalk` (the `binwalk` command) and `hexedit`
are not built yet. Disk is plentiful, so large extracted trees belong in
`/data`.

## Media (audio only)

With no display server there is no sensible video sink, so the media set is
audio-only. `ffmpeg` is in the image for decode/transcode pipelines; `mpg123`
and `sox` are not built yet. `mpv` was evaluated and rejected: `--vo=drm` can
render without a display server, but full-frame video on the 320×320
framebuffer and 128 MB RAM is a poor trade.

## Games & entertainment

In the image: `notcurses` + demo tools, RetroArch (`picoarch`) with the
libretro core set, `dosbox-x`, `glkterm`/`glkcli`, `mmb4l`. In the feed:
`tic-80`, `basilisk-ii`, `bombadillo`, `circumflex`, `x48ng`, `amfora`.
`cmatrix` is not built yet - it is decorative and burns CPU, so a demo, not a
companion.

## Development on the device

`packagegroup-core-buildessential` is in the image (GCC, make, autoconf,
automake, libtool, binutils), as are `gdb`, `git` and `ncurses-tools`. The feed
adds `cmake`, `valgrind`, `python3` with `python3-pip`, `lua` and `gdbserver`.
`meson` and `ninja` are not built yet. Compiling on-device is a supported
workflow; keep build trees in `/data` (never the read-only rootfs) and expect
linker spikes on large C++ jobs - watch `free` while you build.

## Wanted, but not built yet

Curated packages that have no IPK today, because no recipe exists in the
pinned layers or it is not in `packagegroup-meta-calculinux-apps`. `opkg
install` fails for every one of them until a recipe lands.

- **Serial/hardware**: `minicom`, `ser2net`, `atftp`, `flashrom`, `dfu-util`,
  `openocd`, `parted`, `cryptsetup`, `smartmontools`, `nvme-cli`, `ltrace`,
  `ethtool`, `spitools`, `spidev-test`, `lmsensors-sensors`
- **Network**: `fping`, `bmon`, `iftop`, `iperf3`, `wavemon`,
  `openvpn`, `wireguard-tools`, `dnsmasq`, `irssi`, `sshfs-fuse`
- **Firmware/RE**: `python3-binwalk`, `hexedit`
- **Media**: `mpg123`, `sox`
- **Games**: `cmatrix`
- **Development**: `meson`, `ninja`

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
