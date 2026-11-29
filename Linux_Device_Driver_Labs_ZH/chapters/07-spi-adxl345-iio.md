# 07｜SPI、regmap 與 IIO：ADXL345

保留自寫的晶片 ID 驅動與 overlay，供第 08 章使用。

## 1. 接線

本實驗使用 Raspberry Pi 3、SPI0 CE0，以及支援 3.3 V 供電和邏輯的
ADXL345 模組。先斷電，再依模組絲印接線。

| ADXL345 模組訊號 | Raspberry Pi 3 實體針腳 | SPI 功能 |
|---|---:|---|
| `VCC` 或 `3V3` | 1 | 3.3 V |
| `GND` | 6 | 接地 |
| `SCL` 或 `SCLK` | 23 | SCLK |
| `SDA` 或 `SDI` | 19 | MOSI |
| `SDO` | 21 | MISO |
| `CS` | 24 | CE0 |

## 2. 描述 SPI 裝置

建立 `adxl345-lab-overlay.dts`。這個 overlay 將 CE0 分配給感測器，
並停用同一個 CE0 上的 `spidev` 節點。

```dts
/dts-v1/;
/plugin/;

/ {
    fragment@0 {
        target = <&spi0>;

        __overlay__ {
            #address-cells = <1>;
            #size-cells = <0>;
            status = "okay";

            accelerometer@0 {
                compatible = "example,adxl345-id";
                reg = <0>;
                spi-max-frequency = <1000000>;
                spi-cpol;
                spi-cpha;
            };
        };
    };

    fragment@1 {
        target = <&spidev0>;

        __overlay__ {
            status = "disabled";
        };
    };
};
```

`reg = <0>` 指 SPI 控制器的 **chip select 0**。`spi-cpol` 和
`spi-cpha` 一起指定 SPI mode 3。實驗先使用 1 MHz 時脈。

```bash
dtc -@ -I dts -O dtb \
    -o adxl345-lab.dtbo adxl345-lab-overlay.dts
```

把 `adxl345-lab.dtbo` 放進韌體實際使用的開機分割區的 `overlays/`，
並在 `config.txt` 加入：

```ini
dtoverlay=adxl345-lab
```

重新開機後，`ls /sys/bus/spi/devices/` 應可看到 `spi0.0`。

## 3. 用 `regmap` 讀晶片 ID

建立 `adxl345_id.c`：

```c
#include <linux/errno.h>
#include <linux/module.h>
#include <linux/of.h>
#include <linux/regmap.h>
#include <linux/spi/spi.h>

#define ADXL345_REG_DEVID 0x00
#define ADXL345_DEVICE_ID 0xe5

static const struct regmap_config adxl345_id_regmap = {
    .reg_bits = 8,
    .val_bits = 8,
    .read_flag_mask = 0x80,
};

static int adxl345_id_probe(struct spi_device *spi)
{
    struct regmap *map;
    unsigned int id;
    int ret;

    map = devm_regmap_init_spi(spi, &adxl345_id_regmap);
    if (IS_ERR(map))
        return dev_err_probe(&spi->dev, PTR_ERR(map),
                             "cannot initialize SPI regmap\n");

    ret = regmap_read(map, ADXL345_REG_DEVID, &id);
    if (ret)
        return dev_err_probe(&spi->dev, ret, "cannot read device ID\n");

    if (id != ADXL345_DEVICE_ID) {
        dev_err(&spi->dev, "unexpected device ID: 0x%02x\n", id);
        return -ENODEV;
    }

    dev_info(&spi->dev, "ADXL345 detected, device ID: 0x%02x\n", id);
    return 0;
}

static const struct of_device_id adxl345_id_match[] = {
    { .compatible = "example,adxl345-id" },
    { }
};
MODULE_DEVICE_TABLE(of, adxl345_id_match);

static struct spi_driver adxl345_id_driver = {
    .driver = {
        .name = "adxl345-id",
        .of_match_table = adxl345_id_match,
    },
    .probe = adxl345_id_probe,
};

module_spi_driver(adxl345_id_driver);

MODULE_LICENSE("GPL");
MODULE_DESCRIPTION("ADXL345 SPI device ID lab");
```

建立 `Makefile`：

```makefile
obj-m := adxl345_id.o
```

用目標核心的建置環境編譯，並確認核心提供 `REGMAP_SPI`。如果 Pi 上已有
對應的核心 headers，可直接在 Pi 執行：

```bash
make -C "/lib/modules/$(uname -r)/build" M="$PWD" modules
sudo insmod ./adxl345_id.ko
sudo dmesg | grep -E 'adxl345-id|ADXL345 detected' | tail
```

預期看到 `ADXL345 detected, device ID: 0xe5`。

`regmap_read()` 接收的是暫存器位址 `0x00`。`read_flag_mask = 0x80`
會讓 SPI regmap 在送出的命令中設定讀取位元。這段程式只做單暫存器讀取。
如果實驗室有邏輯分析儀，可確認 CS 有拉低、MOSI 送出 `0x80`，
以及 MISO 在資料欄位回傳 `0xe5`。

## 4. 透過 IIO 讀三軸資料

將 overlay 裡的 `compatible` 改成：

```dts
compatible = "adi,adxl345";
```

重新編譯並部署 overlay，再重開機。確認目標核心有啟用 IIO 與
`CONFIG_ADXL345_SPI`。這次會由 Linux 的 ADXL345 SPI 驅動接管 CE0。

先列出所有 IIO 裝置，找出標成 `adxl345` 的目錄：

```bash
for dev in /sys/bus/iio/devices/iio:device*; do
    [ -r "$dev/name" ] || continue
    printf '%s: ' "$dev"
    cat "$dev/name"
done
```

假設它是 `iio:device0`：

```bash
dev=/sys/bus/iio/devices/iio:device0

for axis in x y z; do
    printf '%s: ' "$axis"
    cat "$dev/in_accel_${axis}_raw"
done

cat "$dev/in_accel_scale"
```

把模組平放，記下三軸讀值。再將模組轉 90 度，重讀一次。原始值乘上
`in_accel_scale` 可換算成 m/s²。靜止時，與重力方向平行的軸應讀到
約 `+9.8` 或 `-9.8 m/s²`，符號取決於模組朝向。

## 5. 驗收與延伸

- **SPI 通訊**：自寫驅動成功讀到 `0xe5`。
- **IIO 介面**：系統驅動建立三軸的 `raw` 與 `scale` 屬性。轉動模組後，
  可以從讀值辨識哪一軸承受主要的重力分量。
- **連續採樣**：先以固定間隔反覆讀取 sysfs，觀察三軸變化。若要驗證
  有緩衝區的串流採樣，再依目標核心的 ADXL345 驅動支援情況加入中斷接線、
  IIO buffer 與掃描欄位設定，從 `/dev/iio:deviceN` 讀取資料。

參考：
- [Analog Devices ADXL345 資料手冊](https://www.analog.com/media/en/technical-documentation/data-sheets/ADXL345.pdf)
- [Linux 核心文件 · ADXL345 驅動](https://www.kernel.org/doc/html/v6.19-rc4/iio/adxl345.html)
