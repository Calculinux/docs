# Driver Config Fragments

A kernel config fragment is a `*.cfg` file with `CONFIG_…` lines. The kernel
recipe discovers every file in its `files/` directory, merges them over the
board defconfig and builds that. Adding a driver is usually one file, not a
recipe change.

## Where fragments live

```text
meta-picocalc-bsp-rockchip/recipes-kernel/linux/files/
├── base-configs.cfg      # core options the image needs
├── display.cfg           # panel, DRM, backlight
├── dto.cfg               # device-tree overlays support
├── fonts.cfg             # console fonts
├── wifi.cfg              # wireless stack and USB drivers
├── rauc.cfg, usb-gadget.cfg, remoteproc.cfg, led.cfg, rtc.cfg, ...
```

The `.bbappend` collects them with a glob, sorts them, and hands the list to
`KERNEL_CONFIG_FRAGMENTS`; there is no list to maintain. Two consequences:

- **Order matters.** Files merge alphabetically, and a later file wins for a
  symbol an earlier one set. `zz-slim.cfg` sits at the end for that reason: it
  turns things off after everything else has turned them on.
- **A fragment is a request, not a result.** Kconfig drops a symbol whose
  dependencies are not met, without a warning. See the pitfall below.

## Adding a fragment

### With menuconfig

Inside the kas environment:

```shell
bitbake virtual/kernel -c menuconfig
# choose options, save and exit
bitbake virtual/kernel -c diffconfig
```

`diffconfig` writes `fragment.cfg` into the kernel's work directory:

```shell
find build/tmp/work/*/linux-rockchip/*/fragment.cfg
```

Copy it into the layer with a descriptive name and bump the kernel `PR`:

```shell
cp .../fragment.cfg \
   meta-picocalc-bsp-rockchip/recipes-kernel/linux/files/mydevice.cfg
```

`make kernel-config FRAGMENT=mydevice` runs the two `bitbake` commands for you
and prints where the fragment is expected to end up — the copy is still manual.

### By hand

For a driver you know the symbol of, the fragment is just:

```text
CONFIG_MY_DRIVER=m
```

Use `=m` for anything that can be a module (the image installs
`kernel-modules`, so modules are included), and `=y` only for symbols Kconfig
does not allow as modules.

## The pitfall: parent symbols

Kconfig only offers a driver's symbols when the menu that contains them is
enabled. A fragment that sets a child without its parent is accepted, merged,
and then silently discarded. `wifi.cfg` had exactly this: it set
`CONFIG_RT2500USB`, `CONFIG_RT73USB` and `CONFIG_RT2800USB`, which live inside
`if RT2X00`, while never setting `CONFIG_RT2X00` — so the built kernel had
none of them, and nobody noticed until the documentation was checked against a
device.

The lesson generalises: after adding a fragment, **read the built config**, do
not trust the fragment:

```shell
# In the kernel build directory
grep -E "CONFIG_MY_DRIVER|CONFIG_ITS_PARENT" build/tmp/work/*/linux-rockchip/*/build/.config
```

or, on a booted device:

```shell
zcat /proc/config.gz | grep -E "CONFIG_MY_DRIVER|CONFIG_ITS_PARENT"
```

A symbol that is absent from `.config` is a symbol that does not exist in this
kernel version, is spelled differently, or is gated behind a parent you did not
set.

## Verifying the driver actually arrives

A built-in driver is part of the kernel image; a module becomes
`kernel-module-<name>` and lands in `/lib/modules/<uname -r>/`. On the device:

```shell
modinfo my_driver          # path, license, parameters
lsmod | grep my_driver
ls /lib/modules/$(uname -r)/kernel/drivers/...
```

If the symbol is set but the module is missing, the configuration was dropped
or the driver's `Makefile` does not build under this kernel version.

## Kernel version bumps

Any change to a fragment changes the kernel package, so bump `PR` in
`linux-rockchip_6.1.bbappend`:

```bitbake
PR = "r7"
```

That moves the version to `6.1.99-rockchip-standard-r7`, which is what makes
`opkg` install the new kernel and rebuild every module package against it —
including `picocalc-drivers`, whose package version embeds the kernel version.

## Related

- [Kernel development](kernel.md)
- [Authoring device tree overlays](device-tree-overlays.md)
- [Building Calculinux](building.md)
