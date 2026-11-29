# 03｜阻塞讀取、等待佇列與 poll()

第二課的字元裝置讀到訊息尾端就回傳 `0`，讓 `cat` 結束。這一課的裝置代表持續運作的事件來源。佇列暫時沒有資料時，阻塞模式的 `read()` 會等下一筆資料。若程式用 `O_NONBLOCK` 開啟裝置，佇列為空時就立即回傳 `EAGAIN`。

## 1. 建立 `Makefile`

```makefile
obj-m := demo_events.o
```

## 2. 建立 `demo_events.c`

```c
#include <linux/errno.h>
#include <linux/fs.h>
#include <linux/kfifo.h>
#include <linux/miscdevice.h>
#include <linux/module.h>
#include <linux/mutex.h>
#include <linux/poll.h>
#include <linux/uaccess.h>
#include <linux/wait.h>

#define FIFO_CAPACITY 256
#define MAX_WRITE_SIZE 128

static DEFINE_KFIFO(event_fifo, unsigned char, FIFO_CAPACITY);
static DEFINE_MUTEX(event_lock);
static DECLARE_WAIT_QUEUE_HEAD(event_wait);

/*
 * Update readiness while holding event_lock. The wait condition and poll
 * can then check readiness without taking the mutex.
 */
static bool data_ready;

static ssize_t event_read(struct file *file, char __user *buf,
                          size_t count, loff_t *pos)
{
    unsigned int copied;
    int ret;

    if (!count)
        return 0;

    for (;;) {
        ret = mutex_lock_interruptible(&event_lock);
        if (ret)
            return ret;

        if (!kfifo_is_empty(&event_fifo))
            break;

        mutex_unlock(&event_lock);

        if (file->f_flags & O_NONBLOCK)
            return -EAGAIN;

        ret = wait_event_interruptible(event_wait, READ_ONCE(data_ready));
        if (ret)
            return ret;
    }

    ret = kfifo_to_user(&event_fifo, buf,
                       min_t(size_t, count, FIFO_CAPACITY), &copied);
    WRITE_ONCE(data_ready, !kfifo_is_empty(&event_fifo));
    mutex_unlock(&event_lock);

    if (copied)
        return copied;

    return ret;
}

static ssize_t event_write(struct file *file, const char __user *buf,
                           size_t count, loff_t *pos)
{
    unsigned char incoming[MAX_WRITE_SIZE];
    unsigned int queued;

    if (!count)
        return 0;

    if (count > sizeof(incoming))
        return -EMSGSIZE;

    if (copy_from_user(incoming, buf, count))
        return -EFAULT;

    mutex_lock(&event_lock);

    if (kfifo_avail(&event_fifo) < count) {
        mutex_unlock(&event_lock);
        return -EAGAIN;
    }

    queued = kfifo_in(&event_fifo, incoming, count);
    WRITE_ONCE(data_ready, true);
    mutex_unlock(&event_lock);

    wake_up_interruptible(&event_wait);
    return queued;
}

static __poll_t event_poll(struct file *file, poll_table *wait)
{
    poll_wait(file, &event_wait, wait);

    if (READ_ONCE(data_ready))
        return EPOLLIN | EPOLLRDNORM;

    return 0;
}

static const struct file_operations event_fops = {
    .owner = THIS_MODULE,
    .open  = nonseekable_open,
    .read  = event_read,
    .write = event_write,
    .poll  = event_poll,
};

static struct miscdevice event_device = {
    .minor = MISC_DYNAMIC_MINOR,
    .name  = "demo-events",
    .fops  = &event_fops,
};

static int __init event_init(void)
{
    return misc_register(&event_device);
}

static void __exit event_exit(void)
{
    misc_deregister(&event_device);
}

module_init(event_init);
module_exit(event_exit);

MODULE_LICENSE("GPL");
MODULE_DESCRIPTION("Blocking read and poll lab");
```

## 3. 用兩個終端驗證 `read()`

在 QEMU 虛擬機內編譯並載入：

```bash
make -C "/lib/modules/$(uname -r)/build" M="$PWD" modules
sudo insmod ./demo_events.ko
ls -l /dev/demo-events
```

**終端 A** 執行以下指令。`dd` 請求讀取一個區塊，此時佇列是空的，指令會停在讀取階段。

```bash
sudo dd if=/dev/demo-events bs=128 count=1 status=none
```

**終端 B** 寫入模擬的按鍵事件：

```bash
printf 'BUTTON_PRESS\n' | sudo tee /dev/demo-events >/dev/null
```

終端 A 應印出 `BUTTON_PRESS` 然後結束。再執行一次終端 A 的指令，它應該重新等待，因為上一筆資料已經被取出。

## 4. 驗證 `O_NONBLOCK` 與 `poll()`

先讓上一步的 `dd` 讀完並退出。把下面的程式存成 `poll_events.py`。

```python
import os
import select

fd = os.open("/dev/demo-events", os.O_RDONLY | os.O_NONBLOCK)

try:
    try:
        os.read(fd, 128)
    except BlockingIOError:
        print("Queue is empty. Immediate read returned EAGAIN.", flush=True)
    else:
        raise SystemExit("Queue must be empty when the test starts.")

    poller = select.poll()
    poller.register(fd, select.POLLIN)

    print("Waiting for an event...", flush=True)
    for _, flags in poller.poll():
        if flags & select.POLLIN:
            data = os.read(fd, 128)
            print(data.decode("utf-8", errors="replace"), end="")
finally:
    os.close(fd)
```

在終端 A 執行：

```bash
sudo python3 poll_events.py
```

等畫面出現 `Waiting for an event...`，再從終端 B 寫入：

```bash
printf 'BUTTON_RELEASE\n' | sudo tee /dev/demo-events >/dev/null
```

終端 A 應先顯示空佇列讀取的 `EAGAIN`，再等到 `poll()` 回報可讀，最後印出 `BUTTON_RELEASE`。測試完、兩個讀取程式都退出後，卸載模組：

```bash
sudo rmmod demo_events
```

## 5. 看懂喚醒為什麼有效

| 程式碼 | 作用 |
|---|---|
| `kfifo` | 保存還沒有被讀走的資料 |
| `wait_event_interruptible()` | 佇列沒有資料時讓讀取執行緒睡眠，等待條件成立或收到訊號 |
| `wake_up_interruptible()` | 寫入端在資料入列後，喚醒等待讀取的執行緒 |
| `poll_wait()` | 先登記要等哪個等待佇列，再檢查裝置目前是否可讀 |
| `event_lock` | 保護資料入列與出列，讓多個讀者和寫者可以共用同一條佇列 |

讀者醒來後會重新取得 mutex 並檢查佇列。要是另一個讀者先取走資料，它就回去等下一筆。寫入端的順序則是**先入列、再更新可讀狀態、最後喚醒**。

這個範例把事件當作位元組串流。一次 `write()` 的內容可能被幾次 `read()` 取完，所以 `\n` 是測試程式用的行分隔符。佇列空間不足時，整次寫入會回傳 `EAGAIN`。

## 下一個實驗 · 換成實體按鍵

先用 GPIO threaded IRQ 取代終端 B，讓按鍵事件由驅動程式排入佇列。使用 threaded handler 時可以沿用本課的 mutex。若改成由硬 IRQ handler 直接產生事件，就要把可睡眠的工作移到其他執行上下文，或改用符合硬 IRQ 上下文的同步方式。
