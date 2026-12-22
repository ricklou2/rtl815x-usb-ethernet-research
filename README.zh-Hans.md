# RTL PHY · 交换机 · USB 以太网 · PCIe 以太网 研究

## RTL815x —— USB 2.0 / USB 3.x 以太网控制器系列

[![Type: research notes](https://img.shields.io/badge/Type-研究笔记-2d7dd2.svg)]()
[![Bus: USB](https://img.shields.io/badge/Bus-USB%202.0%20%2F%203.x-8e6fbf.svg)]()
[![Language: 简体中文](https://img.shields.io/badge/简体中文-current-success.svg)](#)
[![Language: 繁體中文](https://img.shields.io/badge/繁體中文-translation-inactive.svg)](README.zh-Hant.md)
[![Language: English](https://img.shields.io/badge/English-translation-inactive.svg)](README.md)

> **其他语言：**
> [English](README.md) · [简体中文](README.zh-Hans.md) · [繁體中文](README.zh-Hant.md)

一份 6808 行的技术总手册（提供简体、英文、繁体三语版本，顶部可互跳），覆盖 Realtek RTL815x USB 以太网全系列 —— 从 USB 2.0 百兆
一直到 USB 3.x 的 2.5G RTL8156 —— 外加它依据的 datasheet、Layout 指南、固件工具和
厂商 `r8152` 驱动。

RTL815x 几乎是所有 USB 网卡和所有 USB-C 扩展坞网口的底层芯片，也是这套研究材料里
被触摸次数最多的以太网控制器。所以手册把大部分篇幅放在现场真正会出问题的部分：描述
符格式、聚合、校验和卸载、「免驱」CDC-NCM 路径与厂商路径的区别，以及 RTCT／微码层。

## 目录内容

全系列总手册共 6808 行、五篇，提供三种语言版本，点击对应语言即可打开：

| 手册（行数） | 简体中文 | English | 繁體中文 |
|---|---|---|---|
| RTL815x 技术手册 —— 全系列、共五篇（6808） | [简体中文](rtl815x-technical-manual.md) | [English](rtl815x-technical-manual.en.md) | [繁體中文](rtl815x-technical-manual.zh-Hant.md) |

不带后缀的 `.md` 为简体中文、`.en.md` 为英文、`.zh-Hant.md` 为繁体中文，每篇文件顶部均有语言互跳链接。

`references/` 包含 17 个文件：datasheet、Layout 指南、原理图、`r8152` 驱动、USB LAN 工具、固件升级包、UEFI UNDI。

## 手册的五篇

1. **系列对比与内部原理分析** —— 家族横向铺开：RTL8152B(N)、RTL8153、RTL8153B、
   RTL8156B(S)，各自集成了什么、USB 代数、PHY、封装与功耗差异，以及内部各模块如何
   互相通信。
2. **工作原理与传输协议深度解析** —— USB bulk 传输模型、TX/RX 描述符环、包聚合
   （USB 2.0 上最大的吞吐杠杆）、校验和与分段卸载、中断与定时器合并。
3. **免驱模型与厂商驱动对比** —— 免驱路径（CDC-ECM / CDC-NCM，以及微软 "USB NCM"
   与苹果的行为）对比厂商驱动：固件与 OTP/EFUSE 设置改变了什么，两条路的初始化序列
   差在哪。
4. **寄存器 / 控制接口详细参考（速查）** —— 实用速查表：寄存器偏移、每个寄存器控制
   什么、能工作的驱动会写什么值。
5. **深度技术手册（寄存器 / 控制接口 / RTCT / 微码）** —— 寄存器映射之下的那一层：
   RTCT（Realtek 配置表）、patch／微码如何上传、版本校验，以及固件与硅片版本不匹配时
   具体会怎么坏。

## 参考资料层

`references/` 原样保留厂商材料：

- **Datasheet**：RTL8152B-VB-CG、RTL8152B(N)-VB-CG、RTL8153-VB-CG、
  RTL8153B-VB-CG、RTL8156B(S)-CG（rev 1.2）
- **Layout / 原理图**：RTL8153 Layout、RTL8153 Series Layout Guide、RTL8152B(N)
  Layout（两个版本）、RTL8152/8153 原理图
- **驱动与工具**：`r8152-v2.22.1`（厂商 Linux 驱动）、`V201420.zip`、
  `8153fw-update.zip`（固件升级包）、`EF8156BG.CFG`（EFUSE 配置样板）、
  `realtek_usb_lan_tool`（2018 版厂商诊断/烧写工具）、`RtkUsbUndiDxe`（已签名
  UEFI UNDI）

## 典型用途

让原厂驱动不认的板子把这个网卡跑起来、修只能在 100M 起来的链路、改 EFUSE／LED 设置、
固件刷坏后救回网卡、搞清楚聚合传输为什么卡住，或把初始化序列移植到 bootloader 或
非 Linux 系统。

## 说明

内容依据公开 datasheet、厂商驱动与工具包整理，用于技术研究。引用的源码与 datasheet
页面保留其原始版权；固件与厂商工具按收到的原样收录，未做修改。

## 免责声明

固件刷错或 EFUSE 写坏，可能让网卡变砖，只能再用厂商工具经 USB 重刷才能救回。不要把
唯一的网络通路拿去刷固件，写之前先备份原始 dump。
