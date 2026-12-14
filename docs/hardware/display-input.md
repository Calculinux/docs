# Display & Input Technical Details

This page provides technical implementation details about the PicoCalc display and keyboard drivers and device tree configuration.

!!! info "Hardware Specifications"
    For high-level hardware specifications (display resolution, keyboard type, etc.), see the [Hardware Specifications](specifications.md) page. This page focuses on driver implementation and device tree configuration.

## Display System

### LCD Panel Specifications

| Specification | Details |
|--------------|---------|
| **Interface** | SPI (Serial Peripheral Interface) |
| **Controller** | ILI9488 (or similar) |
| **Resolution** | 320×320 pixels |
| **Text Mode** | 53 columns × 26 rows (Terminus 6×12 font) |
| **Color Depth** | 16-bit RGB565 |
| **Refresh Rate** | 30 fps (device-tree `fps = <30>`) |

!!! note "Panel Variations"
    The PicoCalc uses a 320×320 pixel display with an ILI9488 controller. The
console uses the Terminus 6×12 font (`CONFIG_FONT_TER6x12`), so the text area is
53×26 characters — the kernel reports exactly that at boot
(`Console: switching to colour frame buffer device 53x26`). Applications that
assume 80 columns will wrap; that is manageable with the right terminal
configuration.

### SPI Configuration

The display connects via SPI with the following characteristics:

```text
SPI Bus: spi0
Mode: 0 (CPOL=0, CPHA=0)
Bits per word: 8
Clock: 80 MHz (spi-max-frequency = <80000000>)
```

!!! info "SPI clock"
    The device tree asks the controller for 80 MHz and that is what the shipped
    image runs; the panel is not driven at a lower "standard" rate. There is a
    separate opt-in 100 MHz overlay for people who want to push it further. If
    you see corruption on a long or marginal cable, dropping
    `spi-max-frequency` is the first thing to try.

### Framerate Limitations

| Usage Type | Expected Performance |
|------------|---------------------|
| **Text/Console** | Full speed |
| **Graphics Applications** | <60fps due to SPI bandwidth |
| **Gaming** | Varies by complexity |

### Text Display Considerations

The 320×320 pixel display with the 6×12 console font provides a text area of
**53 columns × 26 rows**. This is smaller than most software expects:

- Standard terminal: 80×24 or larger
- Software written for 80 columns wraps
- Text lines will often wrap, requiring horizontal scrolling
- Some TUI applications may have layout issues

**Workarounds**:

- Use applications designed for small terminals
- Configure `COLUMNS=53` and `LINES=26` environment variables
- Use terminal pagers with line wrapping (`less -S` for side-scrolling)
- Choose compact display options when available in applications

### Backlight Control

The backlight is driven by the keyboard MCU, not by a PWM channel on the SoC:
`picocalc_mfd_bkl.c` writes the brightness value to the STM32 over the same I2C
bus as the keyboard. The kernel exposes it as a normal backlight device, so
anything that speaks `/sys/class/backlight` works:

```shell
# The device name carries the I2C address; there is no "picocalc" node
ls /sys/class/backlight/
# dummy-backlight  picocalc-mfd-bkl@05

# Set brightness (0-255) and read it back
echo 200 | sudo tee /sys/class/backlight/picocalc-mfd-bkl@05/brightness
cat /sys/class/backlight/picocalc-mfd-bkl@05/brightness
cat /sys/class/backlight/picocalc-mfd-bkl@05/max_brightness   # 255

# Panel power on the same device
echo 0 | sudo tee /sys/class/backlight/picocalc-mfd-bkl@05/bl_power
```

`dummy-backlight` is the DRM panel's placeholder and does nothing; use the
`picocalc-mfd-bkl@05` device.

### Display Driver

Calculinux ships the DRM/KMS driver `ili9488_drm` (a TinyDRM driver on top of
`drm_mipi_dbi`), not a custom framebuffer driver:

**Driver Name**: `ili9488_drm`
**Compatible**: `picocalc,spilcd`, `ilitek,ili9488`

**Features**:

- DRM/KMS with an emulated fbdev at `/dev/fb0` for console and legacy tools
- 320×320 pixel resolution
- 30 FPS target frame rate (`fps = <30>` in the device tree)
- SPI interface at up to 80MHz
- Hardware-specific optimizations through the MIPI DBI helpers

On the device the boot log reads
`ili9488_picocalc spi0.0: [drm] fb0: ili9488_picocal frame buffer device`, and
`ili9488_drm` + `drm_mipi_dbi` are the loaded modules. The older
`ili9488_fb` module exists in the same source tree but is not what the
shipped image loads.

**Driver Location**: [picocalc-drivers](https://github.com/Calculinux/picocalc-drivers)
(`drivers/picocalc_lcd_drm`)

### Device Tree Configuration

The panel node as it ships, from `luckfox-lyra/picocalc-luckfox-lyra.dtsi`
(installed by `picocalc-devicetree`; the properties below are the ones visible
in `/proc/device-tree/spi@ff120000/ili9488@0/` on a running system):

```dts
&spi0 {
    status = "okay";
    pinctrl-names = "default";
    pinctrl-0 = <&rm_io7_spi0_clk &rm_io6_spi0_mosi &rm_io5_spi0_miso>;

    ili9488: ili9488@0 {
        status = "okay";
        compatible = "picocalc,spilcd", "ilitek,ili9488";
        spi-max-frequency = <80000000>;
        reg = <0>;
        pinctrl-names = "default";
        pinctrl-0 = <&ili9488_pins>;
        fps = <30>;
        width = <320>;
        height = <320>;
        rotate = <0>;
        buswidth = <8>;
        dc-gpios = <&gpio0 RK_PA3 GPIO_ACTIVE_HIGH>;
        reset-gpios = <&gpio0 RK_PA2 GPIO_ACTIVE_HIGH>;
        backlight = <&picocalc_mfd_bkl>;
    };
};
```

There is no `cs` property: chip select is the SPI controller's hardware CS0
(`rm_io4_spi0_csn0`, GPIO0 RK_PA4), configured in the `spi0` pinctrl.

**GPIO Pin Configuration**:

```dts
ili9488 {
    ili9488_pins: ili9488-pins {
        rockchip,pins =
            <0 RK_PA3 RK_FUNC_GPIO &pcfg_pull_none>,  /* DC */
            <0 RK_PA2 RK_FUNC_GPIO &pcfg_pull_none>;  /* RST */
    };
};
```

### Performance Considerations

**Bandwidth Calculation**:

```text
320 × 320 pixels × 2 bytes × 30 fps = 6.1 MB/s
At 80 MHz SPI: up to ~10 MB/s (8 bits per clock, no overhead counted)
```

The device tree asks for 30 fps, which keeps the panel well inside the SPI
budget at the default clock; the opt-in 100 MHz overlay is what buys headroom
for faster full-frame updates.

The driver implements:

- Frame skipping if needed
- Partial updates for efficiency
- Double buffering to reduce tearing

### Backlight Control Reference

The backlight is not a PWM channel; it is an I2C write to the keyboard MCU.
See [Backlight Control](#backlight-control) above for the device path and the
commands.

## Keyboard System

### Keyboard Architecture

The PicoCalc keyboard uses a sophisticated architecture with a dedicated microcontroller:

**MCU**: STM32F103R8T6 "southbridge" chip running Arduino code
**Interface**: I2C communication to the Luckfox Lyra
**Matrix**: Physical matrix keyboard handled internally by the MCU

!!! info "MCU Southbridge Design"
    The keyboard MCU handles matrix scanning internally and presents a clean I2C interface to the main SBC. This design offloads keyboard processing and enables additional functionality like power management and brightness control.

### MCU Functions

The STM32F103R8T6 microcontroller provides multiple functions:

| Function | Status | Notes |
|----------|--------|-------|
| **Keyboard Matrix Scanning** | ✅ Active | Internal matrix handling |
| **I2C Communication** | ✅ Active | Interface to Luckfox Lyra |
| **Battery Monitoring** | ✅ Active | `picocalc_mfd_bms`, exposed through the power-supply class |
| **Brightness Control** | ✅ Active | `picocalc_mfd_bkl`, `/sys/class/backlight/picocalc-mfd-bkl@05` |
| **Power Button Support** | ⚙️ Partial | Reported by the keyboard driver; shutdown handling follows the driver's default |
| **RTC (Alternate Firmware)** | 🚧 Future | Custom firmware feature |

### Firmware Options

#### Default Firmware

**Source**: [clockworkpi/PicoCalc](https://github.com/clockworkpi/PicoCalc/tree/master/Code/picocalc_keyboard)
**Platform**: Arduino code for STM32F103R8T6
**Features**: Basic keyboard and I2C communication

#### Custom BIOS Firmware

**Source**: [Custom PicoCalc BIOS](https://git.jcsmith.fr/jackcartersmith/picocalc_BIOS)
**Forum Discussion**: [Custom PicoCalc BIOS Thread](https://forum.clockworkpi.com/t/custom-picocalc-bios-keyboard-firmware/17292)
**Additional Features**:

- Real-Time Clock (RTC) support
- Enhanced power management
- Extended I2C functionality

!!! note "Firmware Development"
    The keyboard MCU firmware is user-upgradeable, enabling community development of enhanced features and functionality.

### I2C Communication

**I2C Address**: (Device-specific, check firmware documentation)
**Bus Speed**: Standard mode (100 kHz) or Fast mode (400 kHz)
**Protocol**: Custom protocol defined by firmware

### Linux Driver Integration

#### MFD (Multi-Function Device) Drivers

**Status**: ✅ Shipped - this is what the image loads
**Purpose**: Unified driver for the MCU's functions

**Driver Components** (each a module, all loaded on a running device):

- `picocalc_mfd` - the I2C MFD parent
- `picocalc_mfd_kbd` - keyboard input device
- `picocalc_mfd_bms` - battery monitoring
- `picocalc_mfd_bkl` - screen and keyboard backlight
- `picocalc_mfd_led` - status LEDs

```shell
lsmod | grep picocalc
# picocalc_mfd_kbd, picocalc_mfd_led, picocalc_mfd_bms,
# picocalc_mfd_bkl, picocalc_mfd
```

### Keyboard Driver

**Driver Type**: MFD child device (`picocalc_mfd_kbd`) over I2C
**Input device name**: `picocalc-mfd`
**Bus type**: `BUS_I2C` (the kernel reports `Bus=0018 Vendor=0001 Product=0001`)

**Features**:

- I2C communication with the STM32 MCU
- Standard Linux input device interface (keyboard + mouse-mode buttons)
- Integration with the MCU's power management
- Battery monitoring and brightness control through sibling modules

**Driver Location**: `drivers/picocalc_mfd/` in
[picocalc-drivers](https://github.com/Calculinux/picocalc-drivers) (the tree is
derived from the community driver by *hisptoot*, credited in the kernel
configuration).

!!! info "No separate `picocalc_kbd` module in the image"
    The plain keyboard-only driver is not built for the shipped kernel, so
    `modprobe picocalc_kbd` fails with "Module not found". Everything the
    keyboard does goes through the MFD stack.

### Device Tree Configuration (Keyboard MCU)

The keyboard MCU node from `luckfox-lyra/picocalc-luckfox-lyra.dtsi`
(installed by `picocalc-devicetree`). On a running system the node appears as
`/proc/device-tree/i2c@ff060000/picocalc-mfd@1f`, with the keyboard, battery,
backlight and LED functions as children:

```dts
&i2c2 {
    status = "okay";
    pinctrl-names = "default";
    pinctrl-0 = <&rm_io10_i2c2_scl &rm_io11_i2c2_sda>;
    max-frequency = <400000>;

    picocalc_mfd: picocalc-mfd@1f {
        compatible = "picocalc-mfd", "picocalc-kbd";
        reg = <0x1F>;
        status = "okay";

        picocalc-mfd-kbd@04 { /* keyboard input */ };
        picocalc-mfd-bms@0b { /* battery monitoring */ };
        picocalc-mfd-bkl@05 { /* backlight */ };
        picocalc-mfd-led@0a { /* status LEDs */ };
    };
};
```

**I2C Pin Configuration**:

```dts
&pinctrl {
    rm_io11 {
        rm_io11_i2c2_sda: rm-io11-i2c2-sda {
            rockchip,pins = <0 RK_PB3 35 &pcfg_pull_none>;
        };
    };

    rm_io10 {
        rm_io10_i2c2_scl: rm-io10-i2c2-scl {
            rockchip,pins = <0 RK_PB2 34 &pcfg_pull_none>;
        };
    };
};
```

!!! note "I2C Configuration"
    The keyboard MCU is connected to I2C bus 2 at address 0x1F, running at 400kHz (fast mode).

### Input Device Interface

The keyboard appears as a standard Linux input device:

**Device Path**: `/dev/input/event0`

**Testing Input**:

```shell
# List input devices - look for Name="picocalc-mfd"
cat /proc/bus/input/devices

# The image ships its own test tool (evtest is not installed)
picocalc-kbd-test

# Raw scancodes on a VT
showkey -k
```

### Custom Key Bindings

Users can remap keys using standard Linux tools:

**Using udev/hwdb**:

The keyboard enumerates on the I2C bus, so the match has to use `b0018` (and
the driver's vendor/product ids) — a `b0003…` USB match never fires:

```text
# /etc/udev/hwdb.d/90-picocalc-keyboard.hwdb
evdev:input:b0018v0001p0001*
 KEYBOARD_KEY_1e=leftshift
```

Then `sudo systemd-hwdb update` and replug, or reboot.

## Display Output

### Console (Text Mode)

**Console Driver**: `fbcon` over the DRM framebuffer
**Default Font**: Terminus 6×12 (`CONFIG_FONT_TER6x12=y`)
**Text Area**: **53 columns × 26 rows** (320÷6 = 53, 320÷12 = 26)

The kernel builds the console font in, so there is no
`/etc/default/console-setup` to edit:

```shell
# What the kernel actually reports
dmesg | grep "Console: switching"
# Console: switching to colour frame buffer device 53x26

stty -F /dev/tty1 size      # 26 53
```

**Font Rendering**:

- Character size: 6×12 pixels (Terminus)
- Text area: 53×26 characters
- UTF-8 support
- The 6×8 and 8×16 fonts are not built into this kernel
  (`# CONFIG_FONT_6x8 is not set`)

### Graphical Display

The display is graphics-capable but no graphical environment is installed by default:

**Current State**: Console-only by default
**Experimentation Encouraged**: Community testing of graphical environments

**Potential Display Servers**:

- **X11**: Would require `xf86-video-fbdev` driver installation
- **Wayland**: Would require compositor with fbdev backend
- **Direct Rendering**: Via `/dev/fb0` for custom applications

!!! info "Graphics Capability"
    While Calculinux ships as console-only, the hardware supports graphics applications. Community experimentation with X11, Wayland, or direct framebuffer graphics is encouraged.

## Power Management

### Display Sleep

The display can be put to sleep to save power:

```shell
# Turn off the panel
echo 0 | sudo tee /sys/class/backlight/picocalc-mfd-bkl@05/bl_power

# Turn it back on
echo 1 | sudo tee /sys/class/backlight/picocalc-mfd-bkl@05/bl_power
```

### Automatic Dimming

Configure automatic dimming:

```shell
# Using systemd-logind
# /etc/systemd/logind.conf
IdleAction=ignore
IdleActionSec=5min
```

## Troubleshooting

### Display Issues

**Symptom**: No display output

**Check**:

```shell
# Verify framebuffer device exists
ls -l /dev/fb0

# Check ILI9488 driver loaded
lsmod | grep ili9488

# View kernel logs
dmesg | grep -i ili9488
```

**Symptom**: Display corruption or tearing

**Solutions**:

- Check display cable is fully inserted
- Reduce SPI clock speed in device tree
- Enable double buffering
- Verify power supply stability

### Keyboard Issues

**Symptom**: Keys not responding

**Check via Serial Console**:

1. Connect to PicoCalc USB-C port at 1500000 baud
2. Log in to the system
3. Check which keyboard driver is loaded:

```shell
# The keyboard comes from the MFD stack; there is no picocalc_kbd module
lsmod | grep picocalc

# Load the keyboard child (and its parent) if it is missing
sudo modprobe picocalc_mfd
sudo modprobe picocalc_mfd_kbd
```

**Additional Checks**:

```shell
# Verify input device exists
ls -l /dev/input/event*

# Check I2C communication
i2cdetect -y 2  # MCU is on I2C bus 2

# Test raw input with the shipped tool
picocalc-kbd-test
```

**If Problems Persist**:
File a bug report with:

- Which drivers you tested
- Serial console output
- Kernel log messages (`dmesg | grep -i picocalc`)

**Symptom**: Intermittent key responses

**Check**:

```shell
# Check I2C bus errors
dmesg | grep -i i2c

# Monitor MCU communication
# (requires debug firmware or driver)
```

**Symptom**: Key repeat too fast/slow

**Adjust**:

```shell
# Set repeat rate (delay, rate)
kbdrate -d 250 -r 30
```

## Development & Debugging

### Graphics Programming

For graphics applications, we recommend using SDL rather than direct framebuffer access:

**SDL (Simple DirectMedia Layer)**:

- Cross-platform graphics library
- Handles framebuffer abstraction
- Better compatibility and portability
- Hardware acceleration where available

**SDL Documentation**: [SDL2 Documentation](https://wiki.libsdl.org/)

**Basic SDL Setup**:

```c
#include <SDL2/SDL.h>

int main() {
    SDL_Init(SDL_INIT_VIDEO);
    SDL_Window* window = SDL_CreateWindow("PicoCalc App", 
        SDL_WINDOWPOS_UNDEFINED, SDL_WINDOWPOS_UNDEFINED, 
        320, 320, SDL_WINDOW_SHOWN);
    SDL_Renderer* renderer = SDL_CreateRenderer(window, -1, 0);
    
    // Your graphics code here
    
    SDL_DestroyRenderer(renderer);
    SDL_DestroyWindow(window);
    SDL_Quit();
    return 0;
}
```

### Reading Keyboard Events

Example Python code:

```python
from evdev import InputDevice, categorize, ecodes

dev = InputDevice('/dev/input/event0')

for event in dev.read_loop():
    if event.type == ecodes.EV_KEY:
        print(categorize(event))
```

## Driver Source Code

The complete driver source code is available in the Calculinux picocalc-drivers repository:

- **Display driver** (`ili9488_drm`): [drivers/picocalc_lcd_drm](https://github.com/Calculinux/picocalc-drivers/tree/main/drivers/picocalc_lcd_drm)
- **MFD stack** (`picocalc_mfd*`, keyboard, battery, backlight, LEDs):
  [drivers/picocalc_mfd](https://github.com/Calculinux/picocalc-drivers/tree/main/drivers/picocalc_mfd)
  — derived from the community driver by *hisptoot*
- **Device tree**: [meta-calculinux](https://github.com/Calculinux/meta-calculinux)

### MCU Firmware Source Code

- **Default Firmware**: [clockworkpi/PicoCalc](https://github.com/clockworkpi/PicoCalc/tree/master/Code/picocalc_keyboard)
- **Custom BIOS**: [jackcartersmith/picocalc_BIOS](https://git.jcsmith.fr/jackcartersmith/picocalc_BIOS)

!!! info "Driver Repository"
    Hardware-specific drivers are maintained in the picocalc-drivers repository, while the meta-calculinux repository contains the build system and device tree configurations.

## Contributing

Improvements to the display and keyboard drivers are welcome! See [Contributing](../developer/contributing.md) for guidelines.

## Next Steps

- Learn about [power compatibility](compatibility/power.md)
- Review [Hardware Modifications](modifications.md)
- See the [kernel configuration](https://github.com/Calculinux/meta-calculinux/tree/main/meta-picocalc-bsp-rockchip/recipes-kernel/linux)
  that enables these drivers
