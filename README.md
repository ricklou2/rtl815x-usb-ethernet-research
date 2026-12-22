# RTL PHY · Switch · USB Ethernet · PCIe Ethernet Research

## RTL815x — USB 2.0 / USB 3.x Ethernet controller series

[![Type: research notes](https://img.shields.io/badge/Type-research%20notes-2d7dd2.svg)]()
[![Bus: USB](https://img.shields.io/badge/Bus-USB%202.0%20%2F%203.x-8e6fbf.svg)]()
[![Language: English](https://img.shields.io/badge/English-current-success.svg)](#)
[![Language: 简体中文](https://img.shields.io/badge/简体中文-translation-inactive.svg)](README.zh-Hans.md)
[![Language: 繁體中文](https://img.shields.io/badge/繁體中文-translation-inactive.svg)](README.zh-Hant.md)

> **Read this in other languages:**
> [English](README.md) · [简体中文](README.zh-Hans.md) · [繁體中文](README.zh-Hant.md)

One 6,808-line technical manual (in Simplified Chinese, English, and Traditional Chinese) covering the whole Realtek RTL815x USB Ethernet
family — from the USB 2.0 100M parts up to the USB 3.x 2.5G RTL8156 — plus the
datasheets, layout guides, firmware tools and the vendor `r8152` driver they were
written from.

RTL815x is the chip behind almost every USB dongle and every USB-C dock Ethernet
port, which makes it the most-touched Ethernet controller in this whole research
set. The manual therefore spends most of its space on the parts that actually
break in the field: descriptor formats, aggregation, checksum offload, the
"driverless" CDC-NCM path versus the vendor path, and the RTCT/microcode layer.

## What's inside

The full series manual, 6,808 lines in five parts, is available in three languages. Click a language to open it:

| Manual (lines) | 简体中文 | English | 繁體中文 |
|---|---|---|---|
| RTL815x technical manual — full series, five parts (6,808) | [简体中文](rtl815x-technical-manual.md) | [English](rtl815x-technical-manual.en.md) | [繁體中文](rtl815x-technical-manual.zh-Hant.md) |

The bare `.md` is 简体中文, `.en.md` is English and `.zh-Hant.md` is 繁體中文; every file carries cross-links to the other two at the top.

`references/` holds 17 files: datasheets, layout guides, schematic, the `r8152` driver, USB LAN tool, firmware updater and UEFI UNDI.

## The five parts of the manual

1. **系列对比与内部原理分析** — the family laid out side by side: RTL8152B(N),
   RTL8153, RTL8153B, RTL8156B(S), what each integrates, USB generation, PHY,
   package and power differences, and how the internal blocks talk to each other.
2. **工作原理与传输协议深度解析** — USB bulk transfer model, TX/RX descriptor
   rings, packet aggregation (the big throughput lever on USB 2.0), checksum and
   segmentation offload, interrupt and timer coalescing.
3. **免驱模型与厂商驱动对比** — the driverless path (CDC-ECM / CDC-NCM, and the
   Microsoft "USB NCM" and Apple behaviours) against the vendor driver: what the
   firmware and the OTP/EFUSE settings change, and how the initialisation sequence
   differs between the two.
4. **寄存器 / 控制接口详细参考（速查）** — the practical quick-lookup table:
   register offsets, what each one controls, and the value a working driver writes.
5. **深度技术手册** — register / control interface / RTCT / microcode, i.e. the
   layer below the register map: the RTCT (Realtek configuration table), how the
   patch/microcode is uploaded, version checks, and what fails when the wrong
   firmware meets the wrong silicon revision.

## The reference shelf

`references/` keeps the vendor material untouched:

- **Datasheets**: RTL8152B-VB-CG, RTL8152B(N)-VB-CG, RTL8153-VB-CG,
  RTL8153B-VB-CG, RTL8156B(S)-CG (rev 1.2)
- **Layout / schematic**: RTL8153 Layout, RTL8153 Series Layout Guide,
  RTL8152B(N) layout (two revisions), RTL8152/8153 schematic
- **Drivers and tools**: `r8152-v2.22.1` (vendor Linux driver), `V201420.zip`,
  `8153fw-update.zip` (firmware update package), `EF8156BG.CFG` (EFUSE config
  sample), `realtek_usb_lan_tool` (2018 vendor diagnostic/programming tool),
  `RtkUsbUndiDxe` (signed UEFI UNDI)

## Typical uses

Bring up a dongle on a board the stock driver refuses, fix a link that only comes
up at 100M, patch EFUSE/LED settings, recover a dongle after a bad firmware
update, understand why aggregated transfers stall, or port the init sequence into
a bootloader or a non-Linux OS.

## Notes

Compiled from public datasheets, vendor drivers and tool packages for technical
study. Quoted source and datasheet pages keep their original copyright. Firmware
and vendor tools are included as received, unmodified.

## Disclaimer

Wrong firmware or a bad EFUSE write can brick a dongle until it is reflashed over
USB with the vendor tool. Do not update firmware on a device that is your only
network path, and keep the original dump before writing anything.

---

## Donate

**English:** If you would like to donate to me:

**简体中文：** 如果你想捐赠支持我：

**繁體中文：** 如果你想捐贈支持我：

- USDT (BEP20): `0xf411865df639a6c39ba628856c4b193a3f7779a0`
- USDT (TRC20): `TCcHxQaE9As3a2nUBPYXXgue4HsPeHot8s`
- USDT (ERC20): `0xf411865df639a6c39ba628856c4b193a3f7779a0`
- HKD (FPS): Bank `930 EPAYLINKS TECHNOLOGY CO., LIMITED`; Account `ricklou2@outlook.com`
