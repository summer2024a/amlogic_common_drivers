# S4 / AP201：SDIO WiFi 与 `aml_wifi` 说明

本文面向 **`s4_s905w2_2g.dts`** 合并结果（含 **`s4_s905w2_ap201_1g.dts`** + **`coreelec_s4_common.dtsi`**），说明 **MMC 主机 `sd_emmc_a`**、**平台设备 `aml_wifi`**、**`wifi_dt` 驱动** 与用户态 **ioctl** 的关系。最终以 **`*.dtb`** 与实机 **`dmesg`** 为准。

---

## 1. DTS 里与 WiFi 相关的两处描述

### 1.1 `&sd_emmc_a`（SDIO 总线）

板级片段（摘自 `s4_s905w2_ap201_1g.dts`）：

- **`status = "okay"`**，**4bit**，**`max-frequency = <200000000>`**，**`non-removable`** 等。
- 子节点 **`brcmf: wifi@1`**：`compatible = "brcm,bcm4329-fmac"`。

含义：

- **硬件上** WiFi 挂在 **MMC 控制器 A**，走 **SDIO** 协议（function 1）。
- **`brcm,bcm4329-fmac`** 是 **Broadcom 全 MAC / brcmfmac** 风格的 **compatible 占位**；许多 Amlogic 产品实际打包的是 **博通 DHD + 自研绑定**，内核里出现的 SDIO 设备驱动名常为 **`aml_w1_sdio`**（源码多在 **`w1-aml`** 等 vendor 树，**不在** 本 `common_drivers` 仓库）。
- **若仅启用主线 `brcmfmac` 而无固件/别名匹配**，可能出现 **DTS 写 brcm 但运行时模块名不同** 的情况，需用 **`/sys/bus/sdio/devices/*/uevent`** 与 **`dmesg`** 核对。

### 1.2 `aml_wifi`（电源 / OOB / 静态内存策略）

- SoC 公共树（`meson-s4.dtsi`）：**`compatible = "amlogic, aml-wifi"`**，默认 **`wifi_static_buf = <0>`**，可配 **`pwm_config`** 等。
- **`coreelec_s4_common.dtsi`**：**`&aml_wifi { wifi_static_buf = <1>; }`**。
- **`ap201`**：**`&aml_wifi`** 打开 **`power_on-gpios`**、**`interrupt-gpios`** 等。

**要点**：**`aml_wifi` 不是 MMC 控制器节点**，与 **`sd_emmc_a` 无父子关系**；驱动 **`wifi_dt.c`** 单独 **probe**，负责 **GPIO 上电、OOB、ioctl、DHD 预分配内存** 等。

---

## 2. MMC 主机与 `meson-gx-mmc`

- 控制器：**`compatible = "amlogic,meson-axg-mmc"`**，三组 **`reg`**（主机 MMIO + 两段辅助 tuning/时钟字），详见 **`s4_s905w2_datasheet.md` §5.7**。
- **`card_type = <3>`**（SDIO）在 SoC 公共 `sd_emmc_a` 定义中；**`cap-sdio-irq`** 支持 **in-band SDIO 中断**（若固件/卡支持）。
- 源码（本仓库）：**`drivers/mmc/host/meson-gx-mmc.c`**（若内核树路径不同，以实际 OOT 为准）。

**仅走 MMC、不跑 `aml_wifi` 的问题**（概念上）：

- 没有 **`power_on-gpios`** 等，模块可能 **未上电** 或 **时序不对**，导致 **探测不到 SDIO function**。
- 未执行 **`wifi_dt`** 里的 **`sdio_reinit()`** 等路径时，热插拔/休眠恢复可能 **与电源策略不一致**。

---

## 3. `wifi_dt.c`（`aml_wifi` 平台驱动）要点

- 路径（本仓库）：**`drivers/wireless/wifi/wifi_dt.c`**。
- 注册 **`/dev/wifi_power`**（class **`wifi_power`**），对用户态提供 **ioctl**。
- 上电路径里会 **`msleep(200)`** 后调用 **`sdio_reinit()`**（见 `usb_power_control()`），**不是**与 GPIO 翻转同一时刻“原子完成”。

### 3.1 与 `WIFI_POWER_UP` 相关的顺序（`CONFIG_PCI` 开启时）

`wifi_power_ioctl()` 中 **`WIFI_POWER_UP`** 分支大致为：

1. **`pci_remove()`**（清理已枚举的 PCIe WiFi，若存在）。
2. **`set_usb_wifi_power(0)`** → **`set_usb_wifi_power(1)`**（GPIO/电源逻辑）。
3. **`pci_reinit()`**（PCI 重扫；纯 SDIO 方案上可能仅为空操作或日志）。

**`USB_POWER_UP`**：**仅** `set_usb_wifi_power(0/1)`，**无** `pci_remove` / `pci_reinit`。

### 3.2 `sdio_reinit()` 出现位置

在 **`set_usb_wifi_power(1)`** 首次给 WiFi 上电时，**`usb_power_control()`** 内：**`msleep(200)`** 后 **`sdio_reinit()`**（导出符号，具体实现可在 **`mmc`/`wifi` 平台代码** 中）。

---

## 4. `wifi_static_buf` 与 `bcmdhd_init_wlan_mem`

- DTS：**`wifi_static_buf = <1>`**（CoreELEC 覆盖）时，`wifi_dt` 侧会按策略调用 **`bcmdhd_init_wlan_mem()`**（声明于 **`linux/amlogic/dhd_buf.h`**）。
- 实现（本仓库）：**`drivers/wireless/wifi/dhd_static_buf.c`**，为 **DHD（博通固件栈）** 预分配 **RX/TX/skb/wiphy** 等池，减轻运行期 **`kmalloc` 失败** 风险。

**与 “仅 MMC” 的关系**：静态缓冲解决的是 **DHD 内存布局**；**不替代** MMC 枚举与 **`aml_wifi` 上电**。

---

## 5. 实机栈 vs 主线 `brcmfmac`

| 项目 | 典型主线 | 常见 Amlogic 产品实机 |
|------|-----------|------------------------|
| DTS `compatible` | 常为 `brcm,*-fmac` | 同左或兼容串 |
| SDIO 绑定驱动名 | `brcmfmac` | 常为 vendor，如 **`aml_w1_sdio`** |
| 固件 | `brcm/brcmfmac*` | 常为 **`bcmdhd`** + 私有固件/nvram |

**结论**：**`brcm,bcm4329-fmac` 不等于** 一定跑 **`brcmfmac`**；要以 **`/sys`**、**`lsmod`**、**`dmesg`** 为准。

---

## 6. `aml_w1_sdio` 与 `aml_sdio` / `vlsicomm`（概要）

- **`aml_w1_sdio`**：`w1-aml` 里 **`w1_sdio/w1_sdio.c`** 注册的 **`sdio_driver`** 名（底层 SDIO 传输）。
- **`aml_sdio.ko`**：仅含 `w1_sdio.c`；可选单独加载。
- **`vlsicomm.ko`**：主 WiFi 栈（HAL/cfg80211）；**`module_init` → `aml_insmod` → `aml_sdio_init()`**，内部会调用 **`w1_aml_w1_sdio_init()`**。
- 源码树：**`../w1-aml/project_w1/vmac/`**（与 `common_drivers` 分开编译）。

**Tx3 / AP201 若确认使用 W1（w1-aml）**，详见下文 **§9**。

---

## 7. 建议的驱动加载 / 启动顺序（概念）

1. **`clk` / `pinctrl`** 就绪 → **`meson-gx-mmc`** **probe**（建议 **built-in**）→ **`sd_emmc_a`** 上出现 **MMC host**。
2. **`aml_wifi`** **probe**（`wifi_dt` / **`amlogic_wireless.ko`**）→ **GPIO/PWM**、**`/dev/wifi_power`**、**`bcmdhd_init_wlan_mem`**（`wifi_static_buf=1` 时）。
3. **上电 + `sdio_reinit`** → SDIO 设备枚举 → **vendor 驱动 probe**（W1 见 §9）。
4. 用户态 **固件 + wpa_supplicant/hostapd**（不是 Amlogic 私有上电 App）。

---

## 8. `amlogic_wireless` 模块依赖（`modinfo`）

`amlogic-wireless.mod.c` 中 **`depends`**：

```text
amlogic-pwm, amlogic-pm, amlogic-gkitool
```

| 模块 | 作用 |
|------|------|
| **amlogic-gkitool** | 导出 **`__module_init_hook`**；**必须最先** `modprobe`（见 `gki_module.h` / `module_merge.h`） |
| **amlogic-pm** | 休眠恢复、`get_resume_method`、`pm_wakeup_event` 等 |
| **amlogic-pwm** | `aml_wifi` 的 **`pwm_config`**（32k 时钟，`pwm_ef`） |

**SDIO 不会出现在 `depends` 里**：`sdio_reinit()` 由 **built-in** 的 **`meson-gx-mmc`** 导出（`CONFIG_AMLOGIC_MMC_MESON_GX=y`）。

**`modprobe` 用法**：参数为**模块名**，不要带 `.ko`，例如 `modprobe amlogic_wireless`（不是 `amlogic-wireless.ko`）。`.ko` 须在 **`modules.dep` 索引路径**下（通常为 `.../kernel/common_drivers/.../`），仅放在 `/lib/modules/5.15.170/` 根目录时 `modprobe` 找不到。

---

## 9. w1-aml 专节（推荐 Tx3 W1 方案）

### 9.1 与 `common_drivers` 的分工

```text
amlogic_wireless.ko  →  aml_wifi 平台：GPIO、/dev/wifi_power、bcmdhd 静态池
         ↓ 导出
set_usb_wifi_power() / sdio_reinit()

vlsicomm.ko          →  insmod 内：上电 + sdio_reinit + w1_aml_w1_sdio_init + 固件 + wlan0
```

- **`amlogic_wireless` 不是** SDIO 功能驱动，**不能**单独 insmod 就得到 `wlan0`。
- **`vlsicomm`** 在 **`aml_sdio_init()`**（`SDIO_BUILD_IN`）里会调用 **`set_usb_wifi_power(0/1)`** 和 **`w1_aml_w1_sdio_init()`**，**一般不需要** 再写 App 对 `/dev/wifi_power` 做 `ioctl(WIFI_POWER_UP)`（Android HAL 路径；OpenWrt 可省略）。

### 9.2 对 linux-amlogic 5.15.170 编译（外置模块）

**前提**：已用 `wrt_build.sh`（或等价流程）编过内核，且存在：

```text
linux-amlogic/linux-amlogic/          # 源码树
linux-amlogic/output/kernel/5.15.170/ # O= 输出（含 .config、Module.symvers）
```

Amlogic 为 **源码 + `O=` 分离构建**，外置 ko **不能** 只 `-C output/kernel/5.15.170`，须同时指定源码目录与 `O=`。

**推荐命令**（与 `wrt_build.sh` 同一工程路径）：

```bash
cd /work/amlogic/code/linux-amlogic/w1-aml/project_w1/vmac

# 避免 print_version.c 与 wifi_hal_cmd.c 中 print_driver_version 重复定义
rm -f print_version.c

make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- \
  -C /work/amlogic/code/linux-amlogic/linux-amlogic \
  O=/work/amlogic/code/linux-amlogic/output/kernel/5.15.170 \
  M=/work/amlogic/code/linux-amlogic/w1-aml/project_w1/vmac \
  modules
```

**产物**（当前目录下）：

- `vlsicomm.ko` — 必装
- `aml_sdio.ko` — 可选（`vlsicomm` 内会 `w1_aml_w1_sdio_init()`）

**工具链**：须与编内核时一致。若 `wrt_build.sh` 使用 OpenWrt 的 `aarch64-openwrt-linux-musl-gcc`，外置模块也应使用同一 `CROSS_COMPILE`，否则 modpost 会提示 *compiler differs*，严重时可能 insmod 失败。

示例（OpenWrt SDK 在 PATH 时）：

```bash
export CROSS_COMPILE=aarch64-openwrt-linux-musl-
# 同上 make ... -C ... O= ... M= ... modules
```

**安装到 rootfs**（与 `modules_install` 布局一致）：

```bash
KVER=5.15.170
INSTALL=/path/to/rootfs/lib/modules/${KVER}/extra
mkdir -p "${INSTALL}"
cp vlsicomm.ko aml_sdio.ko "${INSTALL}/"
# 在 rootfs 或 NFS 根上：depmod -a ${KVER}
```

**勿用** vendor Makefile 默认的 `KERNEL_SRC=output/...` 且不带 `O=` 的写法（那是 Android 旧路径）；本仓库以 **`linux-amlogic` + `O=output/kernel/5.15.170`** 为准。

### 9.2.1 `make firmware` 到底编什么？

W1 固件分 **两层**（详见 `w1-aml/project_w1/firmware/README.md`）：

| 层级 | 产物 | 本仓库能否 `make` 编译 |
|------|------|------------------------|
| **芯片主固件** | `project_w1/common/fucode_em4.h`（`fwICCM[]` / `fwDCCM[]`） | **不能**。原厂用内部工具由 `.bin` 生成头文件，未开源；树里**已带现成头文件**，编 `vlsicomm` 即编入驱动。 |
| **RF 校准表** | `firmware/aml_wifi_rf*.txt` | **无需编译**，文本配置；`make install` 拷到 rootfs。 |

在 **`w1-aml/project_w1`** 下：

```bash
cd /work/amlogic/code/linux-amlogic/w1-aml/project_w1

# 若 RF txt 缺失，从 git 恢复（commit f652670）
git checkout f652670 -- project_w1/firmware/aml_wifi_rf*.txt

make -C firmware              # 检查 fucode_em4.h + RF 文件
make -C firmware install INSTALL_DIR=/path/to/rootfs/lib/firmware/aml
```

| 目标 | 说明 |
|------|------|
| **`make firmware`** | 检查 `fucode_em4.h` 存在；**不会**重编芯片固件。 |
| **`make -C firmware install`** | 将 `aml_wifi_rf*.txt` 安装到 **`/lib/firmware/aml/`**（`request_firmware` 用）。 |
| **`make driver`** | 编 `vlsicomm.ko`（须在 `vmac/` 用 §9.2 的 `O=` 内核命令）。 |

**若要更新芯片固件本身**：只能替换 `common/fucode_em4.h` 或向 Amlogic/VLSI 索取 ICCM/DCCM 二进制及转换工具，**本仓库无对应编译脚本**。

| `.ko` | 说明 |
|-------|------|
| **vlsicomm.ko** | **必装**；主协议栈 |
| **aml_sdio.ko** | 仅 `w1_sdio.c`；**通常不必单独装**（`vlsicomm` 会 `w1_aml_w1_sdio_init()`） |

Makefile 默认：**`SDIO_BUILD_IN`**、**`CONFIG_AML_USE_STATIC_BUF`**。不要设 **`CONFIG_NOT_AMLOGIC_PLATFORM=y`**。

固件默认路径（`wifi_hal_cmd.c`）：**`/lib/firmware/aml/`**。

### 9.3 推荐 `modprobe` 顺序（OpenWrt / NFS）

```bash
modprobe amlogic_gkitool
modprobe amlogic_pm
modprobe amlogic_pwm
modprobe amlogic_wireless
modprobe vlsicomm
```

OpenWrt 可写入 `/etc/modules.d/`（注意顺序，**无 `.ko` 后缀**）。

**用户态仍需**：

- 将 W1 固件部署到 **`/lib/firmware/aml/`**；
- **`wpa_supplicant` / `hostapd` / netifd** 管理 `wlan0`（标准 WiFi，非 Amlogic ioctl App）。

### 9.4 DTS 与 SDIO 匹配

- DTS **`brcm,bcm4329-fmac`** 仅为占位；W1 由 **`aml_w1_sdio`** 按 **Amlogic SDIO ID** 绑定，**不**走 `brcmfmac`。
- 实机核对：`dmesg`、`/sys/bus/sdio/devices/`、`lsmod`。

### 9.5 失败排查

```bash
grep __module_init_hook /proc/kallsyms    # 需先有 gkitool 或 built-in
dmesg | grep -iE 'aml|sdio|vlsicomm|w1|wifi_power|probe'
ls /sys/bus/sdio/devices/
ls /lib/firmware/aml/
```

常见原因：未先 **`amlogic_wireless`**（缺 `set_usb_wifi_power`）、未先 **`amlogic_gkitool`**、无固件、MMC 非 built-in 且未加载主机驱动。

---

## 10. 本仓库相关源码路径

| 内容 | 路径 |
|------|------|
| 平台 WiFi / ioctl | `drivers/wireless/wifi/wifi_dt.c` |
| DHD 静态内存 | `drivers/wireless/wifi/dhd_static_buf.c` |
| MMC 主机 | `drivers/mmc/host/meson-gx-mmc.c` |
| DTS | `arch/arm64/boot/dts/amlogic/s4_s905w2_2g.dts`、`s4_s905w2_ap201_1g.dts`、`meson-s4.dtsi`、`coreelec_s4_common.dtsi` |
| w1-aml（外部树） | `../w1-aml/project_w1/vmac/`（`vlsicomm.ko`、`w1_sdio/`） |
| GKI 模块钩子 | `drivers/gki_tool/gki_module.c` |

更完整的 **SoC MMIO / 中断 / 以太网 / DRM** 速查见同目录 **`s4_s905w2_datasheet.md`**。
以太网 OpenWrt 修复说明见 **`ethernet_openwrt_fix.md`**。
