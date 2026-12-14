# Kernel Development

Calculinux runs a Rockchip vendor kernel, 6.1.99, because the RK3506 needs
drivers that are not in mainline 6.1: the display panel, the keyboard MCU, the
M0 core and the audio path. Everything about the kernel is in one recipe plus
its config fragments and patches.

| Piece | Path |
|---|---|
| Recipe | `meta-picocalc-bsp-rockchip/recipes-kernel/linux/linux-rockchip_6.1.bbappend` |
| Config fragments | `.../recipes-kernel/linux/files/*.cfg` |
| Patches | `.../recipes-kernel/linux/files/*.patch` |
| Source | `github.com/Calculinux/luckfox-linux-6.1-rk3506` (pinned by `SRCREV`) |

## The version string is the kernel generation

The recipe carries `PR = "rN"` and appends it to `LINUX_VERSION_EXTENSION`, so
the kernel reports itself as `6.1.99-rockchip-standard-rN`. That suffix ends up
in three places that matter:

- `uname -r`, and therefore `/lib/modules/<version>/`;
- the kernel package names;
- `picocalc-drivers`, whose `PKGV` embeds the kernel version (see
  [Authoring device tree overlays](device-tree-overlays.md) and the driver
  packaging note there), so a kernel change produces new driver package
  versions instead of leaving the old modules "already installed".

**Bump `PR` with every kernel change** — a config fragment, a patch, a new
`SRCREV`. Without it the package version does not move and `opkg` has no reason
to replace the kernel or its modules.

## Building

Inside the kas environment (see [Building Calculinux](building.md)):

```shell
# Configure, compile and package the kernel only
bitbake virtual/kernel

# After a config change, force a rebuild of the compile step
bitbake virtual/kernel -c configure -f
bitbake virtual/kernel -c compile -f

# Interactive configuration, then a fragment of what you changed
bitbake virtual/kernel -c menuconfig
bitbake virtual/kernel -c diffconfig
```

`diffconfig` writes `fragment.cfg` into the kernel's work directory, not into
the layer:

```shell
find build/tmp/work/*/linux-rockchip/*/fragment.cfg
```

Copy that file to `meta-picocalc-bsp-rockchip/recipes-kernel/linux/files/` under
a descriptive name (see
[Driver config fragments](kernel-driver-config-fragments.md)) and bump `PR`.

## Installing a changed kernel on a device

The kernel is part of the image, so the normal path is a new image or an update
bundle. For a quick test of a rebuilt kernel, copy the modules and the image
across and reboot:

```shell
# from the build host
scp build/tmp/deploy/images/luckfox-lyra/<kernel-image>  root@device:/boot/
rsync -a build/tmp/work/.../image/lib/modules/<version>/ \
      root@device:/lib/modules/<version>/
```

`/boot` is on the read-only root filesystem, so this is for development
images only; a released image gets its kernel from the A/B slot like
everything else. Modules must match `uname -r` exactly, or they will not load.

## Patches in this tree

| Patch | Why it exists |
|---|---|
| `0001-of-configfs-overlay-interface.patch` | configfs device-tree overlay interface, so `.dtbo` files can be applied at runtime |
| `fbcon-restore-scrollback.patch` | restores scrollback in fbcon, which cruft uses |
| `lib-fonts-add-terminus-6x12.patch` | adds the Terminus 6×12 console font the image uses |
| `spi-rockchip-raise-max-sclk-to-100mhz.patch` | lets the panel SPI clock exceed the Rockchip default cap |
| `mmc-spi-fix-nullpointer-on-shutdown.patch` | avoids a crash on the SPI SD card path at shutdown |
| `btrfs-print-tree-fix-block-group-tree-string.patch` | build fix for btrfs tooling |
| `depmod-skip-when-echo.patch` | makes `depmod` tolerate the build's echo-only install |
| `btrtl-firmware-format-v2-support.patch` | accepts the newer Realtek Bluetooth firmware header |

## Device trees

Two-pass build, because the RK3506 pinctrl file carries about 3,100 labels and
compiling with `-@` naively inflates the DTB past what the bootloader can
load:

1. compile normally (no `-@`), so `/omit-if-no-ref/` strips unused nodes;
2. recompile with `-@` into a temporary file, copy only the labels listed in
   `picocalc/overlay-symbols.txt` (plus a base set) into the compact DTB, and
   repack.

That whitelist is why a new overlay referring to an unlisted label fails to
resolve — see [Authoring device tree overlays](device-tree-overlays.md).

## Checking a running kernel

```shell
uname -r                                  # 6.1.99-rockchip-standard-rN
zcat /proc/config.gz | grep CONFIG_...    # the merged configuration
cat /proc/device-tree/model               # what the DT says this board is
dmesg | grep -iE "error|fail" | head      # what the kernel complained about
```

`/proc/config.gz` is the authority for "is this driver built in": the fragments
in the tree are only a request, and a fragment that sets a child symbol without
its parent is silently dropped. That is exactly what happened to `wifi.cfg`
before the `CONFIG_RT2X00` fix, so check the built config, not the fragment.

## Related

- [Driver config fragments](kernel-driver-config-fragments.md)
- [Authoring device tree overlays](device-tree-overlays.md)
- [Building Calculinux](building.md)
- [Display & Input](../hardware/display-input.md) — the drivers this kernel carries
