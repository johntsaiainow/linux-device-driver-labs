# From Three Paths to One Loop

繁體中文：[學習感言](學習感言.md)

For a long time I studied these as three separate things.

System architecture showed me how a machine is organized: the buses, the memory, the boot order, and who waits on whom. Programming let me write something that actually runs, from a userspace program to a module that loads into the kernel. Hardware design turned a schematic and a PCB into a board I could wire up and power on.

Each one matters on its own. Studied apart, though, something in the middle was always missing. Architecture knew how the system should be shaped. Software knew how to run. Hardware knew which pin was which. The path from a button to an application, from a sensor to `/dev`, and from all of that into an image that boots on real hardware, was usually a layer someone else had already written.

That layer is the device driver.

These labs start with a first kernel module in QEMU. After `insmod`, `dmesg` shows `hello_lab: loaded`. It is only a greeting, but it is the first time my own code is standing inside the kernel. Then comes `/dev`, blocking reads, wait queues, and `poll()`. When a physical button is wired to a Raspberry Pi 3 GPIO, and a falling edge wakes a sleeping `read()`, the hardware, the kernel, and the application are finally on the same path.

The later labs widen that path: SSD1306 and DS3231 on I²C, ADXL345 on SPI, fault injection and rebinding across the driver lifecycle, USB hotplug and a V4L2 camera, then Bluetooth GATT, A2DP, and HFP. The last lab packages an external module into a Yocto image. A cold boot, the button, the OLED, and the RTC after a power loss are checked together, as one machine.

For me this is not only fourteen chapters finished. It is system architecture, programming, and hardware design closing into one loop.

The same path shows up in other work. [AIY-Box-Rebirth](https://github.com/johntsaiainow/AIY-Box-Rebirth) uses a custom Yocto layer to turn a Raspberry Pi 3 and a Google AIY Voice Kit into a multi-function AI Box. [AI-Now Linux](https://github.com/johntsaiainow/ai-now-linux) is a system grown from source. On 26 November 2026, v0.1 Genesis booted on its own in QEMU/KVM. On 28 November it came up from the internal disk of an ASUS Eee PC 1005PE, where the display, touchpad, Wi-Fi, SSH, and MP3 playback through the built-in speaker were all confirmed.

From a module's `loaded` line to a machine's boot screen, the work is not inspiration. It is getting the architecture clear, the code right, and the hardware connected, one time after another. Studied apart, they are three subjects. Taken together, they are one job.

There is still road ahead. Raspberry Pi and FPGA/Zynq targets remain planned. But I now know how this loop closes.

John Tsai  
November 2026
