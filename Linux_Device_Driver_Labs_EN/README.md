# Writing Linux Device Drivers

Start with a kernel module in QEMU, then follow hardware events through device drivers and into userspace. The labs finish with driver recovery tests and deployment in a Yocto image.

## Lab environment

| Task | Environment |
|---|---|
| Edit source | Linux development host with VS Code or your preferred editor |
| Build, load, and unload practice modules | QEMU Linux guest with matching kernel headers |
| Verify physical peripherals | Raspberry Pi 3 Model B and the hardware specified in each lab |

Build external modules for the kernel that will load them. Use `uname -r` on the target to identify the running release.

## Contents

### Kernel fundamentals

- [01 | Your First Kernel Module](chapters/01-kernel-module.md)
- [02 | Exchange Data with the Kernel Through `/dev`](chapters/02-character-device.md)
- [03 | Blocking Reads, Wait Queues, and `poll()`](chapters/03-blocking-read-poll.md)
- [04 | Wake `read()` and `poll()` with a Physical Button](chapters/04-gpio-button.md)

### On-board peripherals and driver lifecycle

- [05 | I²C OLED: SSD1306 Wiring and Driver Milestones](chapters/05-i2c-ssd1306.md)
- [06 | I²C Real-Time Clock: DS3231](chapters/06-i2c-ds3231.md)
- [07 | SPI, Regmap, and IIO: ADXL345](chapters/07-spi-adxl345-iio.md)
- [08 | Driver Lifecycle: Fault Injection and Rebinding](chapters/08-driver-lifecycle.md)

### USB and Bluetooth

- [09 | USB Interface Drivers: Enumeration and Hotplug](chapters/09-usb-hotplug.md)
- [10 | USB Device Inspection: Descriptors and Hotplug Events](chapters/10-usb-device-inspection.md)
- [11 | USB Cameras: Capture a Frame with V4L2](chapters/11-usb-camera-v4l2.md)
- [12 | Bluetooth LE: From Scanning to GATT Notifications](chapters/12-bluetooth-ble.md)
- [13 | Bluetooth Audio: A2DP Playback and HFP Duplex Audio](chapters/13-bluetooth-audio.md)

### Deployment

- [14 | Yocto: Package an External Kernel Module](chapters/14-yocto-module.md)

## System integration check

1. Cold boot a newly built Yocto image and verify that the board configuration and required modules load.
2. Press the physical button. Confirm that the application receives the event and the OLED reflects the application state.
3. Power off and disconnect network access. After booting again, verify RTC time retention and system clock restoration separately.

Verify the examples against your target kernel and hardware.
