# 09｜USB 介面驅動：從列舉到熱插拔

## 實驗目標

讓 Linux 找到測試周邊、將指定的 USB 介面交給你寫的驅動，並在拔除時呼叫 `disconnect()`。可以用支援 USB Device 模式的 MCU 作為周邊，例如執行自訂 USB 韌體的 STM32 或 RP2040。

## 第一步 · 讀懂裝置描述元

在 Linux 主機執行：

```bash
lsusb
lsusb -t
sudo lsusb -v -d VID:PID
```

將 `VID:PID` 換成測試周邊的十六進位識別碼，例如 `1234:5678` 的格式。記下這三項：

| 項目 | 用途 |
|---|---|
| `idVendor` 和 `idProduct` | 選擇要配對的 USB 裝置 |
| `bInterfaceNumber` | 指定要接管哪一個介面 |
| Endpoint 位址、方向與類型 | 確認資料從哪裡進出，以及如何傳輸 |

如果在 QEMU 虛擬機測試實體周邊，先將該裝置直通給虛擬機，再在虛擬機內執行 `lsusb`。測試時使用自己控制、尚未被其他驅動綁定的自訂介面。

## 第二步 · 寫最小 USB 介面驅動

建立 `demo_usb.c`。先把三個 `DEMO_USB_*` 常數改成測試周邊的實際值。

```c
#include <linux/module.h>
#include <linux/usb.h>

#define DEMO_USB_VID       0x0000
#define DEMO_USB_PID       0x0000
#define DEMO_USB_INTERFACE 0

static const struct usb_device_id demo_usb_ids[] = {
    { USB_DEVICE_INTERFACE_NUMBER(DEMO_USB_VID, DEMO_USB_PID,
                                  DEMO_USB_INTERFACE) },
    { }
};
MODULE_DEVICE_TABLE(usb, demo_usb_ids);

static int demo_usb_probe(struct usb_interface *intf,
                          const struct usb_device_id *id)
{
    const struct usb_host_interface *alt = intf->cur_altsetting;

    dev_info(&intf->dev, "bound interface %u, endpoints %u\n",
             alt->desc.bInterfaceNumber, alt->desc.bNumEndpoints);
    return 0;
}

static void demo_usb_disconnect(struct usb_interface *intf)
{
    dev_info(&intf->dev, "interface disconnected\n");
}

static struct usb_driver demo_usb_driver = {
    .name = "demo_usb",
    .id_table = demo_usb_ids,
    .probe = demo_usb_probe,
    .disconnect = demo_usb_disconnect,
};

module_usb_driver(demo_usb_driver);

MODULE_LICENSE("GPL");
MODULE_DESCRIPTION("USB interface driver lab");
```

在同一目錄建立 `Makefile`：

```makefile
obj-m := demo_usb.o
```

## 第三步 · 驗收插拔

```bash
make -C "/lib/modules/$(uname -r)/build" M="$PWD" modules
sudo insmod ./demo_usb.ko
sudo dmesg -w
```

插入測試周邊，預期看到 `bound interface`。用另一個終端執行 `lsusb -t`，確認該介面顯示 `Driver=demo_usb`。拔除後應看到 `interface disconnected`。按 `Ctrl+C` 離開日誌，再用 `sudo rmmod demo_usb` 卸載模組。

**延伸練習**

如果周邊韌體提供 Bulk IN 和 Bulk OUT，讓它把收到的字串原樣傳回。先從描述元確認端點，再用 `usb_bulk_msg()` 做一次有逾時限制的傳輸。完成後測試傳輸期間拔除裝置，確認錯誤能回到呼叫端。進一步改用非同步 URB 時，要在解除綁定期間停止新請求、取消並等待未完成的 URB，再釋放緩衝區。

參考：[Linux 核心文件 · Writing USB Device Drivers](https://docs.kernel.org/driver-api/usb/writing_usb_driver.html)
