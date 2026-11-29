# 10｜USB 裝置辨識：描述元與插拔事件

沿用第 09 章的 USB 列舉觀念。本章以 USB Rocket Launcher 為辨識範例，驗收描述元、驅動綁定及插拔通知。

**驗收目標**：從插拔紀錄辨識裝置，找出 VID:PID、介面類別與綁定的核心驅動，再確認 Linux 是否暴露對應的 `hidraw` 節點。

## 1. 觀察 USB 列舉

先取下玩具上的泡棉彈，保持發射槽空置。在終端 A 觀察核心日誌：

```bash
sudo dmesg -w
```

插入 USB 裝置後，在終端 B 執行：

```bash
lsusb
lsusb -t
```

記下新增裝置的 `VID:PID`，再查看它的描述元。將 `VID:PID` 換成實際值：

```bash
sudo lsusb -v -d VID:PID
```

| 觀察項目 | 要確認的事 |
|---|---|
| `idVendor` / `idProduct` | Linux 列舉到的是哪個 USB 裝置？ |
| `bInterfaceClass` | 介面宣告為 HID、廠商自訂，還是其他類型？ |
| `Endpoint Descriptor` | 各端點的方向與傳輸類型是什麼？ |
| `lsusb -t` | Linux 已經把這個介面綁定到哪個驅動？ |

## 2. 如果出現 `/dev/hidrawN`

用下列指令辨識每個節點對應的 USB 裝置：

```bash
for path in /sys/class/hidraw/hidraw*; do
    [ -r "$path/device/uevent" ] || continue
    printf '\n%s\n' "/dev/${path##*/}"
    cat "$path/device/uevent"
done
```

把 `HID_ID` 的廠商與產品欄位和 `lsusb` 的 VID:PID 對起來。`hidraw` 編號可能在重新插拔後改變，所以程式應依裝置識別資訊尋找節點。

## 3. 把熱插拔變成程式可以等待的事件

```bash
udevadm monitor --kernel --udev --property
```

拔除裝置再插回，觀察 `remove` 和 `add`。延伸練習是寫一個使用 `libudev` 的 C 程式，把 monitor 的檔案描述符交給 `poll()`，只印出目標 VID:PID 的插拔事件。

這和實體 GPIO 按鍵課用的是同一個應用程式設計：程式平時等待，事件到了再做事。GPIO 課等的是字元裝置可讀，這一課等的是 USB 裝置插入與移除。

## 4. Yocto 映像驗收

先把 `usbutils` 與實際使用的裝置事件監控工具放進映像。若實機描述元確認是 HID，再確認映像核心具備相應的 USB HID 與 `hidraw` 支援。從新映像開機後，重做「列舉 → 驅動綁定 → 插拔通知」三項驗收。
