# Tx3 Mini Plus / S905W2 网口修复总结

本文档记录 OpenWrt 无头路由 + NFS 根文件系统场景下，以太网从无法启动到正常工作的**问题原因**、**修复方法**，以及修改与原厂 **`CONFIG_AMLOGIC_ETH_PRIVE` 私有网口功能** 的兼容关系。

适用板卡：Tx3 Mini Plus（S4 / S905W2），DTB：`s4_s905w2_2g.dtb`
内核：linux-amlogic **5.15.170** + `common_drivers`
参考实现：linux-meson64-6.12 的 MDIO / 内置 PHY 配置方式（在 5.15 上落地，非替换整棵 6.12 内核）

---

## 1. 问题回顾

故障表现为层层叠加：前面任何一环未打通，后面都会出现 `no phy found`、`IP-Config: Failed to open eth0` 等。最终网口起来，是因为在**关闭 `AMLOGIC_ETH_PRIVE` 的 OpenWrt 路径**上，按 meson64 思路补全了 G12A 内置 PHY，并修通了 MAC / MDIO / DTS / 启动顺序。

### 1.1 MAC（DWMAC/STMMAC）未编入内核

| 项目 | 说明 |
|------|------|
| **现象** | `meson8b-dwmac` 不 probe，dmesg 无 ethmac 相关打印 |
| **根因** | `common_drivers/drivers/net/ethernet/Makefile` 原先**仅**在 `CONFIG_AMLOGIC_ETH_PRIVE` 下编译 `stmmac/`。OpenWrt 裁剪关闭 `ETH_PRIVE` 后，整个 STMMAC/DWMAC 被排除 |
| **与私有功能关系** | 原厂 TV/盒子镜像默认开启 `ETH_PRIVE`，网口一直走该 Kconfig 门控；路由器配置关闭后未补第二条编译路径 |

### 1.2 `mboxes` 导致 ethmac 永久 defer（NFS 启动致命）

| 项目 | 说明 |
|------|------|
| **现象** | ethmac 依赖 `mbox_fifo`，mbox 为 **module** 时，NFS 根挂载前不会加载 |
| **根因** | `meson-s4.dtsi` 中 `ethmac` 含 `mboxes = <&mbox_fifo ...>`，而 `CONFIG_AMLOGIC_MHU_MBOX=m` |
| **约束** | 需**保留** DTS 中的 `mboxes`，不能删除节点 |

### 1.3 S4 平台基础驱动未 built-in

缺少以下配置时，`eth@fdc00000`、MDIO mux 无法完成 probe：

- `CONFIG_AMLOGIC_COMMON_CLK_S4`
- `CONFIG_AMLOGIC_PINCTRL_MESON_S4`
- `CONFIG_AMLOGIC_POWER`

### 1.4 CoreElec DTS 污染外置 MDIO

| 项目 | 说明 |
|------|------|
| **现象** | `invalid PHY address`、外置 MDIO 总线扫描异常 |
| **根因** | `coreelec_common.dtsi` 在 `&ext_mdio` 下增加 `external_phy`，但**无 `reg` 属性** |
| **板级修复** | `s4_s905w2_2g.dts` 中 `/delete-node/` 删除 `external_phy` / `ethernet-phy@0` |

### 1.5 内置 MDIO/PHY 配置错误（关 ETH_PRIVE 后最关键）

MAC 能 probe 后仍可能出现：

```text
validation of rmii ... failed: -22
no phy found
stmmac_open: Cannot attach to PHY (error: -19)
```

主要原因：

**① G12A 内置 PHY（ID `0x01803301`）驱动路径不完整**

- **meson64-6.12**：`MESON_GXL_PHY` + `SMSC_PHY`，G12A 使用 `smsc_phy_probe`、`smsc_phy_config_init`、`lan87xx_read_status` 等。
- **5.15 vendor（关 ETH_PRIVE）**：G12A 曾误用 GXL 的 `meson_gxl_config_init` / `meson_gxl_read_status`，未按 LAN87xx/SMSC 初始化。
- **后果**：PHY `supported`/`advertising` 与 MAC RMII 能力交集为空 → phylink 返回 `-EINVAL (-22)`，再退化为 `no phy found (-19)`。

**② `CONFIG_SMSC_PHY` 未启用，且 5.15 符号未导出**

- 5.15 的 `drivers/net/phy/smsc.c` 中相关函数原为 **`static`**。
- `include/linux/smscphy.h` 仅有宏，**无**函数声明，无法在 `meson-gxl.c` 中引用（编译报错）。

**③ vendor MDIO 对 S4 写错控制寄存器**

- 非 `ETH_PRIVE` 路径中，`enet_type == 5` 时向 `PHY_CNTL1` 额外或 `0x200000`。
- meson64 **无此操作**，会破坏 RMII/PHY 使能。

**④ 内置 ePHY 上电时机（vendor S4 特有）**

- meson64：切换到 `int_mdio` 子总线时，`g12a_mdio_switch_fn` 才调用 `g12a_enable_internal_mdio()`。
- vendor S4 DTS 含 `enet_type = <5>`；若在 `mdio_mux_init()` **之后**才上电，子总线扫描 PHY 时 ePHY 可能未就绪。
- 因此在**非 ETH_PRIVE** 分支保留 probe 前对 `enet_type==5` 的提前上电（meson64 DTS 无此属性，属 S4 vendor 适配）。

---

## 2. 修复方法总览

```
Kconfig: STMMAC_ETH + DWMAC_MESON built-in
    → MAILBOX + MHU_MBOX built-in（保留 mboxes）
    → S4 clk / pinctrl / power built-in
    → Makefile: ETH_PRIVE 或 STMMAC_ETH 均编译 stmmac
    → DTS: 删除 CoreElec 非法 external_phy
    → MDIO: 去掉 0x200000，S4 提前 enable internal
    → PHY: G12A 走 SMSC/LAN87xx + 5.15 导出 smsc.c
    → phylink RMII 校验通过 → eth0 up → NFS
```

### 2.1 配置层

文件：`common_drivers/arch/arm64/configs/tx3_mini_plus_wrt.fragment`
脚本：`wrt_build.sh`（合并 fragment 并强制 built-in）

| 配置项 | 作用 |
|--------|------|
| `CONFIG_STMMAC_ETH=y` / `CONFIG_DWMAC_MESON=y` | 关闭 ETH_PRIVE 时仍能编译 MAC |
| `CONFIG_AMLOGIC_MDIO_G12A=y` / `CONFIG_AMLOGIC_INPHY=y` | vendor MDIO mux + 内置 PHY 驱动 |
| `CONFIG_SMSC_PHY=y` | G12A 复用 SMSC/LAN87xx 通用逻辑 |
| `# CONFIG_AMLOGIC_ETH_PRIVE is not set` | OpenWrt 走上游风格 PHY 路径 |
| `CONFIG_MAILBOX=y` / `CONFIG_AMLOGIC_MHU_MBOX=y` | 保留 mboxes，NFS 前可 probe ethmac |
| S4 时钟 / pinctrl / 电源 built-in | 满足平台依赖 |

`wrt_build.sh` 对上述符号强制 `y`，并对 `AMLOGIC_ETH_PRIVE` 执行 `-d`（禁用），避免被 defconfig 重新打开。

### 2.2 驱动与 DTS 代码

| 文件 | 修改要点 |
|------|----------|
| `drivers/net/ethernet/Makefile` | 增加 `obj-$(CONFIG_STMMAC_ETH) += stmicro/` |
| `drivers/net/ethernet/stmicro/Makefile` | 同上 |
| `stmmac_main.c` | 无 ETH_PRIVE 时对 `wol_switch_from_user` 等使用 `__weak` |
| `mdio-mux-meson-g12a.c` | 删除 `PHY_CNTL1` 的 `0x200000`；非 PRIVE 保留 `enet_type=5` 提前上电 |
| `meson-gxl.c` | G12A：非 PRIVE → SMSC 回调；PRIVE → 原 `custom_internal_config` 等 |
| `phy/Kconfig` | `AMLOGIC_INPHY` 增加 `select SMSC_PHY` |
| `linux-amlogic/include/linux/smscphy.h` | 补充 5.15 可用的函数声明 |
| `linux-amlogic/drivers/net/phy/smsc.c` | 导出 `smsc_phy_*`、`lan87xx_read_status` 供 meson-gxl 链接 |
| `meson-s4.dtsi` | `ethernet_phy@8` → `ethernet-phy@8` |
| `s4_s905w2_2g.dts` | 删除非法 `external_phy`；`aliases { ethernet0 = &ethmac; }` |

### 2.3 与 meson64-6.12 的对应关系

| meson64-6.12 | 当前 5.15 OpenWrt 路径 |
|--------------|------------------------|
| `MDIO_BUS_MUX_MESON_G12A` | `AMLOGIC_MDIO_G12A`（同源逻辑，vendor 含更多板级扩展） |
| `MESON_GXL_PHY` + `select SMSC_PHY` | `AMLOGIC_INPHY` + `CONFIG_SMSC_PHY=y` |
| G12A → `smsc_phy_*` / `lan87xx_read_status` | 相同（经 5.15 `smsc.c` export） |
| MDIO 上电在 mux 切换时 | **额外**保留 S4 `enet_type=5` 提前上电（仅非 ETH_PRIVE） |
| DTS 较简洁 | 保留 vendor DTS（mboxes、enet_type 等），用 built-in 与板级 delete 修复 |

参考的是 meson64 的 **PHY 绑定与 SMSC 初始化方式**，不是将整个内核替换为 6.12。

---

## 3. 与原厂私有网口功能（`AMLOGIC_ETH_PRIVE`）的兼容

当前设计为 **双路径编译**：未删除私有代码，通过 `#if IS_ENABLED(CONFIG_AMLOGIC_ETH_PRIVE)` 分支区分。

```
CONFIG_AMLOGIC_ETH_PRIVE=y     → 原厂/私有网口全功能（TV/盒子默认）
CONFIG_AMLOGIC_ETH_PRIVE 未设置 → OpenWrt/NFS 路径（meson64 风格 G12A + 精简 MDIO）
```

### 3.1 `meson-gxl.c`（内置 PHY）

| 条件 | G12A (`0x01803301`) 行为 |
|------|-------------------------|
| **ETH_PRIVE 开** | `custom_internal_config`、`meson_gxl` 中断、`gxl_suspend`/`resume`、efuse 电压调校等 |
| **ETH_PRIVE 关** | `smsc_phy_probe`、`smsc_phy_config_init`、`lan87xx_read_status`、`smsc_phy_config_intr` 等 |

GXL (`0x01814400`) 在两路径下均保留各自原有逻辑。重新打开 `ETH_PRIVE` 后**不会**走 SMSC 导出函数。

### 3.2 `mdio-mux-meson-g12a.c`（MDIO mux）

| ETH_PRIVE **开** | ETH_PRIVE **关** |
|------------------|------------------|
| efuse `tx_amp_src`、`phy_mode` 1–6 电压/PLL 调校 | 标准 `g12a_enable_internal_mdio`（对齐 meson64） |
| `st_mode`、`led_setting`、`AUTOMDIX` 等 | 已移除错误的 `0x200000` 写入 |
| 休眠恢复 `g12a_resume_enable_internal_mdio` 等 | `enet_type=5` 时 probe 前提前上电（仅 S4 板级） |

大块 `#if IS_ENABLED(CONFIG_AMLOGIC_ETH_PRIVE)` 保留，私有板（T3/T3X/TXHD2 等）仍走原分支。

### 3.3 `stmmac` / `dwmac-meson8b.c`

- **私有路径**：phy debug、WoL、厂商 ioctl、mbox 扩展等仍在 `#if ETH_PRIVE` 内。
- **非私有路径**：`__weak` 占位，避免链接未定义符号；核心 probe / phylink 可用。

### 3.4 Makefile 门控

```makefile
obj-$(CONFIG_AMLOGIC_ETH_PRIVE) += stmicro/
obj-$(CONFIG_STMMAC_ETH)        += stmicro/
```

| 配置 | 行为 |
|------|------|
| 仅 `ETH_PRIVE` | 仅编私有增强版（原厂默认） |
| 仅 `STMMAC_ETH` | 编精简版（当前 OpenWrt） |
| 两者都开 | 会编译 stmmac（产品通常只选其一） |

### 3.5 `linux-amlogic/smsc.c` 导出

- 仅影响 `CONFIG_SMSC_PHY=y` 且调用导出符号的代码（如 `meson-gxl` 非 PRIVE 路径）。
- `smsc.c` 自带 `smsc_phy_driver[]` 表项行为不变，不破坏原有 SMSC 外置 PHY 芯片驱动。

### 3.6 板级 DTS

`s4_s905w2_2g.dts` 中对 `external_phy` 的删除、`aliases` 的添加，针对 **该板 + CoreElec 叠加**；其他开 `ETH_PRIVE` 的产品不必套用，除非存在同样 DTS 错误。

---

## 4. 构建切换说明

| 目标镜像 | 建议配置 |
|----------|----------|
| **Tx3 Mini Plus / NFS 路由**（当前） | `ETH_PRIVE=n`，`STMMAC_ETH=y`，`SMSC_PHY=y`，`AMLOGIC_INPHY` / `AMLOGIC_MDIO_G12A=y`，使用 `tx3_mini_plus_wrt.fragment` |
| **原厂 TV/盒子全功能网口** | `CONFIG_AMLOGIC_ETH_PRIVE=y`；勿在 `wrt_build.sh` 中 `-d AMLOGIC_ETH_PRIVE` |
| **验证私有路径未回归** | menuconfig 打开 `ETH_PRIVE` 全编一次，确认 `meson-gxl` / `mdio-mux` 走 `#if ETH_PRIVE` 分支且无链接错误 |

构建命令：

```bash
cd /work/amlogic/code/linux-amlogic && ./wrt_build.sh
```

产物目录：`images/tx3_mini_plus/5.15.170/`（`Image` + DTB）

---

## 5. 设备树与 probe 依赖链

```
ethmac (meson8b-dwmac)
  └─ 注册 mdio0
eth_phy (g12a-mdio-mux, mdio-parent-bus = mdio0)
  ├─ ext_mdio@0  （板级已删非法 external_phy）
  └─ int_mdio@1
       └─ internal_ephy@8  (reg=8, RMII, max-speed=100)
```

需 built-in 的驱动（NFS 启动前）：S4 时钟/pinctrl/电源、`AMLOGIC_MHU_MBOX`、`DWMAC_MESON`、`STMMAC`、`AMLOGIC_MDIO_G12A`、`AMLOGIC_INPHY`、`SMSC_PHY`。

---

## 6. 涉及文件清单

| 类别 | 路径 |
|------|------|
| Kconfig / 构建 | `arch/arm64/configs/tx3_mini_plus_wrt.fragment`，`wrt_build.sh` |
| 编译门控 | `drivers/net/ethernet/Makefile`，`drivers/net/ethernet/stmicro/Makefile` |
| MDIO | `drivers/net/mdio/mdio-mux-meson-g12a.c` |
| PHY | `drivers/net/phy/meson-gxl.c`，`drivers/net/phy/Kconfig` |
| MAC | `drivers/net/ethernet/stmicro/stmmac/stmmac_main.c`，`dwmac-meson8b.c` |
| 5.15 SMSC | `linux-amlogic/include/linux/smscphy.h`，`linux-amlogic/drivers/net/phy/smsc.c` |
| DTS | `arch/arm64/boot/dts/amlogic/s4_s905w2_2g.dts`，`meson-s4.dtsi` |

---

## 7. 结论

- **根因**：关闭 `ETH_PRIVE` 后，MAC/PHY/MDIO 未形成可独立工作的“上游风格”路径，叠加 DTS 错误、G12A 未按 SMSC 初始化、MDIO 寄存器误写及 NFS 前 module 未加载等问题。
- **修复**：在保留 `#if AMLOGIC_ETH_PRIVE` 私有代码的前提下，为 OpenWrt 增加 `STMMAC_ETH + SMSC_PHY + 修正 MDIO/PHY` 的并行路径，并保证 mbox/S4 平台驱动 built-in。
- **兼容性**：重新打开 `CONFIG_AMLOGIC_ETH_PRIVE` 即恢复原厂私有网口实现；当前 Tx3 路由镜像刻意走非 PRIVE 分支，与 meson64 内置 ePHY 行为对齐。

---

*文档版本：与网口修复提交同期维护。若 Kconfig/DTS 有变更，请同步更新本节。*
