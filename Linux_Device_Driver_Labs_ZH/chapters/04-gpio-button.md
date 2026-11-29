# 04｜用實體按鍵喚醒 read() 和 poll()

先完成第 03 章，並保留 `demo_events.c` 和 `poll_events.py`。Yocto 封裝方法見第 14 章。

## 1. 接線

先關機並拔除 Raspberry Pi 3 電源。這個實驗使用一顆常開按鍵與一顆
10 kΩ 上拉電阻。先確認 GPIO17 沒有被其他板級功能占用。

| 元件 | 接法 |
|---|---|
| 常開按鍵 | 一端接 GPIO17（實體 pin 11），另一端接 GND（實體 pin 9） |
| 10 kΩ 電阻 | 一端接 GPIO17（實體 pin 11），另一端接 3.3 V（實體 pin 1） |

放開時，電阻將 GPIO17 拉高。按下時，按鍵將 GPIO17 拉低，產生下降沿。

## 2. 用 Device Tree 描述按鍵

建立 `demo-button-overlay.dts`：

```dts
/dts-v1/;
/plugin/;

/ {
    compatible = "brcm,bcm2837";

    fragment@0 {
        target-path = "/";

        __overlay__ {
            demo-button {
                compatible = "example,demo-button";
                button-gpios = <&gpio 17 1>;
                status = "okay";
            };
        };
    };
};
```

`17` 是 GPIO 編號，`1` 是 `GPIO_ACTIVE_LOW`。因此驅動讀取邏輯值時，
`1` 代表按下，即使腳位的實際電位是低。

在已安裝 `dtc` 的開發主機上編譯：

```bash
dtc -@ -I dts -O dtb -o demo-button.dtbo demo-button-overlay.dts
```

將 `demo-button.dtbo` 放進 Pi 韌體實際使用的開機分割區的 `overlays/`
目錄，在同一個開機分割區的 `config.txt` 加入下面這行，然後重開機。

```ini
dtoverlay=demo-button
```

## 3. 把上一課的寫入來源換成 GPIO 中斷

沿用 `demo_events.c` 的 FIFO、`event_read()` 和 `event_poll()`。移除
`MAX_WRITE_SIZE`、`event_write()`，以及 `event_fops` 裡的
`.write = event_write`。保留原本的 `Makefile`。

加入以下標頭：

```c
#include <linux/delay.h>
#include <linux/gpio/consumer.h>
#include <linux/interrupt.h>
#include <linux/jiffies.h>
#include <linux/of.h>
#include <linux/platform_device.h>
#include <linux/slab.h>
```

在原本的 `event_init()` 前面加入：

```c
#define DEBOUNCE_MS 25

struct demo_button {
    struct gpio_desc *gpio;
    struct device *dev;
    unsigned long last_press;
    bool has_press;
};

static irqreturn_t button_irq_thread(int irq, void *arg)
{
    static const unsigned char message[] = "BUTTON_PRESS\n";
    struct demo_button *button = arg;
    const unsigned int len = sizeof(message) - 1;
    int value;

    /* Give the mechanical contacts time to settle. */
    msleep(DEBOUNCE_MS);
    value = gpiod_get_value_cansleep(button->gpio);
    if (value < 0) {
        dev_warn_ratelimited(button->dev, "GPIO read failed: %d\n", value);
        return IRQ_HANDLED;
    }
    if (!value)
        return IRQ_HANDLED;

    if (button->has_press &&
        time_before(jiffies,
                    button->last_press + msecs_to_jiffies(DEBOUNCE_MS)))
        return IRQ_HANDLED;

    button->last_press = jiffies;
    button->has_press = true;

    mutex_lock(&event_lock);
    if (kfifo_avail(&event_fifo) < len) {
        mutex_unlock(&event_lock);
        dev_warn_ratelimited(button->dev, "event FIFO full, press dropped\n");
        return IRQ_HANDLED;
    }

    kfifo_in(&event_fifo, message, len);
    WRITE_ONCE(data_ready, true);
    mutex_unlock(&event_lock);

    wake_up_interruptible(&event_wait);
    return IRQ_HANDLED;
}

static int button_probe(struct platform_device *pdev)
{
    struct device *dev = &pdev->dev;
    struct demo_button *button;
    int irq;
    int ret;

    button = devm_kzalloc(dev, sizeof(*button), GFP_KERNEL);
    if (!button)
        return -ENOMEM;

    button->dev = dev;
    button->gpio = devm_gpiod_get(dev, "button", GPIOD_IN);
    if (IS_ERR(button->gpio))
        return dev_err_probe(dev, PTR_ERR(button->gpio),
                             "cannot get button GPIO\n");

    irq = gpiod_to_irq(button->gpio);
    if (irq < 0)
        return dev_err_probe(dev, irq, "cannot map button IRQ\n");

    ret = devm_request_threaded_irq(dev, irq, NULL, button_irq_thread,
                                    IRQF_TRIGGER_FALLING | IRQF_ONESHOT,
                                    dev_name(dev), button);
    if (ret)
        return dev_err_probe(dev, ret, "cannot request button IRQ\n");

    dev_info(dev, "button ready on IRQ %d\n", irq);
    return 0;
}

static const struct of_device_id button_of_match[] = {
    { .compatible = "example,demo-button" },
    { }
};
MODULE_DEVICE_TABLE(of, button_of_match);

static struct platform_driver button_driver = {
    .probe = button_probe,
    .driver = {
        .name = "demo-button",
        .of_match_table = button_of_match,
    },
};
```

用下面的版本替換原本的 `event_init()` 和 `event_exit()`。原本的
`module_init(event_init)` 與 `module_exit(event_exit)` 保留。

```c
static int __init event_init(void)
{
    int ret;

    ret = misc_register(&event_device);
    if (ret)
        return ret;

    ret = platform_driver_register(&button_driver);
    if (ret)
        misc_deregister(&event_device);

    return ret;
}

static void __exit event_exit(void)
{
    platform_driver_unregister(&button_driver);
    misc_deregister(&event_device);
}
```

`devm_gpiod_get(dev, "button", ...)` 對應到 Device Tree 的
`button-gpios`。`devm_request_threaded_irq()` 把事件處理交給 IRQ 執行緒，
所以可以在裡面短暫等待接點穩定，再使用上一課的 mutex。

## 4. 在 Raspberry Pi 實機驗收

用 Pi 的目標核心建置環境編譯 `demo_events.ko`。若 Pi 已裝好對應的
headers，可以直接在 Pi 上執行：

```bash
make -C "/lib/modules/$(uname -r)/build" M="$PWD" modules
```

使用 Yocto 時，可沿用前一章的外部模組 recipe，將來源改為
`demo_events.c`，並將 Makefile 第一行改成 `obj-m := demo_events.o`。

在 Pi 上載入新版模組。若先前已載入舊版，先結束讀取程式並卸載舊版。

```bash
sudo insmod ./demo_events.ko
sudo dmesg | grep 'button ready'
sudo dd if=/dev/demo-events bs=128 count=1 status=none
```

`dd` 等待時按一下實體按鍵，預期印出：

```text
BUTTON_PRESS
```

再用上一課的 `sudo python3 poll_events.py` 重測一次，這次也用實體按鍵
喚醒它。確認有 `button ready` 再測讀取，因為 `/dev/demo-events` 出現只表示
字元裝置已註冊，GPIO 是否成功綁定要看 `probe()` 的日誌。

本課只產生按下事件。25 ms 是機械按鍵消抖的初始設定，可依實測調整。
刻意連按幾次，觀察每次按下是否只收到一行。
