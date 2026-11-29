# 13｜Bluetooth 音訊：A2DP 播放與 HFP 雙向音訊

## 實驗環境

- Linux 開發主機或 Raspberry Pi，具備可用的 Bluetooth 控制器。
- 支援 A2DP 和 HFP 的藍牙耳機。
- BlueZ、PipeWire、WirePlumber，以及提供 PulseAudio 相容介面的 `pipewire-pulse`。
- 終端工具 `bluetoothctl`、`wpctl`、`pactl`、`paplay` 和 `parecord`。
- 一個時長約 15 秒的本機 WAV 音檔，下文稱為 `test.wav`。

本章以 Linux 主機播放音訊、藍牙耳機接收音訊為配置。進入 HFP 時，
Linux 主機是 Audio Gateway（AG），耳機是 Hands-Free（HF）。

## 1. 配對並辨識音訊裝置

把耳機設為配對模式，執行 `bluetoothctl`，在互動介面中輸入：

```text
power on
agent on
default-agent
scan on
```

找到耳機後，用實際位址替換下方的 `AA:BB:CC:DD:EE:FF`：

```text
pair AA:BB:CC:DD:EE:FF
info AA:BB:CC:DD:EE:FF
```

若 `info` 顯示尚未連線，執行：

```text
connect AA:BB:CC:DD:EE:FF
```

確認 `Connected: yes` 後，執行 `scan off` 和 `quit`。接著在一般使用者的
終端查看音訊端點：

```bash
wpctl status
pactl list short cards
pactl list cards
```

從輸出記下耳機的音效卡名稱，以及 `Profiles` 下列出的 A2DP 和 HFP
profile 名稱。切換 profile 時請使用實際列出的名稱，因為名稱可能隨音訊
堆疊和編解碼器而不同。

## 2. A2DP｜讓耳機播放音樂

把下方兩個變數設為上一節查到的值：

```bash
card='填入藍牙音效卡名稱'
a2dp_profile='填入可用的 A2DP profile 名稱'

pactl set-card-profile "$card" "$a2dp_profile"
pactl list short sinks
```

從清單複製耳機的播放端點名稱，再指定該端點播放：

```bash
bt_sink='填入藍牙耳機的 sink 名稱'
paplay --device="$bt_sink" ./test.wav
```

**驗收**：音檔從藍牙耳機播出。記下使用的 profile 與 sink 名稱。
A2DP 這一步驗證的是音樂播放路徑。

## 3. HFP｜同時驗證耳機播放與麥克風

切換到可用的 HFP profile，再重新列出端點。切換後請重新查找，
因為 A2DP 的端點名稱可能已經改變。

```bash
hfp_profile='填入可用的 HFP profile 名稱'

pactl set-card-profile "$card" "$hfp_profile"
pactl list short sinks
pactl list short sources
```

找出藍牙耳機的 HFP 播放端點與麥克風端點。選擇麥克風時，略過名稱
以 `.monitor` 結尾的端點，那是播放輸出的監聽來源。

**終端 A** 開始錄製耳機麥克風：

```bash
hfp_source='填入藍牙耳機的 microphone source 名稱'
parecord --device="$hfp_source" --file-format=wav ./hfp-mic.wav
```

**終端 B** 在錄音仍進行時播放測試音：

```bash
hfp_sink='填入藍牙耳機的 HFP sink 名稱'
paplay --device="$hfp_sink" ./test.wav
```

聽見耳機裡的測試音時，同時對耳機麥克風說一句話。回到終端 A 按
`Ctrl+C` 結束錄音，再播放錄下來的檔案：

```bash
paplay --device="$hfp_sink" ./hfp-mic.wav
```

**驗收**：錄音進行時，耳機能播放測試音。錄音檔也能聽見當時對耳機
麥克風說的話。這一步驗證本機的雙向音訊路徑。接入通話應用程式後，
還要用另一端通話者驗證實際通話。

## 4. 切回 A2DP，再驗證一次

```bash
pactl set-card-profile "$card" "$a2dp_profile"
pactl list short sinks
```

重新確認 A2DP 的播放端點，再播放 `test.wav`。完整驗收順序為：

| 階段 | 驗收結果 |
|---|---|
| A2DP | 耳機可播放音樂 |
| HFP | 耳機能同時播音與收音 |
| 切回 A2DP | 音樂播放恢復 |

## 5. 整合進 Yocto 映像

先確認映像具備板上藍牙控制器的驅動與韌體、BlueZ、PipeWire、
WirePlumber 和 Bluetooth 音訊支援。保留本章的終端工具，方便在
實機上驗證 profile 和音訊端點，再將相同路徑接進播放器或通話程式。

若 Bluetooth 已連線，但 `wpctl status` 裡沒有耳機，先確認
PipeWire 與 WirePlumber 正在**執行音訊程式的使用者環境**中運作。
在純終端或開機自動啟動的設備上，也要確認 WirePlumber 的工作階段
設定允許該使用者存取 Bluetooth 音訊裝置。

參考：
- [WirePlumber Bluetooth 設定](https://pipewire.pages.freedesktop.org/wireplumber/daemon/configuration/bluetooth.html)
- [pactl 指令手冊](https://man.archlinux.org/man/pactl.1)
