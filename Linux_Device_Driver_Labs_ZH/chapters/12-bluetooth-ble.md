# 12｜Bluetooth LE：從掃描到 GATT 通知

**驗收目標**：讓 Linux 找到 BLE 周邊、建立連線、辨識 GATT 特徵值，
並在周邊主動送出資料時看到通知。

## 1. 準備設備

- Linux 開發主機，或具備可用 Bluetooth 控制器的 Raspberry Pi。
- 已安裝且正在執行的 BlueZ。
- 一個會提供 GATT 通知的 BLE 周邊，例如心率感測器，或執行 BLE
  GATT Server 範例的 ESP32。若使用 ESP32，可以讓它定時通知一個
  遞增的計數值，方便觀察有沒有持續收到資料。

## 2. 掃描並連線

先執行 `bluetoothctl`。下列指令在它的互動介面中輸入：

```text
list
show
power on
scan le
```

找到目標周邊後記下位址。用實際位址替換下方的 `AA:BB:CC:DD:EE:FF`：

```text
connect AA:BB:CC:DD:EE:FF
info AA:BB:CC:DD:EE:FF
scan off
```

確認 `Connected: yes`。若周邊的特徵值需要配對才能存取，可先執行
`agent on` 和 `default-agent`，再用 `pair AA:BB:CC:DD:EE:FF`
完成配對。用 `info` 確認當前狀態，若未連線再執行 `connect`。

## 3. 找出資料所在的特徵值

BLE 周邊透過 GATT 暴露資料。**Service** 是一組相關功能，
**Characteristic** 是其中可讀、可寫或可訂閱的資料項目。

在 `bluetoothctl` 裡執行：

```text
menu gatt
list-attributes
```

從輸出找到目標 characteristic 的完整物件路徑。若使用標準心率感測器，
可以找 UUID `00002a37-0000-1000-8000-00805f9b34fb`，也就是
Heart Rate Measurement。若使用 ESP32 自訂服務，請依韌體設定的 UUID 尋找。

選取該 characteristic，並查看它支援的操作：

```text
select-attribute /org/bluez/hci0/dev_AA_BB_CC_DD_EE_FF/serviceXXXX/charYYYY
attribute-info
```

上面的路徑是格式示意。請完整複製 `list-attributes` 列出的路徑。

| 特徵值的旗標 | 可做的操作 |
|---|---|
| `read` | 執行 `read`，主動讀取一次 |
| `notify` 或 `indicate` | 執行 `notify on`，等待周邊送來更新 |

## 4. 收到第一筆通知

選定支援通知的 characteristic 後執行：

```text
notify on
```

讓周邊產生資料。例如啟動 ESP32 的計數通知，或讓心率感測器開始量測。
保留 `bluetoothctl` 在前景，觀察 characteristic 的 `Value` 更新。
確認收到數筆資料後，停止通知並中斷連線：

```text
notify off
back
disconnect AA:BB:CC:DD:EE:FF
quit
```

**驗收標準**：看見連線成功、找到正確的 characteristic，並在周邊
產生新資料時看到 `Value` 更新。若已連線卻沒有資料，先確認選到的是
支援通知的 characteristic，再確認周邊真的開始傳送。

## 5. 追蹤通知怎麼到應用程式

在訂閱前，另開一個終端執行：

```bash
sudo busctl monitor org.bluez
```

重新執行 `notify on`，觀察 BlueZ 的 D-Bus 訊息。找出目標 characteristic
路徑，以及 `org.freedesktop.DBus.Properties` 的 `PropertiesChanged`
訊號中的 `Value`。

下一個程式練習是寫一個 D-Bus 客戶端，對目標
`org.bluez.GattCharacteristic1` 呼叫 `StartNotify()`，在事件迴圈處理
對應的 `PropertiesChanged`，並把收到的位元組依周邊協定解碼。
這跟 GPIO 課的等待方式有同樣的應用程式觀念：程式註冊想等的事件，
資料到了再執行處理函式。

## 6. 整合進 Yocto 映像

先確認映像包含板上 Bluetooth 控制器所需的核心支援、韌體與初始化設定，
再加入 BlueZ 服務和 `bluetoothctl`。從新映像開機，依序驗證：

1. `bluetoothctl list` 能看到本機控制器。
2. `scan le` 能找到目標周邊。
3. 能連線、列出 GATT 特徵值並收到通知。
4. 周邊斷線後重新連上，可以再次訂閱並收到資料。

參考：[BlueZ `bluetoothctl` GATT 子選單](https://manpages.debian.org/trixie/bluez/bluetoothctl-gatt.1.en.html)
