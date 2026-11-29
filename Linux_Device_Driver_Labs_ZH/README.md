# Linux 裝置驅動程式實作教材

從 QEMU 裡的第一個核心模組開始，逐步練習事件等待、實體周邊、驅動除錯與 Yocto 映像整合。

## 實驗環境

| 工作 | 環境 |
|---|---|
| 編輯原始碼 | Linux 開發主機，使用 VS Code 或其他編輯器 |
| 編譯、載入與卸載練習模組 | QEMU Linux 虛擬機 |
| SSD1306 接線與 I²C 測試 | Raspberry Pi 3 Model B |

外部模組要使用目標核心對應的建置環境編譯。在要載入模組的系統上執行 `uname -r`，即可確認目前的核心版本。

## 教材目錄

### 核心基礎

- [01　第一個核心模組](chapters/01-kernel-module.md)
- [02　透過 /dev 與核心交換資料](chapters/02-character-device.md)
- [03　阻塞讀取、等待佇列與 poll()](chapters/03-blocking-read-poll.md)
- [04　用實體按鍵喚醒 read() 和 poll()](chapters/04-gpio-button.md)

### 板上周邊與驅動生命週期

- [05　I²C OLED：SSD1306 接線與驅動實作路線](chapters/05-i2c-ssd1306.md)
- [06　I²C 即時時鐘：DS3231](chapters/06-i2c-ds3231.md)
- [07　SPI、regmap 與 IIO：ADXL345](chapters/07-spi-adxl345-iio.md)
- [08　驅動生命週期：故障注入與重新綁定](chapters/08-driver-lifecycle.md)

### USB 與 Bluetooth

- [09　USB 介面驅動：從列舉到熱插拔](chapters/09-usb-hotplug.md)
- [10　USB 裝置辨識：描述元與插拔事件](chapters/10-usb-device-inspection.md)
- [11　USB 攝影機：用 V4L2 擷取影像](chapters/11-usb-camera-v4l2.md)
- [12　Bluetooth LE：從掃描到 GATT 通知](chapters/12-bluetooth-ble.md)
- [13　Bluetooth 音訊：A2DP 播放與 HFP 雙向音訊](chapters/13-bluetooth-audio.md)

### 部署

- [14　Yocto：把外部核心模組封裝進映像](chapters/14-yocto-module.md)

## 整機驗收

1. 用新建的 Yocto 映像冷開機，確認板級設定與所需的模組已載入。
2. 按實體按鍵，驗證應用程式收到事件，OLED 隨應用程式狀態更新。
3. 離線關機斷電後再開機，分別驗證 RTC 走時與開機時間恢復。

教材中的命令、接線和驅動範例需以目標核心與實機驗收為準。
