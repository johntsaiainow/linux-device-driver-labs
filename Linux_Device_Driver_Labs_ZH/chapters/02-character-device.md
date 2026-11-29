# 02｜透過 /dev 與核心交換資料

另建一個目錄，放入下列 `Makefile` 和 `demo_char.c`。這個模組會建立 `/dev/demo-char`，讓使用者程式讀取及更新核心裡的一段訊息。

## `Makefile`

```makefile
obj-m := demo_char.o
```

## `demo_char.c`

```c
#include <linux/errno.h>
#include <linux/fs.h>
#include <linux/miscdevice.h>
#include <linux/module.h>
#include <linux/mutex.h>
#include <linux/string.h>
#include <linux/uaccess.h>

#define DEMO_CAPACITY 128

static DEFINE_MUTEX(message_lock);
static char message[DEMO_CAPACITY] = "Hello from the kernel!\n";
static size_t message_len = sizeof("Hello from the kernel!\n") - 1;

static ssize_t demo_read(struct file *file, char __user *buf,
                         size_t count, loff_t *pos)
{
    ssize_t result;

    mutex_lock(&message_lock);
    result = simple_read_from_buffer(buf, count, pos, message, message_len);
    mutex_unlock(&message_lock);

    return result;
}

static ssize_t demo_write(struct file *file, const char __user *buf,
                          size_t count, loff_t *pos)
{
    char incoming[DEMO_CAPACITY];

    if (count == 0)
        return 0;

    if (count > sizeof(incoming))
        return -EMSGSIZE;

    if (copy_from_user(incoming, buf, count))
        return -EFAULT;

    mutex_lock(&message_lock);
    memcpy(message, incoming, count);
    message_len = count;
    mutex_unlock(&message_lock);

    return count;
}

static const struct file_operations demo_fops = {
    .owner = THIS_MODULE,
    .open  = nonseekable_open,
    .read  = demo_read,
    .write = demo_write,
};

static struct miscdevice demo_device = {
    .minor = MISC_DYNAMIC_MINOR,
    .name  = "demo-char",
    .fops  = &demo_fops,
};

static int __init demo_init(void)
{
    return misc_register(&demo_device);
}

static void __exit demo_exit(void)
{
    misc_deregister(&demo_device);
}

module_init(demo_init);
module_exit(demo_exit);

MODULE_LICENSE("GPL");
MODULE_DESCRIPTION("Character device lab");
```

## 編譯與驗收

在 QEMU 虛擬機內執行：

```bash
make -C "/lib/modules/$(uname -r)/build" M="$PWD" modules

sudo insmod ./demo_char.ko
ls -l /dev/demo-char
sudo cat /dev/demo-char

printf 'Message from userspace\n' | sudo tee /dev/demo-char >/dev/null
sudo cat /dev/demo-char
sudo dd if=/dev/demo-char bs=4 status=none

sudo rmmod demo_char
```

第一次 `cat` 應印出 `Hello from the kernel!`，第二次應印出 `Message from userspace`。`dd` 每次讀 4 bytes，仍應印出完整的一行。卸載模組後，`/dev/demo-char` 應消失。

## 用熟悉的 C 理解驅動程式

| 程式碼 | 作用 |
|---|---|
| `.read = demo_read` | 把函式指標存進結構，Linux 收到讀取請求時就呼叫它 |
| `copy_from_user()` | 把使用者空間的資料複製到核心的暫存陣列 |
| `mutex_lock()` | 保護共用的 `message` 和 `message_len` |
| `*pos` | 記錄已讀到的位置，讓下一次讀取可以接著讀 |

每次成功寫入會替換整則訊息，單次最多 128 bytes。讀到訊息尾端之後，下一次讀取會回傳 `0`，`cat` 收到 EOF 就會結束。

**練習**

寫一個與 `demo_read()` 簽名相同、固定回傳 `0` 的函式，再讓 `.read` 指向它。重新編譯並載入模組，觀察 `cat` 會立即結束，畫面上也沒有訊息。
