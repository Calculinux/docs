# Installation Guide

This guide covers how to install Calculinux on your PicoCalc with Luckfox Lyra SBC.

## Overview

The installation process involves:

1. Obtaining the Calculinux image
2. Flashing it to a microSD card
3. Installing the Luckfox Lyra in your PicoCalc (if not already done)
4. Booting the system

!!! tip "Try Calculinux before you flash"

    You can boot a published Calculinux image in QEMU without a PicoCalc or
    an SD card. See [Running Calculinux in the Emulator](../developer/emulator.md)
    to try the system and its packages first.

## Prerequisites

Before starting, ensure you have:

- ✅ Luckfox Lyra SBC (installed in PicoCalc)
- ✅ MicroSD card (8GB minimum, 16GB+ recommended)
- ✅ SD card reader
- ✅ Computer (Linux, macOS, or Windows)
- ✅ Stable internet connection
- ✅ About 500 MB free disk space for the download, plus ~7 GB while you
  extract and write it (the image is 7.01 GiB uncompressed)

## Step 1: Download Calculinux Image

### Official Releases

Download the latest Calculinux image from:

**GitHub Releases**: [https://github.com/Calculinux/meta-calculinux/releases](https://github.com/Calculinux/meta-calculinux/releases)

Download the Calculinux image file:

| Image Name | Description |
|------------|-------------|
| `calculinux-image-luckfox-lyra.rootfs.wic.gz` | Complete Calculinux system image |

Additional files you may find:

| File Name | Description |
|-----------|-------------|
| `calculinux-bundle-luckfox-lyra.raucb` | RAUC update bundle (for updating existing installations) |
| `*.manifest` | Build manifest with package list |

!!! info "Single Image Design"
    Calculinux provides a single console-based image suitable for all RAM configurations (64MB, 128MB, 256MB). Additional software can be installed via the package manager as needed.

### Verify Download

After downloading, verify the image integrity:

```shell
# On Linux/macOS
sha256sum calculinux-*.wic.gz

# On Windows (PowerShell)
Get-FileHash calculinux-*.wic.gz -Algorithm SHA256
```

Compare with the SHA256 hash on the release page.

### Extract Image

The release asset is gzip-compressed (`.wic.gz`):

```shell
# Linux/macOS
gunzip calculinux-*.wic.gz
# or: gzip -d calculinux-*.wic.gz

# Or using 7-Zip on any platform
7z x calculinux-*.wic.gz
```

[balenaEtcher](https://www.balena.io/etcher/) and Rufus both write the
`.wic.gz` directly, so you only need to decompress for `dd`.

## Step 2: Flash SD Card

!!! danger "Data Loss Warning"
    Flashing will **erase all data** on the SD card. Make sure you've selected the correct device!

### Option A: Using Balena Etcher (Recommended for Beginners)

1. **Download Balena Etcher**: [https://www.balena.io/etcher/](https://www.balena.io/etcher/)
2. **Install and launch** Etcher
3. **Insert SD card** into card reader
4. In Etcher:
   - Click "Flash from file" and select Calculinux image
   - Click "Select target" and choose your SD card
   - Click "Flash!"
5. **Wait for completion** and verification

### Option B: Using dd (Linux)

!!! warning "Dangerous Command"
    Double-check the device name! Using the wrong device will destroy your data.

    This block is GNU `dd` with `lsblk`. On macOS use `diskutil list`, `dd` with
    `/dev/rdiskN` instead of `/dev/diskN`, and `bs=4m` (BSD `dd` has no
    `status=progress`); Etcher is the easier path there.

```shell
# 1. Insert SD card and identify device
lsblk
# Look for your SD card (usually /dev/sdX or /dev/mmcblkN)

# 2. Unmount the device if mounted
sudo umount /dev/sdX*

# 3. Flash the image
sudo dd if=calculinux-*.wic of=/dev/sdX bs=4M status=progress conv=fsync

# 4. Sync to ensure all data is written
sync
```

### Option C: Using Rufus (Windows)

1. **Download Rufus**: [https://rufus.ie/](https://rufus.ie/)
2. **Launch Rufus** (may require admin rights)
3. **Insert SD card**
4. In Rufus:
   - Device: Select your SD card
   - Boot selection: Click "SELECT" and choose image
   - Partition scheme: **GPT**
   - File system: whatever Rufus picks (the image overwrites it)
   - Write the image in DD mode if Rufus offers the choice
5. Click "START" and confirm

### Option D: Using Win32DiskImager (Windows)

1. **Download**: [Win32 Disk Imager](https://sourceforge.net/projects/win32diskimager/)
2. **Install and launch** as administrator
3. **Insert SD card**
4. In Win32DiskImager:
   - Select image file
   - Choose correct device
   - Click "Write"
5. **Wait for completion**

### Verify Flashing

After flashing:

```shell
# Linux/macOS - verify partition table
sudo fdisk -l /dev/sdX   # or: lsblk -f

# Should show a GPT table with five partitions:
# - ubootenv     (~1 MB, no filesystem - raw U-Boot environment)
# - ROOT_A, ROOT_B (ext4, ~2 GB each)
# - SWAP          (~1 GB)
# - OVERLAY_DATA  (ext4)
# There is no FAT32 boot partition.
```

!!! danger "Critical: External SD Card Partition Conflicts"
    **Before booting**, ensure any external SD card inserted in your PicoCalc does **not** contain partition labels that conflict with Calculinux system partitions.

    **Critical labels to avoid**: `OVERLAY_DATA`, `ROOT_A`, `ROOT_B`, `SWAP`
    
    **Why this matters**: During boot, the preinit script searches for the `OVERLAY_DATA` partition **by label** to mount persistent storage. If an external SD card has a duplicate label (e.g., from another Calculinux installation), the query returns **multiple partitions**, causing the mount process to fail. The system then boots in **read-only mode** with no ability to save any changes.
    
    **Solutions**:
    
    - ✅ Remove external SD cards during first boot
    - ✅ Reformat external SD cards with unique labels before use
    - ✅ Never insert SD cards with Calculinux installations as external storage
    - 📖 See [Troubleshooting: System Read-Only / Overlayfs Issues](../troubleshooting/common-issues.md#system-read-only-overlayfs-failure) for recovery

## Step 3: Hardware Installation {#step-3-hardware-installation}

If you haven't already installed the Luckfox Lyra in your PicoCalc, follow the [Hardware Modifications](../hardware/modifications.md) guide.

If your Luckfox Lyra has SPI NAND, you **must** erase it:

```shell
# See Hardware Modifications guide for detailed instructions
# Or Boot Problems troubleshooting page
```

Quick checklist:

- [ ] Luckfox Lyra installed in PicoCalc
- [ ] Connector properly seated
- [ ] SPI NAND erased (if present)
- [ ] Case reassembled
- [ ] SD card inserted in Luckfox Lyra

## Step 4: First Boot

1. **Insert the flashed SD card** into the Luckfox Lyra
2. **Connect USB-C power** (5V/2A minimum)
3. **Power on** the device

### What to Expect

**Initial boot timing**:

- First boot: 2-3 minutes (the overlay partition is grown and checked)
- Subsequent boots: 15-30 seconds

**Visual indicators**:

- Power LED should light up
- Display may show boot messages
- Initial splash screen
- Login prompt (console-only, no GUI)

### Boot Messages

You should see:

The kernel is 6.1.99, so the first lines look like this (taken from a real
boot; timings will differ):

```text
[    4.920968] Booting Linux on physical CPU 0xf00
[    4.920997] Linux version 6.1.99-rockchip-standard-r5 ...
[    4.921438] OF: fdt: Machine model: Luckfox Lyra
...
[   12.071048] picocalc_mfd 2-001f: PicoCalc MFD initialized at I2C address 0x1f ...
[   12.433724] picocalc_mfd_bkl ...: LCD backlight registered successfully
[   12.462834] [drm] Initialized ili9488_picocalc 1.0.0 ... for spi0.0 on minor 0
[   12.836304] Console: switching to colour frame buffer device 53x26
```

The login banner is the distribution name and version:

```text
Calculinux PicoCalc Edition
====================
Version : 1.0.0
Codename: walnascar
Machine : luckfox-lyra
...
luckfox-lyra login:
```

!!! success "Success!"
    If you see a login prompt, congratulations! Calculinux is running.

### Troubleshooting Boot Issues

If the system doesn't boot:

**No display activity**:

- Check power supply (try different cable/adapter)
- Verify SD card is inserted correctly
- See [Boot Problems](../troubleshooting/common-issues.md#boot-problems)

**Boots but hangs**:

- Wait 2-3 minutes (first boot may take longer)
- Check SD card integrity
- Try reflashing the image

**Display shows errors**:

- Note the error messages
- Check [Troubleshooting](../troubleshooting/common-issues.md)
- Search forum for similar issues

## Step 5: Initial Login

After successful boot, you'll see a login prompt.

!!! info "Login Credentials"
    For default usernames and passwords, see the [First Boot guide](first-boot.md#initial-login).

!!! danger "Change Passwords"
    Immediately change all default passwords after first login. See [First Boot - Initial Configuration](first-boot.md#initial-configuration).

## Post-Installation

After successful login, follow the [First Boot guide](first-boot.md) for:

1. Changing default passwords
2. Setting system time
3. Checking system status
4. Configuring network (if needed)
5. Updating package database

## Filesystem Expansion (Automatic)

!!! success "No Action Required"
    The overlayfs partition is **automatically expanded** during first boot to use all available space on your SD card (leaving 10% free). No manual intervention is needed.

## Multiple SD Cards

You can create multiple SD cards for different purposes:

- **Development**: Full tools, larger packages
- **Production**: Minimal, stable release
- **Testing**: Experimental features
- **Backup**: Stable known-good configuration

Just flash different images or clone a working card:

```shell
# Clone a working SD card
sudo dd if=/dev/sdX of=backup.img bs=4M status=progress

# Later, restore it
sudo dd if=backup.img of=/dev/sdX bs=4M status=progress
```

## Pre-Installed Software

Calculinux comes with a console-based environment including:

### System Utilities

- **Shell**: bash (also `/bin/sh`, via the `dash` alternative on a current image)
- **Editors**: vi, nano, vim
- **Development**: gcc, g++, make, autoconf, git, gdb
- **Package Management**: opkg with online repositories

### Network Tools

- **WiFi**: iwd with `uwific` (TUI) and `iwctl`
- **Utilities**: curl, wget, links (text browser), openssh
- **Debugging**: iw, htop, systemd-analyze

### System Management

- **Update System**: RAUC (A/B partition updates)
- **Storage**: e2fsprogs, mtd-utils, cloud-utils-growpart
- **Hardware**: i2c-tools, usbutils

### Additional Features

- **Filesystem**: Overlayfs for read-only root with persistent overlay
- **Console Font**: Terminus font for better readability
- **Keyboard**: Full keyboard mapping support

!!! info "No GUI/Desktop"
    Calculinux is **console-only** with no graphical desktop environment. All
    interaction is via the text terminal.

## Customization

After installation, you can customize your system:

- Install additional packages: See [Package Management](../user-guide/package-management.md)
- Set up development: See [Developer Guide](../developer/overview.md)
- Add applications: See [Applications](../user-guide/applications.md)

## Building Your Own Image

Instead of using pre-built images, you can build your own:

1. Follow [Yocto Setup](../developer/yocto-setup.md)
2. Customize configuration
3. Build image: [Building Calculinux](../developer/building.md)
4. Flash your custom image

## Updating Calculinux

To update an existing installation:

The system itself is updated by a RAUC A/B bundle, not by `opkg upgrade`:

```shell
sudo cup install     # download, verify, prefetch, install the new slot
sudo reboot
```

`opkg update && opkg upgrade` only refreshes the packages you installed on top
of the image, and can leave them behind the new image's kernel and libc. See
[Updates](../user-guide/updates.md) for the full flow and
[Package Management](../user-guide/package-management.md) for `opkg`.

## Backup Strategies

Protect your work:

### Full SD Card Backup

```shell
# Backup entire SD card
sudo dd if=/dev/sdX of=calculinux-backup.img bs=4M status=progress

# Compress to save space (the file you just wrote is .img)
gzip calculinux-backup.img
```

### Filesystem Backup

```shell
# Backup home directory
tar czf home-backup.tar.gz /home

# Backup configuration
tar czf etc-backup.tar.gz /etc
```

## Common Installation Issues

### SD Card Not Recognized

- Try different card reader
- Test SD card on another device
- Format card first: `sudo mkfs.fat -F 32 /dev/sdX`

### Image Won't Flash

- Verify image integrity (checksum)
- Try different flashing tool
- Check SD card isn't write-protected

### Boot Loops

- SPI NAND not erased (most common)
- Corrupted image
- Faulty SD card
- Insufficient power

See [Troubleshooting](../troubleshooting/common-issues.md) for solutions.

## Next Steps

Now that Calculinux is installed:

- Continue to [First Boot](first-boot.md) guide
- Learn [Quick Start](quick-start.md) basics
- Explore [User Guide](../user-guide/basic-usage.md)

## Getting Help

If you encounter problems:

1. Check [Troubleshooting](../troubleshooting/common-issues.md)
2. Search [Forum](https://forum.clockworkpi.com/t/luckfox-lyra-on-picocalc/16280)
3. Ask in community chat
4. Open [GitHub issue](https://github.com/Calculinux/meta-calculinux/issues)

Include in your help request:

- Image variant and version
- SD card brand/size
- Luckfox Lyra version (RAM, NAND)
- Exact error messages
- What you've already tried
