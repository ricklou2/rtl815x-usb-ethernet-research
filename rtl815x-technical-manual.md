# RTL815x 全系列技术研究总手册

> 本手册由五份独立研究文档**原样合并**而成，内容未做删减；为统一导航，各篇内标题整体下移一级。

> **数据来源**：Realtek 官方数据手册（RTL8152B/8152BN/8153/8153B/8153C/8156B）、官方原理图、官方 Linux 驱动 r8152 v2.22.1（195 个 OCP 寄存器、338 个间接访问点）、RTL8201/8211/8125/8221 同源资料、原厂 DAL 源码与社区资料。

> **属性约定**：公开=数据手册可见；私有=Realtek 厂商寄存器；隐藏=调试/断点类；常量=非可寻址。

> 配套结构化数据：`RTL815x寄存器全量.csv`（195 寄存器清单）。

## 总目录

- **[第一篇　系列对比与内部原理分析](#第一篇系列对比与内部原理分析)**
    - [RTL815x 系列 USB 网卡芯片对比与内部原理分析](#rtl815x-系列-usb-网卡芯片对比与内部原理分析)
        - [1. 系列总览：同一条“USB ↔ 以太网”转换路线，按速率分代](#1-系列总览同一条usb-以太网转换路线按速率分代)
        - [2. 关键规格横向对比](#2-关键规格横向对比)
        - [3. 芯片内部架构（结合驱动逐层拆解）](#3-芯片内部架构结合驱动逐层拆解)
        - [4. 初始化流程（以 r8153 为例，r8153_init）](#4-初始化流程以-r8153-为例r8153init)
        - [5. 结论](#5-结论)
- **[第二篇　工作原理与传输协议深度解析](#第二篇工作原理与传输协议深度解析)**
    - [RTL815x 工作原理与传输协议深度解析](#rtl815x-工作原理与传输协议深度解析)
        - [一、芯片定位与总体架构](#一芯片定位与总体架构)
        - [二、USB 设备侧工作原理](#二usb-设备侧工作原理)
        - [三、以太网侧工作原理](#三以太网侧工作原理)
        - [四、数据通路与传输协议（核心）](#四数据通路与传输协议核心)
        - [五、硬件减负（Offload）](#五硬件减负offload)
        - [六、BMU、FIFO 与内部 DMA](#六bmufifo-与内部-dma)
        - [七、固件加载（重点）](#七固件加载重点)
        - [八、电源管理](#八电源管理)
        - [九、控制协议与可观测性（小结）](#九控制协议与可观测性小结)
        - [十、端到端全流程总结](#十端到端全流程总结)
- **[第三篇　免驱模型与厂商驱动对比：工作原理与初始过程](#第三篇免驱模型与厂商驱动对比工作原理与初始过程)**
    - [RTL815x 免驱模型与厂商驱动对比：工作原理与初始过程](#rtl815x-免驱模型与厂商驱动对比工作原理与初始过程)
        - [一、先厘清"免驱"的两层含义](#一先厘清免驱的两层含义)
        - [二、USB 以太网主机驱动模型全景](#二usb-以太网主机驱动模型全景)
        - [三、RTL815x 的双形态设计：一颗芯片，多套 USB Configuration](#三rtl815x-的双形态设计一颗芯片多套-usb-configuration)
        - [四、工作原理的本质区别](#四工作原理的本质区别)
        - [五、初始过程（上电到可收发）对比 —— 核心差异](#五初始过程上电到可收发对比-核心差异)
        - [六、模式如何被选择与切换](#六模式如何被选择与切换)
        - [七、各操作系统免驱情况对照](#七各操作系统免驱情况对照)
        - [八、嵌入式选型建议](#八嵌入式选型建议)
        - [九、一句话总结](#九一句话总结)
- **[第四篇　寄存器 / 控制接口详细参考（速查）](#第四篇寄存器-控制接口详细参考速查)**
    - [RTL815x 寄存器 / 控制接口详细参考](#rtl815x-寄存器-控制接口详细参考)
        - [一、主机控制接口（USB Vendor 控制传输）](#一主机控制接口usb-vendor-控制传输)
        - [二、OCP 寄存器详细表（按功能分组）](#二ocp-寄存器详细表按功能分组)
        - [三、内部 PHY 寄存器（交叉参考 RTL8201/8211/8125B）](#三内部-phy-寄存器交叉参考-rtl820182118125b)
        - [四、Linux 下操作示例](#四linux-下操作示例)
- **[第五篇　深度技术手册：寄存器 / 控制接口 / RTCT / 微码](#第五篇深度技术手册寄存器-控制接口-rtct-微码)**
    - [RTL815x 深度技术手册：寄存器 / 控制接口 / RTCT / 微码](#rtl815x-深度技术手册寄存器-控制接口-rtct-微码)
        - [一、主机控制接口（USB Vendor 控制传输）](#一主机控制接口usb-vendor-控制传输)
        - [二、寄存器访问机制（直接 OCP + 两个间接窗口）](#二寄存器访问机制直接-ocp-两个间接窗口)
        - [三、OCP 寄存器逐项详解（195 项，含位段与举例）](#三ocp-寄存器逐项详解195-项含位段与举例)
        - [四、间接窗口地址全表（338 个访问点）](#四间接窗口地址全表338-个访问点)
        - [五、RTCT 线缆诊断（Realtek Cable Test）——完整换算](#五rtct-线缆诊断realtek-cable-test完整换算)
        - [六、PHY 微码 / ramcode 完整数据](#六phy-微码-ramcode-完整数据)
        - [七、Linux 下操作示例](#七linux-下操作示例)
- **[附录　RTL815x 寄存器全量数据表（CSV 原样，195 项）](#附录rtl815x-寄存器全量数据表csv-原样195-项)**

---

# 第一篇　系列对比与内部原理分析

## RTL815x 系列 USB 网卡芯片对比与内部原理分析

> 依据：Realtek 官方数据手册（RTL8152B / 8152BN / 8153 / 8153B / 8156B）、官方原理图（RTL8152_53_SCH）、Realtek 官方 Linux 驱动 r8152 v2.22.1 源码。
> 文中“驱动版本”指驱动内部 `enum rtl_version`，“硬件版本码”指芯片 PLA_TCR0 寄存器上报值。

---

### 1. 系列总览：同一条“USB ↔ 以太网”转换路线，按速率分代

RTL815x 是 Realtek 的 **USB 转以太网单芯片**家族，全部采用同一套设计范式：

- 一端是 **USB 设备控制器**（SIE + USB PHY），接主机；
- 另一端是 **集成以太网 MAC + 以太网 PHY**（DSP + 混合信号），接网线；
- 中间用 **片内 FIFO / BMU（缓冲管理单元）** 解耦两个速率不同的总线；
- 内置一个 **8051 兼容 MCU** 跑固件，自治完成链路、电源、唤醒、协议代理；
- 内置 **LDO / 开关稳压器（SWR）**、**OTP**，最大限度减少 BOM。

各代差异本质上是三件事：**USB 接口代际、线路速率、封装/集成度**。

#### 1.1 驱动版本与市场型号对应表（由 r8152.c 的 `rtl_ops_init` 与版本码 switch 确认）

| 驱动版本 | 硬件版本码 | 对应芯片 | 驱动族（ops） | 速率档 | RX 缓冲 |
|---|---|---|---|---|---|
| RTL_VER_01 | 0x4C00 | RTL8152（初代） | r8152b | 10/100 | 16 KB |
| RTL_VER_02 | 0x4C10 | RTL8152 步进 | r8152b | 10/100 | 16 KB |
| RTL_VER_03 | 0x5C00 | RTL8153A（初代） | r8153 | 10/100/1000 | 16/32 KB |
| RTL_VER_04 | 0x5C10 | RTL8153A 步进 | r8153 | 千兆 | 16/32 KB |
| RTL_VER_05 | 0x5C20 | RTL8153A 步进 | r8153 | 千兆 | 16/32 KB |
| RTL_VER_06 | 0x5C30 | RTL8153A 步进 | r8153 | 千兆 | 16/32 KB |
| RTL_VER_07 | 0x4800 | RTL8152B | r8152b | 10/100 | 16 KB |
| RTL_VER_08 | 0x6000 | RTL8153B | r8153b | 千兆 | 32 KB |
| RTL_VER_09 | 0x6010 | RTL8153B 步进 | r8153b | 千兆 | 32 KB |
| RTL_TEST_01 | 0x7010 | RTL8156 测试片 | r8156 | 2.5G | 48 KB |
| RTL_VER_10 | 0x7020 | RTL8156A | r8156 | 2.5G | 48 KB |
| RTL_VER_11 | 0x7030 | RTL8156A 步进 | r8156 | 2.5G | 48 KB |
| RTL_VER_12 | 0x7400 | RTL8156B | r8156b | 2.5G | 48 KB |
| RTL_VER_13 | 0x7410 | RTL8156B 步进 | r8156b | 2.5G | 48 KB |
| RTL_VER_14 | 0x6400 | RTL8153C | r8153c | 千兆 | 32 KB |
| RTL_VER_15 | 0x7420 | RTL8156B 步进 | r8156b | 2.5G | 48 KB |
| RTL_VER_16 | 0x1030 | RTL8157 | r8157 | 5G | 32 KB |
| RTL_VER_17 | 0x2020 | RTL8159 | r8159 | 10G | 48 KB |

> 版本识别机制：驱动通过 EP0 发 vendor 控制请求读 **PLA_TCR0**，取 `(data >> 16) & VERSION_MASK`；VER_17 再读 **PLA_PKG_DET** 区分 QFN68（0x1e/0x1c）与 QFN100（0x18/0x1a）。即“**靠芯片自报硬件版本，而非仅靠 USB PID**”，所以同一 PID 可对应多颗芯片，反之亦然。

---

### 2. 关键规格横向对比

| 项目 | RTL8152B | RTL8152BN | RTL8153(A) | RTL8153B | RTL8156B(S) | RTL8157 | RTL8159 |
|---|---|---|---|---|---|---|---|
| 主机接口 | USB 2.0 | USB 2.0 | USB 3.0 | USB 3.0 | USB 3.0 | USB 3.x | USB 3.x |
| 线路速率 | 10/100 | 10/100 | 10/100/1000 | 同左 | +2.5G（802.3bz） | +5G | +10G |
| 封装 | QFN 24 | QFN 48 | QFN 48 | QFN 40 | QFN 56 | QFN（驱动） | QFN 68 / 100 |
| 内置稳压器 | LDO | LDO | SWR + LDO | SWR + LDO | 仅 8156BS 带 SWR | — | — |
| 非易失存储 | OTP | OTP | OTP（可替 EEPROM） | OTP | OTP | OTP | OTP |
| 巨型帧 Jumbo | — | — | 9 KB | 9 KB | 16 KB | 支持 | 支持 |
| USB 免驱模型 | CDC-ECM | CDC-ECM | CDC-ECM | CDC-ECM | CDC-ECM + **CDC-NCM** | NCM | NCM |
| 唤醒帧组数 | — | — | 16 组 | **32 组** | 支持 | 支持 | 支持 |
| 超高速 LPM | — | — | U1/U2 | U1/U2/U3 | U1/U2/U3 | U1/U2/U3 | U1/U2/U3 |
| 晶振/时钟 | 25/48 MHz | 25/48 MHz | 25/48 MHz | 25 MHz | 25 MHz | 25 MHz | 25 MHz |
| PXE 引导 | — | — | — | Legacy + UEFI | 支持 | 支持 | 支持 |
| 特色功能 | 百兆低成本 | 百兆多引脚 | 千兆普及 | 千兆精简低功耗 | 2.5G Lite、热管理 | 5G | 10G |

#### 选型要点
- **只要百兆、追求最小体积/最低成本**：RTL8152B（QFN24）；需要更多 GPIO/兼容老设计选 8152BN（QFN48）。
- **千兆主流**：新设计用 **RTL8153B（QFN40，比 8153 少 8 个引脚、唤醒帧翻倍、支持 U3/PXE）**；8153C 是进一步工艺/功耗优化的千兆续作。
- **2.5G**：**RTL8156B**，jumbo 提升到 16K、新增 NCM；带 SWR 的型号叫 **8156BS**（可省外部电源芯片）。
- **5G / 10G**：RTL8157 / RTL8159，10G 提供 QFN68 与 QFN100 两种封装。

---

### 3. 芯片内部架构（结合驱动逐层拆解）

#### 3.1 整体框图

```
        主机 (Host)                                              网线 (RJ45)
   ┌──────────────────────────────────────────────────────────────────────────┐
   │                                                                          │
   │  USB 域(MCU_TYPE_USB=0x0000)              以太网/PLA 域(=0x0100)          │
   │ ┌──────────────┐   ┌──────────────┐        ┌──────────────┐ ┌───────────┐  │
   │ │  USB PHY     │──▶│ SIE 串行接口 │  FIFO  │ 以太网 MAC   │▶│ 以太网PHY │──▶ MDI
   │ │ 2.0/3.x      │◀──│ 引擎(硬件)   │◀─BMU──▶│ (三/四速)    │◀│ DSP+模拟  │◀── 差分对
   │ └──────────────┘   └──────────────┘        └──────────────┘ └───────────┘  │
   │     EP0控制  EP1 IN  EP2 OUT  EP3 INT         RX/TX FIFO  寄存器/统计      │
   └───────────────┬───────────────────────────────────────┬───────────────────┘
                   │            8051 兼容 MCU（固件 + patch）│
                   │      自治：链路/电源/WOL/ARP/NS 代理     │
                   ▼                                        ▼
            电源/时钟：LDO / SWR、晶振、时钟树、OTP
```

#### 3.2 控制面：OCP 寄存器 + vendor 控制传输

芯片内部是两个 **OCP（Open Core Protocol）从地址空间**，驱动通过 EP0 的 vendor 请求统一访问：

- `MCU_TYPE_USB = 0x0000`：USB 域寄存器（SIE、USB PHY、BMU、端点、USB LPM）；
- `MCU_TYPE_PLA = 0x0100`：PLA/以太网域寄存器（MAC、FIFO、以太网 PHY、统计计数器、版本号）。

驱动 `generic_ocp_read/write` 的约定（r8152.c）：

- USB 控制传输：`bRequest = 0x05`，`bmRequestType = 0xC0(读)/0x40(写)`；
- `wValue = 寄存器地址`，`wIndex = 类型 | 字节使能(byte_en)`；
- 16 位地址、**必须 4 字节对齐**；单次分块上限：读 64 字节、写 512 字节；
- 上层再封装出 `ocp_read_byte/word/dword`、`ocp_*_set_bits` 等便捷接口。

意义：**控制/配置走低速可靠的控制管道，数据走高速 bulk 管道，两者分离**。

#### 3.3 数据面：bulk 端点 + 聚合（Aggregation）+ NAPI

USB 端点分工：

| 端点 | 类型 | 方向 | 用途 |
|---|---|---|---|
| EP0 | Control | 双向 | 枚举 + OCP 寄存器读写 |
| EP1 | Bulk-IN | 设备→主机 | 以太网数据接收（RX） |
| EP2 | Bulk-OUT | 主机→设备 | 以太网数据发送（TX） |
| EP3 | Interrupt-IN | 设备→主机 | 状态：链路、ALDPS、EEE、速率/双工、流控 |

**接收路径（RX）**
1. 驱动预先提交若干 bulk URB，数据落入 `rx_agg` 聚合页缓冲；
2. `read_bulk_callback` 把完成的缓冲挂到 `rx_done` 链表并 `napi_schedule`；
3. NAPI 轮询 `__r8152_poll` 在软中断上下文逐个解析描述符、校验 checksum 状态、拆出 skb 上交协议栈；
4. 缓冲回收后重新提交 URB。链路 down 时取消所有 bulk，避免无效重提。

**发送路径（TX）**
1. 内核 skb 先入 `tx_queue`；
2. tasklet（`tx_tl`）把多个 skb **聚合**到一个 `tx_agg` 缓冲，每个包前填 TX 描述符；
3. 一次 bulk URB 发出，`write_bulk_callback` 完成后回收到 `tx_free` 并触发下一批；
4. 设备侧 TX FIFO 满时回 NRDY 做硬件流控，FIFO 内可同时排队多个以太网帧。

**为什么要聚合**：USB 每次传输都有总线事务开销，把多个短帧合并进一个 bulk、配合片内 FIFO，显著降低每包开销与 CPU 中断/URB 数，这是该系列跑满高速率的关键。

#### 3.4 描述符：v1 与 v2 两代

- **v1（`rx_desc`/`tx_desc`）**：早期 8152/8153。RX 6 个 dword、TX 2 个 dword。
- **v2（`rx_desc_v2`/`tx_desc_v2`）**：新一代 8156/8157/8159。RX 4 个 dword，字段重新排布（长度位段、校验/ VLAN 标志位置变化），TX 带固定签名 `TX_SIG = 0x15<<27`。

驱动在 `r8152_desc_init` 里按版本选择描述符大小与对齐方式，这也是新旧芯片数据面不兼容、需要分族 ops 的原因之一。

#### 3.5 硬件卸载能力

描述符中的控制位直接对应硬件引擎：

- **校验和**：TX 侧 IPv4/IPv6/TCP/UDP checksum 计算（`TCP_CS/IPV4_CS…`）；RX 侧上报校验结果与失败标志（`IPF/TCPF/UDPF`）；
- **分段卸载 TSO/LSO**：`GTSENDV4/V6`、`MSS`、首/末段标志 `FS/LS`，支持大发送 v1/v2 及 Giant Send；
- **VLAN**：`TX_VLAN_TAG` 插入 / RX 剥离 802.1Q 标签；
- 硬件 **CRC**、802.3x **流控（pause）**、802.1p 优先级；
- **休眠期协议卸载**：D3 状态下硬件代答 **ARP（IPv4）/ NS（IPv6）**，并支持 ECMA-393 ProxZzzy 代理、RealWoW（NAT 穿透远程唤醒），避免主机被频繁唤醒。

#### 3.6 电源与时钟管理

三个层次协同：

1. **USB 链路 LPM**：超高速 **U1/U2/U3**、高速 **L1/L2**，外加 UPS、U2P3、queue wake 等内部电源门控；驱动 `*_runtime_enable` 按版本精细编排进入/退出顺序。
2. **Linux 运行时电源管理**：selective suspend / runtime PM，空闲自动挂起、有 URB 再唤醒（`usb_autopm`）。
3. **线路侧节能**：**EEE（802.3az）低功耗空闲 LPI**、链路 down 省电、PHY 掉电（BMCR PDOWN）、Green Ethernet 按线缆长度动态调功率；8156 还内置智能热管理，过热时屏蔽 2.5G 能力。

**唤醒源**：Magic Packet（6×FF + 16×目标 MAC）、多组 128 字节掩码唤醒帧、链路变化、WPD、GPIO/WakeUp 引脚，并支持 **XTAL-less WOL**（低功耗侦测时停振）。

#### 3.7 固件补丁（Patch）机制

- 片内 8051 MCU 出厂带基础固件，上电后自动加载（驱动轮询 `AUTOLOAD_DONE`）；
- 驱动把内嵌的 **8051 机器码数组**（如 `r8156_patch_code`、`r8157_patch_code`）经 OCP 写入 MCU RAM，并设置 **断点寄存器（USB_BP_*）** hook 特定流程，从而在不换芯片的情况下修复/增强固件行为；
- 调试接口 `ocp` 中可看到各版本对应的补丁名（如 `USB_patch_code_20220314_v4`、`tgphy_ramcode…`）。

---

### 4. 初始化流程（以 r8153 为例，r8153_init）

1. 关闭 U1/U2，避免配置过程中进入低功耗；
2. 读 **PLA_BOOT_CTRL** 等待 `AUTOLOAD_DONE`（MCU 固件就绪）；
3. 检查 PHY 状态，清除 MDIO BMCR 的 **PDOWN**，确认 LAN 上电；
4. 按步进做 ADC/USB PHY、动态突发（DYNAMIC_BURST）等专用配置；
5. 配置端点流控（EP4_FULL_FC）、关闭看门狗、设置 LED；
6. 配置 FIFO 空阈值与 LPM 定时器；
7. 下发对应 **patch**；`open` 时再 `nic_reset` → 使能 RX/TX → 提交 bulk。

`rtl8152_nic_reset` 同样按版本分三种复位方式：早期走 PLA_CR 的 `CR_RST` 轮询，8156 测试片走 BMU/CDC-ECM 切换序列，新芯片仅清 CR_RE/CR_TE。

---

### 5. 结论

- **RTL815x 不是不同架构的多颗芯片，而是同一“USB 控制器 + FIFO/BMU + 以太网 MAC/PHY + 8051 MCU”单芯片平台沿速率轴的迭代**：8152(百兆/USB2) → 8153(千兆/USB3) → 8156(2.5G) → 8157(5G) → 8159(10G)，字母后缀（B/C/N/S）代表工艺、封装、电源与功能的修订。
- 驱动用**统一的 OCP 控制接口 + 分族 rtl_ops + v1/v2 描述符 + 聚合 bulk/NAPI** 一套框架覆盖全系列，差异主要体现在版本码、描述符、缓冲尺寸、LPM 与 PHY 配置表。
- 理解内部原理的三条主线：**控制面（EP0 vendor 请求访问 PLA/USB 两域寄存器）、数据面（bulk + 聚合 + FIFO + NAPI）、自治面（8051 固件 + patch + 电源/唤醒/协议代理）**。

---

# 第二篇　工作原理与传输协议深度解析

## RTL815x 工作原理与传输协议深度解析

> 本文聚焦 Realtek RTL815x 系列 USB 以太网单芯片的**内部工作原理、端到端传输协议、硬件减负（offload）与固件加载机制**。
> 内容以官方 Linux 驱动 r8152 v2.22.1 的真实实现为骨架，结合 RTL8152/8153/8156B 数据手册与 RTL8211/8221/8125 同源资料交叉验证。
> 寄存器逐位定义见配套文档《RTL815x 深度技术手册》，本文不重复位表，只讲"怎么跑起来、数据怎么流、谁在干活"。

---

### 一、芯片定位与总体架构

#### 1.1 它本质上是一个"协议翻译 + 数据搬运"单芯片

RTL815x 要解决的问题是：把主机的 **USB 包**翻译成网线侧的 **以太网帧**，反过来亦然。它不是简单的电平转换，而是在一颗芯片内集成了两套完整的链路控制器、一个共享存储系统和一个负责调度的微控制器。

理解全片只需要抓住**三条主线**：

| 主线 | 物理载体 | 谁主导 | 内容 |
|---|---|---|---|
| **数据面** | EP1/EP2 bulk 端点 + 片内 FIFO | 硬件 BMU 自动搬运 | 以太网帧本体，要求高吞吐、低 CPU 占用 |
| **控制面** | EP0 vendor 控制传输 | 主机驱动 | 寄存器读写、配置、PHY 访问、状态查询 |
| **自治面** | 片内 8051 MCU + ROM | 芯片自己 | 上电自加载、FIFO 调度、异常处理、节能决策 |

这种"数据走硬件、控制走端点、调度靠 MCU"的分工，是后面所有机制的总纲。

#### 1.2 内部模块全景

```
        USB 主机 (Host Controller)
   ┌──────────────────────────────────────┐
   │ D+/D- (USB2)   SSTX/SSRX (USB3)       │
   └───────┬──────────────────┬────────────┘
           ▼                  ▼
   ┌──────────────────────────────────┐
   │  USB PHY (2.0/3.0/3.2 模拟收发)  │
   ├──────────────────────────────────┤
   │  USB SIE / 设备控制器 (枚举/端点) │  ← EP0/1/2/3
   ├──────────────────────────────────┤
   │  控制/状态寄存器 (USB 域 OCP)     │
   └───────────────┬──────────────────┘
                   │ 内部 OCP 总线 + 内部 DMA
   ┌───────────────▼──────────────────┐
   │        BMU / FIFO (共享存储)      │  ← 数据缓冲、聚合、背压
   │   TX FIFO  │  RX FIFO  │ 描述符   │
   └──────┬───────────────┬───────────┘
          │               │
   ┌──────▼──────┐  ┌─────▼───────────────────┐
   │ 以太网 MAC  │  │  8051 兼容 MCU (自治核)  │
   │ 过滤/CRC/   │  │  ROM 固件 + 局部 patch   │
   │ VLAN/TSO    │  └─────────────────────────┘
   └──────┬──────┘
          │ 片内 GMII/RGMII 风格接口
   ┌──────▼──────────────────────────┐
   │  以太网 PHY (DSP + AFE + 4 MDI)  │
   │  百兆PHY / GPHY / tgphy          │
   └──────┬──────────────────────────┘
          ▼  4 对差分 (MDI0~MDI3)
        RJ45 / 变压器
   ┌──────────────────────────────────┐
   │ 电源：LDO/SWR；OTP/eFUSE；可选    │
   │ EEPROM、可选 SPI Flash（配置/ramcode）│
   └──────────────────────────────────┘
```

#### 1.3 平台沿速率轴迭代，架构保持同一套

| 型号 | USB 侧 | 以太网侧 | 内部 PHY 称呼 |
|---|---|---|---|
| RTL8152 / B / BN | USB 2.0 High-Speed | 10/100M | 百兆 PHY（与 RTL8201 同源） |
| RTL8153 / B / C | USB 3.0/3.1 SuperSpeed | 10/100/1000M | GPHY（与 RTL8211 同源） |
| RTL8156 / B | USB 3.2 Gen1 | 100M~2.5G | tgphy（与 RTL8125/8221 同源） |
| RTL8157 | USB 3.2 Gen2 | 100M~5G | tgphy |
| RTL8159 | USB 3.2 Gen2 | 100M~10G | tgphy |

字母后缀 B/C/N/S 是工艺、封装、电源方案的修订，不改变上述架构。

---

### 二、USB 设备侧工作原理

#### 2.1 USB PHY 与 SIE

- **USB PHY**：模拟前端，负责把 D+/D-（USB2）或 SSTX/SSRX 差分对（USB3）上的串行比特流还原成数字信号，反之驱动。
- **SIE（Serial Interface Engine，串行接口引擎）**：USB 设备控制器的核心，硬件处理 USB 协议的比特编码（NRZI/8b10b/128b132b）、CRC、位填充、ACK/NAK 握手、令牌（token）解析、端点选择。这部分完全由硬件完成，固件不参与逐包解析。

#### 2.2 端点模型

芯片对外暴露 4 个端点，分工明确：

| 端点 | 类型 | 方向 | 最大包 | 职责 |
|---|---|---|---|---|
| EP0 | Control | 双向 | 控制传输 | 枚举、vendor 寄存器访问 |
| EP1 | Bulk-IN | 设备→主机 | 1024 B | 以太网数据接收 |
| EP2 | Bulk-OUT | 主机→设备 | 1024 B | 以太网数据发送 |
| EP3 | Interrupt-IN | 设备→主机 | 中断 | 状态事件（链路/速率/EEE/ALDPS） |

数据面只用 bulk：USB 不保证 bulk 的实时性，但保证可靠传输（出错重传、CRC 校验），这正好匹配以太网"可靠交付、上层处理时序"的需求。

#### 2.3 枚举与描述符

上电后主机通过 EP0 完成标准 USB 枚举：读设备描述符（Realtek VID = `0x0BDA`，PID 区分型号，如 0x8153/0x8156）、配置描述符、接口与端点描述符。描述符的默认值来自片内 OTP/ROM，也可被外部 EEPROM 覆盖（例如定制 VID/PID）。

#### 2.4 控制传输（控制面的物理格式）

主机对寄存器的所有访问都封装成 EP0 的 **vendor 控制传输**，固定字段：

| 字段 | 值 | 含义 |
|---|---|---|
| bmRequestType | `0xC0` 读 / `0x40` 写 | vendor 类型、设备级 |
| bRequest | `0x05` | Realtek 寄存器访问（GET/SET 同码） |
| wValue | 16 位寄存器地址 | 必须 4 字节对齐 |
| wIndex 高字节 | MCU 类型 | `0x0100`=PLA 以太网域，`0x0000`=USB 域 |
| wIndex 低字节 | 字节使能 | DWORD=`0xFF`、WORD=`0x33`、BYTE=`0x11`、6B=`0x3F` |
| 数据阶段 | 缓冲 | 单次分块：读 ≤64 B、写 ≤512 B |

#### 2.5 USB 链路低功耗（LPM）

USB 侧支持链路级省电：USB2 的 L1（LPM/LPM-L1）、USB3 的 U1/U2（空闲时关断部分收发电路，保持链路可快速恢复）。相关使能由 `USB_LPM_CONFIG`、`LPM_CTRL` 控制；当检测到持续空闲或系统挂起时进入，收到流量或唤醒事件时退出。

---

### 三、以太网侧工作原理

#### 3.1 以太网 MAC 引擎

MAC 是以太网帧的"管理层"，硬件完成：

- **帧收发定界**：插入/剥离前导码（preamble）、SFD、帧间隙（IPG）。
- **地址过滤**：对目的 MAC 做完美过滤（unicast）、多播哈希过滤、广播控制，决定接收还是丢弃。
- **CRC32 生成与校验**：发送追加 FCS，接收校验并标记错误。
- **VLAN 处理**：可硬件插入/剥离 802.1Q tag。
- **分段（TSO）**：可把一个大 TCP 段在硬件里切成多个 MSS 帧。
- **流控**：生成/响应 802.3x pause 帧。

#### 3.2 以太网 PHY（DSP 是核心）

PHY 负责把 MAC 的数字帧变成网线上的模拟信号。其核心是一个 **DSP 子系统**：

- **编码/调制**：千兆/2.5G 采用 4D-PAM5（5 电平脉冲幅度调制，4 对同时双向全双工）；百兆用 MLT-3/多电平。
- **自适应均衡**：补偿线缆频率衰减，回声消除（echo cancellation）、近端串扰消除（NEXT）、自动增益（AGC）。
- **时钟恢复（CDR）**：从接收信号中恢复定时。
- **内部 MDI 终结**：片内终结电阻，降低 BOM。
- **自动协商（AN）**：与对端协商速率、双工、流控、EEE 能力。
- **诊断**：TDR 线缆测试（RTCT）、环回、极性/线对交换检测。

PHY 的很多算法参数不是固定的，需要在初始化时加载 **ramcode（DSP 微码）和校准参数**，这是固件加载的重要部分（见第七章）。

#### 3.3 MAC 与 PHY 的片内接口

MAC 和 PHY 在同一颗 die 上，二者通过片内并行接口（GMII/RGMII 风格，千兆 8 位/1GBaud 等效）连接，没有外部引脚。这就是为什么"内部 PHY 没有独立型号"——它是一个模块，而不是一颗独立的 RTL8211/8201 芯片，只是 DSP 同源。

---

### 四、数据通路与传输协议（核心）

#### 4.1 发送方向 TX（主机 → 网线）

```
主机协议栈 sk_buff
   │ 驱动在帧前加 TX 描述符（含 offload 指令）
   ▼
EP2 Bulk-OUT URB
   │ USB SIE 收包、校验
   ▼
内部 DMA / BMU
   │ 按描述符把帧写入
   ▼
TX FIFO（缓存、聚合）
   │ MAC 按调度取出
   ▼
以太网 MAC：加前导/CRC（或 TSO 分段/VLAN/校验和）
   ▼
片内接口 → PHY DSP：4D-PAM5 调制、驱动
   ▼
MDI 差分对 → 变压器 → RJ45
```

#### 4.2 接收方向 RX（网线 → 主机）

```
网线模拟信号 → PHY：均衡/串扰消除/时钟恢复/解码
   ▼
MAC：定界、地址过滤、CRC 校验
   ▼
RX FIFO（缓存，可多帧聚合）
   ▼
BMU 打包：每帧前加 RX 描述符（长度/校验/VLAN/错误标志）
   ▼
EP1 Bulk-IN URB（1024 B 包，多帧可在一个 URB 聚合）
   ▼
驱动解析描述符，逐帧还原 sk_buff 上交协议栈
```

#### 4.3 聚合（Aggregation）——USB 网卡高效的关键

USB 事务有固定开销（每包都有令牌、握手、微帧调度）。如果一个以太网帧对应一次 USB 传输，短帧（如 64 B）的效率极低。因此芯片支持**双向聚合**：把多个帧打包进一个大的 bulk 传输，用描述符区分边界。

- **TX 聚合**：驱动把多个 skb 拼进一个 16 KB 的聚合缓冲（`agg_buf_sz = 16384`），每帧前放描述符，一次 EP2 发出。`USB_TX_AGG` 控制阈值。
- **RX 聚合**：芯片把收到的多帧连续写入一个 16 KB 缓冲，帧间用 RX 描述符分隔，一次 EP1 上报；`USB_RX_AGGR_NUM`、`USB_RX_EXTRA_AGGR_TMR` 控制帧数与超时（兼顾延迟）。

聚合显著减少 USB 事务数和主机中断次数，是高吞吐、低 CPU 占用的关键，但需要描述符来界定每帧。

#### 4.4 描述符格式（主机与芯片之间的"指令/状态语言"）

驱动里有两代描述符，对应两个平台：

| 平台 | 描述符 | 大小 | 对齐 |
|---|---|---|---|
| RTL8152/8153（v1） | `rx_desc` / `tx_desc` | 24 B（6 dword） | RX 8 / TX 4 |
| RTL8156/8157/8159（v2） | `rx_desc_v2` / `tx_desc_v2` | 16 B（4 dword） | 16 |

**TX 描述符（主机给芯片的指令）关键字段：**

| 字段 | 含义 |
|---|---|
| TX_FS / TX_LS | 第一片 / 最后一片（支持一帧跨多个描述符） |
| LGSEND / GTSENDV4 / GTSENDV6 | 大段发送（TSO）、IPv4/IPv6 巨型 TCP 发送 |
| GTTCPHO / MSS | TCP 头偏移、最大段长（TSO 用） |
| UDP_CS/TCP_CS/IPV4_CS/IPV6_CS | 让硬件计算对应校验和 |
| TX_VLAN_TAG | 让硬件插入 VLAN tag |
| TX_LEN | 本描述符承载的数据长度 |

**RX 描述符（芯片给主机的状态）关键字段：**

| 字段 | 含义 |
|---|---|
| RX_LEN（v1 低 15 位 / v2 高位段） | 本帧长度 |
| RD_CRC | CRC 错误标志 |
| RD_UDP_CS/TCP_CS/IPV4_CS/IPV6_CS | 硬件已校验对应校验和 |
| IPF/UDPF/TCPF | IP/UDP/TCP 校验失败标志 |
| RX_VLAN_TAG | 本帧带 VLAN tag（硬件已剥离） |

#### 4.5 流控与背压

当 FIFO 接近满时，系统逐级背压，避免丢帧：

1. 接收侧 FIFO 超阈值 → MAC 向对端发 **pause 帧**（802.3x），让对方暂停发送。
2. 若主机来不及取走（USB 调度慢），BMU 通过 NAK/流控定时器（`USB_FC_TIMER`、`RX_BUF_TH`）调节。
3. 发送侧 FIFO 不足时，MAC 暂停从 FIFO 取数，BMU 暂缓 DMA。

#### 4.6 内存模型与对齐

- RX 用整页（`alloc_pages` + 复合页）承载 16 KB 聚合缓冲，配合 `rx_agg_align` 做地址对齐，便于 DMA 与后续零拷贝。
- 描述符与数据严格按平台对齐（v1/v2 不同），保证硬件能正确解析。

---

### 五、硬件减负（Offload）

#### 5.1 为什么需要硬件减负

USB 网卡的 CPU 不在网卡上，而在主机。但如果所有协议处理（校验、分段、VLAN）都由主机 CPU 做，高吞吐时会占用大量 CPU。RTL815x 把可并行、规则固定的工作下沉到 MAC/描述符硬件，主机只在描述符里下"指令"，硬件执行。

#### 5.2 驱动声明的硬件能力（netdev features）

驱动在初始化时向内核声明（`netdev->hw_features`）：

| 能力标志 | 减负内容 | 执行位置 |
|---|---|---|
| `NETIF_F_RXCSUM` | 接收校验和校验 | MAC + RX 描述符 |
| `NETIF_F_IP_CSUM` | IPv4/TCP/UDP 发送校验和 | TX 描述符 + MAC |
| `NETIF_F_IPV6_CSUM` | IPv6 发送校验和 | TX 描述符 + MAC |
| `NETIF_F_SG` | Scatter-Gather 分散聚合发送 | BMU/DMA |
| `NETIF_F_TSO` | IPv4 TCP 大段分段（TSO） | MAC 分段引擎 |
| `NETIF_F_TSO6` | IPv6 TCP 分段 | MAC 分段引擎 |
| `NETIF_F_FRAGLIST` | 分片列表处理 | BMU |
| `NETIF_F_HW_VLAN_CTAG_TX` | 发送时硬件插入 VLAN tag | MAC |
| `NETIF_F_HW_VLAN_CTAG_RX` | 接收时硬件剥离 VLAN tag | MAC |

#### 5.3 各减负机制详解

**校验和卸载（Checksum Offload）**
- 发送：内核不必逐字节算 TCP/UDP/IP 校验和，只需在 TX 描述符置位（如 `TCP_CS`）并给出 TCP 头偏移，MAC 硬件在发送时计算并填充。
- 接收：MAC 硬件验证后，在 RX 描述符里给出"已校验/失败"标志（`RD_TCP_CS`、`TCPF`），内核据此跳过软件校验或回退重算。
- 型号差异：最早期的 `RTL_VER_01` 关闭了 RXCSUM（`netdev->features &= ~NETIF_F_RXCSUM`），其余支持。

**TCP 分段卸载（TSO/GSO）**
- 内核可把一个高达 64 KB 的 TCP 段交给网卡，在 TX 描述符里给出 MSS 和 TCP 头偏移（`LGSEND`、`MSS`、`GTTCPHO`），MAC 硬件自动切成多个 MSS 大小的帧并各自补 CRC/IP 头。
- 大幅减少内核分段次数和内存复制。受聚合缓冲限制，驱动设置 TSO 最大尺寸（`RTL_LIMITED_TSO_SIZE`，与 16 KB 缓冲和描述符大小相关）。

**VLAN 硬件卸载**
- 发送：内核提交不带 tag 的帧，描述符置 `TX_VLAN_TAG`，MAC 插入 802.1Q tag。
- 接收：MAC 识别并剥离 tag，在 RX 描述符置 `RX_VLAN_TAG` 并携带 VID，内核据此重建。

**地址过滤（接收减负）**
- 完美过滤 + 多播哈希在硬件完成，不匹配的帧直接丢弃，不占用 FIFO 和 USB 带宽，也不打扰主机。

#### 5.4 与主机协议栈的协作

内核通过 `ethtool -K` 可运行时开关这些特性；驱动在 `set_features` 里把变化翻译到寄存器（如 VLAN 使能 `rtl_rx_vlan_en`）。当某能力在特定链路状态下不可用（如某些 USB2 路径），驱动会动态清除对应 feature 并回退到软件处理，保证正确性优先。

#### 5.5 中断/事件聚合

EP3 中断把链路、速率、双工、EEE、ALDPS 等事件合并上报，避免每个事件一次 USB 中断；驱动再结合轮询与 NAPI 风格的批量处理，进一步降低主机开销。

---

### 六、BMU、FIFO 与内部 DMA

#### 6.1 BMU（Buffer Management Unit，缓冲管理单元）

BMU 是数据面的"交通枢纽"，硬件自动完成：

- 管理 TX/RX FIFO 的分配与回收。
- 执行内部 DMA，在 USB 端点、FIFO、MAC 之间搬运数据，无需 MCU 逐字节参与。
- 处理聚合/拆包，按描述符界定帧边界。
- 维护 FIFO 水位（阈值），触发流控和调度。

#### 6.2 FIFO 分配

片内 FIFO 是共享 SRAM，按型号和速率动态划分 TX/RX 容量（`TXFIFO_CTRL`、`RXFIFO_CTRL0/1/2`）。高速型号需要更大的缓冲来吸收 USB 与以太网两侧的速率差和突发。

#### 6.3 自治与硬件的边界

8051 MCU 负责**策略与调度**（何时聚合、何时节能、异常恢复），BMU 负责**具体搬运**。这样数据高速流动时不占用 MCU 算力，MCU 只在配置变化或异常时介入。

---

### 七、固件加载（重点）

#### 7.1 三层固件模型（最容易误解的地方）

RTL815x 上"固件"不是一个文件，而是三类不同来源、不同生命周期的东西：

| 层 | 内容 | 存放位置 | 主机是否加载 |
|---|---|---|---|
| ① 8051 主 MCU 固件 | 自治核的基础程序、调度逻辑 | **片内固化 ROM** | 否，上电自运行 |
| ② 配置数据 | MAC、USB 描述符、硬件参数 | 片内 OTP/eFUSE，可选外部 EEPROM | 否，自动加载 |
| ③ PHY ramcode | DSP 微码与模拟校准 | 驱动内嵌数组，或可选 SPI Flash | 是，驱动下发（patch 形式） |

#### 7.2 上电启动时序

```
上电/复位
  ▼
8051 从片内 ROM 取指开始运行（无需主机提供固件）
  ▼
ROM 代码初始化 OTP/时钟/电源，从 OTP（或 EEPROM）读取配置
  ▼
自动加载（autoload）：配置 MAC、USB 描述符、基础 FIFO/PHY
  ▼
置位 PLA_BOOT_CTRL 的 AUTOLOAD_DONE（0x0002）
  ▼
主机驱动枚举到设备，轮询等待 AUTOLOAD_DONE
```

驱动在恢复/初始化路径里会**循环等待 AUTOLOAD_DONE**（最多 500 次 × 20 ms）：

```c
for (i = 0; i < 500; i++) {
    ocp_read_word(tp, MCU_TYPE_PLA, PLA_BOOT_CTRL, &ocp_data);
    if (ocp_data & AUTOLOAD_DONE) break;
    msleep(20);
}
```

**关键结论：驱动从不加载完整的 8051 固件**，因为那部分在 ROM 里已经跑起来了；驱动只等待握手完成，然后下发局部 patch 和 PHY ramcode。

#### 7.3 驱动下发的是"补丁"而非完整固件

- 8051 固件在 ROM 中，Realtek 用驱动里的局部 patch 修正个别逻辑（类似微码更新），而不是替换整个程序。
- 驱动通过 `rtl_phy_patch_request`、`rtl_patch_key_set` 等机制，配合 patch key（写特定间接地址）获得访问权限后下发。

#### 7.4 PHY ramcode 的加载过程

PHY DSP 的程序/参数通过间接窗口加载（对应寄存器 SRAM 0xA436/0xA438、SRAM2 0xB87C/0xB87E）：

1. 读 `0xA420` 就绪位（bit1:0 = 3）确认可访问。
2. 读间接地址 `0x801E` 判断是否已加载（版本标记），避免重复。
3. 写 patch key（`0x8024` 等）获得授权。
4. `Lock Main` 加锁（`0xA46A`），按 **n0 → n1 → n2 → uc2（NC&UC 阶段）→ uc（UC 阶段）** 顺序，把数组逐条写入间接窗口。
5. 写 data、释放锁，写版本标记。
6. 触发 PHY 复位并重启自动协商。

这些 n0~uc 数组即配套手册中完整复制的微码；它们在 RTL8156/8157/8159 上与 RTL8221/8125 直接同源。

#### 7.5 外部 EEPROM 与 SPI Flash 的角色

- **EEPROM（可选）**：存放可覆盖 OTP 的配置——定制 VID/PID、MAC、USB 参数、PHY 参数。存在时优先于 OTP 默认值。
- **SPI Flash（可选，默认不贴）**：用于存放 PHY ramcode 和 Windows 自动安装（auto-install）数据。参考设计中该器件标注为 Reserved，可被 `BYPASS_FLASH` 旁路。标准数据布局里**没有 MAC 字段**，因此不适合用 SPI Flash 存 MAC。
- 密度要求：SPI Flash 至少 2 Mb 才能支持自动加载。

#### 7.6 MAC 地址的来源与优先级

| 优先级 | 来源 | 说明 |
|---|---|---|
| 1 | 设备树 `local-mac-address`（嵌入式） | 驱动 `eth_platform_get_mac_address` 优先读取 |
| 2 | 外部 EEPROM | 定制配置 |
| 3 | 片内 OTP/eFUSE | 出厂默认，最可靠 |
| 4 | 运行时 `ip link set` | 写 IDR，掉电恢复默认 |

MAC 最终写入 MAC 寄存器 `PLA_IDR`（0xC000），另有 `PLA_BACKUP` 备份出厂默认值。

#### 7.7 版本识别

驱动通过 `PLA_TCR0` 取版本字段（`(data >> 16) & VERSION_MASK`）映射到具体型号枚举，再结合 `PLA_PKG_DET` 判断封装（QFN68/QFN100），据此选择对应的 ops、描述符版本和固件/ramcode 序列。

---

### 八、电源管理

#### 8.1 电源产生与电源域

- 片内 **LDO（线性稳压）/ SWR（开关稳压）** 从 USB 5V 产生各模块所需电压，分多个电源域（USB 域、核心域、PHY 模拟域），可独立关断。
- `MAC_PWR_CTRL 1~4`、`UPS_CTRL`、`POWER_CUT` 控制各域上下电时序。

#### 8.2 UPS（USB Power Saving / 电源切断）

支持在空闲/挂起时切断大部分电源（power cut），只保留唤醒所需的最小电路。`USB_POWER_CUT` 的 `UPS_EN`、`PHASE2_EN` 控制分阶段断电；唤醒时预唤醒（`USP_PREWAKE`）并重新等待 autoload、重跑 PHY 配置。

#### 8.3 ALDPS（Link Down Power Saving）

网线未插（约 3 秒确认）后，进入链路掉电节能，关断 PHY 大部分电路；`PHYSR` 的 ALDPS 状态位反映该状态，插线后自动恢复。

#### 8.4 EEE（Energy Efficient Ethernet）

链路空闲时进入低功耗（quiet）模式，有数据时快速唤醒（wake），协商阶段与对端确认能力。MAC 侧与 PHY 侧 EEE 分别由不同寄存器控制，支持 100M/1G/2.5G 等多速率。

#### 8.5 运行时电源管理（Runtime PM）

驱动结合 USB 总线 PM，在设备空闲时请求挂起（autosuspend），流量到达或唤醒事件触发恢复；恢复路径会重新走握手与 PHY 配置，确保状态正确。

---

### 九、控制协议与可观测性（小结）

- 主机一切配置最终都经 **EP0 vendor 控制传输（0x05）→ OCP 寄存器**；PHY 私有空间再经间接窗口（0xA436/0xB87C）二级访问。
- 运行时可观测：`ethtool`（链路、统计、EEPROM、ring、offload）、EP3 中断事件、驱动统计计数器。
- 内部 PHY 固定地址 32、不挂外部 `mii_bus`，故外部 mdio 工具通常枚举不到，需经 vendor 接口访问。

---

### 十、端到端全流程总结

1. **上电**：8051 从 ROM 自运行，OTP/EEPROM 自动加载配置，置 AUTOLOAD_DONE。
2. **枚举**：主机经 EP0 识别 VID/PID，驱动等待握手、识别版本与封装。
3. **配置**：驱动经 vendor 控制传输配置 MAC/FIFO/PHY，下发 PHY ramcode（n0~uc）与局部补丁。
4. **就绪**：MAC 过滤、PHY 自动协商、EP3 上报链路状态。
5. **收发**：数据经 bulk 端点 + BMU + FIFO 自动搬运，多帧聚合，offload 由硬件按描述符执行。
6. **节能**：空闲时按 LPM/EEE/ALDPS/UPS 分级断电，事件唤醒后快速恢复。

整套设计的核心思想是：**让硬件 BMU 和 MAC/PHY 承担可并行的数据搬运与协议处理，让 8051 专注调度与异常，让主机只下发策略而非处理每个字节**——从而在 USB 这种主机主导的总线上，实现高吞吐、低 CPU 占用、可快速省电的以太网接入。

---

# 第三篇　免驱模型与厂商驱动对比：工作原理与初始过程

## RTL815x 免驱模型与厂商驱动对比：工作原理与初始过程

> 本文专门厘清一个容易混淆的问题：同一颗 RTL815x，为什么有时"插上就能用"（免驱），有时又必须装 Realtek 驱动？这两种模型在**协议封装、主机可见性、能力边界、上电初始过程**上有什么本质区别？
> 结论全部以 r8152 v2.22.1 源码、内核主线 `r8153_ecm` 补丁、Realtek 官方说明与各系统实际行为为依据。

---

### 一、先厘清"免驱"的两层含义

很多人把"不用手动装驱动"统称为免驱，但在工程上要区分两种完全不同的机制：

| 概念 | 机制 | 本质 |
|---|---|---|
| **标准类免驱（真免驱）** | 设备枚举成 USB 标准设备类 **CDC-ECM / CDC-NCM**，操作系统自带通用类驱动直接绑定 | 通用驱动，不认识 Realtek 私有寄存器 |
| **内核/系统内置（事实免驱）** | 系统已经把**厂商驱动 r8152** 编进内核或随 Windows Update 分发，用户无需手动安装 | 仍是厂商驱动，能力完整 |

> 举例：一台主流 Linux（内核 5.x+）插入 RTL8153，用户感觉"免驱"，但 `lsmod` 会看到加载的是 **r8152**（厂商驱动，只是内核自带）；而插入某些坞站里以 CDC-ECM 枚举的同芯片，加载的则是 **cdc_ether**（通用标准驱动）。两者用户体验相同，内部路径完全不同。

---

### 二、USB 以太网主机驱动模型全景

USB 协议用"基类 / 子类 / 协议"三字节标识设备，主机据此选择驱动。常见 USB 网卡模型：

| 模型 | 接口类 / 子类 | 主机驱动（Linux 示例） | 标准化程度 | RTL815x 是否采用 |
|---|---|---|---|---|
| **CDC-ECM** | 0x02 COMM / 0x06 ETHERNET | `cdc_ether` | USB-IF 标准 | 是（千兆族，如 8153） |
| **CDC-NCM** | 0x02 COMM / 0x0D NCM | `cdc_ncm` | USB-IF 标准（ECM 升级版） | 是（2.5G+ 族，如 8156） |
| **CDC-EEM** | 0x02 / 0x0C | `cdc_eem` | USB-IF 标准 | 否 |
| **RNDIS** | 0xE0 / 0x01（微软变种） | `rndis_host` | 微软事实标准 | 本芯片不主用 |
| **Vendor 厂商类** | 0xFF VENDOR_SPEC | `r8152` | Realtek 私有 | 是（主力工作模式） |
| **UEFI UNDI** | 固件期接口 | `RtkUsbUndiDxe` | UEFI/PXE 规范 | 是（网络启动，OS 加载前） |

---

### 三、RTL815x 的双形态设计：一颗芯片，多套 USB Configuration

#### 3.1 关键：模式切换靠"多配置"而非两颗芯片

USB 设备可以提供多个 **Configuration（bConfigurationValue）**，每个配置下有不同的接口描述符。RTL815x 利用这一机制，在同一颗芯片里同时内置两套"人格"：

```
                       RTL815x 单芯片
   ┌──────────────────────────────────────────────┐
   │  Configuration A（厂商配置，通常 bConfig=1）   │
   │    接口 bInterfaceClass = 0xFF (Vendor)       │──→ 主机 r8152 驱动
   │                                               │
   │  Configuration B（CDC 配置，如 bConfig=2/3）   │
   │    接口 bInterfaceClass = 0x02 (COMM)          │──→ 主机 cdc_ether /
   │    子类 = 0x06 ECM 或 0x0D NCM                │    cdc_ncm 通用驱动
   └──────────────────────────────────────────────┘
        主机通过 SET_CONFIGURATION 选择当前人格
```

驱动里的设备 ID 宏清楚地为每个 PID 同时登记了三种匹配项：

```c
#define REALTEK_USB_DEVICE(vend, prod) { \
    USB_DEVICE_INTERFACE_CLASS(vend, prod, USB_CLASS_VENDOR_SPEC) }, { \
    USB_DEVICE_AND_INTERFACE_INFO(vend, prod, USB_CLASS_COMM, \
        USB_CDC_SUBCLASS_ETHERNET, USB_CDC_PROTO_NONE) }, { \
    USB_DEVICE_AND_INTERFACE_INFO(vend, prod, USB_CLASS_COMM, \
        USB_CDC_SUBCLASS_NCM, USB_CDC_PROTO_NONE) }
```

#### 3.2 控制模式的相关寄存器

| 寄存器 | 地址 | 关键位 | 作用 |
|---|---|---|---|
| `USB_USB_CTRL` | — | `CDC_ECM_EN` = BIT(3) | 使能 CDC-ECM 数据通路 |
| `USB_ECM_OPTION` | 0xCFEE | `BYPASS_MAC_RESET` = BIT(5) | ECM 切换时旁路 MAC 复位 |
| `USB_ECM_OP` | 0xD26B | `EN_ALL_SPEED` = BIT(0) | 全速率 ECM 使能控制 |

#### 3.3 默认枚举哪个人格由 OTP / EEPROM 决定

上电时 8051 读取 OTP（或外部 EEPROM）里的配置位，决定默认 SET 哪个 Configuration。OEM 可在 EEPROM 里把产品改成默认 CDC（坞站、瘦客户机常见），或默认 Vendor（零售网卡常见）。

---

### 四、工作原理的本质区别

#### 4.1 免驱（CDC）模式：把复杂度留在设备端

当设备以 CDC 类枚举时，**片内 8051 固件要"扮演"一个标准 CDC 设备**：

- 它在内部把标准 CDC 数据端点接到 MAC/FIFO，替主机完成所有 Realtek 私有细节。
- 主机的通用驱动只按 USB-IF 标准收发，**完全看不到也无法访问 OCP 寄存器**，不能做 PHY 私有配置、不能下发 ramcode、不能精细控制 LED/EEE/WOL。
- 主机能用到的能力，仅限于标准类描述符里能声明的那部分。

**两种 CDC 的数据封装差异：**

- **ECM**：基本是"一个 USB 传输承载一个以太网帧"，结构简单但短帧效率低。
- **NCM**：在标准层面定义了 **NTB（NCM Transfer Block）聚合**——多个以太网帧打包进一个 NTB，内部用 NTH（NTB 头，签名 `NCMH`）、NDP（数据报指针表，签名 `NCM0/NCM1`）和一组"偏移+长度"指针界定每帧。这就是标准协议自带的"聚合"，让 2.5G 高速链路在通用驱动下仍能保持高效率。

> 对照：Vendor 模式下的"聚合"是 Realtek 私有的 16KB agg_buf + 私有描述符；NCM 模式下的"聚合"是 USB 标准 NTB。**目的相同（摊薄 USB 事务开销），但协议格式和驱动完全不同。**

#### 4.2 厂商驱动（r8152）模式：把控制权交给主机

当设备以 Vendor 类枚举时，r8152 驱动通过 EP0 的 vendor 控制传输（bRequest=0x05）直接读写 OCP：

- 能识别芯片版本/封装、加载 8051 局部 patch、下发完整 PHY ramcode（n0~uc）。
- 能配置全部私有 offload（TSO/TSO6、校验和、VLAN、SG）、EEE、WOL、流控、PHY 私有参数、温度/RTCT 诊断。
- 数据面用私有 TX/RX 描述符 + 私有聚合，主机对芯片有完全的可观测性和可配置性。

#### 4.3 能力边界对比

| 能力 | CDC 免驱（通用驱动） | Vendor + r8152 |
|---|---|---|
| 基本以太网收发 | ✅ | ✅ |
| 标准 NTB/私有聚合 | NCM 支持 / ECM 不支持 | ✅ 私有聚合 |
| 校验和 offload | 受标准类支持限制 | ✅ 完整（含 IPv6） |
| TSO 大段分段 | 一般不支持 | ✅ TSO/TSO6 |
| 硬件 VLAN 插入/剥离 | 部分支持 | ✅ 完整 |
| 主机访问 OCP/PHY 寄存器 | ❌ | ✅ |
| 下发 ramcode / 固件 patch | ❌（设备自治） | ✅ |
| WOL / EEE / LED 精细配置 | 受限 | ✅ |
| RTCT/TDR、温度等诊断 | ❌ | ✅ |
| 跨平台即插即用 | ✅ 强 | 依赖驱动是否内置 |

---

### 五、初始过程（上电到可收发）对比 —— 核心差异

#### 5.1 CDC 免驱模式初始过程

```
① 上电：8051 从片内 ROM 启动，autoload 阶段【自治】完成全部工作
   ├─ 读 OTP/EEPROM 配置
   ├─ 自己加载 PHY ramcode、做模拟校准
   └─ 配置 MAC/FIFO/PHY、启动自动协商（主机全程不参与）
② 设备以 CDC Configuration 枚举：bInterfaceClass=0x02，子类 ECM/NCM
③ 主机通用驱动 cdc_ether / cdc_ncm 自动匹配绑定
④ 标准 SET_CONFIGURATION / SET_INTERFACE、交换 MAC 地址
⑤ 直接进入收发
```

**特点**：主机**不等待 AUTOLOAD_DONE、不加载任何固件、不写私有寄存器**。所有 PHY/DSP 初始化都压在 8051 的 autoload 阶段独立完成。这要求片内 ROM/OTP 自带的 ramcode 足够完整。

#### 5.2 Vendor + r8152 模式初始过程

```
① 上电：8051 同样从 ROM 启动并 autoload，置 AUTOLOAD_DONE
② 设备以 Vendor Configuration 枚举：bInterfaceClass=0xFF
③ r8152 probe：
   ├─ 校验 bInterfaceClass == USB_CLASS_VENDOR_SPEC，否则 -ENODEV（礼让 CDC）
   ├─ rtl_check_vendor_ok() 厂商就绪检查
   └─ rtl8152_get_version() 读版本，未知则 -ENODEV
④ usb_reset_device() 复位设备
⑤ 轮询等待 AUTOLOAD_DONE（最多 500 次 × msleep(20ms) ≈ 10s）
⑥ 按版本/封装选择 rtl_ops（决定描述符 v1/v2、FIFO 布局、ramcode 序列）
⑦ 主机深度参与配置：
   ├─ 下发 8051 局部 patch
   ├─ 经间接窗口下发 PHY ramcode（n0→n1→n2→uc2→uc）
   ├─ 配置 MAC(IDR)/RCR/RMS、FIFO、BMU、聚合、VLAN
   └─ hw_phy_cfg + set_speed 启动 PHY/协商
⑧ 注册 netdev、NAPI、声明 offload features，进入收发
```

#### 5.3 初始过程差异一览

| 对比项 | CDC 免驱 | Vendor + r8152 |
|---|---|---|
| 枚举接口类 | 0x02（COMM） | 0xFF（VENDOR） |
| 绑定的驱动 | 通用 cdc_ether/ncm | 厂商 r8152 |
| 谁做 PHY ramcode 加载 | 8051 自治 | 主机驱动下发 |
| 主机是否等 AUTOLOAD_DONE | 否 | 是（500×20ms） |
| 是否 usb_reset 后重配 | 否 | 是 |
| 主机是否写私有寄存器 | 否 | 大量 |
| 初始化工作量位置 | 全在设备端 | 设备+主机协同 |
| 可定制/可诊断程度 | 低 | 高 |

---

### 六、模式如何被选择与切换

#### 6.1 内核主线的分工：r8152 与 r8153_ecm 互斥判定

内核 5.11 引入独立模块 **r8153_ecm**（基于 cdc_ether，带相对 MII 函数）。两个驱动在 probe 时都调用 `rtl8152_get_version()`：

- 返回**非零**（设备可被厂商驱动识别）→ 由 **r8152 以 Vendor 模式**接管。
- 返回 **0**（未编译 r8152，或设备不被 r8152 支持）→ 由 **r8153_ecm 以 ECM 模式**用通用协议接管。

这保证了"能上厂商驱动就上，上不了也有通用兜底"。

#### 6.2 udev 规则强制切到 Vendor 配置

Realtek 驱动包附带 `50-usb-realtek-net.rules`，在设备插入时把 `bConfigurationValue` 强制改到厂商配置：

```
ENV{REALTEK_MODE1}="1"
ENV{REALTEK_MODE2}="3"
ATTR{idVendor}=="0bda", ATTR{idProduct}=="815[2,3,5,6,7,a]",
  ATTR{bConfigurationValue}!="$env{REALTEK_MODE1}",
  ATTR{bConfigurationValue}="$env{REALTEK_MODE1}"
```

#### 6.3 r8152 的"礼让"逻辑

虽然 r8152 的 ID 表里登记了 CDC 条目，但 probe 开头对非 Vendor 类接口直接返回 `-ENODEV`：

```c
if (intf->cur_altsetting->desc.bInterfaceClass != USB_CLASS_VENDOR_SPEC)
    return -ENODEV;
```

即 r8152 只接管 Vendor 接口，CDC 接口主动让给通用驱动，避免两个驱动争抢。

#### 6.4 真实故障案例（模式选错的后果）

Proxmox/部分 Debian 上，RTL8156 插入后被通用 **cdc_ncm** 错误接管，结果只协商到 **2.5G 半双工**、桥接/VLAN/LACP 异常。解决办法正是放入上述 udev 规则（或手动卸载 cdc_ncm），让设备切到 Vendor 配置、由内核自带的 r8152 接管，随后全双工与全部功能恢复正常——**无需另外编译 Realtek 驱动**。这个案例直观说明：选对驱动模型，比"能不能上网"更影响实际能力。

---

### 七、各操作系统免驱情况对照

| 系统 | 通用 CDC 免驱 | 厂商驱动情况 |
|---|---|---|
| Linux（新内核） | cdc_ether / cdc_ncm 自带 | r8152 已入主线，多数发行版默认内置 |
| macOS | NCM 内置（`com.apple.driver.usb.cdc.ncm`）；8153 用 AppleUserECM | 旧版可装 Realtek 包，新系统以内置为主 |
| Windows 10/11 | 部分 NCM/ECM 支持 | 经 Windows Update 自动安装 Realtek 驱动 |
| Windows 7/8 老系统 | 8.1 起部分内置 ECM | 需手动安装，或靠 SPI Flash 自动安装 |
| ChromeOS | 内置 CDC 驱动 | 即插即用 |
| Android | 内核 cdc_ether 支持 | 坞站/OTG 场景走 ECM |
| UEFI/PXE | 不适用 | RtkUsbUndiDxe（UNDI）负责启动前网络 |

---

### 八、嵌入式选型建议

1. **追求通用、封闭系统、无法装驱动**（坞站、瘦客户机、Android 配件、跨平台 demo）：让设备默认 CDC（NCM 优先于 ECM），牺牲部分私有 offload 换最强兼容性。
2. **追求满速率、全 offload、低主机 CPU、可诊断可管理**（服务器、软路由、NAS、工业网关）：让设备默认 Vendor，确保系统带 r8152（Linux 主线已足够，一般不必再装 Realtek 独立包）。
3. **要避免被通用驱动误接管**：部署 udev 规则或在设备树/配置里固定 bConfigurationValue。
4. **PXE/网络启动**：使用 RtkUsbUndiDxe，它与 OS 内驱动是两套独立栈，别混为一谈。

---

### 九、一句话总结

**CDC 免驱是"设备端 8051 把 Realtek 私有细节全部藏起来、对外只演一个标准网卡"，主机用通用驱动、初始化全靠设备自治、能力受限但兼容性最强；厂商驱动是"设备以 Vendor 类暴露全部 OCP，主机 r8152 深度参与握手、ramcode 与寄存器配置"，能力全开但依赖驱动。** 二者通过同一颗芯片的多套 USB Configuration 切换，并由 r8153_ecm 与 udev 规则负责"能厂商就厂商、否则通用兜底"的选择。

---

# 第四篇　寄存器 / 控制接口详细参考（速查）

## RTL815x 寄存器 / 控制接口详细参考
> 来源：Realtek 官方 Linux 驱动 r8152 v2.22.1（195 个 OCP 寄存器、位段定义）、RTL8152/8153/8156B 数据手册、内核主线 r8152 及社区资料。
> 属性：**公开**=数据手册可见；**私有**=Realtek 厂商寄存器；**隐藏**=调试/断点类；**常量**=非可寻址寄存器。
> 注意：MAC 与 PHY 均为片内模块，主机统一经 EP0 vendor 控制传输访问 OCP 寄存器；数据面走 bulk 端点。

### 一、主机控制接口（USB Vendor 控制传输）
| 字段 | 值 | 说明 |
|---|---|---|
| bmRequestType | 0xC0 / 0x40 | 控制传输方向：0xC0=设备→主机(读)，0x40=主机→设备(写)，vendor 类型 |
| bRequest | 0x05 | Realtek 寄存器访问请求码（GET/SET_REGS 均为 0x05） |
| wValue | 寄存器地址 | 16 位 OCP 寄存器地址，必须 4 字节对齐 |
| wIndex 高字节 | MCU_TYPE | 0x0100=PLA(以太网域)，0x0000=USB 域，选择目标地址空间 |
| wIndex 低字节 | byte_en | 字节使能，掩码选择本次访问的有效字节 |
| 数据阶段 | data buffer | 读/写数据；单次分块上限：读 64 字节、写 512 字节 |
| BYTE_EN_DWORD | 0xFF | 整 32 位（4 字节全使能） |
| BYTE_EN_WORD | 0x33 | 两个 16 位 word 使能 |
| BYTE_EN_BYTE | 0x11 | 单字节使能 |
| BYTE_EN_SIX_BYTES | 0x3F | 6 字节（MAC 地址访问） |
| MCU_TYPE_PLA | 0x0100 | PLA/以太网 OCP 从地址空间 |
| MCU_TYPE_USB | 0x0000 | USB OCP 从地址空间 |

#### USB 端点
| 端点 | 类型 | 方向 | 用途 |
|---|---|---|---|
| EP0 | Control | 双向 | 枚举 + OCP 寄存器读写 |
| EP1 | Bulk-IN | 设备→主机 | 以太网数据接收，最大包 1024 字节 |
| EP2 | Bulk-OUT | 主机→设备 | 以太网数据发送 |
| EP3 | Interrupt-IN | 设备→主机 | 状态：链路/ALDPS/EEE/速率/双工/流控 |

### 二、OCP 寄存器详细表（按功能分组）

#### G1 启动与带外(OOB)握手（4 项）
| 地址 | 域 | 寄存器 | 宽度 | 属性 | 功能描述 | 位段定义 |
|---|---|---|---|---|---|---|
| 0xD38A | PLA(以太网) | PLA_SUSPEND_FLAG | — | 私有 | 挂起标志。LINK_CHG_EVENT 链路变化事件。 | LINK_CHG_EVENT = BIT(0) |
| 0xD38C | PLA(以太网) | PLA_INDICATE_FALG | — | 私有 | 状态指示标志。UPCOMING_RUNTIME_D3 即将进入 D3；PREBOOT_OPTION 预启动选项。 | UPCOMING_RUNTIME_D3 = BIT(0)<br>PREBOOT_OPTION = BIT(1) |
| 0xE004 | PLA(以太网) | PLA_BOOT_CTRL | word | 公开 | 启动控制。AUTOLOAD_DONE 指示片内固件/配置自动加载完成。 | AUTOLOAD_DONE = 0x0002 |
| 0xE84F | PLA(以太网) | PLA_OOB_CTRL | byte | 私有 | 带外(Out-Of-Band)控制。NOW_IS_OOB 当前带外；LINK_LIST_READY 链表就绪；DIS_MCU_CLROOB；TX/RXFIFO_EMPTY 空标志。 | NOW_IS_OOB = 0x80<br>TXFIFO_EMPTY = 0x20<br>RXFIFO_EMPTY = 0x10<br>LINK_LIST_READY = 0x02<br>DIS_MCU_CLROOB = 0x01<br>FIFO_EMPTY = (TXFIFO_EMPTY / RXFIFO_EMPTY) |

#### G2 MAC 核心寄存器（20 项）
| 地址 | 域 | 寄存器 | 宽度 | 属性 | 功能描述 | 位段定义 |
|---|---|---|---|---|---|---|
| 0xC000 | PLA(以太网) | PLA_IDR | — | 公开 | Individual/MAC 地址寄存器(6 字节)，当前生效的 MAC 地址，可读写。 | — |
| 0xC010 | PLA(以太网) | PLA_RCR | dword | 公开 | 接收配置寄存器。AAP 接收所有物理地址；APM 物理多播；AM 多播；AB 广播；SLOT_EN 使能时隙。 | RCR_AAP = 0x00000001<br>RCR_APM = 0x00000002<br>RCR_AM = 0x00000004<br>RCR_AB = 0x00000008<br>RCR_ACPT_ALL = (RCR_AAP / RCR_APM / RCR_AM / RCR_AB)<br>SLOT_EN = BIT(11) |
| 0xC012 | PLA(以太网) | PLA_RCR1 | — | 私有 | 接收配置扩展1。INNER_VLAN/OUTER_VLAN 控制内/外层 VLAN 过滤。 | OUTER_VLAN = BIT(7)<br>INNER_VLAN = BIT(6) |
| 0xC016 | PLA(以太网) | PLA_RMS | word | 公开 | 接收最大帧长度(Rx Max Size)，限制单帧最大字节数。 | — |
| 0xC0B0 | PLA(以太网) | PLA_DMY_REG0 | — | 私有 | 哑/功能寄存器0。ECM_ALDPS 控制 ECM 模式自动链路下降节能。 | ECM_ALDPS = 0x0002 |
| 0xC0B4 | PLA(以太网) | PLA_FMC | — | 私有 | 多播过滤控制。FCR_MCU_EN 使能多播过滤/MCU 控制。 | FMC_FCR_MCU_EN = 0x0001 |
| 0xCD00 | PLA(以太网) | PLA_MAR | — | 公开 | 多播地址哈希表寄存器组，按 CRC 哈希过滤组播地址。 | — |
| 0xD000 | PLA(以太网) | PLA_BACKUP | — | 公开 | 出厂默认 MAC 备份寄存器，保存 OTP/EEPROM 自动加载的硬件默认地址；IDR 丢失时可从此恢复。 | — |
| 0xE800 | PLA(以太网) | PLA_RSTTALLY | — | 私有 | 统计计数器复位。TALLY_RESET 清零 tally。 | TALLY_RESET = 0x0001 |
| 0xE813 | PLA(以太网) | PLA_CR | byte | 公开 | 命令寄存器。CR_RST 复位；CR_RE 接收使能；CR_TE 发送使能。 | CR_RST = 0x10<br>CR_RE = 0x08<br>CR_TE = 0x04 |
| 0xE81C | PLA(以太网) | PLA_CRWECR | byte | 私有 | 配置写使能/CR 写控制。CRWECR_CONFIG 允许配置；CRWECR_NORAML 普通模式。 | CRWECR_NORAML = 0x00<br>CRWECR_CONFIG = 0xc0 |
| 0xE81E | PLA(以太网) | PLA_CONFIG12 | — | 私有 | MAC 配置寄存器1/2（速度、双工、链路等基础配置）。 | — |
| 0xE820 | PLA(以太网) | PLA_CONFIG34 | word | 私有 | MAC 配置寄存器3/4。LINK_ON_WAKE_EN/LINK_OFF_WAKE_EN 链路上下唤醒使能。 | LINK_ON_WAKE_EN = 0x0010<br>LINK_OFF_WAKE_EN = 0x0008 |
| 0xE822 | PLA(以太网) | PLA_CONFIG5 | word | 私有 | MAC 配置寄存器5。BWF/MWF/UWF_EN 广播/多播/单播唤醒帧；SPI_EN 使能 SPI；LAN_WAKE_EN 局域网唤醒。 | BWF_EN = 0x0040<br>MWF_EN = 0x0020<br>UWF_EN = 0x0010<br>SPI_EN = BIT(3)<br>LAN_WAKE_EN = 0x0002 |
| 0xE854 | PLA(以太网) | PLA_CPCR | — | 私有 | C+ 命令寄存器。FLOW_CTRL_EN 使能流控；CPCR_RX_VLAN 接收 VLAN 处理。 | FLOW_CTRL_EN = BIT(0)<br>CPCR_RX_VLAN = 0x0040 |
| 0xE858 | PLA(以太网) | PLA_MISC_0 | — | 私有 | MAC 杂项控制0。 | — |
| 0xE85A | PLA(以太网) | PLA_MISC_1 | — | 私有 | MAC 杂项控制1。RXDY_GATED_EN 使能接收就绪时钟门控。 | RXDY_GATED_EN = 0x0008 |
| 0xE890 | PLA(以太网) | PLA_TALLYCNT | — | 私有 | 网络统计计数器组（收发 OK/错误/广播/多播等）。 | — |
| 0xE90A | PLA(以太网) | PLA_CONFIG6 | — | 私有 | MAC 配置寄存器6。LANWAKE_CLR_EN 控制唤醒清除。 | LANWAKE_CLR_EN = BIT(0) |
| 0xE952 | PLA(以太网) | PLA_USB_CFG | — | 私有 | MAC/USB 配置。EN_G_LIP/EN_XG_LIP 使能 5G/10G 低功耗空闲(LIP)。 | EN_XG_LIP = BIT(1)<br>EN_G_LIP = BIT(2) |

#### G3 收发 FIFO 控制（11 项）
| 地址 | 域 | 寄存器 | 宽度 | 属性 | 功能描述 | 位段定义 |
|---|---|---|---|---|---|---|
| 0xC0A0 | PLA(以太网) | PLA_RXFIFO_CTRL0 | byte/dword | 私有 | 接收 FIFO 控制0，设置阈值1（NORMAL/OOB 两种阈值）。 | RXFIFO_THR1_NORMAL = 0x00080002<br>RXFIFO_THR1_OOB = 0x01800003 |
| 0xC0A2 | PLA(以太网) | PLA_RXFIFO_FULL | byte/word | 私有 | 接收 FIFO 满阈值，RXFIFO_FULL_MASK 设定满水位。 | RXFIFO_FULL_MASK = 0xfff |
| 0xC0A4 | PLA(以太网) | PLA_RXFIFO_CTRL1 | dword/word | 私有 | 接收 FIFO 控制1，阈值2（FULL/HIGH/OOB/NORMAL）。 | RXFIFO_THR2_FULL = 0x00000060<br>RXFIFO_THR2_HIGH = 0x00000038<br>RXFIFO_THR2_OOB = 0x0000004a<br>RXFIFO_THR2_NORMAL = 0x00a0 |
| 0xC0A6 | PLA(以太网) | PLA_RX_FIFO_FULL | word | 私有 | 接收 FIFO 满状态/阈值寄存器。 | — |
| 0xC0A8 | PLA(以太网) | PLA_RXFIFO_CTRL2 | dword/word | 私有 | 接收 FIFO 控制2，阈值3（多档水位）。 | RXFIFO_THR3_FULL = 0x00000078<br>RXFIFO_THR3_HIGH = 0x00000048<br>RXFIFO_THR3_OOB = 0x0000005a<br>RXFIFO_THR3_NORMAL = 0x0110 |
| 0xC0AA | PLA(以太网) | PLA_RX_FIFO_EMPTY | word | 私有 | 接收 FIFO 空阈值/状态寄存器。 | — |
| 0xE610 | PLA(以太网) | PLA_TCR0 | word | 公开 | 发送配置寄存器0。TCR0_TX_EMPTY 发送空；TCR0_AUTO_FIFO 自动 FIFO 管理。 | TCR0_TX_EMPTY = 0x0800<br>TCR0_AUTO_FIFO = 0x0080 |
| 0xE612 | PLA(以太网) | PLA_TCR1 | — | 私有 | 发送配置寄存器1。VERSION_MASK 取版本；IFG_MASK 设定帧间间隔(96/144ns)。 | VERSION_MASK = 0x7cf0<br>IFG_MASK = (BIT(3) / BIT(9) / BIT(8))<br>IFG_144NS = BIT(9)<br>IFG_96NS = (BIT(9) / BIT(8)) |
| 0xE615 | PLA(以太网) | PLA_MTPS | byte | 私有 | 发送多包/介质选择。MTPS_JUMBO/DEFAULT 设定 jumbo 与默认的 FIFO 包阈值。 | MTPS_JUMBO = (12 * 1024 / 64)<br>MTPS_DEFAULT = (6 * 1024 / 64) |
| 0xE618 | PLA(以太网) | PLA_TXFIFO_CTRL | dword/word | 私有 | 发送 FIFO 控制，设置发送阈值（NORMAL/NORMAL2）。 | TXFIFO_THR_NORMAL = 0x00400008<br>TXFIFO_THR_NORMAL2 = 0x01000008 |
| 0xE61A | PLA(以太网) | PLA_TXFIFO_FULL | word | 私有 | 发送 FIFO 满阈值/状态寄存器。 | — |

#### G4 PHY 访问与状态（MDIO / 间接 / tgphy）（27 项）
| 地址 | 域 | 寄存器 | 宽度 | 属性 | 功能描述 | 位段定义 |
|---|---|---|---|---|---|---|
| 0xA400 | SRAM/间接 | OCP_BASE_MII | — | 私有 | 标准 MII/MDIO 寄存器组的 OCP 映射基址(0xA400)。Clause22 寄存器按 reg*2 偏移访问。 | — |
| 0xA420 | SRAM/间接 | OCP_PHY_STATUS | — | 私有 | PHY 全局状态机。PHY_STAT_MASK 取状态：EXT_INIT(扩展初始化)、LAN_ON(链路正常)、PWRDN(掉电)等。 | PHY_STAT_MASK = 0x0007<br>PHY_STAT_EXT_INIT = 2<br>PHY_STAT_LAN_ON = 3<br>PHY_STAT_PWRDN = 5 |
| 0xA424 | SRAM/间接 | OCP_INTR_EN | — | 私有 | PHY 中断使能。INTR_SPEED_FORCE 强制速度相关中断。 | INTR_SPEED_FORCE = BIT(3) |
| 0xA42C | SRAM/间接 | OCP_NCTL_CFG | — | 私有 | NIC/模拟控制配置。PGA_RETURN_EN 使能可编程增益放大器返回路径。 | PGA_RETURN_EN = BIT(1) |
| 0xA436 | SRAM/间接 | OCP_SRAM_ADDR | — | 私有 | PHY SRAM 间接访问地址寄存器。 | — |
| 0xA438 | SRAM/间接 | OCP_SRAM_DATA | — | 私有 | PHY SRAM 间接访问数据寄存器，配合 addr 读写 PHY 内部 SRAM。 | — |
| 0xA5D4 | SRAM/间接 | OCP_10GBT_CTRL | — | 私有 | 多速率/10G BASE-T 控制。RTL_ADV2_5G_F_R 通告 2.5G 能力。 | RTL_ADV2_5G_F_R = BIT(5) |
| 0xA5D6 | SRAM/间接 | OCP_10GBT_STAT | — | 私有 | 多速率/10G BASE-T 状态寄存器。 | — |
| 0xA708 | SRAM/间接 | OCP_PHY_STATE | — | 私有 | PHY 状态。TXDIS_STATE 发送禁止状态；ABD_STATE 模拟/偏置状态。 | TXDIS_STATE = 0x01<br>ABD_STATE = 0x02 |
| 0xB800 | SRAM/间接 | OCP_PHY_PATCH_STAT | — | 私有 | PHY 补丁状态。PATCH_READY 表示 ramcode 补丁就绪。 | PATCH_READY = BIT(6) |
| 0xB820 | SRAM/间接 | OCP_PHY_PATCH_CMD | — | 私有 | PHY 补丁命令。PATCH_REQUEST 请求加载/执行 ramcode。 | PATCH_REQUEST = BIT(4) |
| 0xB82E | SRAM/间接 | OCP_PHY_LOCK | — | 私有 | PHY 补丁锁。PATCH_LOCK 锁定补丁加载状态。 | PATCH_LOCK = BIT(0) |
| 0xB87C | SRAM/间接 | OCP_SRAM2_ADDR | — | 私有 | 第二组 PHY SRAM 间接访问地址。 | — |
| 0xB87E | SRAM/间接 | OCP_SRAM2_DATA | — | 私有 | 第二组 PHY SRAM 间接访问数据。 | — |
| 0xD284 | USB | USB_GPHY_CTRL | word | 私有 | GPHY 控制。GPHY_PATCH_DONE 补丁完成；BYPASS_FLASH 旁路 Flash；BACKUP_RESTRORE 备份恢复。 | GPHY_PATCH_DONE = BIT(2)<br>BYPASS_FLASH = BIT(5)<br>BACKUP_RESTRORE = BIT(6) |
| 0xD398 | PLA(以太网) | PLA_EXTRA_STATUS | word | 私有 | 额外状态。CUR_LINK_OK 链路正常；LINK_CHANGE_FLAG 链路变化；U3P3_CHECK_EN；POLL_LINK_CHG。 | CUR_LINK_OK = BIT(15)<br>U3P3_CHECK_EN = BIT(7)<br>LINK_CHANGE_FLAG = BIT(8)<br>POLL_LINK_CHG = BIT(0) |
| 0xD3AE | PLA(以太网) | PLA_GPHY_CTRL | word | 私有 | GPHY 控制。GPHY_FLASH 指示外部 SPI Flash 存在。 | GPHY_FLASH = BIT(1) |
| 0xD630 | USB | USB_TGPHY_ADDR | word | 私有 | 2.5G/高速 PHY(tgphy)间接访问地址。 | — |
| 0xD632 | USB | USB_TGPHY_DATA | word | 私有 | tgphy 间接访问数据。 | — |
| 0xD634 | USB | USB_TGPHY_CMD | word | 私有 | tgphy 访问命令。TGPHY_CMD_BUSY/WR 忙与写控制。 | TGPHY_CMD_BUSY = BIT(0)<br>TGPHY_CMD_WR = BIT(1) |
| 0xDC48 | PLA(以太网) | PLA_PKG_DET | — | 私有 | 封装检测。PKG_MASK 取封装标识（如区分 QFN68/QFN100）。 | PKG_MASK = 0x1e |
| 0xDC6A | PLA(以太网) | PLA_POL_GPIO_CTRL | word | 私有 | GPIO/PHY 补丁控制。POL_GPHY_PATCH 触发 PHY 补丁；DACK_DET_EN 应答检测。 | DACK_DET_EN = BIT(15)<br>POL_GPHY_PATCH = BIT(4) |
| 0xDE00 | PLA(以太网) | PLA_PHYAR | — | 公开 | PHY 访问寄存器(MDIO)，写 PHYAR_FLAG 触发，对内部 PHY 执行 Clause22 寄存器读写。 | PHYAR_FLAG = 0x80000000 |
| 0xE022 | PLA(以太网) | PLA_GPHY_INTR_IMR | word | 私有 | GPHY 中断屏蔽。GPHY_STS_MSK 状态屏蔽；SPEED_DOWN_MSK 降速；SPDWN_RXDV_MSK/SPDWN_LINKCHG_MSK 接收就绪与链路变化屏蔽。 | GPHY_STS_MSK = 0x0001<br>SPEED_DOWN_MSK = 0x0002<br>SPDWN_RXDV_MSK = 0x0004<br>SPDWN_LINKCHG_MSK = 0x0008 |
| 0xE86C | PLA(以太网) | PLA_OCP_GPHY_BASE | word | 私有 | GPHY 私有寄存器间接访问的页基址选择，配合 0xB000 窗口访问厂商 PHY 扩展寄存器。 | — |
| 0xE8DE | PLA(以太网) | PLA_SFF_STS_7 | — | 私有 | 特殊功能状态。RE_INIT_LL 重新初始化链路；MCU_BORW_EN MCU 缓冲/读写使能。 | RE_INIT_LL = 0x8000<br>MCU_BORW_EN = 0x4000 |
| 0xE908 | PLA(以太网) | PLA_PHYSTATUS | word | 公开 | PHY 状态寄存器，反映链路、速度、双工、收发状态等。 | — |

#### G5 电源、时钟与电源域（14 项）
| 地址 | 域 | 寄存器 | 宽度 | 属性 | 功能描述 | 位段定义 |
|---|---|---|---|---|---|---|
| 0xA430 | SRAM/间接 | OCP_POWER_CFG | — | 私有 | PHY 电源配置。EN_ALDPS 使能自动链路下降节能；EN_10M_PLLOFF 允许 10M 关 PLL；EEE_CLKDIV_EN 使能 EEE 时钟分频。 | EEE_CLKDIV_EN = 0x8000<br>EN_ALDPS = 0x0004<br>EN_10M_PLLOFF = 0x0001 |
| 0xA442 | SRAM/间接 | OCP_DOWN_SPEED | — | 私有 | 降速/时钟配置。EN_EEE_* 控制各速率 EEE；EN_10M_CLKDIV 使能 10M 时钟分频；EN_10M_BGOFF 关闭 10M 带隙以省电。 | EN_EEE_CMODE = BIT(14)<br>EN_EEE_1000 = BIT(13)<br>EN_EEE_100 = BIT(12)<br>EN_10M_CLKDIV = BIT(11)<br>EN_10M_BGOFF = 0x0080 |
| 0xC416 | SRAM/间接 | OCP_SYSCLK_CFG | — | 私有 | 系统时钟配置，控制系统时钟分频/门控。 | — |
| 0xD800 | USB | USB_UPS_CTRL | — | 私有 | USB 节能(UPS)控制。POWER_CUT 使能电源切断。 | POWER_CUT = 0x0100 |
| 0xD80A | USB | USB_POWER_CUT | — | 私有 | 电源切断控制。PWR_EN 电源使能；PHASE2_EN 第二阶段；UPS_EN/USP_PREWAKE 节能与预唤醒。 | PWR_EN = 0x0001<br>PHASE2_EN = 0x0008<br>UPS_EN = BIT(4)<br>USP_PREWAKE = BIT(5) |
| 0xD81A | USB | USB_MISC_0 | word | 私有 | 杂项0。PCUT_STATUS 电源切断状态；AD_MASK 模拟/掉电掩码。 | PCUT_STATUS = 0x0001<br>AD_MASK = 0xfee0 |
| 0xD81F | USB | USB_MISC_1 | byte | 私有 | 杂项1。BD_MASK/BND_MASK/BL_MASK 各类掉电/绑定/空白掩码。 | BD_MASK = BIT(0)<br>BND_MASK = BIT(2)<br>BL_MASK = BIT(3) |
| 0xD842 | USB | USB_UPS_CFG | word | 私有 | UPS 配置。SAW_CNT_1MS_MASK 1ms 计数；MID_REVERSE MDI 反转控制。 | SAW_CNT_1MS_MASK = 0x0fff<br>MID_REVERSE = BIT(5) |
| 0xD848 | USB | USB_UPS_FLAGS | dword | 私有 | UPS 标志集，集中使能：调谐、时钟分频、ALDPS、各速率 EEE、Green、流控等（19 个标志位）。 | UPS_FLAGS_R_TUNE = BIT(0)<br>UPS_FLAGS_EN_10M_CKDIV = BIT(1)<br>UPS_FLAGS_250M_CKDIV = BIT(2)<br>UPS_FLAGS_EN_ALDPS = BIT(3)<br>UPS_FLAGS_CTAP_SHORT_DIS = BIT(4)<br>UPS_FLAGS_EN_100M_EEE = BIT(9)<br>UPS_FLAGS_EN_1000M_EEE = BIT(10)<br>UPS_FLAGS_EN_2500M_EEE = BIT(11)<br>UPS_FLAGS_EN_5000M_EEE = BIT(12)<br>UPS_FLAGS_EN_10G_EEE = BIT(13)<br>UPS_FLAGS_SPEED_MASK = (0xf << 16)<br>UPS_FLAGS_EN_EEE = BIT(20)<br>UPS_FLAGS_EN_500M_EEE = BIT(21)<br>UPS_FLAGS_EN_EEE_CKDIV = BIT(22)<br>UPS_FLAGS_EEE_PLLOFF_100 = BIT(23)<br>UPS_FLAGS_EEE_PLLOFF_GIGA = BIT(24)<br>UPS_FLAGS_EEE_CMOD_LV_EN = BIT(25)<br>UPS_FLAGS_EN_GREEN = BIT(26)<br>UPS_FLAGS_EN_FLOW_CTR = BIT(27) |
| 0xE0C0 | PLA(以太网) | PLA_MAC_PWR_CTRL | word | 私有 | MAC 电源控制1。D3_CLK_GATED_EN D3 时钟门控；MCU_CLK_RATIO 设定 MCU 时钟比例；ALDPS_SPDWN_RATIO 节能降速比例。 | D3_CLK_GATED_EN = 0x00004000<br>MCU_CLK_RATIO = 0x07010f07<br>MCU_CLK_RATIO_MASK = 0x0f0f0f0f<br>ALDPS_SPDWN_RATIO = 0x0f87 |
| 0xE0CA | PLA(以太网) | PLA_MAC_PWR_CTRL2 | — | 私有 | MAC 电源控制2。MAC_CLK_SPDWN_EN MAC 时钟降速；EEE_SPDWN_RATIO EEE 降速比例。 | EEE_SPDWN_RATIO = 0x8007<br>MAC_CLK_SPDWN_EN = BIT(15)<br>EEE_SPDWN_RATIO_MASK = 0xff |
| 0xE0CC | PLA(以太网) | PLA_MAC_PWR_CTRL3 | — | 私有 | MAC 电源控制3。各事件时钟降速使能：L1/U1U2/SUSPEND/PKT_AVAIL/MCU。 | PLA_MCU_SPDWN_EN = BIT(14)<br>PKT_AVAIL_SPDWN_EN = 0x0100<br>SUSPEND_SPDWN_EN = 0x0004<br>U1U2_SPDWN_EN = 0x0002<br>L1_SPDWN_EN = 0x0001 |
| 0xE0CE | PLA(以太网) | PLA_MAC_PWR_CTRL4 | — | 私有 | MAC 电源控制4。多档时钟/电源降速：EEE、TP1000/500/100、IDLE、RXDV、PWRSAVE、TX10M 空闲。 | PWRSAVE_SPDWN_EN = 0x1000<br>RXDV_SPDWN_EN = 0x0800<br>TX10MIDLE_EN = 0x0100<br>IDLE_SPDWN_EN = BIT(6)<br>TP100_SPDWN_EN = 0x0020<br>TP500_SPDWN_EN = 0x0010<br>TP1000_SPDWN_EN = 0x0008<br>EEE_SPDWN_EN = 0x0001 |
| 0xE84C | PLA(以太网) | PLA_PHY_PWR | — | 私有 | PHY 电源控制。TX_10M_IDLE_EN 10M 空闲节能；PFM_PWM_SWITCH 电源模式切换；TEST_IO_OFF 测试关断。 | TX_10M_IDLE_EN = 0x0080<br>PFM_PWM_SWITCH = 0x0040<br>TEST_IO_OFF = BIT(4) |

#### G6 USB 链路低功耗(LPM)与看门狗（10 项）
| 地址 | 域 | 寄存器 | 宽度 | 属性 | 功能描述 | 位段定义 |
|---|---|---|---|---|---|---|
| 0xB45E | USB | USB_L1_CTRL | — | 私有 | USB2.0 L1 链路电源管理控制。 | — |
| 0xCFD8 | USB | USB_LPM_CONFIG | — | 私有 | USB 链路电源配置。LPM_U1U2_EN 使能 U1/U2 低功耗。 | LPM_U1U2_EN = BIT(0) |
| 0xCFFF | USB | USB_MISC_2 | — | 私有 | 杂项2。UPS_NO_UPS 禁用 UPS；UPS_FORCE_PWR_DOWN 强制掉电。 | UPS_NO_UPS = BIT(7)<br>UPS_FORCE_PWR_DOWN = BIT(0) |
| 0xD32A | USB | USB_SPEED_OPTION | word | 私有 | 速度/掉电选项。RG_PWRDN_EN 使能掉电；ALL_SPEED_OFF 关闭所有速率。 | RG_PWRDN_EN = BIT(8)<br>ALL_SPEED_OFF = BIT(9) |
| 0xD41A | USB | USB_LPM_CTRL | byte | 私有 | USB LPM 控制。LPM_TIMER 选择 500us/1ms/500ms 定时；FIFO_EMPTY_1FB；ROK_EXIT_LPM 接收就绪即退出。 | FIFO_EMPTY_1FB = 0x30<br>LPM_TIMER_MASK = 0x0c<br>LPM_TIMER_500MS = 0x04<br>LPM_TIMER_1MS = 0x08<br>LPM_TIMER_500US = 0x0c<br>ROK_EXIT_LPM = 0x02 |
| 0xD432 | USB | USB_PM_CTRL_STATUS | — | 私有 | 电源管理控制/状态。RESUME_INDICATE 恢复指示。 | RESUME_INDICATE = 0x0001 |
| 0xD4DA | USB | USB_U1U2_TIMER | word | 私有 | U1/U2 低功耗定时器。 | — |
| 0xE404 | USB | USB_WDT1_CTRL | byte | 私有 | 看门狗定时器1 控制。WTD1_EN 使能，用于链路/挂起超时监控。 | WTD1_EN = BIT(0) |
| 0xE428 | PLA(以太网) | PLA_WDT6_CTRL | word | 私有 | 看门狗定时器6 控制。WDT6_SET_MODE 设置工作模式。 | WDT6_SET_MODE = 0x0010 |
| 0xE43C | USB | USB_WDT11_CTRL | — | 私有 | 看门狗定时器11 控制。TIMER11_EN 使能。 | TIMER11_EN = 0x0001 |

#### G7 唤醒 / WOL / 远程唤醒（7 项）
| 地址 | 域 | 寄存器 | 宽度 | 属性 | 功能描述 | 位段定义 |
|---|---|---|---|---|---|---|
| 0xC0B6 | PLA(以太网) | PLA_CFG_WOL | word | 公开 | WOL 配置。MAGIC_EN 使能 Magic Packet 唤醒。 | MAGIC_EN = 0x0001 |
| 0xC0BC | PLA(以太网) | PLA_TEREDO_CFG | byte | 私有 | Teredo 隧道配置。TEREDO_SEL 选择；WAKE_MASK/RS_EVENT_MASK 唤醒与事件；OOB_TEREDO_EN 带外使能。 | TEREDO_SEL = 0x8000<br>TEREDO_WAKE_MASK = 0x7f00<br>TEREDO_RS_EVENT_MASK = 0x00fe<br>OOB_TEREDO_EN = 0x0001 |
| 0xC0C4 | PLA(以太网) | PLA_TEREDO_WAKE_BASE | word | 私有 | Teredo 唤醒基址寄存器。 | — |
| 0xD2CC | PLA(以太网) | PLA_TEREDO_TIMER | dword | 私有 | Teredo 定时器。 | — |
| 0xD2E8 | PLA(以太网) | PLA_REALWOW_TIMER | word | 私有 | RealWoW 远程唤醒定时器（NAT 穿透保活/唤醒）。 | — |
| 0xE007 | PLA(以太网) | PLA_LWAKE_CTRL_REG | — | 私有 | LAN 唤醒引脚控制。LANWAKE_PIN 配置 LANWAKEB 输出。 | LANWAKE_PIN = BIT(7) |
| 0xE080 | PLA(以太网) | PLA_EEEP_CR | — | 私有 | EEPROM/唤醒控制。EEEP_CR_EEEP_TX 发送相关 EEPROM 控制。 | EEEP_CR_EEEP_TX = 0x0002 |

#### G8 EEE 节能以太网（12 项）
| 地址 | 域 | 寄存器 | 宽度 | 属性 | 功能描述 | 位段定义 |
|---|---|---|---|---|---|---|
| 0xA41A | SRAM/间接 | OCP_EEE_AR | — | 私有 | EEE 间接访问寄存器。FUN_ADDR 选择地址、FUN_DATA 选择数据窗口，用于 EEE 子寄存器间接读写。 | FUN_ADDR = 0x0000<br>FUN_DATA = 0x4000 |
| 0xA41C | SRAM/间接 | OCP_EEE_DATA | — | 私有 | EEE 间接访问数据寄存器，配合 OCP_EEE_AR 读写 EEE 参数。 | — |
| 0xA432 | SRAM/间接 | OCP_EEE_CFG | — | 私有 | EEE 配置。EEE10_EN 使能 10M EEE；CTAP_SHORT_EN 使能线缆抽头/短距检测。 | CTAP_SHORT_EN = 0x0040<br>EEE10_EN = 0x0010 |
| 0xA5C4 | SRAM/间接 | OCP_EEE_ABLE | — | 私有 | 本端 EEE 能力寄存器（支持的速率能力）。 | — |
| 0xA5D0 | SRAM/间接 | OCP_EEE_ADV | — | 私有 | EEE 通告(advertise)寄存器，自协商时通告 EEE 能力。 | — |
| 0xA5D2 | SRAM/间接 | OCP_EEE_LPABLE | — | 私有 | 链路伙伴 EEE 能力(link partner ability)寄存器。 | — |
| 0xA6D0 | SRAM/间接 | OCP_EEE_LPABLE2 | — | 私有 | 第二组链路伙伴 EEE 能力（高速率页）。 | — |
| 0xA6D4 | SRAM/间接 | OCP_EEE_ADV2 | — | 私有 | 第二组 EEE 通告（高速率页）。 | — |
| 0xA6EC | SRAM/间接 | OCP_EEE_ABLE2 | — | 私有 | 第二组本端 EEE 能力（高速率页）。 | — |
| 0xE040 | PLA(以太网) | PLA_EEE_CR | — | 公开 | EEE 控制。EEE_RX_EN/EEE_TX_EN 使能接收/发送节能。 | EEE_RX_EN = 0x0001<br>EEE_TX_EN = 0x0002 |
| 0xE04C | PLA(以太网) | PLA_EEE_TXTWSYS | word | 私有 | EEE TWSI/系统发送定时器。 | — |
| 0xE058 | PLA(以太网) | PLA_EEE_TXTWSYS_2P5G | word | 私有 | 2.5G 速率 EEE 发送定时器。 | — |

#### G9 USB/模拟 PHY、AFE 与 ADC（14 项）
| 地址 | 域 | 寄存器 | 宽度 | 属性 | 功能描述 | 位段定义 |
|---|---|---|---|---|---|---|
| 0xB41E | USB | USB_USB2PHY | — | 私有 | USB2.0 PHY 控制。USB2PHY_SUSPEND 挂起 PHY；USB2PHY_L1 进入 L1 低功耗。 | USB2PHY_SUSPEND = 0x0001<br>USB2PHY_L1 = 0x0002 |
| 0xB426 | USB | USB_SSPHYLINK1 | — | 私有 | SuperSpeed PHY 链路控制1。DELAY_PHY_PWR_CHG 延迟 PHY 电源切换以稳定。 | DELAY_PHY_PWR_CHG = BIT(1) |
| 0xB428 | USB | USB_SSPHYLINK2 | word | 私有 | SuperSpeed PHY 链路控制2。pwd_dn_scale_mask 设置掉电/下电比例参数。 | pwd_dn_scale_mask = 0x3ffe |
| 0xB460 | USB | USB_U2P3_CTRL | — | 私有 | USB2-PHY3/U2P3 电源控制。U2P3_ENABLE 使能该电源域；RX_DETECT8 接收器检测。 | U2P3_ENABLE = 0x0001<br>RX_DETECT8 = BIT(3) |
| 0xB808 | USB | USB_DEV_STAT | — | 公开 | USB 设备连接状态。STAT_SPEED_MASK 取当前 USB 速率：HIGH(高速)、FULL(全速)等。 | STAT_SPEED_MASK = 0x0006<br>STAT_SPEED_HIGH = 0x0000<br>STAT_SPEED_FULL = 0x0002 |
| 0xBC06 | SRAM/间接 | OCP_ADC_CFG | — | 私有 | ADC 模拟前端配置。ADC_EN 使能模数转换；CKADSEL_L 时钟/ADC 选择；EN_EMI_L 降低 EMI。 | CKADSEL_L = 0x0100<br>ADC_EN = 0x0080<br>EN_EMI_L = 0x0040 |
| 0xBCFC | SRAM/间接 | OCP_ADC_IOFFSET | — | 私有 | ADC 电流偏置偏移校准寄存器。 | — |
| 0xD388 | PLA(以太网) | PLA_UPHY_TIMER | word | 私有 | USB PHY 定时器。 | — |
| 0xD406 | USB | USB_USB_CTRL | — | 私有 | USB 控制。CDC_ECM_EN 使能 ECM；RX_AGG_DISABLE 禁聚合；RX_ZERO_EN；RX_HDR32_EN 32 位头；RX_END_TRANSFER_EN 结束传输。 | CDC_ECM_EN = BIT(3)<br>RX_AGG_DISABLE = 0x0010<br>RX_ZERO_EN = 0x0080<br>RX_HDR32_EN = BIT(10)<br>RX_END_TRANSFER_EN = BIT(11) |
| 0xD408 | USB | USB_PHY_CTRL | — | 私有 | USB PHY 控制寄存器。 | — |
| 0xD480 | USB | USB_UPHY3_MDCMDIO | dword | 私有 | USB PHY3 MDCMDIO 接口控制。 | — |
| 0xD490 | USB | USB_TOLERANCE | — | 私有 | 电气容差/信号补偿配置。 | — |
| 0xD824 | USB | USB_AFE_CTRL2 | — | 私有 | 模拟前端控制2。SEN_VAL_MASK 检测值；SEN_VAL_NORMAL 正常检测；SEL_RXIDLE 选择接收空闲。 | SEN_VAL_MASK = 0xf800<br>SEN_VAL_NORMAL = 0xa000<br>SEL_RXIDLE = 0x0100 |
| 0xD826 | USB | USB_UPHY_XTAL | — | 私有 | USB PHY/晶振控制。OOBS_POLLING 带外轮询。 | OOBS_POLLING = BIT(8) |

#### G10 数据聚合 / DMA / BMU（24 项）
| 地址 | 域 | 寄存器 | 宽度 | 属性 | 功能描述 | 位段定义 |
|---|---|---|---|---|---|---|
| 0xB464 | USB | USB_CSR_DUMMY1 | — | 私有 | CSR 测试/功能寄存器1。DYNAMIC_BURST 使能动态突发传输以提升总线效率。 | DYNAMIC_BURST = 0x0001 |
| 0xB466 | USB | USB_CSR_DUMMY2 | — | 私有 | CSR 测试/功能寄存器2。EP4_FULL_FC 使能端点满时流控。 | EP4_FULL_FC = 0x0001 |
| 0xCBF8 | USB | USB_CONNECT_TIMER | word | 私有 | 连接定时器。 | — |
| 0xCBFC | USB | USB_MSC_TIMER | word | 私有 | MSC(自动安装/大容量存储)定时器。 | — |
| 0xCFC0 | USB | USB_BURST_SIZE | word | 私有 | 突发传输尺寸配置。 | — |
| 0xCFEE | USB | USB_ECM_OPTION | — | 私有 | ECM 选项。BYPASS_MAC_RESET 旁路 MAC 复位。 | BYPASS_MAC_RESET = BIT(5) |
| 0xCFEF | USB | USB_CSTMR | byte | 私有 | 客户/定时器寄存器。FORCE_SUPER 强制 SuperSpeed。 | FORCE_SUPER = BIT(0) |
| 0xD1A0 | PLA(以太网) | PLA_BDC_CR | — | 私有 | BDC/批量控制。ALDPS_PROXY_MODE 节能代理模式。 | ALDPS_PROXY_MODE = 0x0001 |
| 0xD26B | USB | USB_ECM_OP | — | 私有 | ECM 操作。EN_ALL_SPEED 使能所有速率。 | EN_ALL_SPEED = BIT(0) |
| 0xD340 | USB | USB_FC_TIMER | word | 私有 | 流控(Flow Control)定时器。CTRL_TIMER_EN 使能定时，用于 pause/流控帧计时。 | CTRL_TIMER_EN = BIT(15) |
| 0xD40A | USB | USB_TX_AGG | byte | 私有 | 发送聚合控制。TX_AGG_MAX_THRESHOLD 聚合最大阈值。 | TX_AGG_MAX_THRESHOLD = 0x03 |
| 0xD40C | USB | USB_RX_BUF_TH | dword | 私有 | 接收缓冲阈值，按 USB 速率(SS/HS/慢)设置阈值与 B 参数。 | RX_THR_SUPPER = 0x0c350180<br>RX_THR_HIGH = 0x7a120180<br>RX_THR_SLOW = 0xffff0180<br>RX_THR_B = 0x00010001 |
| 0xD428 | USB | USB_USB_TIMER | — | 私有 | USB 定时器。 | — |
| 0xD42C | USB | USB_RX_EARLY_TIMEOUT | word | 私有 | 接收提前超时/合并(coalesce)定时，按速率设置等待时间。 | COALESCE_SUPER = 85000U<br>COALESCE_HIGH = 250000U<br>COALESCE_SLOW = 524280U |
| 0xD42E | USB | USB_RX_EARLY_SIZE | word | 私有 | 接收提前尺寸阈值。 | — |
| 0xD432 | USB | USB_RX_EXTRA_AGGR_TMR | word | 私有 | 额外接收聚合定时器。 | — |
| 0xD434 | USB | USB_TX_DMA | dword | 私有 | 发送 DMA 控制。TEST_MODE_DISABLE 退出测试模式；TX_SIZE_ADJUST1 发送尺寸调整。 | TEST_MODE_DISABLE = 0x00000001<br>TX_SIZE_ADJUST1 = 0x00000100 |
| 0xD437 | USB | USB_UPT_RXDMA_OWN | byte | 私有 | USB 接收 DMA 归属。OWN_UPDATE/OWN_CLEAR 更新/清除归属位。 | OWN_UPDATE = BIT(0)<br>OWN_CLEAR = BIT(1) |
| 0xD4B0 | USB | USB_BMU_RESET | — | 私有 | 缓冲管理单元复位。BMU_RESET_EP_IN/OUT 复位输入/输出端点。 | BMU_RESET_EP_IN = 0x01<br>BMU_RESET_EP_OUT = 0x02 |
| 0xD4B4 | USB | USB_BMU_CONFIG | — | 私有 | BMU 配置。ACT_ODMA 激活输出 DMA。 | ACT_ODMA = BIT(1) |
| 0xD4EE | USB | USB_RX_AGGR_NUM | — | 私有 | 接收聚合数量。RX_AGGR_NUM_MASK 最大聚合帧数。 | RX_AGGR_NUM_MASK = 0x1ff |
| 0xD5D6 | USB | USB_ADV_ADDR | word | 私有 | 高级命令地址寄存器。 | — |
| 0xD5D8 | USB | USB_ADV_DATA | dword | 私有 | 高级命令数据寄存器。 | — |
| 0xD5DC | USB | USB_ADV_CMD | word | 私有 | 高级命令。ADV_CMD_BUSY/WR 忙与写；ADV_CMD_BMU/IP 选择 BMU/IP 目标。 | ADV_CMD_BUSY = BIT(0)<br>ADV_CMD_WR = BIT(1)<br>ADV_CMD_BMU = 0<br>ADV_CMD_IP = BIT(2) |

#### G11 固件版本与控制（9 项）
| 地址 | 域 | 寄存器 | 宽度 | 属性 | 功能描述 | 位段定义 |
|---|---|---|---|---|---|---|
| 0x801E | SRAM/间接 | SRAM_GPHY_FW_VER | — | 私有 | 千兆/2.5G PHY 内部 SRAM 固件(ramcode)版本号，驱动据此判断是否需要下发更新补丁。 | — |
| 0xCD54 | USB | USB_OUTER_FW_VER | — | 私有 | 外部(outer)固件版本号。 | — |
| 0xCFCA | USB | USB_FW_FIX_EN0 | — | 私有 | 固件修复使能0。FW_FIX_SUSPEND 挂起相关修复。 | FW_FIX_SUSPEND = BIT(14) |
| 0xCFCC | USB | USB_FW_FIX_EN1 | — | 私有 | 固件修复使能1。FW_IP_RESET_EN IP 复位修复。 | FW_IP_RESET_EN = BIT(9) |
| 0xCFD6 | USB | USB_FW_PLA_VER | byte/word | 私有 | PLA 域固件版本。 | — |
| 0xCFD7 | USB | USB_FW_USB_VER | byte | 私有 | USB 域固件版本。 | — |
| 0xD334 | USB | USB_FW_CTRL | — | 私有 | 固件控制。AUTO_SPEEDUP 自动加速；FLOW_CTRL_PATCH_OPT/2 流控补丁选项。 | FLOW_CTRL_PATCH_OPT = BIT(1)<br>AUTO_SPEEDUP = BIT(3)<br>FLOW_CTRL_PATCH_2 = BIT(8) |
| 0xD3CC | USB | USB_OUTSIDE_FW_VER | — | 私有 | 外部/外部加载固件版本。 | — |
| 0xD4E8 | USB | USB_FW_TASK | — | 私有 | 固件任务控制。FC_PATCH_TASK 流控补丁任务。 | FC_PATCH_TASK = BIT(1) |

#### G12 eFuse（3 项）
| 地址 | 域 | 寄存器 | 宽度 | 属性 | 功能描述 | 位段定义 |
|---|---|---|---|---|---|---|
| 0xCFDB | USB | USB_EFUSE | byte | 私有 | USB 侧 eFuse 控制。PASS_THRU_MASK 直通掩码。 | PASS_THRU_MASK = BIT(0) |
| 0xDD00 | PLA(以太网) | PLA_EFUSE_DATA | word | 私有 | eFuse 数据寄存器。 | — |
| 0xDD02 | PLA(以太网) | PLA_EFUSE_CMD | word | 私有 | eFuse 命令。EFUSE_READ_CMD 读命令；EFUSE_DATA_BIT16 第16位。 | EFUSE_READ_CMD = BIT(15)<br>EFUSE_DATA_BIT16 = BIT(7) |

#### G13 LED 控制（2 项）
| 地址 | 域 | 寄存器 | 宽度 | 属性 | 功能描述 | 位段定义 |
|---|---|---|---|---|---|---|
| 0xDD90 | PLA(以太网) | PLA_LEDSEL | — | 公开 | LED 选择寄存器(0xDD90)，配置各 LED 引脚的链路/活动/速率动作。 | — |
| 0xDD92 | PLA(以太网) | PLA_LED_FEATURE | — | 私有 | LED 功能/模式控制，LED_MODE_MASK 选择 LED 模式。 | LED_MODE_MASK = 0x0700 |

#### G14 隐藏调试：断点 / MACDBG（30 项）
| 地址 | 域 | 寄存器 | 宽度 | 属性 | 功能描述 | 位段定义 |
|---|---|---|---|---|---|---|
| 0xD38C | PLA(以太网) | PLA_MACDBG_PRE | word | 隐藏 | MAC 调试(前置)。DEBUG_OE 调试输出使能；DEBUG_LTSSM 选择 LTSSM 调试信号。 | DEBUG_OE = BIT(0)<br>DEBUG_LTSSM = 0x0082 |
| 0xD38E | PLA(以太网) | PLA_MACDBG_POST | word | 隐藏 | MAC 调试(后置)，同上，用于内部状态机 LTSSM 观测。 | DEBUG_OE = BIT(0)<br>DEBUG_LTSSM = 0x0082 |
| 0xFC26 | PLA(以太网) | PLA_BP_BA | word | 隐藏 | 8051 断点基址(Break Point Base)，配合 BP0~15 设置断点地址。 | — |
| 0xFC28 | PLA(以太网) | PLA_BP_0 | word | 隐藏 | 断点0 地址寄存器。 | — |
| 0xFC2A | PLA(以太网) | PLA_BP_1 | word | 隐藏 | 断点1 地址寄存器。 | — |
| 0xFC2C | PLA(以太网) | PLA_BP_2 | word | 隐藏 | 断点2 地址寄存器。 | — |
| 0xFC2E | PLA(以太网) | PLA_BP_3 | word | 隐藏 | 断点3 地址寄存器。 | — |
| 0xFC30 | PLA(以太网) | PLA_BP_4 | word | 隐藏 | 断点4 地址寄存器。 | — |
| 0xFC32 | PLA(以太网) | PLA_BP_5 | word | 隐藏 | 断点5 地址寄存器。 | — |
| 0xFC34 | PLA(以太网) | PLA_BP_6 | word | 隐藏 | 断点6 地址寄存器。 | — |
| 0xFC36 | PLA(以太网) | PLA_BP_7 | word | 隐藏 | 断点7 地址寄存器。 | — |
| 0xFC38 | PLA(以太网) | PLA_BP_EN | byte/word | 隐藏 | 断点使能寄存器，开启断点匹配。 | — |
| 0xFC38 | PLA(以太网) | PLA_BP_8 | word | 隐藏 | 断点8 地址寄存器。 | — |
| 0xFC38 | USB | USB_BP_8 | word | 隐藏 | USB 域断点8。 | — |
| 0xFC3A | PLA(以太网) | PLA_BP_9 | word | 隐藏 | 断点9 地址寄存器。 | — |
| 0xFC3A | USB | USB_BP_9 | word | 隐藏 | USB 域断点9。 | — |
| 0xFC3C | PLA(以太网) | PLA_BP_10 | word | 隐藏 | 断点10 地址寄存器。 | — |
| 0xFC3C | USB | USB_BP_10 | word | 隐藏 | USB 域断点10。 | — |
| 0xFC3E | PLA(以太网) | PLA_BP_11 | word | 隐藏 | 断点11 地址寄存器。 | — |
| 0xFC3E | USB | USB_BP_11 | word | 隐藏 | USB 域断点11。 | — |
| 0xFC40 | PLA(以太网) | PLA_BP_12 | word | 隐藏 | 断点12 地址寄存器。 | — |
| 0xFC40 | USB | USB_BP_12 | word | 隐藏 | USB 域断点12。 | — |
| 0xFC42 | PLA(以太网) | PLA_BP_13 | word | 隐藏 | 断点13 地址寄存器。 | — |
| 0xFC42 | USB | USB_BP_13 | word | 隐藏 | USB 域断点13。 | — |
| 0xFC44 | PLA(以太网) | PLA_BP_14 | word | 隐藏 | 断点14 地址寄存器。 | — |
| 0xFC44 | USB | USB_BP_14 | word | 隐藏 | USB 域断点14。 | — |
| 0xFC46 | PLA(以太网) | PLA_BP_15 | word | 隐藏 | 断点15 地址寄存器。 | — |
| 0xFC46 | USB | USB_BP_15 | word | 隐藏 | USB 域断点15。 | — |
| 0xFC48 | PLA(以太网) | PLA_BP2_EN | word | 隐藏 | 第二组断点使能。 | — |
| 0xFC48 | USB | USB_BP2_EN | word | 隐藏 | USB 域第二组断点使能。 | — |

#### G15 SRAM 模拟与绿色以太网（5 项）
| 地址 | 域 | 寄存器 | 宽度 | 属性 | 功能描述 | 位段定义 |
|---|---|---|---|---|---|---|
| 0x8011 | SRAM/间接 | SRAM_GREEN_CFG | — | 私有 | 绿色以太网配置。GREEN_ETH_EN 使能 Green Ethernet；R_TUNE_EN 使能发送幅度/电阻自动调谐，配合线缆长度动态降功耗。 | GREEN_ETH_EN = BIT(15)<br>R_TUNE_EN = BIT(11) |
| 0x8012 | SRAM/间接 | SRAM_LPF_CFG | — | 私有 | 低功耗功能(LPF)配置。LPF_AUTO_TUNE 使能低通滤波器/模拟参数自动调谐。 | LPF_AUTO_TUNE = 0x8000 |
| 0x8080 | SRAM/间接 | SRAM_10M_AMP1 | — | 私有 | 10M 发送幅度/偏置配置1，GDAC_IB_UPALL 调整千兆 DAC 上拉偏置电流。 | GDAC_IB_UPALL = 0x0008 |
| 0x8082 | SRAM/间接 | SRAM_10M_AMP2 | — | 私有 | 10M 发送幅度配置2，AMP_DN 调整下拉幅度，用于波形/EMI 调校。 | AMP_DN = 0x0200 |
| 0x8084 | SRAM/间接 | SRAM_IMPEDANCE | — | 私有 | 驱动阻抗配置，RX_DRIVING_MASK 设定接收/驱动阻抗，影响回波与匹配。 | RX_DRIVING_MASK = 0x6000 |

#### G16 常量 / 特殊（非寄存器）（3 项）
| 地址 | 域 | 寄存器 | 宽度 | 属性 | 功能描述 | 位段定义 |
|---|---|---|---|---|---|---|
| 0xA387 | 其他 | DEVICE_ID_THINKPAD_USB_C_DOCK_GEN2 | — | 常量 | Lenovo ThinkPad USB-C Dock Gen2 坞站设备标识常量，用于识别特定 OEM 坞站，非寄存器。 | — |
| 0xB82E | SRAM/间接 | SRAM_PHY_LOCK | — | 常量 | 该宏在驱动中归并了 PHY 锁、收发描述符数量、缓冲尺寸、控制请求码、字节使能等一组常量，非单一寄存器。 | PHY_PATCH_LOCK = 0x0001<br>RTL8152_MAX_TX = 4<br>RTL8152_MAX_RX = 10<br>INTBUFSIZE = 2<br>RTL8152_RX_MAX_PENDING = 4096<br>RTL8152_RXFG_HEADSZ = 256<br>RTL8152_TXFG_HEADSZ = 256<br>INTR_LINK = 0x0004<br>RTL8152_REQT_READ = 0xc0<br>RTL8152_REQT_WRITE = 0x40<br>RTL8152_REQ_GET_REGS = 0x05<br>RTL8152_REQ_SET_REGS = 0x05<br>BYTE_EN_DWORD = 0xff<br>BYTE_EN_WORD = 0x33<br>BYTE_EN_BYTE = 0x11<br>BYTE_EN_SIX_BYTES = 0x3f<br>BYTE_EN_START_MASK = 0x0f<br>BYTE_EN_END_MASK = 0xf0<br>RTL8152_RMS = (VLAN_ETH_FRAME_LEN + ETH_FCS_LEN)<br>RTL8153_RMS = RTL8153_MAX_PACKET<br>RTL8152_TX_TIMEOUT = (5 * HZ)<br>RTL_MAX_SG_NUM = (MAX_SKB_FRAGS + 1) |
| 0xFFFE0000 | 其他 | RX_LEN_MASK_2 | — | 常量 | 接收长度掩码常量(32 位)，用于解析接收描述符中的帧长度字段，非 OCP 寄存器。 | — |

### 三、内部 PHY 寄存器（交叉参考 RTL8201/8211/8125B）

内部 PHY 是片内模块、固定 MDIO 地址 32，无独立型号；其寄存器体系与独立的 RTL8211（千兆）/RTL8201（百兆）同源，2.5G 以上 tgphy 与 RTL8125B 同源。主机有三条访问通道：

| 通道 | 访问机制 | 范围 |
|---|---|---|
| 标准 MDIO（Clause 22） | OCP_BASE_MII=0xA400，PHY 寄存器 reg 映射到 OCP 地址 0xA400+reg×2；经 r8152_mdio_read/write | IEEE 802.3 标准寄存器 0x00~0x0F，通用，与 RTL8201/8211 完全一致 |
| GPHY 厂商私有（千兆/百兆） | 地址高 4 位写 PLA_OCP_GPHY_BASE 选页，低 12 位映射到 0xB000 窗口；经 r8152_phy_read/write | Realtek 私有寄存器 0xA4xx~0xB8xx，含 PHY patch、EEE、ADC、SRAM、电源 |
| tgphy（2.5G/5G/10G） | USB_TGPHY_ADDR=0xD630 / DATA=0xD632 / CMD=0xD634（BUSY=bit0,WR=bit1）；经 rtl_tgphy_access | 16 位地址间接访问，Clause45/MMD 风格，与 RTL8125B/8153 万兆 PHY 同源，r8156/57/59 使用 |

#### 3.1 标准 Clause 22 MDIO 寄存器（0x00~0x0F）
| Reg | 名称 | OCP 映射 | 属性 | 功能 | 位段 |
|---|---|---|---|---|---|
| 0x00 | BMCR | 0xA400 | 公开 | 基本模式控制寄存器 | RESET=0x8000 软复位；LOOPBACK=0x4000 环回；SPEED_SEL_LSB=0x2000；AN_EN=0x1000 自协商使能；POWER_DOWN=0x0800；ISOLATE=0x0400；RESTART_AN=0x0200 重启自协商；DUPLEX=0x0100 全双工；COL_TEST=0x0080；SPEED_SEL_MSB=0x0040 |
| 0x01 | BMSR | 0xA402 | 公开 | 基本模式状态寄存器 | 100BASE_T4=0x8000；100TX_FDX=0x4000；100TX_HDX=0x2000；10T_FDX=0x1000；10T_HDX=0x0800；EXTENDED_STATUS=0x0100；MF_PREAMBLE_SUPP=0x0040；AN_COMPLETE=0x0020；REMOTE_FAULT=0x0010；AN_ABLE=0x0008；LINK_STATUS=0x0004（低有效，读即清）；JABBER_DETECT=0x0002；EXTENDED_CAP=0x0001 |
| 0x02 | PHYID1 | 0xA404 | 公开 | PHY 标识符高 16 位（OUI 高段） | Realtek OUI 0x000732 的高位 |
| 0x03 | PHYID2 | 0xA406 | 公开 | PHY 标识符低 16 位（OUI 低段+型号+修订） | OUI 低 6 位 + 型号编号 + revision |
| 0x04 | ANAR | 0xA408 | 公开 | 自协商通告（本端能力） | NEXT_PAGE=0x8000；REMOTE_FAULT=0x2000；ASYMMETRIC_PAUSE=0x0800；PAUSE=0x0400；100TX_FDX=0x0100；100TX_HDX=0x0080；10T_FDX=0x0040；10T_HDX=0x0020；SELECTOR=0x001F（00001=802.3） |
| 0x05 | ANLPAR | 0xA40A | 公开 | 自协商链路伙伴能力（对端） | 位定义同 ANAR；另含对端 NEXT_PAGE、流控、各速率双工能力 |
| 0x06 | ANER | 0xA40C | 公开 | 自协商扩展 | PARALLEL_DETECT_FAULT=0x0010；LINK_PARTNER_NP_ABLE=0x0008；LOCAL_NP_ABLE=0x0004；NP_RECEIVED=0x0002；LINK_PARTNER_AN_ABLE=0x0001 |
| 0x07 | ANNPTR | 0xA40E | 公开 | 自协商下一页发送寄存器 | NEXT_PAGE=0x8000；MSG_PAGE=0x2000；ACK2=0x0008；TOGGLE=0x0001；消息/数据码 0x07FF |
| 0x08 | ANNPRR | 0xA410 | 公开 | 自协商下一页接收寄存器 | 接收对端下一页，位定义同 ANNPTR |
| 0x09 | GBCR | 0xA412 | 公开 | 1000Base-T 控制 | TEST_MODE=0xE000；MASTER_SLAVE_MANUAL_EN=0x1000；MASTER_SLAVE_CONFIG=0x0800（1=Master）；PORT_TYPE=0x0400（1=DTE）；ADV_1000_FDX=0x0200；ADV_1000_HDX=0x0100 |
| 0x0A | GBSR | 0xA414 | 公开 | 1000Base-T 状态 | MASTER_SLAVE_FAULT=0x8000；MASTER_SLAVE_RESULT=0x4000；LOCAL_RX_STATUS=0x2000；REMOTE_RX_STATUS=0x1000；LINK_PARTNER_1000FDX=0x0800；LINK_PARTNER_1000HDX=0x0400；IDLE_ERROR_CNT=0x00FF |
| 0x0B | — | 0xA416 | — | 保留 | — |
| 0x0C | — | 0xA418 | — | 保留 | — |
| 0x0D | MACR | 0xA41A | 公开 | MMD 访问控制寄存器（Clause 22 间接访问 MMD） | MMD_FUNC=0xC000（00=地址；01=数据；10/11=保留）；DEVAD=0x001F 选择 MMD 设备号 |
| 0x0E | MAADR | 0xA41C | 公开 | MMD 访问地址/数据寄存器 | 配合 MACR 间接读写 Clause 45 MMD 寄存器 |
| 0x0F | GBESR | 0xA41E | 公开 | 千兆扩展状态 | 1000BASE_X_FDX=0x8000；1000BASE_X_HDX=0x4000；1000BASE_T_FDX=0x2000；1000BASE_T_HDX=0x1000 |

#### 3.2 Realtek 厂商扩展寄存器（0x10~0x1F）
| Reg | 名称 | OCP 映射 | 属性 | 功能 | 位段 |
|---|---|---|---|---|---|
| 0x10 | PCR | 0xA420 | 私有 | PHY 特定控制（8211B/C） | ASSERT_CRS=0x0800；FORCE_LINK=0x0400；MDI_MASK=0x0060；MDIX_AUTO=0x0040；MDIX_MANUAL=0x0020；CLK125_DIS=0x0010；JABBER_DIS=0x0001 |
| 0x11 | SSR | 0xA422 | 私有 | PHY 特定状态（8211B/C） | SPEED_MASK=0xC000（1000=0x8000,100=0x4000）；FDX=0x2000；PAGE_RCVD=0x1000；RESOLVED=0x0800；LINK=0x0400；MDI_XOVER=0x0040；ALDPS=0x0008；JABBER=0x0001 |
| 0x12 | INER | 0xA424 | 私有 | 中断使能 | 各 PHY 事件中断屏蔽（链路、速率、AN、故障等） |
| 0x13 | INSR | 0xA426 | 私有 | 中断状态 | 对应 INER 的中断标志，写 1 清除 |
| 0x18 | PHYCR1 | 0xA430 | 私有 | PHY 特定控制 1（8211F） | MDI_MM=0x0200 MDI/MDIX 手动模式；MDI_MODE=0x0100（0=MDIX,1=MDI）；ALDPS_EN=0x0004 链路掉电节能 |
| 0x19 | PHYCR2 | 0xA432 | 私有 | PHY 特定控制 2（8211F） | TX 驱动、阻抗、断电相关厂商控制 |
| 0x1A | PHYSR | 0xA434 | 私有 | PHY 特定状态（8211F） | SPEED_MASK=0x0030（1000=0x0020,100=0x0010）；FDX=0x0008；LINK=0x0004；MDI=0x0002；JABBER=0x0001 |
| 0x1F | EPAGSR | 0xA43E | 私有 | 扩展页选择寄存器 | 写入扩展页号后，0x00~0x1E 寄存器映射到该页；常见页：0xA42 中断、0xA43 控制、0xA4A、0xA6D（EEE/2.5G 影子） |

#### 3.3 Clause 45 MMD 设备（tgphy / RTL8125B 风格，经 MACR/MAADR 或 TGPHY 间接）
| 设备号 | 模块 | 内容 |
|---|---|---|
| 1 | PMAPMA | 物理介质连接/物理介质关联，收发模拟、DAC、驱动 |
| 3 | PCS | 物理编码子层，链路状态、EEE 能力（0x14） |
| 7 | AN | 自协商，EEE 通告 0x3C/0x3D、多速率 AN |
| 30 | VS1 | 厂商私有 1，Realtek DSP/ramcode/调试 |
| 31 | VS2 | 厂商私有 2，隐藏校准与测试寄存器 |

> 扩展页（EPAGSR 0x1F 选页）与 MMD 30/31 厂商私有空间包含大量未公开的 DSP 校准、ramcode、隐藏测试寄存器；驱动通过 PHY patch 数组批量写入，不逐位公开。这些即“隐藏/私有”部分的主要来源。

### 四、Linux 下操作示例

#### 1. 最常用：ethtool / ip（无需写代码）

```bash
# 查看链路、速率、双工、PHY 统计
ip link show enx00e04cxxxx
ethtool enx00e04cxxxx
ethtool -i enx00e04cxxxx          # 驱动/版本/总线
ethtool -S enx00e04cxxxx          # PHY/驱动统计计数器
ethtool -e enx00e04cxxxx          # 读 EEPROM/OTP（驱动支持时）
ethtool -g/-G enx00e04cxxxx       # 查看/设置 ring
ethtool -k/-K enx00e04cxxxx       # 查看/设置 offload（checksum/TSO/VLAN）

# 运行时改 MAC（写 PLA_IDR，掉电后 OTP 默认仍在）
sudo ip link set enx00e04cxxxx down
sudo ip link set enx00e04cxxxx address 00:e0:4c:11:22:33
sudo ip link set enx00e04cxxxx up
```

#### 2. 嵌入式：设备树指定 MAC（驱动第一优先级读取）

```dts
&usbhost {
    rtl8153: ethernet@1 {
        compatible = "realtek,rtl8153";
        reg = <1>;
        local-mac-address = [00 e0 4c 11 22 33];
    };
};
```

#### 3. 用户态直接访问寄存器：pyusb（vendor 控制传输）

核心是 EP0 控制传输：`bmRequestType=0xC0(读)/0x40(写)`，`bRequest=0x05`，
`wValue=寄存器地址`，`wIndex=MCU类型 | 字节使能`。

```python
# pip install pyusb
import usb.core, usb.util

VID, PID = 0x0bda, 0x8153            # 按实际 PID
dev = usb.core.find(idVendor=VID, idProduct=PID)
assert dev is not None

MCU_PLA, MCU_USB = 0x0100, 0x0000
BE_DWORD, BE_SIX = 0xff, 0x3f
REQ_REGS = 0x05

def ocp_read(addr, mcu, byte_en, length):
    return dev.ctrl_transfer(
        0xC0, REQ_REGS, addr, mcu | byte_en, length)   # IN, vendor

def ocp_write(addr, mcu, byte_en, data):
    return dev.ctrl_transfer(
        0x40, REQ_REGS, addr, mcu | byte_en, data)     # OUT, vendor

# 读 MAC（PLA_IDR=0xC000，读 8 字节，低 6 字节有效）
raw = ocp_read(0xC000, MCU_PLA, BE_SIX, 8)
print("MAC =", ":".join(f"{b:02x}" for b in raw[:6]))

# 读 USB 设备状态（USB_DEV_STAT=0xB808，USB 域，dword）
st = ocp_read(0xB808, MCU_USB, BE_DWORD, 4)
print("DEV_STAT = 0x%02x" % st[0])
```

> 注意：标准驱动(r8152)已绑定设备时，用户态再发 vendor 请求可能与驱动冲突；
> 调试可先 `sudo unbind` 驱动，或在自有固件/无驱动状态下进行。地址必须 4 字节对齐。

#### 4. 用户态 C 版：libusb

```c
#include <libusb-1.0/libusb.h>
int main(void) {
    libusb_init(NULL);
    libusb_device_handle *h = libusb_open_device_with_vid_pid(
        NULL, 0x0bda, 0x8153);
    unsigned char buf[8] = {0};
    int transferred;
    /* 读 PLA_IDR：IN(0xC0), req=0x05, val=0xC000, index=0x0100|0x3f */
    libusb_control_transfer(h, 0xC0, 0x05, 0xC000,
        0x0100 | 0x3f, buf, 8, 1000);
    return 0;
}
```
编译：`gcc t.c $(pkg-config --cflags --libs libusb-1.0)`

#### 5. 内核驱动内：r8152 提供的 OCP 接口（写内核模块时）

```c
/* 单字节/16位/32位读写，type 取 MCU_TYPE_PLA / MCU_TYPE_USB */
int ocp_read_byte (struct r8152 *tp, u16 type, u16 addr, u8 *data);
int ocp_read_word (struct r8152 *tp, u16 type, u16 addr, u16 *data);
int ocp_read_dword(struct r8152 *tp, u16 type, u16 addr, u32 *data);
int ocp_write_byte (struct r8152 *tp, u16 type, u16 addr, u8 data);
int ocp_write_word (struct r8152 *tp, u16 type, u16 addr, u16 data);
int ocp_write_dword(struct r8152 *tp, u16 type, u16 addr, u32 data);

/* 位操作便捷宏 */
ocp_word_set_bits(tp, MCU_TYPE_PLA, PLA_RCR, RCR_APM);
ocp_dword_clr_bits(tp, MCU_TYPE_USB, USB_LPM_CONFIG, LPM_U1U2_EN);

/* PHY 访问：标准 MDIO（OCP_BASE_MII 映射）/ 厂商私有 / tgphy */
r8152_mdio_read(tp, MII_BMCR);
r8152_phy_read(tp, 0x????);     /* 经 PLA_OCP_GPHY_BASE 选页 */
rtl_tgphy_access(tp, addr, &v, false);
```

#### 6. PHY 调试工具的注意点

- 内部 PHY 是**片内模块、固定地址 32**，不挂在 Linux 外部 `mii_bus` 上，
  所以 `mdio-tools`/`phytool` 通常**枚举不到**它；
- 要直接读写 PHY 寄存器，需走上面的 **vendor 控制传输**（PLA_PHYAR 或 GPHY 间接窗口），
  或使用驱动提供的 `ethtool` 统计/EEPROM 接口。

---

# 第五篇　深度技术手册：寄存器 / 控制接口 / RTCT / 微码

## RTL815x 深度技术手册：寄存器 / 控制接口 / RTCT / 微码

> 来源：Realtek 官方 Linux r8152 v2.22.1（195 个 OCP 寄存器、338 个间接访问点）、RTL8221B/8211/8201/8125 资料、原厂 DAL 源码与数据手册。
> 属性：**公开**=手册可见；**私有**=厂商寄存器；**隐藏**=调试/断点；**常量**=非可寻址。每个寄存器均含详细说明与操作举例。

### 一、主机控制接口（USB Vendor 控制传输）

| 字段 | 值 | 说明 |
|---|---|---|
| bmRequestType | 0xC0 / 0x40 | 0xC0=读(设备→主机)，0x40=写(主机→设备)，vendor 类型 |
| bRequest | 0x05 | Realtek 寄存器访问（GET/SET_REGS 均 0x05） |
| wValue | 寄存器地址 | 16 位 OCP 地址，4 字节对齐 |
| wIndex 高字节 | MCU_TYPE | 0x0100=PLA 以太网域，0x0000=USB 域 |
| wIndex 低字节 | byte_en | 字节使能，选择有效字节 |
| 数据阶段 | buffer | 分块上限：读 64B、写 512B |
| BYTE_EN_DWORD | 0xFF | 整 32 位 |
| BYTE_EN_WORD | 0x33 | 两个 16 位 word |
| BYTE_EN_BYTE | 0x11 | 单字节 |
| BYTE_EN_SIX_BYTES | 0x3F | 6 字节（MAC 地址） |

#### USB 端点

| 端点 | 类型 | 方向 | 用途 |
|---|---|---|---|
| EP0 | Control | 双向 | 枚举 + OCP 寄存器读写 |
| EP1 | Bulk-IN | 设备→主机 | 以太网接收，最大包 1024B |
| EP2 | Bulk-OUT | 主机→设备 | 以太网发送 |
| EP3 | Interrupt-IN | 设备→主机 | 链路/ALDPS/EEE/速率/双工/流控 |

### 二、寄存器访问机制（直接 OCP + 两个间接窗口）

主机对芯片的全部寄存器访问分两层：

1. **直接 OCP 寄存器**：地址 0x8000~0xFFFF，经 EP0 控制传输一次读/写，分 PLA 与 USB 两个地址空间。
2. **间接窗口（SRAM）**：PHY DSP 的内部寄存器/微码不直接编址，通过两对索引-数据窗口访问：

| 窗口 | 索引寄存器 | 数据寄存器 | 用途 |
|---|---|---|---|
| SRAM | OCP_SRAM_ADDR=0xA436 | OCP_SRAM_DATA=0xA438 | PHY DSP 微码/参数/RTCT/温度，主入口 |
| SRAM2 | OCP_SRAM2_ADDR=0xB87C | OCP_SRAM2_DATA=0xB87E | 第二组 PHY 私有寄存器 |

访问时序：先写索引寄存器=目标地址，再读/写数据寄存器；连续访问同一索引时只需反复写数据。

### 三、OCP 寄存器逐项详解（195 项，含位段与举例）

#### G1 启动与带外(OOB)握手（4 项）

##### `0xD38A` PLA_SUSPEND_FLAG　[私有]

- **域**：PLA(以太网)　**访问宽度**：dword　**属性**：私有
- **功能**：挂起标志。LINK_CHG_EVENT 链路变化事件。

| 位段 | 值 |
|---|---|
| LINK_CHG_EVENT | BIT(0) |

**操作举例**

```python
# 读 PLA_SUSPEND_FLAG @ 0xD38A（PLA(以太网)，dword 访问）
raw = ocp_read(0xD38A, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 LINK_CHG_EVENT（读-改-写，保持其余位不变）
ocp_write(0xD38A, MCU_PLA, BE_DWORD, val | LINK_CHG_EVENT)
```

##### `0xD38C` PLA_INDICATE_FALG　[私有]

- **域**：PLA(以太网)　**访问宽度**：dword　**属性**：私有
- **功能**：状态指示标志。UPCOMING_RUNTIME_D3 即将进入 D3；PREBOOT_OPTION 预启动选项。

| 位段 | 值 |
|---|---|
| UPCOMING_RUNTIME_D3 | BIT(0) |
| PREBOOT_OPTION | BIT(1) |

**操作举例**

```python
# 读 PLA_INDICATE_FALG @ 0xD38C（PLA(以太网)，dword 访问）
raw = ocp_read(0xD38C, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 UPCOMING_RUNTIME_D3（读-改-写，保持其余位不变）
ocp_write(0xD38C, MCU_PLA, BE_DWORD, val | UPCOMING_RUNTIME_D3)
```

##### `0xE004` PLA_BOOT_CTRL　[公开]

- **域**：PLA(以太网)　**访问宽度**：word　**属性**：公开
- **功能**：启动控制。AUTOLOAD_DONE 指示片内固件/配置自动加载完成。

| 位段 | 值 |
|---|---|
| AUTOLOAD_DONE | 0x0002 |

**操作举例**

```python
# 读 PLA_BOOT_CTRL @ 0xE004（PLA(以太网)，word 访问）
raw = ocp_read(0xE004, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 置位 AUTOLOAD_DONE（读-改-写，保持其余位不变）
ocp_write(0xE004, MCU_PLA, BE_WORD, val | AUTOLOAD_DONE)
```

##### `0xE84F` PLA_OOB_CTRL　[私有]

- **域**：PLA(以太网)　**访问宽度**：byte　**属性**：私有
- **功能**：带外(Out-Of-Band)控制。NOW_IS_OOB 当前带外；LINK_LIST_READY 链表就绪；DIS_MCU_CLROOB；TX/RXFIFO_EMPTY 空标志。

| 位段 | 值 |
|---|---|
| NOW_IS_OOB | 0x80 |
| TXFIFO_EMPTY | 0x20 |
| RXFIFO_EMPTY | 0x10 |
| LINK_LIST_READY | 0x02 |
| DIS_MCU_CLROOB | 0x01 |
| FIFO_EMPTY | (TXFIFO_EMPTY | RXFIFO_EMPTY) |

**操作举例**

```python
# 读 PLA_OOB_CTRL @ 0xE84F（PLA(以太网)，byte 访问）
raw = ocp_read(0xE84F, MCU_PLA, BE_BYTE, 1)
val = raw[0]
# 置位 NOW_IS_OOB（读-改-写，保持其余位不变）
ocp_write(0xE84F, MCU_PLA, BE_BYTE, val | NOW_IS_OOB)
```

#### G2 MAC 核心寄存器（20 项）

##### `0xC000` PLA_IDR　[公开]

- **域**：PLA(以太网)　**访问宽度**：dword　**属性**：公开
- **功能**：Individual/MAC 地址寄存器(6 字节)，当前生效的 MAC 地址，可读写。

**操作举例**

```python
# 读 PLA_IDR @ 0xC000（PLA(以太网)，dword 访问）
raw = ocp_read(0xC000, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 写回（PUB）
ocp_write(0xC000, MCU_PLA, BE_DWORD, val)
```

##### `0xC010` PLA_RCR　[公开]

- **域**：PLA(以太网)　**访问宽度**：dword　**属性**：公开
- **功能**：接收配置寄存器。AAP 接收所有物理地址；APM 物理多播；AM 多播；AB 广播；SLOT_EN 使能时隙。

| 位段 | 值 |
|---|---|
| RCR_AAP | 0x00000001 |
| RCR_APM | 0x00000002 |
| RCR_AM | 0x00000004 |
| RCR_AB | 0x00000008 |
| RCR_ACPT_ALL | (RCR_AAP | RCR_APM | RCR_AM | RCR_AB) |
| SLOT_EN | BIT(11) |

**操作举例**

```python
# 读 PLA_RCR @ 0xC010（PLA(以太网)，dword 访问）
raw = ocp_read(0xC010, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 RCR_AAP（读-改-写，保持其余位不变）
ocp_write(0xC010, MCU_PLA, BE_DWORD, val | RCR_AAP)
```

##### `0xC012` PLA_RCR1　[私有]

- **域**：PLA(以太网)　**访问宽度**：dword　**属性**：私有
- **功能**：接收配置扩展1。INNER_VLAN/OUTER_VLAN 控制内/外层 VLAN 过滤。

| 位段 | 值 |
|---|---|
| OUTER_VLAN | BIT(7) |
| INNER_VLAN | BIT(6) |

**操作举例**

```python
# 读 PLA_RCR1 @ 0xC012（PLA(以太网)，dword 访问）
raw = ocp_read(0xC012, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 OUTER_VLAN（读-改-写，保持其余位不变）
ocp_write(0xC012, MCU_PLA, BE_DWORD, val | OUTER_VLAN)
```

##### `0xC016` PLA_RMS　[公开]

- **域**：PLA(以太网)　**访问宽度**：word　**属性**：公开
- **功能**：接收最大帧长度(Rx Max Size)，限制单帧最大字节数。

**操作举例**

```python
# 读 PLA_RMS @ 0xC016（PLA(以太网)，word 访问）
raw = ocp_read(0xC016, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 写回（PUB）
ocp_write(0xC016, MCU_PLA, BE_WORD, val)
```

##### `0xC0B0` PLA_DMY_REG0　[私有]

- **域**：PLA(以太网)　**访问宽度**：dword　**属性**：私有
- **功能**：哑/功能寄存器0。ECM_ALDPS 控制 ECM 模式自动链路下降节能。

| 位段 | 值 |
|---|---|
| ECM_ALDPS | 0x0002 |

**操作举例**

```python
# 读 PLA_DMY_REG0 @ 0xC0B0（PLA(以太网)，dword 访问）
raw = ocp_read(0xC0B0, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 ECM_ALDPS（读-改-写，保持其余位不变）
ocp_write(0xC0B0, MCU_PLA, BE_DWORD, val | ECM_ALDPS)
```

##### `0xC0B4` PLA_FMC　[私有]

- **域**：PLA(以太网)　**访问宽度**：dword　**属性**：私有
- **功能**：多播过滤控制。FCR_MCU_EN 使能多播过滤/MCU 控制。

| 位段 | 值 |
|---|---|
| FMC_FCR_MCU_EN | 0x0001 |

**操作举例**

```python
# 读 PLA_FMC @ 0xC0B4（PLA(以太网)，dword 访问）
raw = ocp_read(0xC0B4, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 FMC_FCR_MCU_EN（读-改-写，保持其余位不变）
ocp_write(0xC0B4, MCU_PLA, BE_DWORD, val | FMC_FCR_MCU_EN)
```

##### `0xCD00` PLA_MAR　[公开]

- **域**：PLA(以太网)　**访问宽度**：dword　**属性**：公开
- **功能**：多播地址哈希表寄存器组，按 CRC 哈希过滤组播地址。

**操作举例**

```python
# 读 PLA_MAR @ 0xCD00（PLA(以太网)，dword 访问）
raw = ocp_read(0xCD00, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 写回（PUB）
ocp_write(0xCD00, MCU_PLA, BE_DWORD, val)
```

##### `0xD000` PLA_BACKUP　[公开]

- **域**：PLA(以太网)　**访问宽度**：dword　**属性**：公开
- **功能**：出厂默认 MAC 备份寄存器，保存 OTP/EEPROM 自动加载的硬件默认地址；IDR 丢失时可从此恢复。

**操作举例**

```python
# 读 PLA_BACKUP @ 0xD000（PLA(以太网)，dword 访问）
raw = ocp_read(0xD000, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 写回（PUB）
ocp_write(0xD000, MCU_PLA, BE_DWORD, val)
```

##### `0xE800` PLA_RSTTALLY　[私有]

- **域**：PLA(以太网)　**访问宽度**：dword　**属性**：私有
- **功能**：统计计数器复位。TALLY_RESET 清零 tally。

| 位段 | 值 |
|---|---|
| TALLY_RESET | 0x0001 |

**操作举例**

```python
# 读 PLA_RSTTALLY @ 0xE800（PLA(以太网)，dword 访问）
raw = ocp_read(0xE800, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 TALLY_RESET（读-改-写，保持其余位不变）
ocp_write(0xE800, MCU_PLA, BE_DWORD, val | TALLY_RESET)
```

##### `0xE813` PLA_CR　[公开]

- **域**：PLA(以太网)　**访问宽度**：byte　**属性**：公开
- **功能**：命令寄存器。CR_RST 复位；CR_RE 接收使能；CR_TE 发送使能。

| 位段 | 值 |
|---|---|
| CR_RST | 0x10 |
| CR_RE | 0x08 |
| CR_TE | 0x04 |

**操作举例**

```python
# 读 PLA_CR @ 0xE813（PLA(以太网)，byte 访问）
raw = ocp_read(0xE813, MCU_PLA, BE_BYTE, 1)
val = raw[0]
# 置位 CR_RST（读-改-写，保持其余位不变）
ocp_write(0xE813, MCU_PLA, BE_BYTE, val | CR_RST)
```

##### `0xE81C` PLA_CRWECR　[私有]

- **域**：PLA(以太网)　**访问宽度**：byte　**属性**：私有
- **功能**：配置写使能/CR 写控制。CRWECR_CONFIG 允许配置；CRWECR_NORAML 普通模式。

| 位段 | 值 |
|---|---|
| CRWECR_NORAML | 0x00 |
| CRWECR_CONFIG | 0xc0 |

**操作举例**

```python
# 读 PLA_CRWECR @ 0xE81C（PLA(以太网)，byte 访问）
raw = ocp_read(0xE81C, MCU_PLA, BE_BYTE, 1)
val = raw[0]
# 置位 CRWECR_NORAML（读-改-写，保持其余位不变）
ocp_write(0xE81C, MCU_PLA, BE_BYTE, val | CRWECR_NORAML)
```

##### `0xE81E` PLA_CONFIG12　[私有]

- **域**：PLA(以太网)　**访问宽度**：dword　**属性**：私有
- **功能**：MAC 配置寄存器1/2（速度、双工、链路等基础配置）。

**操作举例**

```python
# 读 PLA_CONFIG12 @ 0xE81E（PLA(以太网)，dword 访问）
raw = ocp_read(0xE81E, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 写回（PRV）
ocp_write(0xE81E, MCU_PLA, BE_DWORD, val)
```

##### `0xE820` PLA_CONFIG34　[私有]

- **域**：PLA(以太网)　**访问宽度**：word　**属性**：私有
- **功能**：MAC 配置寄存器3/4。LINK_ON_WAKE_EN/LINK_OFF_WAKE_EN 链路上下唤醒使能。

| 位段 | 值 |
|---|---|
| LINK_ON_WAKE_EN | 0x0010 |
| LINK_OFF_WAKE_EN | 0x0008 |

**操作举例**

```python
# 读 PLA_CONFIG34 @ 0xE820（PLA(以太网)，word 访问）
raw = ocp_read(0xE820, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 置位 LINK_ON_WAKE_EN（读-改-写，保持其余位不变）
ocp_write(0xE820, MCU_PLA, BE_WORD, val | LINK_ON_WAKE_EN)
```

##### `0xE822` PLA_CONFIG5　[私有]

- **域**：PLA(以太网)　**访问宽度**：word　**属性**：私有
- **功能**：MAC 配置寄存器5。BWF/MWF/UWF_EN 广播/多播/单播唤醒帧；SPI_EN 使能 SPI；LAN_WAKE_EN 局域网唤醒。

| 位段 | 值 |
|---|---|
| BWF_EN | 0x0040 |
| MWF_EN | 0x0020 |
| UWF_EN | 0x0010 |
| SPI_EN | BIT(3) |
| LAN_WAKE_EN | 0x0002 |

**操作举例**

```python
# 读 PLA_CONFIG5 @ 0xE822（PLA(以太网)，word 访问）
raw = ocp_read(0xE822, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 置位 BWF_EN（读-改-写，保持其余位不变）
ocp_write(0xE822, MCU_PLA, BE_WORD, val | BWF_EN)
```

##### `0xE854` PLA_CPCR　[私有]

- **域**：PLA(以太网)　**访问宽度**：dword　**属性**：私有
- **功能**：C+ 命令寄存器。FLOW_CTRL_EN 使能流控；CPCR_RX_VLAN 接收 VLAN 处理。

| 位段 | 值 |
|---|---|
| FLOW_CTRL_EN | BIT(0) |
| CPCR_RX_VLAN | 0x0040 |

**操作举例**

```python
# 读 PLA_CPCR @ 0xE854（PLA(以太网)，dword 访问）
raw = ocp_read(0xE854, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 FLOW_CTRL_EN（读-改-写，保持其余位不变）
ocp_write(0xE854, MCU_PLA, BE_DWORD, val | FLOW_CTRL_EN)
```

##### `0xE858` PLA_MISC_0　[私有]

- **域**：PLA(以太网)　**访问宽度**：dword　**属性**：私有
- **功能**：MAC 杂项控制0。

**操作举例**

```python
# 读 PLA_MISC_0 @ 0xE858（PLA(以太网)，dword 访问）
raw = ocp_read(0xE858, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 写回（PRV）
ocp_write(0xE858, MCU_PLA, BE_DWORD, val)
```

##### `0xE85A` PLA_MISC_1　[私有]

- **域**：PLA(以太网)　**访问宽度**：dword　**属性**：私有
- **功能**：MAC 杂项控制1。RXDY_GATED_EN 使能接收就绪时钟门控。

| 位段 | 值 |
|---|---|
| RXDY_GATED_EN | 0x0008 |

**操作举例**

```python
# 读 PLA_MISC_1 @ 0xE85A（PLA(以太网)，dword 访问）
raw = ocp_read(0xE85A, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 RXDY_GATED_EN（读-改-写，保持其余位不变）
ocp_write(0xE85A, MCU_PLA, BE_DWORD, val | RXDY_GATED_EN)
```

##### `0xE890` PLA_TALLYCNT　[私有]

- **域**：PLA(以太网)　**访问宽度**：dword　**属性**：私有
- **功能**：网络统计计数器组（收发 OK/错误/广播/多播等）。

**操作举例**

```python
# 读 PLA_TALLYCNT @ 0xE890（PLA(以太网)，dword 访问）
raw = ocp_read(0xE890, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 写回（PRV）
ocp_write(0xE890, MCU_PLA, BE_DWORD, val)
```

##### `0xE90A` PLA_CONFIG6　[私有]

- **域**：PLA(以太网)　**访问宽度**：dword　**属性**：私有
- **功能**：MAC 配置寄存器6。LANWAKE_CLR_EN 控制唤醒清除。

| 位段 | 值 |
|---|---|
| LANWAKE_CLR_EN | BIT(0) |

**操作举例**

```python
# 读 PLA_CONFIG6 @ 0xE90A（PLA(以太网)，dword 访问）
raw = ocp_read(0xE90A, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 LANWAKE_CLR_EN（读-改-写，保持其余位不变）
ocp_write(0xE90A, MCU_PLA, BE_DWORD, val | LANWAKE_CLR_EN)
```

##### `0xE952` PLA_USB_CFG　[私有]

- **域**：PLA(以太网)　**访问宽度**：dword　**属性**：私有
- **功能**：MAC/USB 配置。EN_G_LIP/EN_XG_LIP 使能 5G/10G 低功耗空闲(LIP)。

| 位段 | 值 |
|---|---|
| EN_XG_LIP | BIT(1) |
| EN_G_LIP | BIT(2) |

**操作举例**

```python
# 读 PLA_USB_CFG @ 0xE952（PLA(以太网)，dword 访问）
raw = ocp_read(0xE952, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 EN_XG_LIP（读-改-写，保持其余位不变）
ocp_write(0xE952, MCU_PLA, BE_DWORD, val | EN_XG_LIP)
```

#### G3 收发 FIFO 控制（11 项）

##### `0xC0A0` PLA_RXFIFO_CTRL0　[私有]

- **域**：PLA(以太网)　**访问宽度**：byte/dword　**属性**：私有
- **功能**：接收 FIFO 控制0，设置阈值1（NORMAL/OOB 两种阈值）。

| 位段 | 值 |
|---|---|
| RXFIFO_THR1_NORMAL | 0x00080002 |
| RXFIFO_THR1_OOB | 0x01800003 |

**操作举例**

```python
# 读 PLA_RXFIFO_CTRL0 @ 0xC0A0（PLA(以太网)，byte/dword 访问）
raw = ocp_read(0xC0A0, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 RXFIFO_THR1_NORMAL（读-改-写，保持其余位不变）
ocp_write(0xC0A0, MCU_PLA, BE_DWORD, val | RXFIFO_THR1_NORMAL)
```

##### `0xC0A2` PLA_RXFIFO_FULL　[私有]

- **域**：PLA(以太网)　**访问宽度**：byte/word　**属性**：私有
- **功能**：接收 FIFO 满阈值，RXFIFO_FULL_MASK 设定满水位。

| 位段 | 值 |
|---|---|
| RXFIFO_FULL_MASK | 0xfff |

**操作举例**

```python
# 读 PLA_RXFIFO_FULL @ 0xC0A2（PLA(以太网)，byte/word 访问）
raw = ocp_read(0xC0A2, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 RXFIFO_FULL_MASK（读-改-写，保持其余位不变）
ocp_write(0xC0A2, MCU_PLA, BE_DWORD, val | RXFIFO_FULL_MASK)
```

##### `0xC0A4` PLA_RXFIFO_CTRL1　[私有]

- **域**：PLA(以太网)　**访问宽度**：dword/word　**属性**：私有
- **功能**：接收 FIFO 控制1，阈值2（FULL/HIGH/OOB/NORMAL）。

| 位段 | 值 |
|---|---|
| RXFIFO_THR2_FULL | 0x00000060 |
| RXFIFO_THR2_HIGH | 0x00000038 |
| RXFIFO_THR2_OOB | 0x0000004a |
| RXFIFO_THR2_NORMAL | 0x00a0 |

**操作举例**

```python
# 读 PLA_RXFIFO_CTRL1 @ 0xC0A4（PLA(以太网)，dword/word 访问）
raw = ocp_read(0xC0A4, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 RXFIFO_THR2_FULL（读-改-写，保持其余位不变）
ocp_write(0xC0A4, MCU_PLA, BE_DWORD, val | RXFIFO_THR2_FULL)
```

##### `0xC0A6` PLA_RX_FIFO_FULL　[私有]

- **域**：PLA(以太网)　**访问宽度**：word　**属性**：私有
- **功能**：接收 FIFO 满状态/阈值寄存器。

**操作举例**

```python
# 读 PLA_RX_FIFO_FULL @ 0xC0A6（PLA(以太网)，word 访问）
raw = ocp_read(0xC0A6, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 写回（PRV）
ocp_write(0xC0A6, MCU_PLA, BE_WORD, val)
```

##### `0xC0A8` PLA_RXFIFO_CTRL2　[私有]

- **域**：PLA(以太网)　**访问宽度**：dword/word　**属性**：私有
- **功能**：接收 FIFO 控制2，阈值3（多档水位）。

| 位段 | 值 |
|---|---|
| RXFIFO_THR3_FULL | 0x00000078 |
| RXFIFO_THR3_HIGH | 0x00000048 |
| RXFIFO_THR3_OOB | 0x0000005a |
| RXFIFO_THR3_NORMAL | 0x0110 |

**操作举例**

```python
# 读 PLA_RXFIFO_CTRL2 @ 0xC0A8（PLA(以太网)，dword/word 访问）
raw = ocp_read(0xC0A8, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 RXFIFO_THR3_FULL（读-改-写，保持其余位不变）
ocp_write(0xC0A8, MCU_PLA, BE_DWORD, val | RXFIFO_THR3_FULL)
```

##### `0xC0AA` PLA_RX_FIFO_EMPTY　[私有]

- **域**：PLA(以太网)　**访问宽度**：word　**属性**：私有
- **功能**：接收 FIFO 空阈值/状态寄存器。

**操作举例**

```python
# 读 PLA_RX_FIFO_EMPTY @ 0xC0AA（PLA(以太网)，word 访问）
raw = ocp_read(0xC0AA, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 写回（PRV）
ocp_write(0xC0AA, MCU_PLA, BE_WORD, val)
```

##### `0xE610` PLA_TCR0　[公开]

- **域**：PLA(以太网)　**访问宽度**：word　**属性**：公开
- **功能**：发送配置寄存器0。TCR0_TX_EMPTY 发送空；TCR0_AUTO_FIFO 自动 FIFO 管理。

| 位段 | 值 |
|---|---|
| TCR0_TX_EMPTY | 0x0800 |
| TCR0_AUTO_FIFO | 0x0080 |

**操作举例**

```python
# 读 PLA_TCR0 @ 0xE610（PLA(以太网)，word 访问）
raw = ocp_read(0xE610, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 置位 TCR0_TX_EMPTY（读-改-写，保持其余位不变）
ocp_write(0xE610, MCU_PLA, BE_WORD, val | TCR0_TX_EMPTY)
```

##### `0xE612` PLA_TCR1　[私有]

- **域**：PLA(以太网)　**访问宽度**：dword　**属性**：私有
- **功能**：发送配置寄存器1。VERSION_MASK 取版本；IFG_MASK 设定帧间间隔(96/144ns)。

| 位段 | 值 |
|---|---|
| VERSION_MASK | 0x7cf0 |
| IFG_MASK | (BIT(3) | BIT(9) | BIT(8)) |
| IFG_144NS | BIT(9) |
| IFG_96NS | (BIT(9) | BIT(8)) |

**操作举例**

```python
# 读 PLA_TCR1 @ 0xE612（PLA(以太网)，dword 访问）
raw = ocp_read(0xE612, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 VERSION_MASK（读-改-写，保持其余位不变）
ocp_write(0xE612, MCU_PLA, BE_DWORD, val | VERSION_MASK)
```

##### `0xE615` PLA_MTPS　[私有]

- **域**：PLA(以太网)　**访问宽度**：byte　**属性**：私有
- **功能**：发送多包/介质选择。MTPS_JUMBO/DEFAULT 设定 jumbo 与默认的 FIFO 包阈值。

| 位段 | 值 |
|---|---|
| MTPS_JUMBO | (12 * 1024 / 64) |
| MTPS_DEFAULT | (6 * 1024 / 64) |

**操作举例**

```python
# 读 PLA_MTPS @ 0xE615（PLA(以太网)，byte 访问）
raw = ocp_read(0xE615, MCU_PLA, BE_BYTE, 1)
val = raw[0]
# 置位 MTPS_JUMBO（读-改-写，保持其余位不变）
ocp_write(0xE615, MCU_PLA, BE_BYTE, val | MTPS_JUMBO)
```

##### `0xE618` PLA_TXFIFO_CTRL　[私有]

- **域**：PLA(以太网)　**访问宽度**：dword/word　**属性**：私有
- **功能**：发送 FIFO 控制，设置发送阈值（NORMAL/NORMAL2）。

| 位段 | 值 |
|---|---|
| TXFIFO_THR_NORMAL | 0x00400008 |
| TXFIFO_THR_NORMAL2 | 0x01000008 |

**操作举例**

```python
# 读 PLA_TXFIFO_CTRL @ 0xE618（PLA(以太网)，dword/word 访问）
raw = ocp_read(0xE618, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 TXFIFO_THR_NORMAL（读-改-写，保持其余位不变）
ocp_write(0xE618, MCU_PLA, BE_DWORD, val | TXFIFO_THR_NORMAL)
```

##### `0xE61A` PLA_TXFIFO_FULL　[私有]

- **域**：PLA(以太网)　**访问宽度**：word　**属性**：私有
- **功能**：发送 FIFO 满阈值/状态寄存器。

**操作举例**

```python
# 读 PLA_TXFIFO_FULL @ 0xE61A（PLA(以太网)，word 访问）
raw = ocp_read(0xE61A, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 写回（PRV）
ocp_write(0xE61A, MCU_PLA, BE_WORD, val)
```

#### G4 PHY 访问与状态（MDIO/间接/tgphy）（27 项）

##### `0xA400` OCP_BASE_MII　[私有]

- **域**：SRAM/间接　**访问宽度**：dword　**属性**：私有
- **功能**：标准 MII/MDIO 寄存器组的 OCP 映射基址(0xA400)。Clause22 寄存器按 reg*2 偏移访问。

**操作举例**

```python
# 读 OCP_BASE_MII @ 0xA400（SRAM/间接，dword 访问）
raw = ocp_read(0xA400, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 写回（PRV）
ocp_write(0xA400, MCU_USB, BE_DWORD, val)
```

##### `0xA420` OCP_PHY_STATUS　[私有]

- **域**：SRAM/间接　**访问宽度**：dword　**属性**：私有
- **功能**：PHY 全局状态机。PHY_STAT_MASK 取状态：EXT_INIT(扩展初始化)、LAN_ON(链路正常)、PWRDN(掉电)等。

| 位段 | 值 |
|---|---|
| PHY_STAT_MASK | 0x0007 |
| PHY_STAT_EXT_INIT | 2 |
| PHY_STAT_LAN_ON | 3 |
| PHY_STAT_PWRDN | 5 |

**操作举例**

```python
# 读 OCP_PHY_STATUS @ 0xA420（SRAM/间接，dword 访问）
raw = ocp_read(0xA420, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 PHY_STAT_MASK（读-改-写，保持其余位不变）
ocp_write(0xA420, MCU_USB, BE_DWORD, val | PHY_STAT_MASK)
```

##### `0xA424` OCP_INTR_EN　[私有]

- **域**：SRAM/间接　**访问宽度**：dword　**属性**：私有
- **功能**：PHY 中断使能。INTR_SPEED_FORCE 强制速度相关中断。

| 位段 | 值 |
|---|---|
| INTR_SPEED_FORCE | BIT(3) |

**操作举例**

```python
# 读 OCP_INTR_EN @ 0xA424（SRAM/间接，dword 访问）
raw = ocp_read(0xA424, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 INTR_SPEED_FORCE（读-改-写，保持其余位不变）
ocp_write(0xA424, MCU_USB, BE_DWORD, val | INTR_SPEED_FORCE)
```

##### `0xA42C` OCP_NCTL_CFG　[私有]

- **域**：SRAM/间接　**访问宽度**：dword　**属性**：私有
- **功能**：NIC/模拟控制配置。PGA_RETURN_EN 使能可编程增益放大器返回路径。

| 位段 | 值 |
|---|---|
| PGA_RETURN_EN | BIT(1) |

**操作举例**

```python
# 读 OCP_NCTL_CFG @ 0xA42C（SRAM/间接，dword 访问）
raw = ocp_read(0xA42C, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 PGA_RETURN_EN（读-改-写，保持其余位不变）
ocp_write(0xA42C, MCU_USB, BE_DWORD, val | PGA_RETURN_EN)
```

##### `0xA436` OCP_SRAM_ADDR　[私有]

- **域**：SRAM/间接　**访问宽度**：dword　**属性**：私有
- **功能**：PHY SRAM 间接访问地址寄存器。

**操作举例**

```python
# 读 OCP_SRAM_ADDR @ 0xA436（SRAM/间接，dword 访问）
raw = ocp_read(0xA436, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 写回（PRV）
ocp_write(0xA436, MCU_USB, BE_DWORD, val)
```

##### `0xA438` OCP_SRAM_DATA　[私有]

- **域**：SRAM/间接　**访问宽度**：dword　**属性**：私有
- **功能**：PHY SRAM 间接访问数据寄存器，配合 addr 读写 PHY 内部 SRAM。

**操作举例**

```python
# 读 OCP_SRAM_DATA @ 0xA438（SRAM/间接，dword 访问）
raw = ocp_read(0xA438, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 写回（PRV）
ocp_write(0xA438, MCU_USB, BE_DWORD, val)
```

##### `0xA5D4` OCP_10GBT_CTRL　[私有]

- **域**：SRAM/间接　**访问宽度**：dword　**属性**：私有
- **功能**：多速率/10G BASE-T 控制。RTL_ADV2_5G_F_R 通告 2.5G 能力。

| 位段 | 值 |
|---|---|
| RTL_ADV2_5G_F_R | BIT(5) |

**操作举例**

```python
# 读 OCP_10GBT_CTRL @ 0xA5D4（SRAM/间接，dword 访问）
raw = ocp_read(0xA5D4, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 RTL_ADV2_5G_F_R（读-改-写，保持其余位不变）
ocp_write(0xA5D4, MCU_USB, BE_DWORD, val | RTL_ADV2_5G_F_R)
```

##### `0xA5D6` OCP_10GBT_STAT　[私有]

- **域**：SRAM/间接　**访问宽度**：dword　**属性**：私有
- **功能**：多速率/10G BASE-T 状态寄存器。

**操作举例**

```python
# 读 OCP_10GBT_STAT @ 0xA5D6（SRAM/间接，dword 访问）
raw = ocp_read(0xA5D6, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 写回（PRV）
ocp_write(0xA5D6, MCU_USB, BE_DWORD, val)
```

##### `0xA708` OCP_PHY_STATE　[私有]

- **域**：SRAM/间接　**访问宽度**：dword　**属性**：私有
- **功能**：PHY 状态。TXDIS_STATE 发送禁止状态；ABD_STATE 模拟/偏置状态。

| 位段 | 值 |
|---|---|
| TXDIS_STATE | 0x01 |
| ABD_STATE | 0x02 |

**操作举例**

```python
# 读 OCP_PHY_STATE @ 0xA708（SRAM/间接，dword 访问）
raw = ocp_read(0xA708, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 TXDIS_STATE（读-改-写，保持其余位不变）
ocp_write(0xA708, MCU_USB, BE_DWORD, val | TXDIS_STATE)
```

##### `0xB800` OCP_PHY_PATCH_STAT　[私有]

- **域**：SRAM/间接　**访问宽度**：dword　**属性**：私有
- **功能**：PHY 补丁状态。PATCH_READY 表示 ramcode 补丁就绪。

| 位段 | 值 |
|---|---|
| PATCH_READY | BIT(6) |

**操作举例**

```python
# 读 OCP_PHY_PATCH_STAT @ 0xB800（SRAM/间接，dword 访问）
raw = ocp_read(0xB800, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 PATCH_READY（读-改-写，保持其余位不变）
ocp_write(0xB800, MCU_USB, BE_DWORD, val | PATCH_READY)
```

##### `0xB820` OCP_PHY_PATCH_CMD　[私有]

- **域**：SRAM/间接　**访问宽度**：dword　**属性**：私有
- **功能**：PHY 补丁命令。PATCH_REQUEST 请求加载/执行 ramcode。

| 位段 | 值 |
|---|---|
| PATCH_REQUEST | BIT(4) |

**操作举例**

```python
# 读 OCP_PHY_PATCH_CMD @ 0xB820（SRAM/间接，dword 访问）
raw = ocp_read(0xB820, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 PATCH_REQUEST（读-改-写，保持其余位不变）
ocp_write(0xB820, MCU_USB, BE_DWORD, val | PATCH_REQUEST)
```

##### `0xB82E` OCP_PHY_LOCK　[私有]

- **域**：SRAM/间接　**访问宽度**：dword　**属性**：私有
- **功能**：PHY 补丁锁。PATCH_LOCK 锁定补丁加载状态。

| 位段 | 值 |
|---|---|
| PATCH_LOCK | BIT(0) |

**操作举例**

```python
# 读 OCP_PHY_LOCK @ 0xB82E（SRAM/间接，dword 访问）
raw = ocp_read(0xB82E, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 PATCH_LOCK（读-改-写，保持其余位不变）
ocp_write(0xB82E, MCU_USB, BE_DWORD, val | PATCH_LOCK)
```

##### `0xB87C` OCP_SRAM2_ADDR　[私有]

- **域**：SRAM/间接　**访问宽度**：dword　**属性**：私有
- **功能**：第二组 PHY SRAM 间接访问地址。

**操作举例**

```python
# 读 OCP_SRAM2_ADDR @ 0xB87C（SRAM/间接，dword 访问）
raw = ocp_read(0xB87C, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 写回（PRV）
ocp_write(0xB87C, MCU_USB, BE_DWORD, val)
```

##### `0xB87E` OCP_SRAM2_DATA　[私有]

- **域**：SRAM/间接　**访问宽度**：dword　**属性**：私有
- **功能**：第二组 PHY SRAM 间接访问数据。

**操作举例**

```python
# 读 OCP_SRAM2_DATA @ 0xB87E（SRAM/间接，dword 访问）
raw = ocp_read(0xB87E, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 写回（PRV）
ocp_write(0xB87E, MCU_USB, BE_DWORD, val)
```

##### `0xD284` USB_GPHY_CTRL　[私有]

- **域**：USB　**访问宽度**：word　**属性**：私有
- **功能**：GPHY 控制。GPHY_PATCH_DONE 补丁完成；BYPASS_FLASH 旁路 Flash；BACKUP_RESTRORE 备份恢复。

| 位段 | 值 |
|---|---|
| GPHY_PATCH_DONE | BIT(2) |
| BYPASS_FLASH | BIT(5) |
| BACKUP_RESTRORE | BIT(6) |

**操作举例**

```python
# 读 USB_GPHY_CTRL @ 0xD284（USB，word 访问）
raw = ocp_read(0xD284, MCU_USB, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 置位 GPHY_PATCH_DONE（读-改-写，保持其余位不变）
ocp_write(0xD284, MCU_USB, BE_WORD, val | GPHY_PATCH_DONE)
```

##### `0xD398` PLA_EXTRA_STATUS　[私有]

- **域**：PLA(以太网)　**访问宽度**：word　**属性**：私有
- **功能**：额外状态。CUR_LINK_OK 链路正常；LINK_CHANGE_FLAG 链路变化；U3P3_CHECK_EN；POLL_LINK_CHG。

| 位段 | 值 |
|---|---|
| CUR_LINK_OK | BIT(15) |
| U3P3_CHECK_EN | BIT(7) |
| LINK_CHANGE_FLAG | BIT(8) |
| POLL_LINK_CHG | BIT(0) |

**操作举例**

```python
# 读 PLA_EXTRA_STATUS @ 0xD398（PLA(以太网)，word 访问）
raw = ocp_read(0xD398, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 置位 CUR_LINK_OK（读-改-写，保持其余位不变）
ocp_write(0xD398, MCU_PLA, BE_WORD, val | CUR_LINK_OK)
```

##### `0xD3AE` PLA_GPHY_CTRL　[私有]

- **域**：PLA(以太网)　**访问宽度**：word　**属性**：私有
- **功能**：GPHY 控制。GPHY_FLASH 指示外部 SPI Flash 存在。

| 位段 | 值 |
|---|---|
| GPHY_FLASH | BIT(1) |

**操作举例**

```python
# 读 PLA_GPHY_CTRL @ 0xD3AE（PLA(以太网)，word 访问）
raw = ocp_read(0xD3AE, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 置位 GPHY_FLASH（读-改-写，保持其余位不变）
ocp_write(0xD3AE, MCU_PLA, BE_WORD, val | GPHY_FLASH)
```

##### `0xD630` USB_TGPHY_ADDR　[私有]

- **域**：USB　**访问宽度**：word　**属性**：私有
- **功能**：2.5G/高速 PHY(tgphy)间接访问地址。

**操作举例**

```python
# 读 USB_TGPHY_ADDR @ 0xD630（USB，word 访问）
raw = ocp_read(0xD630, MCU_USB, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 写回（PRV）
ocp_write(0xD630, MCU_USB, BE_WORD, val)
```

##### `0xD632` USB_TGPHY_DATA　[私有]

- **域**：USB　**访问宽度**：word　**属性**：私有
- **功能**：tgphy 间接访问数据。

**操作举例**

```python
# 读 USB_TGPHY_DATA @ 0xD632（USB，word 访问）
raw = ocp_read(0xD632, MCU_USB, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 写回（PRV）
ocp_write(0xD632, MCU_USB, BE_WORD, val)
```

##### `0xD634` USB_TGPHY_CMD　[私有]

- **域**：USB　**访问宽度**：word　**属性**：私有
- **功能**：tgphy 访问命令。TGPHY_CMD_BUSY/WR 忙与写控制。

| 位段 | 值 |
|---|---|
| TGPHY_CMD_BUSY | BIT(0) |
| TGPHY_CMD_WR | BIT(1) |

**操作举例**

```python
# 读 USB_TGPHY_CMD @ 0xD634（USB，word 访问）
raw = ocp_read(0xD634, MCU_USB, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 置位 TGPHY_CMD_BUSY（读-改-写，保持其余位不变）
ocp_write(0xD634, MCU_USB, BE_WORD, val | TGPHY_CMD_BUSY)
```

##### `0xDC48` PLA_PKG_DET　[私有]

- **域**：PLA(以太网)　**访问宽度**：dword　**属性**：私有
- **功能**：封装检测。PKG_MASK 取封装标识（如区分 QFN68/QFN100）。

| 位段 | 值 |
|---|---|
| PKG_MASK | 0x1e |

**操作举例**

```python
# 读 PLA_PKG_DET @ 0xDC48（PLA(以太网)，dword 访问）
raw = ocp_read(0xDC48, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 PKG_MASK（读-改-写，保持其余位不变）
ocp_write(0xDC48, MCU_PLA, BE_DWORD, val | PKG_MASK)
```

##### `0xDC6A` PLA_POL_GPIO_CTRL　[私有]

- **域**：PLA(以太网)　**访问宽度**：word　**属性**：私有
- **功能**：GPIO/PHY 补丁控制。POL_GPHY_PATCH 触发 PHY 补丁；DACK_DET_EN 应答检测。

| 位段 | 值 |
|---|---|
| DACK_DET_EN | BIT(15) |
| POL_GPHY_PATCH | BIT(4) |

**操作举例**

```python
# 读 PLA_POL_GPIO_CTRL @ 0xDC6A（PLA(以太网)，word 访问）
raw = ocp_read(0xDC6A, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 置位 DACK_DET_EN（读-改-写，保持其余位不变）
ocp_write(0xDC6A, MCU_PLA, BE_WORD, val | DACK_DET_EN)
```

##### `0xDE00` PLA_PHYAR　[公开]

- **域**：PLA(以太网)　**访问宽度**：dword　**属性**：公开
- **功能**：PHY 访问寄存器(MDIO)，写 PHYAR_FLAG 触发，对内部 PHY 执行 Clause22 寄存器读写。

| 位段 | 值 |
|---|---|
| PHYAR_FLAG | 0x80000000 |

**操作举例**

```python
# 读 PLA_PHYAR @ 0xDE00（PLA(以太网)，dword 访问）
raw = ocp_read(0xDE00, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 PHYAR_FLAG（读-改-写，保持其余位不变）
ocp_write(0xDE00, MCU_PLA, BE_DWORD, val | PHYAR_FLAG)
```

##### `0xE022` PLA_GPHY_INTR_IMR　[私有]

- **域**：PLA(以太网)　**访问宽度**：word　**属性**：私有
- **功能**：GPHY 中断屏蔽。GPHY_STS_MSK 状态屏蔽；SPEED_DOWN_MSK 降速；SPDWN_RXDV_MSK/SPDWN_LINKCHG_MSK 接收就绪与链路变化屏蔽。

| 位段 | 值 |
|---|---|
| GPHY_STS_MSK | 0x0001 |
| SPEED_DOWN_MSK | 0x0002 |
| SPDWN_RXDV_MSK | 0x0004 |
| SPDWN_LINKCHG_MSK | 0x0008 |

**操作举例**

```python
# 读 PLA_GPHY_INTR_IMR @ 0xE022（PLA(以太网)，word 访问）
raw = ocp_read(0xE022, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 置位 GPHY_STS_MSK（读-改-写，保持其余位不变）
ocp_write(0xE022, MCU_PLA, BE_WORD, val | GPHY_STS_MSK)
```

##### `0xE86C` PLA_OCP_GPHY_BASE　[私有]

- **域**：PLA(以太网)　**访问宽度**：word　**属性**：私有
- **功能**：GPHY 私有寄存器间接访问的页基址选择，配合 0xB000 窗口访问厂商 PHY 扩展寄存器。

**操作举例**

```python
# 读 PLA_OCP_GPHY_BASE @ 0xE86C（PLA(以太网)，word 访问）
raw = ocp_read(0xE86C, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 写回（PRV）
ocp_write(0xE86C, MCU_PLA, BE_WORD, val)
```

##### `0xE8DE` PLA_SFF_STS_7　[私有]

- **域**：PLA(以太网)　**访问宽度**：dword　**属性**：私有
- **功能**：特殊功能状态。RE_INIT_LL 重新初始化链路；MCU_BORW_EN MCU 缓冲/读写使能。

| 位段 | 值 |
|---|---|
| RE_INIT_LL | 0x8000 |
| MCU_BORW_EN | 0x4000 |

**操作举例**

```python
# 读 PLA_SFF_STS_7 @ 0xE8DE（PLA(以太网)，dword 访问）
raw = ocp_read(0xE8DE, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 RE_INIT_LL（读-改-写，保持其余位不变）
ocp_write(0xE8DE, MCU_PLA, BE_DWORD, val | RE_INIT_LL)
```

##### `0xE908` PLA_PHYSTATUS　[公开]

- **域**：PLA(以太网)　**访问宽度**：word　**属性**：公开
- **功能**：PHY 状态寄存器，反映链路、速度、双工、收发状态等。

**操作举例**

```python
# 读 PLA_PHYSTATUS @ 0xE908（PLA(以太网)，word 访问）
raw = ocp_read(0xE908, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 写回（PUB）
ocp_write(0xE908, MCU_PLA, BE_WORD, val)
```

#### G5 电源、时钟与电源域（14 项）

##### `0xA430` OCP_POWER_CFG　[私有]

- **域**：SRAM/间接　**访问宽度**：dword　**属性**：私有
- **功能**：PHY 电源配置。EN_ALDPS 使能自动链路下降节能；EN_10M_PLLOFF 允许 10M 关 PLL；EEE_CLKDIV_EN 使能 EEE 时钟分频。

| 位段 | 值 |
|---|---|
| EEE_CLKDIV_EN | 0x8000 |
| EN_ALDPS | 0x0004 |
| EN_10M_PLLOFF | 0x0001 |

**操作举例**

```python
# 读 OCP_POWER_CFG @ 0xA430（SRAM/间接，dword 访问）
raw = ocp_read(0xA430, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 EEE_CLKDIV_EN（读-改-写，保持其余位不变）
ocp_write(0xA430, MCU_USB, BE_DWORD, val | EEE_CLKDIV_EN)
```

##### `0xA442` OCP_DOWN_SPEED　[私有]

- **域**：SRAM/间接　**访问宽度**：dword　**属性**：私有
- **功能**：降速/时钟配置。EN_EEE_* 控制各速率 EEE；EN_10M_CLKDIV 使能 10M 时钟分频；EN_10M_BGOFF 关闭 10M 带隙以省电。

| 位段 | 值 |
|---|---|
| EN_EEE_CMODE | BIT(14) |
| EN_EEE_1000 | BIT(13) |
| EN_EEE_100 | BIT(12) |
| EN_10M_CLKDIV | BIT(11) |
| EN_10M_BGOFF | 0x0080 |

**操作举例**

```python
# 读 OCP_DOWN_SPEED @ 0xA442（SRAM/间接，dword 访问）
raw = ocp_read(0xA442, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 EN_EEE_CMODE（读-改-写，保持其余位不变）
ocp_write(0xA442, MCU_USB, BE_DWORD, val | EN_EEE_CMODE)
```

##### `0xC416` OCP_SYSCLK_CFG　[私有]

- **域**：SRAM/间接　**访问宽度**：dword　**属性**：私有
- **功能**：系统时钟配置，控制系统时钟分频/门控。

**操作举例**

```python
# 读 OCP_SYSCLK_CFG @ 0xC416（SRAM/间接，dword 访问）
raw = ocp_read(0xC416, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 写回（PRV）
ocp_write(0xC416, MCU_USB, BE_DWORD, val)
```

##### `0xD800` USB_UPS_CTRL　[私有]

- **域**：USB　**访问宽度**：dword　**属性**：私有
- **功能**：USB 节能(UPS)控制。POWER_CUT 使能电源切断。

| 位段 | 值 |
|---|---|
| POWER_CUT | 0x0100 |

**操作举例**

```python
# 读 USB_UPS_CTRL @ 0xD800（USB，dword 访问）
raw = ocp_read(0xD800, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 POWER_CUT（读-改-写，保持其余位不变）
ocp_write(0xD800, MCU_USB, BE_DWORD, val | POWER_CUT)
```

##### `0xD80A` USB_POWER_CUT　[私有]

- **域**：USB　**访问宽度**：dword　**属性**：私有
- **功能**：电源切断控制。PWR_EN 电源使能；PHASE2_EN 第二阶段；UPS_EN/USP_PREWAKE 节能与预唤醒。

| 位段 | 值 |
|---|---|
| PWR_EN | 0x0001 |
| PHASE2_EN | 0x0008 |
| UPS_EN | BIT(4) |
| USP_PREWAKE | BIT(5) |

**操作举例**

```python
# 读 USB_POWER_CUT @ 0xD80A（USB，dword 访问）
raw = ocp_read(0xD80A, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 PWR_EN（读-改-写，保持其余位不变）
ocp_write(0xD80A, MCU_USB, BE_DWORD, val | PWR_EN)
```

##### `0xD81A` USB_MISC_0　[私有]

- **域**：USB　**访问宽度**：word　**属性**：私有
- **功能**：杂项0。PCUT_STATUS 电源切断状态；AD_MASK 模拟/掉电掩码。

| 位段 | 值 |
|---|---|
| PCUT_STATUS | 0x0001 |
| AD_MASK | 0xfee0 |

**操作举例**

```python
# 读 USB_MISC_0 @ 0xD81A（USB，word 访问）
raw = ocp_read(0xD81A, MCU_USB, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 置位 PCUT_STATUS（读-改-写，保持其余位不变）
ocp_write(0xD81A, MCU_USB, BE_WORD, val | PCUT_STATUS)
```

##### `0xD81F` USB_MISC_1　[私有]

- **域**：USB　**访问宽度**：byte　**属性**：私有
- **功能**：杂项1。BD_MASK/BND_MASK/BL_MASK 各类掉电/绑定/空白掩码。

| 位段 | 值 |
|---|---|
| BD_MASK | BIT(0) |
| BND_MASK | BIT(2) |
| BL_MASK | BIT(3) |

**操作举例**

```python
# 读 USB_MISC_1 @ 0xD81F（USB，byte 访问）
raw = ocp_read(0xD81F, MCU_USB, BE_BYTE, 1)
val = raw[0]
# 置位 BD_MASK（读-改-写，保持其余位不变）
ocp_write(0xD81F, MCU_USB, BE_BYTE, val | BD_MASK)
```

##### `0xD842` USB_UPS_CFG　[私有]

- **域**：USB　**访问宽度**：word　**属性**：私有
- **功能**：UPS 配置。SAW_CNT_1MS_MASK 1ms 计数；MID_REVERSE MDI 反转控制。

| 位段 | 值 |
|---|---|
| SAW_CNT_1MS_MASK | 0x0fff |
| MID_REVERSE | BIT(5) |

**操作举例**

```python
# 读 USB_UPS_CFG @ 0xD842（USB，word 访问）
raw = ocp_read(0xD842, MCU_USB, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 置位 SAW_CNT_1MS_MASK（读-改-写，保持其余位不变）
ocp_write(0xD842, MCU_USB, BE_WORD, val | SAW_CNT_1MS_MASK)
```

##### `0xD848` USB_UPS_FLAGS　[私有]

- **域**：USB　**访问宽度**：dword　**属性**：私有
- **功能**：UPS 标志集，集中使能：调谐、时钟分频、ALDPS、各速率 EEE、Green、流控等（19 个标志位）。

| 位段 | 值 |
|---|---|
| UPS_FLAGS_R_TUNE | BIT(0) |
| UPS_FLAGS_EN_10M_CKDIV | BIT(1) |
| UPS_FLAGS_250M_CKDIV | BIT(2) |
| UPS_FLAGS_EN_ALDPS | BIT(3) |
| UPS_FLAGS_CTAP_SHORT_DIS | BIT(4) |
| UPS_FLAGS_EN_100M_EEE | BIT(9) |
| UPS_FLAGS_EN_1000M_EEE | BIT(10) |
| UPS_FLAGS_EN_2500M_EEE | BIT(11) |
| UPS_FLAGS_EN_5000M_EEE | BIT(12) |
| UPS_FLAGS_EN_10G_EEE | BIT(13) |
| UPS_FLAGS_SPEED_MASK | (0xf << 16) |
| UPS_FLAGS_EN_EEE | BIT(20) |
| UPS_FLAGS_EN_500M_EEE | BIT(21) |
| UPS_FLAGS_EN_EEE_CKDIV | BIT(22) |
| UPS_FLAGS_EEE_PLLOFF_100 | BIT(23) |
| UPS_FLAGS_EEE_PLLOFF_GIGA | BIT(24) |
| UPS_FLAGS_EEE_CMOD_LV_EN | BIT(25) |
| UPS_FLAGS_EN_GREEN | BIT(26) |
| UPS_FLAGS_EN_FLOW_CTR | BIT(27) |

**操作举例**

```python
# 读 USB_UPS_FLAGS @ 0xD848（USB，dword 访问）
raw = ocp_read(0xD848, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 UPS_FLAGS_R_TUNE（读-改-写，保持其余位不变）
ocp_write(0xD848, MCU_USB, BE_DWORD, val | UPS_FLAGS_R_TUNE)
```

##### `0xE0C0` PLA_MAC_PWR_CTRL　[私有]

- **域**：PLA(以太网)　**访问宽度**：word　**属性**：私有
- **功能**：MAC 电源控制1。D3_CLK_GATED_EN D3 时钟门控；MCU_CLK_RATIO 设定 MCU 时钟比例；ALDPS_SPDWN_RATIO 节能降速比例。

| 位段 | 值 |
|---|---|
| D3_CLK_GATED_EN | 0x00004000 |
| MCU_CLK_RATIO | 0x07010f07 |
| MCU_CLK_RATIO_MASK | 0x0f0f0f0f |
| ALDPS_SPDWN_RATIO | 0x0f87 |

**操作举例**

```python
# 读 PLA_MAC_PWR_CTRL @ 0xE0C0（PLA(以太网)，word 访问）
raw = ocp_read(0xE0C0, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 置位 D3_CLK_GATED_EN（读-改-写，保持其余位不变）
ocp_write(0xE0C0, MCU_PLA, BE_WORD, val | D3_CLK_GATED_EN)
```

##### `0xE0CA` PLA_MAC_PWR_CTRL2　[私有]

- **域**：PLA(以太网)　**访问宽度**：dword　**属性**：私有
- **功能**：MAC 电源控制2。MAC_CLK_SPDWN_EN MAC 时钟降速；EEE_SPDWN_RATIO EEE 降速比例。

| 位段 | 值 |
|---|---|
| EEE_SPDWN_RATIO | 0x8007 |
| MAC_CLK_SPDWN_EN | BIT(15) |
| EEE_SPDWN_RATIO_MASK | 0xff |

**操作举例**

```python
# 读 PLA_MAC_PWR_CTRL2 @ 0xE0CA（PLA(以太网)，dword 访问）
raw = ocp_read(0xE0CA, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 EEE_SPDWN_RATIO（读-改-写，保持其余位不变）
ocp_write(0xE0CA, MCU_PLA, BE_DWORD, val | EEE_SPDWN_RATIO)
```

##### `0xE0CC` PLA_MAC_PWR_CTRL3　[私有]

- **域**：PLA(以太网)　**访问宽度**：dword　**属性**：私有
- **功能**：MAC 电源控制3。各事件时钟降速使能：L1/U1U2/SUSPEND/PKT_AVAIL/MCU。

| 位段 | 值 |
|---|---|
| PLA_MCU_SPDWN_EN | BIT(14) |
| PKT_AVAIL_SPDWN_EN | 0x0100 |
| SUSPEND_SPDWN_EN | 0x0004 |
| U1U2_SPDWN_EN | 0x0002 |
| L1_SPDWN_EN | 0x0001 |

**操作举例**

```python
# 读 PLA_MAC_PWR_CTRL3 @ 0xE0CC（PLA(以太网)，dword 访问）
raw = ocp_read(0xE0CC, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 PLA_MCU_SPDWN_EN（读-改-写，保持其余位不变）
ocp_write(0xE0CC, MCU_PLA, BE_DWORD, val | PLA_MCU_SPDWN_EN)
```

##### `0xE0CE` PLA_MAC_PWR_CTRL4　[私有]

- **域**：PLA(以太网)　**访问宽度**：dword　**属性**：私有
- **功能**：MAC 电源控制4。多档时钟/电源降速：EEE、TP1000/500/100、IDLE、RXDV、PWRSAVE、TX10M 空闲。

| 位段 | 值 |
|---|---|
| PWRSAVE_SPDWN_EN | 0x1000 |
| RXDV_SPDWN_EN | 0x0800 |
| TX10MIDLE_EN | 0x0100 |
| IDLE_SPDWN_EN | BIT(6) |
| TP100_SPDWN_EN | 0x0020 |
| TP500_SPDWN_EN | 0x0010 |
| TP1000_SPDWN_EN | 0x0008 |
| EEE_SPDWN_EN | 0x0001 |

**操作举例**

```python
# 读 PLA_MAC_PWR_CTRL4 @ 0xE0CE（PLA(以太网)，dword 访问）
raw = ocp_read(0xE0CE, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 PWRSAVE_SPDWN_EN（读-改-写，保持其余位不变）
ocp_write(0xE0CE, MCU_PLA, BE_DWORD, val | PWRSAVE_SPDWN_EN)
```

##### `0xE84C` PLA_PHY_PWR　[私有]

- **域**：PLA(以太网)　**访问宽度**：dword　**属性**：私有
- **功能**：PHY 电源控制。TX_10M_IDLE_EN 10M 空闲节能；PFM_PWM_SWITCH 电源模式切换；TEST_IO_OFF 测试关断。

| 位段 | 值 |
|---|---|
| TX_10M_IDLE_EN | 0x0080 |
| PFM_PWM_SWITCH | 0x0040 |
| TEST_IO_OFF | BIT(4) |

**操作举例**

```python
# 读 PLA_PHY_PWR @ 0xE84C（PLA(以太网)，dword 访问）
raw = ocp_read(0xE84C, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 TX_10M_IDLE_EN（读-改-写，保持其余位不变）
ocp_write(0xE84C, MCU_PLA, BE_DWORD, val | TX_10M_IDLE_EN)
```

#### G6 USB 链路低功耗(LPM)与看门狗（10 项）

##### `0xB45E` USB_L1_CTRL　[私有]

- **域**：USB　**访问宽度**：dword　**属性**：私有
- **功能**：USB2.0 L1 链路电源管理控制。

**操作举例**

```python
# 读 USB_L1_CTRL @ 0xB45E（USB，dword 访问）
raw = ocp_read(0xB45E, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 写回（PRV）
ocp_write(0xB45E, MCU_USB, BE_DWORD, val)
```

##### `0xCFD8` USB_LPM_CONFIG　[私有]

- **域**：USB　**访问宽度**：dword　**属性**：私有
- **功能**：USB 链路电源配置。LPM_U1U2_EN 使能 U1/U2 低功耗。

| 位段 | 值 |
|---|---|
| LPM_U1U2_EN | BIT(0) |

**操作举例**

```python
# 读 USB_LPM_CONFIG @ 0xCFD8（USB，dword 访问）
raw = ocp_read(0xCFD8, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 LPM_U1U2_EN（读-改-写，保持其余位不变）
ocp_write(0xCFD8, MCU_USB, BE_DWORD, val | LPM_U1U2_EN)
```

##### `0xCFFF` USB_MISC_2　[私有]

- **域**：USB　**访问宽度**：dword　**属性**：私有
- **功能**：杂项2。UPS_NO_UPS 禁用 UPS；UPS_FORCE_PWR_DOWN 强制掉电。

| 位段 | 值 |
|---|---|
| UPS_NO_UPS | BIT(7) |
| UPS_FORCE_PWR_DOWN | BIT(0) |

**操作举例**

```python
# 读 USB_MISC_2 @ 0xCFFF（USB，dword 访问）
raw = ocp_read(0xCFFF, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 UPS_NO_UPS（读-改-写，保持其余位不变）
ocp_write(0xCFFF, MCU_USB, BE_DWORD, val | UPS_NO_UPS)
```

##### `0xD32A` USB_SPEED_OPTION　[私有]

- **域**：USB　**访问宽度**：word　**属性**：私有
- **功能**：速度/掉电选项。RG_PWRDN_EN 使能掉电；ALL_SPEED_OFF 关闭所有速率。

| 位段 | 值 |
|---|---|
| RG_PWRDN_EN | BIT(8) |
| ALL_SPEED_OFF | BIT(9) |

**操作举例**

```python
# 读 USB_SPEED_OPTION @ 0xD32A（USB，word 访问）
raw = ocp_read(0xD32A, MCU_USB, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 置位 RG_PWRDN_EN（读-改-写，保持其余位不变）
ocp_write(0xD32A, MCU_USB, BE_WORD, val | RG_PWRDN_EN)
```

##### `0xD41A` USB_LPM_CTRL　[私有]

- **域**：USB　**访问宽度**：byte　**属性**：私有
- **功能**：USB LPM 控制。LPM_TIMER 选择 500us/1ms/500ms 定时；FIFO_EMPTY_1FB；ROK_EXIT_LPM 接收就绪即退出。

| 位段 | 值 |
|---|---|
| FIFO_EMPTY_1FB | 0x30 |
| LPM_TIMER_MASK | 0x0c |
| LPM_TIMER_500MS | 0x04 |
| LPM_TIMER_1MS | 0x08 |
| LPM_TIMER_500US | 0x0c |
| ROK_EXIT_LPM | 0x02 |

**操作举例**

```python
# 读 USB_LPM_CTRL @ 0xD41A（USB，byte 访问）
raw = ocp_read(0xD41A, MCU_USB, BE_BYTE, 1)
val = raw[0]
# 置位 FIFO_EMPTY_1FB（读-改-写，保持其余位不变）
ocp_write(0xD41A, MCU_USB, BE_BYTE, val | FIFO_EMPTY_1FB)
```

##### `0xD432` USB_PM_CTRL_STATUS　[私有]

- **域**：USB　**访问宽度**：dword　**属性**：私有
- **功能**：电源管理控制/状态。RESUME_INDICATE 恢复指示。

| 位段 | 值 |
|---|---|
| RESUME_INDICATE | 0x0001 |

**操作举例**

```python
# 读 USB_PM_CTRL_STATUS @ 0xD432（USB，dword 访问）
raw = ocp_read(0xD432, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 RESUME_INDICATE（读-改-写，保持其余位不变）
ocp_write(0xD432, MCU_USB, BE_DWORD, val | RESUME_INDICATE)
```

##### `0xD4DA` USB_U1U2_TIMER　[私有]

- **域**：USB　**访问宽度**：word　**属性**：私有
- **功能**：U1/U2 低功耗定时器。

**操作举例**

```python
# 读 USB_U1U2_TIMER @ 0xD4DA（USB，word 访问）
raw = ocp_read(0xD4DA, MCU_USB, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 写回（PRV）
ocp_write(0xD4DA, MCU_USB, BE_WORD, val)
```

##### `0xE404` USB_WDT1_CTRL　[私有]

- **域**：USB　**访问宽度**：byte　**属性**：私有
- **功能**：看门狗定时器1 控制。WTD1_EN 使能，用于链路/挂起超时监控。

| 位段 | 值 |
|---|---|
| WTD1_EN | BIT(0) |

**操作举例**

```python
# 读 USB_WDT1_CTRL @ 0xE404（USB，byte 访问）
raw = ocp_read(0xE404, MCU_USB, BE_BYTE, 1)
val = raw[0]
# 置位 WTD1_EN（读-改-写，保持其余位不变）
ocp_write(0xE404, MCU_USB, BE_BYTE, val | WTD1_EN)
```

##### `0xE428` PLA_WDT6_CTRL　[私有]

- **域**：PLA(以太网)　**访问宽度**：word　**属性**：私有
- **功能**：看门狗定时器6 控制。WDT6_SET_MODE 设置工作模式。

| 位段 | 值 |
|---|---|
| WDT6_SET_MODE | 0x0010 |

**操作举例**

```python
# 读 PLA_WDT6_CTRL @ 0xE428（PLA(以太网)，word 访问）
raw = ocp_read(0xE428, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 置位 WDT6_SET_MODE（读-改-写，保持其余位不变）
ocp_write(0xE428, MCU_PLA, BE_WORD, val | WDT6_SET_MODE)
```

##### `0xE43C` USB_WDT11_CTRL　[私有]

- **域**：USB　**访问宽度**：dword　**属性**：私有
- **功能**：看门狗定时器11 控制。TIMER11_EN 使能。

| 位段 | 值 |
|---|---|
| TIMER11_EN | 0x0001 |

**操作举例**

```python
# 读 USB_WDT11_CTRL @ 0xE43C（USB，dword 访问）
raw = ocp_read(0xE43C, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 TIMER11_EN（读-改-写，保持其余位不变）
ocp_write(0xE43C, MCU_USB, BE_DWORD, val | TIMER11_EN)
```

#### G7 唤醒 / WOL / 远程唤醒（7 项）

##### `0xC0B6` PLA_CFG_WOL　[公开]

- **域**：PLA(以太网)　**访问宽度**：word　**属性**：公开
- **功能**：WOL 配置。MAGIC_EN 使能 Magic Packet 唤醒。

| 位段 | 值 |
|---|---|
| MAGIC_EN | 0x0001 |

**操作举例**

```python
# 读 PLA_CFG_WOL @ 0xC0B6（PLA(以太网)，word 访问）
raw = ocp_read(0xC0B6, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 置位 MAGIC_EN（读-改-写，保持其余位不变）
ocp_write(0xC0B6, MCU_PLA, BE_WORD, val | MAGIC_EN)
```

##### `0xC0BC` PLA_TEREDO_CFG　[私有]

- **域**：PLA(以太网)　**访问宽度**：byte　**属性**：私有
- **功能**：Teredo 隧道配置。TEREDO_SEL 选择；WAKE_MASK/RS_EVENT_MASK 唤醒与事件；OOB_TEREDO_EN 带外使能。

| 位段 | 值 |
|---|---|
| TEREDO_SEL | 0x8000 |
| TEREDO_WAKE_MASK | 0x7f00 |
| TEREDO_RS_EVENT_MASK | 0x00fe |
| OOB_TEREDO_EN | 0x0001 |

**操作举例**

```python
# 读 PLA_TEREDO_CFG @ 0xC0BC（PLA(以太网)，byte 访问）
raw = ocp_read(0xC0BC, MCU_PLA, BE_BYTE, 1)
val = raw[0]
# 置位 TEREDO_SEL（读-改-写，保持其余位不变）
ocp_write(0xC0BC, MCU_PLA, BE_BYTE, val | TEREDO_SEL)
```

##### `0xC0C4` PLA_TEREDO_WAKE_BASE　[私有]

- **域**：PLA(以太网)　**访问宽度**：word　**属性**：私有
- **功能**：Teredo 唤醒基址寄存器。

**操作举例**

```python
# 读 PLA_TEREDO_WAKE_BASE @ 0xC0C4（PLA(以太网)，word 访问）
raw = ocp_read(0xC0C4, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 写回（PRV）
ocp_write(0xC0C4, MCU_PLA, BE_WORD, val)
```

##### `0xD2CC` PLA_TEREDO_TIMER　[私有]

- **域**：PLA(以太网)　**访问宽度**：dword　**属性**：私有
- **功能**：Teredo 定时器。

**操作举例**

```python
# 读 PLA_TEREDO_TIMER @ 0xD2CC（PLA(以太网)，dword 访问）
raw = ocp_read(0xD2CC, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 写回（PRV）
ocp_write(0xD2CC, MCU_PLA, BE_DWORD, val)
```

##### `0xD2E8` PLA_REALWOW_TIMER　[私有]

- **域**：PLA(以太网)　**访问宽度**：word　**属性**：私有
- **功能**：RealWoW 远程唤醒定时器（NAT 穿透保活/唤醒）。

**操作举例**

```python
# 读 PLA_REALWOW_TIMER @ 0xD2E8（PLA(以太网)，word 访问）
raw = ocp_read(0xD2E8, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 写回（PRV）
ocp_write(0xD2E8, MCU_PLA, BE_WORD, val)
```

##### `0xE007` PLA_LWAKE_CTRL_REG　[私有]

- **域**：PLA(以太网)　**访问宽度**：dword　**属性**：私有
- **功能**：LAN 唤醒引脚控制。LANWAKE_PIN 配置 LANWAKEB 输出。

| 位段 | 值 |
|---|---|
| LANWAKE_PIN | BIT(7) |

**操作举例**

```python
# 读 PLA_LWAKE_CTRL_REG @ 0xE007（PLA(以太网)，dword 访问）
raw = ocp_read(0xE007, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 LANWAKE_PIN（读-改-写，保持其余位不变）
ocp_write(0xE007, MCU_PLA, BE_DWORD, val | LANWAKE_PIN)
```

##### `0xE080` PLA_EEEP_CR　[私有]

- **域**：PLA(以太网)　**访问宽度**：dword　**属性**：私有
- **功能**：EEPROM/唤醒控制。EEEP_CR_EEEP_TX 发送相关 EEPROM 控制。

| 位段 | 值 |
|---|---|
| EEEP_CR_EEEP_TX | 0x0002 |

**操作举例**

```python
# 读 PLA_EEEP_CR @ 0xE080（PLA(以太网)，dword 访问）
raw = ocp_read(0xE080, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 EEEP_CR_EEEP_TX（读-改-写，保持其余位不变）
ocp_write(0xE080, MCU_PLA, BE_DWORD, val | EEEP_CR_EEEP_TX)
```

#### G8 EEE 节能以太网（12 项）

##### `0xA41A` OCP_EEE_AR　[私有]

- **域**：SRAM/间接　**访问宽度**：dword　**属性**：私有
- **功能**：EEE 间接访问寄存器。FUN_ADDR 选择地址、FUN_DATA 选择数据窗口，用于 EEE 子寄存器间接读写。

| 位段 | 值 |
|---|---|
| FUN_ADDR | 0x0000 |
| FUN_DATA | 0x4000 |

**操作举例**

```python
# 读 OCP_EEE_AR @ 0xA41A（SRAM/间接，dword 访问）
raw = ocp_read(0xA41A, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 FUN_ADDR（读-改-写，保持其余位不变）
ocp_write(0xA41A, MCU_USB, BE_DWORD, val | FUN_ADDR)
```

##### `0xA41C` OCP_EEE_DATA　[私有]

- **域**：SRAM/间接　**访问宽度**：dword　**属性**：私有
- **功能**：EEE 间接访问数据寄存器，配合 OCP_EEE_AR 读写 EEE 参数。

**操作举例**

```python
# 读 OCP_EEE_DATA @ 0xA41C（SRAM/间接，dword 访问）
raw = ocp_read(0xA41C, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 写回（PRV）
ocp_write(0xA41C, MCU_USB, BE_DWORD, val)
```

##### `0xA432` OCP_EEE_CFG　[私有]

- **域**：SRAM/间接　**访问宽度**：dword　**属性**：私有
- **功能**：EEE 配置。EEE10_EN 使能 10M EEE；CTAP_SHORT_EN 使能线缆抽头/短距检测。

| 位段 | 值 |
|---|---|
| CTAP_SHORT_EN | 0x0040 |
| EEE10_EN | 0x0010 |

**操作举例**

```python
# 读 OCP_EEE_CFG @ 0xA432（SRAM/间接，dword 访问）
raw = ocp_read(0xA432, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 CTAP_SHORT_EN（读-改-写，保持其余位不变）
ocp_write(0xA432, MCU_USB, BE_DWORD, val | CTAP_SHORT_EN)
```

##### `0xA5C4` OCP_EEE_ABLE　[私有]

- **域**：SRAM/间接　**访问宽度**：dword　**属性**：私有
- **功能**：本端 EEE 能力寄存器（支持的速率能力）。

**操作举例**

```python
# 读 OCP_EEE_ABLE @ 0xA5C4（SRAM/间接，dword 访问）
raw = ocp_read(0xA5C4, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 写回（PRV）
ocp_write(0xA5C4, MCU_USB, BE_DWORD, val)
```

##### `0xA5D0` OCP_EEE_ADV　[私有]

- **域**：SRAM/间接　**访问宽度**：dword　**属性**：私有
- **功能**：EEE 通告(advertise)寄存器，自协商时通告 EEE 能力。

**操作举例**

```python
# 读 OCP_EEE_ADV @ 0xA5D0（SRAM/间接，dword 访问）
raw = ocp_read(0xA5D0, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 写回（PRV）
ocp_write(0xA5D0, MCU_USB, BE_DWORD, val)
```

##### `0xA5D2` OCP_EEE_LPABLE　[私有]

- **域**：SRAM/间接　**访问宽度**：dword　**属性**：私有
- **功能**：链路伙伴 EEE 能力(link partner ability)寄存器。

**操作举例**

```python
# 读 OCP_EEE_LPABLE @ 0xA5D2（SRAM/间接，dword 访问）
raw = ocp_read(0xA5D2, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 写回（PRV）
ocp_write(0xA5D2, MCU_USB, BE_DWORD, val)
```

##### `0xA6D0` OCP_EEE_LPABLE2　[私有]

- **域**：SRAM/间接　**访问宽度**：dword　**属性**：私有
- **功能**：第二组链路伙伴 EEE 能力（高速率页）。

**操作举例**

```python
# 读 OCP_EEE_LPABLE2 @ 0xA6D0（SRAM/间接，dword 访问）
raw = ocp_read(0xA6D0, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 写回（PRV）
ocp_write(0xA6D0, MCU_USB, BE_DWORD, val)
```

##### `0xA6D4` OCP_EEE_ADV2　[私有]

- **域**：SRAM/间接　**访问宽度**：dword　**属性**：私有
- **功能**：第二组 EEE 通告（高速率页）。

**操作举例**

```python
# 读 OCP_EEE_ADV2 @ 0xA6D4（SRAM/间接，dword 访问）
raw = ocp_read(0xA6D4, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 写回（PRV）
ocp_write(0xA6D4, MCU_USB, BE_DWORD, val)
```

##### `0xA6EC` OCP_EEE_ABLE2　[私有]

- **域**：SRAM/间接　**访问宽度**：dword　**属性**：私有
- **功能**：第二组本端 EEE 能力（高速率页）。

**操作举例**

```python
# 读 OCP_EEE_ABLE2 @ 0xA6EC（SRAM/间接，dword 访问）
raw = ocp_read(0xA6EC, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 写回（PRV）
ocp_write(0xA6EC, MCU_USB, BE_DWORD, val)
```

##### `0xE040` PLA_EEE_CR　[公开]

- **域**：PLA(以太网)　**访问宽度**：dword　**属性**：公开
- **功能**：EEE 控制。EEE_RX_EN/EEE_TX_EN 使能接收/发送节能。

| 位段 | 值 |
|---|---|
| EEE_RX_EN | 0x0001 |
| EEE_TX_EN | 0x0002 |

**操作举例**

```python
# 读 PLA_EEE_CR @ 0xE040（PLA(以太网)，dword 访问）
raw = ocp_read(0xE040, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 EEE_RX_EN（读-改-写，保持其余位不变）
ocp_write(0xE040, MCU_PLA, BE_DWORD, val | EEE_RX_EN)
```

##### `0xE04C` PLA_EEE_TXTWSYS　[私有]

- **域**：PLA(以太网)　**访问宽度**：word　**属性**：私有
- **功能**：EEE TWSI/系统发送定时器。

**操作举例**

```python
# 读 PLA_EEE_TXTWSYS @ 0xE04C（PLA(以太网)，word 访问）
raw = ocp_read(0xE04C, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 写回（PRV）
ocp_write(0xE04C, MCU_PLA, BE_WORD, val)
```

##### `0xE058` PLA_EEE_TXTWSYS_2P5G　[私有]

- **域**：PLA(以太网)　**访问宽度**：word　**属性**：私有
- **功能**：2.5G 速率 EEE 发送定时器。

**操作举例**

```python
# 读 PLA_EEE_TXTWSYS_2P5G @ 0xE058（PLA(以太网)，word 访问）
raw = ocp_read(0xE058, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 写回（PRV）
ocp_write(0xE058, MCU_PLA, BE_WORD, val)
```

#### G9 USB/模拟 PHY、AFE 与 ADC（14 项）

##### `0xB41E` USB_USB2PHY　[私有]

- **域**：USB　**访问宽度**：dword　**属性**：私有
- **功能**：USB2.0 PHY 控制。USB2PHY_SUSPEND 挂起 PHY；USB2PHY_L1 进入 L1 低功耗。

| 位段 | 值 |
|---|---|
| USB2PHY_SUSPEND | 0x0001 |
| USB2PHY_L1 | 0x0002 |

**操作举例**

```python
# 读 USB_USB2PHY @ 0xB41E（USB，dword 访问）
raw = ocp_read(0xB41E, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 USB2PHY_SUSPEND（读-改-写，保持其余位不变）
ocp_write(0xB41E, MCU_USB, BE_DWORD, val | USB2PHY_SUSPEND)
```

##### `0xB426` USB_SSPHYLINK1　[私有]

- **域**：USB　**访问宽度**：dword　**属性**：私有
- **功能**：SuperSpeed PHY 链路控制1。DELAY_PHY_PWR_CHG 延迟 PHY 电源切换以稳定。

| 位段 | 值 |
|---|---|
| DELAY_PHY_PWR_CHG | BIT(1) |

**操作举例**

```python
# 读 USB_SSPHYLINK1 @ 0xB426（USB，dword 访问）
raw = ocp_read(0xB426, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 DELAY_PHY_PWR_CHG（读-改-写，保持其余位不变）
ocp_write(0xB426, MCU_USB, BE_DWORD, val | DELAY_PHY_PWR_CHG)
```

##### `0xB428` USB_SSPHYLINK2　[私有]

- **域**：USB　**访问宽度**：word　**属性**：私有
- **功能**：SuperSpeed PHY 链路控制2。pwd_dn_scale_mask 设置掉电/下电比例参数。

| 位段 | 值 |
|---|---|
| pwd_dn_scale_mask | 0x3ffe |

**操作举例**

```python
# 读 USB_SSPHYLINK2 @ 0xB428（USB，word 访问）
raw = ocp_read(0xB428, MCU_USB, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 置位 pwd_dn_scale_mask（读-改-写，保持其余位不变）
ocp_write(0xB428, MCU_USB, BE_WORD, val | pwd_dn_scale_mask)
```

##### `0xB460` USB_U2P3_CTRL　[私有]

- **域**：USB　**访问宽度**：dword　**属性**：私有
- **功能**：USB2-PHY3/U2P3 电源控制。U2P3_ENABLE 使能该电源域；RX_DETECT8 接收器检测。

| 位段 | 值 |
|---|---|
| U2P3_ENABLE | 0x0001 |
| RX_DETECT8 | BIT(3) |

**操作举例**

```python
# 读 USB_U2P3_CTRL @ 0xB460（USB，dword 访问）
raw = ocp_read(0xB460, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 U2P3_ENABLE（读-改-写，保持其余位不变）
ocp_write(0xB460, MCU_USB, BE_DWORD, val | U2P3_ENABLE)
```

##### `0xB808` USB_DEV_STAT　[公开]

- **域**：USB　**访问宽度**：dword　**属性**：公开
- **功能**：USB 设备连接状态。STAT_SPEED_MASK 取当前 USB 速率：HIGH(高速)、FULL(全速)等。

| 位段 | 值 |
|---|---|
| STAT_SPEED_MASK | 0x0006 |
| STAT_SPEED_HIGH | 0x0000 |
| STAT_SPEED_FULL | 0x0002 |

**操作举例**

```python
# 读 USB_DEV_STAT @ 0xB808（USB，dword 访问）
raw = ocp_read(0xB808, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 STAT_SPEED_MASK（读-改-写，保持其余位不变）
ocp_write(0xB808, MCU_USB, BE_DWORD, val | STAT_SPEED_MASK)
```

##### `0xBC06` OCP_ADC_CFG　[私有]

- **域**：SRAM/间接　**访问宽度**：dword　**属性**：私有
- **功能**：ADC 模拟前端配置。ADC_EN 使能模数转换；CKADSEL_L 时钟/ADC 选择；EN_EMI_L 降低 EMI。

| 位段 | 值 |
|---|---|
| CKADSEL_L | 0x0100 |
| ADC_EN | 0x0080 |
| EN_EMI_L | 0x0040 |

**操作举例**

```python
# 读 OCP_ADC_CFG @ 0xBC06（SRAM/间接，dword 访问）
raw = ocp_read(0xBC06, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 CKADSEL_L（读-改-写，保持其余位不变）
ocp_write(0xBC06, MCU_USB, BE_DWORD, val | CKADSEL_L)
```

##### `0xBCFC` OCP_ADC_IOFFSET　[私有]

- **域**：SRAM/间接　**访问宽度**：dword　**属性**：私有
- **功能**：ADC 电流偏置偏移校准寄存器。

**操作举例**

```python
# 读 OCP_ADC_IOFFSET @ 0xBCFC（SRAM/间接，dword 访问）
raw = ocp_read(0xBCFC, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 写回（PRV）
ocp_write(0xBCFC, MCU_USB, BE_DWORD, val)
```

##### `0xD388` PLA_UPHY_TIMER　[私有]

- **域**：PLA(以太网)　**访问宽度**：word　**属性**：私有
- **功能**：USB PHY 定时器。

**操作举例**

```python
# 读 PLA_UPHY_TIMER @ 0xD388（PLA(以太网)，word 访问）
raw = ocp_read(0xD388, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 写回（PRV）
ocp_write(0xD388, MCU_PLA, BE_WORD, val)
```

##### `0xD406` USB_USB_CTRL　[私有]

- **域**：USB　**访问宽度**：dword　**属性**：私有
- **功能**：USB 控制。CDC_ECM_EN 使能 ECM；RX_AGG_DISABLE 禁聚合；RX_ZERO_EN；RX_HDR32_EN 32 位头；RX_END_TRANSFER_EN 结束传输。

| 位段 | 值 |
|---|---|
| CDC_ECM_EN | BIT(3) |
| RX_AGG_DISABLE | 0x0010 |
| RX_ZERO_EN | 0x0080 |
| RX_HDR32_EN | BIT(10) |
| RX_END_TRANSFER_EN | BIT(11) |

**操作举例**

```python
# 读 USB_USB_CTRL @ 0xD406（USB，dword 访问）
raw = ocp_read(0xD406, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 CDC_ECM_EN（读-改-写，保持其余位不变）
ocp_write(0xD406, MCU_USB, BE_DWORD, val | CDC_ECM_EN)
```

##### `0xD408` USB_PHY_CTRL　[私有]

- **域**：USB　**访问宽度**：dword　**属性**：私有
- **功能**：USB PHY 控制寄存器。

**操作举例**

```python
# 读 USB_PHY_CTRL @ 0xD408（USB，dword 访问）
raw = ocp_read(0xD408, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 写回（PRV）
ocp_write(0xD408, MCU_USB, BE_DWORD, val)
```

##### `0xD480` USB_UPHY3_MDCMDIO　[私有]

- **域**：USB　**访问宽度**：dword　**属性**：私有
- **功能**：USB PHY3 MDCMDIO 接口控制。

**操作举例**

```python
# 读 USB_UPHY3_MDCMDIO @ 0xD480（USB，dword 访问）
raw = ocp_read(0xD480, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 写回（PRV）
ocp_write(0xD480, MCU_USB, BE_DWORD, val)
```

##### `0xD490` USB_TOLERANCE　[私有]

- **域**：USB　**访问宽度**：dword　**属性**：私有
- **功能**：电气容差/信号补偿配置。

**操作举例**

```python
# 读 USB_TOLERANCE @ 0xD490（USB，dword 访问）
raw = ocp_read(0xD490, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 写回（PRV）
ocp_write(0xD490, MCU_USB, BE_DWORD, val)
```

##### `0xD824` USB_AFE_CTRL2　[私有]

- **域**：USB　**访问宽度**：dword　**属性**：私有
- **功能**：模拟前端控制2。SEN_VAL_MASK 检测值；SEN_VAL_NORMAL 正常检测；SEL_RXIDLE 选择接收空闲。

| 位段 | 值 |
|---|---|
| SEN_VAL_MASK | 0xf800 |
| SEN_VAL_NORMAL | 0xa000 |
| SEL_RXIDLE | 0x0100 |

**操作举例**

```python
# 读 USB_AFE_CTRL2 @ 0xD824（USB，dword 访问）
raw = ocp_read(0xD824, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 SEN_VAL_MASK（读-改-写，保持其余位不变）
ocp_write(0xD824, MCU_USB, BE_DWORD, val | SEN_VAL_MASK)
```

##### `0xD826` USB_UPHY_XTAL　[私有]

- **域**：USB　**访问宽度**：dword　**属性**：私有
- **功能**：USB PHY/晶振控制。OOBS_POLLING 带外轮询。

| 位段 | 值 |
|---|---|
| OOBS_POLLING | BIT(8) |

**操作举例**

```python
# 读 USB_UPHY_XTAL @ 0xD826（USB，dword 访问）
raw = ocp_read(0xD826, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 OOBS_POLLING（读-改-写，保持其余位不变）
ocp_write(0xD826, MCU_USB, BE_DWORD, val | OOBS_POLLING)
```

#### G10 数据聚合 / DMA / BMU（24 项）

##### `0xB464` USB_CSR_DUMMY1　[私有]

- **域**：USB　**访问宽度**：dword　**属性**：私有
- **功能**：CSR 测试/功能寄存器1。DYNAMIC_BURST 使能动态突发传输以提升总线效率。

| 位段 | 值 |
|---|---|
| DYNAMIC_BURST | 0x0001 |

**操作举例**

```python
# 读 USB_CSR_DUMMY1 @ 0xB464（USB，dword 访问）
raw = ocp_read(0xB464, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 DYNAMIC_BURST（读-改-写，保持其余位不变）
ocp_write(0xB464, MCU_USB, BE_DWORD, val | DYNAMIC_BURST)
```

##### `0xB466` USB_CSR_DUMMY2　[私有]

- **域**：USB　**访问宽度**：dword　**属性**：私有
- **功能**：CSR 测试/功能寄存器2。EP4_FULL_FC 使能端点满时流控。

| 位段 | 值 |
|---|---|
| EP4_FULL_FC | 0x0001 |

**操作举例**

```python
# 读 USB_CSR_DUMMY2 @ 0xB466（USB，dword 访问）
raw = ocp_read(0xB466, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 EP4_FULL_FC（读-改-写，保持其余位不变）
ocp_write(0xB466, MCU_USB, BE_DWORD, val | EP4_FULL_FC)
```

##### `0xCBF8` USB_CONNECT_TIMER　[私有]

- **域**：USB　**访问宽度**：word　**属性**：私有
- **功能**：连接定时器。

**操作举例**

```python
# 读 USB_CONNECT_TIMER @ 0xCBF8（USB，word 访问）
raw = ocp_read(0xCBF8, MCU_USB, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 写回（PRV）
ocp_write(0xCBF8, MCU_USB, BE_WORD, val)
```

##### `0xCBFC` USB_MSC_TIMER　[私有]

- **域**：USB　**访问宽度**：word　**属性**：私有
- **功能**：MSC(自动安装/大容量存储)定时器。

**操作举例**

```python
# 读 USB_MSC_TIMER @ 0xCBFC（USB，word 访问）
raw = ocp_read(0xCBFC, MCU_USB, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 写回（PRV）
ocp_write(0xCBFC, MCU_USB, BE_WORD, val)
```

##### `0xCFC0` USB_BURST_SIZE　[私有]

- **域**：USB　**访问宽度**：word　**属性**：私有
- **功能**：突发传输尺寸配置。

**操作举例**

```python
# 读 USB_BURST_SIZE @ 0xCFC0（USB，word 访问）
raw = ocp_read(0xCFC0, MCU_USB, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 写回（PRV）
ocp_write(0xCFC0, MCU_USB, BE_WORD, val)
```

##### `0xCFEE` USB_ECM_OPTION　[私有]

- **域**：USB　**访问宽度**：dword　**属性**：私有
- **功能**：ECM 选项。BYPASS_MAC_RESET 旁路 MAC 复位。

| 位段 | 值 |
|---|---|
| BYPASS_MAC_RESET | BIT(5) |

**操作举例**

```python
# 读 USB_ECM_OPTION @ 0xCFEE（USB，dword 访问）
raw = ocp_read(0xCFEE, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 BYPASS_MAC_RESET（读-改-写，保持其余位不变）
ocp_write(0xCFEE, MCU_USB, BE_DWORD, val | BYPASS_MAC_RESET)
```

##### `0xCFEF` USB_CSTMR　[私有]

- **域**：USB　**访问宽度**：byte　**属性**：私有
- **功能**：客户/定时器寄存器。FORCE_SUPER 强制 SuperSpeed。

| 位段 | 值 |
|---|---|
| FORCE_SUPER | BIT(0) |

**操作举例**

```python
# 读 USB_CSTMR @ 0xCFEF（USB，byte 访问）
raw = ocp_read(0xCFEF, MCU_USB, BE_BYTE, 1)
val = raw[0]
# 置位 FORCE_SUPER（读-改-写，保持其余位不变）
ocp_write(0xCFEF, MCU_USB, BE_BYTE, val | FORCE_SUPER)
```

##### `0xD1A0` PLA_BDC_CR　[私有]

- **域**：PLA(以太网)　**访问宽度**：dword　**属性**：私有
- **功能**：BDC/批量控制。ALDPS_PROXY_MODE 节能代理模式。

| 位段 | 值 |
|---|---|
| ALDPS_PROXY_MODE | 0x0001 |

**操作举例**

```python
# 读 PLA_BDC_CR @ 0xD1A0（PLA(以太网)，dword 访问）
raw = ocp_read(0xD1A0, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 ALDPS_PROXY_MODE（读-改-写，保持其余位不变）
ocp_write(0xD1A0, MCU_PLA, BE_DWORD, val | ALDPS_PROXY_MODE)
```

##### `0xD26B` USB_ECM_OP　[私有]

- **域**：USB　**访问宽度**：dword　**属性**：私有
- **功能**：ECM 操作。EN_ALL_SPEED 使能所有速率。

| 位段 | 值 |
|---|---|
| EN_ALL_SPEED | BIT(0) |

**操作举例**

```python
# 读 USB_ECM_OP @ 0xD26B（USB，dword 访问）
raw = ocp_read(0xD26B, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 EN_ALL_SPEED（读-改-写，保持其余位不变）
ocp_write(0xD26B, MCU_USB, BE_DWORD, val | EN_ALL_SPEED)
```

##### `0xD340` USB_FC_TIMER　[私有]

- **域**：USB　**访问宽度**：word　**属性**：私有
- **功能**：流控(Flow Control)定时器。CTRL_TIMER_EN 使能定时，用于 pause/流控帧计时。

| 位段 | 值 |
|---|---|
| CTRL_TIMER_EN | BIT(15) |

**操作举例**

```python
# 读 USB_FC_TIMER @ 0xD340（USB，word 访问）
raw = ocp_read(0xD340, MCU_USB, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 置位 CTRL_TIMER_EN（读-改-写，保持其余位不变）
ocp_write(0xD340, MCU_USB, BE_WORD, val | CTRL_TIMER_EN)
```

##### `0xD40A` USB_TX_AGG　[私有]

- **域**：USB　**访问宽度**：byte　**属性**：私有
- **功能**：发送聚合控制。TX_AGG_MAX_THRESHOLD 聚合最大阈值。

| 位段 | 值 |
|---|---|
| TX_AGG_MAX_THRESHOLD | 0x03 |

**操作举例**

```python
# 读 USB_TX_AGG @ 0xD40A（USB，byte 访问）
raw = ocp_read(0xD40A, MCU_USB, BE_BYTE, 1)
val = raw[0]
# 置位 TX_AGG_MAX_THRESHOLD（读-改-写，保持其余位不变）
ocp_write(0xD40A, MCU_USB, BE_BYTE, val | TX_AGG_MAX_THRESHOLD)
```

##### `0xD40C` USB_RX_BUF_TH　[私有]

- **域**：USB　**访问宽度**：dword　**属性**：私有
- **功能**：接收缓冲阈值，按 USB 速率(SS/HS/慢)设置阈值与 B 参数。

| 位段 | 值 |
|---|---|
| RX_THR_SUPPER | 0x0c350180 |
| RX_THR_HIGH | 0x7a120180 |
| RX_THR_SLOW | 0xffff0180 |
| RX_THR_B | 0x00010001 |

**操作举例**

```python
# 读 USB_RX_BUF_TH @ 0xD40C（USB，dword 访问）
raw = ocp_read(0xD40C, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 RX_THR_SUPPER（读-改-写，保持其余位不变）
ocp_write(0xD40C, MCU_USB, BE_DWORD, val | RX_THR_SUPPER)
```

##### `0xD428` USB_USB_TIMER　[私有]

- **域**：USB　**访问宽度**：dword　**属性**：私有
- **功能**：USB 定时器。

**操作举例**

```python
# 读 USB_USB_TIMER @ 0xD428（USB，dword 访问）
raw = ocp_read(0xD428, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 写回（PRV）
ocp_write(0xD428, MCU_USB, BE_DWORD, val)
```

##### `0xD42C` USB_RX_EARLY_TIMEOUT　[私有]

- **域**：USB　**访问宽度**：word　**属性**：私有
- **功能**：接收提前超时/合并(coalesce)定时，按速率设置等待时间。

| 位段 | 值 |
|---|---|
| COALESCE_SUPER | 85000U |
| COALESCE_HIGH | 250000U |
| COALESCE_SLOW | 524280U |

**操作举例**

```python
# 读 USB_RX_EARLY_TIMEOUT @ 0xD42C（USB，word 访问）
raw = ocp_read(0xD42C, MCU_USB, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 置位 COALESCE_SUPER（读-改-写，保持其余位不变）
ocp_write(0xD42C, MCU_USB, BE_WORD, val | COALESCE_SUPER)
```

##### `0xD42E` USB_RX_EARLY_SIZE　[私有]

- **域**：USB　**访问宽度**：word　**属性**：私有
- **功能**：接收提前尺寸阈值。

**操作举例**

```python
# 读 USB_RX_EARLY_SIZE @ 0xD42E（USB，word 访问）
raw = ocp_read(0xD42E, MCU_USB, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 写回（PRV）
ocp_write(0xD42E, MCU_USB, BE_WORD, val)
```

##### `0xD432` USB_RX_EXTRA_AGGR_TMR　[私有]

- **域**：USB　**访问宽度**：word　**属性**：私有
- **功能**：额外接收聚合定时器。

**操作举例**

```python
# 读 USB_RX_EXTRA_AGGR_TMR @ 0xD432（USB，word 访问）
raw = ocp_read(0xD432, MCU_USB, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 写回（PRV）
ocp_write(0xD432, MCU_USB, BE_WORD, val)
```

##### `0xD434` USB_TX_DMA　[私有]

- **域**：USB　**访问宽度**：dword　**属性**：私有
- **功能**：发送 DMA 控制。TEST_MODE_DISABLE 退出测试模式；TX_SIZE_ADJUST1 发送尺寸调整。

| 位段 | 值 |
|---|---|
| TEST_MODE_DISABLE | 0x00000001 |
| TX_SIZE_ADJUST1 | 0x00000100 |

**操作举例**

```python
# 读 USB_TX_DMA @ 0xD434（USB，dword 访问）
raw = ocp_read(0xD434, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 TEST_MODE_DISABLE（读-改-写，保持其余位不变）
ocp_write(0xD434, MCU_USB, BE_DWORD, val | TEST_MODE_DISABLE)
```

##### `0xD437` USB_UPT_RXDMA_OWN　[私有]

- **域**：USB　**访问宽度**：byte　**属性**：私有
- **功能**：USB 接收 DMA 归属。OWN_UPDATE/OWN_CLEAR 更新/清除归属位。

| 位段 | 值 |
|---|---|
| OWN_UPDATE | BIT(0) |
| OWN_CLEAR | BIT(1) |

**操作举例**

```python
# 读 USB_UPT_RXDMA_OWN @ 0xD437（USB，byte 访问）
raw = ocp_read(0xD437, MCU_USB, BE_BYTE, 1)
val = raw[0]
# 置位 OWN_UPDATE（读-改-写，保持其余位不变）
ocp_write(0xD437, MCU_USB, BE_BYTE, val | OWN_UPDATE)
```

##### `0xD4B0` USB_BMU_RESET　[私有]

- **域**：USB　**访问宽度**：dword　**属性**：私有
- **功能**：缓冲管理单元复位。BMU_RESET_EP_IN/OUT 复位输入/输出端点。

| 位段 | 值 |
|---|---|
| BMU_RESET_EP_IN | 0x01 |
| BMU_RESET_EP_OUT | 0x02 |

**操作举例**

```python
# 读 USB_BMU_RESET @ 0xD4B0（USB，dword 访问）
raw = ocp_read(0xD4B0, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 BMU_RESET_EP_IN（读-改-写，保持其余位不变）
ocp_write(0xD4B0, MCU_USB, BE_DWORD, val | BMU_RESET_EP_IN)
```

##### `0xD4B4` USB_BMU_CONFIG　[私有]

- **域**：USB　**访问宽度**：dword　**属性**：私有
- **功能**：BMU 配置。ACT_ODMA 激活输出 DMA。

| 位段 | 值 |
|---|---|
| ACT_ODMA | BIT(1) |

**操作举例**

```python
# 读 USB_BMU_CONFIG @ 0xD4B4（USB，dword 访问）
raw = ocp_read(0xD4B4, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 ACT_ODMA（读-改-写，保持其余位不变）
ocp_write(0xD4B4, MCU_USB, BE_DWORD, val | ACT_ODMA)
```

##### `0xD4EE` USB_RX_AGGR_NUM　[私有]

- **域**：USB　**访问宽度**：dword　**属性**：私有
- **功能**：接收聚合数量。RX_AGGR_NUM_MASK 最大聚合帧数。

| 位段 | 值 |
|---|---|
| RX_AGGR_NUM_MASK | 0x1ff |

**操作举例**

```python
# 读 USB_RX_AGGR_NUM @ 0xD4EE（USB，dword 访问）
raw = ocp_read(0xD4EE, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 RX_AGGR_NUM_MASK（读-改-写，保持其余位不变）
ocp_write(0xD4EE, MCU_USB, BE_DWORD, val | RX_AGGR_NUM_MASK)
```

##### `0xD5D6` USB_ADV_ADDR　[私有]

- **域**：USB　**访问宽度**：word　**属性**：私有
- **功能**：高级命令地址寄存器。

**操作举例**

```python
# 读 USB_ADV_ADDR @ 0xD5D6（USB，word 访问）
raw = ocp_read(0xD5D6, MCU_USB, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 写回（PRV）
ocp_write(0xD5D6, MCU_USB, BE_WORD, val)
```

##### `0xD5D8` USB_ADV_DATA　[私有]

- **域**：USB　**访问宽度**：dword　**属性**：私有
- **功能**：高级命令数据寄存器。

**操作举例**

```python
# 读 USB_ADV_DATA @ 0xD5D8（USB，dword 访问）
raw = ocp_read(0xD5D8, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 写回（PRV）
ocp_write(0xD5D8, MCU_USB, BE_DWORD, val)
```

##### `0xD5DC` USB_ADV_CMD　[私有]

- **域**：USB　**访问宽度**：word　**属性**：私有
- **功能**：高级命令。ADV_CMD_BUSY/WR 忙与写；ADV_CMD_BMU/IP 选择 BMU/IP 目标。

| 位段 | 值 |
|---|---|
| ADV_CMD_BUSY | BIT(0) |
| ADV_CMD_WR | BIT(1) |
| ADV_CMD_BMU | 0 |
| ADV_CMD_IP | BIT(2) |

**操作举例**

```python
# 读 USB_ADV_CMD @ 0xD5DC（USB，word 访问）
raw = ocp_read(0xD5DC, MCU_USB, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 置位 ADV_CMD_BUSY（读-改-写，保持其余位不变）
ocp_write(0xD5DC, MCU_USB, BE_WORD, val | ADV_CMD_BUSY)
```

#### G11 固件版本与控制（9 项）

##### `0x801E` SRAM_GPHY_FW_VER　[私有]

- **域**：SRAM/间接　**访问宽度**：dword　**属性**：私有
- **功能**：千兆/2.5G PHY 内部 SRAM 固件(ramcode)版本号，驱动据此判断是否需要下发更新补丁。

**操作举例**

```python
# 读 SRAM_GPHY_FW_VER @ 0x801E（SRAM/间接，dword 访问）
raw = ocp_read(0x801E, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 写回（PRV）
ocp_write(0x801E, MCU_USB, BE_DWORD, val)
```

##### `0xCD54` USB_OUTER_FW_VER　[私有]

- **域**：USB　**访问宽度**：dword　**属性**：私有
- **功能**：外部(outer)固件版本号。

**操作举例**

```python
# 读 USB_OUTER_FW_VER @ 0xCD54（USB，dword 访问）
raw = ocp_read(0xCD54, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 写回（PRV）
ocp_write(0xCD54, MCU_USB, BE_DWORD, val)
```

##### `0xCFCA` USB_FW_FIX_EN0　[私有]

- **域**：USB　**访问宽度**：dword　**属性**：私有
- **功能**：固件修复使能0。FW_FIX_SUSPEND 挂起相关修复。

| 位段 | 值 |
|---|---|
| FW_FIX_SUSPEND | BIT(14) |

**操作举例**

```python
# 读 USB_FW_FIX_EN0 @ 0xCFCA（USB，dword 访问）
raw = ocp_read(0xCFCA, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 FW_FIX_SUSPEND（读-改-写，保持其余位不变）
ocp_write(0xCFCA, MCU_USB, BE_DWORD, val | FW_FIX_SUSPEND)
```

##### `0xCFCC` USB_FW_FIX_EN1　[私有]

- **域**：USB　**访问宽度**：dword　**属性**：私有
- **功能**：固件修复使能1。FW_IP_RESET_EN IP 复位修复。

| 位段 | 值 |
|---|---|
| FW_IP_RESET_EN | BIT(9) |

**操作举例**

```python
# 读 USB_FW_FIX_EN1 @ 0xCFCC（USB，dword 访问）
raw = ocp_read(0xCFCC, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 FW_IP_RESET_EN（读-改-写，保持其余位不变）
ocp_write(0xCFCC, MCU_USB, BE_DWORD, val | FW_IP_RESET_EN)
```

##### `0xCFD6` USB_FW_PLA_VER　[私有]

- **域**：USB　**访问宽度**：byte/word　**属性**：私有
- **功能**：PLA 域固件版本。

**操作举例**

```python
# 读 USB_FW_PLA_VER @ 0xCFD6（USB，byte/word 访问）
raw = ocp_read(0xCFD6, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 写回（PRV）
ocp_write(0xCFD6, MCU_USB, BE_DWORD, val)
```

##### `0xCFD7` USB_FW_USB_VER　[私有]

- **域**：USB　**访问宽度**：byte　**属性**：私有
- **功能**：USB 域固件版本。

**操作举例**

```python
# 读 USB_FW_USB_VER @ 0xCFD7（USB，byte 访问）
raw = ocp_read(0xCFD7, MCU_USB, BE_BYTE, 1)
val = raw[0]
# 写回（PRV）
ocp_write(0xCFD7, MCU_USB, BE_BYTE, val)
```

##### `0xD334` USB_FW_CTRL　[私有]

- **域**：USB　**访问宽度**：dword　**属性**：私有
- **功能**：固件控制。AUTO_SPEEDUP 自动加速；FLOW_CTRL_PATCH_OPT/2 流控补丁选项。

| 位段 | 值 |
|---|---|
| FLOW_CTRL_PATCH_OPT | BIT(1) |
| AUTO_SPEEDUP | BIT(3) |
| FLOW_CTRL_PATCH_2 | BIT(8) |

**操作举例**

```python
# 读 USB_FW_CTRL @ 0xD334（USB，dword 访问）
raw = ocp_read(0xD334, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 FLOW_CTRL_PATCH_OPT（读-改-写，保持其余位不变）
ocp_write(0xD334, MCU_USB, BE_DWORD, val | FLOW_CTRL_PATCH_OPT)
```

##### `0xD3CC` USB_OUTSIDE_FW_VER　[私有]

- **域**：USB　**访问宽度**：dword　**属性**：私有
- **功能**：外部/外部加载固件版本。

**操作举例**

```python
# 读 USB_OUTSIDE_FW_VER @ 0xD3CC（USB，dword 访问）
raw = ocp_read(0xD3CC, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 写回（PRV）
ocp_write(0xD3CC, MCU_USB, BE_DWORD, val)
```

##### `0xD4E8` USB_FW_TASK　[私有]

- **域**：USB　**访问宽度**：dword　**属性**：私有
- **功能**：固件任务控制。FC_PATCH_TASK 流控补丁任务。

| 位段 | 值 |
|---|---|
| FC_PATCH_TASK | BIT(1) |

**操作举例**

```python
# 读 USB_FW_TASK @ 0xD4E8（USB，dword 访问）
raw = ocp_read(0xD4E8, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 FC_PATCH_TASK（读-改-写，保持其余位不变）
ocp_write(0xD4E8, MCU_USB, BE_DWORD, val | FC_PATCH_TASK)
```

#### G12 eFuse（3 项）

##### `0xCFDB` USB_EFUSE　[私有]

- **域**：USB　**访问宽度**：byte　**属性**：私有
- **功能**：USB 侧 eFuse 控制。PASS_THRU_MASK 直通掩码。

| 位段 | 值 |
|---|---|
| PASS_THRU_MASK | BIT(0) |

**操作举例**

```python
# 读 USB_EFUSE @ 0xCFDB（USB，byte 访问）
raw = ocp_read(0xCFDB, MCU_USB, BE_BYTE, 1)
val = raw[0]
# 置位 PASS_THRU_MASK（读-改-写，保持其余位不变）
ocp_write(0xCFDB, MCU_USB, BE_BYTE, val | PASS_THRU_MASK)
```

##### `0xDD00` PLA_EFUSE_DATA　[私有]

- **域**：PLA(以太网)　**访问宽度**：word　**属性**：私有
- **功能**：eFuse 数据寄存器。

**操作举例**

```python
# 读 PLA_EFUSE_DATA @ 0xDD00（PLA(以太网)，word 访问）
raw = ocp_read(0xDD00, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 写回（PRV）
ocp_write(0xDD00, MCU_PLA, BE_WORD, val)
```

##### `0xDD02` PLA_EFUSE_CMD　[私有]

- **域**：PLA(以太网)　**访问宽度**：word　**属性**：私有
- **功能**：eFuse 命令。EFUSE_READ_CMD 读命令；EFUSE_DATA_BIT16 第16位。

| 位段 | 值 |
|---|---|
| EFUSE_READ_CMD | BIT(15) |
| EFUSE_DATA_BIT16 | BIT(7) |

**操作举例**

```python
# 读 PLA_EFUSE_CMD @ 0xDD02（PLA(以太网)，word 访问）
raw = ocp_read(0xDD02, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 置位 EFUSE_READ_CMD（读-改-写，保持其余位不变）
ocp_write(0xDD02, MCU_PLA, BE_WORD, val | EFUSE_READ_CMD)
```

#### G13 LED 控制（2 项）

##### `0xDD90` PLA_LEDSEL　[公开]

- **域**：PLA(以太网)　**访问宽度**：dword　**属性**：公开
- **功能**：LED 选择寄存器(0xDD90)，配置各 LED 引脚的链路/活动/速率动作。

**操作举例**

```python
# 读 PLA_LEDSEL @ 0xDD90（PLA(以太网)，dword 访问）
raw = ocp_read(0xDD90, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 写回（PUB）
ocp_write(0xDD90, MCU_PLA, BE_DWORD, val)
```

##### `0xDD92` PLA_LED_FEATURE　[私有]

- **域**：PLA(以太网)　**访问宽度**：dword　**属性**：私有
- **功能**：LED 功能/模式控制，LED_MODE_MASK 选择 LED 模式。

| 位段 | 值 |
|---|---|
| LED_MODE_MASK | 0x0700 |

**操作举例**

```python
# 读 PLA_LED_FEATURE @ 0xDD92（PLA(以太网)，dword 访问）
raw = ocp_read(0xDD92, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 LED_MODE_MASK（读-改-写，保持其余位不变）
ocp_write(0xDD92, MCU_PLA, BE_DWORD, val | LED_MODE_MASK)
```

#### G14 隐藏调试：断点 / MACDBG（30 项）

##### `0xD38C` PLA_MACDBG_PRE　[隐藏]

- **域**：PLA(以太网)　**访问宽度**：word　**属性**：隐藏
- **功能**：MAC 调试(前置)。DEBUG_OE 调试输出使能；DEBUG_LTSSM 选择 LTSSM 调试信号。

| 位段 | 值 |
|---|---|
| DEBUG_OE | BIT(0) |
| DEBUG_LTSSM | 0x0082 |

**操作举例**

```python
# 读 PLA_MACDBG_PRE @ 0xD38C（PLA(以太网)，word 访问）
raw = ocp_read(0xD38C, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 置位 DEBUG_OE（读-改-写，保持其余位不变）
ocp_write(0xD38C, MCU_PLA, BE_WORD, val | DEBUG_OE)
```

##### `0xD38E` PLA_MACDBG_POST　[隐藏]

- **域**：PLA(以太网)　**访问宽度**：word　**属性**：隐藏
- **功能**：MAC 调试(后置)，同上，用于内部状态机 LTSSM 观测。

| 位段 | 值 |
|---|---|
| DEBUG_OE | BIT(0) |
| DEBUG_LTSSM | 0x0082 |

**操作举例**

```python
# 读 PLA_MACDBG_POST @ 0xD38E（PLA(以太网)，word 访问）
raw = ocp_read(0xD38E, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 置位 DEBUG_OE（读-改-写，保持其余位不变）
ocp_write(0xD38E, MCU_PLA, BE_WORD, val | DEBUG_OE)
```

##### `0xFC26` PLA_BP_BA　[隐藏]

- **域**：PLA(以太网)　**访问宽度**：word　**属性**：隐藏
- **功能**：8051 断点基址(Break Point Base)，配合 BP0~15 设置断点地址。

**操作举例**

```python
# 读 PLA_BP_BA @ 0xFC26（PLA(以太网)，word 访问）
raw = ocp_read(0xFC26, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 写回（HID）
ocp_write(0xFC26, MCU_PLA, BE_WORD, val)
```

##### `0xFC28` PLA_BP_0　[隐藏]

- **域**：PLA(以太网)　**访问宽度**：word　**属性**：隐藏
- **功能**：断点0 地址寄存器。

**操作举例**

```python
# 读 PLA_BP_0 @ 0xFC28（PLA(以太网)，word 访问）
raw = ocp_read(0xFC28, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 写回（HID）
ocp_write(0xFC28, MCU_PLA, BE_WORD, val)
```

##### `0xFC2A` PLA_BP_1　[隐藏]

- **域**：PLA(以太网)　**访问宽度**：word　**属性**：隐藏
- **功能**：断点1 地址寄存器。

**操作举例**

```python
# 读 PLA_BP_1 @ 0xFC2A（PLA(以太网)，word 访问）
raw = ocp_read(0xFC2A, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 写回（HID）
ocp_write(0xFC2A, MCU_PLA, BE_WORD, val)
```

##### `0xFC2C` PLA_BP_2　[隐藏]

- **域**：PLA(以太网)　**访问宽度**：word　**属性**：隐藏
- **功能**：断点2 地址寄存器。

**操作举例**

```python
# 读 PLA_BP_2 @ 0xFC2C（PLA(以太网)，word 访问）
raw = ocp_read(0xFC2C, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 写回（HID）
ocp_write(0xFC2C, MCU_PLA, BE_WORD, val)
```

##### `0xFC2E` PLA_BP_3　[隐藏]

- **域**：PLA(以太网)　**访问宽度**：word　**属性**：隐藏
- **功能**：断点3 地址寄存器。

**操作举例**

```python
# 读 PLA_BP_3 @ 0xFC2E（PLA(以太网)，word 访问）
raw = ocp_read(0xFC2E, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 写回（HID）
ocp_write(0xFC2E, MCU_PLA, BE_WORD, val)
```

##### `0xFC30` PLA_BP_4　[隐藏]

- **域**：PLA(以太网)　**访问宽度**：word　**属性**：隐藏
- **功能**：断点4 地址寄存器。

**操作举例**

```python
# 读 PLA_BP_4 @ 0xFC30（PLA(以太网)，word 访问）
raw = ocp_read(0xFC30, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 写回（HID）
ocp_write(0xFC30, MCU_PLA, BE_WORD, val)
```

##### `0xFC32` PLA_BP_5　[隐藏]

- **域**：PLA(以太网)　**访问宽度**：word　**属性**：隐藏
- **功能**：断点5 地址寄存器。

**操作举例**

```python
# 读 PLA_BP_5 @ 0xFC32（PLA(以太网)，word 访问）
raw = ocp_read(0xFC32, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 写回（HID）
ocp_write(0xFC32, MCU_PLA, BE_WORD, val)
```

##### `0xFC34` PLA_BP_6　[隐藏]

- **域**：PLA(以太网)　**访问宽度**：word　**属性**：隐藏
- **功能**：断点6 地址寄存器。

**操作举例**

```python
# 读 PLA_BP_6 @ 0xFC34（PLA(以太网)，word 访问）
raw = ocp_read(0xFC34, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 写回（HID）
ocp_write(0xFC34, MCU_PLA, BE_WORD, val)
```

##### `0xFC36` PLA_BP_7　[隐藏]

- **域**：PLA(以太网)　**访问宽度**：word　**属性**：隐藏
- **功能**：断点7 地址寄存器。

**操作举例**

```python
# 读 PLA_BP_7 @ 0xFC36（PLA(以太网)，word 访问）
raw = ocp_read(0xFC36, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 写回（HID）
ocp_write(0xFC36, MCU_PLA, BE_WORD, val)
```

##### `0xFC38` PLA_BP_EN　[隐藏]

- **域**：PLA(以太网)　**访问宽度**：byte/word　**属性**：隐藏
- **功能**：断点使能寄存器，开启断点匹配。

**操作举例**

```python
# 读 PLA_BP_EN @ 0xFC38（PLA(以太网)，byte/word 访问）
raw = ocp_read(0xFC38, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 写回（HID）
ocp_write(0xFC38, MCU_PLA, BE_DWORD, val)
```

##### `0xFC38` PLA_BP_8　[隐藏]

- **域**：PLA(以太网)　**访问宽度**：word　**属性**：隐藏
- **功能**：断点8 地址寄存器。

**操作举例**

```python
# 读 PLA_BP_8 @ 0xFC38（PLA(以太网)，word 访问）
raw = ocp_read(0xFC38, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 写回（HID）
ocp_write(0xFC38, MCU_PLA, BE_WORD, val)
```

##### `0xFC38` USB_BP_8　[隐藏]

- **域**：USB　**访问宽度**：word　**属性**：隐藏
- **功能**：USB 域断点8。

**操作举例**

```python
# 读 USB_BP_8 @ 0xFC38（USB，word 访问）
raw = ocp_read(0xFC38, MCU_USB, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 写回（HID）
ocp_write(0xFC38, MCU_USB, BE_WORD, val)
```

##### `0xFC3A` PLA_BP_9　[隐藏]

- **域**：PLA(以太网)　**访问宽度**：word　**属性**：隐藏
- **功能**：断点9 地址寄存器。

**操作举例**

```python
# 读 PLA_BP_9 @ 0xFC3A（PLA(以太网)，word 访问）
raw = ocp_read(0xFC3A, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 写回（HID）
ocp_write(0xFC3A, MCU_PLA, BE_WORD, val)
```

##### `0xFC3A` USB_BP_9　[隐藏]

- **域**：USB　**访问宽度**：word　**属性**：隐藏
- **功能**：USB 域断点9。

**操作举例**

```python
# 读 USB_BP_9 @ 0xFC3A（USB，word 访问）
raw = ocp_read(0xFC3A, MCU_USB, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 写回（HID）
ocp_write(0xFC3A, MCU_USB, BE_WORD, val)
```

##### `0xFC3C` PLA_BP_10　[隐藏]

- **域**：PLA(以太网)　**访问宽度**：word　**属性**：隐藏
- **功能**：断点10 地址寄存器。

**操作举例**

```python
# 读 PLA_BP_10 @ 0xFC3C（PLA(以太网)，word 访问）
raw = ocp_read(0xFC3C, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 写回（HID）
ocp_write(0xFC3C, MCU_PLA, BE_WORD, val)
```

##### `0xFC3C` USB_BP_10　[隐藏]

- **域**：USB　**访问宽度**：word　**属性**：隐藏
- **功能**：USB 域断点10。

**操作举例**

```python
# 读 USB_BP_10 @ 0xFC3C（USB，word 访问）
raw = ocp_read(0xFC3C, MCU_USB, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 写回（HID）
ocp_write(0xFC3C, MCU_USB, BE_WORD, val)
```

##### `0xFC3E` PLA_BP_11　[隐藏]

- **域**：PLA(以太网)　**访问宽度**：word　**属性**：隐藏
- **功能**：断点11 地址寄存器。

**操作举例**

```python
# 读 PLA_BP_11 @ 0xFC3E（PLA(以太网)，word 访问）
raw = ocp_read(0xFC3E, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 写回（HID）
ocp_write(0xFC3E, MCU_PLA, BE_WORD, val)
```

##### `0xFC3E` USB_BP_11　[隐藏]

- **域**：USB　**访问宽度**：word　**属性**：隐藏
- **功能**：USB 域断点11。

**操作举例**

```python
# 读 USB_BP_11 @ 0xFC3E（USB，word 访问）
raw = ocp_read(0xFC3E, MCU_USB, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 写回（HID）
ocp_write(0xFC3E, MCU_USB, BE_WORD, val)
```

##### `0xFC40` PLA_BP_12　[隐藏]

- **域**：PLA(以太网)　**访问宽度**：word　**属性**：隐藏
- **功能**：断点12 地址寄存器。

**操作举例**

```python
# 读 PLA_BP_12 @ 0xFC40（PLA(以太网)，word 访问）
raw = ocp_read(0xFC40, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 写回（HID）
ocp_write(0xFC40, MCU_PLA, BE_WORD, val)
```

##### `0xFC40` USB_BP_12　[隐藏]

- **域**：USB　**访问宽度**：word　**属性**：隐藏
- **功能**：USB 域断点12。

**操作举例**

```python
# 读 USB_BP_12 @ 0xFC40（USB，word 访问）
raw = ocp_read(0xFC40, MCU_USB, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 写回（HID）
ocp_write(0xFC40, MCU_USB, BE_WORD, val)
```

##### `0xFC42` PLA_BP_13　[隐藏]

- **域**：PLA(以太网)　**访问宽度**：word　**属性**：隐藏
- **功能**：断点13 地址寄存器。

**操作举例**

```python
# 读 PLA_BP_13 @ 0xFC42（PLA(以太网)，word 访问）
raw = ocp_read(0xFC42, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 写回（HID）
ocp_write(0xFC42, MCU_PLA, BE_WORD, val)
```

##### `0xFC42` USB_BP_13　[隐藏]

- **域**：USB　**访问宽度**：word　**属性**：隐藏
- **功能**：USB 域断点13。

**操作举例**

```python
# 读 USB_BP_13 @ 0xFC42（USB，word 访问）
raw = ocp_read(0xFC42, MCU_USB, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 写回（HID）
ocp_write(0xFC42, MCU_USB, BE_WORD, val)
```

##### `0xFC44` PLA_BP_14　[隐藏]

- **域**：PLA(以太网)　**访问宽度**：word　**属性**：隐藏
- **功能**：断点14 地址寄存器。

**操作举例**

```python
# 读 PLA_BP_14 @ 0xFC44（PLA(以太网)，word 访问）
raw = ocp_read(0xFC44, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 写回（HID）
ocp_write(0xFC44, MCU_PLA, BE_WORD, val)
```

##### `0xFC44` USB_BP_14　[隐藏]

- **域**：USB　**访问宽度**：word　**属性**：隐藏
- **功能**：USB 域断点14。

**操作举例**

```python
# 读 USB_BP_14 @ 0xFC44（USB，word 访问）
raw = ocp_read(0xFC44, MCU_USB, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 写回（HID）
ocp_write(0xFC44, MCU_USB, BE_WORD, val)
```

##### `0xFC46` PLA_BP_15　[隐藏]

- **域**：PLA(以太网)　**访问宽度**：word　**属性**：隐藏
- **功能**：断点15 地址寄存器。

**操作举例**

```python
# 读 PLA_BP_15 @ 0xFC46（PLA(以太网)，word 访问）
raw = ocp_read(0xFC46, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 写回（HID）
ocp_write(0xFC46, MCU_PLA, BE_WORD, val)
```

##### `0xFC46` USB_BP_15　[隐藏]

- **域**：USB　**访问宽度**：word　**属性**：隐藏
- **功能**：USB 域断点15。

**操作举例**

```python
# 读 USB_BP_15 @ 0xFC46（USB，word 访问）
raw = ocp_read(0xFC46, MCU_USB, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 写回（HID）
ocp_write(0xFC46, MCU_USB, BE_WORD, val)
```

##### `0xFC48` PLA_BP2_EN　[隐藏]

- **域**：PLA(以太网)　**访问宽度**：word　**属性**：隐藏
- **功能**：第二组断点使能。

**操作举例**

```python
# 读 PLA_BP2_EN @ 0xFC48（PLA(以太网)，word 访问）
raw = ocp_read(0xFC48, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 写回（HID）
ocp_write(0xFC48, MCU_PLA, BE_WORD, val)
```

##### `0xFC48` USB_BP2_EN　[隐藏]

- **域**：USB　**访问宽度**：word　**属性**：隐藏
- **功能**：USB 域第二组断点使能。

**操作举例**

```python
# 读 USB_BP2_EN @ 0xFC48（USB，word 访问）
raw = ocp_read(0xFC48, MCU_USB, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 写回（HID）
ocp_write(0xFC48, MCU_USB, BE_WORD, val)
```

#### G15 SRAM 模拟与绿色以太网（5 项）

##### `0x8011` SRAM_GREEN_CFG　[私有]

- **域**：SRAM/间接　**访问宽度**：dword　**属性**：私有
- **功能**：绿色以太网配置。GREEN_ETH_EN 使能 Green Ethernet；R_TUNE_EN 使能发送幅度/电阻自动调谐，配合线缆长度动态降功耗。

| 位段 | 值 |
|---|---|
| GREEN_ETH_EN | BIT(15) |
| R_TUNE_EN | BIT(11) |

**操作举例**

```python
# 读 SRAM_GREEN_CFG @ 0x8011（SRAM/间接，dword 访问）
raw = ocp_read(0x8011, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 GREEN_ETH_EN（读-改-写，保持其余位不变）
ocp_write(0x8011, MCU_USB, BE_DWORD, val | GREEN_ETH_EN)
```

##### `0x8012` SRAM_LPF_CFG　[私有]

- **域**：SRAM/间接　**访问宽度**：dword　**属性**：私有
- **功能**：低功耗功能(LPF)配置。LPF_AUTO_TUNE 使能低通滤波器/模拟参数自动调谐。

| 位段 | 值 |
|---|---|
| LPF_AUTO_TUNE | 0x8000 |

**操作举例**

```python
# 读 SRAM_LPF_CFG @ 0x8012（SRAM/间接，dword 访问）
raw = ocp_read(0x8012, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 LPF_AUTO_TUNE（读-改-写，保持其余位不变）
ocp_write(0x8012, MCU_USB, BE_DWORD, val | LPF_AUTO_TUNE)
```

##### `0x8080` SRAM_10M_AMP1　[私有]

- **域**：SRAM/间接　**访问宽度**：dword　**属性**：私有
- **功能**：10M 发送幅度/偏置配置1，GDAC_IB_UPALL 调整千兆 DAC 上拉偏置电流。

| 位段 | 值 |
|---|---|
| GDAC_IB_UPALL | 0x0008 |

**操作举例**

```python
# 读 SRAM_10M_AMP1 @ 0x8080（SRAM/间接，dword 访问）
raw = ocp_read(0x8080, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 GDAC_IB_UPALL（读-改-写，保持其余位不变）
ocp_write(0x8080, MCU_USB, BE_DWORD, val | GDAC_IB_UPALL)
```

##### `0x8082` SRAM_10M_AMP2　[私有]

- **域**：SRAM/间接　**访问宽度**：dword　**属性**：私有
- **功能**：10M 发送幅度配置2，AMP_DN 调整下拉幅度，用于波形/EMI 调校。

| 位段 | 值 |
|---|---|
| AMP_DN | 0x0200 |

**操作举例**

```python
# 读 SRAM_10M_AMP2 @ 0x8082（SRAM/间接，dword 访问）
raw = ocp_read(0x8082, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 AMP_DN（读-改-写，保持其余位不变）
ocp_write(0x8082, MCU_USB, BE_DWORD, val | AMP_DN)
```

##### `0x8084` SRAM_IMPEDANCE　[私有]

- **域**：SRAM/间接　**访问宽度**：dword　**属性**：私有
- **功能**：驱动阻抗配置，RX_DRIVING_MASK 设定接收/驱动阻抗，影响回波与匹配。

| 位段 | 值 |
|---|---|
| RX_DRIVING_MASK | 0x6000 |

**操作举例**

```python
# 读 SRAM_IMPEDANCE @ 0x8084（SRAM/间接，dword 访问）
raw = ocp_read(0x8084, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 RX_DRIVING_MASK（读-改-写，保持其余位不变）
ocp_write(0x8084, MCU_USB, BE_DWORD, val | RX_DRIVING_MASK)
```

#### G16 常量 / 特殊（非寄存器）（3 项）

##### `0xA387` DEVICE_ID_THINKPAD_USB_C_DOCK_GEN2　[常量]

- **域**：其他　**访问宽度**：dword　**属性**：常量
- **功能**：Lenovo ThinkPad USB-C Dock Gen2 坞站设备标识常量，用于识别特定 OEM 坞站，非寄存器。

**操作举例**

```python
# 读 DEVICE_ID_THINKPAD_USB_C_DOCK_GEN2 @ 0xA387（其他，dword 访问）
raw = ocp_read(0xA387, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
```

##### `0xB82E` SRAM_PHY_LOCK　[常量]

- **域**：SRAM/间接　**访问宽度**：dword　**属性**：常量
- **功能**：该宏在驱动中归并了 PHY 锁、收发描述符数量、缓冲尺寸、控制请求码、字节使能等一组常量，非单一寄存器。

| 位段 | 值 |
|---|---|
| PHY_PATCH_LOCK | 0x0001 |
| RTL8152_MAX_TX | 4 |
| RTL8152_MAX_RX | 10 |
| INTBUFSIZE | 2 |
| RTL8152_RX_MAX_PENDING | 4096 |
| RTL8152_RXFG_HEADSZ | 256 |
| RTL8152_TXFG_HEADSZ | 256 |
| INTR_LINK | 0x0004 |
| RTL8152_REQT_READ | 0xc0 |
| RTL8152_REQT_WRITE | 0x40 |
| RTL8152_REQ_GET_REGS | 0x05 |
| RTL8152_REQ_SET_REGS | 0x05 |
| BYTE_EN_DWORD | 0xff |
| BYTE_EN_WORD | 0x33 |
| BYTE_EN_BYTE | 0x11 |
| BYTE_EN_SIX_BYTES | 0x3f |
| BYTE_EN_START_MASK | 0x0f |
| BYTE_EN_END_MASK | 0xf0 |
| RTL8152_RMS | (VLAN_ETH_FRAME_LEN + ETH_FCS_LEN) |
| RTL8153_RMS | RTL8153_MAX_PACKET |
| RTL8152_TX_TIMEOUT | (5 * HZ) |
| RTL_MAX_SG_NUM | (MAX_SKB_FRAGS + 1) |

**操作举例**

```python
# 读 SRAM_PHY_LOCK @ 0xB82E（SRAM/间接，dword 访问）
raw = ocp_read(0xB82E, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 PHY_PATCH_LOCK（读-改-写，保持其余位不变）
ocp_write(0xB82E, MCU_USB, BE_DWORD, val | PHY_PATCH_LOCK)
```

##### `0xFFFE0000` RX_LEN_MASK_2　[常量]

- **域**：其他　**访问宽度**：dword　**属性**：常量
- **功能**：接收长度掩码常量(32 位)，用于解析接收描述符中的帧长度字段，非 OCP 寄存器。

**操作举例**

```python
# 读 RX_LEN_MASK_2 @ 0xFFFE0000（其他，dword 访问）
raw = ocp_read(0xFFFE0000, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
```

### 四、间接窗口地址全表（338 个访问点）

| 窗口 | 地址 | 访问方式 | 出现函数 |
|---|---|---|---|
| sram | 0x0000 | write | rtl_patch_key_set |
| sram | 0x8011 | clr_bits,set_bits | r8153b_hw_phy_cfg,rtl_green_en |
| sram | 0x8012 | set_bits,write | r8153_hw_phy_cfg,r8159_hw_phy_cfg |
| sram | 0x8014 | write_w0w1 | r8156_hw_phy_cfg |
| sram | 0x8015 | write_w0w1 | r8156_hw_phy_cfg |
| sram | 0x8016 | write,write_w0w1 | ?,r8156_hw_phy_cfg |
| sram | 0x8018 | write_w0w1 | r8157_hw_phy_cfg |
| sram | 0x801E | read | ? |
| sram | 0x8044 | write | r8156b_hw_phy_cfg |
| sram | 0x8045 | write | r8153b_green_en |
| sram | 0x804A | write | r8156b_hw_phy_cfg |
| sram | 0x804D | write | r8153b_green_en |
| sram | 0x8050 | write | r8156b_hw_phy_cfg |
| sram | 0x8056 | write | r8156b_hw_phy_cfg |
| sram | 0x805C | write | r8156b_hw_phy_cfg |
| sram | 0x805D | write | r8153b_green_en |
| sram | 0x8062 | write | r8156b_hw_phy_cfg |
| sram | 0x8068 | write | r8156b_hw_phy_cfg |
| sram | 0x806E | write | r8156b_hw_phy_cfg |
| sram | 0x8074 | write | r8156b_hw_phy_cfg |
| sram | 0x807A | write | r8156b_hw_phy_cfg |
| sram | 0x8080 | write | r8153_hw_phy_cfg |
| sram | 0x8082 | write | r8153_hw_phy_cfg |
| sram | 0x8084 | write | r8153_hw_phy_cfg |
| sram | 0x809F | write | r8156b_hw_phy_cfg |
| sram | 0x80A1 | write | r8156b_hw_phy_cfg |
| sram | 0x80A3 | write | r8156b_hw_phy_cfg |
| sram | 0x80A5 | write | r8156b_hw_phy_cfg |
| sram | 0x80A9 | write_w0w1 | r8156b_hw_phy_cfg |
| sram | 0x80B3 | write | r8156b_hw_phy_cfg |
| sram | 0x80B5 | write | ?,r8156b_hw_phy_cfg |
| sram | 0x80B6 | write | ? |
| sram | 0x80B7 | write | ?,r8156b_hw_phy_cfg |
| sram | 0x80B8 | write | ? |
| sram | 0x80B9 | write | ? |
| sram | 0x80BA | write,write_w0w1 | ?,r8156b_hw_phy_cfg |
| sram | 0x80BB | write | ? |
| sram | 0x80BC | write | ? |
| sram | 0x80BD | write,write_w0w1 | ?,r8156b_hw_phy_cfg |
| sram | 0x80BE | write | ? |
| sram | 0x80BF | write | ? |
| sram | 0x80C0 | write | ? |
| sram | 0x80C1 | write | ? |
| sram | 0x80C7 | write | r8156b_hw_phy_cfg |
| sram | 0x80C9 | write | ?,r8156b_hw_phy_cfg |
| sram | 0x80CA | write | ? |
| sram | 0x80CB | write | ?,r8156b_hw_phy_cfg |
| sram | 0x80CC | write | ? |
| sram | 0x80CD | write | ? |
| sram | 0x80CE | write_w0w1 | r8156b_hw_phy_cfg |
| sram | 0x80D0 | write | ? |
| sram | 0x80D1 | write_w0w1 | r8156b_hw_phy_cfg |
| sram | 0x80D8 | write | ? |
| sram | 0x80DA | write | r8156b_hw_phy_cfg |
| sram | 0x80DC | write_w0w1 | r8156_hw_phy_cfg,r8156b_hw_phy_cfg |
| sram | 0x80DD | write | ?,r8156b_hw_phy_cfg |
| sram | 0x80DE | write | ? |
| sram | 0x80DF | set_bits,write,write_w0w1 | ?,r8156_hw_phy_cfg,r8156b_hw_phy_cfg |
| sram | 0x80E0 | write | ? |
| sram | 0x80E1 | clr_bits,write | ?,r8156_hw_phy_cfg |
| sram | 0x80E2 | write | ? |
| sram | 0x80E3 | write | ? |
| sram | 0x80E4 | write | ? |
| sram | 0x80E6 | write | ? |
| sram | 0x80E8 | write | ? |
| sram | 0x80EA | write,write_w0w1 | r8156_hw_phy_cfg |
| sram | 0x80EB | write_w0w1 | r8156_hw_phy_cfg |
| sram | 0x80EC | write | ? |
| sram | 0x80F1 | write_w0w1 | r8156_hw_phy_cfg |
| sram | 0x80F8 | write_w0w1 | r8156_hw_phy_cfg |
| sram | 0x80FE | write_w0w1 | r8156_hw_phy_cfg |
| sram | 0x8100 | write_w0w1 | r8156_hw_phy_cfg |
| sram | 0x8102 | write_w0w1 | r8156_hw_phy_cfg |
| sram | 0x8163 | write | ? |
| sram | 0x816A | write | ? |
| sram | 0x816C | write | r8156b_hw_phy_cfg |
| sram | 0x8170 | write | r8156b_hw_phy_cfg |
| sram | 0x8171 | write | ? |
| sram | 0x8173 | write | r8159_hw_phy_cfg |
| sram | 0x8174 | write | r8156b_hw_phy_cfg |
| sram | 0x8175 | write | r8159_hw_phy_cfg |
| sram | 0x8178 | write | r8156b_hw_phy_cfg |
| sram | 0x817C | set_bits,write | r8156b_hw_phy_cfg,r8159_hw_phy_cfg |
| sram | 0x817D | set_bits,write_w0w1 | r8156b_hw_phy_cfg,r8159_hw_phy_cfg |
| sram | 0x8183 | write_w0w1 | r8157_hw_phy_cfg |
| sram | 0x8187 | set_bits | r8159_hw_phy_cfg |
| sram | 0x8188 | write_w0w1 | r8159_hw_phy_cfg |
| sram | 0x8192 | set_bits | r8159_hw_phy_cfg |
| sram | 0x8193 | write_w0w1 | r8159_hw_phy_cfg |
| sram | 0x819D | set_bits | r8159_hw_phy_cfg |
| sram | 0x819E | write_w0w1 | r8159_hw_phy_cfg |
| sram | 0x819F | write | r8156_hw_phy_cfg |
| sram | 0x81A2 | clr_bits | r8156_hw_phy_cfg |
| sram | 0x81A3 | write_w0w1 | r8159_hw_phy_cfg |
| sram | 0x81A8 | clr_bits | r8159_hw_phy_cfg |
| sram | 0x81A9 | write_w0w1 | r8159_hw_phy_cfg |
| sram | 0x81AE | write_w0w1 | r8159_hw_phy_cfg |
| sram | 0x81B1 | write_w0w1 | r8159_hw_phy_cfg |
| sram | 0x81B3 | clr_bits | r8159_hw_phy_cfg |
| sram | 0x81B4 | write_w0w1 | r8159_hw_phy_cfg |
| sram | 0x81B9 | write_w0w1 | r8159_hw_phy_cfg |
| sram | 0x81BE | set_bits | r8159_hw_phy_cfg |
| sram | 0x81BF | write_w0w1 | r8159_hw_phy_cfg |
| sram | 0x8217 | write_w0w1 | r8156b_hw_phy_cfg |
| sram | 0x821A | write_w0w1 | r8156b_hw_phy_cfg |
| sram | 0x8257 | write | r8156_hw_phy_cfg |
| sram | 0x82BD | write | r8159_hw_phy_cfg |
| sram | 0x834A | write_w0w1 | r8159_hw_phy_cfg |
| sram | 0x8370 | write | r8159_hw_phy_cfg |
| sram | 0x8372 | write | r8159_hw_phy_cfg |
| sram | 0x8401 | write | r8159_hw_phy_cfg |
| sram | 0x8403 | write | r8159_hw_phy_cfg |
| sram | 0x8406 | write_w0w1 | r8159_hw_phy_cfg |
| sram | 0x8408 | write_w0w1 | r8159_hw_phy_cfg |
| sram | 0x840A | write_w0w1 | r8159_hw_phy_cfg |
| sram | 0x840C | write_w0w1 | r8159_hw_phy_cfg |
| sram | 0x840E | write_w0w1 | r8159_hw_phy_cfg |
| sram | 0x8410 | write_w0w1 | r8159_hw_phy_cfg |
| sram | 0x8412 | write_w0w1 | r8159_hw_phy_cfg |
| sram | 0x8414 | write_w0w1 | r8159_hw_phy_cfg |
| sram | 0x8415 | write_w0w1 | r8159_hw_phy_cfg |
| sram | 0x8416 | write_w0w1 | r8159_hw_phy_cfg |
| sram | 0x84BB | write_w0w1 | r8159_hw_phy_cfg |
| sram | 0x84C0 | write_w0w1 | r8159_hw_phy_cfg |
| sram | 0x8586 | write | ? |
| sram | 0x8FA8 | write_w0w1 | r8157_hw_phy_cfg |
| sram | 0x8FED | write | ? |
| sram | 0x8FEE | write | ? |
| sram | 0x8FEF | write | ? |
| sram | 0x8FF0 | write | ? |
| sram | 0x8FF1 | write | ?,r8156b_hw_phy_cfg |
| sram | 0x8FF2 | write | ? |
| sram | 0x8FF3 | write | ? |
| sram | 0x8FF4 | write | ?,r8156b_hw_phy_cfg |
| sram | 0x8FF5 | write | ? |
| sram | 0x8FF6 | write | ? |
| sram | 0x8FF7 | write | ? |
| sram | 0x8FF8 | write | ? |
| sram | 0x8FF9 | write | ? |
| sram | 0x8FFA | write | ? |
| sram | 0x8FFB | write | ? |
| sram | 0x8FFC | write | ? |
| sram | 0x8FFD | write | ? |
| sram | 0x8FFE | write | ? |
| sram | 0x8FFF | write,write_w0w1 | ?,r8156b_hw_phy_cfg |
| sram | 0xA000 | write | ?,r8153_firmware,r8156_firmware,r8156_ram_code |
| sram | 0xA002 | write | ?,r8153_firmware,r8156_firmware,r8156_ram_code |
| sram | 0xA004 | write | ?,r8153_firmware,r8156_firmware,r8156_ram_code |
| sram | 0xA006 | write | ?,r8153_firmware,r8156_firmware,r8156_ram_code |
| sram | 0xA008 | write | ?,r8156_firmware,r8156_ram_code |
| sram | 0xA012 | write | ?,r8153_firmware,r8156_firmware,r8156_ram_code |
| sram | 0xA014 | write | ?,r8153_firmware |
| sram | 0xA016 | write | ?,r8156_firmware,r8156_ram_code |
| sram | 0xA01A | write | ?,r8153_firmware |
| sram | 0xA020 | write | ?,r8156_firmware,r8156_ram_code |
| sram | 0xA022 | write | ?,r8156_firmware,r8156_ram_code |
| sram | 0xA024 | write | ?,r8156_firmware,r8156_ram_code |
| sram | 0xA026 | write | ?,r8156_firmware,r8156_ram_code |
| sram | 0xA080 | write | ?,r8156_ram_code |
| sram | 0xA082 | write | ?,r8156_ram_code |
| sram | 0xA084 | write | ?,r8156_ram_code |
| sram | 0xA086 | write | ?,r8156_ram_code |
| sram | 0xA088 | write | ?,r8156_ram_code |
| sram | 0xA08A | write | ?,r8156_ram_code |
| sram | 0xA08C | write | ?,r8156_ram_code |
| sram | 0xA08E | write | ?,r8156_ram_code |
| sram | 0xA090 | write | ?,r8156_ram_code |
| sram | 0xA100 | write | ? |
| sram | 0xA102 | write | ? |
| sram | 0xA104 | write | ?,r8156_ram_code |
| sram | 0xA106 | write | ?,r8156_ram_code |
| sram | 0xA108 | write | ?,r8156_ram_code |
| sram | 0xA10A | write | ?,r8156_ram_code |
| sram | 0xA10C | write | ?,r8156_ram_code |
| sram | 0xA10E | write | ?,r8156_ram_code |
| sram | 0xA110 | write | ? |
| sram | 0xB818 | write | ? |
| sram | 0xB81A | write | ? |
| sram | 0xB81C | write | ? |
| sram | 0xB81E | write | ? |
| sram | 0xB820 | write | ?,r8153_firmware |
| sram | 0xB82E | write | r8156_firmware,rtl_patch_key_set |
| sram | 0xB832 | write | ? |
| sram | 0xB838 | write | ? |
| sram | 0xB850 | write | ? |
| sram | 0xB852 | write | ? |
| sram | 0xB85E | write | ? |
| sram | 0xB860 | write | ? |
| sram | 0xB862 | write | ? |
| sram | 0xB864 | write | ? |
| sram | 0xB878 | write | ? |
| sram | 0xB87C | write | ? |
| sram | 0xB87E | write | ? |
| sram | 0xB884 | write | ? |
| sram | 0xB886 | write | ? |
| sram | 0xB888 | write | ? |
| sram | 0xB88A | write | ? |
| sram | 0xB88C | write | ? |
| sram | 0xB88E | write | ? |
| sram | 0xB892 | write | ? |
| sram2 | 0x8013 | write | r8156b_hw_phy_cfg |
| sram2 | 0x8015 | set_bits | r8159_hw_phy_cfg |
| sram2 | 0x8016 | set_bits | r8159_hw_phy_cfg |
| sram2 | 0x8033 | write | r8156b_hw_phy_cfg |
| sram2 | 0x8036 | write_w0w1 | r8157_hw_phy_cfg |
| sram2 | 0x8037 | write | r8156b_hw_phy_cfg |
| sram2 | 0x803B | write | r8156b_hw_phy_cfg |
| sram2 | 0x803F | write | r8156b_hw_phy_cfg |
| sram2 | 0x8043 | write | r8156b_hw_phy_cfg |
| sram2 | 0x8047 | write | r8156b_hw_phy_cfg |
| sram2 | 0x8078 | write_w0w1 | r8157_hw_phy_cfg |
| sram2 | 0x807C | write_w0w1 | r8157_hw_phy_cfg |
| sram2 | 0x8080 | write | r8156_firmware |
| sram2 | 0x8082 | write_w0w1 | r8157_hw_phy_cfg |
| sram2 | 0x8087 | write | r8156_firmware |
| sram2 | 0x8089 | write | r8156_firmware |
| sram2 | 0x808A | write | r8156_firmware |
| sram2 | 0x8099 | write | r8156_firmware |
| sram2 | 0x809A | write | r8156_firmware |
| sram2 | 0x809C | write | r8156_hw_phy_cfg |
| sram2 | 0x809D | write_w0w1 | r8157_hw_phy_cfg |
| sram2 | 0x80A1 | write | r8156_firmware |
| sram2 | 0x80A2 | write | r8156_firmware,r8156_hw_phy_cfg |
| sram2 | 0x80B0 | write | r8156b_hw_phy_cfg |
| sram2 | 0x80B4 | write | r8159_hw_phy_cfg |
| sram2 | 0x80D6 | write | r8156b_hw_phy_cfg |
| sram2 | 0x80EF | write_w0w1 | r8157_hw_phy_cfg |
| sram2 | 0x80F2 | write | r8156b_hw_phy_cfg |
| sram2 | 0x80F4 | write | r8156b_hw_phy_cfg |
| sram2 | 0x80F5 | write | r8156b_hw_phy_cfg |
| sram2 | 0x8107 | write | r8156b_hw_phy_cfg |
| sram2 | 0x810F | write_w0w1 | r8157_hw_phy_cfg |
| sram2 | 0x8111 | write_w0w1 | r8157_hw_phy_cfg |
| sram2 | 0x8118 | write_w0w1 | r8157_hw_phy_cfg |
| sram2 | 0x811A | write_w0w1 | r8157_hw_phy_cfg |
| sram2 | 0x811C | write_w0w1 | r8157_hw_phy_cfg |
| sram2 | 0x811D | write_w0w1 | r8157_hw_phy_cfg |
| sram2 | 0x8122 | write_w0w1 | r8157_hw_phy_cfg |
| sram2 | 0x813D | write | r8156b_hw_phy_cfg |
| sram2 | 0x8141 | write | r8156b_hw_phy_cfg |
| sram2 | 0x8142 | write_w0w1 | r8157_hw_phy_cfg |
| sram2 | 0x8144 | write_w0w1 | r8157_hw_phy_cfg |
| sram2 | 0x8145 | write | r8156b_hw_phy_cfg |
| sram2 | 0x814B | write_w0w1 | r8157_hw_phy_cfg |
| sram2 | 0x814D | write_w0w1 | r8157_hw_phy_cfg |
| sram2 | 0x814F | write,write_w0w1 | r8156b_hw_phy_cfg,r8157_hw_phy_cfg |
| sram2 | 0x8150 | write_w0w1 | r8157_hw_phy_cfg |
| sram2 | 0x8153 | write | r8156b_hw_phy_cfg |
| sram2 | 0x8154 | write_w0w1 | r8159_hw_phy_cfg |
| sram2 | 0x8157 | write,write_w0w1 | r8156_hw_phy_cfg,r8156b_hw_phy_cfg |
| sram2 | 0x8158 | clr_bits | r8159_hw_phy_cfg |
| sram2 | 0x8159 | write_w0w1 | r8156_hw_phy_cfg |
| sram2 | 0x815A | write | r8159_hw_phy_cfg |
| sram2 | 0x8169 | write | r8156b_hw_phy_cfg |
| sram2 | 0x817B | write | r8156b_hw_phy_cfg |
| sram2 | 0x8197 | write_w0w1 | r8159_hw_phy_cfg |
| sram2 | 0x8199 | write_w0w1 | r8159_hw_phy_cfg |
| sram2 | 0x81B1 | write | r8159_hw_phy_cfg |
| sram2 | 0x81B3 | write_w0w1 | r8159_hw_phy_cfg |
| sram2 | 0x81F4 | write | r8159_hw_phy_cfg |
| sram2 | 0x8217 | write_w0w1 | r8159_hw_phy_cfg |
| sram2 | 0x8231 | write_w0w1 | r8159_hw_phy_cfg |
| sram2 | 0x8233 | write_w0w1 | r8159_hw_phy_cfg |
| sram2 | 0x824B | write | r8159_hw_phy_cfg |
| sram2 | 0x824D | write_w0w1 | r8159_hw_phy_cfg |
| sram2 | 0x826C | write | r8159_hw_phy_cfg |
| sram2 | 0x826E | write | r8159_hw_phy_cfg |
| sram2 | 0x828E | write | r8159_hw_phy_cfg |
| sram2 | 0x82CB | write_w0w1 | r8159_hw_phy_cfg |
| sram2 | 0x82CD | write_w0w1 | r8159_hw_phy_cfg |
| sram2 | 0x82CE | write_w0w1 | r8159_hw_phy_cfg |
| sram2 | 0x82E5 | write | r8159_hw_phy_cfg |
| sram2 | 0x82E7 | write_w0w1 | r8159_hw_phy_cfg |
| sram2 | 0x83A5 | write_w0w1 | r8159_hw_phy_cfg |
| sram2 | 0x83A6 | write_w0w1 | r8159_hw_phy_cfg |
| sram2 | 0x83A7 | write_w0w1 | r8159_hw_phy_cfg |
| sram2 | 0x83A8 | write_w0w1 | r8159_hw_phy_cfg |
| sram2 | 0x83B0 | clr_bits | r8159_hw_phy_cfg |
| sram2 | 0x83C5 | clr_bits | r8159_hw_phy_cfg |
| sram2 | 0x83DA | clr_bits | r8159_hw_phy_cfg |
| sram2 | 0x83EF | clr_bits | r8159_hw_phy_cfg |
| sram2 | 0x84AC | write | r8159_hw_phy_cfg |
| sram2 | 0x84AE | write | r8159_hw_phy_cfg |
| sram2 | 0x84B0 | write | r8159_hw_phy_cfg |
| sram2 | 0x84B2 | write_w0w1 | r8159_hw_phy_cfg |
| sram2 | 0x84F0 | write | r8159_hw_phy_cfg |
| sram2 | 0x84F2 | write | r8159_hw_phy_cfg |
| sram2 | 0x84F7 | write_w0w1 | r8159_hw_phy_cfg |
| sram2 | 0x8529 | write | r8156b_hw_phy_cfg |
| sram2 | 0x8551 | write_w0w1 | r8156b_hw_phy_cfg |
| sram2 | 0x8560 | write | r8156b_hw_phy_cfg |
| sram2 | 0x8562 | write | r8156b_hw_phy_cfg |
| sram2 | 0x8564 | write | r8156b_hw_phy_cfg |
| sram2 | 0x8566 | write | r8156b_hw_phy_cfg |
| sram2 | 0x8568 | write | r8156b_hw_phy_cfg |
| sram2 | 0x856A | write | r8156b_hw_phy_cfg |
| sram2 | 0x862C | write_w0w1 | r8157_hw_phy_cfg |
| sram2 | 0x8647 | write,write_w0w1 | r8157_hw_phy_cfg,r8159_hw_phy_cfg |
| sram2 | 0x8649 | write | r8159_hw_phy_cfg |
| sram2 | 0x864B | write_w0w1 | r8157_hw_phy_cfg,r8159_hw_phy_cfg |
| sram2 | 0x8872 | write_w0w1 | r8159_hw_phy_cfg |
| sram2 | 0x88AC | write_w0w1 | r8159_hw_phy_cfg |
| sram2 | 0x88D5 | write_w0w1 | r8159_hw_phy_cfg |
| sram2 | 0x88D7 | write | r8159_hw_phy_cfg |
| sram2 | 0x88D9 | write | r8159_hw_phy_cfg |
| sram2 | 0x88DE | clr_bits | r8159_hw_phy_cfg |
| sram2 | 0x89E9 | clr_bits | r8157_hw_phy_cfg |
| sram2 | 0x8FB9 | write | r8156b_hw_phy_cfg |
| sram2 | 0x8FBA | write | r8156b_hw_phy_cfg |
| sram2 | 0x8FBC | write | r8156b_hw_phy_cfg |
| sram2 | 0x8FBE | write | r8156b_hw_phy_cfg |
| sram2 | 0x8FC0 | write | r8156b_hw_phy_cfg |
| sram2 | 0x8FC2 | write | r8156b_hw_phy_cfg |
| sram2 | 0x8FC4 | write | r8156b_hw_phy_cfg |
| sram2 | 0x8FC6 | write | r8156b_hw_phy_cfg |
| sram2 | 0x8FC8 | write | r8156b_hw_phy_cfg |
| sram2 | 0x8FCA | write | r8156b_hw_phy_cfg |
| sram2 | 0x8FCC | write | r8156b_hw_phy_cfg |
| sram2 | 0x8FCE | write | r8156b_hw_phy_cfg |
| sram2 | 0x8FD0 | write | r8156b_hw_phy_cfg |
| sram2 | 0x8FD2 | write | r8156b_hw_phy_cfg |
| sram2 | 0x8FD4 | write | r8156b_hw_phy_cfg |
| sram2 | 0x8FD6 | write | r8156b_hw_phy_cfg |
| sram2 | 0x8FD8 | write | r8156b_hw_phy_cfg |
| sram2 | 0x8FE4 | write | r8159_hw_phy_cfg |
| sram2 | 0x8FE6 | write_w0w1 | r8159_hw_phy_cfg |
| sram2 | 0x8FED | write_w0w1 | r8159_hw_phy_cfg |
| sram2 | 0x8FEE | write | r8159_hw_phy_cfg |
| sram2 | 0x8FF0 | write | r8159_hw_phy_cfg |
| sram2 | 0x8FF2 | write | r8159_hw_phy_cfg |
| sram2 | 0x8FF4 | write | r8159_hw_phy_cfg |
| sram2 | 0x8FF6 | write | r8159_hw_phy_cfg |
| sram2 | 0x8FF8 | write | r8159_hw_phy_cfg |
| sram2 | 0x8FFA | write | r8159_hw_phy_cfg |
| sram2 | 0x8FFC | write | r8159_hw_phy_cfg |
| sram2 | 0x8FFD | write_w0w1 | r8157_hw_phy_cfg |
| sram2 | 0x8FFE | write,write_w0w1 | r8156b_hw_phy_cfg,r8157_hw_phy_cfg,r8159_hw_phy_cfg |
| sram2 | 0x8FFF | write_w0w1 | r8157_hw_phy_cfg |

> 其中连续地址段（如 0x80B5~0x8FFF、0xA000~0xA110、0xB8xx）为 DSP 机器码/ramcode，无独立位语义；其余为可命名的配置/状态寄存器。

### 五、RTCT 线缆诊断（Realtek Cable Test）——完整换算

#### 5.1 原理与定位

RTCT 是 Realtek **私有 TDR（Time-Domain Reflectometry，时域反射）**：PHY 向线对发送脉冲，
测量反射回波的时间与幅度，从而判断每一对（A/B/C/D，对应 MDI0~MDI3）的**故障类型与物理距离**。
它与独立 PHY（RTL8211/8221/8125）的线缆诊断是同一套机制，只是在 RTL815x 上经 USB vendor
控制传输间接访问，而不是独立 MDIO 总线。

- **公开数据手册未列**；主线 OpenWrt/内核 r8152 未实现 `ethtool --cable-test`（返回不支持）。
- 原厂 DAL（`Rtl8226b_*`）与直接寄存器访问可用。
- **10M 链路不支持 RTCT**；离线（无链路）和在线（100M/1G/2.5G）都可测，结果寄存器不同。

#### 5.2 控制寄存器 0xA422（MMD31 / PLA 间接，逐位）

| Bit | 名称 | 类型 | 含义 |
|:---:|------|:---:|------|
| 15 | rtct_done | RO/RC | 1=测试完成；启动前先写 0 清除 |
| 7 | RTCT_CH_D | RW | 选线对 D |
| 6 | RTCT_CH_C | RW | 选线对 C |
| 5 | RTCT_CH_B | RW | 选线对 B |
| 4 | RTCT_CH_A | RW | 选线对 A |
| 0 | RTCT_ENABLE | SC | 写 1 启动，硬件自动清零 |

#### 5.3 离线（无链路）测试流程

1. 读 `0xA434`（PHYSR）确认无链路。
2. 读改写 `0xA422`，把 bit15 写 0 清完成标志，**等待 1 ms** 让芯片复位内部状态。
3. 置 bit4~bit7 选择要测的线对（四线对全测 = 0xF0）。
4. 置 bit0=1 启动（此时 `0xA422 = 0x00F1`）。
5. 轮询 bit15，直到 rtct_done=1。

#### 5.4 离线结果：长度 / 状态索引（经 0xA436→0xA438）

| 线对 | 长度索引(写 A436) | 状态索引(写 A436) |
|:---:|:---:|:---:|
| A | `0x8029` | `0x8027` |
| B | `0x802D` | `0x802B` |
| C | `0x8031` | `0x802F` |
| D | `0x8035` | `0x8033` |

**长度完整换算（离线，单位 cm）：**

\[
L_{\text{cm}}=\frac{\text{phydata}\times 100}{80}=\text{phydata}\times 1.25
\]

其中 phydata 是写长度索引后从 `0xA438` 读回的 16 位原始计数；系数 100/80 把 DSP 计数换算成厘米。
数值举例（整数除法，与原厂 C 完全一致）：

| phydata | 计算 | 长度(cm) | 长度(m) |
|:---:|:---:|:---:|:---:|
| 80 | 80×100/80 | 100 | 1.00 |
| 100 | 100×100/80 | 125 | 1.25 |
| 200 | 200×100/80 | 250 | 2.50 |
| 400 | 400×100/80 | 500 | 5.00 |

**状态完整换算（离线，原厂 `Rtl8226b_rtctResult_convert`）：**

| 原始值 | 状态 | 含义 |
|:---:|------|------|
| `0x60` | Normal | 线对完好（96） |
| `0x48` | Open | 开路（72） |
| `0x50` | Short | 短路（80） |
| `0x42` | Mismatch-Open | 阻抗失配—开路（>130 Ω） |
| `0x44` | Mismatch-Short | 阻抗失配—短路（<77 Ω） |
| 其他 | FAILURE | 保留/异常 |

#### 5.5 在线（有链路）结果：按速率直接读

在线结果**不走 0xA436 索引**，直接读专用寄存器；原始计数以"米"为单位，×100 转厘米。

| 速率 | 寄存器 | 有效位 | 完整换算公式 |
|:---:|:---:|:---:|------|
| 100M | `0xA880` | bit7:0 | rxLen=txLen=(phydata & 0xFF)×100 |
| 1G | `0xA880` | bit7:0 | 每对长度=(phydata & 0xFF)×100 |
| 2.5G | `0xACBA` | bit9:2 | 每对长度=((phydata & 0x3FC)>>2)×100 |
| 10M | — | — | 不支持 |

数值举例：
- 100M/1G：`0xA880` 读回 30 → 30×100 = **3000 cm = 30 m**。
- 2.5G：`0xACBA` 读回 0x0078（=120），(120 & 0x3FC)>>2 = 30 → 30×100 = **3000 cm = 30 m**。

#### 5.6 温度传感器（同属间接窗口，2.5G 智能热管理）

| 项目 | 寄存器/索引 | 完整换算 |
|------|:---:|------|
| 功能使能 | A436=`0x817D`，读 A438 bit12 | 1=温度检测使能（默认开） |
| 当前温度 | `0xBD84` bit9:0 | \(T(°C)=(\text{phydata}\ \&\ 0x3FF)/2\) |
| 过热阈值 | `0xB54C` bit15:6 | \(T_{th}(°C)=((\text{phydata}\ \&\ 0xFFC0)>>6)/2\) |

数值举例：
- `0xBD84`=0x0064（100）→ 100/2 = **50 °C**。
- `0xB54C`=0x1000（4096）→ (4096>>6)/2 = 4096/128 = **32 °C**。

#### 5.7 完整 C 实现（可直接移植，寄存器名与原厂一致）

```c
/* 启动：离线四线对 RTCT */
u16 v;
read_mmd31(0xA422, &v);
v &= ~BIT(15);                 /* 清 done */
write_mmd31(0xA422, v);
mdelay(1);
v |= BIT(7)|BIT(6)|BIT(5)|BIT(4);  /* 选 ABCD */
write_mmd31(0xA422, v);
write_mmd31(0xA422, v | BIT(0));   /* 启动 */

do { read_mmd31(0xA422, &v); } while (!(v & BIT(15)));  /* 等完成 */

/* 离线：通道 A 长度与状态 */
u16 raw;
write_mmd31(0xA436, 0x8029); read_mmd31(0xA438, &raw);
u32 len_cm = (u32)raw * 100 / 80;     /* 长度 cm */
write_mmd31(0xA436, 0x8027); read_mmd31(0xA438, &raw);
/* raw: 0x60 正常 / 0x48 开路 / 0x50 短路 / 0x42 失配开路 / 0x44 失配短路 */

/* 在线 2.5G 长度 */
read_mmd31(0xACBA, &raw);
u32 len = ((raw & 0x3FC) >> 2) * 100; /* cm */
```

> 在 RTL815x 上，`read_mmd31/write_mmd31` 对应 r8152 驱动的 `sram_read/sram_write`
> （OCP_SRAM_ADDR=0xA436, OCP_SRAM_DATA=0xA438），最终都由 EP0 vendor 控制传输下发。

### 六、PHY 微码 / ramcode 完整数据

#### 6.1 微码是什么、怎么加载

这里的"微码"不是 8051 主 MCU 的固件（那部分在片内 ROM），而是 **PHY DSP 的可执行 ramcode
与模拟参数补丁**。它们在初始化时由主机经间接窗口（0xA436/0xA438）写入 PHY 的指令/数据 SRAM，
用于修正 DSP 算法、校准模拟前端、调整发送幅度/阻抗/均衡器。

原厂加载顺序（见 8.1.4）：先 `Lock Main` 加锁，按 **n0 → n1 → n2 → uc2**（NC&UC 阶段），
再 **uc**（UC 阶段），最后写 data、释放锁并触发 PHY 复位。

#### 6.2 RTL815x 适用性对照（关键）

| 原厂独立 PHY 微码 | 对应 RTL815x 内的函数 | 适用型号 | 同源关系 |
|---|---|---|---|
| n0/n1/n2/uc2/uc（MMD31） | `r8156_ram_code` / `r8156_firmware` | **RTL8156、8156B（2.5G）** | tgphy 与 RTL8221B/8125B **直接同源，可一一对应** |
| 同上（tgphy 路径） | `r8157_firmware` | **RTL8157（5G）、RTL8159（10G）** | 同 tgphy 平台，速率更高 |
| 上一代 GPHY 微码 | `r8153_firmware` | RTL8153/8153B/8153C（千兆） | 与 RTL8211 同源，**码不同但加载机制相同** |
| 百兆简单 patch | `r8152b_firmware` | RTL8152/8152B/8152BN（百兆） | 与 RTL8201 同源，参数较少 |

> 结论：下面完整复制的 n0/n1/n2/uc2/uc 序列，**可直接用于 RTL8156/8157/8159 的内部 tgphy**
> （物理上同一 DSP 核，只是访问入口从独立 MDIO 换成 USB→OCP）；对 RTL8153/8152 仅机制可参考，
> 实际码值需用各自 `*_firmware` 函数内的序列，不能混用。

#### 6.3 完整微码序列（逐条复制，未删减）

以下为原厂 `MMD_REG` 数组，元素 `{dev, addr, value}`：dev 固定 31，addr 为 0xA436（索引）
或 0xA438（数据），连续 0xA438 行表示同一索引下顺序写入。

##### 8.1.5 微码表完整数据（ramcode 逐条复制）

下列各表为原厂 `MMD_REG` 数组，元素 `{ dev, addr, value }`：dev 固定 31（MMD31），addr 为 `0xa436`（索引）或 `0xa438`（数据），value 为写入值；连续 `0xa438` 行表示同一索引下顺序写入。以下为完整原始序列，未做删减。

**n0（Rtl8226b_n0_ramcode）**

```c
{ 31, 0xa436, 0XA016, },
    { 31, 0xa438, 0X0000, },
    { 31, 0xa436, 0XA012, },
    { 31, 0xa438, 0X0000, },
    { 31, 0xa436, 0XA014, },
    { 31, 0xa438, 0X1800, },
    { 31, 0xa438, 0X8010, },
    { 31, 0xa438, 0X1800, },
    { 31, 0xa438, 0X801a, },
    { 31, 0xa438, 0X1800, },
    { 31, 0xa438, 0X8024, },
    { 31, 0xa438, 0X1800, },
    { 31, 0xa438, 0X802f, },
    { 31, 0xa438, 0X1800, },
    { 31, 0xa438, 0X8051, },
    { 31, 0xa438, 0X1800, },
    { 31, 0xa438, 0X8057, },
    { 31, 0xa438, 0X1800, },
    { 31, 0xa438, 0X8063, },
    { 31, 0xa438, 0X1800, },
    { 31, 0xa438, 0X8068, },
    { 31, 0xa438, 0Xd093, },
    { 31, 0xa438, 0Xd1c4, },
    { 31, 0xa438, 0X1000, },
    { 31, 0xa438, 0X135c, },
    { 31, 0xa438, 0Xd704, },
    { 31, 0xa438, 0X5fbc, },
    { 31, 0xa438, 0Xd504, },
    { 31, 0xa438, 0Xc9f1, },
    { 31, 0xa438, 0X1800, },
    { 31, 0xa438, 0X0fc9, },
    { 31, 0xa438, 0Xbb50, },
    { 31, 0xa438, 0Xd505, },
    { 31, 0xa438, 0Xa202, },
    { 31, 0xa438, 0Xd504, },
    { 31, 0xa438, 0X8c0f, },
    { 31, 0xa438, 0Xd500, },
    { 31, 0xa438, 0X1000, },
    { 31, 0xa438, 0X1519, },
    { 31, 0xa438, 0X1800, },
    { 31, 0xa438, 0X1548, },
    { 31, 0xa438, 0X2f70, },
    { 31, 0xa438, 0X802a, },
    { 31, 0xa438, 0X2f73, },
    { 31, 0xa438, 0X156a, },
    { 31, 0xa438, 0X1800, },
    { 31, 0xa438, 0X155c, },
    { 31, 0xa438, 0Xd505, },
    { 31, 0xa438, 0Xa202, },
    { 31, 0xa438, 0Xd500, },
    { 31, 0xa438, 0X1800, },
    { 31, 0xa438, 0X1551, },
    { 31, 0xa438, 0Xc0c1, },
    { 31, 0xa438, 0Xc0c0, },
    { 31, 0xa438, 0Xd05a, },
    { 31, 0xa438, 0Xd1ba, },
    { 31, 0xa438, 0Xd701, },
    { 31, 0xa438, 0X2529, },
    { 31, 0xa438, 0X022a, },
    { 31, 0xa438, 0Xd0a7, },
    { 31, 0xa438, 0Xd1b9, },
    { 31, 0xa438, 0Xa208, },
    { 31, 0xa438, 0X1000, },
    { 31, 0xa438, 0X080e, },
    { 31, 0xa438, 0Xd701, },
    { 31, 0xa438, 0X408b, },
    { 31, 0xa438, 0X1000, },
    { 31, 0xa438, 0X0a65, },
    { 31, 0xa438, 0Xf003, },
    { 31, 0xa438, 0X1000, },
    { 31, 0xa438, 0X0a6b, },
    { 31, 0xa438, 0Xd701, },
    { 31, 0xa438, 0X1000, },
    { 31, 0xa438, 0X0920, },
    { 31, 0xa438, 0X1000, },
    { 31, 0xa438, 0X0915, },
    { 31, 0xa438, 0X1000, },
    { 31, 0xa438, 0X0909, },
    { 31, 0xa438, 0X228f, },
    { 31, 0xa438, 0X8038, },
    { 31, 0xa438, 0X9801, },
    { 31, 0xa438, 0Xd71e, },
    { 31, 0xa438, 0X5d61, },
    { 31, 0xa438, 0Xd701, },
    { 31, 0xa438, 0X1800, },
    { 31, 0xa438, 0X022a, },
    { 31, 0xa438, 0X2005, },
    { 31, 0xa438, 0X091a, },
    { 31, 0xa438, 0X3bd9, },
    { 31, 0xa438, 0X0919, },
    { 31, 0xa438, 0X1800, },
    { 31, 0xa438, 0X0916, },
    { 31, 0xa438, 0X1000, },
    { 31, 0xa438, 0X14c5, },
    { 31, 0xa438, 0Xd703, },
    { 31, 0xa438, 0X3181, },
    { 31, 0xa438, 0X8061, },
    { 31, 0xa438, 0X60ad, },
    { 31, 0xa438, 0X1000, },
    { 31, 0xa438, 0X135c, },
    { 31, 0xa438, 0Xd703, },
    { 31, 0xa438, 0X5fba, },
    { 31, 0xa438, 0X1800, },
    { 31, 0xa438, 0X0cc7, },
    { 31, 0xa438, 0Xd096, },
    { 31, 0xa438, 0Xd1a9, },
    { 31, 0xa438, 0Xd503, },
    { 31, 0xa438, 0X1800, },
    { 31, 0xa438, 0X0c94, },
	{ 31, 0xa438, 0Xa802, },
    { 31, 0xa438, 0Xa301, },
    { 31, 0xa438, 0Xa801, },
    { 31, 0xa438, 0Xc004, },
    { 31, 0xa438, 0Xd710, },
    { 31, 0xa438, 0X4000, },
    { 31, 0xa438, 0X1800, },
    { 31, 0xa438, 0X1e79, },
    { 31, 0xa436, 0XA026, },
    { 31, 0xa438, 0X1e78, },
    { 31, 0xa436, 0XA024, },
    { 31, 0xa438, 0X0c93, },
    { 31, 0xa436, 0XA022, },
    { 31, 0xa438, 0X0cc5, },
    { 31, 0xa436, 0XA020, },
    { 31, 0xa438, 0X0915, },
    { 31, 0xa436, 0XA006, },
    { 31, 0xa438, 0X020a, },
    { 31, 0xa436, 0XA004, },
    { 31, 0xa438, 0X155b, },
    { 31, 0xa436, 0XA002, },
    { 31, 0xa438, 0X1542, },
    { 31, 0xa436, 0XA000, },
    { 31, 0xa438, 0X0fc7, },
    { 31, 0xa436, 0XA008, },
    { 31, 0xa438, 0Xff00, },
```

**n1（Rtl8226b_n1_ramcode）**

```c
{ 31, 0xa436, 0XA016, },
    { 31, 0xa438, 0X0010, },
    { 31, 0xa436, 0XA012, },
    { 31, 0xa438, 0X0000, },
    { 31, 0xa436, 0XA014, },
    { 31, 0xa438, 0X1800, },
    { 31, 0xa438, 0X8010, },
    { 31, 0xa438, 0X1800, },
    { 31, 0xa438, 0X801d, },
    { 31, 0xa438, 0X1800, },
    { 31, 0xa438, 0X802c, },
    { 31, 0xa438, 0X1800, },
    { 31, 0xa438, 0X802c, },
    { 31, 0xa438, 0X1800, },
    { 31, 0xa438, 0X802c, },
    { 31, 0xa438, 0X1800, },
    { 31, 0xa438, 0X802c, },
    { 31, 0xa438, 0X1800, },
    { 31, 0xa438, 0X802c, },
    { 31, 0xa438, 0X1800, },
    { 31, 0xa438, 0X802c, },
    { 31, 0xa438, 0Xd700, },
    { 31, 0xa438, 0X6090, },
    { 31, 0xa438, 0X60d1, },
    { 31, 0xa438, 0Xc95c, },
    { 31, 0xa438, 0Xf007, },
    { 31, 0xa438, 0X60b1, },
    { 31, 0xa438, 0Xc95a, },
    { 31, 0xa438, 0Xf004, },
    { 31, 0xa438, 0Xc956, },
    { 31, 0xa438, 0Xf002, },
    { 31, 0xa438, 0Xc94e, },
    { 31, 0xa438, 0X1800, },
    { 31, 0xa438, 0X00cd, },
    { 31, 0xa438, 0Xd700, },
    { 31, 0xa438, 0X6090, },
    { 31, 0xa438, 0X60d1, },
    { 31, 0xa438, 0Xc95c, },
    { 31, 0xa438, 0Xf007, },
    { 31, 0xa438, 0X60b1, },
    { 31, 0xa438, 0Xc95a, },
    { 31, 0xa438, 0Xf004, },
    { 31, 0xa438, 0Xc956, },
    { 31, 0xa438, 0Xf002, },
    { 31, 0xa438, 0Xc94e, },
    { 31, 0xa438, 0X1000, },
    { 31, 0xa438, 0X022a, },
    { 31, 0xa438, 0X1800, },
    { 31, 0xa438, 0X0132, },
    { 31, 0xa436, 0XA08E, },
    { 31, 0xa438, 0Xffff, },
    { 31, 0xa436, 0XA08C, },
    { 31, 0xa438, 0Xffff, },
    { 31, 0xa436, 0XA08A, },
    { 31, 0xa438, 0Xffff, },
    { 31, 0xa436, 0XA088, },
    { 31, 0xa438, 0Xffff, },
    { 31, 0xa436, 0XA086, },
    { 31, 0xa438, 0Xffff, },
    { 31, 0xa436, 0XA084, },
    { 31, 0xa438, 0Xffff, },
    { 31, 0xa436, 0XA082, },
    { 31, 0xa438, 0X012f, },
    { 31, 0xa436, 0XA080, },
    { 31, 0xa438, 0X00cc, },
    { 31, 0xa436, 0XA090, },
    { 31, 0xa438, 0X0103, },
```

**n2（Rtl8226b_n2_ramcode）**

```c
{ 31, 0xa436, 0XA016, },
    { 31, 0xa438, 0X0020, },
    { 31, 0xa436, 0XA012, },
    { 31, 0xa438, 0X0000, },
    { 31, 0xa436, 0XA014, },
    { 31, 0xa438, 0X1800, },
    { 31, 0xa438, 0X8010, },
    { 31, 0xa438, 0X1800, },
    { 31, 0xa438, 0X8020, },
    { 31, 0xa438, 0X1800, },
    { 31, 0xa438, 0X802a, },
    { 31, 0xa438, 0X1800, },
    { 31, 0xa438, 0X8035, },
    { 31, 0xa438, 0X1800, },
    { 31, 0xa438, 0X803c, },
    { 31, 0xa438, 0X1800, },
    { 31, 0xa438, 0X803c, },
    { 31, 0xa438, 0X1800, },
    { 31, 0xa438, 0X803c, },
    { 31, 0xa438, 0X1800, },
    { 31, 0xa438, 0X803c, },
    { 31, 0xa438, 0Xd107, },
    { 31, 0xa438, 0Xd042, },
    { 31, 0xa438, 0Xa404, },
    { 31, 0xa438, 0X1000, },
    { 31, 0xa438, 0X09df, },
    { 31, 0xa438, 0Xd700, },
    { 31, 0xa438, 0X5fb4, },
    { 31, 0xa438, 0X8280, },
    { 31, 0xa438, 0Xd700, },
    { 31, 0xa438, 0X6065, },
    { 31, 0xa438, 0Xd125, },
    { 31, 0xa438, 0Xf002, },
    { 31, 0xa438, 0Xd12b, },
    { 31, 0xa438, 0Xd040, },
    { 31, 0xa438, 0X1800, },
    { 31, 0xa438, 0X077f, },
    { 31, 0xa438, 0X0cf0, },
    { 31, 0xa438, 0X0c50, },
    { 31, 0xa438, 0Xd104, },
    { 31, 0xa438, 0Xd040, },
    { 31, 0xa438, 0X1000, },
    { 31, 0xa438, 0X0aa8, },
    { 31, 0xa438, 0Xd700, },
    { 31, 0xa438, 0X5fb4, },
    { 31, 0xa438, 0X1800, },
    { 31, 0xa438, 0X0a2e, },
    { 31, 0xa438, 0Xcb9b, },
    { 31, 0xa438, 0Xd110, },
    { 31, 0xa438, 0Xd040, },
    { 31, 0xa438, 0X1000, },
    { 31, 0xa438, 0X0b7b, },
    { 31, 0xa438, 0X1000, },
    { 31, 0xa438, 0X09df, },
    { 31, 0xa438, 0Xd700, },
    { 31, 0xa438, 0X5fb4, },
    { 31, 0xa438, 0X1800, },
    { 31, 0xa438, 0X081b, },
    { 31, 0xa438, 0X1000, },
    { 31, 0xa438, 0X09df, },
    { 31, 0xa438, 0Xd704, },
    { 31, 0xa438, 0X7fb8, },
    { 31, 0xa438, 0Xa718, },
    { 31, 0xa438, 0X1800, },
    { 31, 0xa438, 0X074e, },
    { 31, 0xa436, 0XA10E, },
    { 31, 0xa438, 0Xffff, },
    { 31, 0xa436, 0XA10C, },
    { 31, 0xa438, 0Xffff, },
    { 31, 0xa436, 0XA10A, },
    { 31, 0xa438, 0Xffff, },
    { 31, 0xa436, 0XA108, },
    { 31, 0xa438, 0Xffff, },
    { 31, 0xa436, 0XA106, },
    { 31, 0xa438, 0X074d, },
    { 31, 0xa436, 0XA104, },
    { 31, 0xa438, 0X0818, },
    { 31, 0xa436, 0XA102, },
    { 31, 0xa438, 0X0a2c, },
    { 31, 0xa436, 0XA100, },
    { 31, 0xa438, 0X077e, },
    { 31, 0xa436, 0XA110, },
    { 31, 0xa438, 0X000f, },
```

**uc2（Rtl8226b_uc2_ramcode）**

```c
{ 31, 0xa436, 0Xb87c, },
    { 31, 0xa438, 0X8625, },
    { 31, 0xa436, 0Xb87e, },
    { 31, 0xa438, 0Xaf86, },
    { 31, 0xa438, 0X3daf, },
    { 31, 0xa438, 0X8689, },
    { 31, 0xa438, 0Xaf88, },
    { 31, 0xa438, 0X69af, },
    { 31, 0xa438, 0X8887, },
    { 31, 0xa438, 0Xaf88, },
    { 31, 0xa438, 0X9caf, },
    { 31, 0xa438, 0X889c, },
    { 31, 0xa438, 0Xaf88, },
    { 31, 0xa438, 0X9caf, },
    { 31, 0xa438, 0X889c, },
    { 31, 0xa438, 0Xbf86, },
    { 31, 0xa438, 0X49d7, },
    { 31, 0xa438, 0X0040, },
    { 31, 0xa438, 0X0277, },
    { 31, 0xa438, 0X7daf, },
    { 31, 0xa438, 0X2727, },
    { 31, 0xa438, 0X0000, },
    { 31, 0xa438, 0X7205, },
    { 31, 0xa438, 0X0000, },
    { 31, 0xa438, 0X7208, },
    { 31, 0xa438, 0X0000, },
    { 31, 0xa438, 0X71f3, },
    { 31, 0xa438, 0X0000, },
    { 31, 0xa438, 0X71f6, },
    { 31, 0xa438, 0X0000, },
    { 31, 0xa438, 0X7229, },
    { 31, 0xa438, 0X0000, },
    { 31, 0xa438, 0X722c, },
    { 31, 0xa438, 0X0000, },
    { 31, 0xa438, 0X7217, },
    { 31, 0xa438, 0X0000, },
    { 31, 0xa438, 0X721a, },
    { 31, 0xa438, 0X0000, },
    { 31, 0xa438, 0X721d, },
    { 31, 0xa438, 0X0000, },
    { 31, 0xa438, 0X7211, },
    { 31, 0xa438, 0X0000, },
    { 31, 0xa438, 0X7220, },
    { 31, 0xa438, 0X0000, },
    { 31, 0xa438, 0X7214, },
    { 31, 0xa438, 0X0000, },
    { 31, 0xa438, 0X722f, },
    { 31, 0xa438, 0X0000, },
    { 31, 0xa438, 0X7223, },
    { 31, 0xa438, 0X0000, },
    { 31, 0xa438, 0X7232, },
    { 31, 0xa438, 0X0000, },
    { 31, 0xa438, 0X7226, },
    { 31, 0xa438, 0Xf8f9, },
    { 31, 0xa438, 0Xfae0, },
    { 31, 0xa438, 0X85b3, },
    { 31, 0xa438, 0X3802, },
    { 31, 0xa438, 0Xad27, },
    { 31, 0xa438, 0X02ae, },
    { 31, 0xa438, 0X03af, },
    { 31, 0xa438, 0X8830, },
    { 31, 0xa438, 0X1f66, },
    { 31, 0xa438, 0Xef65, },
    { 31, 0xa438, 0Xbfc2, },
    { 31, 0xa438, 0X1f1a, },
    { 31, 0xa438, 0X96f7, },
    { 31, 0xa438, 0X05ee, },
    { 31, 0xa438, 0Xffd2, },
    { 31, 0xa438, 0X00da, },
    { 31, 0xa438, 0Xf605, },
    { 31, 0xa438, 0Xbfc2, },
    { 31, 0xa438, 0X2f1a, },
    { 31, 0xa438, 0X96f7, },
    { 31, 0xa438, 0X05ee, },
    { 31, 0xa438, 0Xffd2, },
    { 31, 0xa438, 0X00db, },
    { 31, 0xa438, 0Xf605, },
    { 31, 0xa438, 0Xef02, },
    { 31, 0xa438, 0X1f11, },
    { 31, 0xa438, 0X0d42, },
    { 31, 0xa438, 0Xbf88, },
    { 31, 0xa438, 0X4202, },
    { 31, 0xa438, 0X6e7d, },
    { 31, 0xa438, 0Xef02, },
    { 31, 0xa438, 0X1b03, },
    { 31, 0xa438, 0X1f11, },
    { 31, 0xa438, 0X0d42, },
    { 31, 0xa438, 0Xbf88, },
    { 31, 0xa438, 0X4502, },
    { 31, 0xa438, 0X6e7d, },
    { 31, 0xa438, 0Xef02, },
    { 31, 0xa438, 0X1a03, },
    { 31, 0xa438, 0X1f11, },
    { 31, 0xa438, 0X0d42, },
    { 31, 0xa438, 0Xbf88, },
    { 31, 0xa438, 0X4802, },
    { 31, 0xa438, 0X6e7d, },
    { 31, 0xa438, 0Xbfc2, },
    { 31, 0xa438, 0X3f1a, },
    { 31, 0xa438, 0X96f7, },
    { 31, 0xa438, 0X05ee, },
    { 31, 0xa438, 0Xffd2, },
    { 31, 0xa438, 0X00da, },
    { 31, 0xa438, 0Xf605, },
    { 31, 0xa438, 0Xbfc2, },
    { 31, 0xa438, 0X4f1a, },
    { 31, 0xa438, 0X96f7, },
    { 31, 0xa438, 0X05ee, },
    { 31, 0xa438, 0Xffd2, },
    { 31, 0xa438, 0X00db, },
    { 31, 0xa438, 0Xf605, },
    { 31, 0xa438, 0Xef02, },
    { 31, 0xa438, 0X1f11, },
    { 31, 0xa438, 0X0d42, },
    { 31, 0xa438, 0Xbf88, },
    { 31, 0xa438, 0X4b02, },
    { 31, 0xa438, 0X6e7d, },
    { 31, 0xa438, 0Xef02, },
    { 31, 0xa438, 0X1b03, },
    { 31, 0xa438, 0X1f11, },
    { 31, 0xa438, 0X0d42, },
    { 31, 0xa438, 0Xbf88, },
    { 31, 0xa438, 0X4e02, },
    { 31, 0xa438, 0X6e7d, },
    { 31, 0xa438, 0Xef02, },
    { 31, 0xa438, 0X1a03, },
    { 31, 0xa438, 0X1f11, },
    { 31, 0xa438, 0X0d42, },
    { 31, 0xa438, 0Xbf88, },
    { 31, 0xa438, 0X5102, },
    { 31, 0xa438, 0X6e7d, },
    { 31, 0xa438, 0Xef56, },
    { 31, 0xa438, 0Xd020, },
    { 31, 0xa438, 0X1f11, },
    { 31, 0xa438, 0Xbf88, },
    { 31, 0xa438, 0X5402, },
    { 31, 0xa438, 0X6e7d, },
    { 31, 0xa438, 0Xbf88, },
    { 31, 0xa438, 0X5702, },
    { 31, 0xa438, 0X6e7d, },
    { 31, 0xa438, 0Xbf88, },
    { 31, 0xa438, 0X5a02, },
    { 31, 0xa438, 0X6e7d, },
    { 31, 0xa438, 0Xe185, },
    { 31, 0xa438, 0Xa0ef, },
    { 31, 0xa438, 0X0348, },
    { 31, 0xa438, 0X0a28, },
    { 31, 0xa438, 0X05ef, },
    { 31, 0xa438, 0X201b, },
    { 31, 0xa438, 0X01ad, },
    { 31, 0xa438, 0X2735, },
    { 31, 0xa438, 0X1f44, },
    { 31, 0xa438, 0Xe085, },
    { 31, 0xa438, 0X88e1, },
    { 31, 0xa438, 0X8589, },
    { 31, 0xa438, 0Xbf88, },
    { 31, 0xa438, 0X5d02, },
    { 31, 0xa438, 0X6e7d, },
    { 31, 0xa438, 0Xe085, },
    { 31, 0xa438, 0X8ee1, },
    { 31, 0xa438, 0X858f, },
    { 31, 0xa438, 0Xbf88, },
    { 31, 0xa438, 0X6002, },
    { 31, 0xa438, 0X6e7d, },
    { 31, 0xa438, 0Xe085, },
    { 31, 0xa438, 0X94e1, },
    { 31, 0xa438, 0X8595, },
    { 31, 0xa438, 0Xbf88, },
    { 31, 0xa438, 0X6302, },
    { 31, 0xa438, 0X6e7d, },
    { 31, 0xa438, 0Xe085, },
    { 31, 0xa438, 0X9ae1, },
    { 31, 0xa438, 0X859b, },
    { 31, 0xa438, 0Xbf88, },
    { 31, 0xa438, 0X6602, },
    { 31, 0xa438, 0X6e7d, },
    { 31, 0xa438, 0Xaf88, },
    { 31, 0xa438, 0X3cbf, },
    { 31, 0xa438, 0X883f, },
    { 31, 0xa438, 0X026e, },
    { 31, 0xa438, 0X9cad, },
    { 31, 0xa438, 0X2835, },
    { 31, 0xa438, 0X1f44, },
    { 31, 0xa438, 0Xe08f, },
    { 31, 0xa438, 0Xf8e1, },
    { 31, 0xa438, 0X8ff9, },
    { 31, 0xa438, 0Xbf88, },
    { 31, 0xa438, 0X5d02, },
    { 31, 0xa438, 0X6e7d, },
    { 31, 0xa438, 0Xe08f, },
    { 31, 0xa438, 0Xfae1, },
    { 31, 0xa438, 0X8ffb, },
    { 31, 0xa438, 0Xbf88, },
    { 31, 0xa438, 0X6002, },
    { 31, 0xa438, 0X6e7d, },
    { 31, 0xa438, 0Xe08f, },
    { 31, 0xa438, 0Xfce1, },
    { 31, 0xa438, 0X8ffd, },
    { 31, 0xa438, 0Xbf88, },
    { 31, 0xa438, 0X6302, },
    { 31, 0xa438, 0X6e7d, },
    { 31, 0xa438, 0Xe08f, },
    { 31, 0xa438, 0Xfee1, },
    { 31, 0xa438, 0X8fff, },
    { 31, 0xa438, 0Xbf88, },
    { 31, 0xa438, 0X6602, },
    { 31, 0xa438, 0X6e7d, },
    { 31, 0xa438, 0Xaf88, },
    { 31, 0xa438, 0X3ce1, },
    { 31, 0xa438, 0X85a1, },
    { 31, 0xa438, 0X1b21, },
    { 31, 0xa438, 0Xad37, },
    { 31, 0xa438, 0X341f, },
    { 31, 0xa438, 0X44e0, },
    { 31, 0xa438, 0X858a, },
    { 31, 0xa438, 0Xe185, },
    { 31, 0xa438, 0X8bbf, },
    { 31, 0xa438, 0X885d, },
    { 31, 0xa438, 0X026e, },
    { 31, 0xa438, 0X7de0, },
    { 31, 0xa438, 0X8590, },
    { 31, 0xa438, 0Xe185, },
    { 31, 0xa438, 0X91bf, },
    { 31, 0xa438, 0X8860, },
    { 31, 0xa438, 0X026e, },
    { 31, 0xa438, 0X7de0, },
    { 31, 0xa438, 0X8596, },
    { 31, 0xa438, 0Xe185, },
    { 31, 0xa438, 0X97bf, },
    { 31, 0xa438, 0X8863, },
    { 31, 0xa438, 0X026e, },
    { 31, 0xa438, 0X7de0, },
    { 31, 0xa438, 0X859c, },
    { 31, 0xa438, 0Xe185, },
    { 31, 0xa438, 0X9dbf, },
    { 31, 0xa438, 0X8866, },
    { 31, 0xa438, 0X026e, },
    { 31, 0xa438, 0X7dae, },
    { 31, 0xa438, 0X401f, },
    { 31, 0xa438, 0X44e0, },
    { 31, 0xa438, 0X858c, },
    { 31, 0xa438, 0Xe185, },
    { 31, 0xa438, 0X8dbf, },
    { 31, 0xa438, 0X885d, },
    { 31, 0xa438, 0X026e, },
    { 31, 0xa438, 0X7de0, },
    { 31, 0xa438, 0X8592, },
    { 31, 0xa438, 0Xe185, },
    { 31, 0xa438, 0X93bf, },
    { 31, 0xa438, 0X8860, },
    { 31, 0xa438, 0X026e, },
    { 31, 0xa438, 0X7de0, },
    { 31, 0xa438, 0X8598, },
    { 31, 0xa438, 0Xe185, },
    { 31, 0xa438, 0X99bf, },
    { 31, 0xa438, 0X8863, },
    { 31, 0xa438, 0X026e, },
    { 31, 0xa438, 0X7de0, },
    { 31, 0xa438, 0X859e, },
    { 31, 0xa438, 0Xe185, },
    { 31, 0xa438, 0X9fbf, },
    { 31, 0xa438, 0X8866, },
    { 31, 0xa438, 0X026e, },
    { 31, 0xa438, 0X7dae, },
    { 31, 0xa438, 0X0ce1, },
    { 31, 0xa438, 0X85b3, },
    { 31, 0xa438, 0X3904, },
    { 31, 0xa438, 0Xac2f, },
    { 31, 0xa438, 0X04ee, },
    { 31, 0xa438, 0X85b3, },
    { 31, 0xa438, 0X00af, },
    { 31, 0xa438, 0X39d9, },
    { 31, 0xa438, 0X22ac, },
    { 31, 0xa438, 0Xeaf0, },
    { 31, 0xa438, 0Xacf6, },
    { 31, 0xa438, 0Xf0ac, },
    { 31, 0xa438, 0Xfaf0, },
    { 31, 0xa438, 0Xacf8, },
    { 31, 0xa438, 0Xf0ac, },
    { 31, 0xa438, 0Xfcf0, },
    { 31, 0xa438, 0Xad00, },
    { 31, 0xa438, 0Xf0ac, },
    { 31, 0xa438, 0Xfef0, },
    { 31, 0xa438, 0Xacf0, },
    { 31, 0xa438, 0Xf0ac, },
    { 31, 0xa438, 0Xf4f0, },
    { 31, 0xa438, 0Xacf2, },
    { 31, 0xa438, 0Xf0ac, },
    { 31, 0xa438, 0Xb0f0, },
    { 31, 0xa438, 0Xacae, },
    { 31, 0xa438, 0Xf0ac, },
    { 31, 0xa438, 0Xacf0, },
    { 31, 0xa438, 0Xacaa, },
    { 31, 0xa438, 0Xa100, },
    { 31, 0xa438, 0X0ce1, },
    { 31, 0xa438, 0X8ff7, },
    { 31, 0xa438, 0Xbf88, },
    { 31, 0xa438, 0X8402, },
    { 31, 0xa438, 0X6e7d, },
    { 31, 0xa438, 0Xaf26, },
    { 31, 0xa438, 0Xe9e1, },
    { 31, 0xa438, 0X8ff6, },
    { 31, 0xa438, 0Xbf88, },
    { 31, 0xa438, 0X8402, },
    { 31, 0xa438, 0X6e7d, },
    { 31, 0xa438, 0Xaf26, },
    { 31, 0xa438, 0Xf520, },
    { 31, 0xa438, 0Xac86, },
    { 31, 0xa438, 0Xbf88, },
    { 31, 0xa438, 0X3f02, },
    { 31, 0xa438, 0X6e9c, },
    { 31, 0xa438, 0Xad28, },
    { 31, 0xa438, 0X03af, },
    { 31, 0xa438, 0X3324, },
    { 31, 0xa438, 0Xad38, },
    { 31, 0xa438, 0X03af, },
    { 31, 0xa438, 0X32e6, },
    { 31, 0xa438, 0Xaf32, },
    { 31, 0xa438, 0Xfb00, },
    { 31, 0xa436, 0Xb87c, },
    { 31, 0xa438, 0X8ff6, },
    { 31, 0xa436, 0Xb87e, },
    { 31, 0xa438, 0X0705, },
    { 31, 0xa436, 0Xb87c, },
    { 31, 0xa438, 0X8ff8, },
    { 31, 0xa436, 0Xb87e, },
    { 31, 0xa438, 0X19cc, },
    { 31, 0xa436, 0Xb87c, },
    { 31, 0xa438, 0X8ffa, },
    { 31, 0xa436, 0Xb87e, },
    { 31, 0xa438, 0X28e3, },
    { 31, 0xa436, 0Xb87c, },
    { 31, 0xa438, 0X8ffc, },
    { 31, 0xa436, 0Xb87e, },
    { 31, 0xa438, 0X1047, },
    { 31, 0xa436, 0Xb87c, },
    { 31, 0xa438, 0X8ffe, },
    { 31, 0xa436, 0Xb87e, },
    { 31, 0xa438, 0X0a45, },
    { 31, 0xa436, 0Xb85e, },
    { 31, 0xa438, 0X271E, },
    { 31, 0xa436, 0Xb860, },
    { 31, 0xa438, 0X3846, },
    { 31, 0xa436, 0Xb862, },
    { 31, 0xa438, 0X26E6, },
    { 31, 0xa436, 0Xb864, },
    { 31, 0xa438, 0X32E3, },
    { 31, 0xa436, 0Xb886, },
    { 31, 0xa438, 0Xffff, },
    { 31, 0xa436, 0Xb888, },
    { 31, 0xa438, 0Xffff, },
    { 31, 0xa436, 0Xb88a, },
    { 31, 0xa438, 0Xffff, },
    { 31, 0xa436, 0Xb88c, },
    { 31, 0xa438, 0Xffff, },
    { 31, 0xa436, 0Xb838, },
    { 31, 0xa438, 0X000f, },
```

**uc（Rtl8226b_uc_ramcode）**

```c
{ 31, 0xa436, 0X846e, },
    { 31, 0xa438, 0Xaf84, },
    { 31, 0xa438, 0X86af, },
    { 31, 0xa438, 0X8690, },
    { 31, 0xa438, 0Xaf86, },
    { 31, 0xa438, 0Xa4af, },
    { 31, 0xa438, 0X86a4, },
    { 31, 0xa438, 0Xaf86, },
    { 31, 0xa438, 0Xa4af, },
    { 31, 0xa438, 0X86a4, },
    { 31, 0xa438, 0Xaf86, },
    { 31, 0xa438, 0Xa4af, },
    { 31, 0xa438, 0X86a4, },
    { 31, 0xa438, 0Xee82, },
    { 31, 0xa438, 0X5f00, },
    { 31, 0xa438, 0X0284, },
    { 31, 0xa438, 0X90af, },
    { 31, 0xa438, 0X0441, },
    { 31, 0xa438, 0Xf8e0, },
    { 31, 0xa438, 0X8ff3, },
    { 31, 0xa438, 0Xa000, },
    { 31, 0xa438, 0X0502, },
    { 31, 0xa438, 0X84a4, },
    { 31, 0xa438, 0Xae06, },
    { 31, 0xa438, 0Xa001, },
    { 31, 0xa438, 0X0302, },
    { 31, 0xa438, 0X84c8, },
    { 31, 0xa438, 0Xfc04, },
    { 31, 0xa438, 0Xf8f9, },
    { 31, 0xa438, 0Xef59, },
    { 31, 0xa438, 0Xe080, },
    { 31, 0xa438, 0X15ad, },
    { 31, 0xa438, 0X2702, },
    { 31, 0xa438, 0Xae03, },
    { 31, 0xa438, 0Xaf84, },
    { 31, 0xa438, 0Xc3bf, },
    { 31, 0xa438, 0X53ca, },
    { 31, 0xa438, 0X0252, },
    { 31, 0xa438, 0Xc8ad, },
    { 31, 0xa438, 0X2807, },
    { 31, 0xa438, 0X0285, },
    { 31, 0xa438, 0X2cee, },
    { 31, 0xa438, 0X8ff3, },
    { 31, 0xa438, 0X01ef, },
    { 31, 0xa438, 0X95fd, },
    { 31, 0xa438, 0Xfc04, },
    { 31, 0xa438, 0Xf8f9, },
    { 31, 0xa438, 0Xfaef, },
    { 31, 0xa438, 0X69bf, },
    { 31, 0xa438, 0X53ca, },
    { 31, 0xa438, 0X0252, },
    { 31, 0xa438, 0Xc8ac, },
    { 31, 0xa438, 0X2822, },
    { 31, 0xa438, 0Xd480, },
    { 31, 0xa438, 0X00bf, },
    { 31, 0xa438, 0X8684, },
    { 31, 0xa438, 0X0252, },
    { 31, 0xa438, 0Xa9bf, },
    { 31, 0xa438, 0X8687, },
    { 31, 0xa438, 0X0252, },
    { 31, 0xa438, 0Xa9bf, },
    { 31, 0xa438, 0X868a, },
    { 31, 0xa438, 0X0252, },
    { 31, 0xa438, 0Xa9bf, },
    { 31, 0xa438, 0X868d, },
    { 31, 0xa438, 0X0252, },
    { 31, 0xa438, 0Xa9ee, },
    { 31, 0xa438, 0X8ff3, },
    { 31, 0xa438, 0X00af, },
    { 31, 0xa438, 0X8526, },
    { 31, 0xa438, 0Xe08f, },
    { 31, 0xa438, 0Xf4e1, },
    { 31, 0xa438, 0X8ff5, },
    { 31, 0xa438, 0Xe28f, },
    { 31, 0xa438, 0Xf6e3, },
    { 31, 0xa438, 0X8ff7, },
    { 31, 0xa438, 0X1b45, },
    { 31, 0xa438, 0Xac27, },
    { 31, 0xa438, 0X0eee, },
    { 31, 0xa438, 0X8ff4, },
    { 31, 0xa438, 0X00ee, },
    { 31, 0xa438, 0X8ff5, },
    { 31, 0xa438, 0X0002, },
    { 31, 0xa438, 0X852c, },
    { 31, 0xa438, 0Xaf85, },
    { 31, 0xa438, 0X26e0, },
    { 31, 0xa438, 0X8ff4, },
    { 31, 0xa438, 0Xe18f, },
    { 31, 0xa438, 0Xf52c, },
    { 31, 0xa438, 0X0001, },
    { 31, 0xa438, 0Xe48f, },
    { 31, 0xa438, 0Xf4e5, },
    { 31, 0xa438, 0X8ff5, },
    { 31, 0xa438, 0Xef96, },
    { 31, 0xa438, 0Xfefd, },
    { 31, 0xa438, 0Xfc04, },
    { 31, 0xa438, 0Xf8f9, },
    { 31, 0xa438, 0Xef59, },
    { 31, 0xa438, 0Xbf53, },
    { 31, 0xa438, 0X2202, },
    { 31, 0xa438, 0X52c8, },
    { 31, 0xa438, 0Xa18b, },
    { 31, 0xa438, 0X02ae, },
    { 31, 0xa438, 0X03af, },
    { 31, 0xa438, 0X85da, },
    { 31, 0xa438, 0Xbf57, },
    { 31, 0xa438, 0X7202, },
    { 31, 0xa438, 0X52c8, },
    { 31, 0xa438, 0Xe48f, },
    { 31, 0xa438, 0Xf8e5, },
    { 31, 0xa438, 0X8ff9, },
    { 31, 0xa438, 0Xbf57, },
    { 31, 0xa438, 0X7502, },
    { 31, 0xa438, 0X52c8, },
    { 31, 0xa438, 0Xe48f, },
    { 31, 0xa438, 0Xfae5, },
    { 31, 0xa438, 0X8ffb, },
    { 31, 0xa438, 0Xbf57, },
    { 31, 0xa438, 0X7802, },
    { 31, 0xa438, 0X52c8, },
    { 31, 0xa438, 0Xe48f, },
    { 31, 0xa438, 0Xfce5, },
    { 31, 0xa438, 0X8ffd, },
    { 31, 0xa438, 0Xbf57, },
    { 31, 0xa438, 0X7b02, },
    { 31, 0xa438, 0X52c8, },
    { 31, 0xa438, 0Xe48f, },
    { 31, 0xa438, 0Xfee5, },
    { 31, 0xa438, 0X8fff, },
    { 31, 0xa438, 0Xbf57, },
    { 31, 0xa438, 0X6c02, },
    { 31, 0xa438, 0X52c8, },
    { 31, 0xa438, 0Xa102, },
    { 31, 0xa438, 0X13ee, },
    { 31, 0xa438, 0X8ffc, },
    { 31, 0xa438, 0X80ee, },
    { 31, 0xa438, 0X8ffd, },
    { 31, 0xa438, 0X00ee, },
    { 31, 0xa438, 0X8ffe, },
    { 31, 0xa438, 0X80ee, },
    { 31, 0xa438, 0X8fff, },
    { 31, 0xa438, 0X00af, },
    { 31, 0xa438, 0X8599, },
    { 31, 0xa438, 0Xa101, },
    { 31, 0xa438, 0X0cbf, },
    { 31, 0xa438, 0X534c, },
    { 31, 0xa438, 0X0252, },
    { 31, 0xa438, 0Xc8a1, },
    { 31, 0xa438, 0X0303, },
    { 31, 0xa438, 0Xaf85, },
    { 31, 0xa438, 0X77bf, },
    { 31, 0xa438, 0X5322, },
    { 31, 0xa438, 0X0252, },
    { 31, 0xa438, 0Xc8a1, },
    { 31, 0xa438, 0X8b02, },
    { 31, 0xa438, 0Xae03, },
    { 31, 0xa438, 0Xaf86, },
    { 31, 0xa438, 0X64e0, },
    { 31, 0xa438, 0X8ff8, },
    { 31, 0xa438, 0Xe18f, },
    { 31, 0xa438, 0Xf9bf, },
    { 31, 0xa438, 0X8684, },
    { 31, 0xa438, 0X0252, },
    { 31, 0xa438, 0Xa9e0, },
    { 31, 0xa438, 0X8ffa, },
    { 31, 0xa438, 0Xe18f, },
    { 31, 0xa438, 0Xfbbf, },
    { 31, 0xa438, 0X8687, },
    { 31, 0xa438, 0X0252, },
    { 31, 0xa438, 0Xa9e0, },
    { 31, 0xa438, 0X8ffc, },
    { 31, 0xa438, 0Xe18f, },
    { 31, 0xa438, 0Xfdbf, },
    { 31, 0xa438, 0X868a, },
    { 31, 0xa438, 0X0252, },
    { 31, 0xa438, 0Xa9e0, },
    { 31, 0xa438, 0X8ffe, },
    { 31, 0xa438, 0Xe18f, },
    { 31, 0xa438, 0Xffbf, },
    { 31, 0xa438, 0X868d, },
    { 31, 0xa438, 0X0252, },
    { 31, 0xa438, 0Xa9af, },
    { 31, 0xa438, 0X867f, },
    { 31, 0xa438, 0Xbf53, },
    { 31, 0xa438, 0X2202, },
    { 31, 0xa438, 0X52c8, },
    { 31, 0xa438, 0Xa144, },
    { 31, 0xa438, 0X3cbf, },
    { 31, 0xa438, 0X547b, },
    { 31, 0xa438, 0X0252, },
    { 31, 0xa438, 0Xc8e4, },
    { 31, 0xa438, 0X8ff8, },
    { 31, 0xa438, 0Xe58f, },
    { 31, 0xa438, 0Xf9bf, },
    { 31, 0xa438, 0X547e, },
    { 31, 0xa438, 0X0252, },
    { 31, 0xa438, 0Xc8e4, },
    { 31, 0xa438, 0X8ffa, },
    { 31, 0xa438, 0Xe58f, },
    { 31, 0xa438, 0Xfbbf, },
    { 31, 0xa438, 0X5481, },
    { 31, 0xa438, 0X0252, },
    { 31, 0xa438, 0Xc8e4, },
    { 31, 0xa438, 0X8ffc, },
    { 31, 0xa438, 0Xe58f, },
    { 31, 0xa438, 0Xfdbf, },
    { 31, 0xa438, 0X5484, },
    { 31, 0xa438, 0X0252, },
    { 31, 0xa438, 0Xc8e4, },
    { 31, 0xa438, 0X8ffe, },
    { 31, 0xa438, 0Xe58f, },
    { 31, 0xa438, 0Xffbf, },
    { 31, 0xa438, 0X5322, },
    { 31, 0xa438, 0X0252, },
    { 31, 0xa438, 0Xc8a1, },
    { 31, 0xa438, 0X4448, },
    { 31, 0xa438, 0Xaf85, },
    { 31, 0xa438, 0Xa7bf, },
    { 31, 0xa438, 0X5322, },
    { 31, 0xa438, 0X0252, },
    { 31, 0xa438, 0Xc8a1, },
    { 31, 0xa438, 0X313c, },
    { 31, 0xa438, 0Xbf54, },
    { 31, 0xa438, 0X7b02, },
    { 31, 0xa438, 0X52c8, },
    { 31, 0xa438, 0Xe48f, },
    { 31, 0xa438, 0Xf8e5, },
    { 31, 0xa438, 0X8ff9, },
    { 31, 0xa438, 0Xbf54, },
    { 31, 0xa438, 0X7e02, },
    { 31, 0xa438, 0X52c8, },
    { 31, 0xa438, 0Xe48f, },
    { 31, 0xa438, 0Xfae5, },
    { 31, 0xa438, 0X8ffb, },
    { 31, 0xa438, 0Xbf54, },
    { 31, 0xa438, 0X8102, },
    { 31, 0xa438, 0X52c8, },
    { 31, 0xa438, 0Xe48f, },
    { 31, 0xa438, 0Xfce5, },
    { 31, 0xa438, 0X8ffd, },
    { 31, 0xa438, 0Xbf54, },
    { 31, 0xa438, 0X8402, },
    { 31, 0xa438, 0X52c8, },
    { 31, 0xa438, 0Xe48f, },
    { 31, 0xa438, 0Xfee5, },
    { 31, 0xa438, 0X8fff, },
    { 31, 0xa438, 0Xbf53, },
    { 31, 0xa438, 0X2202, },
    { 31, 0xa438, 0X52c8, },
    { 31, 0xa438, 0Xa131, },
    { 31, 0xa438, 0X03af, },
    { 31, 0xa438, 0X85a7, },
    { 31, 0xa438, 0Xd480, },
    { 31, 0xa438, 0X00bf, },
    { 31, 0xa438, 0X8684, },
    { 31, 0xa438, 0X0252, },
    { 31, 0xa438, 0Xa9bf, },
    { 31, 0xa438, 0X8687, },
    { 31, 0xa438, 0X0252, },
    { 31, 0xa438, 0Xa9bf, },
    { 31, 0xa438, 0X868a, },
    { 31, 0xa438, 0X0252, },
    { 31, 0xa438, 0Xa9bf, },
    { 31, 0xa438, 0X868d, },
    { 31, 0xa438, 0X0252, },
    { 31, 0xa438, 0Xa9ef, },
    { 31, 0xa438, 0X95fd, },
    { 31, 0xa438, 0Xfc04, },
    { 31, 0xa438, 0Xf0d1, },
    { 31, 0xa438, 0X2af0, },
    { 31, 0xa438, 0Xd12c, },
    { 31, 0xa438, 0Xf0d1, },
    { 31, 0xa438, 0X44f0, },
    { 31, 0xa438, 0Xd146, },
    { 31, 0xa438, 0Xbf86, },
    { 31, 0xa438, 0Xa102, },
    { 31, 0xa438, 0X52c8, },
    { 31, 0xa438, 0Xbf86, },
    { 31, 0xa438, 0Xa102, },
    { 31, 0xa438, 0X52c8, },
    { 31, 0xa438, 0Xd101, },
    { 31, 0xa438, 0Xaf06, },
    { 31, 0xa438, 0Xa570, },
    { 31, 0xa438, 0Xce42, },
    { 31, 0xa436, 0Xb818, },
    { 31, 0xa438, 0X043d, },
    { 31, 0xa436, 0Xb81a, },
    { 31, 0xa438, 0X06a3, },
    { 31, 0xa436, 0Xb81c, },
    { 31, 0xa438, 0Xffff, },
    { 31, 0xa436, 0Xb81e, },
    { 31, 0xa438, 0Xffff, },
    { 31, 0xa436, 0Xb850, },
    { 31, 0xa438, 0Xffff, },
    { 31, 0xa436, 0Xb852, },
    { 31, 0xa438, 0Xffff, },
    { 31, 0xa436, 0Xb878, },
    { 31, 0xa438, 0Xffff, },
    { 31, 0xa436, 0Xb884, },
    { 31, 0xa438, 0Xffff, },
    { 31, 0xa436, 0Xb832, },
    { 31, 0xa438, 0X0003, },
```

**data（Rtl8226b_data_ramcode）**

（空表，原厂源码中无任何条目）

**isram_patch（Rtl8226b_isram_patch）**

（空表，原厂源码中无任何条目）

> 上述序列为原厂内部 DSP/模拟微码与参数，原厂未提供符号名与逐 bit 定义；此处按原始顺序完整保留，未推测字段含义。


### 七、Linux 下操作示例

#### 1. 最常用：ethtool / ip（无需写代码）

```bash
# 查看链路、速率、双工、PHY 统计
ip link show enx00e04cxxxx
ethtool enx00e04cxxxx
ethtool -i enx00e04cxxxx          # 驱动/版本/总线
ethtool -S enx00e04cxxxx          # PHY/驱动统计计数器
ethtool -e enx00e04cxxxx          # 读 EEPROM/OTP（驱动支持时）
ethtool -g/-G enx00e04cxxxx       # 查看/设置 ring
ethtool -k/-K enx00e04cxxxx       # 查看/设置 offload（checksum/TSO/VLAN）

# 运行时改 MAC（写 PLA_IDR，掉电后 OTP 默认仍在）
sudo ip link set enx00e04cxxxx down
sudo ip link set enx00e04cxxxx address 00:e0:4c:11:22:33
sudo ip link set enx00e04cxxxx up
```

#### 2. 嵌入式：设备树指定 MAC（驱动第一优先级读取）

```dts
&usbhost {
    rtl8153: ethernet@1 {
        compatible = "realtek,rtl8153";
        reg = <1>;
        local-mac-address = [00 e0 4c 11 22 33];
    };
};
```

#### 3. 用户态直接访问寄存器：pyusb（vendor 控制传输）

核心是 EP0 控制传输：`bmRequestType=0xC0(读)/0x40(写)`，`bRequest=0x05`，
`wValue=寄存器地址`，`wIndex=MCU类型 | 字节使能`。

```python
# pip install pyusb
import usb.core, usb.util

VID, PID = 0x0bda, 0x8153            # 按实际 PID
dev = usb.core.find(idVendor=VID, idProduct=PID)
assert dev is not None

MCU_PLA, MCU_USB = 0x0100, 0x0000
BE_DWORD, BE_SIX = 0xff, 0x3f
REQ_REGS = 0x05

def ocp_read(addr, mcu, byte_en, length):
    return dev.ctrl_transfer(
        0xC0, REQ_REGS, addr, mcu | byte_en, length)   # IN, vendor

def ocp_write(addr, mcu, byte_en, data):
    return dev.ctrl_transfer(
        0x40, REQ_REGS, addr, mcu | byte_en, data)     # OUT, vendor

# 读 MAC（PLA_IDR=0xC000，读 8 字节，低 6 字节有效）
raw = ocp_read(0xC000, MCU_PLA, BE_SIX, 8)
print("MAC =", ":".join(f"{b:02x}" for b in raw[:6]))

# 读 USB 设备状态（USB_DEV_STAT=0xB808，USB 域，dword）
st = ocp_read(0xB808, MCU_USB, BE_DWORD, 4)
print("DEV_STAT = 0x%02x" % st[0])
```

> 注意：标准驱动(r8152)已绑定设备时，用户态再发 vendor 请求可能与驱动冲突；
> 调试可先 `sudo unbind` 驱动，或在自有固件/无驱动状态下进行。地址必须 4 字节对齐。

#### 4. 用户态 C 版：libusb

```c
#include <libusb-1.0/libusb.h>
int main(void) {
    libusb_init(NULL);
    libusb_device_handle *h = libusb_open_device_with_vid_pid(
        NULL, 0x0bda, 0x8153);
    unsigned char buf[8] = {0};
    int transferred;
    /* 读 PLA_IDR：IN(0xC0), req=0x05, val=0xC000, index=0x0100|0x3f */
    libusb_control_transfer(h, 0xC0, 0x05, 0xC000,
        0x0100 | 0x3f, buf, 8, 1000);
    return 0;
}
```
编译：`gcc t.c $(pkg-config --cflags --libs libusb-1.0)`

#### 5. 内核驱动内：r8152 提供的 OCP 接口（写内核模块时）

```c
/* 单字节/16位/32位读写，type 取 MCU_TYPE_PLA / MCU_TYPE_USB */
int ocp_read_byte (struct r8152 *tp, u16 type, u16 addr, u8 *data);
int ocp_read_word (struct r8152 *tp, u16 type, u16 addr, u16 *data);
int ocp_read_dword(struct r8152 *tp, u16 type, u16 addr, u32 *data);
int ocp_write_byte (struct r8152 *tp, u16 type, u16 addr, u8 data);
int ocp_write_word (struct r8152 *tp, u16 type, u16 addr, u16 data);
int ocp_write_dword(struct r8152 *tp, u16 type, u16 addr, u32 data);

/* 位操作便捷宏 */
ocp_word_set_bits(tp, MCU_TYPE_PLA, PLA_RCR, RCR_APM);
ocp_dword_clr_bits(tp, MCU_TYPE_USB, USB_LPM_CONFIG, LPM_U1U2_EN);

/* PHY 访问：标准 MDIO（OCP_BASE_MII 映射）/ 厂商私有 / tgphy */
r8152_mdio_read(tp, MII_BMCR);
r8152_phy_read(tp, 0x????);     /* 经 PLA_OCP_GPHY_BASE 选页 */
rtl_tgphy_access(tp, addr, &v, false);
```

#### 6. PHY 调试工具的注意点

- 内部 PHY 是**片内模块、固定地址 32**，不挂在 Linux 外部 `mii_bus` 上，
  所以 `mdio-tools`/`phytool` 通常**枚举不到**它；
- 要直接读写 PHY 寄存器，需走上面的 **vendor 控制传输**（PLA_PHYAR 或 GPHY 间接窗口），
  或使用驱动提供的 `ethtool` 统计/EEPROM 接口。

---

# 附录　RTL815x 寄存器全量数据表（CSV 原样，195 项）

| 地址 | 域 | 寄存器 | 访问宽度 | 分组 | 属性 | 功能描述 | 位段 |
|---|---|---|---|---|---|---|---|
| 0x8011 | SRAM/间接 | SRAM_GREEN_CFG |  | G15 | 私有 | 绿色以太网配置。GREEN_ETH_EN 使能 Green Ethernet；R_TUNE_EN 使能发送幅度/电阻自动调谐，配合线缆长度动态降功耗。 | GREEN_ETH_EN=BIT(15); R_TUNE_EN=BIT(11) |
| 0x8012 | SRAM/间接 | SRAM_LPF_CFG |  | G15 | 私有 | 低功耗功能(LPF)配置。LPF_AUTO_TUNE 使能低通滤波器/模拟参数自动调谐。 | LPF_AUTO_TUNE=0x8000 |
| 0x801E | SRAM/间接 | SRAM_GPHY_FW_VER |  | G11 | 私有 | 千兆/2.5G PHY 内部 SRAM 固件(ramcode)版本号，驱动据此判断是否需要下发更新补丁。 |  |
| 0x8080 | SRAM/间接 | SRAM_10M_AMP1 |  | G15 | 私有 | 10M 发送幅度/偏置配置1，GDAC_IB_UPALL 调整千兆 DAC 上拉偏置电流。 | GDAC_IB_UPALL=0x0008 |
| 0x8082 | SRAM/间接 | SRAM_10M_AMP2 |  | G15 | 私有 | 10M 发送幅度配置2，AMP_DN 调整下拉幅度，用于波形/EMI 调校。 | AMP_DN=0x0200 |
| 0x8084 | SRAM/间接 | SRAM_IMPEDANCE |  | G15 | 私有 | 驱动阻抗配置，RX_DRIVING_MASK 设定接收/驱动阻抗，影响回波与匹配。 | RX_DRIVING_MASK=0x6000 |
| 0xA387 | 其他 | DEVICE_ID_THINKPAD_USB_C_DOCK_GEN2 |  | G16 | 常量 | Lenovo ThinkPad USB-C Dock Gen2 坞站设备标识常量，用于识别特定 OEM 坞站，非寄存器。 |  |
| 0xA400 | SRAM/间接 | OCP_BASE_MII |  | G4 | 私有 | 标准 MII/MDIO 寄存器组的 OCP 映射基址(0xA400)。Clause22 寄存器按 reg*2 偏移访问。 |  |
| 0xA41A | SRAM/间接 | OCP_EEE_AR |  | G8 | 私有 | EEE 间接访问寄存器。FUN_ADDR 选择地址、FUN_DATA 选择数据窗口，用于 EEE 子寄存器间接读写。 | FUN_ADDR=0x0000; FUN_DATA=0x4000 |
| 0xA41C | SRAM/间接 | OCP_EEE_DATA |  | G8 | 私有 | EEE 间接访问数据寄存器，配合 OCP_EEE_AR 读写 EEE 参数。 |  |
| 0xA420 | SRAM/间接 | OCP_PHY_STATUS |  | G4 | 私有 | PHY 全局状态机。PHY_STAT_MASK 取状态：EXT_INIT(扩展初始化)、LAN_ON(链路正常)、PWRDN(掉电)等。 | PHY_STAT_MASK=0x0007; PHY_STAT_EXT_INIT=2; PHY_STAT_LAN_ON=3; PHY_STAT_PWRDN=5 |
| 0xA424 | SRAM/间接 | OCP_INTR_EN |  | G4 | 私有 | PHY 中断使能。INTR_SPEED_FORCE 强制速度相关中断。 | INTR_SPEED_FORCE=BIT(3) |
| 0xA42C | SRAM/间接 | OCP_NCTL_CFG |  | G4 | 私有 | NIC/模拟控制配置。PGA_RETURN_EN 使能可编程增益放大器返回路径。 | PGA_RETURN_EN=BIT(1) |
| 0xA430 | SRAM/间接 | OCP_POWER_CFG |  | G5 | 私有 | PHY 电源配置。EN_ALDPS 使能自动链路下降节能；EN_10M_PLLOFF 允许 10M 关 PLL；EEE_CLKDIV_EN 使能 EEE 时钟分频。 | EEE_CLKDIV_EN=0x8000; EN_ALDPS=0x0004; EN_10M_PLLOFF=0x0001 |
| 0xA432 | SRAM/间接 | OCP_EEE_CFG |  | G8 | 私有 | EEE 配置。EEE10_EN 使能 10M EEE；CTAP_SHORT_EN 使能线缆抽头/短距检测。 | CTAP_SHORT_EN=0x0040; EEE10_EN=0x0010 |
| 0xA436 | SRAM/间接 | OCP_SRAM_ADDR |  | G4 | 私有 | PHY SRAM 间接访问地址寄存器。 |  |
| 0xA438 | SRAM/间接 | OCP_SRAM_DATA |  | G4 | 私有 | PHY SRAM 间接访问数据寄存器，配合 addr 读写 PHY 内部 SRAM。 |  |
| 0xA442 | SRAM/间接 | OCP_DOWN_SPEED |  | G5 | 私有 | 降速/时钟配置。EN_EEE_* 控制各速率 EEE；EN_10M_CLKDIV 使能 10M 时钟分频；EN_10M_BGOFF 关闭 10M 带隙以省电。 | EN_EEE_CMODE=BIT(14); EN_EEE_1000=BIT(13); EN_EEE_100=BIT(12); EN_10M_CLKDIV=BIT(11); EN_10M_BGOFF=0x0080 |
| 0xA5C4 | SRAM/间接 | OCP_EEE_ABLE |  | G8 | 私有 | 本端 EEE 能力寄存器（支持的速率能力）。 |  |
| 0xA5D0 | SRAM/间接 | OCP_EEE_ADV |  | G8 | 私有 | EEE 通告(advertise)寄存器，自协商时通告 EEE 能力。 |  |
| 0xA5D2 | SRAM/间接 | OCP_EEE_LPABLE |  | G8 | 私有 | 链路伙伴 EEE 能力(link partner ability)寄存器。 |  |
| 0xA5D4 | SRAM/间接 | OCP_10GBT_CTRL |  | G4 | 私有 | 多速率/10G BASE-T 控制。RTL_ADV2_5G_F_R 通告 2.5G 能力。 | RTL_ADV2_5G_F_R=BIT(5) |
| 0xA5D6 | SRAM/间接 | OCP_10GBT_STAT |  | G4 | 私有 | 多速率/10G BASE-T 状态寄存器。 |  |
| 0xA6D0 | SRAM/间接 | OCP_EEE_LPABLE2 |  | G8 | 私有 | 第二组链路伙伴 EEE 能力（高速率页）。 |  |
| 0xA6D4 | SRAM/间接 | OCP_EEE_ADV2 |  | G8 | 私有 | 第二组 EEE 通告（高速率页）。 |  |
| 0xA6EC | SRAM/间接 | OCP_EEE_ABLE2 |  | G8 | 私有 | 第二组本端 EEE 能力（高速率页）。 |  |
| 0xA708 | SRAM/间接 | OCP_PHY_STATE |  | G4 | 私有 | PHY 状态。TXDIS_STATE 发送禁止状态；ABD_STATE 模拟/偏置状态。 | TXDIS_STATE=0x01; ABD_STATE=0x02 |
| 0xB41E | USB | USB_USB2PHY |  | G9 | 私有 | USB2.0 PHY 控制。USB2PHY_SUSPEND 挂起 PHY；USB2PHY_L1 进入 L1 低功耗。 | USB2PHY_SUSPEND=0x0001; USB2PHY_L1=0x0002 |
| 0xB426 | USB | USB_SSPHYLINK1 |  | G9 | 私有 | SuperSpeed PHY 链路控制1。DELAY_PHY_PWR_CHG 延迟 PHY 电源切换以稳定。 | DELAY_PHY_PWR_CHG=BIT(1) |
| 0xB428 | USB | USB_SSPHYLINK2 | word | G9 | 私有 | SuperSpeed PHY 链路控制2。pwd_dn_scale_mask 设置掉电/下电比例参数。 | pwd_dn_scale_mask=0x3ffe |
| 0xB45E | USB | USB_L1_CTRL |  | G6 | 私有 | USB2.0 L1 链路电源管理控制。 |  |
| 0xB460 | USB | USB_U2P3_CTRL |  | G9 | 私有 | USB2-PHY3/U2P3 电源控制。U2P3_ENABLE 使能该电源域；RX_DETECT8 接收器检测。 | U2P3_ENABLE=0x0001; RX_DETECT8=BIT(3) |
| 0xB464 | USB | USB_CSR_DUMMY1 |  | G10 | 私有 | CSR 测试/功能寄存器1。DYNAMIC_BURST 使能动态突发传输以提升总线效率。 | DYNAMIC_BURST=0x0001 |
| 0xB466 | USB | USB_CSR_DUMMY2 |  | G10 | 私有 | CSR 测试/功能寄存器2。EP4_FULL_FC 使能端点满时流控。 | EP4_FULL_FC=0x0001 |
| 0xB800 | SRAM/间接 | OCP_PHY_PATCH_STAT |  | G4 | 私有 | PHY 补丁状态。PATCH_READY 表示 ramcode 补丁就绪。 | PATCH_READY=BIT(6) |
| 0xB808 | USB | USB_DEV_STAT |  | G9 | 公开 | USB 设备连接状态。STAT_SPEED_MASK 取当前 USB 速率：HIGH(高速)、FULL(全速)等。 | STAT_SPEED_MASK=0x0006; STAT_SPEED_HIGH=0x0000; STAT_SPEED_FULL=0x0002 |
| 0xB820 | SRAM/间接 | OCP_PHY_PATCH_CMD |  | G4 | 私有 | PHY 补丁命令。PATCH_REQUEST 请求加载/执行 ramcode。 | PATCH_REQUEST=BIT(4) |
| 0xB82E | SRAM/间接 | OCP_PHY_LOCK |  | G4 | 私有 | PHY 补丁锁。PATCH_LOCK 锁定补丁加载状态。 | PATCH_LOCK=BIT(0) |
| 0xB82E | SRAM/间接 | SRAM_PHY_LOCK |  | G16 | 常量 | 该宏在驱动中归并了 PHY 锁、收发描述符数量、缓冲尺寸、控制请求码、字节使能等一组常量，非单一寄存器。 | PHY_PATCH_LOCK=0x0001; RTL8152_MAX_TX=4; RTL8152_MAX_RX=10; INTBUFSIZE=2; RTL8152_RX_MAX_PENDING=4096; RTL8152_RXFG_HEADSZ=256; RTL8152_TXFG_HEADSZ=256; INTR_LINK=0x0004; RTL8152_REQT_READ=0xc0; RTL8152_REQT_WRITE=0x40; RTL8152_REQ_GET_REGS=0x05; RTL8152_REQ_SET_REGS=0x05; BYTE_EN_DWORD=0xff; BYTE_EN_WORD=0x33; BYTE_EN_BYTE=0x11; BYTE_EN_SIX_BYTES=0x3f; BYTE_EN_START_MASK=0x0f; BYTE_EN_END_MASK=0xf0; RTL8152_RMS=(VLAN_ETH_FRAME_LEN + ETH_FCS_LEN); RTL8153_RMS=RTL8153_MAX_PACKET; RTL8152_TX_TIMEOUT=(5 * HZ); RTL_MAX_SG_NUM=(MAX_SKB_FRAGS + 1) |
| 0xB87C | SRAM/间接 | OCP_SRAM2_ADDR |  | G4 | 私有 | 第二组 PHY SRAM 间接访问地址。 |  |
| 0xB87E | SRAM/间接 | OCP_SRAM2_DATA |  | G4 | 私有 | 第二组 PHY SRAM 间接访问数据。 |  |
| 0xBC06 | SRAM/间接 | OCP_ADC_CFG |  | G9 | 私有 | ADC 模拟前端配置。ADC_EN 使能模数转换；CKADSEL_L 时钟/ADC 选择；EN_EMI_L 降低 EMI。 | CKADSEL_L=0x0100; ADC_EN=0x0080; EN_EMI_L=0x0040 |
| 0xBCFC | SRAM/间接 | OCP_ADC_IOFFSET |  | G9 | 私有 | ADC 电流偏置偏移校准寄存器。 |  |
| 0xC000 | PLA(以太网) | PLA_IDR |  | G2 | 公开 | Individual/MAC 地址寄存器(6 字节)，当前生效的 MAC 地址，可读写。 |  |
| 0xC010 | PLA(以太网) | PLA_RCR | dword | G2 | 公开 | 接收配置寄存器。AAP 接收所有物理地址；APM 物理多播；AM 多播；AB 广播；SLOT_EN 使能时隙。 | RCR_AAP=0x00000001; RCR_APM=0x00000002; RCR_AM=0x00000004; RCR_AB=0x00000008; RCR_ACPT_ALL=(RCR_AAP \| RCR_APM \| RCR_AM \| RCR_AB); SLOT_EN=BIT(11) |
| 0xC012 | PLA(以太网) | PLA_RCR1 |  | G2 | 私有 | 接收配置扩展1。INNER_VLAN/OUTER_VLAN 控制内/外层 VLAN 过滤。 | OUTER_VLAN=BIT(7); INNER_VLAN=BIT(6) |
| 0xC016 | PLA(以太网) | PLA_RMS | word | G2 | 公开 | 接收最大帧长度(Rx Max Size)，限制单帧最大字节数。 |  |
| 0xC0A0 | PLA(以太网) | PLA_RXFIFO_CTRL0 | byte/dword | G3 | 私有 | 接收 FIFO 控制0，设置阈值1（NORMAL/OOB 两种阈值）。 | RXFIFO_THR1_NORMAL=0x00080002; RXFIFO_THR1_OOB=0x01800003 |
| 0xC0A2 | PLA(以太网) | PLA_RXFIFO_FULL | byte/word | G3 | 私有 | 接收 FIFO 满阈值，RXFIFO_FULL_MASK 设定满水位。 | RXFIFO_FULL_MASK=0xfff |
| 0xC0A4 | PLA(以太网) | PLA_RXFIFO_CTRL1 | dword/word | G3 | 私有 | 接收 FIFO 控制1，阈值2（FULL/HIGH/OOB/NORMAL）。 | RXFIFO_THR2_FULL=0x00000060; RXFIFO_THR2_HIGH=0x00000038; RXFIFO_THR2_OOB=0x0000004a; RXFIFO_THR2_NORMAL=0x00a0 |
| 0xC0A6 | PLA(以太网) | PLA_RX_FIFO_FULL | word | G3 | 私有 | 接收 FIFO 满状态/阈值寄存器。 |  |
| 0xC0A8 | PLA(以太网) | PLA_RXFIFO_CTRL2 | dword/word | G3 | 私有 | 接收 FIFO 控制2，阈值3（多档水位）。 | RXFIFO_THR3_FULL=0x00000078; RXFIFO_THR3_HIGH=0x00000048; RXFIFO_THR3_OOB=0x0000005a; RXFIFO_THR3_NORMAL=0x0110 |
| 0xC0AA | PLA(以太网) | PLA_RX_FIFO_EMPTY | word | G3 | 私有 | 接收 FIFO 空阈值/状态寄存器。 |  |
| 0xC0B0 | PLA(以太网) | PLA_DMY_REG0 |  | G2 | 私有 | 哑/功能寄存器0。ECM_ALDPS 控制 ECM 模式自动链路下降节能。 | ECM_ALDPS=0x0002 |
| 0xC0B4 | PLA(以太网) | PLA_FMC |  | G2 | 私有 | 多播过滤控制。FCR_MCU_EN 使能多播过滤/MCU 控制。 | FMC_FCR_MCU_EN=0x0001 |
| 0xC0B6 | PLA(以太网) | PLA_CFG_WOL | word | G7 | 公开 | WOL 配置。MAGIC_EN 使能 Magic Packet 唤醒。 | MAGIC_EN=0x0001 |
| 0xC0BC | PLA(以太网) | PLA_TEREDO_CFG | byte | G7 | 私有 | Teredo 隧道配置。TEREDO_SEL 选择；WAKE_MASK/RS_EVENT_MASK 唤醒与事件；OOB_TEREDO_EN 带外使能。 | TEREDO_SEL=0x8000; TEREDO_WAKE_MASK=0x7f00; TEREDO_RS_EVENT_MASK=0x00fe; OOB_TEREDO_EN=0x0001 |
| 0xC0C4 | PLA(以太网) | PLA_TEREDO_WAKE_BASE | word | G7 | 私有 | Teredo 唤醒基址寄存器。 |  |
| 0xC416 | SRAM/间接 | OCP_SYSCLK_CFG |  | G5 | 私有 | 系统时钟配置，控制系统时钟分频/门控。 |  |
| 0xCBF8 | USB | USB_CONNECT_TIMER | word | G10 | 私有 | 连接定时器。 |  |
| 0xCBFC | USB | USB_MSC_TIMER | word | G10 | 私有 | MSC(自动安装/大容量存储)定时器。 |  |
| 0xCD00 | PLA(以太网) | PLA_MAR |  | G2 | 公开 | 多播地址哈希表寄存器组，按 CRC 哈希过滤组播地址。 |  |
| 0xCD54 | USB | USB_OUTER_FW_VER |  | G11 | 私有 | 外部(outer)固件版本号。 |  |
| 0xCFC0 | USB | USB_BURST_SIZE | word | G10 | 私有 | 突发传输尺寸配置。 |  |
| 0xCFCA | USB | USB_FW_FIX_EN0 |  | G11 | 私有 | 固件修复使能0。FW_FIX_SUSPEND 挂起相关修复。 | FW_FIX_SUSPEND=BIT(14) |
| 0xCFCC | USB | USB_FW_FIX_EN1 |  | G11 | 私有 | 固件修复使能1。FW_IP_RESET_EN IP 复位修复。 | FW_IP_RESET_EN=BIT(9) |
| 0xCFD6 | USB | USB_FW_PLA_VER | byte/word | G11 | 私有 | PLA 域固件版本。 |  |
| 0xCFD7 | USB | USB_FW_USB_VER | byte | G11 | 私有 | USB 域固件版本。 |  |
| 0xCFD8 | USB | USB_LPM_CONFIG |  | G6 | 私有 | USB 链路电源配置。LPM_U1U2_EN 使能 U1/U2 低功耗。 | LPM_U1U2_EN=BIT(0) |
| 0xCFDB | USB | USB_EFUSE | byte | G12 | 私有 | USB 侧 eFuse 控制。PASS_THRU_MASK 直通掩码。 | PASS_THRU_MASK=BIT(0) |
| 0xCFEE | USB | USB_ECM_OPTION |  | G10 | 私有 | ECM 选项。BYPASS_MAC_RESET 旁路 MAC 复位。 | BYPASS_MAC_RESET=BIT(5) |
| 0xCFEF | USB | USB_CSTMR | byte | G10 | 私有 | 客户/定时器寄存器。FORCE_SUPER 强制 SuperSpeed。 | FORCE_SUPER=BIT(0) |
| 0xCFFF | USB | USB_MISC_2 |  | G6 | 私有 | 杂项2。UPS_NO_UPS 禁用 UPS；UPS_FORCE_PWR_DOWN 强制掉电。 | UPS_NO_UPS=BIT(7); UPS_FORCE_PWR_DOWN=BIT(0) |
| 0xD000 | PLA(以太网) | PLA_BACKUP |  | G2 | 公开 | 出厂默认 MAC 备份寄存器，保存 OTP/EEPROM 自动加载的硬件默认地址；IDR 丢失时可从此恢复。 |  |
| 0xD1A0 | PLA(以太网) | PLA_BDC_CR |  | G10 | 私有 | BDC/批量控制。ALDPS_PROXY_MODE 节能代理模式。 | ALDPS_PROXY_MODE=0x0001 |
| 0xD26B | USB | USB_ECM_OP |  | G10 | 私有 | ECM 操作。EN_ALL_SPEED 使能所有速率。 | EN_ALL_SPEED=BIT(0) |
| 0xD284 | USB | USB_GPHY_CTRL | word | G4 | 私有 | GPHY 控制。GPHY_PATCH_DONE 补丁完成；BYPASS_FLASH 旁路 Flash；BACKUP_RESTRORE 备份恢复。 | GPHY_PATCH_DONE=BIT(2); BYPASS_FLASH=BIT(5); BACKUP_RESTRORE=BIT(6) |
| 0xD2CC | PLA(以太网) | PLA_TEREDO_TIMER | dword | G7 | 私有 | Teredo 定时器。 |  |
| 0xD2E8 | PLA(以太网) | PLA_REALWOW_TIMER | word | G7 | 私有 | RealWoW 远程唤醒定时器（NAT 穿透保活/唤醒）。 |  |
| 0xD32A | USB | USB_SPEED_OPTION | word | G6 | 私有 | 速度/掉电选项。RG_PWRDN_EN 使能掉电；ALL_SPEED_OFF 关闭所有速率。 | RG_PWRDN_EN=BIT(8); ALL_SPEED_OFF=BIT(9) |
| 0xD334 | USB | USB_FW_CTRL |  | G11 | 私有 | 固件控制。AUTO_SPEEDUP 自动加速；FLOW_CTRL_PATCH_OPT/2 流控补丁选项。 | FLOW_CTRL_PATCH_OPT=BIT(1); AUTO_SPEEDUP=BIT(3); FLOW_CTRL_PATCH_2=BIT(8) |
| 0xD340 | USB | USB_FC_TIMER | word | G10 | 私有 | 流控(Flow Control)定时器。CTRL_TIMER_EN 使能定时，用于 pause/流控帧计时。 | CTRL_TIMER_EN=BIT(15) |
| 0xD388 | PLA(以太网) | PLA_UPHY_TIMER | word | G9 | 私有 | USB PHY 定时器。 |  |
| 0xD38A | PLA(以太网) | PLA_SUSPEND_FLAG |  | G1 | 私有 | 挂起标志。LINK_CHG_EVENT 链路变化事件。 | LINK_CHG_EVENT=BIT(0) |
| 0xD38C | PLA(以太网) | PLA_INDICATE_FALG |  | G1 | 私有 | 状态指示标志。UPCOMING_RUNTIME_D3 即将进入 D3；PREBOOT_OPTION 预启动选项。 | UPCOMING_RUNTIME_D3=BIT(0); PREBOOT_OPTION=BIT(1) |
| 0xD38C | PLA(以太网) | PLA_MACDBG_PRE | word | G14 | 隐藏 | MAC 调试(前置)。DEBUG_OE 调试输出使能；DEBUG_LTSSM 选择 LTSSM 调试信号。 | DEBUG_OE=BIT(0); DEBUG_LTSSM=0x0082 |
| 0xD38E | PLA(以太网) | PLA_MACDBG_POST | word | G14 | 隐藏 | MAC 调试(后置)，同上，用于内部状态机 LTSSM 观测。 | DEBUG_OE=BIT(0); DEBUG_LTSSM=0x0082 |
| 0xD398 | PLA(以太网) | PLA_EXTRA_STATUS | word | G4 | 私有 | 额外状态。CUR_LINK_OK 链路正常；LINK_CHANGE_FLAG 链路变化；U3P3_CHECK_EN；POLL_LINK_CHG。 | CUR_LINK_OK=BIT(15); U3P3_CHECK_EN=BIT(7); LINK_CHANGE_FLAG=BIT(8); POLL_LINK_CHG=BIT(0) |
| 0xD3AE | PLA(以太网) | PLA_GPHY_CTRL | word | G4 | 私有 | GPHY 控制。GPHY_FLASH 指示外部 SPI Flash 存在。 | GPHY_FLASH=BIT(1) |
| 0xD3CC | USB | USB_OUTSIDE_FW_VER |  | G11 | 私有 | 外部/外部加载固件版本。 |  |
| 0xD406 | USB | USB_USB_CTRL |  | G9 | 私有 | USB 控制。CDC_ECM_EN 使能 ECM；RX_AGG_DISABLE 禁聚合；RX_ZERO_EN；RX_HDR32_EN 32 位头；RX_END_TRANSFER_EN 结束传输。 | CDC_ECM_EN=BIT(3); RX_AGG_DISABLE=0x0010; RX_ZERO_EN=0x0080; RX_HDR32_EN=BIT(10); RX_END_TRANSFER_EN=BIT(11) |
| 0xD408 | USB | USB_PHY_CTRL |  | G9 | 私有 | USB PHY 控制寄存器。 |  |
| 0xD40A | USB | USB_TX_AGG | byte | G10 | 私有 | 发送聚合控制。TX_AGG_MAX_THRESHOLD 聚合最大阈值。 | TX_AGG_MAX_THRESHOLD=0x03 |
| 0xD40C | USB | USB_RX_BUF_TH | dword | G10 | 私有 | 接收缓冲阈值，按 USB 速率(SS/HS/慢)设置阈值与 B 参数。 | RX_THR_SUPPER=0x0c350180; RX_THR_HIGH=0x7a120180; RX_THR_SLOW=0xffff0180; RX_THR_B=0x00010001 |
| 0xD41A | USB | USB_LPM_CTRL | byte | G6 | 私有 | USB LPM 控制。LPM_TIMER 选择 500us/1ms/500ms 定时；FIFO_EMPTY_1FB；ROK_EXIT_LPM 接收就绪即退出。 | FIFO_EMPTY_1FB=0x30; LPM_TIMER_MASK=0x0c; LPM_TIMER_500MS=0x04; LPM_TIMER_1MS=0x08; LPM_TIMER_500US=0x0c; ROK_EXIT_LPM=0x02 |
| 0xD428 | USB | USB_USB_TIMER |  | G10 | 私有 | USB 定时器。 |  |
| 0xD42C | USB | USB_RX_EARLY_TIMEOUT | word | G10 | 私有 | 接收提前超时/合并(coalesce)定时，按速率设置等待时间。 | COALESCE_SUPER=85000U; COALESCE_HIGH=250000U; COALESCE_SLOW=524280U |
| 0xD42E | USB | USB_RX_EARLY_SIZE | word | G10 | 私有 | 接收提前尺寸阈值。 |  |
| 0xD432 | USB | USB_PM_CTRL_STATUS |  | G6 | 私有 | 电源管理控制/状态。RESUME_INDICATE 恢复指示。 | RESUME_INDICATE=0x0001 |
| 0xD432 | USB | USB_RX_EXTRA_AGGR_TMR | word | G10 | 私有 | 额外接收聚合定时器。 |  |
| 0xD434 | USB | USB_TX_DMA | dword | G10 | 私有 | 发送 DMA 控制。TEST_MODE_DISABLE 退出测试模式；TX_SIZE_ADJUST1 发送尺寸调整。 | TEST_MODE_DISABLE=0x00000001; TX_SIZE_ADJUST1=0x00000100 |
| 0xD437 | USB | USB_UPT_RXDMA_OWN | byte | G10 | 私有 | USB 接收 DMA 归属。OWN_UPDATE/OWN_CLEAR 更新/清除归属位。 | OWN_UPDATE=BIT(0); OWN_CLEAR=BIT(1) |
| 0xD480 | USB | USB_UPHY3_MDCMDIO | dword | G9 | 私有 | USB PHY3 MDCMDIO 接口控制。 |  |
| 0xD490 | USB | USB_TOLERANCE |  | G9 | 私有 | 电气容差/信号补偿配置。 |  |
| 0xD4B0 | USB | USB_BMU_RESET |  | G10 | 私有 | 缓冲管理单元复位。BMU_RESET_EP_IN/OUT 复位输入/输出端点。 | BMU_RESET_EP_IN=0x01; BMU_RESET_EP_OUT=0x02 |
| 0xD4B4 | USB | USB_BMU_CONFIG |  | G10 | 私有 | BMU 配置。ACT_ODMA 激活输出 DMA。 | ACT_ODMA=BIT(1) |
| 0xD4DA | USB | USB_U1U2_TIMER | word | G6 | 私有 | U1/U2 低功耗定时器。 |  |
| 0xD4E8 | USB | USB_FW_TASK |  | G11 | 私有 | 固件任务控制。FC_PATCH_TASK 流控补丁任务。 | FC_PATCH_TASK=BIT(1) |
| 0xD4EE | USB | USB_RX_AGGR_NUM |  | G10 | 私有 | 接收聚合数量。RX_AGGR_NUM_MASK 最大聚合帧数。 | RX_AGGR_NUM_MASK=0x1ff |
| 0xD5D6 | USB | USB_ADV_ADDR | word | G10 | 私有 | 高级命令地址寄存器。 |  |
| 0xD5D8 | USB | USB_ADV_DATA | dword | G10 | 私有 | 高级命令数据寄存器。 |  |
| 0xD5DC | USB | USB_ADV_CMD | word | G10 | 私有 | 高级命令。ADV_CMD_BUSY/WR 忙与写；ADV_CMD_BMU/IP 选择 BMU/IP 目标。 | ADV_CMD_BUSY=BIT(0); ADV_CMD_WR=BIT(1); ADV_CMD_BMU=0; ADV_CMD_IP=BIT(2) |
| 0xD630 | USB | USB_TGPHY_ADDR | word | G4 | 私有 | 2.5G/高速 PHY(tgphy)间接访问地址。 |  |
| 0xD632 | USB | USB_TGPHY_DATA | word | G4 | 私有 | tgphy 间接访问数据。 |  |
| 0xD634 | USB | USB_TGPHY_CMD | word | G4 | 私有 | tgphy 访问命令。TGPHY_CMD_BUSY/WR 忙与写控制。 | TGPHY_CMD_BUSY=BIT(0); TGPHY_CMD_WR=BIT(1) |
| 0xD800 | USB | USB_UPS_CTRL |  | G5 | 私有 | USB 节能(UPS)控制。POWER_CUT 使能电源切断。 | POWER_CUT=0x0100 |
| 0xD80A | USB | USB_POWER_CUT |  | G5 | 私有 | 电源切断控制。PWR_EN 电源使能；PHASE2_EN 第二阶段；UPS_EN/USP_PREWAKE 节能与预唤醒。 | PWR_EN=0x0001; PHASE2_EN=0x0008; UPS_EN=BIT(4); USP_PREWAKE=BIT(5) |
| 0xD81A | USB | USB_MISC_0 | word | G5 | 私有 | 杂项0。PCUT_STATUS 电源切断状态；AD_MASK 模拟/掉电掩码。 | PCUT_STATUS=0x0001; AD_MASK=0xfee0 |
| 0xD81F | USB | USB_MISC_1 | byte | G5 | 私有 | 杂项1。BD_MASK/BND_MASK/BL_MASK 各类掉电/绑定/空白掩码。 | BD_MASK=BIT(0); BND_MASK=BIT(2); BL_MASK=BIT(3) |
| 0xD824 | USB | USB_AFE_CTRL2 |  | G9 | 私有 | 模拟前端控制2。SEN_VAL_MASK 检测值；SEN_VAL_NORMAL 正常检测；SEL_RXIDLE 选择接收空闲。 | SEN_VAL_MASK=0xf800; SEN_VAL_NORMAL=0xa000; SEL_RXIDLE=0x0100 |
| 0xD826 | USB | USB_UPHY_XTAL |  | G9 | 私有 | USB PHY/晶振控制。OOBS_POLLING 带外轮询。 | OOBS_POLLING=BIT(8) |
| 0xD842 | USB | USB_UPS_CFG | word | G5 | 私有 | UPS 配置。SAW_CNT_1MS_MASK 1ms 计数；MID_REVERSE MDI 反转控制。 | SAW_CNT_1MS_MASK=0x0fff; MID_REVERSE=BIT(5) |
| 0xD848 | USB | USB_UPS_FLAGS | dword | G5 | 私有 | UPS 标志集，集中使能：调谐、时钟分频、ALDPS、各速率 EEE、Green、流控等（19 个标志位）。 | UPS_FLAGS_R_TUNE=BIT(0); UPS_FLAGS_EN_10M_CKDIV=BIT(1); UPS_FLAGS_250M_CKDIV=BIT(2); UPS_FLAGS_EN_ALDPS=BIT(3); UPS_FLAGS_CTAP_SHORT_DIS=BIT(4); UPS_FLAGS_EN_100M_EEE=BIT(9); UPS_FLAGS_EN_1000M_EEE=BIT(10); UPS_FLAGS_EN_2500M_EEE=BIT(11); UPS_FLAGS_EN_5000M_EEE=BIT(12); UPS_FLAGS_EN_10G_EEE=BIT(13); UPS_FLAGS_SPEED_MASK=(0xf << 16); UPS_FLAGS_EN_EEE=BIT(20); UPS_FLAGS_EN_500M_EEE=BIT(21); UPS_FLAGS_EN_EEE_CKDIV=BIT(22); UPS_FLAGS_EEE_PLLOFF_100=BIT(23); UPS_FLAGS_EEE_PLLOFF_GIGA=BIT(24); UPS_FLAGS_EEE_CMOD_LV_EN=BIT(25); UPS_FLAGS_EN_GREEN=BIT(26); UPS_FLAGS_EN_FLOW_CTR=BIT(27) |
| 0xDC48 | PLA(以太网) | PLA_PKG_DET |  | G4 | 私有 | 封装检测。PKG_MASK 取封装标识（如区分 QFN68/QFN100）。 | PKG_MASK=0x1e |
| 0xDC6A | PLA(以太网) | PLA_POL_GPIO_CTRL | word | G4 | 私有 | GPIO/PHY 补丁控制。POL_GPHY_PATCH 触发 PHY 补丁；DACK_DET_EN 应答检测。 | DACK_DET_EN=BIT(15); POL_GPHY_PATCH=BIT(4) |
| 0xDD00 | PLA(以太网) | PLA_EFUSE_DATA | word | G12 | 私有 | eFuse 数据寄存器。 |  |
| 0xDD02 | PLA(以太网) | PLA_EFUSE_CMD | word | G12 | 私有 | eFuse 命令。EFUSE_READ_CMD 读命令；EFUSE_DATA_BIT16 第16位。 | EFUSE_READ_CMD=BIT(15); EFUSE_DATA_BIT16=BIT(7) |
| 0xDD90 | PLA(以太网) | PLA_LEDSEL |  | G13 | 公开 | LED 选择寄存器(0xDD90)，配置各 LED 引脚的链路/活动/速率动作。 |  |
| 0xDD92 | PLA(以太网) | PLA_LED_FEATURE |  | G13 | 私有 | LED 功能/模式控制，LED_MODE_MASK 选择 LED 模式。 | LED_MODE_MASK=0x0700 |
| 0xDE00 | PLA(以太网) | PLA_PHYAR |  | G4 | 公开 | PHY 访问寄存器(MDIO)，写 PHYAR_FLAG 触发，对内部 PHY 执行 Clause22 寄存器读写。 | PHYAR_FLAG=0x80000000 |
| 0xE004 | PLA(以太网) | PLA_BOOT_CTRL | word | G1 | 公开 | 启动控制。AUTOLOAD_DONE 指示片内固件/配置自动加载完成。 | AUTOLOAD_DONE=0x0002 |
| 0xE007 | PLA(以太网) | PLA_LWAKE_CTRL_REG |  | G7 | 私有 | LAN 唤醒引脚控制。LANWAKE_PIN 配置 LANWAKEB 输出。 | LANWAKE_PIN=BIT(7) |
| 0xE022 | PLA(以太网) | PLA_GPHY_INTR_IMR | word | G4 | 私有 | GPHY 中断屏蔽。GPHY_STS_MSK 状态屏蔽；SPEED_DOWN_MSK 降速；SPDWN_RXDV_MSK/SPDWN_LINKCHG_MSK 接收就绪与链路变化屏蔽。 | GPHY_STS_MSK=0x0001; SPEED_DOWN_MSK=0x0002; SPDWN_RXDV_MSK=0x0004; SPDWN_LINKCHG_MSK=0x0008 |
| 0xE040 | PLA(以太网) | PLA_EEE_CR |  | G8 | 公开 | EEE 控制。EEE_RX_EN/EEE_TX_EN 使能接收/发送节能。 | EEE_RX_EN=0x0001; EEE_TX_EN=0x0002 |
| 0xE04C | PLA(以太网) | PLA_EEE_TXTWSYS | word | G8 | 私有 | EEE TWSI/系统发送定时器。 |  |
| 0xE058 | PLA(以太网) | PLA_EEE_TXTWSYS_2P5G | word | G8 | 私有 | 2.5G 速率 EEE 发送定时器。 |  |
| 0xE080 | PLA(以太网) | PLA_EEEP_CR |  | G7 | 私有 | EEPROM/唤醒控制。EEEP_CR_EEEP_TX 发送相关 EEPROM 控制。 | EEEP_CR_EEEP_TX=0x0002 |
| 0xE0C0 | PLA(以太网) | PLA_MAC_PWR_CTRL | word | G5 | 私有 | MAC 电源控制1。D3_CLK_GATED_EN D3 时钟门控；MCU_CLK_RATIO 设定 MCU 时钟比例；ALDPS_SPDWN_RATIO 节能降速比例。 | D3_CLK_GATED_EN=0x00004000; MCU_CLK_RATIO=0x07010f07; MCU_CLK_RATIO_MASK=0x0f0f0f0f; ALDPS_SPDWN_RATIO=0x0f87 |
| 0xE0CA | PLA(以太网) | PLA_MAC_PWR_CTRL2 |  | G5 | 私有 | MAC 电源控制2。MAC_CLK_SPDWN_EN MAC 时钟降速；EEE_SPDWN_RATIO EEE 降速比例。 | EEE_SPDWN_RATIO=0x8007; MAC_CLK_SPDWN_EN=BIT(15); EEE_SPDWN_RATIO_MASK=0xff |
| 0xE0CC | PLA(以太网) | PLA_MAC_PWR_CTRL3 |  | G5 | 私有 | MAC 电源控制3。各事件时钟降速使能：L1/U1U2/SUSPEND/PKT_AVAIL/MCU。 | PLA_MCU_SPDWN_EN=BIT(14); PKT_AVAIL_SPDWN_EN=0x0100; SUSPEND_SPDWN_EN=0x0004; U1U2_SPDWN_EN=0x0002; L1_SPDWN_EN=0x0001 |
| 0xE0CE | PLA(以太网) | PLA_MAC_PWR_CTRL4 |  | G5 | 私有 | MAC 电源控制4。多档时钟/电源降速：EEE、TP1000/500/100、IDLE、RXDV、PWRSAVE、TX10M 空闲。 | PWRSAVE_SPDWN_EN=0x1000; RXDV_SPDWN_EN=0x0800; TX10MIDLE_EN=0x0100; IDLE_SPDWN_EN=BIT(6); TP100_SPDWN_EN=0x0020; TP500_SPDWN_EN=0x0010; TP1000_SPDWN_EN=0x0008; EEE_SPDWN_EN=0x0001 |
| 0xE404 | USB | USB_WDT1_CTRL | byte | G6 | 私有 | 看门狗定时器1 控制。WTD1_EN 使能，用于链路/挂起超时监控。 | WTD1_EN=BIT(0) |
| 0xE428 | PLA(以太网) | PLA_WDT6_CTRL | word | G6 | 私有 | 看门狗定时器6 控制。WDT6_SET_MODE 设置工作模式。 | WDT6_SET_MODE=0x0010 |
| 0xE43C | USB | USB_WDT11_CTRL |  | G6 | 私有 | 看门狗定时器11 控制。TIMER11_EN 使能。 | TIMER11_EN=0x0001 |
| 0xE610 | PLA(以太网) | PLA_TCR0 | word | G3 | 公开 | 发送配置寄存器0。TCR0_TX_EMPTY 发送空；TCR0_AUTO_FIFO 自动 FIFO 管理。 | TCR0_TX_EMPTY=0x0800; TCR0_AUTO_FIFO=0x0080 |
| 0xE612 | PLA(以太网) | PLA_TCR1 |  | G3 | 私有 | 发送配置寄存器1。VERSION_MASK 取版本；IFG_MASK 设定帧间间隔(96/144ns)。 | VERSION_MASK=0x7cf0; IFG_MASK=(BIT(3) \| BIT(9) \| BIT(8)); IFG_144NS=BIT(9); IFG_96NS=(BIT(9) \| BIT(8)) |
| 0xE615 | PLA(以太网) | PLA_MTPS | byte | G3 | 私有 | 发送多包/介质选择。MTPS_JUMBO/DEFAULT 设定 jumbo 与默认的 FIFO 包阈值。 | MTPS_JUMBO=(12 * 1024 / 64); MTPS_DEFAULT=(6 * 1024 / 64) |
| 0xE618 | PLA(以太网) | PLA_TXFIFO_CTRL | dword/word | G3 | 私有 | 发送 FIFO 控制，设置发送阈值（NORMAL/NORMAL2）。 | TXFIFO_THR_NORMAL=0x00400008; TXFIFO_THR_NORMAL2=0x01000008 |
| 0xE61A | PLA(以太网) | PLA_TXFIFO_FULL | word | G3 | 私有 | 发送 FIFO 满阈值/状态寄存器。 |  |
| 0xE800 | PLA(以太网) | PLA_RSTTALLY |  | G2 | 私有 | 统计计数器复位。TALLY_RESET 清零 tally。 | TALLY_RESET=0x0001 |
| 0xE813 | PLA(以太网) | PLA_CR | byte | G2 | 公开 | 命令寄存器。CR_RST 复位；CR_RE 接收使能；CR_TE 发送使能。 | CR_RST=0x10; CR_RE=0x08; CR_TE=0x04 |
| 0xE81C | PLA(以太网) | PLA_CRWECR | byte | G2 | 私有 | 配置写使能/CR 写控制。CRWECR_CONFIG 允许配置；CRWECR_NORAML 普通模式。 | CRWECR_NORAML=0x00; CRWECR_CONFIG=0xc0 |
| 0xE81E | PLA(以太网) | PLA_CONFIG12 |  | G2 | 私有 | MAC 配置寄存器1/2（速度、双工、链路等基础配置）。 |  |
| 0xE820 | PLA(以太网) | PLA_CONFIG34 | word | G2 | 私有 | MAC 配置寄存器3/4。LINK_ON_WAKE_EN/LINK_OFF_WAKE_EN 链路上下唤醒使能。 | LINK_ON_WAKE_EN=0x0010; LINK_OFF_WAKE_EN=0x0008 |
| 0xE822 | PLA(以太网) | PLA_CONFIG5 | word | G2 | 私有 | MAC 配置寄存器5。BWF/MWF/UWF_EN 广播/多播/单播唤醒帧；SPI_EN 使能 SPI；LAN_WAKE_EN 局域网唤醒。 | BWF_EN=0x0040; MWF_EN=0x0020; UWF_EN=0x0010; SPI_EN=BIT(3); LAN_WAKE_EN=0x0002 |
| 0xE84C | PLA(以太网) | PLA_PHY_PWR |  | G5 | 私有 | PHY 电源控制。TX_10M_IDLE_EN 10M 空闲节能；PFM_PWM_SWITCH 电源模式切换；TEST_IO_OFF 测试关断。 | TX_10M_IDLE_EN=0x0080; PFM_PWM_SWITCH=0x0040; TEST_IO_OFF=BIT(4) |
| 0xE84F | PLA(以太网) | PLA_OOB_CTRL | byte | G1 | 私有 | 带外(Out-Of-Band)控制。NOW_IS_OOB 当前带外；LINK_LIST_READY 链表就绪；DIS_MCU_CLROOB；TX/RXFIFO_EMPTY 空标志。 | NOW_IS_OOB=0x80; TXFIFO_EMPTY=0x20; RXFIFO_EMPTY=0x10; LINK_LIST_READY=0x02; DIS_MCU_CLROOB=0x01; FIFO_EMPTY=(TXFIFO_EMPTY \| RXFIFO_EMPTY) |
| 0xE854 | PLA(以太网) | PLA_CPCR |  | G2 | 私有 | C+ 命令寄存器。FLOW_CTRL_EN 使能流控；CPCR_RX_VLAN 接收 VLAN 处理。 | FLOW_CTRL_EN=BIT(0); CPCR_RX_VLAN=0x0040 |
| 0xE858 | PLA(以太网) | PLA_MISC_0 |  | G2 | 私有 | MAC 杂项控制0。 |  |
| 0xE85A | PLA(以太网) | PLA_MISC_1 |  | G2 | 私有 | MAC 杂项控制1。RXDY_GATED_EN 使能接收就绪时钟门控。 | RXDY_GATED_EN=0x0008 |
| 0xE86C | PLA(以太网) | PLA_OCP_GPHY_BASE | word | G4 | 私有 | GPHY 私有寄存器间接访问的页基址选择，配合 0xB000 窗口访问厂商 PHY 扩展寄存器。 |  |
| 0xE890 | PLA(以太网) | PLA_TALLYCNT |  | G2 | 私有 | 网络统计计数器组（收发 OK/错误/广播/多播等）。 |  |
| 0xE8DE | PLA(以太网) | PLA_SFF_STS_7 |  | G4 | 私有 | 特殊功能状态。RE_INIT_LL 重新初始化链路；MCU_BORW_EN MCU 缓冲/读写使能。 | RE_INIT_LL=0x8000; MCU_BORW_EN=0x4000 |
| 0xE908 | PLA(以太网) | PLA_PHYSTATUS | word | G4 | 公开 | PHY 状态寄存器，反映链路、速度、双工、收发状态等。 |  |
| 0xE90A | PLA(以太网) | PLA_CONFIG6 |  | G2 | 私有 | MAC 配置寄存器6。LANWAKE_CLR_EN 控制唤醒清除。 | LANWAKE_CLR_EN=BIT(0) |
| 0xE952 | PLA(以太网) | PLA_USB_CFG |  | G2 | 私有 | MAC/USB 配置。EN_G_LIP/EN_XG_LIP 使能 5G/10G 低功耗空闲(LIP)。 | EN_XG_LIP=BIT(1); EN_G_LIP=BIT(2) |
| 0xFC26 | PLA(以太网) | PLA_BP_BA | word | G14 | 隐藏 | 8051 断点基址(Break Point Base)，配合 BP0~15 设置断点地址。 |  |
| 0xFC28 | PLA(以太网) | PLA_BP_0 | word | G14 | 隐藏 | 断点0 地址寄存器。 |  |
| 0xFC2A | PLA(以太网) | PLA_BP_1 | word | G14 | 隐藏 | 断点1 地址寄存器。 |  |
| 0xFC2C | PLA(以太网) | PLA_BP_2 | word | G14 | 隐藏 | 断点2 地址寄存器。 |  |
| 0xFC2E | PLA(以太网) | PLA_BP_3 | word | G14 | 隐藏 | 断点3 地址寄存器。 |  |
| 0xFC30 | PLA(以太网) | PLA_BP_4 | word | G14 | 隐藏 | 断点4 地址寄存器。 |  |
| 0xFC32 | PLA(以太网) | PLA_BP_5 | word | G14 | 隐藏 | 断点5 地址寄存器。 |  |
| 0xFC34 | PLA(以太网) | PLA_BP_6 | word | G14 | 隐藏 | 断点6 地址寄存器。 |  |
| 0xFC36 | PLA(以太网) | PLA_BP_7 | word | G14 | 隐藏 | 断点7 地址寄存器。 |  |
| 0xFC38 | PLA(以太网) | PLA_BP_EN | byte/word | G14 | 隐藏 | 断点使能寄存器，开启断点匹配。 |  |
| 0xFC38 | PLA(以太网) | PLA_BP_8 | word | G14 | 隐藏 | 断点8 地址寄存器。 |  |
| 0xFC38 | USB | USB_BP_8 | word | G14 | 隐藏 | USB 域断点8。 |  |
| 0xFC3A | PLA(以太网) | PLA_BP_9 | word | G14 | 隐藏 | 断点9 地址寄存器。 |  |
| 0xFC3A | USB | USB_BP_9 | word | G14 | 隐藏 | USB 域断点9。 |  |
| 0xFC3C | PLA(以太网) | PLA_BP_10 | word | G14 | 隐藏 | 断点10 地址寄存器。 |  |
| 0xFC3C | USB | USB_BP_10 | word | G14 | 隐藏 | USB 域断点10。 |  |
| 0xFC3E | PLA(以太网) | PLA_BP_11 | word | G14 | 隐藏 | 断点11 地址寄存器。 |  |
| 0xFC3E | USB | USB_BP_11 | word | G14 | 隐藏 | USB 域断点11。 |  |
| 0xFC40 | PLA(以太网) | PLA_BP_12 | word | G14 | 隐藏 | 断点12 地址寄存器。 |  |
| 0xFC40 | USB | USB_BP_12 | word | G14 | 隐藏 | USB 域断点12。 |  |
| 0xFC42 | PLA(以太网) | PLA_BP_13 | word | G14 | 隐藏 | 断点13 地址寄存器。 |  |
| 0xFC42 | USB | USB_BP_13 | word | G14 | 隐藏 | USB 域断点13。 |  |
| 0xFC44 | PLA(以太网) | PLA_BP_14 | word | G14 | 隐藏 | 断点14 地址寄存器。 |  |
| 0xFC44 | USB | USB_BP_14 | word | G14 | 隐藏 | USB 域断点14。 |  |
| 0xFC46 | PLA(以太网) | PLA_BP_15 | word | G14 | 隐藏 | 断点15 地址寄存器。 |  |
| 0xFC46 | USB | USB_BP_15 | word | G14 | 隐藏 | USB 域断点15。 |  |
| 0xFC48 | PLA(以太网) | PLA_BP2_EN | word | G14 | 隐藏 | 第二组断点使能。 |  |
| 0xFC48 | USB | USB_BP2_EN | word | G14 | 隐藏 | USB 域第二组断点使能。 |  |
| 0xFFFE0000 | 其他 | RX_LEN_MASK_2 |  | G16 | 常量 | 接收长度掩码常量(32 位)，用于解析接收描述符中的帧长度字段，非 OCP 寄存器。 |  |
