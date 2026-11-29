# 01｜第一個核心模組

在同一個目錄建立 `hello.c` 和 `Makefile`。

## `hello.c`

```c
#include <linux/init.h>
#include <linux/module.h>

static int __init hello_init(void)
{
    pr_info("hello_lab: loaded\n");
    return 0;
}

static void __exit hello_exit(void)
{
    pr_info("hello_lab: unloaded\n");
}

module_init(hello_init);
module_exit(hello_exit);

MODULE_LICENSE("GPL");
```

## `Makefile`

```makefile
obj-m := hello.o
```

## 編譯與驗收

在 QEMU 虛擬機內切到原始碼所在的目錄，執行下列指令。確認編譯成功後再載入模組。

```bash
make -C "/lib/modules/$(uname -r)/build" M="$PWD" modules
modinfo -F vermagic ./hello.ko

sudo insmod ./hello.ko
sudo rmmod hello
sudo dmesg | grep 'hello_lab:' | tail -n 2
```

預期先看見 `hello_lab: loaded`，再看見 `hello_lab: unloaded`。`module_init()` 和 `module_exit()` 指定核心載入與卸載模組時要呼叫的函式。

**練習**

加入 `#include <linux/errno.h>`，把 `hello_init()` 的回傳值改成 `-EINVAL`。重新編譯並執行 `insmod`，觀察載入失敗，以及日誌沒有新增 `unloaded` 訊息。如果初始化途中已取得資源，初始化函式要在錯誤路徑自行釋放。
