# S4 / S905W2（`s4_s905w2_2g`）IP、MMIO 与内存映射速查

本文基于 **`arch/arm64/boot/dts/amlogic/s4_s905w2_2g.dts`** 的 **include 合并结果**（`s4_s905w2_ap201_1g.dts` + `coreelec_s4_common.dtsi` + `coreelec_common.dtsi` 等），结合 **`meson-s4.dtsi` / `mesons4_drm.dtsi` / `mesong12a-bifrost.dtsi`**，整理 **物理地址**、**DRAM/保留内存**、**外设与中断**、**板级差异**。**最终以 `*.dtb` 为准**（`dtc -I dtb -O dts` 反查）。

部分驱动不在 **`common_drivers`** 子树而在完整内核树；文中标注 **「主内核树」**。

---

## 0. 阅读指引与章节索引

**组织思路**：**合并后的 DTS/DTB 为真源** → 顺序为 **DRAM/保留内存 → MMIO 分区 → 外设与中断 → 板级节点 → OPP/热 → 多媒体/mbox → 分区表 → CoreELEC 差异 → 以太网/USB/DRM**。

| 章节 | 主题 |
|------|------|
| §1–2 | DTS 合并链、`2g`、`memory` |
| §3 | `reserved-memory` / CMA |
| §4 | MMIO 总览（APB4、高位显示、GPU） |
| §5 | 外设主表、MMC 三段 `reg`、GIC SPI、PCIe/USB2/HDMI/安全 |
| §6–7 | 板级逻辑 IP、初始化顺序 |
| §8 | 源码与 DTS 路径 |
| §9 | `ap201` 根下逻辑节点 |
| §10–11 | CPU OPP、GPU OPP、`soc_thermal` |
| §12–13 | `audiobus`、`logo`/ION |
| §14–16 | `2g` 覆盖、`sdio_wifi.md`、`dtb` 校验 |
| §17–20 | VDIN/GE2D/IR、`mbox`、`partition_mbox_ab`、**`coreelec_s4_common`** |
| §21–23 | **以太网、USB、DRM** |

**常用地址锚点**：`GIC` `0xfff01000` · **`APB4`** `0xfe000000`/`0x480000` · **`GMAC`** `0xfdc00000` · **MMC-A/B/C** `0xfe088000`/`0xfe08a000`/`0xfe08c000` · **`drm_vpu`** `0xff900000` · **Mali APB** `0xffe40000` · **PCIe** `0xf5000000`（常关）。

---

## 1. 设备树合并链与 `2g` 变体

| 文件 | 作用 |
|------|------|
| `s4_s905w2_2g.dts` | **`linux,usable-memory` → 2G**；缩小 **`codec_mm_cma`**；禁用 **`gpio_keypad`/`gpioleds`**；**`&sd_emmc_c`** 设 **`tx_delay = <0xa>`**；禁用 **`&i2c1`、`&i2c4`**。 |
| `coreelec_s4_common.dtsi` | **`&aml_wifi`**：`wifi_static_buf = <1>`；**`secmon_reserved`** reusable；**`&vdin0/1` disabled`**；**`&sd_emmc_b`** 限速；**`&sd_emmc_c`** **`emmc_pwrseq`**；**`&usb3_phy_v2` otg=0**；**`auge_sound`** 重建等。 |
| `s4_s905w2_ap201_1g.dts` | 板级 1G 基线、`reserved-memory`、MMC/显示/网/USB/**`aml_wifi`** 等。 |
| `meson-s4.dtsi` | SoC 骨架。 |
| `mesons4_drm.dtsi` | DRM / **`drm_vpu`**。 |
| `mesong12a-bifrost.dtsi` | GPU Mali。 |

---

## 2. 系统 DRAM（`memory`）

| 条目 | `s4_s905w2_2g.dts` |
|------|---------------------|
| **`linux,usable-memory`** | `<0x0 0x0 0x0 0x80000000>` **2 GiB** |

---

## 3. 保留内存（`reserved-memory`）

| 节点 | 说明 | `2g`/CE |
|------|------|---------|
| `ramoops@0x05b00000` | 1 MiB | — |
| `dmc_reserved` | `reg = <0x0 0x0 0x0 0x80000>` 多为占位语义 | 勿把 `0x0` 当物理基 |
| `debug_reserved` | iotrace `0x04f00000` 1MiB | — |
| `secmon_reserved` | CE：**reusable + alloc-ranges**，**52MiB** | 删 `no-map`/`reg` |
| `logo_reserved` | `0x3f800000` 8MiB | — |
| `dmaheap_fb_reserved` / `dmaheap_cma_reserved` | 56MiB / 88MiB 量级 | — |
| **`codec_mm_cma`** | ap201 大池 → **`2g`：`0x0d000000`（13MiB）** | 编解码压力敏感 |

---

## 4. MMIO 地址空间总览

| 区域 | 说明 |
|------|------|
| `0xfe000000`–`0xfe4fffff` | **APB4**（`0x480000`）：时钟、复位、GPIO、I2C、SPI、PWM、UART_B、MDIO mux |
| `0xfe500000`–`0xfffeffff` | 多媒体、USB、PCIe、MMC、GMAC、编解码等 |
| `0xff000000`–`0xffffffff` | VPU/显示高位、**GPU** |

### 4.1 APB4 绝对地址（`0xfe000000 + offset`）

| offset | 物理 | 节点摘要 |
|--------|------|----------|
| `0x0` | `fe000000` | `clkc` |
| `0x2000` | `fe002000` | `reset` |
| `0x28000` | `fe028000` | `eth_phy` MDIO mux |
| `0x4000` | `fe004000` | pinctrl/gpio |
| `0x50000`–`0x6e000` | — | SPI / PWM / I2C |
| `0x7a000` | `fe07a000` | `uart_B` |

### 4.2 `0xfe002000` 与 USB PHY

**`usb2_phy_v2`** 含 **`0xfe002000`** 段，与 **reset/其它块** 分段描述可能重叠，以 **dtb** 为准。

### 4.3 `0xff000000` 以上摘要

| 地址 | 用途 |
|------|------|
| `0xff000000` | `amhdmitx` vpu、`codec_io` vcbus |
| `0xff040000` | **ge2d** |
| `0xff638000` / `0xff63c000` | `drm_vpu` dmc/hhi、GPU 时钟块 |
| `0xff800000` | GPU PMU |
| `0xff900000` | **`drm_vpu` base** |
| `0xffd01000` | GPU reset |
| `0xffe40000` | Mali APB |

---

## 5. 主要外设与详细表

### 5.1 中断与系统

| 标签 | 地址摘要 | compatible |
|------|----------|--------------|
| `gic` | `0xfff01000` + `0xfff02000` | `arm,cortex-a15-gic` |
| `mbox_fifo` | `0xfe006000` 起多段 | `amlogic, s4-mbox-fifo` |

### 5.2 USB / Codec / `audiobus`

| 标签 | 地址 |
|------|------|
| `usb2_phy_v2` | `0xfe03a000` 等多段 |
| `usb3_phy_v2` | `0xfe03a080` 等 |
| `crg` | `0xfde00000` |
| `dwc2_a` | **`0xfdd00000`** |
| `amlogic_codec` | `0xfe01a000` |
| `audiobus` | **`0xfe330000`** |

### 5.3 PCIe / MMC / 网口 / UART

| 标签 | 地址（摘要） |
|------|----------------|
| `pcie` | `0xf5000000` 等多段 |
| `sd_emmc_a` | `0xfe088000` + `0xfe00016c` + `0xfe00400c` |
| `sd_emmc_b` | `0xfe08a000` + `0xfe00016c` + `0xfe004024` |
| `sd_emmc_c` | `0xfe08c000` + `0xfe000168` + `0xfe004000` |
| `ethmac` | **`0xfdc00000`** + **`0xfe024000`** |
| `uart_A`…`E` | `0xfe078000`…`0xfe080000` |

### 5.4 视频 / 显示（节选）

| 标签 | 地址摘要 |
|------|----------|
| `drm_vpu` | `0xff900000` + `0xff63c000` + `0xff638000` |
| `amhdmitx` | 多段，含 `0xfe300000`、`0xfe308000`、`0xff000000` |
| `ir` | `0xfe084040` 等 |
| `saradc` | `0xfe026000` |

### 5.5 GPU（`bifrost`）

`0xffe40000`、`0xffd01000`、`0xff800000`、`0xff63c000` 等，**Mali** 驱动多在 vendor 树。

### 5.6 MMC 三段 `reg`

| 口 | 第二段 | 第三段 |
|----|--------|--------|
| **a** | `fe00016c` | `fe00400c` |
| **b** | `fe00016c` | `fe004024` |
| **c** | `fe000168` | `fe004000` |

**`card_type`**：a=SDIO **3**，b=SD 卡 **5**，c=eMMC **1**。

### 5.7 GIC SPI（节选）

| SPI | 设备 |
|-----|------|
| 22 / 23 | `ir` / `irblaster` |
| 30 | `p_tsensor` |
| 74 / 75 | `ethmac` / **内置 PHY** |
| 77 | `aucpu`（见 §17） |
| 129 / 130 / 131 | `usb3_phy` / **`crg`** / **`dwc2_a`** |
| 141 / 143 | PCIe |
| 160–164 | I2C |
| 168–172 | UART A–E |
| 176–178 | MMC a/b/c |
| 197 | `amhdmitx`/vsync 等 |
| 210 / 212 | `vdin0` / `vdin1` |
| 217 | `ge2d` |
| 220 | `vpu_security` |
| 248 | `mbox_fifo` |

### 5.8 PCIe `reg-names`

`elbi` `0xf5000000` · `cfg` `0xfe02c000` · `config` `0xf5400000` · `phy` `0xfe02a000` · `reset` `0xfe002044`

### 5.9 USB2 PHY 四段

`0xfe03a000` · `0xfe002000` · `0xfe03c000` · `0xfe03e000`

### 5.10 `amhdmitx` `reg-names`

`vpu` `0xff000000` · `hdmitx_top` `0xfe300000` · `hdmitx_dwc` `0xfe308000` · `esm` `0xfe032000` · `anactrl`/`pwrctrl`/`resetctrl`/`sysctrl`/`clkctrl` 等（见 DTS）。

### 5.11 安全相关

| 标签 | 地址 |
|------|------|
| `efuse` | `0xfe440040` |
| `aml_mkl` | `0xfe440200` |
| `aml_kt` | `0xfe440500` |

---

## 6. 板级虚拟 IP（无独立 MMIO）

| 节点 | 说明 |
|------|------|
| `aml_wifi` | **`drivers/wireless/wifi/wifi_dt.c`** |
| `aml_bt` | 蓝牙 GPIO |
| `secmon` / `codec_mm` | 内存区域 |
| `bl30_manager` | mailbox |

---

## 7. 初始化顺序（简）

1. GIC、**`clkc`** → APB 外设。
2. **MMC** host → eMMC/SD/SDIO。
3. **`aml_wifi`** 与 MMC **无 DT 父子依赖**，probe 可交错。
4. SDIO WiFi **vendor 驱动**（如 **`aml_w1_sdio`**）绑定 function。
5. 显示：**`vpu`/`drm`** 依赖时钟与保留内存。

---

## 8. 本仓库参考路径

| 类别 | 路径 |
|------|------|
| MMC | `drivers/mmc/host/meson-gx-mmc.c` |
| WiFi 平台 | `drivers/wireless/wifi/wifi_dt.c` |
| DHD 静态缓冲 | `drivers/wireless/wifi/dhd_static_buf.c` |
| DTS | `s4_s905w2_2g.dts`、`s4_s905w2_ap201_1g.dts`、`meson-s4.dtsi`、`mesons4_drm.dtsi`、`coreelec_s4_common.dtsi`、`partition_mbox_ab.dtsi` |

---

## 9. `ap201` 根下逻辑 IP（节选）

`dvb-demux`、`ionvideo`、`ppmgr`、`multi-di`、`unifykey`、`auge_sound`、`gpio_keypad`（**2g 可禁用**）等；多数无独立 `reg` 或 **disabled**。

---

## 10. CPU OPP（`s805x2_opp_table0`–`3`）

- **A55**，**`vddcpu0`** PWM 供电。
- **`ap201`** 每核 **`operating-points-v2`** 挂 **四张表**（bin/策略）。
- **table0 示例**：100MHz→1.8GHz，电压 **769000–1009000 µV**（见 `meson-s4.dtsi`）。

---

## 11. GPU OPP 与热区

- **`gpu_opp_table`**：285M–846M 等（`opp-microvolt` 字段与 **`bifrost` `dvfs*_cfg`** 一致，**按 vendor 语义** 解释）。
- **`p_tsensor@fe020000`**，**`soc_thermal`**：trip 约 **85/95/105°C**，**CPU/GPU cooling**。

---

## 12. `audiobus@fe330000`

音频控制器 + 板级 TDM/SPDIF 等；**CoreELEC** 删 **`tdmc`、`tdm@2`**，增 **`aml_i2s2hdmi`**。

---

## 13. Logo / FB

**`logo_reserved`** `0x3f800000` 8MiB；**`drm_subsystem`**：`memory-region = <&logo_reserved>`（见 §23）。

---

## 14. `2g` 相对 `ap201` 摘要

2G DRAM、**小 `codec_mm_cma`**、禁 GPIO 键盘/LED、**`sd_emmc_c` tx_delay**、禁 **i2c1/i2c4**。

---

## 15. 与 `sdio_wifi.md` 的交叉引用

**`sd_emmc_a`、`aml_wifi`、ioctl、模块名** 见 **`sdio_wifi.md`**。

---

## 16. `dtb` 校验

```bash
dtc -I dtb -O dts -o - path/to/s4_s905w2_2g.dtb | less
```

---

## 17. VDIN / GE2D / IR / 辅助节点

- **`irblaster`**：`0xfe08410c`，SPI **23**。
- **`vdin0/1`**：SPI **210/212**；CE 下 **disabled**；常无独立 `reg`，**`reserve-iomap`**。
- **`ge2d`**：`0xff040000`，SPI **217**，**`PDID_S4_GE2D`**。
- **`meson-amvideom`**：SPI 197；**`vpu_security`**：SPI 220；**`aucpu`**：`0xfe09e080`，SPI 77。

---

## 18. `mbox_fifo@fe006000`

| 段 | 基址 | 用途 |
|----|------|------|
| 1 | `fe006000` | 写 FIFO |
| 2 | `fe006800` | 读 FIFO |
| 3–6 | `fe0070c0`… | set/clr/sts/irq ctrl |

**SPI 248**。**`mbox_devfs`** 在 CE 常 **disabled**。

---

## 19. `partition_mbox_ab.dtsi`

**25** 个闪存分区（A/B、`super`、`userdata` 等）；**非 MMIO**，供 bootloader/AVB。**`logo` 分区** 常 8MiB，与 **`logo_reserved`** 对齐策略需产品确认。

---

## 20. `coreelec_s4_common.dtsi` 覆盖速查

- **`secmon_reserved`**、**`&aml_wifi`**、**`&vdin` disabled**、**`&sd_emmc_b`** 50MHz、**`&sd_emmc_c` `emmc_pwrseq`**、**`&usb3_phy_v2` otg=0**、**`auge_sound`** 重建、**`&i2c1`** 删 LED 芯片、**`gpu` compatible `arm,mali-bifrost`**、**`mbox_devfs` disabled** 等。

---

## 21. 以太网（`ethmac` + 内置 PHY）

| 项目 | 内容 |
|------|------|
| MAC | `0xfdc00000` + `0xfe024000` |
| MDIO | **`mdio0`** → **`eth_phy@fe028000`** mux → **`int_mdio@1`** → **`internal_ephy@8`** |
| PHY | `ethernet-phy-id0180.3301`，**100M**，SPI **75** |
| `ap201` | **`phy-handle = <&internal_ephy>`**，**`phy-mode = "rmii"`** |

---

## 22. USB（`crg` + PHY + `dwc2_a`）

| 节点 | 基址 | SPI |
|------|------|-----|
| `usb3_phy_v2` | `fe03a080` 等 | 129 |
| `crg` | **`fde00000`** | 130 |
| `dwc2_a` | **`fdd00000`** | 131 |

**`ap201`**：`&dwc2_a` **`controller-type = <3>`**；**`usb3_phy_v2` `otg`**：**ap201 常为 1**，**CoreELEC 覆盖为 0**。

---

## 23. DRM（`mesons4_drm.dtsi`）

- **`drm_vpu`**：`reg-names` = **`base`** `0xff900000`、**`hhi`** `0xff63c000`、**`dmc`** `0xff638000`；SPI **197**。
- **`drm_subsystem`**：**`memory-region = <&logo_reserved>`**，**`vfm_mode`** composer 等。
- **`drm_amhdmitx` / `drm_amcvbsout` / `drm_lcd`** 经 **endpoint** 与 **`drm_vpu`** 相连。

---

**版本说明**：随 **`common_drivers` 内 DTS** 维护；换内核 tag 或 **`w1-aml`** 时请重对 **`dtb`**。**USB OTG、OPP** 以 **合并后 dtb** 为准。
