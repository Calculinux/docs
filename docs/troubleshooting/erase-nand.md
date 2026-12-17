# Erasing SPI NAND Flash

This guide explains how to erase the SPI NAND flash memory on Luckfox Lyra boards that include onboard flash storage.

!!! danger "Critical Warning: Data Loss"
    **Erasing SPI NAND will permanently delete ALL data stored on the NAND flash.** This action cannot be undone. Ensure you have backups of any important data before proceeding.

## Why Erase SPI NAND?

The Luckfox Lyra boot process prioritizes SPI NAND flash over SD cards. If your board has SPI NAND with existing firmware:

- The board boots the NAND firmware instead of your Calculinux SD card
- Your SD card is ignored even if properly flashed
- The booted vendor kernel can mount a Calculinux rootfs partition without the Calculinux kernel, device tree, or init, so the display may work while the keyboard, audio, networking, and `/data` overlay do not
- You must erase the NAND to enable SD card booting

## Which Boards Have SPI NAND?

| Board Model | SPI NAND | Notes |
|-------------|----------|-------|
| **Luckfox Lyra (Base)** | ❌ No | SD card only |
| **Luckfox Lyra B** | ✅ Yes | 256MB SPI NAND |
| **Luckfox Lyra Plus** | ✅ Yes | 256MB SPI NAND |
| **Luckfox Lyra Ultra/Ultra W** | N/A | Uses eMMC, not NAND |
| **Luckfox Lyra Zero W** | Varies | Check your specific model |
| **Luckfox Lyra Pi** | Varies | Check your specific model |

## Checking If You Have SPI NAND

**Visual inspection:**

- Look for an additional chip on the board labeled "SPI NAND" or similar
- Check your purchase order/product specifications

**Product documentation:**

- Refer to the [Luckfox Lyra documentation](https://wiki.luckfox.com/Luckfox-Lyra/) for your specific model

**From a booted Linux prompt:**

```shell
cat /proc/mtd
```

An SPI NAND board normally shows a 256 MiB device named `spi-nand0`:

```text
dev:    size   erasesize  name
mtd0: 10000000 00020000 "spi-nand0"
```

## Erasure Methods

Use whichever method matches the board state and computer you have available. None of them require the Luckfox SDK.

| Situation | Method |
|-----------|--------|
| Board boots Linux with `/dev/mtd0` and `flash_erase` installed | [Erase from the device](#method-1-erase-from-the-device-linux-shell) |
| Windows PC | [RKDevTool standalone](#method-2-windows-standalone-rkdevtool) |
| Linux or macOS PC | [rkdeveloptool in Loader mode](#method-3-linux-or-macos-rkdeveloptool) |
| U-Boot prompt with MTD commands | [U-Boot `mtd`](#method-4-u-boot-mtd-command) |

### Method 1: Erase From the Device (Linux shell)

If the board boots **any** Linux system, it may expose the SPI NAND as an MTD device. This works even when the booted kernel is an old vendor kernel, provided that the kernel exposes an MTD device and `flash_erase` is available on the rootfs.

On the device, check for the MTD device and `flash_erase`:

```shell
cat /proc/mtd
ls -l /dev/mtd*
command -v flash_erase
```

`flash_erase` is part of `mtd-utils`, which is not installed in the base Calculinux image. If the writable overlay is working and `/dev/mtd0` exists, install it first:

```shell
opkg update
opkg install mtd-utils
```

If `cat /proc/mtd` shows `spi-nand0` (normally `/dev/mtd0`) and `flash_erase` is now available, erase the whole device:

```shell
flash_erase /dev/mtd0 0 0
sync
reboot
```

Replace `/dev/mtd0` with the MTD node for `spi-nand0` if it has a different number. The arguments `0 0` mean "start at block 0 and erase to the end of the device." Wait for the command to finish without interrupting power, check that it exits without an error, then reboot.

!!! note "If the device does not expose MTD or lacks flash_erase"
    If `/proc/mtd` is empty or `/dev/mtd0` is missing, the booted kernel does not provide access to the NAND. If the rootfs is read-only (for example, booted by the stale vendor kernel with `/data` not mounted), `opkg install mtd-utils` cannot persist and on-device erase is unavailable. In either case, use a PC method below.

### Method 2: Windows (Standalone RKDevTool)

These are the standalone Rockchip tools. You do **not** need the Luckfox SDK or a Luckfox firmware image to erase the flash.

#### Step 1: Download the tools

Download both archives from the [Calculinux Luckfox-Lyra-docs fork](https://github.com/Calculinux/Luckfox-Lyra-docs/tree/main/Tools), which keeps the Luckfox tools available even if upstream removes them:

- `DriverAssitant_v5.13.zip`
- `RKDevTool_Release_v3.31.zip`

If those filenames have changed, download the current Driver Assistant and RKDevTool archives from the same directory.

#### Step 2: Install the driver

1. Extract `DriverAssitant_v5.13.zip`
2. Run `DriverInstall.exe`
3. Click "Install Driver"
4. Restart the computer after installation completes

#### Step 3: Enter Loader mode

1. Extract and open RKDevTool
2. Disconnect the Luckfox Lyra from USB
3. Hold down the **BOOT** button on the board
4. While holding BOOT, connect a data-capable USB-A to USB-C cable to the PC
5. Wait 2-3 seconds, then release BOOT

Alternative if the board is already connected:

1. Hold down the **RESET** button
2. Press and hold the **BOOT** button
3. Release RESET, wait 2 seconds
4. Release BOOT

RKDevTool should display `Found One LOADER Device`. In Windows Device Manager, the board should appear as `Rockusb Device` under "Universal Serial Bus controllers". If it appears as `ADB Interface` or another device, try a different data cable or USB port.

#### Step 4: Erase the NAND flash

1. In RKDevTool, open the **Advanced Function** (高级功能) tab
2. Click **Erase Flash** (擦除Flash)
3. Wait for `Erase Flash Success`

No `update.img` or firmware file is needed for this erasure step.

#### Step 5: Boot Calculinux

1. Disconnect the USB cable
2. Insert the Calculinux SD card
3. Power on the board

### Method 3: Linux or macOS (rkdeveloptool)

[rkdeveloptool](https://github.com/rockchip-linux/rkdeveloptool) is the open-source Rockchip USB flashing tool. In **Loader mode** it can erase the flash without a separate loader file.

#### Install rkdeveloptool

On Linux:

```shell
# Debian/Ubuntu
sudo apt install rkdeveloptool

# Fedora
sudo dnf install rkdeveloptool
```

Or build it from source on Linux or macOS:

```shell
# Linux build dependencies
sudo apt install git build-essential pkg-config libudev-dev libusb-1.0-0-dev dh-autoreconf

git clone https://github.com/rockchip-linux/rkdeveloptool.git
cd rkdeveloptool
./autogen.sh
./configure
make
sudo make install
```

On macOS, install the build dependencies with Homebrew (`brew install libusb pkg-config autoconf automake libtool`) before running `./autogen.sh`.

#### Enter Loader mode and erase

1. Disconnect the board from USB
2. Hold down the **BOOT** button
3. Connect a data-capable USB-A to USB-C cable to the PC
4. Wait 2-3 seconds, then release BOOT
5. Find the device and confirm it reports `Loader` mode:

   ```shell
   rkdeveloptool ld
   ```

6. Erase the flash and reset the board:

   ```shell
   sudo rkdeveloptool ef
   sudo rkdeveloptool rd
   ```

`rkdeveloptool ef` prints `Erasing flash complete.` when finished. Wait for it to complete before running `rd`.

If `rkdeveloptool ld` reports `MaskROM` instead of `Loader`, the ROM needs a board-matched loader downloaded before it can erase. In that case use the Windows RKDevTool method, or enter Loader mode with the BOOT button method above.

#### Alternative: Luckfox upgrade_tool

Standalone builds are also available in the same [Calculinux Luckfox-Lyra-docs fork](https://github.com/Calculinux/Luckfox-Lyra-docs/tree/main/Tools):

- `upgrade_tool_v2.17.zip` (Linux x86_64)
- `upgrade_tool_v2.44_for_mac.zip` (macOS)

Extract and run `./upgrade_tool ld` to list devices. The upgrade_tool manual's erase command takes a board-matched loader or firmware file while in MaskROM mode:

```shell
./upgrade_tool ef <loader-or-firmware-file>
```

The standalone archive does not include a loader, so in Loader mode `rkdeveloptool ef` above is the simpler no-loader option.

### Method 4: U-Boot `mtd` Command

If you can reach a U-Boot prompt and that U-Boot build includes the `mtd` command, erase the NAND from U-Boot:

```text
=> mtd list
=> mtd erase spi-nand0
```

The Lyra's SPI NAND is an MTD device, not SPI NOR. Do not use `sf probe` or `sf erase` commands on it.

### MaskROM Mode (Recovery)

Use MaskROM if the board cannot enter Loader mode or repeated erase attempts fail.

1. Disconnect power and USB from the board
2. Short the `FSPI_CLK` pin on the SPI NAND chip to a ground (`GND`) pin
3. While keeping the short, connect USB to the PC
4. Wait until RKDevTool or the host tool detects the board
5. Remove the short

In Windows RKDevTool, the board should display `Found One MASKROM Device`. Open **Advanced Function** → **Erase Flash** as in the Windows method.

!!! warning "MaskROM pin shorting"
    Only short the pins described for your board, and remove the short as soon as the board is detected. Shorting the wrong pins can damage the board.

## After Erasing

Once SPI NAND is erased:

1. Insert the Calculinux SD card
2. Power on the board
3. Confirm Calculinux boots with the Calculinux kernel, not the old vendor kernel
4. For PicoCalc, confirm the keyboard driver loaded:

```shell
dmesg | grep -E 'picocalc_mfd|picocalc-mfd-kbd|Keyboard input driver'
```

You should see the `picocalc_mfd` probe and `Keyboard input driver registered successfully`. You only need to erase the NAND once. After erasing, the board boots from the SD card unless the NAND is reprogrammed.

## Common Issues

### Issue: Board Still Boots from NAND

**Symptoms:** SD card is ignored; old vendor firmware still runs.

**Solutions:**

- Verify the erase completed successfully and rerun it
- Try MaskROM mode instead of Loader mode
- Check that the SD card is properly flashed
- Check the boot log: a stale vendor kernel looks like an old `6.1.99` build with `storagemedia=... mtdparts=...` boot arguments and no `picocalc_mfd` probe

### Issue: Cannot Enter Loader Mode

**Symptoms:** RKDevTool or `rkdeveloptool ld` does not detect the board.

**Solutions:**

- Try a different data-capable USB cable
- Try a different USB port
- Reinstall the RK Driver Assistant on Windows
- Check `lsusb | grep 2207` on Linux
- Try MaskROM mode

### Issue: Erase Fails Midway

**Symptoms:** Erase process errors or hangs.

**Solutions:**

- Disconnect and retry with a stable USB connection and adequate power
- Try MaskROM mode
- Check that the tool is erasing the SPI NAND, not an SD card

### Issue: Device Won't Boot After Erase

**Symptoms:** No boot after erasing NAND.

**This is expected behavior without an SD card.** Insert the Calculinux SD card, power on, and retry.

### Issue: Device Boots a Linux Login Prompt but Keyboard Does Not Work

**Symptoms:** Display and serial login work, `/data is not mounted`, and the old vendor kernel is running.

**Cause:** The SPI NAND still contains old Luckfox firmware. The board booted the vendor kernel from NAND and mounted a Calculinux rootfs without the Calculinux kernel or device tree.

**Solution:** Erase the SPI NAND with one of the methods above, then boot the SD card. No keyboard driver change is needed.

## Recovery Options

To restore the original Luckfox firmware to SPI NAND:

1. Download the official Luckfox firmware for your board model
2. Follow the [official flashing guide](https://wiki.luckfox.com/Luckfox-Lyra/Image-flashing/)
3. Flash the firmware to SPI NAND using RKDevTool or `upgrade_tool`

## Additional Resources

- **Luckfox Lyra docs and tools (Calculinux fork)**: [github.com/Calculinux/Luckfox-Lyra-docs](https://github.com/Calculinux/Luckfox-Lyra-docs)
- **Official Luckfox flashing guide**: [wiki.luckfox.com/Luckfox-Lyra/Image-flashing](https://wiki.luckfox.com/Luckfox-Lyra/Image-flashing/)
- **rkdeveloptool**: [github.com/rockchip-linux/rkdeveloptool](https://github.com/rockchip-linux/rkdeveloptool)
- **Luckfox firmware downloads**: [wiki.luckfox.com/Luckfox-Lyra/Download](https://wiki.luckfox.com/Luckfox-Lyra/Download/)
- **Calculinux issues**: [github.com/Calculinux/meta-calculinux/issues](https://github.com/Calculinux/meta-calculinux/issues)

## Questions?

If you encounter issues not covered here:

1. Check the [Boot Problems](common-issues.md#boot-problems) troubleshooting guide
2. Ask in the [Calculinux Forum](https://forum.clockworkpi.com/t/luckfox-lyra-on-picocalc/16280)
3. Refer to [Luckfox Official Documentation](https://wiki.luckfox.com/Luckfox-Lyra/)
4. Open a [GitHub Issue](https://github.com/Calculinux/meta-calculinux/issues)

---

**Remember**: Erasing SPI NAND is a one-way operation. Make sure you understand the implications before proceeding.
