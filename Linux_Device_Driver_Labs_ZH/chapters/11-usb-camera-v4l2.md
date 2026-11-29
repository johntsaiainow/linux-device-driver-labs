# 11｜USB 攝影機：用 V4L2 擷取影像

**驗收目標**：找出攝影機的影像擷取節點，列出支援的格式，用 `mmap()` 擷取一張可開啟的照片。

## 1. 辨識 USB 攝影機與影像節點

將 USB 攝影機接到 Linux 開發主機或 Raspberry Pi。安裝 `v4l-utils` 後，在終端執行：

```bash
lsusb
lsusb -t
v4l2-ctl --list-devices
```

`lsusb -t` 顯示 USB 介面的驅動。若攝影機使用標準 USB Video Class，通常會看到 `uvcvideo`。`v4l2-ctl --list-devices` 則顯示攝影機對應的 `/dev/videoN`。

一台攝影機可能有多個節點。用下列指令確認要用的節點有 **Video Capture** 和 **Streaming** 能力。以下以 `/dev/video0` 為例，請依實機結果更換。

```bash
v4l2-ctl -d /dev/video0 --all
v4l2-ctl -d /dev/video0 --list-formats-ext
```

## 2. 擷取第一張照片

如果攝影機支援 `640×480` 的 `MJPG`，執行：

```bash
v4l2-ctl -d /dev/video0 \
  --set-fmt-video=width=640,height=480,pixelformat=MJPG \
  --get-fmt-video \
  --stream-mmap=4 \
  --stream-count=1 \
  --stream-to=frame.jpg

file frame.jpg
```

先確認回報的實際像素格式是 `MJPG`，再確認 `file` 將輸出辨識為 JPEG，最後打開照片檢查畫面。若攝影機只提供 `YUYV`，請選擇支援的解析度與格式，輸出為 `frame.raw`。YUYV 是原始像素資料，需要用實際解析度和像素格式解碼。

## 3. 把命令列實驗改寫成 C

先做單平面 V4L2 擷取。程式依下列順序操作：

| 順序 | 呼叫 | 工作 |
|---:|---|---|
| 1 | `open()`、`VIDIOC_QUERYCAP` | 開啟裝置並確認擷取與串流能力 |
| 2 | `VIDIOC_S_FMT` | 設定格式，讀取驅動回傳的實際解析度與像素格式 |
| 3 | `VIDIOC_REQBUFS`、`VIDIOC_QUERYBUF`、`mmap()` | 向驅動申請緩衝區，查詢位置並映射到程式 |
| 4 | `VIDIOC_QBUF`、`VIDIOC_STREAMON` | 將空緩衝區交給驅動，開始擷取 |
| 5 | `poll()`、`VIDIOC_DQBUF` | 等影像就緒，再取得已填入資料的緩衝區 |
| 6 | 寫檔，或處理後呼叫 `VIDIOC_QBUF` | 用 `bytesused` 決定有效資料長度。若要繼續擷取，處理完再把緩衝區交回驅動 |
| 7 | `VIDIOC_STREAMOFF`、`munmap()`、`close()` | 停止串流，解除映射並關閉裝置 |

**這一章要追的是緩衝區的所有權。** `QBUF` 之後，緩衝區交給驅動填寫。`DQBUF` 成功後，應用程式才能讀取裡面的影像。需要繼續擷取時，應用程式處理完影像，就把緩衝區重新排回去。

## 4. 實作練習

1. **單張拍攝**：用 C 擷取一張 MJPEG 影像，讓輸出能像命令列產出的 `frame.jpg` 一樣開啟。
2. **連續擷取**：取出 100 張影像，每張用完就把緩衝區排回去。記錄總時間，算出實際幀率。
3. **逾時與拔除**：為 `poll()` 設定有限等待時間。擷取期間拔掉攝影機，確認程式遇到逾時或裝置錯誤時能離開擷取迴圈並釋放資源。

## 5. 整合進 Yocto 映像

確認目標核心具備 V4L2 與 UVC 攝影機支援，並將 `v4l-utils` 加入映像作為驗收工具。先用 `v4l2-ctl` 在目標板擷取一張照片，再封裝自己的 C 擷取程式。這樣發生問題時，可以分別檢查影像節點、格式設定和應用程式。

參考：[Linux 核心文件 · V4L2 Memory-Mapped Streaming I/O](https://docs.kernel.org/userspace-api/media/v4l/mmap.html)
