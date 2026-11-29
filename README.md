# Linux Device Driver Labs

**English | [繁體中文](README_TW.md)**

[Learning Journey](learning-journey.md) · [學習感言](學習感言.md)

Labs for writing Linux device drivers, in English and Traditional Chinese. They start with a kernel module in QEMU, follow hardware events through drivers into userspace, and finish by packaging an external module into a Yocto image.

## Editions

| Language | Folder |
|---|---|
| English | [Linux_Device_Driver_Labs_EN](Linux_Device_Driver_Labs_EN/README.md) |
| 繁體中文 | [Linux_Device_Driver_Labs_ZH](Linux_Device_Driver_Labs_ZH/README.md) |

Each edition has its own `README.md` and the same 14 chapters under `chapters/`.

## Lab environment

| Task | Environment |
|---|---|
| Edit source | Linux development host |
| Build, load, and unload practice modules | QEMU Linux guest with a matching kernel |
| Physical peripherals | Raspberry Pi 3 Model B |

## Contents

### Kernel fundamentals

- 01 · Your first kernel module
- 02 · Exchange data with the kernel through `/dev`
- 03 · Blocking reads, wait queues, and `poll()`
- 04 · Wake `read()` and `poll()` with a physical button

### On-board peripherals and driver lifecycle

- 05 · I²C OLED: SSD1306
- 06 · I²C real-time clock: DS3231
- 07 · SPI, regmap, and IIO: ADXL345
- 08 · Driver lifecycle: fault injection and rebinding

### USB and Bluetooth

- 09 · USB interface drivers: enumeration and hotplug
- 10 · USB device inspection
- 11 · USB cameras with V4L2
- 12 · Bluetooth LE: scan to GATT notifications
- 13 · Bluetooth audio: A2DP and HFP

### Deployment

- 14 · Yocto: package an external kernel module into the image

Commands, wiring, and driver examples must be verified against the target kernel and the real hardware.
