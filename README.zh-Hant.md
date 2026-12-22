# RTL PHY · 交換器 · USB 乙太網路 · PCIe 乙太網路 研究

## RTL815x —— USB 2.0 / USB 3.x 乙太網路控制器系列

[![Type: research notes](https://img.shields.io/badge/Type-研究筆記-2d7dd2.svg)]()
[![Bus: USB](https://img.shields.io/badge/Bus-USB%202.0%20%2F%203.x-8e6fbf.svg)]()
[![Language: 繁體中文](https://img.shields.io/badge/繁體中文-current-success.svg)](#)
[![Language: 简体中文](https://img.shields.io/badge/简体中文-translation-inactive.svg)](README.zh-Hans.md)
[![Language: English](https://img.shields.io/badge/English-translation-inactive.svg)](README.md)

> **其他語言：**
> [English](README.md) · [简体中文](README.zh-Hans.md) · [繁體中文](README.zh-Hant.md)

一份 6808 行的技術總手冊（提供簡體、英文、繁體三語版本，頂部可互跳），涵蓋 Realtek RTL815x USB 乙太網路全系列 —— 從 USB 2.0
百兆一路到 USB 3.x 的 2.5G RTL8156 —— 外加它依據的 datasheet、Layout 指南、韌體
工具與廠商 `r8152` 驅動。

RTL815x 幾乎是所有 USB 網路卡與所有 USB-C 擴充底座網路孔的底層晶片，也是這套研究
材料裡被觸碰次數最多的乙太網路控制器。因此手冊把大部分篇幅放在現場真正會出問題的
部分：描述符格式、聚合、檢查和卸載、「免驅」CDC-NCM 路徑與廠商路徑的差異，以及
RTCT／微碼層。

## 目錄內容

全系列總手冊共 6808 行、五篇，提供三種語言版本，點擊對應語言即可開啟：

| 手冊（行數） | 簡體中文 | English | 繁體中文 |
|---|---|---|---|
| RTL815x 技術手冊 —— 全系列、共五篇（6808） | [簡體中文](rtl815x-technical-manual.md) | [English](rtl815x-technical-manual.en.md) | [繁體中文](rtl815x-technical-manual.zh-Hant.md) |

不帶後綴的 `.md` 為簡體中文、`.en.md` 為英文、`.zh-Hant.md` 為繁體中文，每篇檔案頂部均有語言互跳連結。

`references/` 包含 17 個檔案：datasheet、Layout 指南、電路圖、`r8152` 驅動、USB LAN 工具、韌體更新包、UEFI UNDI。

## 手冊的五篇

1. **系列對比與內部原理分析** —— 家族橫向攤開：RTL8152B(N)、RTL8153、RTL8153B、
   RTL8156B(S)，各自整合了什麼、USB 世代、PHY、封裝與功耗差異，以及內部各模組如何
   互相通訊。
2. **工作原理與傳輸協定深度解析** —— USB bulk 傳輸模型、TX/RX 描述符環、封包聚合
   （USB 2.0 上最大的吞吐槓桿）、檢查和與分段卸載、中斷與計時器合併。
3. **免驅模型與廠商驅動對比** —— 免驅路徑（CDC-ECM / CDC-NCM，以及微軟 "USB NCM"
   與蘋果的行為）對比廠商驅動：韌體與 OTP/EFUSE 設定改變了什麼，兩條路的初始化序列
   差在哪。
4. **暫存器 / 控制介面詳細參考（速查）** —— 實用速查表：暫存器偏移、每個暫存器控制
   什麼、能工作的驅動會寫什麼值。
5. **深度技術手冊（暫存器 / 控制介面 / RTCT / 微碼）** —— 暫存器映射之下的那一層：
   RTCT（Realtek 設定表）、patch／微碼如何上傳、版本檢查，以及韌體與矽晶版本不匹配時
   具體會怎麼壞。

## 參考資料層

`references/` 原樣保留廠商材料：

- **Datasheet**：RTL8152B-VB-CG、RTL8152B(N)-VB-CG、RTL8153-VB-CG、
  RTL8153B-VB-CG、RTL8156B(S)-CG（rev 1.2）
- **Layout / 電路圖**：RTL8153 Layout、RTL8153 Series Layout Guide、RTL8152B(N)
  Layout（兩個版本）、RTL8152/8153 電路圖
- **驅動與工具**：`r8152-v2.22.1`（廠商 Linux 驅動）、`V201420.zip`、
  `8153fw-update.zip`（韌體更新包）、`EF8156BG.CFG`（EFUSE 設定範本）、
  `realtek_usb_lan_tool`（2018 版廠商診斷／燒錄工具）、`RtkUsbUndiDxe`（已簽章
  UEFI UNDI）

## 典型用途

讓原廠驅動不認的板子把這張網卡跑起來、修只能在 100M 起來的鏈路、改 EFUSE／LED
設定、韌體刷壞後救回網路卡、搞清楚聚合傳輸為什麼卡住，或把初始化序列移植到
bootloader 或非 Linux 系統。

## 說明

內容依據公開 datasheet、廠商驅動與工具包整理，用於技術研究。引用的原始碼與
datasheet 頁面保留其原始著作權；韌體與廠商工具按收到的原樣收錄，未做修改。

## 免責聲明

韌體刷錯或 EFUSE 寫壞，可能讓網路卡變磚，只能再用廠商工具經 USB 重刷才能救回。不要
把唯一的網路通路拿去刷韌體，寫之前先備份原始 dump。
