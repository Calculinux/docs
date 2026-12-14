# Networking & WiFi

Information about built-in networking options, USB gadget networking, and WiFi compatibility.

## Built-in Network

| Model | Interface | Speed | Status |
|-------|-----------|-------|--------|
| **Lyra Plus** | Ethernet (10/100) | 100 Mbps | ❓ Untested - Requires custom backplate |
| **Lyra** | None | N/A | N/A - USB WiFi adapters and USB gadget networking supported |

!!! info "Network Options"
    - **Luckfox Lyra**: No built-in networking. USB WiFi adapters (3.3V or via powered hub) are the only tested option.
    - **Luckfox Lyra Plus**: Has built-in Ethernet but has not been tested with Calculinux and would require a custom 3D-printed backplate to access the port.
    - To join a wireless network after the adapter is attached, see [WiFi](../../user-guide/wifi.md).

=== "USB Gadget Networking"

    !!! info "USB Gadget Networking"
        Calculinux includes USB gadget networking over the Lyra USB-C port. Connect the PicoCalc to your host via USB-C, and the device appears as a USB Ethernet adapter.

    **Defaults:**

    - **Device IP**: 192.168.7.2/24
    - **Interface**: usb0
    - **Mode**: RNDIS by default (Windows/Linux); ECM for macOS (also for Linux)

    **Quick SSH:**

    - `ssh pico@192.168.7.2` (password: `calc`)

    For detailed setup steps and troubleshooting, see [USB Networking](../../user-guide/usb-networking.md).

=== "Tested WiFi Adapters"

    The following USB WiFi adapters have been tested with Calculinux:

    | Model | Type | Notes | Link |
    |-------|------|-------|------|
    | **RTL8851BU** | USB adapter | **Recommended.** 802.11ax (Wi-Fi 6), dual-band, 5 GHz; runs from the Lyra's 3.3V USB port | - |
    | **RTL8188FTV/FU** | USB module | Requires soldering; 3.3V native | [AliExpress](https://www.aliexpress.us/item/3256807590709883.html) |
    | **AIC8800DC** | USB adapter | Requires cable; 3.3V tolerant | [AliExpress](https://www.aliexpress.us/item/3256805850412278.html) |
    | **RTL8188EU** | USB adapter | Requires cable; 3.3V tolerant | [Amazon](https://a.co/d/gRErxAn) |

    The RTL8851BU (`0bda:b851`) is the adapter used for the project's own
    hardware testing, and gives the fastest link on the Lyra: 5 GHz with
    80 MHz channels over `rtw89`, measured at 540 Mbit/s receive and
    360 Mbit/s transmit (`iw dev wlan0 link`) at -60 dBm. It links at Wi-Fi 6
    (HE) rates but is a USB 2.0 device, so the ceiling is well below the
    chipset's theoretical maximum.

    !!! note "USB Adapter Connection"
        USB WiFi adapters require a USB-C cable (similar to [this Waveshare cable](https://a.co/d/hQKiBRK)) to connect to the Lyra's USB-C port. The cable is a very tight fit inside the PicoCalc enclosure and may require rear casing modifications or a 3D-printed case.

    !!! note "USB Modules vs. Adapters"
        - **USB Modules** (like RTL8188FTV) are compact circuit boards with castellated edges that require soldering. Most modules support 3.3V natively, providing better stability at low battery levels.
        - **USB Adapters** are standard USB devices that plug directly into a cable but require an external USB cable.

    !!! warning "3.3V Requirement"
        USB WiFi adapters **must operate at 3.3V** as the Lyra's USB provides only 3.3V power. Many USB adapters are 5V rated but tolerate 3.3V due to voltage regulator design, but may *possibly* malfunction at low battery levels. I have not witnessed low power malfunction in the USB adapters listed above yet.

=== "WiFi Drivers"

    The following WiFi chipsets have drivers enabled in the Calculinux kernel:

    Every entry below was checked against `zcat /proc/config.gz` and the
    modules on a 1.0.0 image; the out-of-tree drivers are listed separately
    because they are packages, not kernel options.

    **Realtek (in-tree):**

    - **RTL8192CU** - Single-band 802.11n, USB
    - **R8712U** - Single-band 802.11n, USB
    - **RTL8723BS** - 2.4 GHz only, SDIO (not a USB adapter)

    **Realtek (out-of-tree `rtw89`):**

    - **RTL8851BU** - Dual-band 802.11ax (Wi-Fi 6), USB
    - **RTL8852AU**, **RTL8852BU**, **RTL8852CU**, **RTL8922AU** - Dual-band
      802.11ax USB

    The `rtw89` driver is shipped as `rtw89` in the image because kernel 6.1
    only carries the PCIe half of rtw89. Combo dongles that enumerate as a
    fake CD-ROM first are switched by `realtek-usb-modeswitch`, which the
    package pulls in.

    **MediaTek:**

    - **MT7601U** - Single-band 802.11n
    - **MT7663U** - Dual-band 802.11ac
    - **MT7921U** - Dual-band 802.11ax (Wi-Fi 6)

    **Atheros:**

    - **AR5523** - Legacy 802.11a/b/g

    **Realtek (out-of-tree `rtl8xxxu`, `rtl8733bu`):**

    - **RTL8188EU / RTL8188FU / RTL8188GU** - 2.4 GHz 802.11n
    - **RTL8733BU** - 2.4 GHz, USB

    **AIC:**

    - **AIC8800DC** - Single-band 802.11n (out-of-tree module)

    **Others:**

    - **ZD1211RW** - Zydas 802.11b/g
    - **LIBERTAS_USB** - Marvell 802.11b/g

    The following have a working in-tree driver in this kernel version but are
    **not** enabled in the Calculinux kernel configuration. They may be enabled
    in future releases:

    - **RT2500USB, RT73USB, RT2800USB** (and its RT33xx/RT35xx/RT3572/RT5370/
      RT5372/RT55xx variants) - the whole `rt2x00` family is off
      (`# CONFIG_RT2X00 is not set`)
    - **ATH9K_HTC** (Atheros 802.11n USB) and **CARL9170** (the successor of
      AR9170) - both off
    - **MT76x0U** (MT7610U) and **MT76x2U** (MT7612U) - both off
