# Linux 裝置驅動程式實作教材

**[English](README.md) | 繁體中文**

[學習感言](學習感言.md) · [Learning Journey](learning-journey.md)

從 QEMU 裡的第一個核心模組開始，逐步練習事件等待、實體周邊、驅動除錯，最後用 Yocto 把外部模組封進映像。本教材有英文版和繁體中文版。

## 版本

| 語言 | 資料夾 |
|---|---|
| English | [Linux_Device_Driver_Labs_EN](Linux_Device_Driver_Labs_EN/README.md) |
| 繁體中文 | [Linux_Device_Driver_Labs_ZH](Linux_Device_Driver_Labs_ZH/README.md) |

兩個版本都有自己的 `README.md`，章節同樣是 `chapters/` 底下的 14 章。

## 實驗環境

| 工作 | 環境 |
|---|---|
| 編輯原始碼 | Linux 開發主機 |
| 編譯、載入與卸載練習模組 | QEMU Linux 虛擬機（核心須對應） |
| 實體周邊 | Raspberry Pi 3 Model B |

## 教材目錄

### 核心基礎

- 01　第一個核心模組
- 02　透過 `/dev` 與核心交換資料
- 03　阻塞讀取、等待佇列與 `poll()`
- 04　用實體按鍵喚醒 `read()` 和 `poll()`

### 板上周邊與驅動生命週期

- 05　I²C OLED：SSD1306
- 06　I²C 即時時鐘：DS3231
- 07　SPI、regmap 與 IIO：ADXL345
- 08　驅動生命週期：故障注入與重新綁定

### USB 與 Bluetooth

- 09　USB 介面驅動：從列舉到熱插拔
- 10　USB 裝置辨識
- 11　USB 攝影機：V4L2
- 12　Bluetooth LE：從掃描到 GATT 通知
- 13　Bluetooth 音訊：A2DP 與 HFP

### 部署

- 14　Yocto：把外部核心模組封裝進映像

教材中的命令、接線和驅動範例，需以目標核心與實機驗收為準。
