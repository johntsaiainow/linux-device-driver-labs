# 14｜Yocto：把外部核心模組封裝進映像

使用第 02 章的 `demo_char.c`，以 Yocto 5.0 Scarthgap 為例。

## 實驗目標

用 Yocto 的 `module` 類別編譯第 02 章的 `demo_char.c`，把產出的 `.ko` 安裝到映像，再從目標板驗證 `/dev/demo-char`。下列 recipe 採用 **Yocto 5.0 Scarthgap** 的目錄寫法。

## 第一步 · 把原始碼加入現有 layer

在已加入 `BBLAYERS` 的自訂 layer 中建立下列目錄。`demo_char.c` 沿用第 02 章的程式。

```text
meta-lab/
  recipes-kernel/
    demo-char/
      demo-char_1.0.bb
      files/
        demo_char.c
        Makefile
```

## 第二步 · 建立支援 Kbuild 的 Makefile

這份 `Makefile` 比第二課多了 `modules_install`。Yocto 會傳入 `KERNEL_SRC`，讓 Kbuild 使用目標核心的建置環境。

```makefile
obj-m := demo_char.o
KERNEL_SRC ?= /lib/modules/$(shell uname -r)/build

.PHONY: all modules_install

all:
	$(MAKE) -C "$(KERNEL_SRC)" M="$(CURDIR)" modules

modules_install:
	$(MAKE) -C "$(KERNEL_SRC)" M="$(CURDIR)" modules_install
```

兩個 `$(MAKE)` 指令前要用 Tab 縮排。

## 第三步 · 寫 recipe

範例以本教材的模組原始碼採 GPL-2.0-only 授權為前提。若改封裝其他程式，請依該原始碼的實際授權調整兩個授權欄位。

```bitbake
SUMMARY = "Character device lab kernel module"
LICENSE = "GPL-2.0-only"
LIC_FILES_CHKSUM = "file://${COMMON_LICENSE_DIR}/GPL-2.0-only;md5=801f80980d171dd6425610833a22dbe6"

inherit module

SRC_URI = "file://demo_char.c file://Makefile"
S = "${WORKDIR}"
```

進入 Yocto 的建置環境後，先單獨建置 recipe 並確認套件名稱：

```bash
bitbake demo-char
oe-pkgdata-util list-pkgs | grep 'kernel-module-demo-char'
```

## 第四步 · 放進映像

在自己的 image recipe 加入以下設定。實驗期間也可先放在 `conf/local.conf`。

```bitbake
IMAGE_INSTALL:append = " kernel-module-demo-char"
```

重新建置你的映像。以下以 `core-image-minimal` 為例：

```bash
bitbake core-image-minimal
```

如果要讓這個練習模組隨開機載入，可在模組 recipe 加上：

```bitbake
KERNEL_MODULE_AUTOLOAD += "demo_char"
```

`demo-char` 是 recipe 名稱，`kernel-module-demo-char` 是映像安裝使用的套件名稱，`demo_char` 是 `modprobe` 使用的模組名稱。

## 第五步 · 在目標板驗收

用新映像開機，以 root 身分執行：

```bash
uname -r
modprobe demo_char
ls -l /dev/demo-char
cat /dev/demo-char

printf 'Hello from the target\n' > /dev/demo-char
cat /dev/demo-char

modprobe -r demo_char
```

能讀回寫入的文字，且卸載後裝置節點消失，就完成從原始碼、交叉編譯、套件到目標映像的驗收。若設定了開機自動載入，重開機後先執行 `lsmod` 和 `ls -l /dev/demo-char`，再驗證讀寫。

封裝 USB 或 SSD1306 時，可沿用同一個 `inherit module` 流程。USB 保留裝置配對表，並確認目標核心具備 USB 主機支援。SSD1306 則透過 BSP 整合對應的 Device Tree 節點或 overlay，再驗證 I²C 裝置與驅動是否成功綁定。

參考：[Yocto Project · Linux Kernel Development Manual](https://docs.yoctoproject.org/scarthgap/kernel-dev/common.html)
