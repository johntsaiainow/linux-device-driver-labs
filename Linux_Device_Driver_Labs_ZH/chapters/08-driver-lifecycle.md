# 08｜驅動生命週期：故障注入與重新綁定

承接第 07 章的 ADXL345 實驗。

## 1. 準備測試環境

沿用上一章的接線和 `adxl345_id.c`。如果你已經切換到系統的 IIO 驅動，
先將 overlay 的 `compatible` 改回實驗驅動使用的值：

```dts
compatible = "example,adxl345-id";
```

重新編譯、部署 overlay 並重開機。下文假設 SPI 裝置是 `spi0.0`。
如果實機的編號不同，請依 `ls /sys/bus/spi/devices/` 的結果調整。

## 2. 加入可切換的失敗路徑

在 `adxl345_id.c` 的標頭區加入：

```c
#include <linux/device.h>
```

在 `adxl345_id_probe()` 前加入模組參數和清理回呼：

```c
static bool fail_probe;
module_param(fail_probe, bool, 0644);
MODULE_PARM_DESC(fail_probe, "Fail probe after reading a valid device ID");

static void adxl345_id_cleanup(void *data)
{
    struct device *dev = data;

    dev_info(dev, "cleanup action ran\n");
}
```

把上一章的 `adxl345_id_probe()` 換成下列版本。其餘的 SPI 驅動註冊程式、
Device Tree 配對表和 Makefile 沿用。

```c
static int adxl345_id_probe(struct spi_device *spi)
{
    struct device *dev = &spi->dev;
    struct regmap *map;
    unsigned int id;
    int ret;

    map = devm_regmap_init_spi(spi, &adxl345_id_regmap);
    if (IS_ERR(map))
        return dev_err_probe(dev, PTR_ERR(map),
                             "cannot initialize SPI regmap\n");

    ret = devm_add_action_or_reset(dev, adxl345_id_cleanup, dev);
    if (ret)
        return dev_err_probe(dev, ret, "cannot register cleanup action\n");

    ret = regmap_read(map, ADXL345_REG_DEVID, &id);
    if (ret)
        return dev_err_probe(dev, ret, "cannot read device ID\n");

    if (id != ADXL345_DEVICE_ID) {
        dev_err(dev, "unexpected device ID: 0x%02x\n", id);
        return -ENODEV;
    }

    dev_info(dev, "read device ID: 0x%02x\n", id);

    if (fail_probe) {
        dev_info(dev, "injecting probe failure\n");
        return -EIO;
    }

    dev_info(dev, "probe succeeded\n");
    return 0;
}
```

`regmap` 由 `devm_regmap_init_spi()` 管理。這裡註冊的清理回呼只印出
觀察用訊息。核心會在 `probe()` 失敗或裝置解除綁定時執行這個回呼，
並釋放對應的裝置管理資源。

## 3. 驗收失敗路徑

用目標核心的建置環境重編模組。若舊版模組仍載入，先用
`sudo rmmod adxl345_id` 卸載，再載入新版。

```bash
make -C "/lib/modules/$(uname -r)/build" M="$PWD" modules
sudo insmod ./adxl345_id.ko fail_probe=1
```

查看日誌及綁定狀態：

```bash
device=/sys/bus/spi/devices/spi0.0

sudo dmesg | grep -E 'device ID|injecting probe|cleanup action' | tail -n 8

if [ -L "$device/driver" ]; then
    readlink "$device/driver"
else
    echo 'spi0.0 is unbound'
fi
```

預期順序：

```text
read device ID: 0xe5
injecting probe failure
cleanup action ran
```

`insmod` 仍可能成功，因為它載入的是模組。確認個別裝置有沒有成功
綁定，要看 `spi0.0/driver` 連結和 `probe()` 的日誌。

## 4. 關閉故障注入，手動重新綁定

保持模組載入，在同一個終端執行：

```bash
driver=/sys/bus/spi/drivers/adxl345-id

printf '0\n' | sudo tee /sys/module/adxl345_id/parameters/fail_probe >/dev/null
printf 'spi0.0\n' | sudo tee "$driver/bind" >/dev/null

readlink "$device/driver"
sudo dmesg | grep -E 'device ID|probe succeeded' | tail -n 4
```

預期看到 `probe succeeded`，且 `spi0.0/driver` 指向 `adxl345-id`。
這一步會重新執行 `probe()`，包含再次初始化 `regmap` 和讀取晶片 ID。

## 5. 驗收解除綁定與再次綁定

```bash
printf 'spi0.0\n' | sudo tee "$driver/unbind" >/dev/null
test ! -L "$device/driver" && echo 'spi0.0 is unbound'

printf 'spi0.0\n' | sudo tee "$driver/bind" >/dev/null
readlink "$device/driver"

sudo dmesg | grep -E 'device ID|probe succeeded|cleanup action' | tail -n 8
```

| 操作 | 日誌與裝置狀態 |
|---|---|
| `probe()` 刻意失敗 | 讀到 `0xe5`，執行清理回呼，裝置未綁定 |
| 第一次 `bind` | 重讀 `0xe5`，建立 `driver` 連結 |
| `unbind` | 執行清理回呼，移除 `driver` 連結 |
| 再次 `bind` | 重新取得資源，讀到 `0xe5` 並成功綁定 |

實驗結束後用 `sudo rmmod adxl345_id` 卸載模組。

## 延伸練習

把同樣的測試方法用到 `/dev/demo-events`。讓一個程式阻塞在
`read()`，再解除實體按鍵驅動的綁定。為這個驅動定義明確行為：
解除綁定時喚醒等待者，佇列讀完後讓 `read()` 回傳 `-ENODEV`，
讓 `poll()` 回報 `POLLHUP`。最後重新綁定按鍵，驗證新開啟的讀者
可以再次收到事件。
