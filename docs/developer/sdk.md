# Using the Yocto SDK

The Calculinux CI publishes a standard Yocto cross-compilation SDK for
application development. It is built from the same image the device runs and
contains:

- the cross toolchain (`gcc`, `g++`, `gdb`, binutils, `pkg-config`)
- the target sysroot with headers and libraries
- CMake, Meson, and Ninja
- kernel headers and source for out-of-tree modules
- the generated pkg-config and CMake/Meson toolchain files

SDKs are produced for the `main` and `develop` branches and for tagged
releases. The toolchain runs on an x86_64 or aarch64 Linux host and targets
the Luckfox Lyra (`cortexa7t2hf-neon-vfpv4`, musl).

## Download locations

SDKs are published to the Calculinux download server. Pick the feed and
subfolder that match the image you are targeting:

| Build type | Feed name | Subfolder | Example x86_64 URL |
| --- | --- | --- | --- |
| `main` continuous build | `walnascar` (current distro codename) | `continuous` | `https://opkg.calculinux.org/sdk/walnascar/continuous/x86_64/` |
| `develop` continuous build | `develop` | `continuous` | `https://opkg.calculinux.org/sdk/develop/continuous/x86_64/` |
| Tagged release (e.g., `v1.0.0`) | `walnascar` | `release` | `https://opkg.calculinux.org/sdk/walnascar/release/x86_64/` |

The `x86_64` and `aarch64` directories are **host** architectures. Both
install a toolchain that targets the Lyra. Use the directory that matches the
machine running the SDK (`uname -m`).

Each directory contains an installer and a matching `.manifest`:

| Build type | Installer name |
| --- | --- |
| Continuous build | `calculinux-sdk-luckfox-lyra-<arch>.sh` |
| Tagged release | `calculinux-sdk-luckfox-lyra-<arch>-<tag>.sh` |

Non-prerelease tags also publish an unversioned
`calculinux-sdk-luckfox-lyra-<arch>.sh` for the latest release. The manifest
lists the packages in the SDK sysroot and is useful for checking whether a
header or library is included.

!!! tip "Use the feed that matches the image"

    `main` builds, `develop` builds, and tagged releases have separate SDKs
    and separate package feeds. A library in an SDK from one feed can be a
    different version from the library on a device running another feed.
    Match the SDK to the image before debugging a link or runtime problem.

## Install the SDK

1. Download the installer and manifest for your host architecture:

    ```shell
    SDK_BASE=https://opkg.calculinux.org/sdk/walnascar/continuous
    SDK_ARCH=$(uname -m)
    SDK_FILE="calculinux-sdk-luckfox-lyra-${SDK_ARCH}.sh"

    curl -fLO "${SDK_BASE}/${SDK_ARCH}/${SDK_FILE}"
    curl -fLO "${SDK_BASE}/${SDK_ARCH}/${SDK_FILE%.sh}.manifest"
    ```

2. Choose an install location and run the installer:

    ```shell
    INSTALL_DIR="$HOME/opt/calculinux-sdk"
    chmod +x "$SDK_FILE"
    "./$SDK_FILE" -y -d "$INSTALL_DIR"
    ```

    `-y` accepts the prompts and `-d` selects the install directory. No
    `sudo` is needed when the directory is writable by your user. The
    installer needs `python3` and `xz`. The compressed installer is roughly
    800 MB; allow at least 5 GB of free space for the installed sysroot.

3. Optional: check what the SDK contains:

    ```shell
    less "calculinux-sdk-luckfox-lyra-${SDK_ARCH}.manifest"
    ```

    The manifest lists packages, not individual files. Use it to confirm that
    a library and its development package are present before you add another
    dependency.

## Activate the cross environment

Source the environment script from the install directory. If you are in a
new shell, set `INSTALL_DIR` to the directory you used above:

```shell
INSTALL_DIR="$HOME/opt/calculinux-sdk"
source "$INSTALL_DIR"/environment-setup-*
```

The exact filename includes the tune and libc. For the Lyra SDK it is:

```text
environment-setup-cortexa7t2hf-neon-vfpv4-poky-linux-musleabi
```

After sourcing, check that the cross toolchain is in use:

```shell
echo "$CC"
$CC --version
pkg-config --modversion sdl2
echo "$OECORE_TARGET_SYSROOT"
```

Useful variables from the environment:

| Variable | Meaning |
| --- | --- |
| `CC`, `CXX` | Cross compiler with the target sysroot already added |
| `GDB` | Cross debugger |
| `CROSS_COMPILE` | Toolchain prefix for kernel and bare-metal builds |
| `SDKTARGETSYSROOT` | Target sysroot inside the SDK |
| `OECORE_TARGET_SYSROOT` | Same target sysroot, as exported by the SDK |
| `OECORE_NATIVE_SYSROOT` | Host tools and CMake/Meson support files |
| `PKG_CONFIG_SYSROOT_DIR` | Sysroot that pkg-config prefixes to paths |
| `CONFIGURE_FLAGS` | Standard `--target`/`--host` flags for Autotools |

!!! warning "Do not keep `LD_LIBRARY_PATH` set"

    The SDK environment checks `LD_LIBRARY_PATH` and refuses to activate
    correctly when it is set. Unset it before sourcing the environment; the
    host libraries it points at are not the target libraries.

To make the environment persistent for a terminal session, source it from
your shell RC file or a small project script.

### Environment file name

The environment filename is built from the target package architecture,
vendor, OS, and libc/ABI:

```text
environment-setup-cortexa7t2hf-neon-vfpv4-poky-linux-musleabi
                  │                     │    │     └─ musl + EABI
                  │                     │    └─ Linux
                  │                     └─ target vendor (poky)
                  └─ target package architecture
```

The machine tune is `cortexa7thf-neon-vfpv4`; the package architecture it
produces is `cortexa7t2hf-neon-vfpv4`. The SDK uses the package architecture
in the filename. If you change the machine, tune, or libc, the filename
changes; always source the `environment-setup-*` file that is actually
present rather than typing the name from memory.

## Quick start: build and run a program

Create a small C program:

```c
// hello.c
#include <stdio.h>

int main(void)
{
    puts("Hello from Calculinux");
    return 0;
}
```

Compile it with the SDK environment active:

```shell
$CC -O2 -g hello.c -o hello
file hello
```

`file` should report a 32-bit ARM ELF executable, not an x86_64 or aarch64
host binary.

Deploy it to a Lyra over SSH:

```shell
scp hello pico@<device-ip>:/tmp/
ssh pico@<device-ip> /tmp/hello
```

SSH uses the `pico` account (`pico`/`calc` by default; see the
[USB Networking example](../getting-started/first-boot.md#usb-networking)).
The serial console accepts `root`/`root` (see
[Initial Login](../getting-started/first-boot.md#initial-login)). The `pico`
user can use `sudo`. Change the passwords after the first login.

Or deploy it to a running emulator AppImage:

```shell
scp -P 2222 hello pico@localhost:/tmp/
ssh -p 2222 pico@localhost /tmp/hello
```

The emulator is a separate QEMU machine with the same package architecture,
so a binary built with the Lyra SDK runs there too. See
[Calculinux in QEMU](https://github.com/Calculinux/meta-calculinux/blob/main/docs/QEMU.md)
for the emulator commands and limitations.

## Build with libraries

### pkg-config

The SDK sets `PKG_CONFIG_SYSROOT_DIR` and `PKG_CONFIG_PATH`, so a normal
pkg-config lookup resolves headers and libraries inside the target sysroot:

```shell
$CC hello-sdl.c -o hello-sdl $(pkg-config --cflags --libs sdl2)
```

Check a package before building against it:

```shell
pkg-config --modversion sdl2
pkg-config --cflags --libs sdl2
```

### CMake

CMake is included in the SDK. Use the generated toolchain file so CMake does
not pick the host compiler:

```shell
cmake -B build -S . \
  -DCMAKE_TOOLCHAIN_FILE="$OECORE_NATIVE_SYSROOT/usr/share/cmake/OEToolchainConfig.cmake"
cmake --build build
```

A minimal `CMakeLists.txt` is enough:

```cmake
cmake_minimum_required(VERSION 3.16)
project(hello C)

add_executable(hello hello.c)
```

Start from a clean build directory after changing the toolchain or the SDK;
CMake caches compiler paths.

### Meson

Meson and Ninja are included in the SDK. The `meson` command in the SDK is a
wrapper that adds the generated cross file and native file automatically, so
the normal Meson commands work after the environment is sourced:

```shell
meson setup build .
meson compile -C build
```

If you invoke `meson.real` directly, the cross file is
`$OECORE_NATIVE_SYSROOT/usr/share/meson/${TARGET_PREFIX}meson.cross`. A
minimal `meson.build` is enough:

```meson
project('hello', 'c')

executable('hello', 'hello.c')
```

### Autotools and plain Make

The SDK does not add a host `make` to your path. Use the `make` installed on
your Linux host; the SDK provides the cross compiler and its environment.

The SDK exports `CONFIGURE_FLAGS` with the correct `--target`, `--host`, and
`--build` values:

```shell
./configure $CONFIGURE_FLAGS
make
```

For a simple project that uses its own Makefile, pass the cross compiler
explicitly:

```shell
make CC="$CC"
```

## Deploy and run

### On a Lyra

Copy the binary and run it over SSH:

```shell
scp hello pico@<device-ip>:/tmp/
ssh pico@<device-ip> /tmp/hello
```

The image includes a shell, `scp`, and `ssh`. If you want to install it as a
package instead of copying a file, see
[Adding Packages](adding-packages.md).

### In the emulator

Start the emulator AppImage with SSH enabled (the launcher forwards localhost
port 2222 by default), then copy the binary into the guest:

```shell
scp -P 2222 hello pico@localhost:/tmp/
ssh -p 2222 pico@localhost /tmp/hello
```

The AppImage launcher forwards localhost port 2222 to the guest SSH by
default. A direct `runqemu ... slirp` session also forwards 2222 unless
`QB_SLIRP_OPT` overrides it.

The emulator runs the same `cortexa7t2hf-neon-vfpv4` packages, so the binary
does not need a separate build. Hardware-specific behavior still has to be
tested on a Lyra.

## Debug on the target

Build with debug symbols (`-g`) and keep the unstripped binary on the host.
The image includes `gdb`, so you can debug directly on the device or in the
emulator:

```shell
ssh pico@<device-ip>
gdb /tmp/hello
```

For remote debugging, install `gdbserver` on the target if it is not already
present. Run these in the target SSH session:

```shell
sudo opkg update
sudo opkg install gdbserver
```

Run the program under `gdbserver` on the target:

```shell
gdbserver :2345 /tmp/hello
```

In a second terminal on the host, open an SSH tunnel and keep it open:

```shell
ssh -L 2345:localhost:2345 pico@<device-ip>
```

In a third terminal, source the SDK environment, go to the directory with the
host build, and start the cross debugger:

```shell
source "$INSTALL_DIR"/environment-setup-*
"$GDB" ./hello
```

The host copy is the `hello` you built earlier. The `/tmp/hello` copies are on
the target and are not visible to the host gdb.

At the `(gdb)` prompt:

```text
target remote localhost:2345
```

For the emulator, start `gdbserver` through the emulator's SSH port and
forward the debugger port in the same way:

```shell
ssh -p 2222 pico@localhost gdbserver :2345 /tmp/hello
ssh -p 2222 -L 2345:localhost:2345 pico@localhost
```

`gdbserver` runs on the target, so the binary and its shared libraries must be
the target versions. Do not point the host `gdb` at host libraries.

## Install additional packages into the SDK

The SDK sysroot is a snapshot of the image's development files. If a library
is missing, prefer one of these approaches:

- **Build from source** – most projects compile cleanly inside the SDK.
- **[Rebuild the image](adding-packages.md)** – add the recipe dependency to
  `IMAGE_INSTALL` (or the apps packagegroup) so the package is part of the
  image and the SDK.
- **Extract only the development package** – a last resort for a header-only
  or self-contained dependency.

!!! warning "Experimental: extracting opkg packages into the SDK"

    Extracting packages directly into the SDK sysroot can leave the SDK in a
    state that does not match the image. Dependencies, systemd units, and
    image-specific files are not installed by the extraction. Use this only
    when you have confirmed the package and its dependencies are
    SDK-compatible.

### Extract a development package

The following example adds the SQLite development headers to the SDK sysroot.
Run it from a temporary directory, with the SDK environment active:

```shell
INSTALL_DIR="$HOME/opt/calculinux-sdk"
source "$INSTALL_DIR"/environment-setup-*
FEED=https://opkg.calculinux.org/ipk/walnascar/continuous
ARCH=$(basename "$OECORE_TARGET_SYSROOT")
ARCH=${ARCH%-poky-*}
PKG=libsqlite3-dev

WORK_DIR=$(mktemp -d)
cd "$WORK_DIR"

IPK=$(curl -fsSL "$FEED/$ARCH/" | grep -o "${PKG}_[^\"]*\.ipk" | head -1)
curl -fLO "$FEED/$ARCH/$IPK"
ar x "$IPK"
tar xf data.tar.* -C "$OECORE_TARGET_SYSROOT"

cd /
rm -rf "$WORK_DIR"
```

If the package has a runtime dependency that is not in the SDK, install the
matching runtime package on the target as well. The target and the SDK must
use the same feed and package architecture.

### Find packages

Browse the package directory for your architecture:

```shell
ARCH=$(basename "$OECORE_TARGET_SYSROOT")
ARCH=${ARCH%-poky-*}
curl -fsSL "https://opkg.calculinux.org/ipk/walnascar/continuous/$ARCH/" | grep ".ipk" | head -30
```

Or search from the host, without an SDK:

```shell
curl -fsSL https://opkg.calculinux.org/ipk/walnascar/continuous/cortexa7t2hf-neon-vfpv4/ | grep "libcurl"
```

## Build out-of-tree kernel modules

The SDK includes kernel headers and source in `usr/src/kernel/` for
out-of-tree module development. They match the kernel shipped in the
corresponding image, which keeps the module ABI aligned. The build uses the
host `make` and the SDK's cross compiler.

1. Create a simple module:

    ```c
    // hello.c
    #include <linux/module.h>
    #include <linux/init.h>

    static int __init hello_init(void)
    {
        pr_info("hello module loaded\n");
        return 0;
    }

    static void __exit hello_exit(void)
    {
        pr_info("hello module unloaded\n");
    }

    module_init(hello_init);
    module_exit(hello_exit);
    MODULE_LICENSE("GPL");
    ```

2. Add a minimal `Makefile` that uses the kernel build system:

    ```make
    obj-m += hello.o
    ```

3. Build the module with the SDK environment:

    ```shell
    INSTALL_DIR="$HOME/opt/calculinux-sdk"
    source "$INSTALL_DIR"/environment-setup-*
    KERNEL_SRC="$OECORE_TARGET_SYSROOT/usr/src/kernel"

    # Generate the headers the external-module build needs.
    ARCH=arm make -C "$KERNEL_SRC" modules_prepare

    # ARCH and CROSS_COMPILE come from the SDK environment.
    ARCH=arm make -C "$KERNEL_SRC" M="$PWD" modules
    ```

4. Copy the resulting `hello.ko` to the target and load it:

    ```shell
    scp hello.ko pico@<device-ip>:/tmp/
    ssh -t pico@<device-ip> "sudo insmod /tmp/hello.ko && sudo dmesg | tail"
    ```

Notes:

- Use an SDK from the same feed and release as the running image. A module
  built against a different kernel or configuration can fail to load or
  crash the system.
- Run `modules_prepare` once after installing or updating the SDK. It
  generates the `arch/arm/include/generated/` headers that the module build
  needs.
- If headers are missing, confirm that the SDK contains `usr/src/kernel`
  (`kernel-devsrc`). If it does not, rebuild the image and SDK with
  `kernel-devsrc` included.
- For repeated builds, keep `KERNEL_SRC` cached. The kernel tree in the SDK
  already has the correct configuration and `Module.symvers`.

## Match the SDK to the image

The SDK is a snapshot, not a live view of the package feed. Before you build:

1. Check the image version on the target:

    ```shell
    cat /etc/os-release
    ```

2. Download the SDK from the same feed and, for a release, the same tag.
3. Re-check the library versions if the target has been updated with `opkg`
   since the SDK was installed. A mismatch between the SDK headers and the
   target library is a common cause of a binary that builds but does not run.

For a release, prefer the versioned installer over the unversioned latest
name so a later release does not silently change the SDK.

## Troubleshooting

### `$CC` is empty or points at the host compiler

Source the environment in the current shell. A new terminal does not inherit
it. Check `echo "$CC"` and `$CC --version`.

### The environment script refuses to activate

Unset `LD_LIBRARY_PATH` and source the script again:

```shell
unset LD_LIBRARY_PATH
INSTALL_DIR="$HOME/opt/calculinux-sdk"
source "$INSTALL_DIR"/environment-setup-*
```

### `pkg-config` cannot find a package

Make sure the environment is active, then check the search paths:

```shell
echo "$PKG_CONFIG_SYSROOT_DIR"
echo "$PKG_CONFIG_PATH"
pkg-config --list-all | grep sdl2
```

If the package is not in the SDK, add its development package with a recipe
or extract it as described above.

### Missing headers or libraries

Confirm that the SDK contains the development package, not only the runtime
library. The `.manifest` lists packages; search it for `-dev`:

```shell
grep -i "sdl2.*dev" "calculinux-sdk-luckfox-lyra-${SDK_ARCH}.manifest"
```

If the package is missing, rebuild the image with the dependency or extract
the matching development package into the SDK sysroot.

### The binary builds but does not run on the target

Check the file type and the target:

```shell
file hello
cat /etc/os-release
```

A 32-bit ARM ELF is expected. `Exec format error` indicates that the binary
was built for the host or for a different architecture. A missing shared
library means the SDK and image versions do not match. List the needed
libraries with:

```shell
"$READELF" -d hello
```

Then confirm that those libraries exist on the target.

### CMake uses the host compiler

Pass the toolchain file explicitly and remove the old build directory:

```shell
rm -rf build
cmake -B build -S . \
  -DCMAKE_TOOLCHAIN_FILE="$OECORE_NATIVE_SYSROOT/usr/share/cmake/OEToolchainConfig.cmake"
```

### The installer still asks for confirmation

Put `-y` before any non-option argument. Flags after `--` are not parsed by
the installer's option loop:

```shell
"./calculinux-sdk-luckfox-lyra-x86_64.sh" -y -d "$INSTALL_DIR"
```

### The installer is for the wrong host architecture

Download the installer for the host, not the target:

```shell
uname -m
```

Use the `x86_64` directory on an x86_64 host and the `aarch64` directory on an
aarch64 host. Both target the Lyra.

## Updating the SDK

- Download the latest installer from the same feed and subfolder when CI
  publishes a new build or tag.
- Reinstall to a fresh directory so old and new toolchain files are not
  mixed. Update the `source` path in your shell or project script.
- Remove old build directories after updating; CMake and Meson cache compiler
  and sysroot paths.
- If a build fails after an update, re-run the installer and source the new
  environment before changing your project.

## See also

- [Building Calculinux](building.md) — build the image, the SDK, and the
  emulator AppImage.
- [Adding Packages](adding-packages.md) — package an application for the
  image and the feed.
- [Calculinux Update System](calculinux-update.md) — how the target receives
  updates.
- [Calculinux in QEMU](https://github.com/Calculinux/meta-calculinux/blob/main/docs/QEMU.md) —
  run an image without hardware.
