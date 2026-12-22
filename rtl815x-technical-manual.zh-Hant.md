> [English](rtl815x-technical-manual.en.md) · [简体中文](rtl815x-technical-manual.md) · [**繁體中文**](rtl815x-technical-manual.zh-Hant.md)

# RTL815x 全系列技術研究總手冊

> 本手冊由五份獨立研究檔案**原樣合併**而成，內容未做刪減；為統一導航，各篇內標題整體下移一級。

> **資料來源**：Realtek 官方資料手冊（RTL8152B/8152BN/8153/8153B/8153C/8156B）、官方原理圖、官方 Linux 驅動 r8152 v2.22.1（195 個 OCP 暫存器、338 個間接訪問點）、RTL8201/8211/8125/8221 同源資料、原廠 DAL 原始碼與社群資料。

> **屬性約定**：公開=資料手冊可見；私有=Realtek 廠商暫存器；隱藏=除錯/斷點類；常量=非可定址。

> 配套結構化資料：`RTL815x暫存器全量.csv`（195 暫存器清單）。

## 總目錄

- **[第一篇　系列對比與內部原理分析](#第一篇系列對比與內部原理分析)**
    - [RTL815x 系列 USB 網路卡晶片對比與內部原理分析](#rtl815x-系列-usb-網路卡晶片對比與內部原理分析)
        - [1. 系列總覽：同一條“USB ↔ 乙太網路路”轉換路線，按速率分代](#1-系列總覽同一條usb--乙太網路路轉換路線按速率分代)
        - [2. 關鍵規格橫向對比](#2-關鍵規格橫向對比)
        - [3. 晶片內部架構（結合驅動逐層拆解）](#3-晶片內部架構結合驅動逐層拆解)
        - [4. 初始化流程（以 r8153 為例，r8153_init）](#4-初始化流程以-r8153-為例r8153_init)
        - [5. 結論](#5-結論)
- **[第二篇　工作原理與傳輸協議深度解析](#第二篇工作原理與傳輸協議深度解析)**
    - [RTL815x 工作原理與傳輸協議深度解析](#rtl815x-工作原理與傳輸協議深度解析)
        - [一、晶片定位與總體架構](#一晶片定位與總體架構)
        - [二、USB 裝置側工作原理](#二usb-裝置側工作原理)
        - [三、乙太網路路側工作原理](#三乙太網路路側工作原理)
        - [四、資料通路與傳輸協議（核心）](#四資料通路與傳輸協議核心)
        - [五、硬體解除安裝（Offload）](#五硬體解除安裝offload)
        - [六、BMU、FIFO 與內部 DMA](#六bmufifo-與內部-dma)
        - [七、韌體載入（重點）](#七韌體載入重點)
        - [八、電源管理](#八電源管理)
        - [九、控制協議與可觀測性（小結）](#九控制協議與可觀測性小結)
        - [十、端到端全流程總結](#十端到端全流程總結)
- **[第三篇　免驅模型與廠商驅動對比：工作原理與初始過程](#第三篇免驅模型與廠商驅動對比工作原理與初始過程)**
    - [RTL815x 免驅模型與廠商驅動對比：工作原理與初始過程](#rtl815x-免驅模型與廠商驅動對比工作原理與初始過程)
        - [一、先釐清"免驅"的兩層含義](#一先釐清免驅的兩層含義)
        - [二、USB 乙太網路路主機驅動模型全景](#二usb-乙太網路路主機驅動模型全景)
        - [三、RTL815x 的雙形態設計：一顆晶片，多套 USB Configuration](#三rtl815x-的雙形態設計一顆晶片多套-usb-configuration)
        - [四、工作原理的本質區別](#四工作原理的本質區別)
        - [五、初始過程（上電到可收發）對比 —— 核心差異](#五初始過程上電到可收發對比--核心差異)
        - [六、模式如何被選擇與切換](#六模式如何被選擇與切換)
        - [七、各作業系統免驅情況對照](#七各作業系統免驅情況對照)
        - [八、嵌入式選型建議](#八嵌入式選型建議)
        - [九、一句話總結](#九一句話總結)
- **[第四篇　暫存器 / 控制介面詳細參考（速查）](#第四篇暫存器--控制介面詳細參考速查)**
    - [RTL815x 暫存器 / 控制介面詳細參考](#rtl815x-暫存器--控制介面詳細參考)
        - [一、主機控制介面（USB Vendor 控制傳輸）](#一主機控制介面usb-vendor-控制傳輸)
        - [二、OCP 暫存器詳細表（按功能分組）](#二ocp-暫存器詳細表按功能分組)
        - [三、內部 PHY 暫存器（交叉參考 RTL8201/8211/8125B）](#三內部-phy-暫存器交叉參考-rtl820182118125b)
        - [四、Linux 下操作示例](#四linux-下操作示例)
- **[第五篇　深度技術手冊：暫存器 / 控制介面 / RTCT / 微碼](#第五篇深度技術手冊暫存器--控制介面--rtct--微碼)**
    - [RTL815x 深度技術手冊：暫存器 / 控制介面 / RTCT / 微碼](#rtl815x-深度技術手冊暫存器--控制介面--rtct--微碼)
        - [一、主機控制介面（USB Vendor 控制傳輸）](#一主機控制介面usb-vendor-控制傳輸)
        - [二、暫存器訪問機制（直接 OCP + 兩個間接視窗）](#二暫存器訪問機制直接-ocp--兩個間接視窗)
        - [三、OCP 暫存器逐項詳解（195 項，含位段與舉例）](#三ocp-暫存器逐項詳解195-項含位段與舉例)
        - [四、間接視窗位址全表（338 個訪問點）](#四間接視窗位址全表338-個訪問點)
        - [五、RTCT 線纜診斷（Realtek Cable Test）——完整換算](#五rtct-線纜診斷realtek-cable-test完整換算)
        - [六、PHY 微碼 / ramcode 完整資料](#六phy-微碼--ramcode-完整資料)
        - [七、Linux 下操作示例](#七linux-下操作示例)
- **[附錄　RTL815x 暫存器全量資料表（CSV 原樣，195 項）](#附錄rtl815x-暫存器全量資料表csv-原樣195-項)**

---

# 第一篇　系列對比與內部原理分析

## RTL815x 系列 USB 網路卡晶片對比與內部原理分析

> 依據：Realtek 官方資料手冊（RTL8152B / 8152BN / 8153 / 8153B / 8156B）、官方原理圖（RTL8152_53_SCH）、Realtek 官方 Linux 驅動 r8152 v2.22.1 原始碼。
> 文中“驅動版本”指驅動內部 `enum rtl_version`，“硬體版本碼”指晶片 PLA_TCR0 暫存器上報值。

---

### 1. 系列總覽：同一條“USB ↔ 乙太網路路”轉換路線，按速率分代

RTL815x 是 Realtek 的 **USB 轉乙太網路路單晶片**家族，全部採用同一套設計正規化：

- 一端是 **USB 裝置控制器**（SIE + USB PHY），接主機；
- 另一端是 **整合乙太網路路 MAC + 乙太網路路 PHY**（DSP + 混合訊號），接網線；
- 中間用 **晶片內 FIFO / BMU（緩衝管理單元）** 解耦兩個速率不同的匯流排；
- 內建一個 **8051 相容 MCU** 跑韌體，自治完成鏈路、電源、喚醒、協議代理；
- 內建 **LDO / 交換式穩壓器（SWR）**、**OTP**，最大限度減少 BOM。

各代差異本質上是三件事：**USB 介面代際、線路速率、封裝/整合度**。

#### 1.1 驅動版本與市場型號對應表（由 r8152.c 的 `rtl_ops_init` 與版本碼 switch 確認）

| 驅動版本 | 硬體版本碼 | 對應晶片 | 驅動族（ops） | 速率檔 | RX 緩衝 |
|---|---|---|---|---|---|
| RTL_VER_01 | 0x4C00 | RTL8152（初代） | r8152b | 10/100 | 16 KB |
| RTL_VER_02 | 0x4C10 | RTL8152 步進 | r8152b | 10/100 | 16 KB |
| RTL_VER_03 | 0x5C00 | RTL8153A（初代） | r8153 | 10/100/1000 | 16/32 KB |
| RTL_VER_04 | 0x5C10 | RTL8153A 步進 | r8153 | 千兆 | 16/32 KB |
| RTL_VER_05 | 0x5C20 | RTL8153A 步進 | r8153 | 千兆 | 16/32 KB |
| RTL_VER_06 | 0x5C30 | RTL8153A 步進 | r8153 | 千兆 | 16/32 KB |
| RTL_VER_07 | 0x4800 | RTL8152B | r8152b | 10/100 | 16 KB |
| RTL_VER_08 | 0x6000 | RTL8153B | r8153b | 千兆 | 32 KB |
| RTL_VER_09 | 0x6010 | RTL8153B 步進 | r8153b | 千兆 | 32 KB |
| RTL_TEST_01 | 0x7010 | RTL8156 測試片 | r8156 | 2.5G | 48 KB |
| RTL_VER_10 | 0x7020 | RTL8156A | r8156 | 2.5G | 48 KB |
| RTL_VER_11 | 0x7030 | RTL8156A 步進 | r8156 | 2.5G | 48 KB |
| RTL_VER_12 | 0x7400 | RTL8156B | r8156b | 2.5G | 48 KB |
| RTL_VER_13 | 0x7410 | RTL8156B 步進 | r8156b | 2.5G | 48 KB |
| RTL_VER_14 | 0x6400 | RTL8153C | r8153c | 千兆 | 32 KB |
| RTL_VER_15 | 0x7420 | RTL8156B 步進 | r8156b | 2.5G | 48 KB |
| RTL_VER_16 | 0x1030 | RTL8157 | r8157 | 5G | 32 KB |
| RTL_VER_17 | 0x2020 | RTL8159 | r8159 | 10G | 48 KB |

> 版本識別機制：驅動透過 EP0 發 vendor 控制請求讀 **PLA_TCR0**，取 `(data >> 16) & VERSION_MASK`；VER_17 再讀 **PLA_PKG_DET** 區分 QFN68（0x1e/0x1c）與 QFN100（0x18/0x1a）。即“**靠晶片自報硬體版本，而非僅靠 USB PID**”，所以同一 PID 可對應多顆晶片，反之亦然。

---

### 2. 關鍵規格橫向對比

| 專案 | RTL8152B | RTL8152BN | RTL8153(A) | RTL8153B | RTL8156B(S) | RTL8157 | RTL8159 |
|---|---|---|---|---|---|---|---|
| 主機介面 | USB 2.0 | USB 2.0 | USB 3.0 | USB 3.0 | USB 3.0 | USB 3.x | USB 3.x |
| 線路速率 | 10/100 | 10/100 | 10/100/1000 | 同左 | +2.5G（802.3bz） | +5G | +10G |
| 封裝 | QFN 24 | QFN 48 | QFN 48 | QFN 40 | QFN 56 | QFN（驅動） | QFN 68 / 100 |
| 內建穩壓器 | LDO | LDO | SWR + LDO | SWR + LDO | 僅 8156BS 帶 SWR | — | — |
| 非易失儲存 | OTP | OTP | OTP（可替 EEPROM） | OTP | OTP | OTP | OTP |
| 巨型幀 Jumbo | — | — | 9 KB | 9 KB | 16 KB | 支援 | 支援 |
| USB 免驅模型 | CDC-ECM | CDC-ECM | CDC-ECM | CDC-ECM | CDC-ECM + **CDC-NCM** | NCM | NCM |
| 喚醒幀組數 | — | — | 16 組 | **32 組** | 支援 | 支援 | 支援 |
| 超高速 LPM | — | — | U1/U2 | U1/U2/U3 | U1/U2/U3 | U1/U2/U3 | U1/U2/U3 |
| 晶振/時脈 | 25/48 MHz | 25/48 MHz | 25/48 MHz | 25 MHz | 25 MHz | 25 MHz | 25 MHz |
| PXE 引導 | — | — | — | Legacy + UEFI | 支援 | 支援 | 支援 |
| 特色功能 | 百兆低成本 | 百兆多腳位 | 千兆普及 | 千兆精簡低功耗 | 2.5G Lite、熱管理 | 5G | 10G |

#### 選型要點
- **只要百兆、追求最小體積/最低成本**：RTL8152B（QFN24）；需要更多 GPIO/相容老設計選 8152BN（QFN48）。
- **千兆主流**：新設計用 **RTL8153B（QFN40，比 8153 少 8 個腳位、喚醒幀翻倍、支援 U3/PXE）**；8153C 是進一步製程/功耗最佳化的千兆續作。
- **2.5G**：**RTL8156B**，jumbo 提升到 16K、新增 NCM；帶 SWR 的型號叫 **8156BS**（可省外部電源晶片）。
- **5G / 10G**：RTL8157 / RTL8159，10G 提供 QFN68 與 QFN100 兩種封裝。

---

### 3. 晶片內部架構（結合驅動逐層拆解）

#### 3.1 整體框圖

```
        主機 (Host)                                              網線 (RJ45)
   ┌──────────────────────────────────────────────────────────────────────────┐
   │                                                                          │
   │  USB 域(MCU_TYPE_USB=0x0000)              乙太網路路/PLA 域(=0x0100)          │
   │ ┌──────────────┐   ┌──────────────┐        ┌──────────────┐ ┌───────────┐  │
   │ │  USB PHY     │──▶│ SIE 序列介面 │  FIFO  │ 乙太網路路 MAC   │▶│ 乙太網路路PHY │──▶ MDI
   │ │ 2.0/3.x      │◀──│ 引擎(硬體)   │◀─BMU──▶│ (三/四速)    │◀│ DSP+模擬  │◀── 差分對
   │ └──────────────┘   └──────────────┘        └──────────────┘ └───────────┘  │
   │     EP0控制  EP1 IN  EP2 OUT  EP3 INT         RX/TX FIFO  暫存器/統計      │
   └───────────────┬───────────────────────────────────────┬───────────────────┘
                   │            8051 相容 MCU（韌體 + patch）│
                   │      自治：鏈路/電源/WOL/ARP/NS 代理     │
                   ▼                                        ▼
            電源/時脈：LDO / SWR、晶振、時脈樹、OTP
```

#### 3.2 控制面：OCP 暫存器 + vendor 控制傳輸

晶片內部是兩個 **OCP（Open Core Protocol）從位址空間**，驅動透過 EP0 的 vendor 請求統一訪問：

- `MCU_TYPE_USB = 0x0000`：USB 域暫存器（SIE、USB PHY、BMU、端點、USB LPM）；
- `MCU_TYPE_PLA = 0x0100`：PLA/乙太網路路域暫存器（MAC、FIFO、乙太網路路 PHY、統計計數器、版本號）。

驅動 `generic_ocp_read/write` 的約定（r8152.c）：

- USB 控制傳輸：`bRequest = 0x05`，`bmRequestType = 0xC0(讀)/0x40(寫)`；
- `wValue = 暫存器位址`，`wIndex = 型別 | 位元組使能(byte_en)`；
- 16 位位址、**必須 4 位元組對齊**；單次分塊上限：讀 64 位元組、寫 512 位元組；
- 上層再封裝出 `ocp_read_byte/word/dword`、`ocp_*_set_bits` 等便捷介面。

意義：**控制/設定走低速可靠的控制管道，資料走高速 bulk 管道，兩者分離**。

#### 3.3 資料面：bulk 端點 + 聚合（Aggregation）+ NAPI

USB 端點分工：

| 端點 | 型別 | 方向 | 用途 |
|---|---|---|---|
| EP0 | Control | 雙向 | 列舉 + OCP 暫存器讀寫 |
| EP1 | Bulk-IN | 裝置→主機 | 乙太網路路資料接收（RX） |
| EP2 | Bulk-OUT | 主機→裝置 | 乙太網路路資料傳送（TX） |
| EP3 | Interrupt-IN | 裝置→主機 | 狀態：鏈路、ALDPS、EEE、速率/雙工、流控 |

**接收路徑（RX）**
1. 驅動預先提交若干 bulk URB，資料落入 `rx_agg` 聚合頁緩衝；
2. `read_bulk_callback` 把完成的緩衝掛到 `rx_done` 連結串列並 `napi_schedule`；
3. NAPI 輪詢 `__r8152_poll` 在軟中斷上下文逐個解析描述符、校驗 checksum 狀態、拆出 skb 上交協議棧；
4. 緩衝回收後重新提交 URB。鏈路 down 時取消所有 bulk，避免無效重提。

**傳送路徑（TX）**
1. 核心 skb 先入 `tx_queue`；
2. tasklet（`tx_tl`）把多個 skb **聚合**到一個 `tx_agg` 緩衝，每個包前填 TX 描述符；
3. 一次 bulk URB 發出，`write_bulk_callback` 完成後回收到 `tx_free` 並觸發下一批；
4. 裝置側 TX FIFO 滿時回 NRDY 做硬體流控，FIFO 內可同時排隊多個乙太網路路幀。

**為什麼要聚合**：USB 每次傳輸都有匯流排事務開銷，把多個短幀合併進一個 bulk、配合晶片內 FIFO，顯著降低每包開銷與 CPU 中斷/URB 數，這是該系列跑滿高速率的關鍵。

#### 3.4 描述符：v1 與 v2 兩代

- **v1（`rx_desc`/`tx_desc`）**：早期 8152/8153。RX 6 個 dword、TX 2 個 dword。
- **v2（`rx_desc_v2`/`tx_desc_v2`）**：新一代 8156/8157/8159。RX 4 個 dword，欄位重新排布（長度位段、校驗/ VLAN 標誌位置變化），TX 帶固定簽名 `TX_SIG = 0x15<<27`。

驅動在 `r8152_desc_init` 裡按版本選擇描述符大小與對齊方式，這也是新舊晶片資料面不相容、需要分族 ops 的原因之一。

#### 3.5 硬體解除安裝能力

描述符中的控制位直接對應硬體引擎：

- **校驗和**：TX 側 IPv4/IPv6/TCP/UDP checksum 計算（`TCP_CS/IPV4_CS…`）；RX 側上報校驗結果與失敗標誌（`IPF/TCPF/UDPF`）；
- **分段解除安裝 TSO/LSO**：`GTSENDV4/V6`、`MSS`、首/末段標誌 `FS/LS`，支援大傳送 v1/v2 及 Giant Send；
- **VLAN**：`TX_VLAN_TAG` 插入 / RX 剝離 802.1Q 標籤；
- 硬體 **CRC**、802.3x **流控（pause）**、802.1p 優先順序；
- **休眠期協議解除安裝**：D3 狀態下硬體代答 **ARP（IPv4）/ NS（IPv6）**，並支援 ECMA-393 ProxZzzy 代理、RealWoW（NAT 穿透遠端喚醒），避免主機被頻繁喚醒。

#### 3.6 電源與時脈管理

三個層次協同：

1. **USB 鏈路 LPM**：超高速 **U1/U2/U3**、高速 **L1/L2**，外加 UPS、U2P3、queue wake 等內部電源門控；驅動 `*_runtime_enable` 按版本精細編排進入/退出順序。
2. **Linux 執行時電源管理**：selective suspend / runtime PM，空閒自動掛起、有 URB 再喚醒（`usb_autopm`）。
3. **線路側節能**：**EEE（802.3az）低功耗空閒 LPI**、鏈路 down 省電、PHY 斷電（BMCR PDOWN）、Green Ethernet 按線纜長度動態調功率；8156 還內建智慧熱管理，過熱時遮蔽 2.5G 能力。

**喚醒源**：Magic Packet（6×FF + 16×目標 MAC）、多組 128 位元組掩碼喚醒幀、鏈路變化、WPD、GPIO/WakeUp 腳位，並支援 **XTAL-less WOL**（低功耗偵測時停振）。

#### 3.7 韌體補丁（Patch）機制

- 晶片內 8051 MCU 出廠帶基礎韌體，上電後自動載入（驅動輪詢 `AUTOLOAD_DONE`）；
- 驅動把內嵌的 **8051 機器碼陣列**（如 `r8156_patch_code`、`r8157_patch_code`）經 OCP 寫入 MCU RAM，並設定 **斷點暫存器（USB_BP_*）** hook 特定流程，從而在不換晶片的情況下修復/增強韌體行為；
- 除錯介面 `ocp` 中可看到各版本對應的補丁名（如 `USB_patch_code_20220314_v4`、`tgphy_ramcode…`）。

---

### 4. 初始化流程（以 r8153 為例，r8153_init）

1. 關閉 U1/U2，避免設定過程中進入低功耗；
2. 讀 **PLA_BOOT_CTRL** 等待 `AUTOLOAD_DONE`（MCU 韌體就緒）；
3. 檢查 PHY 狀態，清除 MDIO BMCR 的 **PDOWN**，確認 LAN 上電；
4. 按步進做 ADC/USB PHY、動態突發（DYNAMIC_BURST）等專用設定；
5. 設定端點流控（EP4_FULL_FC）、關閉看門狗、設定 LED；
6. 設定 FIFO 空閾值與 LPM 定時器；
7. 下發對應 **patch**；`open` 時再 `nic_reset` → 使能 RX/TX → 提交 bulk。

`rtl8152_nic_reset` 同樣按版本分三種復位方式：早期走 PLA_CR 的 `CR_RST` 輪詢，8156 測試片走 BMU/CDC-ECM 切換序列，新晶片僅清 CR_RE/CR_TE。

---

### 5. 結論

- **RTL815x 不是不同架構的多顆晶片，而是同一“USB 控制器 + FIFO/BMU + 乙太網路路 MAC/PHY + 8051 MCU”單晶片平臺沿速率軸的迭代**：8152(百兆/USB2) → 8153(千兆/USB3) → 8156(2.5G) → 8157(5G) → 8159(10G)，字母字尾（B/C/N/S）代表製程、封裝、電源與功能的修訂。
- 驅動用**統一的 OCP 控制介面 + 分族 rtl_ops + v1/v2 描述符 + 聚合 bulk/NAPI** 一套框架覆蓋全系列，差異主要體現在版本碼、描述符、緩衝尺寸、LPM 與 PHY 設定表。
- 理解內部原理的三條主線：**控制面（EP0 vendor 請求訪問 PLA/USB 兩域暫存器）、資料面（bulk + 聚合 + FIFO + NAPI）、自治面（8051 韌體 + patch + 電源/喚醒/協議代理）**。

---

# 第二篇　工作原理與傳輸協議深度解析

## RTL815x 工作原理與傳輸協議深度解析

> 本文聚焦 Realtek RTL815x 系列 USB 乙太網路路單晶片的**內部工作原理、端到端傳輸協議、硬體解除安裝（offload）與韌體載入機制**。
> 內容以官方 Linux 驅動 r8152 v2.22.1 的真實實現為骨架，結合 RTL8152/8153/8156B 資料手冊與 RTL8211/8221/8125 同源資料交叉驗證。
> 暫存器逐位定義見配套檔案《RTL815x 深度技術手冊》，本文不重複位表，只講"怎麼跑起來、資料怎麼流、誰在幹活"。

---

### 一、晶片定位與總體架構

#### 1.1 它本質上是一個"協議翻譯 + 資料搬運"單晶片

RTL815x 要解決的問題是：把主機的 **USB 包**翻譯成網線側的 **乙太網路路幀**，反過來亦然。它不是簡單的電平轉換，而是在一顆晶片內整合了兩套完整的鏈路控制器、一個共享儲存系統和一個負責排程的微控制器。

理解全片只需要抓住**三條主線**：

| 主線 | 物理載體 | 誰主導 | 內容 |
|---|---|---|---|
| **資料面** | EP1/EP2 bulk 端點 + 晶片內 FIFO | 硬體 BMU 自動搬運 | 乙太網路路幀本體，要求高吞吐、低 CPU 佔用 |
| **控制面** | EP0 vendor 控制傳輸 | 主機驅動 | 暫存器讀寫、設定、PHY 訪問、狀態查詢 |
| **自治面** | 晶片內 8051 MCU + ROM | 晶片自己 | 上電自載入、FIFO 排程、異常處理、節能決策 |

這種"資料走硬體、控制走端點、排程靠 MCU"的分工，是後面所有機制的總綱。

#### 1.2 內部模組全景

```
        USB 主機 (Host Controller)
   ┌──────────────────────────────────────┐
   │ D+/D- (USB2)   SSTX/SSRX (USB3)       │
   └───────┬──────────────────┬────────────┘
           ▼                  ▼
   ┌──────────────────────────────────┐
   │  USB PHY (2.0/3.0/3.2 模擬收發)  │
   ├──────────────────────────────────┤
   │  USB SIE / 裝置控制器 (列舉/端點) │  ← EP0/1/2/3
   ├──────────────────────────────────┤
   │  控制/狀態暫存器 (USB 域 OCP)     │
   └───────────────┬──────────────────┘
                   │ 內部 OCP 匯流排 + 內部 DMA
   ┌───────────────▼──────────────────┐
   │        BMU / FIFO (共享儲存)      │  ← 資料緩衝、聚合、背壓
   │   TX FIFO  │  RX FIFO  │ 描述符   │
   └──────┬───────────────┬───────────┘
          │               │
   ┌──────▼──────┐  ┌─────▼───────────────────┐
   │ 乙太網路路 MAC  │  │  8051 相容 MCU (自治核)  │
   │ 過濾/CRC/   │  │  ROM 韌體 + 區域性 patch   │
   │ VLAN/TSO    │  └─────────────────────────┘
   └──────┬──────┘
          │ 晶片內 GMII/RGMII 風格介面
   ┌──────▼──────────────────────────┐
   │  乙太網路路 PHY (DSP + AFE + 4 MDI)  │
   │  百兆PHY / GPHY / tgphy          │
   └──────┬──────────────────────────┘
          ▼  4 對差分 (MDI0~MDI3)
        RJ45 / 變壓器
   ┌──────────────────────────────────┐
   │ 電源：LDO/SWR；OTP/eFUSE；可選    │
   │ EEPROM、可選 SPI Flash（設定/ramcode）│
   └──────────────────────────────────┘
```

#### 1.3 平臺沿速率軸迭代，架構保持同一套

| 型號 | USB 側 | 乙太網路路側 | 內部 PHY 稱呼 |
|---|---|---|---|
| RTL8152 / B / BN | USB 2.0 High-Speed | 10/100M | 百兆 PHY（與 RTL8201 同源） |
| RTL8153 / B / C | USB 3.0/3.1 SuperSpeed | 10/100/1000M | GPHY（與 RTL8211 同源） |
| RTL8156 / B | USB 3.2 Gen1 | 100M~2.5G | tgphy（與 RTL8125/8221 同源） |
| RTL8157 | USB 3.2 Gen2 | 100M~5G | tgphy |
| RTL8159 | USB 3.2 Gen2 | 100M~10G | tgphy |

字母字尾 B/C/N/S 是製程、封裝、電源方案的修訂，不改變上述架構。

---

### 二、USB 裝置側工作原理

#### 2.1 USB PHY 與 SIE

- **USB PHY**：模擬前端，負責把 D+/D-（USB2）或 SSTX/SSRX 差分對（USB3）上的序列位元流還原成數字訊號，反之驅動。
- **SIE（Serial Interface Engine，序列介面引擎）**：USB 裝置控制器的核心，硬體處理 USB 協議的位元編碼（NRZI/8b10b/128b132b）、CRC、位填充、ACK/NAK 握手、令牌（token）解析、端點選擇。這部分完全由硬體完成，韌體不參與逐包解析。

#### 2.2 端點模型

晶片對外暴露 4 個端點，分工明確：

| 端點 | 型別 | 方向 | 最大包 | 職責 |
|---|---|---|---|---|
| EP0 | Control | 雙向 | 控制傳輸 | 列舉、vendor 暫存器訪問 |
| EP1 | Bulk-IN | 裝置→主機 | 1024 B | 乙太網路路資料接收 |
| EP2 | Bulk-OUT | 主機→裝置 | 1024 B | 乙太網路路資料傳送 |
| EP3 | Interrupt-IN | 裝置→主機 | 中斷 | 狀態事件（鏈路/速率/EEE/ALDPS） |

資料面只用 bulk：USB 不保證 bulk 的實時性，但保證可靠傳輸（出錯重傳、CRC 校驗），這正好匹配乙太網路路"可靠交付、上層處理時序"的需求。

#### 2.3 列舉與描述符

上電後主機透過 EP0 完成標準 USB 列舉：讀裝置描述符（Realtek VID = `0x0BDA`，PID 區分型號，如 0x8153/0x8156）、設定描述符、介面與端點描述符。描述符的預設值來自晶片內 OTP/ROM，也可被外部 EEPROM 覆蓋（例如客製 VID/PID）。

#### 2.4 控制傳輸（控制面的物理格式）

主機對暫存器的所有訪問都封裝成 EP0 的 **vendor 控制傳輸**，固定欄位：

| 欄位 | 值 | 含義 |
|---|---|---|
| bmRequestType | `0xC0` 讀 / `0x40` 寫 | vendor 型別、裝置級 |
| bRequest | `0x05` | Realtek 暫存器訪問（GET/SET 同碼） |
| wValue | 16 位暫存器位址 | 必須 4 位元組對齊 |
| wIndex 高位元組 | MCU 型別 | `0x0100`=PLA 乙太網路路域，`0x0000`=USB 域 |
| wIndex 低位元組 | 位元組使能 | DWORD=`0xFF`、WORD=`0x33`、BYTE=`0x11`、6B=`0x3F` |
| 資料階段 | 緩衝 | 單次分塊：讀 ≤64 B、寫 ≤512 B |

#### 2.5 USB 鏈路低功耗（LPM）

USB 側支援鏈路級省電：USB2 的 L1（LPM/LPM-L1）、USB3 的 U1/U2（空閒時關斷部分收發電路，保持鏈路可快速恢復）。相關使能由 `USB_LPM_CONFIG`、`LPM_CTRL` 控制；當檢測到持續空閒或系統掛起時進入，收到流量或喚醒事件時退出。

---

### 三、乙太網路路側工作原理

#### 3.1 乙太網路路 MAC 引擎

MAC 是乙太網路路幀的"管理層"，硬體完成：

- **幀收發定界**：插入/剝離前導碼（preamble）、SFD、幀間隙（IPG）。
- **位址過濾**：對目的 MAC 做完美過濾（unicast）、多播雜湊過濾、廣播控制，決定接收還是丟棄。
- **CRC32 生成與校驗**：傳送追加 FCS，接收校驗並標記錯誤。
- **VLAN 處理**：可硬體插入/剝離 802.1Q tag。
- **分段（TSO）**：可把一個大 TCP 段在硬體裡切成多個 MSS 幀。
- **流控**：生成/響應 802.3x pause 幀。

#### 3.2 乙太網路路 PHY（DSP 是核心）

PHY 負責把 MAC 的數字幀變成網線上的模擬訊號。其核心是一個 **DSP 子系統**：

- **編碼/調製**：千兆/2.5G 採用 4D-PAM5（5 電平脈衝幅度調製，4 對同時雙向全雙工）；百兆用 MLT-3/多電平。
- **自適應均衡**：補償線纜頻率衰減，回聲消除（echo cancellation）、近端串擾消除（NEXT）、自動增益（AGC）。
- **時脈恢復（CDR）**：從接收訊號中恢復定時。
- **內部 MDI 終結**：晶片內終結電阻，降低 BOM。
- **自動協商（AN）**：與對端協商速率、雙工、流控、EEE 能力。
- **診斷**：TDR 線纜測試（RTCT）、迴路、極性/線對交換檢測。

PHY 的很多演演算法引數不是固定的，需要在初始化時載入 **ramcode（DSP 微碼）和校準引數**，這是韌體載入的重要部分（見第七章）。

#### 3.3 MAC 與 PHY 的晶片內介面

MAC 和 PHY 在同一顆 die 上，二者透過晶片內並行介面（GMII/RGMII 風格，千兆 8 位/1GBaud 等效）連線，沒有外部腳位。這就是為什麼"內部 PHY 沒有獨立型號"——它是一個模組，而不是一顆獨立的 RTL8211/8201 晶片，只是 DSP 同源。

---

### 四、資料通路與傳輸協議（核心）

#### 4.1 傳送方向 TX（主機 → 網線）

```
主機協議棧 sk_buff
   │ 驅動在幀前加 TX 描述符（含 offload 指令）
   ▼
EP2 Bulk-OUT URB
   │ USB SIE 收包、校驗
   ▼
內部 DMA / BMU
   │ 按描述符把幀寫入
   ▼
TX FIFO（快取、聚合）
   │ MAC 按排程取出
   ▼
乙太網路路 MAC：加前導/CRC（或 TSO 分段/VLAN/校驗和）
   ▼
晶片內介面 → PHY DSP：4D-PAM5 調製、驅動
   ▼
MDI 差分對 → 變壓器 → RJ45
```

#### 4.2 接收方向 RX（網線 → 主機）

```
網線模擬訊號 → PHY：均衡/串擾消除/時脈恢復/解碼
   ▼
MAC：定界、位址過濾、CRC 校驗
   ▼
RX FIFO（快取，可多幀聚合）
   ▼
BMU 打包：每幀前加 RX 描述符（長度/校驗/VLAN/錯誤標誌）
   ▼
EP1 Bulk-IN URB（1024 B 包，多幀可在一個 URB 聚合）
   ▼
驅動解析描述符，逐幀還原 sk_buff 上交協議棧
```

#### 4.3 聚合（Aggregation）——USB 網路卡高效的關鍵

USB 事務有固定開銷（每包都有令牌、握手、微幀排程）。如果一個乙太網路路幀對應一次 USB 傳輸，短幀（如 64 B）的效率極低。因此晶片支援**雙向聚合**：把多個幀打包進一個大的 bulk 傳輸，用描述符區分邊界。

- **TX 聚合**：驅動把多個 skb 拼進一個 16 KB 的聚合緩衝（`agg_buf_sz = 16384`），每幀前放描述符，一次 EP2 發出。`USB_TX_AGG` 控制閾值。
- **RX 聚合**：晶片把收到的多幀連續寫入一個 16 KB 緩衝，幀間用 RX 描述符分隔，一次 EP1 上報；`USB_RX_AGGR_NUM`、`USB_RX_EXTRA_AGGR_TMR` 控制幀數與超時（兼顧延遲）。

聚合顯著減少 USB 事務數和主機中斷次數，是高吞吐、低 CPU 佔用的關鍵，但需要描述符來界定每幀。

#### 4.4 描述符格式（主機與晶片之間的"指令/狀態語言"）

驅動裡有兩代描述符，對應兩個平臺：

| 平臺 | 描述符 | 大小 | 對齊 |
|---|---|---|---|
| RTL8152/8153（v1） | `rx_desc` / `tx_desc` | 24 B（6 dword） | RX 8 / TX 4 |
| RTL8156/8157/8159（v2） | `rx_desc_v2` / `tx_desc_v2` | 16 B（4 dword） | 16 |

**TX 描述符（主機給晶片的指令）關鍵欄位：**

| 欄位 | 含義 |
|---|---|
| TX_FS / TX_LS | 第一片 / 最後一片（支援一幀跨多個描述符） |
| LGSEND / GTSENDV4 / GTSENDV6 | 大段傳送（TSO）、IPv4/IPv6 巨型 TCP 傳送 |
| GTTCPHO / MSS | TCP 頭偏移、最大段長（TSO 用） |
| UDP_CS/TCP_CS/IPV4_CS/IPV6_CS | 讓硬體計算對應校驗和 |
| TX_VLAN_TAG | 讓硬體插入 VLAN tag |
| TX_LEN | 本描述符承載的資料長度 |

**RX 描述符（晶片給主機的狀態）關鍵欄位：**

| 欄位 | 含義 |
|---|---|
| RX_LEN（v1 低 15 位 / v2 高位段） | 本幀長度 |
| RD_CRC | CRC 錯誤標誌 |
| RD_UDP_CS/TCP_CS/IPV4_CS/IPV6_CS | 硬體已校驗對應校驗和 |
| IPF/UDPF/TCPF | IP/UDP/TCP 校驗失敗標誌 |
| RX_VLAN_TAG | 本幀帶 VLAN tag（硬體已剝離） |

#### 4.5 流控與背壓

當 FIFO 接近滿時，系統逐級背壓，避免丟幀：

1. 接收側 FIFO 超閾值 → MAC 向對端發 **pause 幀**（802.3x），讓對方暫停傳送。
2. 若主機來不及取走（USB 排程慢），BMU 透過 NAK/流控定時器（`USB_FC_TIMER`、`RX_BUF_TH`）調節。
3. 傳送側 FIFO 不足時，MAC 暫停從 FIFO 取數，BMU 暫緩 DMA。

#### 4.6 記憶體模型與對齊

- RX 用整頁（`alloc_pages` + 複合頁）承載 16 KB 聚合緩衝，配合 `rx_agg_align` 做位址對齊，便於 DMA 與後續零複製。
- 描述符與資料嚴格按平臺對齊（v1/v2 不同），保證硬體能正確解析。

---

### 五、硬體解除安裝（Offload）

#### 5.1 為什麼需要硬體解除安裝

USB 網路卡的 CPU 不在網路卡上，而在主機。但如果所有協議處理（校驗、分段、VLAN）都由主機 CPU 做，高吞吐時會佔用大量 CPU。RTL815x 把可並行、規則固定的工作下沉到 MAC/描述符硬體，主機只在描述符裡下"指令"，硬體執行。

#### 5.2 驅動宣告的硬體能力（netdev features）

驅動在初始化時向核心宣告（`netdev->hw_features`）：

| 能力標誌 | 解除安裝內容 | 執行位置 |
|---|---|---|
| `NETIF_F_RXCSUM` | 接收校驗和校驗 | MAC + RX 描述符 |
| `NETIF_F_IP_CSUM` | IPv4/TCP/UDP 傳送校驗和 | TX 描述符 + MAC |
| `NETIF_F_IPV6_CSUM` | IPv6 傳送校驗和 | TX 描述符 + MAC |
| `NETIF_F_SG` | Scatter-Gather 分散聚合傳送 | BMU/DMA |
| `NETIF_F_TSO` | IPv4 TCP 大段分段（TSO） | MAC 分段引擎 |
| `NETIF_F_TSO6` | IPv6 TCP 分段 | MAC 分段引擎 |
| `NETIF_F_FRAGLIST` | 分片列表處理 | BMU |
| `NETIF_F_HW_VLAN_CTAG_TX` | 傳送時硬體插入 VLAN tag | MAC |
| `NETIF_F_HW_VLAN_CTAG_RX` | 接收時硬體剝離 VLAN tag | MAC |

#### 5.3 各解除安裝機制詳解

**校驗和解除安裝（Checksum Offload）**
- 傳送：核心不必逐位元組算 TCP/UDP/IP 校驗和，只需在 TX 描述符置位（如 `TCP_CS`）並給出 TCP 頭偏移，MAC 硬體在傳送時計算並填充。
- 接收：MAC 硬體驗證後，在 RX 描述符裡給出"已校驗/失敗"標誌（`RD_TCP_CS`、`TCPF`），核心據此跳過軟體校驗或回退重算。
- 型號差異：最早期的 `RTL_VER_01` 關閉了 RXCSUM（`netdev->features &= ~NETIF_F_RXCSUM`），其餘支援。

**TCP 分段解除安裝（TSO/GSO）**
- 核心可把一個高達 64 KB 的 TCP 段交給網路卡，在 TX 描述符裡給出 MSS 和 TCP 頭偏移（`LGSEND`、`MSS`、`GTTCPHO`），MAC 硬體自動切成多個 MSS 大小的幀並各自補 CRC/IP 頭。
- 大幅減少核心分段次數和記憶體複製。受聚合緩衝限制，驅動設定 TSO 最大尺寸（`RTL_LIMITED_TSO_SIZE`，與 16 KB 緩衝和描述符大小相關）。

**VLAN 硬體解除安裝**
- 傳送：核心提交不帶 tag 的幀，描述符置 `TX_VLAN_TAG`，MAC 插入 802.1Q tag。
- 接收：MAC 識別並剝離 tag，在 RX 描述符置 `RX_VLAN_TAG` 並攜帶 VID，核心據此重建。

**位址過濾（接收解除安裝）**
- 完美過濾 + 多播雜湊在硬體完成，不匹配的幀直接丟棄，不佔用 FIFO 和 USB 頻寬，也不打擾主機。

#### 5.4 與主機協議棧的協作

核心透過 `ethtool -K` 可執行時開關這些特性；驅動在 `set_features` 裡把變化翻譯到暫存器（如 VLAN 使能 `rtl_rx_vlan_en`）。當某能力在特定鏈路狀態下不可用（如某些 USB2 路徑），驅動會動態清除對應 feature 並回退到軟體處理，保證正確性優先。

#### 5.5 中斷/事件聚合

EP3 中斷把鏈路、速率、雙工、EEE、ALDPS 等事件合併上報，避免每個事件一次 USB 中斷；驅動再結合輪詢與 NAPI 風格的批次處理，進一步降低主機開銷。

---

### 六、BMU、FIFO 與內部 DMA

#### 6.1 BMU（Buffer Management Unit，緩衝管理單元）

BMU 是資料面的"交通樞紐"，硬體自動完成：

- 管理 TX/RX FIFO 的分配與回收。
- 執行內部 DMA，在 USB 端點、FIFO、MAC 之間搬運資料，無需 MCU 逐位元組參與。
- 處理聚合/拆包，按描述符界定幀邊界。
- 維護 FIFO 水位（閾值），觸發流控和排程。

#### 6.2 FIFO 分配

晶片內 FIFO 是共享 SRAM，按型號和速率動態劃分 TX/RX 容量（`TXFIFO_CTRL`、`RXFIFO_CTRL0/1/2`）。高速型號需要更大的緩衝來吸收 USB 與乙太網路路兩側的速率差和突發。

#### 6.3 自治與硬體的邊界

8051 MCU 負責**策略與排程**（何時聚合、何時節能、異常恢復），BMU 負責**具體搬運**。這樣資料高速流動時不佔用 MCU 算力，MCU 只在設定變化或異常時介入。

---

### 七、韌體載入（重點）

#### 7.1 三層韌體模型（最容易誤解的地方）

RTL815x 上"韌體"不是一個檔案，而是三類不同來源、不同生命週期的東西：

| 層 | 內容 | 存放位置 | 主機是否載入 |
|---|---|---|---|
| ① 8051 主 MCU 韌體 | 自治核的基礎程式、排程邏輯 | **晶片內固化 ROM** | 否，上電自執行 |
| ② 設定資料 | MAC、USB 描述符、硬體引數 | 晶片內 OTP/eFUSE，可選外部 EEPROM | 否，自動載入 |
| ③ PHY ramcode | DSP 微碼與模擬校準 | 驅動內嵌陣列，或可選 SPI Flash | 是，驅動下發（patch 形式） |

#### 7.2 上電啟動時序

```
上電/復位
  ▼
8051 從晶片內 ROM 取指開始執行（無需主機提供韌體）
  ▼
ROM 程式碼初始化 OTP/時脈/電源，從 OTP（或 EEPROM）讀取設定
  ▼
自動載入（autoload）：設定 MAC、USB 描述符、基礎 FIFO/PHY
  ▼
置位 PLA_BOOT_CTRL 的 AUTOLOAD_DONE（0x0002）
  ▼
主機驅動列舉到裝置，輪詢等待 AUTOLOAD_DONE
```

驅動在恢復/初始化路徑裡會**迴圈等待 AUTOLOAD_DONE**（最多 500 次 × 20 ms）：

```c
for (i = 0; i < 500; i++) {
    ocp_read_word(tp, MCU_TYPE_PLA, PLA_BOOT_CTRL, &ocp_data);
    if (ocp_data & AUTOLOAD_DONE) break;
    msleep(20);
}
```

**關鍵結論：驅動從不載入完整的 8051 韌體**，因為那部分在 ROM 裡已經跑起來了；驅動只等待握手完成，然後下發區域性 patch 和 PHY ramcode。

#### 7.3 驅動下發的是"補丁"而非完整韌體

- 8051 韌體在 ROM 中，Realtek 用驅動裡的區域性 patch 修正個別邏輯（類似微碼更新），而不是替換整個程式。
- 驅動透過 `rtl_phy_patch_request`、`rtl_patch_key_set` 等機制，配合 patch key（寫特定間接位址）獲得訪問許可權後下發。

#### 7.4 PHY ramcode 的載入過程

PHY DSP 的程式/引數透過間接視窗載入（對應暫存器 SRAM 0xA436/0xA438、SRAM2 0xB87C/0xB87E）：

1. 讀 `0xA420` 就緒位（bit1:0 = 3）確認可訪問。
2. 讀間接位址 `0x801E` 判斷是否已載入（版本標記），避免重複。
3. 寫 patch key（`0x8024` 等）獲得授權。
4. `Lock Main` 加鎖（`0xA46A`），按 **n0 → n1 → n2 → uc2（NC&UC 階段）→ uc（UC 階段）** 順序，把陣列逐條寫入間接視窗。
5. 寫 data、釋放鎖，寫版本標記。
6. 觸發 PHY 復位並重啟自動協商。

這些 n0~uc 陣列即配套手冊中完整複製的微碼；它們在 RTL8156/8157/8159 上與 RTL8221/8125 直接同源。

#### 7.5 外部 EEPROM 與 SPI Flash 的角色

- **EEPROM（可選）**：存放可覆蓋 OTP 的設定——客製 VID/PID、MAC、USB 引數、PHY 引數。存在時優先於 OTP 預設值。
- **SPI Flash（可選，預設不貼）**：用於存放 PHY ramcode 和 Windows 自動安裝（auto-install）資料。參考設計中該器件標註為 Reserved，可被 `BYPASS_FLASH` 旁路。標準資料佈局裡**沒有 MAC 欄位**，因此不適合用 SPI Flash 存 MAC。
- 密度要求：SPI Flash 至少 2 Mb 才能支援自動載入。

#### 7.6 MAC 位址的來源與優先順序

| 優先順序 | 來源 | 說明 |
|---|---|---|
| 1 | 裝置樹 `local-mac-address`（嵌入式） | 驅動 `eth_platform_get_mac_address` 優先讀取 |
| 2 | 外部 EEPROM | 客製設定 |
| 3 | 晶片內 OTP/eFUSE | 出廠預設，最可靠 |
| 4 | 執行時 `ip link set` | 寫 IDR，斷電恢復預設 |

MAC 最終寫入 MAC 暫存器 `PLA_IDR`（0xC000），另有 `PLA_BACKUP` 備份出廠預設值。

#### 7.7 版本識別

驅動透過 `PLA_TCR0` 取版本欄位（`(data >> 16) & VERSION_MASK`）對映到具體型號列舉，再結合 `PLA_PKG_DET` 判斷封裝（QFN68/QFN100），據此選擇對應的 ops、描述符版本和韌體/ramcode 序列。

---

### 八、電源管理

#### 8.1 電源產生與電源域

- 晶片內 **LDO（線性穩壓）/ SWR（開關穩壓）** 從 USB 5V 產生各模組所需電壓，分多個電源域（USB 域、核心域、PHY 模擬域），可獨立關斷。
- `MAC_PWR_CTRL 1~4`、`UPS_CTRL`、`POWER_CUT` 控制各域上下電時序。

#### 8.2 UPS（USB Power Saving / 電源切斷）

支援在空閒/掛起時切斷大部分電源（power cut），只保留喚醒所需的最小電路。`USB_POWER_CUT` 的 `UPS_EN`、`PHASE2_EN` 控制分階段斷電；喚醒時預喚醒（`USP_PREWAKE`）並重新等待 autoload、重跑 PHY 設定。

#### 8.3 ALDPS（Link Down Power Saving）

網線未插（約 3 秒確認）後，進入鏈路斷電節能，關斷 PHY 大部分電路；`PHYSR` 的 ALDPS 狀態位反映該狀態，插線後自動恢復。

#### 8.4 EEE（Energy Efficient Ethernet）

鏈路空閒時進入低功耗（quiet）模式，有資料時快速喚醒（wake），協商階段與對端確認能力。MAC 側與 PHY 側 EEE 分別由不同暫存器控制，支援 100M/1G/2.5G 等多速率。

#### 8.5 執行時電源管理（Runtime PM）

驅動結合 USB 匯流排 PM，在裝置空閒時請求掛起（autosuspend），流量到達或喚醒事件觸發恢復；恢復路徑會重新走握手與 PHY 設定，確保狀態正確。

---

### 九、控制協議與可觀測性（小結）

- 主機一切設定最終都經 **EP0 vendor 控制傳輸（0x05）→ OCP 暫存器**；PHY 私有空間再經間接視窗（0xA436/0xB87C）二級訪問。
- 執行時可觀測：`ethtool`（鏈路、統計、EEPROM、ring、offload）、EP3 中斷事件、驅動統計計數器。
- 內部 PHY 固定位址 32、不掛外部 `mii_bus`，故外部 mdio 工具通常列舉不到，需經 vendor 介面訪問。

---

### 十、端到端全流程總結

1. **上電**：8051 從 ROM 自執行，OTP/EEPROM 自動載入設定，置 AUTOLOAD_DONE。
2. **列舉**：主機經 EP0 識別 VID/PID，驅動等待握手、識別版本與封裝。
3. **設定**：驅動經 vendor 控制傳輸設定 MAC/FIFO/PHY，下發 PHY ramcode（n0~uc）與區域性補丁。
4. **就緒**：MAC 過濾、PHY 自動協商、EP3 上報鏈路狀態。
5. **收發**：資料經 bulk 端點 + BMU + FIFO 自動搬運，多幀聚合，offload 由硬體按描述符執行。
6. **節能**：空閒時按 LPM/EEE/ALDPS/UPS 分級斷電，事件喚醒後快速恢復。

整套設計的核心思想是：**讓硬體 BMU 和 MAC/PHY 承擔可並行的資料搬運與協議處理，讓 8051 專注排程與異常，讓主機只下發策略而非處理每個位元組**——從而在 USB 這種主機主導的匯流排上，實現高吞吐、低 CPU 佔用、可快速省電的乙太網路路接入。

---

# 第三篇　免驅模型與廠商驅動對比：工作原理與初始過程

## RTL815x 免驅模型與廠商驅動對比：工作原理與初始過程

> 本文專門釐清一個容易混淆的問題：同一顆 RTL815x，為什麼有時"插上就能用"（免驅），有時又必須裝 Realtek 驅動？這兩種模型在**協議封裝、主機可見性、能力邊界、上電初始過程**上有什麼本質區別？
> 結論全部以 r8152 v2.22.1 原始碼、核心主線 `r8153_ecm` 補丁、Realtek 官方說明與各系統實際行為為依據。

---

### 一、先釐清"免驅"的兩層含義

很多人把"不用手動裝驅動"統稱為免驅，但在工程上要區分兩種完全不同的機制：

| 概念 | 機制 | 本質 |
|---|---|---|
| **標準類免驅（真免驅）** | 裝置列舉成 USB 標準裝置類 **CDC-ECM / CDC-NCM**，作業系統自帶通用類驅動直接繫結 | 通用驅動，不認識 Realtek 私有暫存器 |
| **核心/系統內建（事實免驅）** | 系統已經把**廠商驅動 r8152** 編進核心或隨 Windows Update 分發，使用者無需手動安裝 | 仍是廠商驅動，能力完整 |

> 舉例：一臺主流 Linux（核心 5.x+）插入 RTL8153，使用者感覺"免驅"，但 `lsmod` 會看到載入的是 **r8152**（廠商驅動，只是核心自帶）；而插入某些塢站裡以 CDC-ECM 列舉的同晶片，載入的則是 **cdc_ether**（通用標準驅動）。兩者使用者體驗相同，內部路徑完全不同。

---

### 二、USB 乙太網路路主機驅動模型全景

USB 協議用"基類 / 子類 / 協議"三位元組標識裝置，主機據此選擇驅動。常見 USB 網路卡模型：

| 模型 | 介面類 / 子類 | 主機驅動（Linux 示例） | 標準化程度 | RTL815x 是否採用 |
|---|---|---|---|---|
| **CDC-ECM** | 0x02 COMM / 0x06 ETHERNET | `cdc_ether` | USB-IF 標準 | 是（千兆族，如 8153） |
| **CDC-NCM** | 0x02 COMM / 0x0D NCM | `cdc_ncm` | USB-IF 標準（ECM 升級版） | 是（2.5G+ 族，如 8156） |
| **CDC-EEM** | 0x02 / 0x0C | `cdc_eem` | USB-IF 標準 | 否 |
| **RNDIS** | 0xE0 / 0x01（微軟變種） | `rndis_host` | 微軟事實標準 | 本晶片不主用 |
| **Vendor 廠商類** | 0xFF VENDOR_SPEC | `r8152` | Realtek 私有 | 是（主力工作模式） |
| **UEFI UNDI** | 韌體期介面 | `RtkUsbUndiDxe` | UEFI/PXE 規範 | 是（網路啟動，OS 載入前） |

---

### 三、RTL815x 的雙形態設計：一顆晶片，多套 USB Configuration

#### 3.1 關鍵：模式切換靠"多設定"而非兩顆晶片

USB 裝置可以提供多個 **Configuration（bConfigurationValue）**，每個設定下有不同的介面描述符。RTL815x 利用這一機制，在同一顆晶片裡同時內建兩套"人格"：

```
                       RTL815x 單晶片
   ┌──────────────────────────────────────────────┐
   │  Configuration A（廠商設定，通常 bConfig=1）   │
   │    介面 bInterfaceClass = 0xFF (Vendor)       │──→ 主機 r8152 驅動
   │                                               │
   │  Configuration B（CDC 設定，如 bConfig=2/3）   │
   │    介面 bInterfaceClass = 0x02 (COMM)          │──→ 主機 cdc_ether /
   │    子類 = 0x06 ECM 或 0x0D NCM                │    cdc_ncm 通用驅動
   └──────────────────────────────────────────────┘
        主機透過 SET_CONFIGURATION 選擇當前人格
```

驅動裡的裝置 ID 宏清楚地為每個 PID 同時登記了三種匹配項：

```c
#define REALTEK_USB_DEVICE(vend, prod) { \
    USB_DEVICE_INTERFACE_CLASS(vend, prod, USB_CLASS_VENDOR_SPEC) }, { \
    USB_DEVICE_AND_INTERFACE_INFO(vend, prod, USB_CLASS_COMM, \
        USB_CDC_SUBCLASS_ETHERNET, USB_CDC_PROTO_NONE) }, { \
    USB_DEVICE_AND_INTERFACE_INFO(vend, prod, USB_CLASS_COMM, \
        USB_CDC_SUBCLASS_NCM, USB_CDC_PROTO_NONE) }
```

#### 3.2 控制模式的相關暫存器

| 暫存器 | 位址 | 關鍵位 | 作用 |
|---|---|---|---|
| `USB_USB_CTRL` | — | `CDC_ECM_EN` = BIT(3) | 使能 CDC-ECM 資料通路 |
| `USB_ECM_OPTION` | 0xCFEE | `BYPASS_MAC_RESET` = BIT(5) | ECM 切換時旁路 MAC 復位 |
| `USB_ECM_OP` | 0xD26B | `EN_ALL_SPEED` = BIT(0) | 全速率 ECM 使能控制 |

#### 3.3 預設列舉哪個人格由 OTP / EEPROM 決定

上電時 8051 讀取 OTP（或外部 EEPROM）裡的設定位，決定預設 SET 哪個 Configuration。OEM 可在 EEPROM 裡把產品改成預設 CDC（塢站、瘦客戶機常見），或預設 Vendor（零售網路卡常見）。

---

### 四、工作原理的本質區別

#### 4.1 免驅（CDC）模式：把複雜度留在裝置端

當裝置以 CDC 類列舉時，**晶片內 8051 韌體要"扮演"一個標準 CDC 裝置**：

- 它在內部把標準 CDC 資料端點接到 MAC/FIFO，替主機完成所有 Realtek 私有細節。
- 主機的通用驅動只按 USB-IF 標準收發，**完全看不到也無法訪問 OCP 暫存器**，不能做 PHY 私有設定、不能下發 ramcode、不能精細控制 LED/EEE/WOL。
- 主機能用到的能力，僅限於標準類描述符裡能宣告的那部分。

**兩種 CDC 的資料封裝差異：**

- **ECM**：基本是"一個 USB 傳輸承載一個乙太網路路幀"，結構簡單但短幀效率低。
- **NCM**：在標準層面定義了 **NTB（NCM Transfer Block）聚合**——多個乙太網路路幀打包進一個 NTB，內部用 NTH（NTB 頭，簽名 `NCMH`）、NDP（資料包指標表，簽名 `NCM0/NCM1`）和一組"偏移+長度"指標界定每幀。這就是標準協議自帶的"聚合"，讓 2.5G 高速鏈路在通用驅動下仍能保持高效率。

> 對照：Vendor 模式下的"聚合"是 Realtek 私有的 16KB agg_buf + 私有描述符；NCM 模式下的"聚合"是 USB 標準 NTB。**目的相同（攤薄 USB 事務開銷），但協議格式和驅動完全不同。**

#### 4.2 廠商驅動（r8152）模式：把控制權交給主機

當裝置以 Vendor 類列舉時，r8152 驅動透過 EP0 的 vendor 控制傳輸（bRequest=0x05）直接讀寫 OCP：

- 能識別晶片版本/封裝、載入 8051 區域性 patch、下發完整 PHY ramcode（n0~uc）。
- 能設定全部私有 offload（TSO/TSO6、校驗和、VLAN、SG）、EEE、WOL、流控、PHY 私有引數、溫度/RTCT 診斷。
- 資料面用私有 TX/RX 描述符 + 私有聚合，主機對晶片有完全的可觀測性和可設定性。

#### 4.3 能力邊界對比

| 能力 | CDC 免驅（通用驅動） | Vendor + r8152 |
|---|---|---|
| 基本乙太網路路收發 | ✅ | ✅ |
| 標準 NTB/私有聚合 | NCM 支援 / ECM 不支援 | ✅ 私有聚合 |
| 校驗和 offload | 受標準類支援限制 | ✅ 完整（含 IPv6） |
| TSO 大段分段 | 一般不支援 | ✅ TSO/TSO6 |
| 硬體 VLAN 插入/剝離 | 部分支援 | ✅ 完整 |
| 主機訪問 OCP/PHY 暫存器 | ❌ | ✅ |
| 下發 ramcode / 韌體 patch | ❌（裝置自治） | ✅ |
| WOL / EEE / LED 精細設定 | 受限 | ✅ |
| RTCT/TDR、溫度等診斷 | ❌ | ✅ |
| 跨平臺即插即用 | ✅ 強 | 依賴驅動是否內建 |

---

### 五、初始過程（上電到可收發）對比 —— 核心差異

#### 5.1 CDC 免驅模式初始過程

```
① 上電：8051 從晶片內 ROM 啟動，autoload 階段【自治】完成全部工作
   ├─ 讀 OTP/EEPROM 設定
   ├─ 自己載入 PHY ramcode、做模擬校準
   └─ 設定 MAC/FIFO/PHY、啟動自動協商（主機全程不參與）
② 裝置以 CDC Configuration 列舉：bInterfaceClass=0x02，子類 ECM/NCM
③ 主機通用驅動 cdc_ether / cdc_ncm 自動匹配繫結
④ 標準 SET_CONFIGURATION / SET_INTERFACE、交換 MAC 位址
⑤ 直接進入收發
```

**特點**：主機**不等待 AUTOLOAD_DONE、不載入任何韌體、不寫私有暫存器**。所有 PHY/DSP 初始化都壓在 8051 的 autoload 階段獨立完成。這要求晶片內 ROM/OTP 自帶的 ramcode 足夠完整。

#### 5.2 Vendor + r8152 模式初始過程

```
① 上電：8051 同樣從 ROM 啟動並 autoload，置 AUTOLOAD_DONE
② 裝置以 Vendor Configuration 列舉：bInterfaceClass=0xFF
③ r8152 probe：
   ├─ 校驗 bInterfaceClass == USB_CLASS_VENDOR_SPEC，否則 -ENODEV（禮讓 CDC）
   ├─ rtl_check_vendor_ok() 廠商就緒檢查
   └─ rtl8152_get_version() 讀版本，未知則 -ENODEV
④ usb_reset_device() 復位裝置
⑤ 輪詢等待 AUTOLOAD_DONE（最多 500 次 × msleep(20ms) ≈ 10s）
⑥ 按版本/封裝選擇 rtl_ops（決定描述符 v1/v2、FIFO 佈局、ramcode 序列）
⑦ 主機深度參與設定：
   ├─ 下發 8051 區域性 patch
   ├─ 經間接視窗下發 PHY ramcode（n0→n1→n2→uc2→uc）
   ├─ 設定 MAC(IDR)/RCR/RMS、FIFO、BMU、聚合、VLAN
   └─ hw_phy_cfg + set_speed 啟動 PHY/協商
⑧ 註冊 netdev、NAPI、宣告 offload features，進入收發
```

#### 5.3 初始過程差異一覽

| 對比項 | CDC 免驅 | Vendor + r8152 |
|---|---|---|
| 列舉介面類 | 0x02（COMM） | 0xFF（VENDOR） |
| 繫結的驅動 | 通用 cdc_ether/ncm | 廠商 r8152 |
| 誰做 PHY ramcode 載入 | 8051 自治 | 主機驅動下發 |
| 主機是否等 AUTOLOAD_DONE | 否 | 是（500×20ms） |
| 是否 usb_reset 後重配 | 否 | 是 |
| 主機是否寫私有暫存器 | 否 | 大量 |
| 初始化工作量位置 | 全在裝置端 | 裝置+主機協同 |
| 可客製/可診斷程度 | 低 | 高 |

---

### 六、模式如何被選擇與切換

#### 6.1 核心主線的分工：r8152 與 r8153_ecm 互斥判定

核心 5.11 引入獨立模組 **r8153_ecm**（基於 cdc_ether，帶相對 MII 函式）。兩個驅動在 probe 時都呼叫 `rtl8152_get_version()`：

- 返回**非零**（裝置可被廠商驅動識別）→ 由 **r8152 以 Vendor 模式**接管。
- 返回 **0**（未編譯 r8152，或裝置不被 r8152 支援）→ 由 **r8153_ecm 以 ECM 模式**用通用協議接管。

這保證了"能上廠商驅動就上，上不了也有通用兜底"。

#### 6.2 udev 規則強制切到 Vendor 設定

Realtek 驅動包附帶 `50-usb-realtek-net.rules`，在裝置插入時把 `bConfigurationValue` 強制改到廠商設定：

```
ENV{REALTEK_MODE1}="1"
ENV{REALTEK_MODE2}="3"
ATTR{idVendor}=="0bda", ATTR{idProduct}=="815[2,3,5,6,7,a]",
  ATTR{bConfigurationValue}!="$env{REALTEK_MODE1}",
  ATTR{bConfigurationValue}="$env{REALTEK_MODE1}"
```

#### 6.3 r8152 的"禮讓"邏輯

雖然 r8152 的 ID 表裡登記了 CDC 條目，但 probe 開頭對非 Vendor 類介面直接返回 `-ENODEV`：

```c
if (intf->cur_altsetting->desc.bInterfaceClass != USB_CLASS_VENDOR_SPEC)
    return -ENODEV;
```

即 r8152 只接管 Vendor 介面，CDC 介面主動讓給通用驅動，避免兩個驅動爭搶。

#### 6.4 真實故障案例（模式選錯的後果）

Proxmox/部分 Debian 上，RTL8156 插入後被通用 **cdc_ncm** 錯誤接管，結果只協商到 **2.5G 半雙工**、橋接/VLAN/LACP 異常。解決辦法正是放入上述 udev 規則（或手動解除安裝 cdc_ncm），讓裝置切到 Vendor 設定、由核心自帶的 r8152 接管，隨後全雙工與全部功能恢復正常——**無需另外編譯 Realtek 驅動**。這個案例直觀說明：選對驅動模型，比"能不能上網"更影響實際能力。

---

### 七、各作業系統免驅情況對照

| 系統 | 通用 CDC 免驅 | 廠商驅動情況 |
|---|---|---|
| Linux（新核心） | cdc_ether / cdc_ncm 自帶 | r8152 已入主線，多數發行版預設內建 |
| macOS | NCM 內建（`com.apple.driver.usb.cdc.ncm`）；8153 用 AppleUserECM | 舊版可裝 Realtek 包，新系統以內建為主 |
| Windows 10/11 | 部分 NCM/ECM 支援 | 經 Windows Update 自動安裝 Realtek 驅動 |
| Windows 7/8 老系統 | 8.1 起部分內建 ECM | 需手動安裝，或靠 SPI Flash 自動安裝 |
| ChromeOS | 內建 CDC 驅動 | 即插即用 |
| Android | 核心 cdc_ether 支援 | 塢站/OTG 場景走 ECM |
| UEFI/PXE | 不適用 | RtkUsbUndiDxe（UNDI）負責啟動前網路 |

---

### 八、嵌入式選型建議

1. **追求通用、封閉系統、無法裝驅動**（塢站、瘦客戶機、Android 配件、跨平臺 demo）：讓裝置預設 CDC（NCM 優先於 ECM），犧牲部分私有 offload 換最強相容性。
2. **追求滿速率、全 offload、低主機 CPU、可診斷可管理**（伺服器、軟路由、NAS、工業閘道器）：讓裝置預設 Vendor，確保系統帶 r8152（Linux 主線已足夠，一般不必再裝 Realtek 獨立包）。
3. **要避免被通用驅動誤接管**：部署 udev 規則或在裝置樹/設定裡固定 bConfigurationValue。
4. **PXE/網路啟動**：使用 RtkUsbUndiDxe，它與 OS 內驅動是兩套獨立棧，別混為一談。

---

### 九、一句話總結

**CDC 免驅是"裝置端 8051 把 Realtek 私有細節全部藏起來、對外只演一個標準網路卡"，主機用通用驅動、初始化全靠裝置自治、能力受限但相容性最強；廠商驅動是"裝置以 Vendor 類暴露全部 OCP，主機 r8152 深度參與握手、ramcode 與暫存器設定"，能力全開但依賴驅動。** 二者透過同一顆晶片的多套 USB Configuration 切換，並由 r8153_ecm 與 udev 規則負責"能廠商就廠商、否則通用兜底"的選擇。

---

# 第四篇　暫存器 / 控制介面詳細參考（速查）

## RTL815x 暫存器 / 控制介面詳細參考
> 來源：Realtek 官方 Linux 驅動 r8152 v2.22.1（195 個 OCP 暫存器、位段定義）、RTL8152/8153/8156B 資料手冊、核心主線 r8152 及社群資料。
> 屬性：**公開**=資料手冊可見；**私有**=Realtek 廠商暫存器；**隱藏**=除錯/斷點類；**常量**=非可定址暫存器。
> 注意：MAC 與 PHY 均為晶片內模組，主機統一經 EP0 vendor 控制傳輸訪問 OCP 暫存器；資料面走 bulk 端點。

### 一、主機控制介面（USB Vendor 控制傳輸）
| 欄位 | 值 | 說明 |
|---|---|---|
| bmRequestType | 0xC0 / 0x40 | 控制傳輸方向：0xC0=裝置→主機(讀)，0x40=主機→裝置(寫)，vendor 型別 |
| bRequest | 0x05 | Realtek 暫存器訪問請求碼（GET/SET_REGS 均為 0x05） |
| wValue | 暫存器位址 | 16 位 OCP 暫存器位址，必須 4 位元組對齊 |
| wIndex 高位元組 | MCU_TYPE | 0x0100=PLA(乙太網路路域)，0x0000=USB 域，選擇目標位址空間 |
| wIndex 低位元組 | byte_en | 位元組使能，掩碼選擇本次訪問的有效位元組 |
| 資料階段 | data buffer | 讀/寫資料；單次分塊上限：讀 64 位元組、寫 512 位元組 |
| BYTE_EN_DWORD | 0xFF | 整 32 位（4 位元組全使能） |
| BYTE_EN_WORD | 0x33 | 兩個 16 位 word 使能 |
| BYTE_EN_BYTE | 0x11 | 單位元組使能 |
| BYTE_EN_SIX_BYTES | 0x3F | 6 位元組（MAC 位址訪問） |
| MCU_TYPE_PLA | 0x0100 | PLA/乙太網路路 OCP 從位址空間 |
| MCU_TYPE_USB | 0x0000 | USB OCP 從位址空間 |

#### USB 端點
| 端點 | 型別 | 方向 | 用途 |
|---|---|---|---|
| EP0 | Control | 雙向 | 列舉 + OCP 暫存器讀寫 |
| EP1 | Bulk-IN | 裝置→主機 | 乙太網路路資料接收，最大包 1024 位元組 |
| EP2 | Bulk-OUT | 主機→裝置 | 乙太網路路資料傳送 |
| EP3 | Interrupt-IN | 裝置→主機 | 狀態：鏈路/ALDPS/EEE/速率/雙工/流控 |

### 二、OCP 暫存器詳細表（按功能分組）

#### G1 啟動與帶外(OOB)握手（4 項）
| 位址 | 域 | 暫存器 | 寬度 | 屬性 | 功能描述 | 位段定義 |
|---|---|---|---|---|---|---|
| 0xD38A | PLA(乙太網路路) | PLA_SUSPEND_FLAG | — | 私有 | 掛起標誌。LINK_CHG_EVENT 鏈路變化事件。 | LINK_CHG_EVENT = BIT(0) |
| 0xD38C | PLA(乙太網路路) | PLA_INDICATE_FALG | — | 私有 | 狀態指示標誌。UPCOMING_RUNTIME_D3 即將進入 D3；PREBOOT_OPTION 預啟動選項。 | UPCOMING_RUNTIME_D3 = BIT(0)<br>PREBOOT_OPTION = BIT(1) |
| 0xE004 | PLA(乙太網路路) | PLA_BOOT_CTRL | word | 公開 | 啟動控制。AUTOLOAD_DONE 指示晶片內韌體/設定自動載入完成。 | AUTOLOAD_DONE = 0x0002 |
| 0xE84F | PLA(乙太網路路) | PLA_OOB_CTRL | byte | 私有 | 帶外(Out-Of-Band)控制。NOW_IS_OOB 當前帶外；LINK_LIST_READY 連結串列就緒；DIS_MCU_CLROOB；TX/RXFIFO_EMPTY 空標誌。 | NOW_IS_OOB = 0x80<br>TXFIFO_EMPTY = 0x20<br>RXFIFO_EMPTY = 0x10<br>LINK_LIST_READY = 0x02<br>DIS_MCU_CLROOB = 0x01<br>FIFO_EMPTY = (TXFIFO_EMPTY / RXFIFO_EMPTY) |

#### G2 MAC 核心暫存器（20 項）
| 位址 | 域 | 暫存器 | 寬度 | 屬性 | 功能描述 | 位段定義 |
|---|---|---|---|---|---|---|
| 0xC000 | PLA(乙太網路路) | PLA_IDR | — | 公開 | Individual/MAC 位址暫存器(6 位元組)，當前生效的 MAC 位址，可讀寫。 | — |
| 0xC010 | PLA(乙太網路路) | PLA_RCR | dword | 公開 | 接收設定暫存器。AAP 接收所有實體位址；APM 物理多播；AM 多播；AB 廣播；SLOT_EN 使能時隙。 | RCR_AAP = 0x00000001<br>RCR_APM = 0x00000002<br>RCR_AM = 0x00000004<br>RCR_AB = 0x00000008<br>RCR_ACPT_ALL = (RCR_AAP / RCR_APM / RCR_AM / RCR_AB)<br>SLOT_EN = BIT(11) |
| 0xC012 | PLA(乙太網路路) | PLA_RCR1 | — | 私有 | 接收設定擴充1。INNER_VLAN/OUTER_VLAN 控制內/外層 VLAN 過濾。 | OUTER_VLAN = BIT(7)<br>INNER_VLAN = BIT(6) |
| 0xC016 | PLA(乙太網路路) | PLA_RMS | word | 公開 | 接收最大幀長度(Rx Max Size)，限制單幀最大位元組數。 | — |
| 0xC0B0 | PLA(乙太網路路) | PLA_DMY_REG0 | — | 私有 | 啞/功能暫存器0。ECM_ALDPS 控制 ECM 模式自動鏈路下降節能。 | ECM_ALDPS = 0x0002 |
| 0xC0B4 | PLA(乙太網路路) | PLA_FMC | — | 私有 | 多播過濾控制。FCR_MCU_EN 使能多播過濾/MCU 控制。 | FMC_FCR_MCU_EN = 0x0001 |
| 0xCD00 | PLA(乙太網路路) | PLA_MAR | — | 公開 | 多播位址雜湊表暫存器組，按 CRC 雜湊過濾組播位址。 | — |
| 0xD000 | PLA(乙太網路路) | PLA_BACKUP | — | 公開 | 出廠預設 MAC 備份暫存器，儲存 OTP/EEPROM 自動載入的硬體預設位址；IDR 丟失時可從此恢復。 | — |
| 0xE800 | PLA(乙太網路路) | PLA_RSTTALLY | — | 私有 | 統計計數器復位。TALLY_RESET 清零 tally。 | TALLY_RESET = 0x0001 |
| 0xE813 | PLA(乙太網路路) | PLA_CR | byte | 公開 | 命令暫存器。CR_RST 復位；CR_RE 接收使能；CR_TE 傳送使能。 | CR_RST = 0x10<br>CR_RE = 0x08<br>CR_TE = 0x04 |
| 0xE81C | PLA(乙太網路路) | PLA_CRWECR | byte | 私有 | 設定寫使能/CR 寫控制。CRWECR_CONFIG 允許設定；CRWECR_NORAML 普通模式。 | CRWECR_NORAML = 0x00<br>CRWECR_CONFIG = 0xc0 |
| 0xE81E | PLA(乙太網路路) | PLA_CONFIG12 | — | 私有 | MAC 設定暫存器1/2（速度、雙工、鏈路等基礎設定）。 | — |
| 0xE820 | PLA(乙太網路路) | PLA_CONFIG34 | word | 私有 | MAC 設定暫存器3/4。LINK_ON_WAKE_EN/LINK_OFF_WAKE_EN 鏈路上下喚醒使能。 | LINK_ON_WAKE_EN = 0x0010<br>LINK_OFF_WAKE_EN = 0x0008 |
| 0xE822 | PLA(乙太網路路) | PLA_CONFIG5 | word | 私有 | MAC 設定暫存器5。BWF/MWF/UWF_EN 廣播/多播/單播喚醒幀；SPI_EN 使能 SPI；LAN_WAKE_EN 區域網喚醒。 | BWF_EN = 0x0040<br>MWF_EN = 0x0020<br>UWF_EN = 0x0010<br>SPI_EN = BIT(3)<br>LAN_WAKE_EN = 0x0002 |
| 0xE854 | PLA(乙太網路路) | PLA_CPCR | — | 私有 | C+ 命令暫存器。FLOW_CTRL_EN 使能流控；CPCR_RX_VLAN 接收 VLAN 處理。 | FLOW_CTRL_EN = BIT(0)<br>CPCR_RX_VLAN = 0x0040 |
| 0xE858 | PLA(乙太網路路) | PLA_MISC_0 | — | 私有 | MAC 雜項控制0。 | — |
| 0xE85A | PLA(乙太網路路) | PLA_MISC_1 | — | 私有 | MAC 雜項控制1。RXDY_GATED_EN 使能接收就緒時脈門控。 | RXDY_GATED_EN = 0x0008 |
| 0xE890 | PLA(乙太網路路) | PLA_TALLYCNT | — | 私有 | 網路統計計數器組（收發 OK/錯誤/廣播/多播等）。 | — |
| 0xE90A | PLA(乙太網路路) | PLA_CONFIG6 | — | 私有 | MAC 設定暫存器6。LANWAKE_CLR_EN 控制喚醒清除。 | LANWAKE_CLR_EN = BIT(0) |
| 0xE952 | PLA(乙太網路路) | PLA_USB_CFG | — | 私有 | MAC/USB 設定。EN_G_LIP/EN_XG_LIP 使能 5G/10G 低功耗空閒(LIP)。 | EN_XG_LIP = BIT(1)<br>EN_G_LIP = BIT(2) |

#### G3 收發 FIFO 控制（11 項）
| 位址 | 域 | 暫存器 | 寬度 | 屬性 | 功能描述 | 位段定義 |
|---|---|---|---|---|---|---|
| 0xC0A0 | PLA(乙太網路路) | PLA_RXFIFO_CTRL0 | byte/dword | 私有 | 接收 FIFO 控制0，設定閾值1（NORMAL/OOB 兩種閾值）。 | RXFIFO_THR1_NORMAL = 0x00080002<br>RXFIFO_THR1_OOB = 0x01800003 |
| 0xC0A2 | PLA(乙太網路路) | PLA_RXFIFO_FULL | byte/word | 私有 | 接收 FIFO 滿閾值，RXFIFO_FULL_MASK 設定滿水位。 | RXFIFO_FULL_MASK = 0xfff |
| 0xC0A4 | PLA(乙太網路路) | PLA_RXFIFO_CTRL1 | dword/word | 私有 | 接收 FIFO 控制1，閾值2（FULL/HIGH/OOB/NORMAL）。 | RXFIFO_THR2_FULL = 0x00000060<br>RXFIFO_THR2_HIGH = 0x00000038<br>RXFIFO_THR2_OOB = 0x0000004a<br>RXFIFO_THR2_NORMAL = 0x00a0 |
| 0xC0A6 | PLA(乙太網路路) | PLA_RX_FIFO_FULL | word | 私有 | 接收 FIFO 滿狀態/閾值暫存器。 | — |
| 0xC0A8 | PLA(乙太網路路) | PLA_RXFIFO_CTRL2 | dword/word | 私有 | 接收 FIFO 控制2，閾值3（多檔水位）。 | RXFIFO_THR3_FULL = 0x00000078<br>RXFIFO_THR3_HIGH = 0x00000048<br>RXFIFO_THR3_OOB = 0x0000005a<br>RXFIFO_THR3_NORMAL = 0x0110 |
| 0xC0AA | PLA(乙太網路路) | PLA_RX_FIFO_EMPTY | word | 私有 | 接收 FIFO 空閾值/狀態暫存器。 | — |
| 0xE610 | PLA(乙太網路路) | PLA_TCR0 | word | 公開 | 傳送設定暫存器0。TCR0_TX_EMPTY 傳送空；TCR0_AUTO_FIFO 自動 FIFO 管理。 | TCR0_TX_EMPTY = 0x0800<br>TCR0_AUTO_FIFO = 0x0080 |
| 0xE612 | PLA(乙太網路路) | PLA_TCR1 | — | 私有 | 傳送設定暫存器1。VERSION_MASK 取版本；IFG_MASK 設定幀間間隔(96/144ns)。 | VERSION_MASK = 0x7cf0<br>IFG_MASK = (BIT(3) / BIT(9) / BIT(8))<br>IFG_144NS = BIT(9)<br>IFG_96NS = (BIT(9) / BIT(8)) |
| 0xE615 | PLA(乙太網路路) | PLA_MTPS | byte | 私有 | 傳送多包/介質選擇。MTPS_JUMBO/DEFAULT 設定 jumbo 與預設的 FIFO 包閾值。 | MTPS_JUMBO = (12 * 1024 / 64)<br>MTPS_DEFAULT = (6 * 1024 / 64) |
| 0xE618 | PLA(乙太網路路) | PLA_TXFIFO_CTRL | dword/word | 私有 | 傳送 FIFO 控制，設定傳送閾值（NORMAL/NORMAL2）。 | TXFIFO_THR_NORMAL = 0x00400008<br>TXFIFO_THR_NORMAL2 = 0x01000008 |
| 0xE61A | PLA(乙太網路路) | PLA_TXFIFO_FULL | word | 私有 | 傳送 FIFO 滿閾值/狀態暫存器。 | — |

#### G4 PHY 訪問與狀態（MDIO / 間接 / tgphy）（27 項）
| 位址 | 域 | 暫存器 | 寬度 | 屬性 | 功能描述 | 位段定義 |
|---|---|---|---|---|---|---|
| 0xA400 | SRAM/間接 | OCP_BASE_MII | — | 私有 | 標準 MII/MDIO 暫存器組的 OCP 對映基址(0xA400)。Clause22 暫存器按 reg*2 偏移訪問。 | — |
| 0xA420 | SRAM/間接 | OCP_PHY_STATUS | — | 私有 | PHY 全域性狀態機。PHY_STAT_MASK 取狀態：EXT_INIT(擴充初始化)、LAN_ON(鏈路正常)、PWRDN(斷電)等。 | PHY_STAT_MASK = 0x0007<br>PHY_STAT_EXT_INIT = 2<br>PHY_STAT_LAN_ON = 3<br>PHY_STAT_PWRDN = 5 |
| 0xA424 | SRAM/間接 | OCP_INTR_EN | — | 私有 | PHY 中斷使能。INTR_SPEED_FORCE 強制速度相關中斷。 | INTR_SPEED_FORCE = BIT(3) |
| 0xA42C | SRAM/間接 | OCP_NCTL_CFG | — | 私有 | NIC/模擬控制設定。PGA_RETURN_EN 使能可程式設計增益放大器返回路徑。 | PGA_RETURN_EN = BIT(1) |
| 0xA436 | SRAM/間接 | OCP_SRAM_ADDR | — | 私有 | PHY SRAM 間接訪問位址暫存器。 | — |
| 0xA438 | SRAM/間接 | OCP_SRAM_DATA | — | 私有 | PHY SRAM 間接訪問資料暫存器，配合 addr 讀寫 PHY 內部 SRAM。 | — |
| 0xA5D4 | SRAM/間接 | OCP_10GBT_CTRL | — | 私有 | 多速率/10G BASE-T 控制。RTL_ADV2_5G_F_R 通告 2.5G 能力。 | RTL_ADV2_5G_F_R = BIT(5) |
| 0xA5D6 | SRAM/間接 | OCP_10GBT_STAT | — | 私有 | 多速率/10G BASE-T 狀態暫存器。 | — |
| 0xA708 | SRAM/間接 | OCP_PHY_STATE | — | 私有 | PHY 狀態。TXDIS_STATE 傳送禁止狀態；ABD_STATE 模擬/偏置狀態。 | TXDIS_STATE = 0x01<br>ABD_STATE = 0x02 |
| 0xB800 | SRAM/間接 | OCP_PHY_PATCH_STAT | — | 私有 | PHY 補丁狀態。PATCH_READY 表示 ramcode 補丁就緒。 | PATCH_READY = BIT(6) |
| 0xB820 | SRAM/間接 | OCP_PHY_PATCH_CMD | — | 私有 | PHY 補丁命令。PATCH_REQUEST 請求載入/執行 ramcode。 | PATCH_REQUEST = BIT(4) |
| 0xB82E | SRAM/間接 | OCP_PHY_LOCK | — | 私有 | PHY 補丁鎖。PATCH_LOCK 鎖定補丁載入狀態。 | PATCH_LOCK = BIT(0) |
| 0xB87C | SRAM/間接 | OCP_SRAM2_ADDR | — | 私有 | 第二組 PHY SRAM 間接訪問位址。 | — |
| 0xB87E | SRAM/間接 | OCP_SRAM2_DATA | — | 私有 | 第二組 PHY SRAM 間接訪問資料。 | — |
| 0xD284 | USB | USB_GPHY_CTRL | word | 私有 | GPHY 控制。GPHY_PATCH_DONE 補丁完成；BYPASS_FLASH 旁路 Flash；BACKUP_RESTRORE 備份恢復。 | GPHY_PATCH_DONE = BIT(2)<br>BYPASS_FLASH = BIT(5)<br>BACKUP_RESTRORE = BIT(6) |
| 0xD398 | PLA(乙太網路路) | PLA_EXTRA_STATUS | word | 私有 | 額外狀態。CUR_LINK_OK 鏈路正常；LINK_CHANGE_FLAG 鏈路變化；U3P3_CHECK_EN；POLL_LINK_CHG。 | CUR_LINK_OK = BIT(15)<br>U3P3_CHECK_EN = BIT(7)<br>LINK_CHANGE_FLAG = BIT(8)<br>POLL_LINK_CHG = BIT(0) |
| 0xD3AE | PLA(乙太網路路) | PLA_GPHY_CTRL | word | 私有 | GPHY 控制。GPHY_FLASH 指示外部 SPI Flash 存在。 | GPHY_FLASH = BIT(1) |
| 0xD630 | USB | USB_TGPHY_ADDR | word | 私有 | 2.5G/高速 PHY(tgphy)間接訪問位址。 | — |
| 0xD632 | USB | USB_TGPHY_DATA | word | 私有 | tgphy 間接訪問資料。 | — |
| 0xD634 | USB | USB_TGPHY_CMD | word | 私有 | tgphy 訪問命令。TGPHY_CMD_BUSY/WR 忙與寫控制。 | TGPHY_CMD_BUSY = BIT(0)<br>TGPHY_CMD_WR = BIT(1) |
| 0xDC48 | PLA(乙太網路路) | PLA_PKG_DET | — | 私有 | 封裝檢測。PKG_MASK 取封裝標識（如區分 QFN68/QFN100）。 | PKG_MASK = 0x1e |
| 0xDC6A | PLA(乙太網路路) | PLA_POL_GPIO_CTRL | word | 私有 | GPIO/PHY 補丁控制。POL_GPHY_PATCH 觸發 PHY 補丁；DACK_DET_EN 應答檢測。 | DACK_DET_EN = BIT(15)<br>POL_GPHY_PATCH = BIT(4) |
| 0xDE00 | PLA(乙太網路路) | PLA_PHYAR | — | 公開 | PHY 訪問暫存器(MDIO)，寫 PHYAR_FLAG 觸發，對內部 PHY 執行 Clause22 暫存器讀寫。 | PHYAR_FLAG = 0x80000000 |
| 0xE022 | PLA(乙太網路路) | PLA_GPHY_INTR_IMR | word | 私有 | GPHY 中斷遮蔽。GPHY_STS_MSK 狀態遮蔽；SPEED_DOWN_MSK 降速；SPDWN_RXDV_MSK/SPDWN_LINKCHG_MSK 接收就緒與鏈路變化遮蔽。 | GPHY_STS_MSK = 0x0001<br>SPEED_DOWN_MSK = 0x0002<br>SPDWN_RXDV_MSK = 0x0004<br>SPDWN_LINKCHG_MSK = 0x0008 |
| 0xE86C | PLA(乙太網路路) | PLA_OCP_GPHY_BASE | word | 私有 | GPHY 私有暫存器間接訪問的頁基址選擇，配合 0xB000 視窗訪問廠商 PHY 擴充暫存器。 | — |
| 0xE8DE | PLA(乙太網路路) | PLA_SFF_STS_7 | — | 私有 | 特殊功能狀態。RE_INIT_LL 重新初始化鏈路；MCU_BORW_EN MCU 緩衝/讀寫使能。 | RE_INIT_LL = 0x8000<br>MCU_BORW_EN = 0x4000 |
| 0xE908 | PLA(乙太網路路) | PLA_PHYSTATUS | word | 公開 | PHY 狀態暫存器，反映鏈路、速度、雙工、收發狀態等。 | — |

#### G5 電源、時脈與電源域（14 項）
| 位址 | 域 | 暫存器 | 寬度 | 屬性 | 功能描述 | 位段定義 |
|---|---|---|---|---|---|---|
| 0xA430 | SRAM/間接 | OCP_POWER_CFG | — | 私有 | PHY 電源設定。EN_ALDPS 使能自動鏈路下降節能；EN_10M_PLLOFF 允許 10M 關 PLL；EEE_CLKDIV_EN 使能 EEE 時脈分頻。 | EEE_CLKDIV_EN = 0x8000<br>EN_ALDPS = 0x0004<br>EN_10M_PLLOFF = 0x0001 |
| 0xA442 | SRAM/間接 | OCP_DOWN_SPEED | — | 私有 | 降速/時脈設定。EN_EEE_* 控制各速率 EEE；EN_10M_CLKDIV 使能 10M 時脈分頻；EN_10M_BGOFF 關閉 10M 帶隙以省電。 | EN_EEE_CMODE = BIT(14)<br>EN_EEE_1000 = BIT(13)<br>EN_EEE_100 = BIT(12)<br>EN_10M_CLKDIV = BIT(11)<br>EN_10M_BGOFF = 0x0080 |
| 0xC416 | SRAM/間接 | OCP_SYSCLK_CFG | — | 私有 | 系統時脈設定，控制系統時脈分頻/門控。 | — |
| 0xD800 | USB | USB_UPS_CTRL | — | 私有 | USB 節能(UPS)控制。POWER_CUT 使能電源切斷。 | POWER_CUT = 0x0100 |
| 0xD80A | USB | USB_POWER_CUT | — | 私有 | 電源切斷控制。PWR_EN 電源使能；PHASE2_EN 第二階段；UPS_EN/USP_PREWAKE 節能與預喚醒。 | PWR_EN = 0x0001<br>PHASE2_EN = 0x0008<br>UPS_EN = BIT(4)<br>USP_PREWAKE = BIT(5) |
| 0xD81A | USB | USB_MISC_0 | word | 私有 | 雜項0。PCUT_STATUS 電源切斷狀態；AD_MASK 模擬/斷電掩碼。 | PCUT_STATUS = 0x0001<br>AD_MASK = 0xfee0 |
| 0xD81F | USB | USB_MISC_1 | byte | 私有 | 雜項1。BD_MASK/BND_MASK/BL_MASK 各類斷電/繫結/空白掩碼。 | BD_MASK = BIT(0)<br>BND_MASK = BIT(2)<br>BL_MASK = BIT(3) |
| 0xD842 | USB | USB_UPS_CFG | word | 私有 | UPS 設定。SAW_CNT_1MS_MASK 1ms 計數；MID_REVERSE MDI 反轉控制。 | SAW_CNT_1MS_MASK = 0x0fff<br>MID_REVERSE = BIT(5) |
| 0xD848 | USB | USB_UPS_FLAGS | dword | 私有 | UPS 標誌集，集中使能：調諧、時脈分頻、ALDPS、各速率 EEE、Green、流控等（19 個標誌位）。 | UPS_FLAGS_R_TUNE = BIT(0)<br>UPS_FLAGS_EN_10M_CKDIV = BIT(1)<br>UPS_FLAGS_250M_CKDIV = BIT(2)<br>UPS_FLAGS_EN_ALDPS = BIT(3)<br>UPS_FLAGS_CTAP_SHORT_DIS = BIT(4)<br>UPS_FLAGS_EN_100M_EEE = BIT(9)<br>UPS_FLAGS_EN_1000M_EEE = BIT(10)<br>UPS_FLAGS_EN_2500M_EEE = BIT(11)<br>UPS_FLAGS_EN_5000M_EEE = BIT(12)<br>UPS_FLAGS_EN_10G_EEE = BIT(13)<br>UPS_FLAGS_SPEED_MASK = (0xf << 16)<br>UPS_FLAGS_EN_EEE = BIT(20)<br>UPS_FLAGS_EN_500M_EEE = BIT(21)<br>UPS_FLAGS_EN_EEE_CKDIV = BIT(22)<br>UPS_FLAGS_EEE_PLLOFF_100 = BIT(23)<br>UPS_FLAGS_EEE_PLLOFF_GIGA = BIT(24)<br>UPS_FLAGS_EEE_CMOD_LV_EN = BIT(25)<br>UPS_FLAGS_EN_GREEN = BIT(26)<br>UPS_FLAGS_EN_FLOW_CTR = BIT(27) |
| 0xE0C0 | PLA(乙太網路路) | PLA_MAC_PWR_CTRL | word | 私有 | MAC 電源控制1。D3_CLK_GATED_EN D3 時脈門控；MCU_CLK_RATIO 設定 MCU 時脈比例；ALDPS_SPDWN_RATIO 節能降速比例。 | D3_CLK_GATED_EN = 0x00004000<br>MCU_CLK_RATIO = 0x07010f07<br>MCU_CLK_RATIO_MASK = 0x0f0f0f0f<br>ALDPS_SPDWN_RATIO = 0x0f87 |
| 0xE0CA | PLA(乙太網路路) | PLA_MAC_PWR_CTRL2 | — | 私有 | MAC 電源控制2。MAC_CLK_SPDWN_EN MAC 時脈降速；EEE_SPDWN_RATIO EEE 降速比例。 | EEE_SPDWN_RATIO = 0x8007<br>MAC_CLK_SPDWN_EN = BIT(15)<br>EEE_SPDWN_RATIO_MASK = 0xff |
| 0xE0CC | PLA(乙太網路路) | PLA_MAC_PWR_CTRL3 | — | 私有 | MAC 電源控制3。各事件時脈降速使能：L1/U1U2/SUSPEND/PKT_AVAIL/MCU。 | PLA_MCU_SPDWN_EN = BIT(14)<br>PKT_AVAIL_SPDWN_EN = 0x0100<br>SUSPEND_SPDWN_EN = 0x0004<br>U1U2_SPDWN_EN = 0x0002<br>L1_SPDWN_EN = 0x0001 |
| 0xE0CE | PLA(乙太網路路) | PLA_MAC_PWR_CTRL4 | — | 私有 | MAC 電源控制4。多檔時脈/電源降速：EEE、TP1000/500/100、IDLE、RXDV、PWRSAVE、TX10M 空閒。 | PWRSAVE_SPDWN_EN = 0x1000<br>RXDV_SPDWN_EN = 0x0800<br>TX10MIDLE_EN = 0x0100<br>IDLE_SPDWN_EN = BIT(6)<br>TP100_SPDWN_EN = 0x0020<br>TP500_SPDWN_EN = 0x0010<br>TP1000_SPDWN_EN = 0x0008<br>EEE_SPDWN_EN = 0x0001 |
| 0xE84C | PLA(乙太網路路) | PLA_PHY_PWR | — | 私有 | PHY 電源控制。TX_10M_IDLE_EN 10M 空閒節能；PFM_PWM_SWITCH 電源模式切換；TEST_IO_OFF 測試關斷。 | TX_10M_IDLE_EN = 0x0080<br>PFM_PWM_SWITCH = 0x0040<br>TEST_IO_OFF = BIT(4) |

#### G6 USB 鏈路低功耗(LPM)與看門狗（10 項）
| 位址 | 域 | 暫存器 | 寬度 | 屬性 | 功能描述 | 位段定義 |
|---|---|---|---|---|---|---|
| 0xB45E | USB | USB_L1_CTRL | — | 私有 | USB2.0 L1 鏈路電源管理控制。 | — |
| 0xCFD8 | USB | USB_LPM_CONFIG | — | 私有 | USB 鏈路電源設定。LPM_U1U2_EN 使能 U1/U2 低功耗。 | LPM_U1U2_EN = BIT(0) |
| 0xCFFF | USB | USB_MISC_2 | — | 私有 | 雜項2。UPS_NO_UPS 禁用 UPS；UPS_FORCE_PWR_DOWN 強制斷電。 | UPS_NO_UPS = BIT(7)<br>UPS_FORCE_PWR_DOWN = BIT(0) |
| 0xD32A | USB | USB_SPEED_OPTION | word | 私有 | 速度/斷電選項。RG_PWRDN_EN 使能斷電；ALL_SPEED_OFF 關閉所有速率。 | RG_PWRDN_EN = BIT(8)<br>ALL_SPEED_OFF = BIT(9) |
| 0xD41A | USB | USB_LPM_CTRL | byte | 私有 | USB LPM 控制。LPM_TIMER 選擇 500us/1ms/500ms 定時；FIFO_EMPTY_1FB；ROK_EXIT_LPM 接收就緒即退出。 | FIFO_EMPTY_1FB = 0x30<br>LPM_TIMER_MASK = 0x0c<br>LPM_TIMER_500MS = 0x04<br>LPM_TIMER_1MS = 0x08<br>LPM_TIMER_500US = 0x0c<br>ROK_EXIT_LPM = 0x02 |
| 0xD432 | USB | USB_PM_CTRL_STATUS | — | 私有 | 電源管理控制/狀態。RESUME_INDICATE 恢復指示。 | RESUME_INDICATE = 0x0001 |
| 0xD4DA | USB | USB_U1U2_TIMER | word | 私有 | U1/U2 低功耗定時器。 | — |
| 0xE404 | USB | USB_WDT1_CTRL | byte | 私有 | 看門狗定時器1 控制。WTD1_EN 使能，用於鏈路/掛起超時監控。 | WTD1_EN = BIT(0) |
| 0xE428 | PLA(乙太網路路) | PLA_WDT6_CTRL | word | 私有 | 看門狗定時器6 控制。WDT6_SET_MODE 設定工作模式。 | WDT6_SET_MODE = 0x0010 |
| 0xE43C | USB | USB_WDT11_CTRL | — | 私有 | 看門狗定時器11 控制。TIMER11_EN 使能。 | TIMER11_EN = 0x0001 |

#### G7 喚醒 / WOL / 遠端喚醒（7 項）
| 位址 | 域 | 暫存器 | 寬度 | 屬性 | 功能描述 | 位段定義 |
|---|---|---|---|---|---|---|
| 0xC0B6 | PLA(乙太網路路) | PLA_CFG_WOL | word | 公開 | WOL 設定。MAGIC_EN 使能 Magic Packet 喚醒。 | MAGIC_EN = 0x0001 |
| 0xC0BC | PLA(乙太網路路) | PLA_TEREDO_CFG | byte | 私有 | Teredo 隧道設定。TEREDO_SEL 選擇；WAKE_MASK/RS_EVENT_MASK 喚醒與事件；OOB_TEREDO_EN 帶外使能。 | TEREDO_SEL = 0x8000<br>TEREDO_WAKE_MASK = 0x7f00<br>TEREDO_RS_EVENT_MASK = 0x00fe<br>OOB_TEREDO_EN = 0x0001 |
| 0xC0C4 | PLA(乙太網路路) | PLA_TEREDO_WAKE_BASE | word | 私有 | Teredo 喚醒基址暫存器。 | — |
| 0xD2CC | PLA(乙太網路路) | PLA_TEREDO_TIMER | dword | 私有 | Teredo 定時器。 | — |
| 0xD2E8 | PLA(乙太網路路) | PLA_REALWOW_TIMER | word | 私有 | RealWoW 遠端喚醒定時器（NAT 穿透保活/喚醒）。 | — |
| 0xE007 | PLA(乙太網路路) | PLA_LWAKE_CTRL_REG | — | 私有 | LAN 喚醒腳位控制。LANWAKE_PIN 設定 LANWAKEB 輸出。 | LANWAKE_PIN = BIT(7) |
| 0xE080 | PLA(乙太網路路) | PLA_EEEP_CR | — | 私有 | EEPROM/喚醒控制。EEEP_CR_EEEP_TX 傳送相關 EEPROM 控制。 | EEEP_CR_EEEP_TX = 0x0002 |

#### G8 EEE 節能乙太網路路（12 項）
| 位址 | 域 | 暫存器 | 寬度 | 屬性 | 功能描述 | 位段定義 |
|---|---|---|---|---|---|---|
| 0xA41A | SRAM/間接 | OCP_EEE_AR | — | 私有 | EEE 間接訪問暫存器。FUN_ADDR 選擇位址、FUN_DATA 選擇資料視窗，用於 EEE 子暫存器間接讀寫。 | FUN_ADDR = 0x0000<br>FUN_DATA = 0x4000 |
| 0xA41C | SRAM/間接 | OCP_EEE_DATA | — | 私有 | EEE 間接訪問資料暫存器，配合 OCP_EEE_AR 讀寫 EEE 引數。 | — |
| 0xA432 | SRAM/間接 | OCP_EEE_CFG | — | 私有 | EEE 設定。EEE10_EN 使能 10M EEE；CTAP_SHORT_EN 使能線纜抽頭/短距檢測。 | CTAP_SHORT_EN = 0x0040<br>EEE10_EN = 0x0010 |
| 0xA5C4 | SRAM/間接 | OCP_EEE_ABLE | — | 私有 | 本端 EEE 能力暫存器（支援的速率能力）。 | — |
| 0xA5D0 | SRAM/間接 | OCP_EEE_ADV | — | 私有 | EEE 通告(advertise)暫存器，自協商時通告 EEE 能力。 | — |
| 0xA5D2 | SRAM/間接 | OCP_EEE_LPABLE | — | 私有 | 鏈路夥伴 EEE 能力(link partner ability)暫存器。 | — |
| 0xA6D0 | SRAM/間接 | OCP_EEE_LPABLE2 | — | 私有 | 第二組鏈路夥伴 EEE 能力（高速率頁）。 | — |
| 0xA6D4 | SRAM/間接 | OCP_EEE_ADV2 | — | 私有 | 第二組 EEE 通告（高速率頁）。 | — |
| 0xA6EC | SRAM/間接 | OCP_EEE_ABLE2 | — | 私有 | 第二組本端 EEE 能力（高速率頁）。 | — |
| 0xE040 | PLA(乙太網路路) | PLA_EEE_CR | — | 公開 | EEE 控制。EEE_RX_EN/EEE_TX_EN 使能接收/傳送節能。 | EEE_RX_EN = 0x0001<br>EEE_TX_EN = 0x0002 |
| 0xE04C | PLA(乙太網路路) | PLA_EEE_TXTWSYS | word | 私有 | EEE TWSI/系統傳送定時器。 | — |
| 0xE058 | PLA(乙太網路路) | PLA_EEE_TXTWSYS_2P5G | word | 私有 | 2.5G 速率 EEE 傳送定時器。 | — |

#### G9 USB/模擬 PHY、AFE 與 ADC（14 項）
| 位址 | 域 | 暫存器 | 寬度 | 屬性 | 功能描述 | 位段定義 |
|---|---|---|---|---|---|---|
| 0xB41E | USB | USB_USB2PHY | — | 私有 | USB2.0 PHY 控制。USB2PHY_SUSPEND 掛起 PHY；USB2PHY_L1 進入 L1 低功耗。 | USB2PHY_SUSPEND = 0x0001<br>USB2PHY_L1 = 0x0002 |
| 0xB426 | USB | USB_SSPHYLINK1 | — | 私有 | SuperSpeed PHY 鏈路控制1。DELAY_PHY_PWR_CHG 延遲 PHY 電源切換以穩定。 | DELAY_PHY_PWR_CHG = BIT(1) |
| 0xB428 | USB | USB_SSPHYLINK2 | word | 私有 | SuperSpeed PHY 鏈路控制2。pwd_dn_scale_mask 設定斷電/下電比例引數。 | pwd_dn_scale_mask = 0x3ffe |
| 0xB460 | USB | USB_U2P3_CTRL | — | 私有 | USB2-PHY3/U2P3 電源控制。U2P3_ENABLE 使能該電源域；RX_DETECT8 接收器檢測。 | U2P3_ENABLE = 0x0001<br>RX_DETECT8 = BIT(3) |
| 0xB808 | USB | USB_DEV_STAT | — | 公開 | USB 裝置連線狀態。STAT_SPEED_MASK 取當前 USB 速率：HIGH(高速)、FULL(全速)等。 | STAT_SPEED_MASK = 0x0006<br>STAT_SPEED_HIGH = 0x0000<br>STAT_SPEED_FULL = 0x0002 |
| 0xBC06 | SRAM/間接 | OCP_ADC_CFG | — | 私有 | ADC 模擬前端設定。ADC_EN 使能模數轉換；CKADSEL_L 時脈/ADC 選擇；EN_EMI_L 降低 EMI。 | CKADSEL_L = 0x0100<br>ADC_EN = 0x0080<br>EN_EMI_L = 0x0040 |
| 0xBCFC | SRAM/間接 | OCP_ADC_IOFFSET | — | 私有 | ADC 電流偏置偏移校準暫存器。 | — |
| 0xD388 | PLA(乙太網路路) | PLA_UPHY_TIMER | word | 私有 | USB PHY 定時器。 | — |
| 0xD406 | USB | USB_USB_CTRL | — | 私有 | USB 控制。CDC_ECM_EN 使能 ECM；RX_AGG_DISABLE 禁聚合；RX_ZERO_EN；RX_HDR32_EN 32 位頭；RX_END_TRANSFER_EN 結束傳輸。 | CDC_ECM_EN = BIT(3)<br>RX_AGG_DISABLE = 0x0010<br>RX_ZERO_EN = 0x0080<br>RX_HDR32_EN = BIT(10)<br>RX_END_TRANSFER_EN = BIT(11) |
| 0xD408 | USB | USB_PHY_CTRL | — | 私有 | USB PHY 控制暫存器。 | — |
| 0xD480 | USB | USB_UPHY3_MDCMDIO | dword | 私有 | USB PHY3 MDCMDIO 介面控制。 | — |
| 0xD490 | USB | USB_TOLERANCE | — | 私有 | 電氣容差/訊號補償設定。 | — |
| 0xD824 | USB | USB_AFE_CTRL2 | — | 私有 | 模擬前端控制2。SEN_VAL_MASK 檢測值；SEN_VAL_NORMAL 正常檢測；SEL_RXIDLE 選擇接收空閒。 | SEN_VAL_MASK = 0xf800<br>SEN_VAL_NORMAL = 0xa000<br>SEL_RXIDLE = 0x0100 |
| 0xD826 | USB | USB_UPHY_XTAL | — | 私有 | USB PHY/晶振控制。OOBS_POLLING 帶外輪詢。 | OOBS_POLLING = BIT(8) |

#### G10 資料聚合 / DMA / BMU（24 項）
| 位址 | 域 | 暫存器 | 寬度 | 屬性 | 功能描述 | 位段定義 |
|---|---|---|---|---|---|---|
| 0xB464 | USB | USB_CSR_DUMMY1 | — | 私有 | CSR 測試/功能暫存器1。DYNAMIC_BURST 使能動態突發傳輸以提升匯流排效率。 | DYNAMIC_BURST = 0x0001 |
| 0xB466 | USB | USB_CSR_DUMMY2 | — | 私有 | CSR 測試/功能暫存器2。EP4_FULL_FC 使能端點滿時流控。 | EP4_FULL_FC = 0x0001 |
| 0xCBF8 | USB | USB_CONNECT_TIMER | word | 私有 | 連線定時器。 | — |
| 0xCBFC | USB | USB_MSC_TIMER | word | 私有 | MSC(自動安裝/大容量儲存)定時器。 | — |
| 0xCFC0 | USB | USB_BURST_SIZE | word | 私有 | 突發傳輸尺寸設定。 | — |
| 0xCFEE | USB | USB_ECM_OPTION | — | 私有 | ECM 選項。BYPASS_MAC_RESET 旁路 MAC 復位。 | BYPASS_MAC_RESET = BIT(5) |
| 0xCFEF | USB | USB_CSTMR | byte | 私有 | 客戶/定時器暫存器。FORCE_SUPER 強制 SuperSpeed。 | FORCE_SUPER = BIT(0) |
| 0xD1A0 | PLA(乙太網路路) | PLA_BDC_CR | — | 私有 | BDC/批次控制。ALDPS_PROXY_MODE 節能代理模式。 | ALDPS_PROXY_MODE = 0x0001 |
| 0xD26B | USB | USB_ECM_OP | — | 私有 | ECM 操作。EN_ALL_SPEED 使能所有速率。 | EN_ALL_SPEED = BIT(0) |
| 0xD340 | USB | USB_FC_TIMER | word | 私有 | 流控(Flow Control)定時器。CTRL_TIMER_EN 使能定時，用於 pause/流控幀計時。 | CTRL_TIMER_EN = BIT(15) |
| 0xD40A | USB | USB_TX_AGG | byte | 私有 | 傳送聚合控制。TX_AGG_MAX_THRESHOLD 聚合最大閾值。 | TX_AGG_MAX_THRESHOLD = 0x03 |
| 0xD40C | USB | USB_RX_BUF_TH | dword | 私有 | 接收緩衝閾值，按 USB 速率(SS/HS/慢)設定閾值與 B 引數。 | RX_THR_SUPPER = 0x0c350180<br>RX_THR_HIGH = 0x7a120180<br>RX_THR_SLOW = 0xffff0180<br>RX_THR_B = 0x00010001 |
| 0xD428 | USB | USB_USB_TIMER | — | 私有 | USB 定時器。 | — |
| 0xD42C | USB | USB_RX_EARLY_TIMEOUT | word | 私有 | 接收提前超時/合併(coalesce)定時，按速率設定等待時間。 | COALESCE_SUPER = 85000U<br>COALESCE_HIGH = 250000U<br>COALESCE_SLOW = 524280U |
| 0xD42E | USB | USB_RX_EARLY_SIZE | word | 私有 | 接收提前尺寸閾值。 | — |
| 0xD432 | USB | USB_RX_EXTRA_AGGR_TMR | word | 私有 | 額外接收聚合定時器。 | — |
| 0xD434 | USB | USB_TX_DMA | dword | 私有 | 傳送 DMA 控制。TEST_MODE_DISABLE 退出測試模式；TX_SIZE_ADJUST1 傳送尺寸調整。 | TEST_MODE_DISABLE = 0x00000001<br>TX_SIZE_ADJUST1 = 0x00000100 |
| 0xD437 | USB | USB_UPT_RXDMA_OWN | byte | 私有 | USB 接收 DMA 歸屬。OWN_UPDATE/OWN_CLEAR 更新/清除歸屬位。 | OWN_UPDATE = BIT(0)<br>OWN_CLEAR = BIT(1) |
| 0xD4B0 | USB | USB_BMU_RESET | — | 私有 | 緩衝管理單元復位。BMU_RESET_EP_IN/OUT 復位輸入/輸出端點。 | BMU_RESET_EP_IN = 0x01<br>BMU_RESET_EP_OUT = 0x02 |
| 0xD4B4 | USB | USB_BMU_CONFIG | — | 私有 | BMU 設定。ACT_ODMA 啟用輸出 DMA。 | ACT_ODMA = BIT(1) |
| 0xD4EE | USB | USB_RX_AGGR_NUM | — | 私有 | 接收聚合數量。RX_AGGR_NUM_MASK 最大聚合幀數。 | RX_AGGR_NUM_MASK = 0x1ff |
| 0xD5D6 | USB | USB_ADV_ADDR | word | 私有 | 高階命令位址暫存器。 | — |
| 0xD5D8 | USB | USB_ADV_DATA | dword | 私有 | 高階命令資料暫存器。 | — |
| 0xD5DC | USB | USB_ADV_CMD | word | 私有 | 高階命令。ADV_CMD_BUSY/WR 忙與寫；ADV_CMD_BMU/IP 選擇 BMU/IP 目標。 | ADV_CMD_BUSY = BIT(0)<br>ADV_CMD_WR = BIT(1)<br>ADV_CMD_BMU = 0<br>ADV_CMD_IP = BIT(2) |

#### G11 韌體版本與控制（9 項）
| 位址 | 域 | 暫存器 | 寬度 | 屬性 | 功能描述 | 位段定義 |
|---|---|---|---|---|---|---|
| 0x801E | SRAM/間接 | SRAM_GPHY_FW_VER | — | 私有 | 千兆/2.5G PHY 內部 SRAM 韌體(ramcode)版本號，驅動據此判斷是否需要下發更新補丁。 | — |
| 0xCD54 | USB | USB_OUTER_FW_VER | — | 私有 | 外部(outer)韌體版本號。 | — |
| 0xCFCA | USB | USB_FW_FIX_EN0 | — | 私有 | 韌體修復使能0。FW_FIX_SUSPEND 掛起相關修復。 | FW_FIX_SUSPEND = BIT(14) |
| 0xCFCC | USB | USB_FW_FIX_EN1 | — | 私有 | 韌體修復使能1。FW_IP_RESET_EN IP 復位修復。 | FW_IP_RESET_EN = BIT(9) |
| 0xCFD6 | USB | USB_FW_PLA_VER | byte/word | 私有 | PLA 域韌體版本。 | — |
| 0xCFD7 | USB | USB_FW_USB_VER | byte | 私有 | USB 域韌體版本。 | — |
| 0xD334 | USB | USB_FW_CTRL | — | 私有 | 韌體控制。AUTO_SPEEDUP 自動加速；FLOW_CTRL_PATCH_OPT/2 流控補丁選項。 | FLOW_CTRL_PATCH_OPT = BIT(1)<br>AUTO_SPEEDUP = BIT(3)<br>FLOW_CTRL_PATCH_2 = BIT(8) |
| 0xD3CC | USB | USB_OUTSIDE_FW_VER | — | 私有 | 外部/外部載入韌體版本。 | — |
| 0xD4E8 | USB | USB_FW_TASK | — | 私有 | 韌體任務控制。FC_PATCH_TASK 流控補丁任務。 | FC_PATCH_TASK = BIT(1) |

#### G12 eFuse（3 項）
| 位址 | 域 | 暫存器 | 寬度 | 屬性 | 功能描述 | 位段定義 |
|---|---|---|---|---|---|---|
| 0xCFDB | USB | USB_EFUSE | byte | 私有 | USB 側 eFuse 控制。PASS_THRU_MASK 直通掩碼。 | PASS_THRU_MASK = BIT(0) |
| 0xDD00 | PLA(乙太網路路) | PLA_EFUSE_DATA | word | 私有 | eFuse 資料暫存器。 | — |
| 0xDD02 | PLA(乙太網路路) | PLA_EFUSE_CMD | word | 私有 | eFuse 命令。EFUSE_READ_CMD 讀命令；EFUSE_DATA_BIT16 第16位。 | EFUSE_READ_CMD = BIT(15)<br>EFUSE_DATA_BIT16 = BIT(7) |

#### G13 LED 控制（2 項）
| 位址 | 域 | 暫存器 | 寬度 | 屬性 | 功能描述 | 位段定義 |
|---|---|---|---|---|---|---|
| 0xDD90 | PLA(乙太網路路) | PLA_LEDSEL | — | 公開 | LED 選擇暫存器(0xDD90)，設定各 LED 腳位的鏈路/活動/速率動作。 | — |
| 0xDD92 | PLA(乙太網路路) | PLA_LED_FEATURE | — | 私有 | LED 功能/模式控制，LED_MODE_MASK 選擇 LED 模式。 | LED_MODE_MASK = 0x0700 |

#### G14 隱藏除錯：斷點 / MACDBG（30 項）
| 位址 | 域 | 暫存器 | 寬度 | 屬性 | 功能描述 | 位段定義 |
|---|---|---|---|---|---|---|
| 0xD38C | PLA(乙太網路路) | PLA_MACDBG_PRE | word | 隱藏 | MAC 除錯(前置)。DEBUG_OE 除錯輸出使能；DEBUG_LTSSM 選擇 LTSSM 除錯訊號。 | DEBUG_OE = BIT(0)<br>DEBUG_LTSSM = 0x0082 |
| 0xD38E | PLA(乙太網路路) | PLA_MACDBG_POST | word | 隱藏 | MAC 除錯(後置)，同上，用於內部狀態機 LTSSM 觀測。 | DEBUG_OE = BIT(0)<br>DEBUG_LTSSM = 0x0082 |
| 0xFC26 | PLA(乙太網路路) | PLA_BP_BA | word | 隱藏 | 8051 斷點基址(Break Point Base)，配合 BP0~15 設定斷點位址。 | — |
| 0xFC28 | PLA(乙太網路路) | PLA_BP_0 | word | 隱藏 | 斷點0 位址暫存器。 | — |
| 0xFC2A | PLA(乙太網路路) | PLA_BP_1 | word | 隱藏 | 斷點1 位址暫存器。 | — |
| 0xFC2C | PLA(乙太網路路) | PLA_BP_2 | word | 隱藏 | 斷點2 位址暫存器。 | — |
| 0xFC2E | PLA(乙太網路路) | PLA_BP_3 | word | 隱藏 | 斷點3 位址暫存器。 | — |
| 0xFC30 | PLA(乙太網路路) | PLA_BP_4 | word | 隱藏 | 斷點4 位址暫存器。 | — |
| 0xFC32 | PLA(乙太網路路) | PLA_BP_5 | word | 隱藏 | 斷點5 位址暫存器。 | — |
| 0xFC34 | PLA(乙太網路路) | PLA_BP_6 | word | 隱藏 | 斷點6 位址暫存器。 | — |
| 0xFC36 | PLA(乙太網路路) | PLA_BP_7 | word | 隱藏 | 斷點7 位址暫存器。 | — |
| 0xFC38 | PLA(乙太網路路) | PLA_BP_EN | byte/word | 隱藏 | 斷點使能暫存器，開啟斷點匹配。 | — |
| 0xFC38 | PLA(乙太網路路) | PLA_BP_8 | word | 隱藏 | 斷點8 位址暫存器。 | — |
| 0xFC38 | USB | USB_BP_8 | word | 隱藏 | USB 域斷點8。 | — |
| 0xFC3A | PLA(乙太網路路) | PLA_BP_9 | word | 隱藏 | 斷點9 位址暫存器。 | — |
| 0xFC3A | USB | USB_BP_9 | word | 隱藏 | USB 域斷點9。 | — |
| 0xFC3C | PLA(乙太網路路) | PLA_BP_10 | word | 隱藏 | 斷點10 位址暫存器。 | — |
| 0xFC3C | USB | USB_BP_10 | word | 隱藏 | USB 域斷點10。 | — |
| 0xFC3E | PLA(乙太網路路) | PLA_BP_11 | word | 隱藏 | 斷點11 位址暫存器。 | — |
| 0xFC3E | USB | USB_BP_11 | word | 隱藏 | USB 域斷點11。 | — |
| 0xFC40 | PLA(乙太網路路) | PLA_BP_12 | word | 隱藏 | 斷點12 位址暫存器。 | — |
| 0xFC40 | USB | USB_BP_12 | word | 隱藏 | USB 域斷點12。 | — |
| 0xFC42 | PLA(乙太網路路) | PLA_BP_13 | word | 隱藏 | 斷點13 位址暫存器。 | — |
| 0xFC42 | USB | USB_BP_13 | word | 隱藏 | USB 域斷點13。 | — |
| 0xFC44 | PLA(乙太網路路) | PLA_BP_14 | word | 隱藏 | 斷點14 位址暫存器。 | — |
| 0xFC44 | USB | USB_BP_14 | word | 隱藏 | USB 域斷點14。 | — |
| 0xFC46 | PLA(乙太網路路) | PLA_BP_15 | word | 隱藏 | 斷點15 位址暫存器。 | — |
| 0xFC46 | USB | USB_BP_15 | word | 隱藏 | USB 域斷點15。 | — |
| 0xFC48 | PLA(乙太網路路) | PLA_BP2_EN | word | 隱藏 | 第二組斷點使能。 | — |
| 0xFC48 | USB | USB_BP2_EN | word | 隱藏 | USB 域第二組斷點使能。 | — |

#### G15 SRAM 模擬與綠色乙太網路路（5 項）
| 位址 | 域 | 暫存器 | 寬度 | 屬性 | 功能描述 | 位段定義 |
|---|---|---|---|---|---|---|
| 0x8011 | SRAM/間接 | SRAM_GREEN_CFG | — | 私有 | 綠色乙太網路路設定。GREEN_ETH_EN 使能 Green Ethernet；R_TUNE_EN 使能傳送幅度/電阻自動調諧，配合線纜長度動態降功耗。 | GREEN_ETH_EN = BIT(15)<br>R_TUNE_EN = BIT(11) |
| 0x8012 | SRAM/間接 | SRAM_LPF_CFG | — | 私有 | 低功耗功能(LPF)設定。LPF_AUTO_TUNE 使能低通濾波器/模擬引數自動調諧。 | LPF_AUTO_TUNE = 0x8000 |
| 0x8080 | SRAM/間接 | SRAM_10M_AMP1 | — | 私有 | 10M 傳送幅度/偏置設定1，GDAC_IB_UPALL 調整千兆 DAC 上拉偏置電流。 | GDAC_IB_UPALL = 0x0008 |
| 0x8082 | SRAM/間接 | SRAM_10M_AMP2 | — | 私有 | 10M 傳送幅度設定2，AMP_DN 調整下拉幅度，用於波形/EMI 調校。 | AMP_DN = 0x0200 |
| 0x8084 | SRAM/間接 | SRAM_IMPEDANCE | — | 私有 | 驅動阻抗設定，RX_DRIVING_MASK 設定接收/驅動阻抗，影響回波與匹配。 | RX_DRIVING_MASK = 0x6000 |

#### G16 常量 / 特殊（非暫存器）（3 項）
| 位址 | 域 | 暫存器 | 寬度 | 屬性 | 功能描述 | 位段定義 |
|---|---|---|---|---|---|---|
| 0xA387 | 其他 | DEVICE_ID_THINKPAD_USB_C_DOCK_GEN2 | — | 常量 | Lenovo ThinkPad USB-C Dock Gen2 塢站裝置標識常量，用於識別特定 OEM 塢站，非暫存器。 | — |
| 0xB82E | SRAM/間接 | SRAM_PHY_LOCK | — | 常量 | 該宏在驅動中歸併了 PHY 鎖、收發描述符數量、緩衝尺寸、控制請求碼、位元組使能等一組常量，非單一暫存器。 | PHY_PATCH_LOCK = 0x0001<br>RTL8152_MAX_TX = 4<br>RTL8152_MAX_RX = 10<br>INTBUFSIZE = 2<br>RTL8152_RX_MAX_PENDING = 4096<br>RTL8152_RXFG_HEADSZ = 256<br>RTL8152_TXFG_HEADSZ = 256<br>INTR_LINK = 0x0004<br>RTL8152_REQT_READ = 0xc0<br>RTL8152_REQT_WRITE = 0x40<br>RTL8152_REQ_GET_REGS = 0x05<br>RTL8152_REQ_SET_REGS = 0x05<br>BYTE_EN_DWORD = 0xff<br>BYTE_EN_WORD = 0x33<br>BYTE_EN_BYTE = 0x11<br>BYTE_EN_SIX_BYTES = 0x3f<br>BYTE_EN_START_MASK = 0x0f<br>BYTE_EN_END_MASK = 0xf0<br>RTL8152_RMS = (VLAN_ETH_FRAME_LEN + ETH_FCS_LEN)<br>RTL8153_RMS = RTL8153_MAX_PACKET<br>RTL8152_TX_TIMEOUT = (5 * HZ)<br>RTL_MAX_SG_NUM = (MAX_SKB_FRAGS + 1) |
| 0xFFFE0000 | 其他 | RX_LEN_MASK_2 | — | 常量 | 接收長度掩碼常量(32 位)，用於解析接收描述符中的幀長度欄位，非 OCP 暫存器。 | — |

### 三、內部 PHY 暫存器（交叉參考 RTL8201/8211/8125B）

內部 PHY 是晶片內模組、固定 MDIO 位址 32，無獨立型號；其暫存器體系與獨立的 RTL8211（千兆）/RTL8201（百兆）同源，2.5G 以上 tgphy 與 RTL8125B 同源。主機有三條訪問通道：

| 通道 | 訪問機制 | 範圍 |
|---|---|---|
| 標準 MDIO（Clause 22） | OCP_BASE_MII=0xA400，PHY 暫存器 reg 對映到 OCP 位址 0xA400+reg×2；經 r8152_mdio_read/write | IEEE 802.3 標準暫存器 0x00~0x0F，通用，與 RTL8201/8211 完全一致 |
| GPHY 廠商私有（千兆/百兆） | 位址高 4 位寫 PLA_OCP_GPHY_BASE 選頁，低 12 位對映到 0xB000 視窗；經 r8152_phy_read/write | Realtek 私有暫存器 0xA4xx~0xB8xx，含 PHY patch、EEE、ADC、SRAM、電源 |
| tgphy（2.5G/5G/10G） | USB_TGPHY_ADDR=0xD630 / DATA=0xD632 / CMD=0xD634（BUSY=bit0,WR=bit1）；經 rtl_tgphy_access | 16 位位址間接訪問，Clause45/MMD 風格，與 RTL8125B/8153 萬兆 PHY 同源，r8156/57/59 使用 |

#### 3.1 標準 Clause 22 MDIO 暫存器（0x00~0x0F）
| Reg | 名稱 | OCP 對映 | 屬性 | 功能 | 位段 |
|---|---|---|---|---|---|
| 0x00 | BMCR | 0xA400 | 公開 | 基本模式控制暫存器 | RESET=0x8000 軟復位；LOOPBACK=0x4000 迴路；SPEED_SEL_LSB=0x2000；AN_EN=0x1000 自協商使能；POWER_DOWN=0x0800；ISOLATE=0x0400；RESTART_AN=0x0200 重啟自協商；DUPLEX=0x0100 全雙工；COL_TEST=0x0080；SPEED_SEL_MSB=0x0040 |
| 0x01 | BMSR | 0xA402 | 公開 | 基本模式狀態暫存器 | 100BASE_T4=0x8000；100TX_FDX=0x4000；100TX_HDX=0x2000；10T_FDX=0x1000；10T_HDX=0x0800；EXTENDED_STATUS=0x0100；MF_PREAMBLE_SUPP=0x0040；AN_COMPLETE=0x0020；REMOTE_FAULT=0x0010；AN_ABLE=0x0008；LINK_STATUS=0x0004（低有效，讀即清）；JABBER_DETECT=0x0002；EXTENDED_CAP=0x0001 |
| 0x02 | PHYID1 | 0xA404 | 公開 | PHY 識別符號高 16 位（OUI 高段） | Realtek OUI 0x000732 的高位 |
| 0x03 | PHYID2 | 0xA406 | 公開 | PHY 識別符號低 16 位（OUI 低段+型號+修訂） | OUI 低 6 位 + 型號編號 + revision |
| 0x04 | ANAR | 0xA408 | 公開 | 自協商通告（本端能力） | NEXT_PAGE=0x8000；REMOTE_FAULT=0x2000；ASYMMETRIC_PAUSE=0x0800；PAUSE=0x0400；100TX_FDX=0x0100；100TX_HDX=0x0080；10T_FDX=0x0040；10T_HDX=0x0020；SELECTOR=0x001F（00001=802.3） |
| 0x05 | ANLPAR | 0xA40A | 公開 | 自協商鏈路夥伴能力（對端） | 位定義同 ANAR；另含對端 NEXT_PAGE、流控、各速率雙工能力 |
| 0x06 | ANER | 0xA40C | 公開 | 自協商擴充 | PARALLEL_DETECT_FAULT=0x0010；LINK_PARTNER_NP_ABLE=0x0008；LOCAL_NP_ABLE=0x0004；NP_RECEIVED=0x0002；LINK_PARTNER_AN_ABLE=0x0001 |
| 0x07 | ANNPTR | 0xA40E | 公開 | 自協商下一頁傳送暫存器 | NEXT_PAGE=0x8000；MSG_PAGE=0x2000；ACK2=0x0008；TOGGLE=0x0001；訊息/資料碼 0x07FF |
| 0x08 | ANNPRR | 0xA410 | 公開 | 自協商下一頁接收暫存器 | 接收對端下一頁，位定義同 ANNPTR |
| 0x09 | GBCR | 0xA412 | 公開 | 1000Base-T 控制 | TEST_MODE=0xE000；MASTER_SLAVE_MANUAL_EN=0x1000；MASTER_SLAVE_CONFIG=0x0800（1=Master）；PORT_TYPE=0x0400（1=DTE）；ADV_1000_FDX=0x0200；ADV_1000_HDX=0x0100 |
| 0x0A | GBSR | 0xA414 | 公開 | 1000Base-T 狀態 | MASTER_SLAVE_FAULT=0x8000；MASTER_SLAVE_RESULT=0x4000；LOCAL_RX_STATUS=0x2000；REMOTE_RX_STATUS=0x1000；LINK_PARTNER_1000FDX=0x0800；LINK_PARTNER_1000HDX=0x0400；IDLE_ERROR_CNT=0x00FF |
| 0x0B | — | 0xA416 | — | 保留 | — |
| 0x0C | — | 0xA418 | — | 保留 | — |
| 0x0D | MACR | 0xA41A | 公開 | MMD 訪問控制暫存器（Clause 22 間接訪問 MMD） | MMD_FUNC=0xC000（00=位址；01=資料；10/11=保留）；DEVAD=0x001F 選擇 MMD 裝置號 |
| 0x0E | MAADR | 0xA41C | 公開 | MMD 訪問位址/資料暫存器 | 配合 MACR 間接讀寫 Clause 45 MMD 暫存器 |
| 0x0F | GBESR | 0xA41E | 公開 | 千兆擴充狀態 | 1000BASE_X_FDX=0x8000；1000BASE_X_HDX=0x4000；1000BASE_T_FDX=0x2000；1000BASE_T_HDX=0x1000 |

#### 3.2 Realtek 廠商擴充暫存器（0x10~0x1F）
| Reg | 名稱 | OCP 對映 | 屬性 | 功能 | 位段 |
|---|---|---|---|---|---|
| 0x10 | PCR | 0xA420 | 私有 | PHY 特定控制（8211B/C） | ASSERT_CRS=0x0800；FORCE_LINK=0x0400；MDI_MASK=0x0060；MDIX_AUTO=0x0040；MDIX_MANUAL=0x0020；CLK125_DIS=0x0010；JABBER_DIS=0x0001 |
| 0x11 | SSR | 0xA422 | 私有 | PHY 特定狀態（8211B/C） | SPEED_MASK=0xC000（1000=0x8000,100=0x4000）；FDX=0x2000；PAGE_RCVD=0x1000；RESOLVED=0x0800；LINK=0x0400；MDI_XOVER=0x0040；ALDPS=0x0008；JABBER=0x0001 |
| 0x12 | INER | 0xA424 | 私有 | 中斷使能 | 各 PHY 事件中斷遮蔽（鏈路、速率、AN、故障等） |
| 0x13 | INSR | 0xA426 | 私有 | 中斷狀態 | 對應 INER 的中斷標誌，寫 1 清除 |
| 0x18 | PHYCR1 | 0xA430 | 私有 | PHY 特定控制 1（8211F） | MDI_MM=0x0200 MDI/MDIX 手動模式；MDI_MODE=0x0100（0=MDIX,1=MDI）；ALDPS_EN=0x0004 鏈路斷電節能 |
| 0x19 | PHYCR2 | 0xA432 | 私有 | PHY 特定控制 2（8211F） | TX 驅動、阻抗、斷電相關廠商控制 |
| 0x1A | PHYSR | 0xA434 | 私有 | PHY 特定狀態（8211F） | SPEED_MASK=0x0030（1000=0x0020,100=0x0010）；FDX=0x0008；LINK=0x0004；MDI=0x0002；JABBER=0x0001 |
| 0x1F | EPAGSR | 0xA43E | 私有 | 擴充頁選擇暫存器 | 寫入擴充頁號後，0x00~0x1E 暫存器對映到該頁；常見頁：0xA42 中斷、0xA43 控制、0xA4A、0xA6D（EEE/2.5G 影子） |

#### 3.3 Clause 45 MMD 裝置（tgphy / RTL8125B 風格，經 MACR/MAADR 或 TGPHY 間接）
| 裝置號 | 模組 | 內容 |
|---|---|---|
| 1 | PMAPMA | 物理介質連線/物理介質關聯，收發模擬、DAC、驅動 |
| 3 | PCS | 物理編碼子層，鏈路狀態、EEE 能力（0x14） |
| 7 | AN | 自協商，EEE 通告 0x3C/0x3D、多速率 AN |
| 30 | VS1 | 廠商私有 1，Realtek DSP/ramcode/除錯 |
| 31 | VS2 | 廠商私有 2，隱藏校準與測試暫存器 |

> 擴充頁（EPAGSR 0x1F 選頁）與 MMD 30/31 廠商私有空間包含大量未公開的 DSP 校準、ramcode、隱藏測試暫存器；驅動透過 PHY patch 陣列批次寫入，不逐位公開。這些即“隱藏/私有”部分的主要來源。

### 四、Linux 下操作示例

#### 1. 最常用：ethtool / ip（無需寫程式碼）

```bash
# 檢視鏈路、速率、雙工、PHY 統計
ip link show enx00e04cxxxx
ethtool enx00e04cxxxx
ethtool -i enx00e04cxxxx          # 驅動/版本/匯流排
ethtool -S enx00e04cxxxx          # PHY/驅動統計計數器
ethtool -e enx00e04cxxxx          # 讀 EEPROM/OTP（驅動支援時）
ethtool -g/-G enx00e04cxxxx       # 檢視/設定 ring
ethtool -k/-K enx00e04cxxxx       # 檢視/設定 offload（checksum/TSO/VLAN）

# 執行時改 MAC（寫 PLA_IDR，斷電後 OTP 預設仍在）
sudo ip link set enx00e04cxxxx down
sudo ip link set enx00e04cxxxx address 00:e0:4c:11:22:33
sudo ip link set enx00e04cxxxx up
```

#### 2. 嵌入式：裝置樹指定 MAC（驅動第一優先順序讀取）

```dts
&usbhost {
    rtl8153: ethernet@1 {
        compatible = "realtek,rtl8153";
        reg = <1>;
        local-mac-address = [00 e0 4c 11 22 33];
    };
};
```

#### 3. 使用者態直接訪問暫存器：pyusb（vendor 控制傳輸）

核心是 EP0 控制傳輸：`bmRequestType=0xC0(讀)/0x40(寫)`，`bRequest=0x05`，
`wValue=暫存器位址`，`wIndex=MCU型別 | 位元組使能`。

```python
# pip install pyusb
import usb.core, usb.util

VID, PID = 0x0bda, 0x8153            # 按實際 PID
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

# 讀 MAC（PLA_IDR=0xC000，讀 8 位元組，低 6 位元組有效）
raw = ocp_read(0xC000, MCU_PLA, BE_SIX, 8)
print("MAC =", ":".join(f"{b:02x}" for b in raw[:6]))

# 讀 USB 裝置狀態（USB_DEV_STAT=0xB808，USB 域，dword）
st = ocp_read(0xB808, MCU_USB, BE_DWORD, 4)
print("DEV_STAT = 0x%02x" % st[0])
```

> 注意：標準驅動(r8152)已繫結裝置時，使用者態再發 vendor 請求可能與驅動衝突；
> 除錯可先 `sudo unbind` 驅動，或在自有韌體/無驅動狀態下進行。位址必須 4 位元組對齊。

#### 4. 使用者態 C 版：libusb

```c
#include <libusb-1.0/libusb.h>
int main(void) {
    libusb_init(NULL);
    libusb_device_handle *h = libusb_open_device_with_vid_pid(
        NULL, 0x0bda, 0x8153);
    unsigned char buf[8] = {0};
    int transferred;
    /* 讀 PLA_IDR：IN(0xC0), req=0x05, val=0xC000, index=0x0100|0x3f */
    libusb_control_transfer(h, 0xC0, 0x05, 0xC000,
        0x0100 | 0x3f, buf, 8, 1000);
    return 0;
}
```
編譯：`gcc t.c $(pkg-config --cflags --libs libusb-1.0)`

#### 5. 核心驅動內：r8152 提供的 OCP 介面（寫核心模組時）

```c
/* 單位元組/16位/32位讀寫，type 取 MCU_TYPE_PLA / MCU_TYPE_USB */
int ocp_read_byte (struct r8152 *tp, u16 type, u16 addr, u8 *data);
int ocp_read_word (struct r8152 *tp, u16 type, u16 addr, u16 *data);
int ocp_read_dword(struct r8152 *tp, u16 type, u16 addr, u32 *data);
int ocp_write_byte (struct r8152 *tp, u16 type, u16 addr, u8 data);
int ocp_write_word (struct r8152 *tp, u16 type, u16 addr, u16 data);
int ocp_write_dword(struct r8152 *tp, u16 type, u16 addr, u32 data);

/* 位操作便捷宏 */
ocp_word_set_bits(tp, MCU_TYPE_PLA, PLA_RCR, RCR_APM);
ocp_dword_clr_bits(tp, MCU_TYPE_USB, USB_LPM_CONFIG, LPM_U1U2_EN);

/* PHY 訪問：標準 MDIO（OCP_BASE_MII 對映）/ 廠商私有 / tgphy */
r8152_mdio_read(tp, MII_BMCR);
r8152_phy_read(tp, 0x????);     /* 經 PLA_OCP_GPHY_BASE 選頁 */
rtl_tgphy_access(tp, addr, &v, false);
```

#### 6. PHY 除錯工具的注意點

- 內部 PHY 是**晶片內模組、固定位址 32**，不掛在 Linux 外部 `mii_bus` 上，
  所以 `mdio-tools`/`phytool` 通常**列舉不到**它；
- 要直接讀寫 PHY 暫存器，需走上面的 **vendor 控制傳輸**（PLA_PHYAR 或 GPHY 間接視窗），
  或使用驅動提供的 `ethtool` 統計/EEPROM 介面。

---

# 第五篇　深度技術手冊：暫存器 / 控制介面 / RTCT / 微碼

## RTL815x 深度技術手冊：暫存器 / 控制介面 / RTCT / 微碼

> 來源：Realtek 官方 Linux r8152 v2.22.1（195 個 OCP 暫存器、338 個間接訪問點）、RTL8221B/8211/8201/8125 資料、原廠 DAL 原始碼與資料手冊。
> 屬性：**公開**=手冊可見；**私有**=廠商暫存器；**隱藏**=除錯/斷點；**常量**=非可定址。每個暫存器均含詳細說明與操作舉例。

### 一、主機控制介面（USB Vendor 控制傳輸）

| 欄位 | 值 | 說明 |
|---|---|---|
| bmRequestType | 0xC0 / 0x40 | 0xC0=讀(裝置→主機)，0x40=寫(主機→裝置)，vendor 型別 |
| bRequest | 0x05 | Realtek 暫存器訪問（GET/SET_REGS 均 0x05） |
| wValue | 暫存器位址 | 16 位 OCP 位址，4 位元組對齊 |
| wIndex 高位元組 | MCU_TYPE | 0x0100=PLA 乙太網路路域，0x0000=USB 域 |
| wIndex 低位元組 | byte_en | 位元組使能，選擇有效位元組 |
| 資料階段 | buffer | 分塊上限：讀 64B、寫 512B |
| BYTE_EN_DWORD | 0xFF | 整 32 位 |
| BYTE_EN_WORD | 0x33 | 兩個 16 位 word |
| BYTE_EN_BYTE | 0x11 | 單位元組 |
| BYTE_EN_SIX_BYTES | 0x3F | 6 位元組（MAC 位址） |

#### USB 端點

| 端點 | 型別 | 方向 | 用途 |
|---|---|---|---|
| EP0 | Control | 雙向 | 列舉 + OCP 暫存器讀寫 |
| EP1 | Bulk-IN | 裝置→主機 | 乙太網路路接收，最大包 1024B |
| EP2 | Bulk-OUT | 主機→裝置 | 乙太網路路傳送 |
| EP3 | Interrupt-IN | 裝置→主機 | 鏈路/ALDPS/EEE/速率/雙工/流控 |

### 二、暫存器訪問機制（直接 OCP + 兩個間接視窗）

主機對晶片的全部暫存器訪問分兩層：

1. **直接 OCP 暫存器**：位址 0x8000~0xFFFF，經 EP0 控制傳輸一次讀/寫，分 PLA 與 USB 兩個位址空間。
2. **間接視窗（SRAM）**：PHY DSP 的內部暫存器/微碼不直接編址，透過兩對索引-資料視窗訪問：

| 視窗 | 索引暫存器 | 資料暫存器 | 用途 |
|---|---|---|---|
| SRAM | OCP_SRAM_ADDR=0xA436 | OCP_SRAM_DATA=0xA438 | PHY DSP 微碼/引數/RTCT/溫度，主入口 |
| SRAM2 | OCP_SRAM2_ADDR=0xB87C | OCP_SRAM2_DATA=0xB87E | 第二組 PHY 私有暫存器 |

訪問時序：先寫索引暫存器=目標位址，再讀/寫資料暫存器；連續訪問同一索引時只需反覆寫資料。

### 三、OCP 暫存器逐項詳解（195 項，含位段與舉例）

#### G1 啟動與帶外(OOB)握手（4 項）

##### `0xD38A` PLA_SUSPEND_FLAG　[私有]

- **域**：PLA(乙太網路路)　**訪問寬度**：dword　**屬性**：私有
- **功能**：掛起標誌。LINK_CHG_EVENT 鏈路變化事件。

| 位段 | 值 |
|---|---|
| LINK_CHG_EVENT | BIT(0) |

**操作舉例**

```python
# 讀 PLA_SUSPEND_FLAG @ 0xD38A（PLA(乙太網路路)，dword 訪問）
raw = ocp_read(0xD38A, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 LINK_CHG_EVENT（讀-改-寫，保持其餘位不變）
ocp_write(0xD38A, MCU_PLA, BE_DWORD, val | LINK_CHG_EVENT)
```

##### `0xD38C` PLA_INDICATE_FALG　[私有]

- **域**：PLA(乙太網路路)　**訪問寬度**：dword　**屬性**：私有
- **功能**：狀態指示標誌。UPCOMING_RUNTIME_D3 即將進入 D3；PREBOOT_OPTION 預啟動選項。

| 位段 | 值 |
|---|---|
| UPCOMING_RUNTIME_D3 | BIT(0) |
| PREBOOT_OPTION | BIT(1) |

**操作舉例**

```python
# 讀 PLA_INDICATE_FALG @ 0xD38C（PLA(乙太網路路)，dword 訪問）
raw = ocp_read(0xD38C, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 UPCOMING_RUNTIME_D3（讀-改-寫，保持其餘位不變）
ocp_write(0xD38C, MCU_PLA, BE_DWORD, val | UPCOMING_RUNTIME_D3)
```

##### `0xE004` PLA_BOOT_CTRL　[公開]

- **域**：PLA(乙太網路路)　**訪問寬度**：word　**屬性**：公開
- **功能**：啟動控制。AUTOLOAD_DONE 指示晶片內韌體/設定自動載入完成。

| 位段 | 值 |
|---|---|
| AUTOLOAD_DONE | 0x0002 |

**操作舉例**

```python
# 讀 PLA_BOOT_CTRL @ 0xE004（PLA(乙太網路路)，word 訪問）
raw = ocp_read(0xE004, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 置位 AUTOLOAD_DONE（讀-改-寫，保持其餘位不變）
ocp_write(0xE004, MCU_PLA, BE_WORD, val | AUTOLOAD_DONE)
```

##### `0xE84F` PLA_OOB_CTRL　[私有]

- **域**：PLA(乙太網路路)　**訪問寬度**：byte　**屬性**：私有
- **功能**：帶外(Out-Of-Band)控制。NOW_IS_OOB 當前帶外；LINK_LIST_READY 連結串列就緒；DIS_MCU_CLROOB；TX/RXFIFO_EMPTY 空標誌。

| 位段 | 值 |
|---|---|
| NOW_IS_OOB | 0x80 |
| TXFIFO_EMPTY | 0x20 |
| RXFIFO_EMPTY | 0x10 |
| LINK_LIST_READY | 0x02 |
| DIS_MCU_CLROOB | 0x01 |
| FIFO_EMPTY | (TXFIFO_EMPTY | RXFIFO_EMPTY) |

**操作舉例**

```python
# 讀 PLA_OOB_CTRL @ 0xE84F（PLA(乙太網路路)，byte 訪問）
raw = ocp_read(0xE84F, MCU_PLA, BE_BYTE, 1)
val = raw[0]
# 置位 NOW_IS_OOB（讀-改-寫，保持其餘位不變）
ocp_write(0xE84F, MCU_PLA, BE_BYTE, val | NOW_IS_OOB)
```

#### G2 MAC 核心暫存器（20 項）

##### `0xC000` PLA_IDR　[公開]

- **域**：PLA(乙太網路路)　**訪問寬度**：dword　**屬性**：公開
- **功能**：Individual/MAC 位址暫存器(6 位元組)，當前生效的 MAC 位址，可讀寫。

**操作舉例**

```python
# 讀 PLA_IDR @ 0xC000（PLA(乙太網路路)，dword 訪問）
raw = ocp_read(0xC000, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 寫回（PUB）
ocp_write(0xC000, MCU_PLA, BE_DWORD, val)
```

##### `0xC010` PLA_RCR　[公開]

- **域**：PLA(乙太網路路)　**訪問寬度**：dword　**屬性**：公開
- **功能**：接收設定暫存器。AAP 接收所有實體位址；APM 物理多播；AM 多播；AB 廣播；SLOT_EN 使能時隙。

| 位段 | 值 |
|---|---|
| RCR_AAP | 0x00000001 |
| RCR_APM | 0x00000002 |
| RCR_AM | 0x00000004 |
| RCR_AB | 0x00000008 |
| RCR_ACPT_ALL | (RCR_AAP | RCR_APM | RCR_AM | RCR_AB) |
| SLOT_EN | BIT(11) |

**操作舉例**

```python
# 讀 PLA_RCR @ 0xC010（PLA(乙太網路路)，dword 訪問）
raw = ocp_read(0xC010, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 RCR_AAP（讀-改-寫，保持其餘位不變）
ocp_write(0xC010, MCU_PLA, BE_DWORD, val | RCR_AAP)
```

##### `0xC012` PLA_RCR1　[私有]

- **域**：PLA(乙太網路路)　**訪問寬度**：dword　**屬性**：私有
- **功能**：接收設定擴充1。INNER_VLAN/OUTER_VLAN 控制內/外層 VLAN 過濾。

| 位段 | 值 |
|---|---|
| OUTER_VLAN | BIT(7) |
| INNER_VLAN | BIT(6) |

**操作舉例**

```python
# 讀 PLA_RCR1 @ 0xC012（PLA(乙太網路路)，dword 訪問）
raw = ocp_read(0xC012, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 OUTER_VLAN（讀-改-寫，保持其餘位不變）
ocp_write(0xC012, MCU_PLA, BE_DWORD, val | OUTER_VLAN)
```

##### `0xC016` PLA_RMS　[公開]

- **域**：PLA(乙太網路路)　**訪問寬度**：word　**屬性**：公開
- **功能**：接收最大幀長度(Rx Max Size)，限制單幀最大位元組數。

**操作舉例**

```python
# 讀 PLA_RMS @ 0xC016（PLA(乙太網路路)，word 訪問）
raw = ocp_read(0xC016, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 寫回（PUB）
ocp_write(0xC016, MCU_PLA, BE_WORD, val)
```

##### `0xC0B0` PLA_DMY_REG0　[私有]

- **域**：PLA(乙太網路路)　**訪問寬度**：dword　**屬性**：私有
- **功能**：啞/功能暫存器0。ECM_ALDPS 控制 ECM 模式自動鏈路下降節能。

| 位段 | 值 |
|---|---|
| ECM_ALDPS | 0x0002 |

**操作舉例**

```python
# 讀 PLA_DMY_REG0 @ 0xC0B0（PLA(乙太網路路)，dword 訪問）
raw = ocp_read(0xC0B0, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 ECM_ALDPS（讀-改-寫，保持其餘位不變）
ocp_write(0xC0B0, MCU_PLA, BE_DWORD, val | ECM_ALDPS)
```

##### `0xC0B4` PLA_FMC　[私有]

- **域**：PLA(乙太網路路)　**訪問寬度**：dword　**屬性**：私有
- **功能**：多播過濾控制。FCR_MCU_EN 使能多播過濾/MCU 控制。

| 位段 | 值 |
|---|---|
| FMC_FCR_MCU_EN | 0x0001 |

**操作舉例**

```python
# 讀 PLA_FMC @ 0xC0B4（PLA(乙太網路路)，dword 訪問）
raw = ocp_read(0xC0B4, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 FMC_FCR_MCU_EN（讀-改-寫，保持其餘位不變）
ocp_write(0xC0B4, MCU_PLA, BE_DWORD, val | FMC_FCR_MCU_EN)
```

##### `0xCD00` PLA_MAR　[公開]

- **域**：PLA(乙太網路路)　**訪問寬度**：dword　**屬性**：公開
- **功能**：多播位址雜湊表暫存器組，按 CRC 雜湊過濾組播位址。

**操作舉例**

```python
# 讀 PLA_MAR @ 0xCD00（PLA(乙太網路路)，dword 訪問）
raw = ocp_read(0xCD00, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 寫回（PUB）
ocp_write(0xCD00, MCU_PLA, BE_DWORD, val)
```

##### `0xD000` PLA_BACKUP　[公開]

- **域**：PLA(乙太網路路)　**訪問寬度**：dword　**屬性**：公開
- **功能**：出廠預設 MAC 備份暫存器，儲存 OTP/EEPROM 自動載入的硬體預設位址；IDR 丟失時可從此恢復。

**操作舉例**

```python
# 讀 PLA_BACKUP @ 0xD000（PLA(乙太網路路)，dword 訪問）
raw = ocp_read(0xD000, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 寫回（PUB）
ocp_write(0xD000, MCU_PLA, BE_DWORD, val)
```

##### `0xE800` PLA_RSTTALLY　[私有]

- **域**：PLA(乙太網路路)　**訪問寬度**：dword　**屬性**：私有
- **功能**：統計計數器復位。TALLY_RESET 清零 tally。

| 位段 | 值 |
|---|---|
| TALLY_RESET | 0x0001 |

**操作舉例**

```python
# 讀 PLA_RSTTALLY @ 0xE800（PLA(乙太網路路)，dword 訪問）
raw = ocp_read(0xE800, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 TALLY_RESET（讀-改-寫，保持其餘位不變）
ocp_write(0xE800, MCU_PLA, BE_DWORD, val | TALLY_RESET)
```

##### `0xE813` PLA_CR　[公開]

- **域**：PLA(乙太網路路)　**訪問寬度**：byte　**屬性**：公開
- **功能**：命令暫存器。CR_RST 復位；CR_RE 接收使能；CR_TE 傳送使能。

| 位段 | 值 |
|---|---|
| CR_RST | 0x10 |
| CR_RE | 0x08 |
| CR_TE | 0x04 |

**操作舉例**

```python
# 讀 PLA_CR @ 0xE813（PLA(乙太網路路)，byte 訪問）
raw = ocp_read(0xE813, MCU_PLA, BE_BYTE, 1)
val = raw[0]
# 置位 CR_RST（讀-改-寫，保持其餘位不變）
ocp_write(0xE813, MCU_PLA, BE_BYTE, val | CR_RST)
```

##### `0xE81C` PLA_CRWECR　[私有]

- **域**：PLA(乙太網路路)　**訪問寬度**：byte　**屬性**：私有
- **功能**：設定寫使能/CR 寫控制。CRWECR_CONFIG 允許設定；CRWECR_NORAML 普通模式。

| 位段 | 值 |
|---|---|
| CRWECR_NORAML | 0x00 |
| CRWECR_CONFIG | 0xc0 |

**操作舉例**

```python
# 讀 PLA_CRWECR @ 0xE81C（PLA(乙太網路路)，byte 訪問）
raw = ocp_read(0xE81C, MCU_PLA, BE_BYTE, 1)
val = raw[0]
# 置位 CRWECR_NORAML（讀-改-寫，保持其餘位不變）
ocp_write(0xE81C, MCU_PLA, BE_BYTE, val | CRWECR_NORAML)
```

##### `0xE81E` PLA_CONFIG12　[私有]

- **域**：PLA(乙太網路路)　**訪問寬度**：dword　**屬性**：私有
- **功能**：MAC 設定暫存器1/2（速度、雙工、鏈路等基礎設定）。

**操作舉例**

```python
# 讀 PLA_CONFIG12 @ 0xE81E（PLA(乙太網路路)，dword 訪問）
raw = ocp_read(0xE81E, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 寫回（PRV）
ocp_write(0xE81E, MCU_PLA, BE_DWORD, val)
```

##### `0xE820` PLA_CONFIG34　[私有]

- **域**：PLA(乙太網路路)　**訪問寬度**：word　**屬性**：私有
- **功能**：MAC 設定暫存器3/4。LINK_ON_WAKE_EN/LINK_OFF_WAKE_EN 鏈路上下喚醒使能。

| 位段 | 值 |
|---|---|
| LINK_ON_WAKE_EN | 0x0010 |
| LINK_OFF_WAKE_EN | 0x0008 |

**操作舉例**

```python
# 讀 PLA_CONFIG34 @ 0xE820（PLA(乙太網路路)，word 訪問）
raw = ocp_read(0xE820, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 置位 LINK_ON_WAKE_EN（讀-改-寫，保持其餘位不變）
ocp_write(0xE820, MCU_PLA, BE_WORD, val | LINK_ON_WAKE_EN)
```

##### `0xE822` PLA_CONFIG5　[私有]

- **域**：PLA(乙太網路路)　**訪問寬度**：word　**屬性**：私有
- **功能**：MAC 設定暫存器5。BWF/MWF/UWF_EN 廣播/多播/單播喚醒幀；SPI_EN 使能 SPI；LAN_WAKE_EN 區域網喚醒。

| 位段 | 值 |
|---|---|
| BWF_EN | 0x0040 |
| MWF_EN | 0x0020 |
| UWF_EN | 0x0010 |
| SPI_EN | BIT(3) |
| LAN_WAKE_EN | 0x0002 |

**操作舉例**

```python
# 讀 PLA_CONFIG5 @ 0xE822（PLA(乙太網路路)，word 訪問）
raw = ocp_read(0xE822, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 置位 BWF_EN（讀-改-寫，保持其餘位不變）
ocp_write(0xE822, MCU_PLA, BE_WORD, val | BWF_EN)
```

##### `0xE854` PLA_CPCR　[私有]

- **域**：PLA(乙太網路路)　**訪問寬度**：dword　**屬性**：私有
- **功能**：C+ 命令暫存器。FLOW_CTRL_EN 使能流控；CPCR_RX_VLAN 接收 VLAN 處理。

| 位段 | 值 |
|---|---|
| FLOW_CTRL_EN | BIT(0) |
| CPCR_RX_VLAN | 0x0040 |

**操作舉例**

```python
# 讀 PLA_CPCR @ 0xE854（PLA(乙太網路路)，dword 訪問）
raw = ocp_read(0xE854, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 FLOW_CTRL_EN（讀-改-寫，保持其餘位不變）
ocp_write(0xE854, MCU_PLA, BE_DWORD, val | FLOW_CTRL_EN)
```

##### `0xE858` PLA_MISC_0　[私有]

- **域**：PLA(乙太網路路)　**訪問寬度**：dword　**屬性**：私有
- **功能**：MAC 雜項控制0。

**操作舉例**

```python
# 讀 PLA_MISC_0 @ 0xE858（PLA(乙太網路路)，dword 訪問）
raw = ocp_read(0xE858, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 寫回（PRV）
ocp_write(0xE858, MCU_PLA, BE_DWORD, val)
```

##### `0xE85A` PLA_MISC_1　[私有]

- **域**：PLA(乙太網路路)　**訪問寬度**：dword　**屬性**：私有
- **功能**：MAC 雜項控制1。RXDY_GATED_EN 使能接收就緒時脈門控。

| 位段 | 值 |
|---|---|
| RXDY_GATED_EN | 0x0008 |

**操作舉例**

```python
# 讀 PLA_MISC_1 @ 0xE85A（PLA(乙太網路路)，dword 訪問）
raw = ocp_read(0xE85A, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 RXDY_GATED_EN（讀-改-寫，保持其餘位不變）
ocp_write(0xE85A, MCU_PLA, BE_DWORD, val | RXDY_GATED_EN)
```

##### `0xE890` PLA_TALLYCNT　[私有]

- **域**：PLA(乙太網路路)　**訪問寬度**：dword　**屬性**：私有
- **功能**：網路統計計數器組（收發 OK/錯誤/廣播/多播等）。

**操作舉例**

```python
# 讀 PLA_TALLYCNT @ 0xE890（PLA(乙太網路路)，dword 訪問）
raw = ocp_read(0xE890, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 寫回（PRV）
ocp_write(0xE890, MCU_PLA, BE_DWORD, val)
```

##### `0xE90A` PLA_CONFIG6　[私有]

- **域**：PLA(乙太網路路)　**訪問寬度**：dword　**屬性**：私有
- **功能**：MAC 設定暫存器6。LANWAKE_CLR_EN 控制喚醒清除。

| 位段 | 值 |
|---|---|
| LANWAKE_CLR_EN | BIT(0) |

**操作舉例**

```python
# 讀 PLA_CONFIG6 @ 0xE90A（PLA(乙太網路路)，dword 訪問）
raw = ocp_read(0xE90A, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 LANWAKE_CLR_EN（讀-改-寫，保持其餘位不變）
ocp_write(0xE90A, MCU_PLA, BE_DWORD, val | LANWAKE_CLR_EN)
```

##### `0xE952` PLA_USB_CFG　[私有]

- **域**：PLA(乙太網路路)　**訪問寬度**：dword　**屬性**：私有
- **功能**：MAC/USB 設定。EN_G_LIP/EN_XG_LIP 使能 5G/10G 低功耗空閒(LIP)。

| 位段 | 值 |
|---|---|
| EN_XG_LIP | BIT(1) |
| EN_G_LIP | BIT(2) |

**操作舉例**

```python
# 讀 PLA_USB_CFG @ 0xE952（PLA(乙太網路路)，dword 訪問）
raw = ocp_read(0xE952, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 EN_XG_LIP（讀-改-寫，保持其餘位不變）
ocp_write(0xE952, MCU_PLA, BE_DWORD, val | EN_XG_LIP)
```

#### G3 收發 FIFO 控制（11 項）

##### `0xC0A0` PLA_RXFIFO_CTRL0　[私有]

- **域**：PLA(乙太網路路)　**訪問寬度**：byte/dword　**屬性**：私有
- **功能**：接收 FIFO 控制0，設定閾值1（NORMAL/OOB 兩種閾值）。

| 位段 | 值 |
|---|---|
| RXFIFO_THR1_NORMAL | 0x00080002 |
| RXFIFO_THR1_OOB | 0x01800003 |

**操作舉例**

```python
# 讀 PLA_RXFIFO_CTRL0 @ 0xC0A0（PLA(乙太網路路)，byte/dword 訪問）
raw = ocp_read(0xC0A0, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 RXFIFO_THR1_NORMAL（讀-改-寫，保持其餘位不變）
ocp_write(0xC0A0, MCU_PLA, BE_DWORD, val | RXFIFO_THR1_NORMAL)
```

##### `0xC0A2` PLA_RXFIFO_FULL　[私有]

- **域**：PLA(乙太網路路)　**訪問寬度**：byte/word　**屬性**：私有
- **功能**：接收 FIFO 滿閾值，RXFIFO_FULL_MASK 設定滿水位。

| 位段 | 值 |
|---|---|
| RXFIFO_FULL_MASK | 0xfff |

**操作舉例**

```python
# 讀 PLA_RXFIFO_FULL @ 0xC0A2（PLA(乙太網路路)，byte/word 訪問）
raw = ocp_read(0xC0A2, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 RXFIFO_FULL_MASK（讀-改-寫，保持其餘位不變）
ocp_write(0xC0A2, MCU_PLA, BE_DWORD, val | RXFIFO_FULL_MASK)
```

##### `0xC0A4` PLA_RXFIFO_CTRL1　[私有]

- **域**：PLA(乙太網路路)　**訪問寬度**：dword/word　**屬性**：私有
- **功能**：接收 FIFO 控制1，閾值2（FULL/HIGH/OOB/NORMAL）。

| 位段 | 值 |
|---|---|
| RXFIFO_THR2_FULL | 0x00000060 |
| RXFIFO_THR2_HIGH | 0x00000038 |
| RXFIFO_THR2_OOB | 0x0000004a |
| RXFIFO_THR2_NORMAL | 0x00a0 |

**操作舉例**

```python
# 讀 PLA_RXFIFO_CTRL1 @ 0xC0A4（PLA(乙太網路路)，dword/word 訪問）
raw = ocp_read(0xC0A4, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 RXFIFO_THR2_FULL（讀-改-寫，保持其餘位不變）
ocp_write(0xC0A4, MCU_PLA, BE_DWORD, val | RXFIFO_THR2_FULL)
```

##### `0xC0A6` PLA_RX_FIFO_FULL　[私有]

- **域**：PLA(乙太網路路)　**訪問寬度**：word　**屬性**：私有
- **功能**：接收 FIFO 滿狀態/閾值暫存器。

**操作舉例**

```python
# 讀 PLA_RX_FIFO_FULL @ 0xC0A6（PLA(乙太網路路)，word 訪問）
raw = ocp_read(0xC0A6, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 寫回（PRV）
ocp_write(0xC0A6, MCU_PLA, BE_WORD, val)
```

##### `0xC0A8` PLA_RXFIFO_CTRL2　[私有]

- **域**：PLA(乙太網路路)　**訪問寬度**：dword/word　**屬性**：私有
- **功能**：接收 FIFO 控制2，閾值3（多檔水位）。

| 位段 | 值 |
|---|---|
| RXFIFO_THR3_FULL | 0x00000078 |
| RXFIFO_THR3_HIGH | 0x00000048 |
| RXFIFO_THR3_OOB | 0x0000005a |
| RXFIFO_THR3_NORMAL | 0x0110 |

**操作舉例**

```python
# 讀 PLA_RXFIFO_CTRL2 @ 0xC0A8（PLA(乙太網路路)，dword/word 訪問）
raw = ocp_read(0xC0A8, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 RXFIFO_THR3_FULL（讀-改-寫，保持其餘位不變）
ocp_write(0xC0A8, MCU_PLA, BE_DWORD, val | RXFIFO_THR3_FULL)
```

##### `0xC0AA` PLA_RX_FIFO_EMPTY　[私有]

- **域**：PLA(乙太網路路)　**訪問寬度**：word　**屬性**：私有
- **功能**：接收 FIFO 空閾值/狀態暫存器。

**操作舉例**

```python
# 讀 PLA_RX_FIFO_EMPTY @ 0xC0AA（PLA(乙太網路路)，word 訪問）
raw = ocp_read(0xC0AA, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 寫回（PRV）
ocp_write(0xC0AA, MCU_PLA, BE_WORD, val)
```

##### `0xE610` PLA_TCR0　[公開]

- **域**：PLA(乙太網路路)　**訪問寬度**：word　**屬性**：公開
- **功能**：傳送設定暫存器0。TCR0_TX_EMPTY 傳送空；TCR0_AUTO_FIFO 自動 FIFO 管理。

| 位段 | 值 |
|---|---|
| TCR0_TX_EMPTY | 0x0800 |
| TCR0_AUTO_FIFO | 0x0080 |

**操作舉例**

```python
# 讀 PLA_TCR0 @ 0xE610（PLA(乙太網路路)，word 訪問）
raw = ocp_read(0xE610, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 置位 TCR0_TX_EMPTY（讀-改-寫，保持其餘位不變）
ocp_write(0xE610, MCU_PLA, BE_WORD, val | TCR0_TX_EMPTY)
```

##### `0xE612` PLA_TCR1　[私有]

- **域**：PLA(乙太網路路)　**訪問寬度**：dword　**屬性**：私有
- **功能**：傳送設定暫存器1。VERSION_MASK 取版本；IFG_MASK 設定幀間間隔(96/144ns)。

| 位段 | 值 |
|---|---|
| VERSION_MASK | 0x7cf0 |
| IFG_MASK | (BIT(3) | BIT(9) | BIT(8)) |
| IFG_144NS | BIT(9) |
| IFG_96NS | (BIT(9) | BIT(8)) |

**操作舉例**

```python
# 讀 PLA_TCR1 @ 0xE612（PLA(乙太網路路)，dword 訪問）
raw = ocp_read(0xE612, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 VERSION_MASK（讀-改-寫，保持其餘位不變）
ocp_write(0xE612, MCU_PLA, BE_DWORD, val | VERSION_MASK)
```

##### `0xE615` PLA_MTPS　[私有]

- **域**：PLA(乙太網路路)　**訪問寬度**：byte　**屬性**：私有
- **功能**：傳送多包/介質選擇。MTPS_JUMBO/DEFAULT 設定 jumbo 與預設的 FIFO 包閾值。

| 位段 | 值 |
|---|---|
| MTPS_JUMBO | (12 * 1024 / 64) |
| MTPS_DEFAULT | (6 * 1024 / 64) |

**操作舉例**

```python
# 讀 PLA_MTPS @ 0xE615（PLA(乙太網路路)，byte 訪問）
raw = ocp_read(0xE615, MCU_PLA, BE_BYTE, 1)
val = raw[0]
# 置位 MTPS_JUMBO（讀-改-寫，保持其餘位不變）
ocp_write(0xE615, MCU_PLA, BE_BYTE, val | MTPS_JUMBO)
```

##### `0xE618` PLA_TXFIFO_CTRL　[私有]

- **域**：PLA(乙太網路路)　**訪問寬度**：dword/word　**屬性**：私有
- **功能**：傳送 FIFO 控制，設定傳送閾值（NORMAL/NORMAL2）。

| 位段 | 值 |
|---|---|
| TXFIFO_THR_NORMAL | 0x00400008 |
| TXFIFO_THR_NORMAL2 | 0x01000008 |

**操作舉例**

```python
# 讀 PLA_TXFIFO_CTRL @ 0xE618（PLA(乙太網路路)，dword/word 訪問）
raw = ocp_read(0xE618, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 TXFIFO_THR_NORMAL（讀-改-寫，保持其餘位不變）
ocp_write(0xE618, MCU_PLA, BE_DWORD, val | TXFIFO_THR_NORMAL)
```

##### `0xE61A` PLA_TXFIFO_FULL　[私有]

- **域**：PLA(乙太網路路)　**訪問寬度**：word　**屬性**：私有
- **功能**：傳送 FIFO 滿閾值/狀態暫存器。

**操作舉例**

```python
# 讀 PLA_TXFIFO_FULL @ 0xE61A（PLA(乙太網路路)，word 訪問）
raw = ocp_read(0xE61A, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 寫回（PRV）
ocp_write(0xE61A, MCU_PLA, BE_WORD, val)
```

#### G4 PHY 訪問與狀態（MDIO/間接/tgphy）（27 項）

##### `0xA400` OCP_BASE_MII　[私有]

- **域**：SRAM/間接　**訪問寬度**：dword　**屬性**：私有
- **功能**：標準 MII/MDIO 暫存器組的 OCP 對映基址(0xA400)。Clause22 暫存器按 reg*2 偏移訪問。

**操作舉例**

```python
# 讀 OCP_BASE_MII @ 0xA400（SRAM/間接，dword 訪問）
raw = ocp_read(0xA400, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 寫回（PRV）
ocp_write(0xA400, MCU_USB, BE_DWORD, val)
```

##### `0xA420` OCP_PHY_STATUS　[私有]

- **域**：SRAM/間接　**訪問寬度**：dword　**屬性**：私有
- **功能**：PHY 全域性狀態機。PHY_STAT_MASK 取狀態：EXT_INIT(擴充初始化)、LAN_ON(鏈路正常)、PWRDN(斷電)等。

| 位段 | 值 |
|---|---|
| PHY_STAT_MASK | 0x0007 |
| PHY_STAT_EXT_INIT | 2 |
| PHY_STAT_LAN_ON | 3 |
| PHY_STAT_PWRDN | 5 |

**操作舉例**

```python
# 讀 OCP_PHY_STATUS @ 0xA420（SRAM/間接，dword 訪問）
raw = ocp_read(0xA420, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 PHY_STAT_MASK（讀-改-寫，保持其餘位不變）
ocp_write(0xA420, MCU_USB, BE_DWORD, val | PHY_STAT_MASK)
```

##### `0xA424` OCP_INTR_EN　[私有]

- **域**：SRAM/間接　**訪問寬度**：dword　**屬性**：私有
- **功能**：PHY 中斷使能。INTR_SPEED_FORCE 強制速度相關中斷。

| 位段 | 值 |
|---|---|
| INTR_SPEED_FORCE | BIT(3) |

**操作舉例**

```python
# 讀 OCP_INTR_EN @ 0xA424（SRAM/間接，dword 訪問）
raw = ocp_read(0xA424, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 INTR_SPEED_FORCE（讀-改-寫，保持其餘位不變）
ocp_write(0xA424, MCU_USB, BE_DWORD, val | INTR_SPEED_FORCE)
```

##### `0xA42C` OCP_NCTL_CFG　[私有]

- **域**：SRAM/間接　**訪問寬度**：dword　**屬性**：私有
- **功能**：NIC/模擬控制設定。PGA_RETURN_EN 使能可程式設計增益放大器返回路徑。

| 位段 | 值 |
|---|---|
| PGA_RETURN_EN | BIT(1) |

**操作舉例**

```python
# 讀 OCP_NCTL_CFG @ 0xA42C（SRAM/間接，dword 訪問）
raw = ocp_read(0xA42C, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 PGA_RETURN_EN（讀-改-寫，保持其餘位不變）
ocp_write(0xA42C, MCU_USB, BE_DWORD, val | PGA_RETURN_EN)
```

##### `0xA436` OCP_SRAM_ADDR　[私有]

- **域**：SRAM/間接　**訪問寬度**：dword　**屬性**：私有
- **功能**：PHY SRAM 間接訪問位址暫存器。

**操作舉例**

```python
# 讀 OCP_SRAM_ADDR @ 0xA436（SRAM/間接，dword 訪問）
raw = ocp_read(0xA436, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 寫回（PRV）
ocp_write(0xA436, MCU_USB, BE_DWORD, val)
```

##### `0xA438` OCP_SRAM_DATA　[私有]

- **域**：SRAM/間接　**訪問寬度**：dword　**屬性**：私有
- **功能**：PHY SRAM 間接訪問資料暫存器，配合 addr 讀寫 PHY 內部 SRAM。

**操作舉例**

```python
# 讀 OCP_SRAM_DATA @ 0xA438（SRAM/間接，dword 訪問）
raw = ocp_read(0xA438, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 寫回（PRV）
ocp_write(0xA438, MCU_USB, BE_DWORD, val)
```

##### `0xA5D4` OCP_10GBT_CTRL　[私有]

- **域**：SRAM/間接　**訪問寬度**：dword　**屬性**：私有
- **功能**：多速率/10G BASE-T 控制。RTL_ADV2_5G_F_R 通告 2.5G 能力。

| 位段 | 值 |
|---|---|
| RTL_ADV2_5G_F_R | BIT(5) |

**操作舉例**

```python
# 讀 OCP_10GBT_CTRL @ 0xA5D4（SRAM/間接，dword 訪問）
raw = ocp_read(0xA5D4, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 RTL_ADV2_5G_F_R（讀-改-寫，保持其餘位不變）
ocp_write(0xA5D4, MCU_USB, BE_DWORD, val | RTL_ADV2_5G_F_R)
```

##### `0xA5D6` OCP_10GBT_STAT　[私有]

- **域**：SRAM/間接　**訪問寬度**：dword　**屬性**：私有
- **功能**：多速率/10G BASE-T 狀態暫存器。

**操作舉例**

```python
# 讀 OCP_10GBT_STAT @ 0xA5D6（SRAM/間接，dword 訪問）
raw = ocp_read(0xA5D6, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 寫回（PRV）
ocp_write(0xA5D6, MCU_USB, BE_DWORD, val)
```

##### `0xA708` OCP_PHY_STATE　[私有]

- **域**：SRAM/間接　**訪問寬度**：dword　**屬性**：私有
- **功能**：PHY 狀態。TXDIS_STATE 傳送禁止狀態；ABD_STATE 模擬/偏置狀態。

| 位段 | 值 |
|---|---|
| TXDIS_STATE | 0x01 |
| ABD_STATE | 0x02 |

**操作舉例**

```python
# 讀 OCP_PHY_STATE @ 0xA708（SRAM/間接，dword 訪問）
raw = ocp_read(0xA708, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 TXDIS_STATE（讀-改-寫，保持其餘位不變）
ocp_write(0xA708, MCU_USB, BE_DWORD, val | TXDIS_STATE)
```

##### `0xB800` OCP_PHY_PATCH_STAT　[私有]

- **域**：SRAM/間接　**訪問寬度**：dword　**屬性**：私有
- **功能**：PHY 補丁狀態。PATCH_READY 表示 ramcode 補丁就緒。

| 位段 | 值 |
|---|---|
| PATCH_READY | BIT(6) |

**操作舉例**

```python
# 讀 OCP_PHY_PATCH_STAT @ 0xB800（SRAM/間接，dword 訪問）
raw = ocp_read(0xB800, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 PATCH_READY（讀-改-寫，保持其餘位不變）
ocp_write(0xB800, MCU_USB, BE_DWORD, val | PATCH_READY)
```

##### `0xB820` OCP_PHY_PATCH_CMD　[私有]

- **域**：SRAM/間接　**訪問寬度**：dword　**屬性**：私有
- **功能**：PHY 補丁命令。PATCH_REQUEST 請求載入/執行 ramcode。

| 位段 | 值 |
|---|---|
| PATCH_REQUEST | BIT(4) |

**操作舉例**

```python
# 讀 OCP_PHY_PATCH_CMD @ 0xB820（SRAM/間接，dword 訪問）
raw = ocp_read(0xB820, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 PATCH_REQUEST（讀-改-寫，保持其餘位不變）
ocp_write(0xB820, MCU_USB, BE_DWORD, val | PATCH_REQUEST)
```

##### `0xB82E` OCP_PHY_LOCK　[私有]

- **域**：SRAM/間接　**訪問寬度**：dword　**屬性**：私有
- **功能**：PHY 補丁鎖。PATCH_LOCK 鎖定補丁載入狀態。

| 位段 | 值 |
|---|---|
| PATCH_LOCK | BIT(0) |

**操作舉例**

```python
# 讀 OCP_PHY_LOCK @ 0xB82E（SRAM/間接，dword 訪問）
raw = ocp_read(0xB82E, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 PATCH_LOCK（讀-改-寫，保持其餘位不變）
ocp_write(0xB82E, MCU_USB, BE_DWORD, val | PATCH_LOCK)
```

##### `0xB87C` OCP_SRAM2_ADDR　[私有]

- **域**：SRAM/間接　**訪問寬度**：dword　**屬性**：私有
- **功能**：第二組 PHY SRAM 間接訪問位址。

**操作舉例**

```python
# 讀 OCP_SRAM2_ADDR @ 0xB87C（SRAM/間接，dword 訪問）
raw = ocp_read(0xB87C, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 寫回（PRV）
ocp_write(0xB87C, MCU_USB, BE_DWORD, val)
```

##### `0xB87E` OCP_SRAM2_DATA　[私有]

- **域**：SRAM/間接　**訪問寬度**：dword　**屬性**：私有
- **功能**：第二組 PHY SRAM 間接訪問資料。

**操作舉例**

```python
# 讀 OCP_SRAM2_DATA @ 0xB87E（SRAM/間接，dword 訪問）
raw = ocp_read(0xB87E, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 寫回（PRV）
ocp_write(0xB87E, MCU_USB, BE_DWORD, val)
```

##### `0xD284` USB_GPHY_CTRL　[私有]

- **域**：USB　**訪問寬度**：word　**屬性**：私有
- **功能**：GPHY 控制。GPHY_PATCH_DONE 補丁完成；BYPASS_FLASH 旁路 Flash；BACKUP_RESTRORE 備份恢復。

| 位段 | 值 |
|---|---|
| GPHY_PATCH_DONE | BIT(2) |
| BYPASS_FLASH | BIT(5) |
| BACKUP_RESTRORE | BIT(6) |

**操作舉例**

```python
# 讀 USB_GPHY_CTRL @ 0xD284（USB，word 訪問）
raw = ocp_read(0xD284, MCU_USB, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 置位 GPHY_PATCH_DONE（讀-改-寫，保持其餘位不變）
ocp_write(0xD284, MCU_USB, BE_WORD, val | GPHY_PATCH_DONE)
```

##### `0xD398` PLA_EXTRA_STATUS　[私有]

- **域**：PLA(乙太網路路)　**訪問寬度**：word　**屬性**：私有
- **功能**：額外狀態。CUR_LINK_OK 鏈路正常；LINK_CHANGE_FLAG 鏈路變化；U3P3_CHECK_EN；POLL_LINK_CHG。

| 位段 | 值 |
|---|---|
| CUR_LINK_OK | BIT(15) |
| U3P3_CHECK_EN | BIT(7) |
| LINK_CHANGE_FLAG | BIT(8) |
| POLL_LINK_CHG | BIT(0) |

**操作舉例**

```python
# 讀 PLA_EXTRA_STATUS @ 0xD398（PLA(乙太網路路)，word 訪問）
raw = ocp_read(0xD398, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 置位 CUR_LINK_OK（讀-改-寫，保持其餘位不變）
ocp_write(0xD398, MCU_PLA, BE_WORD, val | CUR_LINK_OK)
```

##### `0xD3AE` PLA_GPHY_CTRL　[私有]

- **域**：PLA(乙太網路路)　**訪問寬度**：word　**屬性**：私有
- **功能**：GPHY 控制。GPHY_FLASH 指示外部 SPI Flash 存在。

| 位段 | 值 |
|---|---|
| GPHY_FLASH | BIT(1) |

**操作舉例**

```python
# 讀 PLA_GPHY_CTRL @ 0xD3AE（PLA(乙太網路路)，word 訪問）
raw = ocp_read(0xD3AE, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 置位 GPHY_FLASH（讀-改-寫，保持其餘位不變）
ocp_write(0xD3AE, MCU_PLA, BE_WORD, val | GPHY_FLASH)
```

##### `0xD630` USB_TGPHY_ADDR　[私有]

- **域**：USB　**訪問寬度**：word　**屬性**：私有
- **功能**：2.5G/高速 PHY(tgphy)間接訪問位址。

**操作舉例**

```python
# 讀 USB_TGPHY_ADDR @ 0xD630（USB，word 訪問）
raw = ocp_read(0xD630, MCU_USB, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 寫回（PRV）
ocp_write(0xD630, MCU_USB, BE_WORD, val)
```

##### `0xD632` USB_TGPHY_DATA　[私有]

- **域**：USB　**訪問寬度**：word　**屬性**：私有
- **功能**：tgphy 間接訪問資料。

**操作舉例**

```python
# 讀 USB_TGPHY_DATA @ 0xD632（USB，word 訪問）
raw = ocp_read(0xD632, MCU_USB, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 寫回（PRV）
ocp_write(0xD632, MCU_USB, BE_WORD, val)
```

##### `0xD634` USB_TGPHY_CMD　[私有]

- **域**：USB　**訪問寬度**：word　**屬性**：私有
- **功能**：tgphy 訪問命令。TGPHY_CMD_BUSY/WR 忙與寫控制。

| 位段 | 值 |
|---|---|
| TGPHY_CMD_BUSY | BIT(0) |
| TGPHY_CMD_WR | BIT(1) |

**操作舉例**

```python
# 讀 USB_TGPHY_CMD @ 0xD634（USB，word 訪問）
raw = ocp_read(0xD634, MCU_USB, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 置位 TGPHY_CMD_BUSY（讀-改-寫，保持其餘位不變）
ocp_write(0xD634, MCU_USB, BE_WORD, val | TGPHY_CMD_BUSY)
```

##### `0xDC48` PLA_PKG_DET　[私有]

- **域**：PLA(乙太網路路)　**訪問寬度**：dword　**屬性**：私有
- **功能**：封裝檢測。PKG_MASK 取封裝標識（如區分 QFN68/QFN100）。

| 位段 | 值 |
|---|---|
| PKG_MASK | 0x1e |

**操作舉例**

```python
# 讀 PLA_PKG_DET @ 0xDC48（PLA(乙太網路路)，dword 訪問）
raw = ocp_read(0xDC48, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 PKG_MASK（讀-改-寫，保持其餘位不變）
ocp_write(0xDC48, MCU_PLA, BE_DWORD, val | PKG_MASK)
```

##### `0xDC6A` PLA_POL_GPIO_CTRL　[私有]

- **域**：PLA(乙太網路路)　**訪問寬度**：word　**屬性**：私有
- **功能**：GPIO/PHY 補丁控制。POL_GPHY_PATCH 觸發 PHY 補丁；DACK_DET_EN 應答檢測。

| 位段 | 值 |
|---|---|
| DACK_DET_EN | BIT(15) |
| POL_GPHY_PATCH | BIT(4) |

**操作舉例**

```python
# 讀 PLA_POL_GPIO_CTRL @ 0xDC6A（PLA(乙太網路路)，word 訪問）
raw = ocp_read(0xDC6A, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 置位 DACK_DET_EN（讀-改-寫，保持其餘位不變）
ocp_write(0xDC6A, MCU_PLA, BE_WORD, val | DACK_DET_EN)
```

##### `0xDE00` PLA_PHYAR　[公開]

- **域**：PLA(乙太網路路)　**訪問寬度**：dword　**屬性**：公開
- **功能**：PHY 訪問暫存器(MDIO)，寫 PHYAR_FLAG 觸發，對內部 PHY 執行 Clause22 暫存器讀寫。

| 位段 | 值 |
|---|---|
| PHYAR_FLAG | 0x80000000 |

**操作舉例**

```python
# 讀 PLA_PHYAR @ 0xDE00（PLA(乙太網路路)，dword 訪問）
raw = ocp_read(0xDE00, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 PHYAR_FLAG（讀-改-寫，保持其餘位不變）
ocp_write(0xDE00, MCU_PLA, BE_DWORD, val | PHYAR_FLAG)
```

##### `0xE022` PLA_GPHY_INTR_IMR　[私有]

- **域**：PLA(乙太網路路)　**訪問寬度**：word　**屬性**：私有
- **功能**：GPHY 中斷遮蔽。GPHY_STS_MSK 狀態遮蔽；SPEED_DOWN_MSK 降速；SPDWN_RXDV_MSK/SPDWN_LINKCHG_MSK 接收就緒與鏈路變化遮蔽。

| 位段 | 值 |
|---|---|
| GPHY_STS_MSK | 0x0001 |
| SPEED_DOWN_MSK | 0x0002 |
| SPDWN_RXDV_MSK | 0x0004 |
| SPDWN_LINKCHG_MSK | 0x0008 |

**操作舉例**

```python
# 讀 PLA_GPHY_INTR_IMR @ 0xE022（PLA(乙太網路路)，word 訪問）
raw = ocp_read(0xE022, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 置位 GPHY_STS_MSK（讀-改-寫，保持其餘位不變）
ocp_write(0xE022, MCU_PLA, BE_WORD, val | GPHY_STS_MSK)
```

##### `0xE86C` PLA_OCP_GPHY_BASE　[私有]

- **域**：PLA(乙太網路路)　**訪問寬度**：word　**屬性**：私有
- **功能**：GPHY 私有暫存器間接訪問的頁基址選擇，配合 0xB000 視窗訪問廠商 PHY 擴充暫存器。

**操作舉例**

```python
# 讀 PLA_OCP_GPHY_BASE @ 0xE86C（PLA(乙太網路路)，word 訪問）
raw = ocp_read(0xE86C, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 寫回（PRV）
ocp_write(0xE86C, MCU_PLA, BE_WORD, val)
```

##### `0xE8DE` PLA_SFF_STS_7　[私有]

- **域**：PLA(乙太網路路)　**訪問寬度**：dword　**屬性**：私有
- **功能**：特殊功能狀態。RE_INIT_LL 重新初始化鏈路；MCU_BORW_EN MCU 緩衝/讀寫使能。

| 位段 | 值 |
|---|---|
| RE_INIT_LL | 0x8000 |
| MCU_BORW_EN | 0x4000 |

**操作舉例**

```python
# 讀 PLA_SFF_STS_7 @ 0xE8DE（PLA(乙太網路路)，dword 訪問）
raw = ocp_read(0xE8DE, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 RE_INIT_LL（讀-改-寫，保持其餘位不變）
ocp_write(0xE8DE, MCU_PLA, BE_DWORD, val | RE_INIT_LL)
```

##### `0xE908` PLA_PHYSTATUS　[公開]

- **域**：PLA(乙太網路路)　**訪問寬度**：word　**屬性**：公開
- **功能**：PHY 狀態暫存器，反映鏈路、速度、雙工、收發狀態等。

**操作舉例**

```python
# 讀 PLA_PHYSTATUS @ 0xE908（PLA(乙太網路路)，word 訪問）
raw = ocp_read(0xE908, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 寫回（PUB）
ocp_write(0xE908, MCU_PLA, BE_WORD, val)
```

#### G5 電源、時脈與電源域（14 項）

##### `0xA430` OCP_POWER_CFG　[私有]

- **域**：SRAM/間接　**訪問寬度**：dword　**屬性**：私有
- **功能**：PHY 電源設定。EN_ALDPS 使能自動鏈路下降節能；EN_10M_PLLOFF 允許 10M 關 PLL；EEE_CLKDIV_EN 使能 EEE 時脈分頻。

| 位段 | 值 |
|---|---|
| EEE_CLKDIV_EN | 0x8000 |
| EN_ALDPS | 0x0004 |
| EN_10M_PLLOFF | 0x0001 |

**操作舉例**

```python
# 讀 OCP_POWER_CFG @ 0xA430（SRAM/間接，dword 訪問）
raw = ocp_read(0xA430, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 EEE_CLKDIV_EN（讀-改-寫，保持其餘位不變）
ocp_write(0xA430, MCU_USB, BE_DWORD, val | EEE_CLKDIV_EN)
```

##### `0xA442` OCP_DOWN_SPEED　[私有]

- **域**：SRAM/間接　**訪問寬度**：dword　**屬性**：私有
- **功能**：降速/時脈設定。EN_EEE_* 控制各速率 EEE；EN_10M_CLKDIV 使能 10M 時脈分頻；EN_10M_BGOFF 關閉 10M 帶隙以省電。

| 位段 | 值 |
|---|---|
| EN_EEE_CMODE | BIT(14) |
| EN_EEE_1000 | BIT(13) |
| EN_EEE_100 | BIT(12) |
| EN_10M_CLKDIV | BIT(11) |
| EN_10M_BGOFF | 0x0080 |

**操作舉例**

```python
# 讀 OCP_DOWN_SPEED @ 0xA442（SRAM/間接，dword 訪問）
raw = ocp_read(0xA442, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 EN_EEE_CMODE（讀-改-寫，保持其餘位不變）
ocp_write(0xA442, MCU_USB, BE_DWORD, val | EN_EEE_CMODE)
```

##### `0xC416` OCP_SYSCLK_CFG　[私有]

- **域**：SRAM/間接　**訪問寬度**：dword　**屬性**：私有
- **功能**：系統時脈設定，控制系統時脈分頻/門控。

**操作舉例**

```python
# 讀 OCP_SYSCLK_CFG @ 0xC416（SRAM/間接，dword 訪問）
raw = ocp_read(0xC416, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 寫回（PRV）
ocp_write(0xC416, MCU_USB, BE_DWORD, val)
```

##### `0xD800` USB_UPS_CTRL　[私有]

- **域**：USB　**訪問寬度**：dword　**屬性**：私有
- **功能**：USB 節能(UPS)控制。POWER_CUT 使能電源切斷。

| 位段 | 值 |
|---|---|
| POWER_CUT | 0x0100 |

**操作舉例**

```python
# 讀 USB_UPS_CTRL @ 0xD800（USB，dword 訪問）
raw = ocp_read(0xD800, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 POWER_CUT（讀-改-寫，保持其餘位不變）
ocp_write(0xD800, MCU_USB, BE_DWORD, val | POWER_CUT)
```

##### `0xD80A` USB_POWER_CUT　[私有]

- **域**：USB　**訪問寬度**：dword　**屬性**：私有
- **功能**：電源切斷控制。PWR_EN 電源使能；PHASE2_EN 第二階段；UPS_EN/USP_PREWAKE 節能與預喚醒。

| 位段 | 值 |
|---|---|
| PWR_EN | 0x0001 |
| PHASE2_EN | 0x0008 |
| UPS_EN | BIT(4) |
| USP_PREWAKE | BIT(5) |

**操作舉例**

```python
# 讀 USB_POWER_CUT @ 0xD80A（USB，dword 訪問）
raw = ocp_read(0xD80A, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 PWR_EN（讀-改-寫，保持其餘位不變）
ocp_write(0xD80A, MCU_USB, BE_DWORD, val | PWR_EN)
```

##### `0xD81A` USB_MISC_0　[私有]

- **域**：USB　**訪問寬度**：word　**屬性**：私有
- **功能**：雜項0。PCUT_STATUS 電源切斷狀態；AD_MASK 模擬/斷電掩碼。

| 位段 | 值 |
|---|---|
| PCUT_STATUS | 0x0001 |
| AD_MASK | 0xfee0 |

**操作舉例**

```python
# 讀 USB_MISC_0 @ 0xD81A（USB，word 訪問）
raw = ocp_read(0xD81A, MCU_USB, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 置位 PCUT_STATUS（讀-改-寫，保持其餘位不變）
ocp_write(0xD81A, MCU_USB, BE_WORD, val | PCUT_STATUS)
```

##### `0xD81F` USB_MISC_1　[私有]

- **域**：USB　**訪問寬度**：byte　**屬性**：私有
- **功能**：雜項1。BD_MASK/BND_MASK/BL_MASK 各類斷電/繫結/空白掩碼。

| 位段 | 值 |
|---|---|
| BD_MASK | BIT(0) |
| BND_MASK | BIT(2) |
| BL_MASK | BIT(3) |

**操作舉例**

```python
# 讀 USB_MISC_1 @ 0xD81F（USB，byte 訪問）
raw = ocp_read(0xD81F, MCU_USB, BE_BYTE, 1)
val = raw[0]
# 置位 BD_MASK（讀-改-寫，保持其餘位不變）
ocp_write(0xD81F, MCU_USB, BE_BYTE, val | BD_MASK)
```

##### `0xD842` USB_UPS_CFG　[私有]

- **域**：USB　**訪問寬度**：word　**屬性**：私有
- **功能**：UPS 設定。SAW_CNT_1MS_MASK 1ms 計數；MID_REVERSE MDI 反轉控制。

| 位段 | 值 |
|---|---|
| SAW_CNT_1MS_MASK | 0x0fff |
| MID_REVERSE | BIT(5) |

**操作舉例**

```python
# 讀 USB_UPS_CFG @ 0xD842（USB，word 訪問）
raw = ocp_read(0xD842, MCU_USB, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 置位 SAW_CNT_1MS_MASK（讀-改-寫，保持其餘位不變）
ocp_write(0xD842, MCU_USB, BE_WORD, val | SAW_CNT_1MS_MASK)
```

##### `0xD848` USB_UPS_FLAGS　[私有]

- **域**：USB　**訪問寬度**：dword　**屬性**：私有
- **功能**：UPS 標誌集，集中使能：調諧、時脈分頻、ALDPS、各速率 EEE、Green、流控等（19 個標誌位）。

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

**操作舉例**

```python
# 讀 USB_UPS_FLAGS @ 0xD848（USB，dword 訪問）
raw = ocp_read(0xD848, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 UPS_FLAGS_R_TUNE（讀-改-寫，保持其餘位不變）
ocp_write(0xD848, MCU_USB, BE_DWORD, val | UPS_FLAGS_R_TUNE)
```

##### `0xE0C0` PLA_MAC_PWR_CTRL　[私有]

- **域**：PLA(乙太網路路)　**訪問寬度**：word　**屬性**：私有
- **功能**：MAC 電源控制1。D3_CLK_GATED_EN D3 時脈門控；MCU_CLK_RATIO 設定 MCU 時脈比例；ALDPS_SPDWN_RATIO 節能降速比例。

| 位段 | 值 |
|---|---|
| D3_CLK_GATED_EN | 0x00004000 |
| MCU_CLK_RATIO | 0x07010f07 |
| MCU_CLK_RATIO_MASK | 0x0f0f0f0f |
| ALDPS_SPDWN_RATIO | 0x0f87 |

**操作舉例**

```python
# 讀 PLA_MAC_PWR_CTRL @ 0xE0C0（PLA(乙太網路路)，word 訪問）
raw = ocp_read(0xE0C0, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 置位 D3_CLK_GATED_EN（讀-改-寫，保持其餘位不變）
ocp_write(0xE0C0, MCU_PLA, BE_WORD, val | D3_CLK_GATED_EN)
```

##### `0xE0CA` PLA_MAC_PWR_CTRL2　[私有]

- **域**：PLA(乙太網路路)　**訪問寬度**：dword　**屬性**：私有
- **功能**：MAC 電源控制2。MAC_CLK_SPDWN_EN MAC 時脈降速；EEE_SPDWN_RATIO EEE 降速比例。

| 位段 | 值 |
|---|---|
| EEE_SPDWN_RATIO | 0x8007 |
| MAC_CLK_SPDWN_EN | BIT(15) |
| EEE_SPDWN_RATIO_MASK | 0xff |

**操作舉例**

```python
# 讀 PLA_MAC_PWR_CTRL2 @ 0xE0CA（PLA(乙太網路路)，dword 訪問）
raw = ocp_read(0xE0CA, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 EEE_SPDWN_RATIO（讀-改-寫，保持其餘位不變）
ocp_write(0xE0CA, MCU_PLA, BE_DWORD, val | EEE_SPDWN_RATIO)
```

##### `0xE0CC` PLA_MAC_PWR_CTRL3　[私有]

- **域**：PLA(乙太網路路)　**訪問寬度**：dword　**屬性**：私有
- **功能**：MAC 電源控制3。各事件時脈降速使能：L1/U1U2/SUSPEND/PKT_AVAIL/MCU。

| 位段 | 值 |
|---|---|
| PLA_MCU_SPDWN_EN | BIT(14) |
| PKT_AVAIL_SPDWN_EN | 0x0100 |
| SUSPEND_SPDWN_EN | 0x0004 |
| U1U2_SPDWN_EN | 0x0002 |
| L1_SPDWN_EN | 0x0001 |

**操作舉例**

```python
# 讀 PLA_MAC_PWR_CTRL3 @ 0xE0CC（PLA(乙太網路路)，dword 訪問）
raw = ocp_read(0xE0CC, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 PLA_MCU_SPDWN_EN（讀-改-寫，保持其餘位不變）
ocp_write(0xE0CC, MCU_PLA, BE_DWORD, val | PLA_MCU_SPDWN_EN)
```

##### `0xE0CE` PLA_MAC_PWR_CTRL4　[私有]

- **域**：PLA(乙太網路路)　**訪問寬度**：dword　**屬性**：私有
- **功能**：MAC 電源控制4。多檔時脈/電源降速：EEE、TP1000/500/100、IDLE、RXDV、PWRSAVE、TX10M 空閒。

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

**操作舉例**

```python
# 讀 PLA_MAC_PWR_CTRL4 @ 0xE0CE（PLA(乙太網路路)，dword 訪問）
raw = ocp_read(0xE0CE, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 PWRSAVE_SPDWN_EN（讀-改-寫，保持其餘位不變）
ocp_write(0xE0CE, MCU_PLA, BE_DWORD, val | PWRSAVE_SPDWN_EN)
```

##### `0xE84C` PLA_PHY_PWR　[私有]

- **域**：PLA(乙太網路路)　**訪問寬度**：dword　**屬性**：私有
- **功能**：PHY 電源控制。TX_10M_IDLE_EN 10M 空閒節能；PFM_PWM_SWITCH 電源模式切換；TEST_IO_OFF 測試關斷。

| 位段 | 值 |
|---|---|
| TX_10M_IDLE_EN | 0x0080 |
| PFM_PWM_SWITCH | 0x0040 |
| TEST_IO_OFF | BIT(4) |

**操作舉例**

```python
# 讀 PLA_PHY_PWR @ 0xE84C（PLA(乙太網路路)，dword 訪問）
raw = ocp_read(0xE84C, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 TX_10M_IDLE_EN（讀-改-寫，保持其餘位不變）
ocp_write(0xE84C, MCU_PLA, BE_DWORD, val | TX_10M_IDLE_EN)
```

#### G6 USB 鏈路低功耗(LPM)與看門狗（10 項）

##### `0xB45E` USB_L1_CTRL　[私有]

- **域**：USB　**訪問寬度**：dword　**屬性**：私有
- **功能**：USB2.0 L1 鏈路電源管理控制。

**操作舉例**

```python
# 讀 USB_L1_CTRL @ 0xB45E（USB，dword 訪問）
raw = ocp_read(0xB45E, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 寫回（PRV）
ocp_write(0xB45E, MCU_USB, BE_DWORD, val)
```

##### `0xCFD8` USB_LPM_CONFIG　[私有]

- **域**：USB　**訪問寬度**：dword　**屬性**：私有
- **功能**：USB 鏈路電源設定。LPM_U1U2_EN 使能 U1/U2 低功耗。

| 位段 | 值 |
|---|---|
| LPM_U1U2_EN | BIT(0) |

**操作舉例**

```python
# 讀 USB_LPM_CONFIG @ 0xCFD8（USB，dword 訪問）
raw = ocp_read(0xCFD8, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 LPM_U1U2_EN（讀-改-寫，保持其餘位不變）
ocp_write(0xCFD8, MCU_USB, BE_DWORD, val | LPM_U1U2_EN)
```

##### `0xCFFF` USB_MISC_2　[私有]

- **域**：USB　**訪問寬度**：dword　**屬性**：私有
- **功能**：雜項2。UPS_NO_UPS 禁用 UPS；UPS_FORCE_PWR_DOWN 強制斷電。

| 位段 | 值 |
|---|---|
| UPS_NO_UPS | BIT(7) |
| UPS_FORCE_PWR_DOWN | BIT(0) |

**操作舉例**

```python
# 讀 USB_MISC_2 @ 0xCFFF（USB，dword 訪問）
raw = ocp_read(0xCFFF, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 UPS_NO_UPS（讀-改-寫，保持其餘位不變）
ocp_write(0xCFFF, MCU_USB, BE_DWORD, val | UPS_NO_UPS)
```

##### `0xD32A` USB_SPEED_OPTION　[私有]

- **域**：USB　**訪問寬度**：word　**屬性**：私有
- **功能**：速度/斷電選項。RG_PWRDN_EN 使能斷電；ALL_SPEED_OFF 關閉所有速率。

| 位段 | 值 |
|---|---|
| RG_PWRDN_EN | BIT(8) |
| ALL_SPEED_OFF | BIT(9) |

**操作舉例**

```python
# 讀 USB_SPEED_OPTION @ 0xD32A（USB，word 訪問）
raw = ocp_read(0xD32A, MCU_USB, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 置位 RG_PWRDN_EN（讀-改-寫，保持其餘位不變）
ocp_write(0xD32A, MCU_USB, BE_WORD, val | RG_PWRDN_EN)
```

##### `0xD41A` USB_LPM_CTRL　[私有]

- **域**：USB　**訪問寬度**：byte　**屬性**：私有
- **功能**：USB LPM 控制。LPM_TIMER 選擇 500us/1ms/500ms 定時；FIFO_EMPTY_1FB；ROK_EXIT_LPM 接收就緒即退出。

| 位段 | 值 |
|---|---|
| FIFO_EMPTY_1FB | 0x30 |
| LPM_TIMER_MASK | 0x0c |
| LPM_TIMER_500MS | 0x04 |
| LPM_TIMER_1MS | 0x08 |
| LPM_TIMER_500US | 0x0c |
| ROK_EXIT_LPM | 0x02 |

**操作舉例**

```python
# 讀 USB_LPM_CTRL @ 0xD41A（USB，byte 訪問）
raw = ocp_read(0xD41A, MCU_USB, BE_BYTE, 1)
val = raw[0]
# 置位 FIFO_EMPTY_1FB（讀-改-寫，保持其餘位不變）
ocp_write(0xD41A, MCU_USB, BE_BYTE, val | FIFO_EMPTY_1FB)
```

##### `0xD432` USB_PM_CTRL_STATUS　[私有]

- **域**：USB　**訪問寬度**：dword　**屬性**：私有
- **功能**：電源管理控制/狀態。RESUME_INDICATE 恢復指示。

| 位段 | 值 |
|---|---|
| RESUME_INDICATE | 0x0001 |

**操作舉例**

```python
# 讀 USB_PM_CTRL_STATUS @ 0xD432（USB，dword 訪問）
raw = ocp_read(0xD432, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 RESUME_INDICATE（讀-改-寫，保持其餘位不變）
ocp_write(0xD432, MCU_USB, BE_DWORD, val | RESUME_INDICATE)
```

##### `0xD4DA` USB_U1U2_TIMER　[私有]

- **域**：USB　**訪問寬度**：word　**屬性**：私有
- **功能**：U1/U2 低功耗定時器。

**操作舉例**

```python
# 讀 USB_U1U2_TIMER @ 0xD4DA（USB，word 訪問）
raw = ocp_read(0xD4DA, MCU_USB, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 寫回（PRV）
ocp_write(0xD4DA, MCU_USB, BE_WORD, val)
```

##### `0xE404` USB_WDT1_CTRL　[私有]

- **域**：USB　**訪問寬度**：byte　**屬性**：私有
- **功能**：看門狗定時器1 控制。WTD1_EN 使能，用於鏈路/掛起超時監控。

| 位段 | 值 |
|---|---|
| WTD1_EN | BIT(0) |

**操作舉例**

```python
# 讀 USB_WDT1_CTRL @ 0xE404（USB，byte 訪問）
raw = ocp_read(0xE404, MCU_USB, BE_BYTE, 1)
val = raw[0]
# 置位 WTD1_EN（讀-改-寫，保持其餘位不變）
ocp_write(0xE404, MCU_USB, BE_BYTE, val | WTD1_EN)
```

##### `0xE428` PLA_WDT6_CTRL　[私有]

- **域**：PLA(乙太網路路)　**訪問寬度**：word　**屬性**：私有
- **功能**：看門狗定時器6 控制。WDT6_SET_MODE 設定工作模式。

| 位段 | 值 |
|---|---|
| WDT6_SET_MODE | 0x0010 |

**操作舉例**

```python
# 讀 PLA_WDT6_CTRL @ 0xE428（PLA(乙太網路路)，word 訪問）
raw = ocp_read(0xE428, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 置位 WDT6_SET_MODE（讀-改-寫，保持其餘位不變）
ocp_write(0xE428, MCU_PLA, BE_WORD, val | WDT6_SET_MODE)
```

##### `0xE43C` USB_WDT11_CTRL　[私有]

- **域**：USB　**訪問寬度**：dword　**屬性**：私有
- **功能**：看門狗定時器11 控制。TIMER11_EN 使能。

| 位段 | 值 |
|---|---|
| TIMER11_EN | 0x0001 |

**操作舉例**

```python
# 讀 USB_WDT11_CTRL @ 0xE43C（USB，dword 訪問）
raw = ocp_read(0xE43C, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 TIMER11_EN（讀-改-寫，保持其餘位不變）
ocp_write(0xE43C, MCU_USB, BE_DWORD, val | TIMER11_EN)
```

#### G7 喚醒 / WOL / 遠端喚醒（7 項）

##### `0xC0B6` PLA_CFG_WOL　[公開]

- **域**：PLA(乙太網路路)　**訪問寬度**：word　**屬性**：公開
- **功能**：WOL 設定。MAGIC_EN 使能 Magic Packet 喚醒。

| 位段 | 值 |
|---|---|
| MAGIC_EN | 0x0001 |

**操作舉例**

```python
# 讀 PLA_CFG_WOL @ 0xC0B6（PLA(乙太網路路)，word 訪問）
raw = ocp_read(0xC0B6, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 置位 MAGIC_EN（讀-改-寫，保持其餘位不變）
ocp_write(0xC0B6, MCU_PLA, BE_WORD, val | MAGIC_EN)
```

##### `0xC0BC` PLA_TEREDO_CFG　[私有]

- **域**：PLA(乙太網路路)　**訪問寬度**：byte　**屬性**：私有
- **功能**：Teredo 隧道設定。TEREDO_SEL 選擇；WAKE_MASK/RS_EVENT_MASK 喚醒與事件；OOB_TEREDO_EN 帶外使能。

| 位段 | 值 |
|---|---|
| TEREDO_SEL | 0x8000 |
| TEREDO_WAKE_MASK | 0x7f00 |
| TEREDO_RS_EVENT_MASK | 0x00fe |
| OOB_TEREDO_EN | 0x0001 |

**操作舉例**

```python
# 讀 PLA_TEREDO_CFG @ 0xC0BC（PLA(乙太網路路)，byte 訪問）
raw = ocp_read(0xC0BC, MCU_PLA, BE_BYTE, 1)
val = raw[0]
# 置位 TEREDO_SEL（讀-改-寫，保持其餘位不變）
ocp_write(0xC0BC, MCU_PLA, BE_BYTE, val | TEREDO_SEL)
```

##### `0xC0C4` PLA_TEREDO_WAKE_BASE　[私有]

- **域**：PLA(乙太網路路)　**訪問寬度**：word　**屬性**：私有
- **功能**：Teredo 喚醒基址暫存器。

**操作舉例**

```python
# 讀 PLA_TEREDO_WAKE_BASE @ 0xC0C4（PLA(乙太網路路)，word 訪問）
raw = ocp_read(0xC0C4, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 寫回（PRV）
ocp_write(0xC0C4, MCU_PLA, BE_WORD, val)
```

##### `0xD2CC` PLA_TEREDO_TIMER　[私有]

- **域**：PLA(乙太網路路)　**訪問寬度**：dword　**屬性**：私有
- **功能**：Teredo 定時器。

**操作舉例**

```python
# 讀 PLA_TEREDO_TIMER @ 0xD2CC（PLA(乙太網路路)，dword 訪問）
raw = ocp_read(0xD2CC, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 寫回（PRV）
ocp_write(0xD2CC, MCU_PLA, BE_DWORD, val)
```

##### `0xD2E8` PLA_REALWOW_TIMER　[私有]

- **域**：PLA(乙太網路路)　**訪問寬度**：word　**屬性**：私有
- **功能**：RealWoW 遠端喚醒定時器（NAT 穿透保活/喚醒）。

**操作舉例**

```python
# 讀 PLA_REALWOW_TIMER @ 0xD2E8（PLA(乙太網路路)，word 訪問）
raw = ocp_read(0xD2E8, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 寫回（PRV）
ocp_write(0xD2E8, MCU_PLA, BE_WORD, val)
```

##### `0xE007` PLA_LWAKE_CTRL_REG　[私有]

- **域**：PLA(乙太網路路)　**訪問寬度**：dword　**屬性**：私有
- **功能**：LAN 喚醒腳位控制。LANWAKE_PIN 設定 LANWAKEB 輸出。

| 位段 | 值 |
|---|---|
| LANWAKE_PIN | BIT(7) |

**操作舉例**

```python
# 讀 PLA_LWAKE_CTRL_REG @ 0xE007（PLA(乙太網路路)，dword 訪問）
raw = ocp_read(0xE007, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 LANWAKE_PIN（讀-改-寫，保持其餘位不變）
ocp_write(0xE007, MCU_PLA, BE_DWORD, val | LANWAKE_PIN)
```

##### `0xE080` PLA_EEEP_CR　[私有]

- **域**：PLA(乙太網路路)　**訪問寬度**：dword　**屬性**：私有
- **功能**：EEPROM/喚醒控制。EEEP_CR_EEEP_TX 傳送相關 EEPROM 控制。

| 位段 | 值 |
|---|---|
| EEEP_CR_EEEP_TX | 0x0002 |

**操作舉例**

```python
# 讀 PLA_EEEP_CR @ 0xE080（PLA(乙太網路路)，dword 訪問）
raw = ocp_read(0xE080, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 EEEP_CR_EEEP_TX（讀-改-寫，保持其餘位不變）
ocp_write(0xE080, MCU_PLA, BE_DWORD, val | EEEP_CR_EEEP_TX)
```

#### G8 EEE 節能乙太網路路（12 項）

##### `0xA41A` OCP_EEE_AR　[私有]

- **域**：SRAM/間接　**訪問寬度**：dword　**屬性**：私有
- **功能**：EEE 間接訪問暫存器。FUN_ADDR 選擇位址、FUN_DATA 選擇資料視窗，用於 EEE 子暫存器間接讀寫。

| 位段 | 值 |
|---|---|
| FUN_ADDR | 0x0000 |
| FUN_DATA | 0x4000 |

**操作舉例**

```python
# 讀 OCP_EEE_AR @ 0xA41A（SRAM/間接，dword 訪問）
raw = ocp_read(0xA41A, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 FUN_ADDR（讀-改-寫，保持其餘位不變）
ocp_write(0xA41A, MCU_USB, BE_DWORD, val | FUN_ADDR)
```

##### `0xA41C` OCP_EEE_DATA　[私有]

- **域**：SRAM/間接　**訪問寬度**：dword　**屬性**：私有
- **功能**：EEE 間接訪問資料暫存器，配合 OCP_EEE_AR 讀寫 EEE 引數。

**操作舉例**

```python
# 讀 OCP_EEE_DATA @ 0xA41C（SRAM/間接，dword 訪問）
raw = ocp_read(0xA41C, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 寫回（PRV）
ocp_write(0xA41C, MCU_USB, BE_DWORD, val)
```

##### `0xA432` OCP_EEE_CFG　[私有]

- **域**：SRAM/間接　**訪問寬度**：dword　**屬性**：私有
- **功能**：EEE 設定。EEE10_EN 使能 10M EEE；CTAP_SHORT_EN 使能線纜抽頭/短距檢測。

| 位段 | 值 |
|---|---|
| CTAP_SHORT_EN | 0x0040 |
| EEE10_EN | 0x0010 |

**操作舉例**

```python
# 讀 OCP_EEE_CFG @ 0xA432（SRAM/間接，dword 訪問）
raw = ocp_read(0xA432, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 CTAP_SHORT_EN（讀-改-寫，保持其餘位不變）
ocp_write(0xA432, MCU_USB, BE_DWORD, val | CTAP_SHORT_EN)
```

##### `0xA5C4` OCP_EEE_ABLE　[私有]

- **域**：SRAM/間接　**訪問寬度**：dword　**屬性**：私有
- **功能**：本端 EEE 能力暫存器（支援的速率能力）。

**操作舉例**

```python
# 讀 OCP_EEE_ABLE @ 0xA5C4（SRAM/間接，dword 訪問）
raw = ocp_read(0xA5C4, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 寫回（PRV）
ocp_write(0xA5C4, MCU_USB, BE_DWORD, val)
```

##### `0xA5D0` OCP_EEE_ADV　[私有]

- **域**：SRAM/間接　**訪問寬度**：dword　**屬性**：私有
- **功能**：EEE 通告(advertise)暫存器，自協商時通告 EEE 能力。

**操作舉例**

```python
# 讀 OCP_EEE_ADV @ 0xA5D0（SRAM/間接，dword 訪問）
raw = ocp_read(0xA5D0, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 寫回（PRV）
ocp_write(0xA5D0, MCU_USB, BE_DWORD, val)
```

##### `0xA5D2` OCP_EEE_LPABLE　[私有]

- **域**：SRAM/間接　**訪問寬度**：dword　**屬性**：私有
- **功能**：鏈路夥伴 EEE 能力(link partner ability)暫存器。

**操作舉例**

```python
# 讀 OCP_EEE_LPABLE @ 0xA5D2（SRAM/間接，dword 訪問）
raw = ocp_read(0xA5D2, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 寫回（PRV）
ocp_write(0xA5D2, MCU_USB, BE_DWORD, val)
```

##### `0xA6D0` OCP_EEE_LPABLE2　[私有]

- **域**：SRAM/間接　**訪問寬度**：dword　**屬性**：私有
- **功能**：第二組鏈路夥伴 EEE 能力（高速率頁）。

**操作舉例**

```python
# 讀 OCP_EEE_LPABLE2 @ 0xA6D0（SRAM/間接，dword 訪問）
raw = ocp_read(0xA6D0, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 寫回（PRV）
ocp_write(0xA6D0, MCU_USB, BE_DWORD, val)
```

##### `0xA6D4` OCP_EEE_ADV2　[私有]

- **域**：SRAM/間接　**訪問寬度**：dword　**屬性**：私有
- **功能**：第二組 EEE 通告（高速率頁）。

**操作舉例**

```python
# 讀 OCP_EEE_ADV2 @ 0xA6D4（SRAM/間接，dword 訪問）
raw = ocp_read(0xA6D4, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 寫回（PRV）
ocp_write(0xA6D4, MCU_USB, BE_DWORD, val)
```

##### `0xA6EC` OCP_EEE_ABLE2　[私有]

- **域**：SRAM/間接　**訪問寬度**：dword　**屬性**：私有
- **功能**：第二組本端 EEE 能力（高速率頁）。

**操作舉例**

```python
# 讀 OCP_EEE_ABLE2 @ 0xA6EC（SRAM/間接，dword 訪問）
raw = ocp_read(0xA6EC, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 寫回（PRV）
ocp_write(0xA6EC, MCU_USB, BE_DWORD, val)
```

##### `0xE040` PLA_EEE_CR　[公開]

- **域**：PLA(乙太網路路)　**訪問寬度**：dword　**屬性**：公開
- **功能**：EEE 控制。EEE_RX_EN/EEE_TX_EN 使能接收/傳送節能。

| 位段 | 值 |
|---|---|
| EEE_RX_EN | 0x0001 |
| EEE_TX_EN | 0x0002 |

**操作舉例**

```python
# 讀 PLA_EEE_CR @ 0xE040（PLA(乙太網路路)，dword 訪問）
raw = ocp_read(0xE040, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 EEE_RX_EN（讀-改-寫，保持其餘位不變）
ocp_write(0xE040, MCU_PLA, BE_DWORD, val | EEE_RX_EN)
```

##### `0xE04C` PLA_EEE_TXTWSYS　[私有]

- **域**：PLA(乙太網路路)　**訪問寬度**：word　**屬性**：私有
- **功能**：EEE TWSI/系統傳送定時器。

**操作舉例**

```python
# 讀 PLA_EEE_TXTWSYS @ 0xE04C（PLA(乙太網路路)，word 訪問）
raw = ocp_read(0xE04C, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 寫回（PRV）
ocp_write(0xE04C, MCU_PLA, BE_WORD, val)
```

##### `0xE058` PLA_EEE_TXTWSYS_2P5G　[私有]

- **域**：PLA(乙太網路路)　**訪問寬度**：word　**屬性**：私有
- **功能**：2.5G 速率 EEE 傳送定時器。

**操作舉例**

```python
# 讀 PLA_EEE_TXTWSYS_2P5G @ 0xE058（PLA(乙太網路路)，word 訪問）
raw = ocp_read(0xE058, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 寫回（PRV）
ocp_write(0xE058, MCU_PLA, BE_WORD, val)
```

#### G9 USB/模擬 PHY、AFE 與 ADC（14 項）

##### `0xB41E` USB_USB2PHY　[私有]

- **域**：USB　**訪問寬度**：dword　**屬性**：私有
- **功能**：USB2.0 PHY 控制。USB2PHY_SUSPEND 掛起 PHY；USB2PHY_L1 進入 L1 低功耗。

| 位段 | 值 |
|---|---|
| USB2PHY_SUSPEND | 0x0001 |
| USB2PHY_L1 | 0x0002 |

**操作舉例**

```python
# 讀 USB_USB2PHY @ 0xB41E（USB，dword 訪問）
raw = ocp_read(0xB41E, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 USB2PHY_SUSPEND（讀-改-寫，保持其餘位不變）
ocp_write(0xB41E, MCU_USB, BE_DWORD, val | USB2PHY_SUSPEND)
```

##### `0xB426` USB_SSPHYLINK1　[私有]

- **域**：USB　**訪問寬度**：dword　**屬性**：私有
- **功能**：SuperSpeed PHY 鏈路控制1。DELAY_PHY_PWR_CHG 延遲 PHY 電源切換以穩定。

| 位段 | 值 |
|---|---|
| DELAY_PHY_PWR_CHG | BIT(1) |

**操作舉例**

```python
# 讀 USB_SSPHYLINK1 @ 0xB426（USB，dword 訪問）
raw = ocp_read(0xB426, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 DELAY_PHY_PWR_CHG（讀-改-寫，保持其餘位不變）
ocp_write(0xB426, MCU_USB, BE_DWORD, val | DELAY_PHY_PWR_CHG)
```

##### `0xB428` USB_SSPHYLINK2　[私有]

- **域**：USB　**訪問寬度**：word　**屬性**：私有
- **功能**：SuperSpeed PHY 鏈路控制2。pwd_dn_scale_mask 設定斷電/下電比例引數。

| 位段 | 值 |
|---|---|
| pwd_dn_scale_mask | 0x3ffe |

**操作舉例**

```python
# 讀 USB_SSPHYLINK2 @ 0xB428（USB，word 訪問）
raw = ocp_read(0xB428, MCU_USB, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 置位 pwd_dn_scale_mask（讀-改-寫，保持其餘位不變）
ocp_write(0xB428, MCU_USB, BE_WORD, val | pwd_dn_scale_mask)
```

##### `0xB460` USB_U2P3_CTRL　[私有]

- **域**：USB　**訪問寬度**：dword　**屬性**：私有
- **功能**：USB2-PHY3/U2P3 電源控制。U2P3_ENABLE 使能該電源域；RX_DETECT8 接收器檢測。

| 位段 | 值 |
|---|---|
| U2P3_ENABLE | 0x0001 |
| RX_DETECT8 | BIT(3) |

**操作舉例**

```python
# 讀 USB_U2P3_CTRL @ 0xB460（USB，dword 訪問）
raw = ocp_read(0xB460, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 U2P3_ENABLE（讀-改-寫，保持其餘位不變）
ocp_write(0xB460, MCU_USB, BE_DWORD, val | U2P3_ENABLE)
```

##### `0xB808` USB_DEV_STAT　[公開]

- **域**：USB　**訪問寬度**：dword　**屬性**：公開
- **功能**：USB 裝置連線狀態。STAT_SPEED_MASK 取當前 USB 速率：HIGH(高速)、FULL(全速)等。

| 位段 | 值 |
|---|---|
| STAT_SPEED_MASK | 0x0006 |
| STAT_SPEED_HIGH | 0x0000 |
| STAT_SPEED_FULL | 0x0002 |

**操作舉例**

```python
# 讀 USB_DEV_STAT @ 0xB808（USB，dword 訪問）
raw = ocp_read(0xB808, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 STAT_SPEED_MASK（讀-改-寫，保持其餘位不變）
ocp_write(0xB808, MCU_USB, BE_DWORD, val | STAT_SPEED_MASK)
```

##### `0xBC06` OCP_ADC_CFG　[私有]

- **域**：SRAM/間接　**訪問寬度**：dword　**屬性**：私有
- **功能**：ADC 模擬前端設定。ADC_EN 使能模數轉換；CKADSEL_L 時脈/ADC 選擇；EN_EMI_L 降低 EMI。

| 位段 | 值 |
|---|---|
| CKADSEL_L | 0x0100 |
| ADC_EN | 0x0080 |
| EN_EMI_L | 0x0040 |

**操作舉例**

```python
# 讀 OCP_ADC_CFG @ 0xBC06（SRAM/間接，dword 訪問）
raw = ocp_read(0xBC06, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 CKADSEL_L（讀-改-寫，保持其餘位不變）
ocp_write(0xBC06, MCU_USB, BE_DWORD, val | CKADSEL_L)
```

##### `0xBCFC` OCP_ADC_IOFFSET　[私有]

- **域**：SRAM/間接　**訪問寬度**：dword　**屬性**：私有
- **功能**：ADC 電流偏置偏移校準暫存器。

**操作舉例**

```python
# 讀 OCP_ADC_IOFFSET @ 0xBCFC（SRAM/間接，dword 訪問）
raw = ocp_read(0xBCFC, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 寫回（PRV）
ocp_write(0xBCFC, MCU_USB, BE_DWORD, val)
```

##### `0xD388` PLA_UPHY_TIMER　[私有]

- **域**：PLA(乙太網路路)　**訪問寬度**：word　**屬性**：私有
- **功能**：USB PHY 定時器。

**操作舉例**

```python
# 讀 PLA_UPHY_TIMER @ 0xD388（PLA(乙太網路路)，word 訪問）
raw = ocp_read(0xD388, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 寫回（PRV）
ocp_write(0xD388, MCU_PLA, BE_WORD, val)
```

##### `0xD406` USB_USB_CTRL　[私有]

- **域**：USB　**訪問寬度**：dword　**屬性**：私有
- **功能**：USB 控制。CDC_ECM_EN 使能 ECM；RX_AGG_DISABLE 禁聚合；RX_ZERO_EN；RX_HDR32_EN 32 位頭；RX_END_TRANSFER_EN 結束傳輸。

| 位段 | 值 |
|---|---|
| CDC_ECM_EN | BIT(3) |
| RX_AGG_DISABLE | 0x0010 |
| RX_ZERO_EN | 0x0080 |
| RX_HDR32_EN | BIT(10) |
| RX_END_TRANSFER_EN | BIT(11) |

**操作舉例**

```python
# 讀 USB_USB_CTRL @ 0xD406（USB，dword 訪問）
raw = ocp_read(0xD406, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 CDC_ECM_EN（讀-改-寫，保持其餘位不變）
ocp_write(0xD406, MCU_USB, BE_DWORD, val | CDC_ECM_EN)
```

##### `0xD408` USB_PHY_CTRL　[私有]

- **域**：USB　**訪問寬度**：dword　**屬性**：私有
- **功能**：USB PHY 控制暫存器。

**操作舉例**

```python
# 讀 USB_PHY_CTRL @ 0xD408（USB，dword 訪問）
raw = ocp_read(0xD408, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 寫回（PRV）
ocp_write(0xD408, MCU_USB, BE_DWORD, val)
```

##### `0xD480` USB_UPHY3_MDCMDIO　[私有]

- **域**：USB　**訪問寬度**：dword　**屬性**：私有
- **功能**：USB PHY3 MDCMDIO 介面控制。

**操作舉例**

```python
# 讀 USB_UPHY3_MDCMDIO @ 0xD480（USB，dword 訪問）
raw = ocp_read(0xD480, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 寫回（PRV）
ocp_write(0xD480, MCU_USB, BE_DWORD, val)
```

##### `0xD490` USB_TOLERANCE　[私有]

- **域**：USB　**訪問寬度**：dword　**屬性**：私有
- **功能**：電氣容差/訊號補償設定。

**操作舉例**

```python
# 讀 USB_TOLERANCE @ 0xD490（USB，dword 訪問）
raw = ocp_read(0xD490, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 寫回（PRV）
ocp_write(0xD490, MCU_USB, BE_DWORD, val)
```

##### `0xD824` USB_AFE_CTRL2　[私有]

- **域**：USB　**訪問寬度**：dword　**屬性**：私有
- **功能**：模擬前端控制2。SEN_VAL_MASK 檢測值；SEN_VAL_NORMAL 正常檢測；SEL_RXIDLE 選擇接收空閒。

| 位段 | 值 |
|---|---|
| SEN_VAL_MASK | 0xf800 |
| SEN_VAL_NORMAL | 0xa000 |
| SEL_RXIDLE | 0x0100 |

**操作舉例**

```python
# 讀 USB_AFE_CTRL2 @ 0xD824（USB，dword 訪問）
raw = ocp_read(0xD824, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 SEN_VAL_MASK（讀-改-寫，保持其餘位不變）
ocp_write(0xD824, MCU_USB, BE_DWORD, val | SEN_VAL_MASK)
```

##### `0xD826` USB_UPHY_XTAL　[私有]

- **域**：USB　**訪問寬度**：dword　**屬性**：私有
- **功能**：USB PHY/晶振控制。OOBS_POLLING 帶外輪詢。

| 位段 | 值 |
|---|---|
| OOBS_POLLING | BIT(8) |

**操作舉例**

```python
# 讀 USB_UPHY_XTAL @ 0xD826（USB，dword 訪問）
raw = ocp_read(0xD826, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 OOBS_POLLING（讀-改-寫，保持其餘位不變）
ocp_write(0xD826, MCU_USB, BE_DWORD, val | OOBS_POLLING)
```

#### G10 資料聚合 / DMA / BMU（24 項）

##### `0xB464` USB_CSR_DUMMY1　[私有]

- **域**：USB　**訪問寬度**：dword　**屬性**：私有
- **功能**：CSR 測試/功能暫存器1。DYNAMIC_BURST 使能動態突發傳輸以提升匯流排效率。

| 位段 | 值 |
|---|---|
| DYNAMIC_BURST | 0x0001 |

**操作舉例**

```python
# 讀 USB_CSR_DUMMY1 @ 0xB464（USB，dword 訪問）
raw = ocp_read(0xB464, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 DYNAMIC_BURST（讀-改-寫，保持其餘位不變）
ocp_write(0xB464, MCU_USB, BE_DWORD, val | DYNAMIC_BURST)
```

##### `0xB466` USB_CSR_DUMMY2　[私有]

- **域**：USB　**訪問寬度**：dword　**屬性**：私有
- **功能**：CSR 測試/功能暫存器2。EP4_FULL_FC 使能端點滿時流控。

| 位段 | 值 |
|---|---|
| EP4_FULL_FC | 0x0001 |

**操作舉例**

```python
# 讀 USB_CSR_DUMMY2 @ 0xB466（USB，dword 訪問）
raw = ocp_read(0xB466, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 EP4_FULL_FC（讀-改-寫，保持其餘位不變）
ocp_write(0xB466, MCU_USB, BE_DWORD, val | EP4_FULL_FC)
```

##### `0xCBF8` USB_CONNECT_TIMER　[私有]

- **域**：USB　**訪問寬度**：word　**屬性**：私有
- **功能**：連線定時器。

**操作舉例**

```python
# 讀 USB_CONNECT_TIMER @ 0xCBF8（USB，word 訪問）
raw = ocp_read(0xCBF8, MCU_USB, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 寫回（PRV）
ocp_write(0xCBF8, MCU_USB, BE_WORD, val)
```

##### `0xCBFC` USB_MSC_TIMER　[私有]

- **域**：USB　**訪問寬度**：word　**屬性**：私有
- **功能**：MSC(自動安裝/大容量儲存)定時器。

**操作舉例**

```python
# 讀 USB_MSC_TIMER @ 0xCBFC（USB，word 訪問）
raw = ocp_read(0xCBFC, MCU_USB, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 寫回（PRV）
ocp_write(0xCBFC, MCU_USB, BE_WORD, val)
```

##### `0xCFC0` USB_BURST_SIZE　[私有]

- **域**：USB　**訪問寬度**：word　**屬性**：私有
- **功能**：突發傳輸尺寸設定。

**操作舉例**

```python
# 讀 USB_BURST_SIZE @ 0xCFC0（USB，word 訪問）
raw = ocp_read(0xCFC0, MCU_USB, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 寫回（PRV）
ocp_write(0xCFC0, MCU_USB, BE_WORD, val)
```

##### `0xCFEE` USB_ECM_OPTION　[私有]

- **域**：USB　**訪問寬度**：dword　**屬性**：私有
- **功能**：ECM 選項。BYPASS_MAC_RESET 旁路 MAC 復位。

| 位段 | 值 |
|---|---|
| BYPASS_MAC_RESET | BIT(5) |

**操作舉例**

```python
# 讀 USB_ECM_OPTION @ 0xCFEE（USB，dword 訪問）
raw = ocp_read(0xCFEE, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 BYPASS_MAC_RESET（讀-改-寫，保持其餘位不變）
ocp_write(0xCFEE, MCU_USB, BE_DWORD, val | BYPASS_MAC_RESET)
```

##### `0xCFEF` USB_CSTMR　[私有]

- **域**：USB　**訪問寬度**：byte　**屬性**：私有
- **功能**：客戶/定時器暫存器。FORCE_SUPER 強制 SuperSpeed。

| 位段 | 值 |
|---|---|
| FORCE_SUPER | BIT(0) |

**操作舉例**

```python
# 讀 USB_CSTMR @ 0xCFEF（USB，byte 訪問）
raw = ocp_read(0xCFEF, MCU_USB, BE_BYTE, 1)
val = raw[0]
# 置位 FORCE_SUPER（讀-改-寫，保持其餘位不變）
ocp_write(0xCFEF, MCU_USB, BE_BYTE, val | FORCE_SUPER)
```

##### `0xD1A0` PLA_BDC_CR　[私有]

- **域**：PLA(乙太網路路)　**訪問寬度**：dword　**屬性**：私有
- **功能**：BDC/批次控制。ALDPS_PROXY_MODE 節能代理模式。

| 位段 | 值 |
|---|---|
| ALDPS_PROXY_MODE | 0x0001 |

**操作舉例**

```python
# 讀 PLA_BDC_CR @ 0xD1A0（PLA(乙太網路路)，dword 訪問）
raw = ocp_read(0xD1A0, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 ALDPS_PROXY_MODE（讀-改-寫，保持其餘位不變）
ocp_write(0xD1A0, MCU_PLA, BE_DWORD, val | ALDPS_PROXY_MODE)
```

##### `0xD26B` USB_ECM_OP　[私有]

- **域**：USB　**訪問寬度**：dword　**屬性**：私有
- **功能**：ECM 操作。EN_ALL_SPEED 使能所有速率。

| 位段 | 值 |
|---|---|
| EN_ALL_SPEED | BIT(0) |

**操作舉例**

```python
# 讀 USB_ECM_OP @ 0xD26B（USB，dword 訪問）
raw = ocp_read(0xD26B, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 EN_ALL_SPEED（讀-改-寫，保持其餘位不變）
ocp_write(0xD26B, MCU_USB, BE_DWORD, val | EN_ALL_SPEED)
```

##### `0xD340` USB_FC_TIMER　[私有]

- **域**：USB　**訪問寬度**：word　**屬性**：私有
- **功能**：流控(Flow Control)定時器。CTRL_TIMER_EN 使能定時，用於 pause/流控幀計時。

| 位段 | 值 |
|---|---|
| CTRL_TIMER_EN | BIT(15) |

**操作舉例**

```python
# 讀 USB_FC_TIMER @ 0xD340（USB，word 訪問）
raw = ocp_read(0xD340, MCU_USB, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 置位 CTRL_TIMER_EN（讀-改-寫，保持其餘位不變）
ocp_write(0xD340, MCU_USB, BE_WORD, val | CTRL_TIMER_EN)
```

##### `0xD40A` USB_TX_AGG　[私有]

- **域**：USB　**訪問寬度**：byte　**屬性**：私有
- **功能**：傳送聚合控制。TX_AGG_MAX_THRESHOLD 聚合最大閾值。

| 位段 | 值 |
|---|---|
| TX_AGG_MAX_THRESHOLD | 0x03 |

**操作舉例**

```python
# 讀 USB_TX_AGG @ 0xD40A（USB，byte 訪問）
raw = ocp_read(0xD40A, MCU_USB, BE_BYTE, 1)
val = raw[0]
# 置位 TX_AGG_MAX_THRESHOLD（讀-改-寫，保持其餘位不變）
ocp_write(0xD40A, MCU_USB, BE_BYTE, val | TX_AGG_MAX_THRESHOLD)
```

##### `0xD40C` USB_RX_BUF_TH　[私有]

- **域**：USB　**訪問寬度**：dword　**屬性**：私有
- **功能**：接收緩衝閾值，按 USB 速率(SS/HS/慢)設定閾值與 B 引數。

| 位段 | 值 |
|---|---|
| RX_THR_SUPPER | 0x0c350180 |
| RX_THR_HIGH | 0x7a120180 |
| RX_THR_SLOW | 0xffff0180 |
| RX_THR_B | 0x00010001 |

**操作舉例**

```python
# 讀 USB_RX_BUF_TH @ 0xD40C（USB，dword 訪問）
raw = ocp_read(0xD40C, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 RX_THR_SUPPER（讀-改-寫，保持其餘位不變）
ocp_write(0xD40C, MCU_USB, BE_DWORD, val | RX_THR_SUPPER)
```

##### `0xD428` USB_USB_TIMER　[私有]

- **域**：USB　**訪問寬度**：dword　**屬性**：私有
- **功能**：USB 定時器。

**操作舉例**

```python
# 讀 USB_USB_TIMER @ 0xD428（USB，dword 訪問）
raw = ocp_read(0xD428, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 寫回（PRV）
ocp_write(0xD428, MCU_USB, BE_DWORD, val)
```

##### `0xD42C` USB_RX_EARLY_TIMEOUT　[私有]

- **域**：USB　**訪問寬度**：word　**屬性**：私有
- **功能**：接收提前超時/合併(coalesce)定時，按速率設定等待時間。

| 位段 | 值 |
|---|---|
| COALESCE_SUPER | 85000U |
| COALESCE_HIGH | 250000U |
| COALESCE_SLOW | 524280U |

**操作舉例**

```python
# 讀 USB_RX_EARLY_TIMEOUT @ 0xD42C（USB，word 訪問）
raw = ocp_read(0xD42C, MCU_USB, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 置位 COALESCE_SUPER（讀-改-寫，保持其餘位不變）
ocp_write(0xD42C, MCU_USB, BE_WORD, val | COALESCE_SUPER)
```

##### `0xD42E` USB_RX_EARLY_SIZE　[私有]

- **域**：USB　**訪問寬度**：word　**屬性**：私有
- **功能**：接收提前尺寸閾值。

**操作舉例**

```python
# 讀 USB_RX_EARLY_SIZE @ 0xD42E（USB，word 訪問）
raw = ocp_read(0xD42E, MCU_USB, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 寫回（PRV）
ocp_write(0xD42E, MCU_USB, BE_WORD, val)
```

##### `0xD432` USB_RX_EXTRA_AGGR_TMR　[私有]

- **域**：USB　**訪問寬度**：word　**屬性**：私有
- **功能**：額外接收聚合定時器。

**操作舉例**

```python
# 讀 USB_RX_EXTRA_AGGR_TMR @ 0xD432（USB，word 訪問）
raw = ocp_read(0xD432, MCU_USB, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 寫回（PRV）
ocp_write(0xD432, MCU_USB, BE_WORD, val)
```

##### `0xD434` USB_TX_DMA　[私有]

- **域**：USB　**訪問寬度**：dword　**屬性**：私有
- **功能**：傳送 DMA 控制。TEST_MODE_DISABLE 退出測試模式；TX_SIZE_ADJUST1 傳送尺寸調整。

| 位段 | 值 |
|---|---|
| TEST_MODE_DISABLE | 0x00000001 |
| TX_SIZE_ADJUST1 | 0x00000100 |

**操作舉例**

```python
# 讀 USB_TX_DMA @ 0xD434（USB，dword 訪問）
raw = ocp_read(0xD434, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 TEST_MODE_DISABLE（讀-改-寫，保持其餘位不變）
ocp_write(0xD434, MCU_USB, BE_DWORD, val | TEST_MODE_DISABLE)
```

##### `0xD437` USB_UPT_RXDMA_OWN　[私有]

- **域**：USB　**訪問寬度**：byte　**屬性**：私有
- **功能**：USB 接收 DMA 歸屬。OWN_UPDATE/OWN_CLEAR 更新/清除歸屬位。

| 位段 | 值 |
|---|---|
| OWN_UPDATE | BIT(0) |
| OWN_CLEAR | BIT(1) |

**操作舉例**

```python
# 讀 USB_UPT_RXDMA_OWN @ 0xD437（USB，byte 訪問）
raw = ocp_read(0xD437, MCU_USB, BE_BYTE, 1)
val = raw[0]
# 置位 OWN_UPDATE（讀-改-寫，保持其餘位不變）
ocp_write(0xD437, MCU_USB, BE_BYTE, val | OWN_UPDATE)
```

##### `0xD4B0` USB_BMU_RESET　[私有]

- **域**：USB　**訪問寬度**：dword　**屬性**：私有
- **功能**：緩衝管理單元復位。BMU_RESET_EP_IN/OUT 復位輸入/輸出端點。

| 位段 | 值 |
|---|---|
| BMU_RESET_EP_IN | 0x01 |
| BMU_RESET_EP_OUT | 0x02 |

**操作舉例**

```python
# 讀 USB_BMU_RESET @ 0xD4B0（USB，dword 訪問）
raw = ocp_read(0xD4B0, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 BMU_RESET_EP_IN（讀-改-寫，保持其餘位不變）
ocp_write(0xD4B0, MCU_USB, BE_DWORD, val | BMU_RESET_EP_IN)
```

##### `0xD4B4` USB_BMU_CONFIG　[私有]

- **域**：USB　**訪問寬度**：dword　**屬性**：私有
- **功能**：BMU 設定。ACT_ODMA 啟用輸出 DMA。

| 位段 | 值 |
|---|---|
| ACT_ODMA | BIT(1) |

**操作舉例**

```python
# 讀 USB_BMU_CONFIG @ 0xD4B4（USB，dword 訪問）
raw = ocp_read(0xD4B4, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 ACT_ODMA（讀-改-寫，保持其餘位不變）
ocp_write(0xD4B4, MCU_USB, BE_DWORD, val | ACT_ODMA)
```

##### `0xD4EE` USB_RX_AGGR_NUM　[私有]

- **域**：USB　**訪問寬度**：dword　**屬性**：私有
- **功能**：接收聚合數量。RX_AGGR_NUM_MASK 最大聚合幀數。

| 位段 | 值 |
|---|---|
| RX_AGGR_NUM_MASK | 0x1ff |

**操作舉例**

```python
# 讀 USB_RX_AGGR_NUM @ 0xD4EE（USB，dword 訪問）
raw = ocp_read(0xD4EE, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 RX_AGGR_NUM_MASK（讀-改-寫，保持其餘位不變）
ocp_write(0xD4EE, MCU_USB, BE_DWORD, val | RX_AGGR_NUM_MASK)
```

##### `0xD5D6` USB_ADV_ADDR　[私有]

- **域**：USB　**訪問寬度**：word　**屬性**：私有
- **功能**：高階命令位址暫存器。

**操作舉例**

```python
# 讀 USB_ADV_ADDR @ 0xD5D6（USB，word 訪問）
raw = ocp_read(0xD5D6, MCU_USB, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 寫回（PRV）
ocp_write(0xD5D6, MCU_USB, BE_WORD, val)
```

##### `0xD5D8` USB_ADV_DATA　[私有]

- **域**：USB　**訪問寬度**：dword　**屬性**：私有
- **功能**：高階命令資料暫存器。

**操作舉例**

```python
# 讀 USB_ADV_DATA @ 0xD5D8（USB，dword 訪問）
raw = ocp_read(0xD5D8, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 寫回（PRV）
ocp_write(0xD5D8, MCU_USB, BE_DWORD, val)
```

##### `0xD5DC` USB_ADV_CMD　[私有]

- **域**：USB　**訪問寬度**：word　**屬性**：私有
- **功能**：高階命令。ADV_CMD_BUSY/WR 忙與寫；ADV_CMD_BMU/IP 選擇 BMU/IP 目標。

| 位段 | 值 |
|---|---|
| ADV_CMD_BUSY | BIT(0) |
| ADV_CMD_WR | BIT(1) |
| ADV_CMD_BMU | 0 |
| ADV_CMD_IP | BIT(2) |

**操作舉例**

```python
# 讀 USB_ADV_CMD @ 0xD5DC（USB，word 訪問）
raw = ocp_read(0xD5DC, MCU_USB, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 置位 ADV_CMD_BUSY（讀-改-寫，保持其餘位不變）
ocp_write(0xD5DC, MCU_USB, BE_WORD, val | ADV_CMD_BUSY)
```

#### G11 韌體版本與控制（9 項）

##### `0x801E` SRAM_GPHY_FW_VER　[私有]

- **域**：SRAM/間接　**訪問寬度**：dword　**屬性**：私有
- **功能**：千兆/2.5G PHY 內部 SRAM 韌體(ramcode)版本號，驅動據此判斷是否需要下發更新補丁。

**操作舉例**

```python
# 讀 SRAM_GPHY_FW_VER @ 0x801E（SRAM/間接，dword 訪問）
raw = ocp_read(0x801E, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 寫回（PRV）
ocp_write(0x801E, MCU_USB, BE_DWORD, val)
```

##### `0xCD54` USB_OUTER_FW_VER　[私有]

- **域**：USB　**訪問寬度**：dword　**屬性**：私有
- **功能**：外部(outer)韌體版本號。

**操作舉例**

```python
# 讀 USB_OUTER_FW_VER @ 0xCD54（USB，dword 訪問）
raw = ocp_read(0xCD54, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 寫回（PRV）
ocp_write(0xCD54, MCU_USB, BE_DWORD, val)
```

##### `0xCFCA` USB_FW_FIX_EN0　[私有]

- **域**：USB　**訪問寬度**：dword　**屬性**：私有
- **功能**：韌體修復使能0。FW_FIX_SUSPEND 掛起相關修復。

| 位段 | 值 |
|---|---|
| FW_FIX_SUSPEND | BIT(14) |

**操作舉例**

```python
# 讀 USB_FW_FIX_EN0 @ 0xCFCA（USB，dword 訪問）
raw = ocp_read(0xCFCA, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 FW_FIX_SUSPEND（讀-改-寫，保持其餘位不變）
ocp_write(0xCFCA, MCU_USB, BE_DWORD, val | FW_FIX_SUSPEND)
```

##### `0xCFCC` USB_FW_FIX_EN1　[私有]

- **域**：USB　**訪問寬度**：dword　**屬性**：私有
- **功能**：韌體修復使能1。FW_IP_RESET_EN IP 復位修復。

| 位段 | 值 |
|---|---|
| FW_IP_RESET_EN | BIT(9) |

**操作舉例**

```python
# 讀 USB_FW_FIX_EN1 @ 0xCFCC（USB，dword 訪問）
raw = ocp_read(0xCFCC, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 FW_IP_RESET_EN（讀-改-寫，保持其餘位不變）
ocp_write(0xCFCC, MCU_USB, BE_DWORD, val | FW_IP_RESET_EN)
```

##### `0xCFD6` USB_FW_PLA_VER　[私有]

- **域**：USB　**訪問寬度**：byte/word　**屬性**：私有
- **功能**：PLA 域韌體版本。

**操作舉例**

```python
# 讀 USB_FW_PLA_VER @ 0xCFD6（USB，byte/word 訪問）
raw = ocp_read(0xCFD6, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 寫回（PRV）
ocp_write(0xCFD6, MCU_USB, BE_DWORD, val)
```

##### `0xCFD7` USB_FW_USB_VER　[私有]

- **域**：USB　**訪問寬度**：byte　**屬性**：私有
- **功能**：USB 域韌體版本。

**操作舉例**

```python
# 讀 USB_FW_USB_VER @ 0xCFD7（USB，byte 訪問）
raw = ocp_read(0xCFD7, MCU_USB, BE_BYTE, 1)
val = raw[0]
# 寫回（PRV）
ocp_write(0xCFD7, MCU_USB, BE_BYTE, val)
```

##### `0xD334` USB_FW_CTRL　[私有]

- **域**：USB　**訪問寬度**：dword　**屬性**：私有
- **功能**：韌體控制。AUTO_SPEEDUP 自動加速；FLOW_CTRL_PATCH_OPT/2 流控補丁選項。

| 位段 | 值 |
|---|---|
| FLOW_CTRL_PATCH_OPT | BIT(1) |
| AUTO_SPEEDUP | BIT(3) |
| FLOW_CTRL_PATCH_2 | BIT(8) |

**操作舉例**

```python
# 讀 USB_FW_CTRL @ 0xD334（USB，dword 訪問）
raw = ocp_read(0xD334, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 FLOW_CTRL_PATCH_OPT（讀-改-寫，保持其餘位不變）
ocp_write(0xD334, MCU_USB, BE_DWORD, val | FLOW_CTRL_PATCH_OPT)
```

##### `0xD3CC` USB_OUTSIDE_FW_VER　[私有]

- **域**：USB　**訪問寬度**：dword　**屬性**：私有
- **功能**：外部/外部載入韌體版本。

**操作舉例**

```python
# 讀 USB_OUTSIDE_FW_VER @ 0xD3CC（USB，dword 訪問）
raw = ocp_read(0xD3CC, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 寫回（PRV）
ocp_write(0xD3CC, MCU_USB, BE_DWORD, val)
```

##### `0xD4E8` USB_FW_TASK　[私有]

- **域**：USB　**訪問寬度**：dword　**屬性**：私有
- **功能**：韌體任務控制。FC_PATCH_TASK 流控補丁任務。

| 位段 | 值 |
|---|---|
| FC_PATCH_TASK | BIT(1) |

**操作舉例**

```python
# 讀 USB_FW_TASK @ 0xD4E8（USB，dword 訪問）
raw = ocp_read(0xD4E8, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 FC_PATCH_TASK（讀-改-寫，保持其餘位不變）
ocp_write(0xD4E8, MCU_USB, BE_DWORD, val | FC_PATCH_TASK)
```

#### G12 eFuse（3 項）

##### `0xCFDB` USB_EFUSE　[私有]

- **域**：USB　**訪問寬度**：byte　**屬性**：私有
- **功能**：USB 側 eFuse 控制。PASS_THRU_MASK 直通掩碼。

| 位段 | 值 |
|---|---|
| PASS_THRU_MASK | BIT(0) |

**操作舉例**

```python
# 讀 USB_EFUSE @ 0xCFDB（USB，byte 訪問）
raw = ocp_read(0xCFDB, MCU_USB, BE_BYTE, 1)
val = raw[0]
# 置位 PASS_THRU_MASK（讀-改-寫，保持其餘位不變）
ocp_write(0xCFDB, MCU_USB, BE_BYTE, val | PASS_THRU_MASK)
```

##### `0xDD00` PLA_EFUSE_DATA　[私有]

- **域**：PLA(乙太網路路)　**訪問寬度**：word　**屬性**：私有
- **功能**：eFuse 資料暫存器。

**操作舉例**

```python
# 讀 PLA_EFUSE_DATA @ 0xDD00（PLA(乙太網路路)，word 訪問）
raw = ocp_read(0xDD00, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 寫回（PRV）
ocp_write(0xDD00, MCU_PLA, BE_WORD, val)
```

##### `0xDD02` PLA_EFUSE_CMD　[私有]

- **域**：PLA(乙太網路路)　**訪問寬度**：word　**屬性**：私有
- **功能**：eFuse 命令。EFUSE_READ_CMD 讀命令；EFUSE_DATA_BIT16 第16位。

| 位段 | 值 |
|---|---|
| EFUSE_READ_CMD | BIT(15) |
| EFUSE_DATA_BIT16 | BIT(7) |

**操作舉例**

```python
# 讀 PLA_EFUSE_CMD @ 0xDD02（PLA(乙太網路路)，word 訪問）
raw = ocp_read(0xDD02, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 置位 EFUSE_READ_CMD（讀-改-寫，保持其餘位不變）
ocp_write(0xDD02, MCU_PLA, BE_WORD, val | EFUSE_READ_CMD)
```

#### G13 LED 控制（2 項）

##### `0xDD90` PLA_LEDSEL　[公開]

- **域**：PLA(乙太網路路)　**訪問寬度**：dword　**屬性**：公開
- **功能**：LED 選擇暫存器(0xDD90)，設定各 LED 腳位的鏈路/活動/速率動作。

**操作舉例**

```python
# 讀 PLA_LEDSEL @ 0xDD90（PLA(乙太網路路)，dword 訪問）
raw = ocp_read(0xDD90, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 寫回（PUB）
ocp_write(0xDD90, MCU_PLA, BE_DWORD, val)
```

##### `0xDD92` PLA_LED_FEATURE　[私有]

- **域**：PLA(乙太網路路)　**訪問寬度**：dword　**屬性**：私有
- **功能**：LED 功能/模式控制，LED_MODE_MASK 選擇 LED 模式。

| 位段 | 值 |
|---|---|
| LED_MODE_MASK | 0x0700 |

**操作舉例**

```python
# 讀 PLA_LED_FEATURE @ 0xDD92（PLA(乙太網路路)，dword 訪問）
raw = ocp_read(0xDD92, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 LED_MODE_MASK（讀-改-寫，保持其餘位不變）
ocp_write(0xDD92, MCU_PLA, BE_DWORD, val | LED_MODE_MASK)
```

#### G14 隱藏除錯：斷點 / MACDBG（30 項）

##### `0xD38C` PLA_MACDBG_PRE　[隱藏]

- **域**：PLA(乙太網路路)　**訪問寬度**：word　**屬性**：隱藏
- **功能**：MAC 除錯(前置)。DEBUG_OE 除錯輸出使能；DEBUG_LTSSM 選擇 LTSSM 除錯訊號。

| 位段 | 值 |
|---|---|
| DEBUG_OE | BIT(0) |
| DEBUG_LTSSM | 0x0082 |

**操作舉例**

```python
# 讀 PLA_MACDBG_PRE @ 0xD38C（PLA(乙太網路路)，word 訪問）
raw = ocp_read(0xD38C, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 置位 DEBUG_OE（讀-改-寫，保持其餘位不變）
ocp_write(0xD38C, MCU_PLA, BE_WORD, val | DEBUG_OE)
```

##### `0xD38E` PLA_MACDBG_POST　[隱藏]

- **域**：PLA(乙太網路路)　**訪問寬度**：word　**屬性**：隱藏
- **功能**：MAC 除錯(後置)，同上，用於內部狀態機 LTSSM 觀測。

| 位段 | 值 |
|---|---|
| DEBUG_OE | BIT(0) |
| DEBUG_LTSSM | 0x0082 |

**操作舉例**

```python
# 讀 PLA_MACDBG_POST @ 0xD38E（PLA(乙太網路路)，word 訪問）
raw = ocp_read(0xD38E, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 置位 DEBUG_OE（讀-改-寫，保持其餘位不變）
ocp_write(0xD38E, MCU_PLA, BE_WORD, val | DEBUG_OE)
```

##### `0xFC26` PLA_BP_BA　[隱藏]

- **域**：PLA(乙太網路路)　**訪問寬度**：word　**屬性**：隱藏
- **功能**：8051 斷點基址(Break Point Base)，配合 BP0~15 設定斷點位址。

**操作舉例**

```python
# 讀 PLA_BP_BA @ 0xFC26（PLA(乙太網路路)，word 訪問）
raw = ocp_read(0xFC26, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 寫回（HID）
ocp_write(0xFC26, MCU_PLA, BE_WORD, val)
```

##### `0xFC28` PLA_BP_0　[隱藏]

- **域**：PLA(乙太網路路)　**訪問寬度**：word　**屬性**：隱藏
- **功能**：斷點0 位址暫存器。

**操作舉例**

```python
# 讀 PLA_BP_0 @ 0xFC28（PLA(乙太網路路)，word 訪問）
raw = ocp_read(0xFC28, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 寫回（HID）
ocp_write(0xFC28, MCU_PLA, BE_WORD, val)
```

##### `0xFC2A` PLA_BP_1　[隱藏]

- **域**：PLA(乙太網路路)　**訪問寬度**：word　**屬性**：隱藏
- **功能**：斷點1 位址暫存器。

**操作舉例**

```python
# 讀 PLA_BP_1 @ 0xFC2A（PLA(乙太網路路)，word 訪問）
raw = ocp_read(0xFC2A, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 寫回（HID）
ocp_write(0xFC2A, MCU_PLA, BE_WORD, val)
```

##### `0xFC2C` PLA_BP_2　[隱藏]

- **域**：PLA(乙太網路路)　**訪問寬度**：word　**屬性**：隱藏
- **功能**：斷點2 位址暫存器。

**操作舉例**

```python
# 讀 PLA_BP_2 @ 0xFC2C（PLA(乙太網路路)，word 訪問）
raw = ocp_read(0xFC2C, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 寫回（HID）
ocp_write(0xFC2C, MCU_PLA, BE_WORD, val)
```

##### `0xFC2E` PLA_BP_3　[隱藏]

- **域**：PLA(乙太網路路)　**訪問寬度**：word　**屬性**：隱藏
- **功能**：斷點3 位址暫存器。

**操作舉例**

```python
# 讀 PLA_BP_3 @ 0xFC2E（PLA(乙太網路路)，word 訪問）
raw = ocp_read(0xFC2E, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 寫回（HID）
ocp_write(0xFC2E, MCU_PLA, BE_WORD, val)
```

##### `0xFC30` PLA_BP_4　[隱藏]

- **域**：PLA(乙太網路路)　**訪問寬度**：word　**屬性**：隱藏
- **功能**：斷點4 位址暫存器。

**操作舉例**

```python
# 讀 PLA_BP_4 @ 0xFC30（PLA(乙太網路路)，word 訪問）
raw = ocp_read(0xFC30, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 寫回（HID）
ocp_write(0xFC30, MCU_PLA, BE_WORD, val)
```

##### `0xFC32` PLA_BP_5　[隱藏]

- **域**：PLA(乙太網路路)　**訪問寬度**：word　**屬性**：隱藏
- **功能**：斷點5 位址暫存器。

**操作舉例**

```python
# 讀 PLA_BP_5 @ 0xFC32（PLA(乙太網路路)，word 訪問）
raw = ocp_read(0xFC32, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 寫回（HID）
ocp_write(0xFC32, MCU_PLA, BE_WORD, val)
```

##### `0xFC34` PLA_BP_6　[隱藏]

- **域**：PLA(乙太網路路)　**訪問寬度**：word　**屬性**：隱藏
- **功能**：斷點6 位址暫存器。

**操作舉例**

```python
# 讀 PLA_BP_6 @ 0xFC34（PLA(乙太網路路)，word 訪問）
raw = ocp_read(0xFC34, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 寫回（HID）
ocp_write(0xFC34, MCU_PLA, BE_WORD, val)
```

##### `0xFC36` PLA_BP_7　[隱藏]

- **域**：PLA(乙太網路路)　**訪問寬度**：word　**屬性**：隱藏
- **功能**：斷點7 位址暫存器。

**操作舉例**

```python
# 讀 PLA_BP_7 @ 0xFC36（PLA(乙太網路路)，word 訪問）
raw = ocp_read(0xFC36, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 寫回（HID）
ocp_write(0xFC36, MCU_PLA, BE_WORD, val)
```

##### `0xFC38` PLA_BP_EN　[隱藏]

- **域**：PLA(乙太網路路)　**訪問寬度**：byte/word　**屬性**：隱藏
- **功能**：斷點使能暫存器，開啟斷點匹配。

**操作舉例**

```python
# 讀 PLA_BP_EN @ 0xFC38（PLA(乙太網路路)，byte/word 訪問）
raw = ocp_read(0xFC38, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 寫回（HID）
ocp_write(0xFC38, MCU_PLA, BE_DWORD, val)
```

##### `0xFC38` PLA_BP_8　[隱藏]

- **域**：PLA(乙太網路路)　**訪問寬度**：word　**屬性**：隱藏
- **功能**：斷點8 位址暫存器。

**操作舉例**

```python
# 讀 PLA_BP_8 @ 0xFC38（PLA(乙太網路路)，word 訪問）
raw = ocp_read(0xFC38, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 寫回（HID）
ocp_write(0xFC38, MCU_PLA, BE_WORD, val)
```

##### `0xFC38` USB_BP_8　[隱藏]

- **域**：USB　**訪問寬度**：word　**屬性**：隱藏
- **功能**：USB 域斷點8。

**操作舉例**

```python
# 讀 USB_BP_8 @ 0xFC38（USB，word 訪問）
raw = ocp_read(0xFC38, MCU_USB, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 寫回（HID）
ocp_write(0xFC38, MCU_USB, BE_WORD, val)
```

##### `0xFC3A` PLA_BP_9　[隱藏]

- **域**：PLA(乙太網路路)　**訪問寬度**：word　**屬性**：隱藏
- **功能**：斷點9 位址暫存器。

**操作舉例**

```python
# 讀 PLA_BP_9 @ 0xFC3A（PLA(乙太網路路)，word 訪問）
raw = ocp_read(0xFC3A, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 寫回（HID）
ocp_write(0xFC3A, MCU_PLA, BE_WORD, val)
```

##### `0xFC3A` USB_BP_9　[隱藏]

- **域**：USB　**訪問寬度**：word　**屬性**：隱藏
- **功能**：USB 域斷點9。

**操作舉例**

```python
# 讀 USB_BP_9 @ 0xFC3A（USB，word 訪問）
raw = ocp_read(0xFC3A, MCU_USB, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 寫回（HID）
ocp_write(0xFC3A, MCU_USB, BE_WORD, val)
```

##### `0xFC3C` PLA_BP_10　[隱藏]

- **域**：PLA(乙太網路路)　**訪問寬度**：word　**屬性**：隱藏
- **功能**：斷點10 位址暫存器。

**操作舉例**

```python
# 讀 PLA_BP_10 @ 0xFC3C（PLA(乙太網路路)，word 訪問）
raw = ocp_read(0xFC3C, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 寫回（HID）
ocp_write(0xFC3C, MCU_PLA, BE_WORD, val)
```

##### `0xFC3C` USB_BP_10　[隱藏]

- **域**：USB　**訪問寬度**：word　**屬性**：隱藏
- **功能**：USB 域斷點10。

**操作舉例**

```python
# 讀 USB_BP_10 @ 0xFC3C（USB，word 訪問）
raw = ocp_read(0xFC3C, MCU_USB, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 寫回（HID）
ocp_write(0xFC3C, MCU_USB, BE_WORD, val)
```

##### `0xFC3E` PLA_BP_11　[隱藏]

- **域**：PLA(乙太網路路)　**訪問寬度**：word　**屬性**：隱藏
- **功能**：斷點11 位址暫存器。

**操作舉例**

```python
# 讀 PLA_BP_11 @ 0xFC3E（PLA(乙太網路路)，word 訪問）
raw = ocp_read(0xFC3E, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 寫回（HID）
ocp_write(0xFC3E, MCU_PLA, BE_WORD, val)
```

##### `0xFC3E` USB_BP_11　[隱藏]

- **域**：USB　**訪問寬度**：word　**屬性**：隱藏
- **功能**：USB 域斷點11。

**操作舉例**

```python
# 讀 USB_BP_11 @ 0xFC3E（USB，word 訪問）
raw = ocp_read(0xFC3E, MCU_USB, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 寫回（HID）
ocp_write(0xFC3E, MCU_USB, BE_WORD, val)
```

##### `0xFC40` PLA_BP_12　[隱藏]

- **域**：PLA(乙太網路路)　**訪問寬度**：word　**屬性**：隱藏
- **功能**：斷點12 位址暫存器。

**操作舉例**

```python
# 讀 PLA_BP_12 @ 0xFC40（PLA(乙太網路路)，word 訪問）
raw = ocp_read(0xFC40, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 寫回（HID）
ocp_write(0xFC40, MCU_PLA, BE_WORD, val)
```

##### `0xFC40` USB_BP_12　[隱藏]

- **域**：USB　**訪問寬度**：word　**屬性**：隱藏
- **功能**：USB 域斷點12。

**操作舉例**

```python
# 讀 USB_BP_12 @ 0xFC40（USB，word 訪問）
raw = ocp_read(0xFC40, MCU_USB, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 寫回（HID）
ocp_write(0xFC40, MCU_USB, BE_WORD, val)
```

##### `0xFC42` PLA_BP_13　[隱藏]

- **域**：PLA(乙太網路路)　**訪問寬度**：word　**屬性**：隱藏
- **功能**：斷點13 位址暫存器。

**操作舉例**

```python
# 讀 PLA_BP_13 @ 0xFC42（PLA(乙太網路路)，word 訪問）
raw = ocp_read(0xFC42, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 寫回（HID）
ocp_write(0xFC42, MCU_PLA, BE_WORD, val)
```

##### `0xFC42` USB_BP_13　[隱藏]

- **域**：USB　**訪問寬度**：word　**屬性**：隱藏
- **功能**：USB 域斷點13。

**操作舉例**

```python
# 讀 USB_BP_13 @ 0xFC42（USB，word 訪問）
raw = ocp_read(0xFC42, MCU_USB, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 寫回（HID）
ocp_write(0xFC42, MCU_USB, BE_WORD, val)
```

##### `0xFC44` PLA_BP_14　[隱藏]

- **域**：PLA(乙太網路路)　**訪問寬度**：word　**屬性**：隱藏
- **功能**：斷點14 位址暫存器。

**操作舉例**

```python
# 讀 PLA_BP_14 @ 0xFC44（PLA(乙太網路路)，word 訪問）
raw = ocp_read(0xFC44, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 寫回（HID）
ocp_write(0xFC44, MCU_PLA, BE_WORD, val)
```

##### `0xFC44` USB_BP_14　[隱藏]

- **域**：USB　**訪問寬度**：word　**屬性**：隱藏
- **功能**：USB 域斷點14。

**操作舉例**

```python
# 讀 USB_BP_14 @ 0xFC44（USB，word 訪問）
raw = ocp_read(0xFC44, MCU_USB, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 寫回（HID）
ocp_write(0xFC44, MCU_USB, BE_WORD, val)
```

##### `0xFC46` PLA_BP_15　[隱藏]

- **域**：PLA(乙太網路路)　**訪問寬度**：word　**屬性**：隱藏
- **功能**：斷點15 位址暫存器。

**操作舉例**

```python
# 讀 PLA_BP_15 @ 0xFC46（PLA(乙太網路路)，word 訪問）
raw = ocp_read(0xFC46, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 寫回（HID）
ocp_write(0xFC46, MCU_PLA, BE_WORD, val)
```

##### `0xFC46` USB_BP_15　[隱藏]

- **域**：USB　**訪問寬度**：word　**屬性**：隱藏
- **功能**：USB 域斷點15。

**操作舉例**

```python
# 讀 USB_BP_15 @ 0xFC46（USB，word 訪問）
raw = ocp_read(0xFC46, MCU_USB, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 寫回（HID）
ocp_write(0xFC46, MCU_USB, BE_WORD, val)
```

##### `0xFC48` PLA_BP2_EN　[隱藏]

- **域**：PLA(乙太網路路)　**訪問寬度**：word　**屬性**：隱藏
- **功能**：第二組斷點使能。

**操作舉例**

```python
# 讀 PLA_BP2_EN @ 0xFC48（PLA(乙太網路路)，word 訪問）
raw = ocp_read(0xFC48, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 寫回（HID）
ocp_write(0xFC48, MCU_PLA, BE_WORD, val)
```

##### `0xFC48` USB_BP2_EN　[隱藏]

- **域**：USB　**訪問寬度**：word　**屬性**：隱藏
- **功能**：USB 域第二組斷點使能。

**操作舉例**

```python
# 讀 USB_BP2_EN @ 0xFC48（USB，word 訪問）
raw = ocp_read(0xFC48, MCU_USB, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# 寫回（HID）
ocp_write(0xFC48, MCU_USB, BE_WORD, val)
```

#### G15 SRAM 模擬與綠色乙太網路路（5 項）

##### `0x8011` SRAM_GREEN_CFG　[私有]

- **域**：SRAM/間接　**訪問寬度**：dword　**屬性**：私有
- **功能**：綠色乙太網路路設定。GREEN_ETH_EN 使能 Green Ethernet；R_TUNE_EN 使能傳送幅度/電阻自動調諧，配合線纜長度動態降功耗。

| 位段 | 值 |
|---|---|
| GREEN_ETH_EN | BIT(15) |
| R_TUNE_EN | BIT(11) |

**操作舉例**

```python
# 讀 SRAM_GREEN_CFG @ 0x8011（SRAM/間接，dword 訪問）
raw = ocp_read(0x8011, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 GREEN_ETH_EN（讀-改-寫，保持其餘位不變）
ocp_write(0x8011, MCU_USB, BE_DWORD, val | GREEN_ETH_EN)
```

##### `0x8012` SRAM_LPF_CFG　[私有]

- **域**：SRAM/間接　**訪問寬度**：dword　**屬性**：私有
- **功能**：低功耗功能(LPF)設定。LPF_AUTO_TUNE 使能低通濾波器/模擬引數自動調諧。

| 位段 | 值 |
|---|---|
| LPF_AUTO_TUNE | 0x8000 |

**操作舉例**

```python
# 讀 SRAM_LPF_CFG @ 0x8012（SRAM/間接，dword 訪問）
raw = ocp_read(0x8012, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 LPF_AUTO_TUNE（讀-改-寫，保持其餘位不變）
ocp_write(0x8012, MCU_USB, BE_DWORD, val | LPF_AUTO_TUNE)
```

##### `0x8080` SRAM_10M_AMP1　[私有]

- **域**：SRAM/間接　**訪問寬度**：dword　**屬性**：私有
- **功能**：10M 傳送幅度/偏置設定1，GDAC_IB_UPALL 調整千兆 DAC 上拉偏置電流。

| 位段 | 值 |
|---|---|
| GDAC_IB_UPALL | 0x0008 |

**操作舉例**

```python
# 讀 SRAM_10M_AMP1 @ 0x8080（SRAM/間接，dword 訪問）
raw = ocp_read(0x8080, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 GDAC_IB_UPALL（讀-改-寫，保持其餘位不變）
ocp_write(0x8080, MCU_USB, BE_DWORD, val | GDAC_IB_UPALL)
```

##### `0x8082` SRAM_10M_AMP2　[私有]

- **域**：SRAM/間接　**訪問寬度**：dword　**屬性**：私有
- **功能**：10M 傳送幅度設定2，AMP_DN 調整下拉幅度，用於波形/EMI 調校。

| 位段 | 值 |
|---|---|
| AMP_DN | 0x0200 |

**操作舉例**

```python
# 讀 SRAM_10M_AMP2 @ 0x8082（SRAM/間接，dword 訪問）
raw = ocp_read(0x8082, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 AMP_DN（讀-改-寫，保持其餘位不變）
ocp_write(0x8082, MCU_USB, BE_DWORD, val | AMP_DN)
```

##### `0x8084` SRAM_IMPEDANCE　[私有]

- **域**：SRAM/間接　**訪問寬度**：dword　**屬性**：私有
- **功能**：驅動阻抗設定，RX_DRIVING_MASK 設定接收/驅動阻抗，影響回波與匹配。

| 位段 | 值 |
|---|---|
| RX_DRIVING_MASK | 0x6000 |

**操作舉例**

```python
# 讀 SRAM_IMPEDANCE @ 0x8084（SRAM/間接，dword 訪問）
raw = ocp_read(0x8084, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 RX_DRIVING_MASK（讀-改-寫，保持其餘位不變）
ocp_write(0x8084, MCU_USB, BE_DWORD, val | RX_DRIVING_MASK)
```

#### G16 常量 / 特殊（非暫存器）（3 項）

##### `0xA387` DEVICE_ID_THINKPAD_USB_C_DOCK_GEN2　[常量]

- **域**：其他　**訪問寬度**：dword　**屬性**：常量
- **功能**：Lenovo ThinkPad USB-C Dock Gen2 塢站裝置標識常量，用於識別特定 OEM 塢站，非暫存器。

**操作舉例**

```python
# 讀 DEVICE_ID_THINKPAD_USB_C_DOCK_GEN2 @ 0xA387（其他，dword 訪問）
raw = ocp_read(0xA387, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
```

##### `0xB82E` SRAM_PHY_LOCK　[常量]

- **域**：SRAM/間接　**訪問寬度**：dword　**屬性**：常量
- **功能**：該宏在驅動中歸併了 PHY 鎖、收發描述符數量、緩衝尺寸、控制請求碼、位元組使能等一組常量，非單一暫存器。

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

**操作舉例**

```python
# 讀 SRAM_PHY_LOCK @ 0xB82E（SRAM/間接，dword 訪問）
raw = ocp_read(0xB82E, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# 置位 PHY_PATCH_LOCK（讀-改-寫，保持其餘位不變）
ocp_write(0xB82E, MCU_USB, BE_DWORD, val | PHY_PATCH_LOCK)
```

##### `0xFFFE0000` RX_LEN_MASK_2　[常量]

- **域**：其他　**訪問寬度**：dword　**屬性**：常量
- **功能**：接收長度掩碼常量(32 位)，用於解析接收描述符中的幀長度欄位，非 OCP 暫存器。

**操作舉例**

```python
# 讀 RX_LEN_MASK_2 @ 0xFFFE0000（其他，dword 訪問）
raw = ocp_read(0xFFFE0000, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
```

### 四、間接視窗位址全表（338 個訪問點）

| 視窗 | 位址 | 訪問方式 | 出現函式 |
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

> 其中連續位址段（如 0x80B5~0x8FFF、0xA000~0xA110、0xB8xx）為 DSP 機器碼/ramcode，無獨立位語義；其餘為可命名的設定/狀態暫存器。

### 五、RTCT 線纜診斷（Realtek Cable Test）——完整換算

#### 5.1 原理與定位

RTCT 是 Realtek **私有 TDR（Time-Domain Reflectometry，時域反射）**：PHY 向線對傳送脈衝，
測量反射回波的時間與幅度，從而判斷每一對（A/B/C/D，對應 MDI0~MDI3）的**故障型別與物理距離**。
它與獨立 PHY（RTL8211/8221/8125）的線纜診斷是同一套機制，只是在 RTL815x 上經 USB vendor
控制傳輸間接訪問，而不是獨立 MDIO 匯流排。

- **公開資料手冊未列**；主線 OpenWrt/核心 r8152 未實現 `ethtool --cable-test`（返回不支援）。
- 原廠 DAL（`Rtl8226b_*`）與直接暫存器訪問可用。
- **10M 鏈路不支援 RTCT**；離線（無鏈路）和線上（100M/1G/2.5G）都可測，結果暫存器不同。

#### 5.2 控制暫存器 0xA422（MMD31 / PLA 間接，逐位）

| Bit | 名稱 | 型別 | 含義 |
|:---:|------|:---:|------|
| 15 | rtct_done | RO/RC | 1=測試完成；啟動前先寫 0 清除 |
| 7 | RTCT_CH_D | RW | 選線對 D |
| 6 | RTCT_CH_C | RW | 選線對 C |
| 5 | RTCT_CH_B | RW | 選線對 B |
| 4 | RTCT_CH_A | RW | 選線對 A |
| 0 | RTCT_ENABLE | SC | 寫 1 啟動，硬體自動清零 |

#### 5.3 離線（無鏈路）測試流程

1. 讀 `0xA434`（PHYSR）確認無鏈路。
2. 讀改寫 `0xA422`，把 bit15 寫 0 清完成標誌，**等待 1 ms** 讓晶片復位內部狀態。
3. 置 bit4~bit7 選擇要測的線對（四線對全測 = 0xF0）。
4. 置 bit0=1 啟動（此時 `0xA422 = 0x00F1`）。
5. 輪詢 bit15，直到 rtct_done=1。

#### 5.4 離線結果：長度 / 狀態索引（經 0xA436→0xA438）

| 線對 | 長度索引(寫 A436) | 狀態索引(寫 A436) |
|:---:|:---:|:---:|
| A | `0x8029` | `0x8027` |
| B | `0x802D` | `0x802B` |
| C | `0x8031` | `0x802F` |
| D | `0x8035` | `0x8033` |

**長度完整換算（離線，單位 cm）：**

\[
L_{\text{cm}}=\frac{\text{phydata}\times 100}{80}=\text{phydata}\times 1.25
\]

其中 phydata 是寫長度索引後從 `0xA438` 讀回的 16 位原始計數；係數 100/80 把 DSP 計數換算成釐米。
數值舉例（整數除法，與原廠 C 完全一致）：

| phydata | 計算 | 長度(cm) | 長度(m) |
|:---:|:---:|:---:|:---:|
| 80 | 80×100/80 | 100 | 1.00 |
| 100 | 100×100/80 | 125 | 1.25 |
| 200 | 200×100/80 | 250 | 2.50 |
| 400 | 400×100/80 | 500 | 5.00 |

**狀態完整換算（離線，原廠 `Rtl8226b_rtctResult_convert`）：**

| 原始值 | 狀態 | 含義 |
|:---:|------|------|
| `0x60` | Normal | 線對完好（96） |
| `0x48` | Open | 開路（72） |
| `0x50` | Short | 短路（80） |
| `0x42` | Mismatch-Open | 阻抗失配—開路（>130 Ω） |
| `0x44` | Mismatch-Short | 阻抗失配—短路（<77 Ω） |
| 其他 | FAILURE | 保留/異常 |

#### 5.5 線上（有鏈路）結果：按速率直接讀

線上結果**不走 0xA436 索引**，直接讀專用暫存器；原始計數以"米"為單位，×100 轉釐米。

| 速率 | 暫存器 | 有效位 | 完整換算公式 |
|:---:|:---:|:---:|------|
| 100M | `0xA880` | bit7:0 | rxLen=txLen=(phydata & 0xFF)×100 |
| 1G | `0xA880` | bit7:0 | 每對長度=(phydata & 0xFF)×100 |
| 2.5G | `0xACBA` | bit9:2 | 每對長度=((phydata & 0x3FC)>>2)×100 |
| 10M | — | — | 不支援 |

數值舉例：
- 100M/1G：`0xA880` 讀回 30 → 30×100 = **3000 cm = 30 m**。
- 2.5G：`0xACBA` 讀回 0x0078（=120），(120 & 0x3FC)>>2 = 30 → 30×100 = **3000 cm = 30 m**。

#### 5.6 溫度感測器（同屬間接視窗，2.5G 智慧熱管理）

| 專案 | 暫存器/索引 | 完整換算 |
|------|:---:|------|
| 功能使能 | A436=`0x817D`，讀 A438 bit12 | 1=溫度檢測使能（預設開） |
| 當前溫度 | `0xBD84` bit9:0 | \(T(°C)=(\text{phydata}\ \&\ 0x3FF)/2\) |
| 過熱閾值 | `0xB54C` bit15:6 | \(T_{th}(°C)=((\text{phydata}\ \&\ 0xFFC0)>>6)/2\) |

數值舉例：
- `0xBD84`=0x0064（100）→ 100/2 = **50 °C**。
- `0xB54C`=0x1000（4096）→ (4096>>6)/2 = 4096/128 = **32 °C**。

#### 5.7 完整 C 實現（可直接移植，暫存器名與原廠一致）

```c
/* 啟動：離線四線對 RTCT */
u16 v;
read_mmd31(0xA422, &v);
v &= ~BIT(15);                 /* 清 done */
write_mmd31(0xA422, v);
mdelay(1);
v |= BIT(7)|BIT(6)|BIT(5)|BIT(4);  /* 選 ABCD */
write_mmd31(0xA422, v);
write_mmd31(0xA422, v | BIT(0));   /* 啟動 */

do { read_mmd31(0xA422, &v); } while (!(v & BIT(15)));  /* 等完成 */

/* 離線：通道 A 長度與狀態 */
u16 raw;
write_mmd31(0xA436, 0x8029); read_mmd31(0xA438, &raw);
u32 len_cm = (u32)raw * 100 / 80;     /* 長度 cm */
write_mmd31(0xA436, 0x8027); read_mmd31(0xA438, &raw);
/* raw: 0x60 正常 / 0x48 開路 / 0x50 短路 / 0x42 失配開路 / 0x44 失配短路 */

/* 線上 2.5G 長度 */
read_mmd31(0xACBA, &raw);
u32 len = ((raw & 0x3FC) >> 2) * 100; /* cm */
```

> 在 RTL815x 上，`read_mmd31/write_mmd31` 對應 r8152 驅動的 `sram_read/sram_write`
> （OCP_SRAM_ADDR=0xA436, OCP_SRAM_DATA=0xA438），最終都由 EP0 vendor 控制傳輸下發。

### 六、PHY 微碼 / ramcode 完整資料

#### 6.1 微碼是什麼、怎麼載入

這裡的"微碼"不是 8051 主 MCU 的韌體（那部分在晶片內 ROM），而是 **PHY DSP 的可執行 ramcode
與模擬引數補丁**。它們在初始化時由主機經間接視窗（0xA436/0xA438）寫入 PHY 的指令/資料 SRAM，
用於修正 DSP 演演算法、校準模擬前端、調整傳送幅度/阻抗/均衡器。

原廠載入順序（見 8.1.4）：先 `Lock Main` 加鎖，按 **n0 → n1 → n2 → uc2**（NC&UC 階段），
再 **uc**（UC 階段），最後寫 data、釋放鎖並觸發 PHY 復位。

#### 6.2 RTL815x 適用性對照（關鍵）

| 原廠獨立 PHY 微碼 | 對應 RTL815x 內的函式 | 適用型號 | 同源關係 |
|---|---|---|---|
| n0/n1/n2/uc2/uc（MMD31） | `r8156_ram_code` / `r8156_firmware` | **RTL8156、8156B（2.5G）** | tgphy 與 RTL8221B/8125B **直接同源，可一一對應** |
| 同上（tgphy 路徑） | `r8157_firmware` | **RTL8157（5G）、RTL8159（10G）** | 同 tgphy 平臺，速率更高 |
| 上一代 GPHY 微碼 | `r8153_firmware` | RTL8153/8153B/8153C（千兆） | 與 RTL8211 同源，**碼不同但載入機制相同** |
| 百兆簡單 patch | `r8152b_firmware` | RTL8152/8152B/8152BN（百兆） | 與 RTL8201 同源，引數較少 |

> 結論：下面完整複製的 n0/n1/n2/uc2/uc 序列，**可直接用於 RTL8156/8157/8159 的內部 tgphy**
> （物理上同一 DSP 核，只是訪問入口從獨立 MDIO 換成 USB→OCP）；對 RTL8153/8152 僅機制可參考，
> 實際碼值需用各自 `*_firmware` 函式內的序列，不能混用。

#### 6.3 完整微碼序列（逐條複製，未刪減）

以下為原廠 `MMD_REG` 陣列，元素 `{dev, addr, value}`：dev 固定 31，addr 為 0xA436（索引）
或 0xA438（資料），連續 0xA438 行表示同一索引下順序寫入。

##### 8.1.5 微碼錶完整資料（ramcode 逐條複製）

下列各表為原廠 `MMD_REG` 陣列，元素 `{ dev, addr, value }`：dev 固定 31（MMD31），addr 為 `0xa436`（索引）或 `0xa438`（資料），value 為寫入值；連續 `0xa438` 行表示同一索引下順序寫入。以下為完整原始序列，未做刪減。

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

（空表，原廠原始碼中無任何條目）

**isram_patch（Rtl8226b_isram_patch）**

（空表，原廠原始碼中無任何條目）

> 上述序列為原廠內部 DSP/模擬微碼與引數，原廠未提供符號名與逐 bit 定義；此處按原始順序完整保留，未推測欄位含義。


### 七、Linux 下操作示例

#### 1. 最常用：ethtool / ip（無需寫程式碼）

```bash
# 檢視鏈路、速率、雙工、PHY 統計
ip link show enx00e04cxxxx
ethtool enx00e04cxxxx
ethtool -i enx00e04cxxxx          # 驅動/版本/匯流排
ethtool -S enx00e04cxxxx          # PHY/驅動統計計數器
ethtool -e enx00e04cxxxx          # 讀 EEPROM/OTP（驅動支援時）
ethtool -g/-G enx00e04cxxxx       # 檢視/設定 ring
ethtool -k/-K enx00e04cxxxx       # 檢視/設定 offload（checksum/TSO/VLAN）

# 執行時改 MAC（寫 PLA_IDR，斷電後 OTP 預設仍在）
sudo ip link set enx00e04cxxxx down
sudo ip link set enx00e04cxxxx address 00:e0:4c:11:22:33
sudo ip link set enx00e04cxxxx up
```

#### 2. 嵌入式：裝置樹指定 MAC（驅動第一優先順序讀取）

```dts
&usbhost {
    rtl8153: ethernet@1 {
        compatible = "realtek,rtl8153";
        reg = <1>;
        local-mac-address = [00 e0 4c 11 22 33];
    };
};
```

#### 3. 使用者態直接訪問暫存器：pyusb（vendor 控制傳輸）

核心是 EP0 控制傳輸：`bmRequestType=0xC0(讀)/0x40(寫)`，`bRequest=0x05`，
`wValue=暫存器位址`，`wIndex=MCU型別 | 位元組使能`。

```python
# pip install pyusb
import usb.core, usb.util

VID, PID = 0x0bda, 0x8153            # 按實際 PID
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

# 讀 MAC（PLA_IDR=0xC000，讀 8 位元組，低 6 位元組有效）
raw = ocp_read(0xC000, MCU_PLA, BE_SIX, 8)
print("MAC =", ":".join(f"{b:02x}" for b in raw[:6]))

# 讀 USB 裝置狀態（USB_DEV_STAT=0xB808，USB 域，dword）
st = ocp_read(0xB808, MCU_USB, BE_DWORD, 4)
print("DEV_STAT = 0x%02x" % st[0])
```

> 注意：標準驅動(r8152)已繫結裝置時，使用者態再發 vendor 請求可能與驅動衝突；
> 除錯可先 `sudo unbind` 驅動，或在自有韌體/無驅動狀態下進行。位址必須 4 位元組對齊。

#### 4. 使用者態 C 版：libusb

```c
#include <libusb-1.0/libusb.h>
int main(void) {
    libusb_init(NULL);
    libusb_device_handle *h = libusb_open_device_with_vid_pid(
        NULL, 0x0bda, 0x8153);
    unsigned char buf[8] = {0};
    int transferred;
    /* 讀 PLA_IDR：IN(0xC0), req=0x05, val=0xC000, index=0x0100|0x3f */
    libusb_control_transfer(h, 0xC0, 0x05, 0xC000,
        0x0100 | 0x3f, buf, 8, 1000);
    return 0;
}
```
編譯：`gcc t.c $(pkg-config --cflags --libs libusb-1.0)`

#### 5. 核心驅動內：r8152 提供的 OCP 介面（寫核心模組時）

```c
/* 單位元組/16位/32位讀寫，type 取 MCU_TYPE_PLA / MCU_TYPE_USB */
int ocp_read_byte (struct r8152 *tp, u16 type, u16 addr, u8 *data);
int ocp_read_word (struct r8152 *tp, u16 type, u16 addr, u16 *data);
int ocp_read_dword(struct r8152 *tp, u16 type, u16 addr, u32 *data);
int ocp_write_byte (struct r8152 *tp, u16 type, u16 addr, u8 data);
int ocp_write_word (struct r8152 *tp, u16 type, u16 addr, u16 data);
int ocp_write_dword(struct r8152 *tp, u16 type, u16 addr, u32 data);

/* 位操作便捷宏 */
ocp_word_set_bits(tp, MCU_TYPE_PLA, PLA_RCR, RCR_APM);
ocp_dword_clr_bits(tp, MCU_TYPE_USB, USB_LPM_CONFIG, LPM_U1U2_EN);

/* PHY 訪問：標準 MDIO（OCP_BASE_MII 對映）/ 廠商私有 / tgphy */
r8152_mdio_read(tp, MII_BMCR);
r8152_phy_read(tp, 0x????);     /* 經 PLA_OCP_GPHY_BASE 選頁 */
rtl_tgphy_access(tp, addr, &v, false);
```

#### 6. PHY 除錯工具的注意點

- 內部 PHY 是**晶片內模組、固定位址 32**，不掛在 Linux 外部 `mii_bus` 上，
  所以 `mdio-tools`/`phytool` 通常**列舉不到**它；
- 要直接讀寫 PHY 暫存器，需走上面的 **vendor 控制傳輸**（PLA_PHYAR 或 GPHY 間接視窗），
  或使用驅動提供的 `ethtool` 統計/EEPROM 介面。

---

# 附錄　RTL815x 暫存器全量資料表（CSV 原樣，195 項）

| 位址 | 域 | 暫存器 | 訪問寬度 | 分組 | 屬性 | 功能描述 | 位段 |
|---|---|---|---|---|---|---|---|
| 0x8011 | SRAM/間接 | SRAM_GREEN_CFG |  | G15 | 私有 | 綠色乙太網路路設定。GREEN_ETH_EN 使能 Green Ethernet；R_TUNE_EN 使能傳送幅度/電阻自動調諧，配合線纜長度動態降功耗。 | GREEN_ETH_EN=BIT(15); R_TUNE_EN=BIT(11) |
| 0x8012 | SRAM/間接 | SRAM_LPF_CFG |  | G15 | 私有 | 低功耗功能(LPF)設定。LPF_AUTO_TUNE 使能低通濾波器/模擬引數自動調諧。 | LPF_AUTO_TUNE=0x8000 |
| 0x801E | SRAM/間接 | SRAM_GPHY_FW_VER |  | G11 | 私有 | 千兆/2.5G PHY 內部 SRAM 韌體(ramcode)版本號，驅動據此判斷是否需要下發更新補丁。 |  |
| 0x8080 | SRAM/間接 | SRAM_10M_AMP1 |  | G15 | 私有 | 10M 傳送幅度/偏置設定1，GDAC_IB_UPALL 調整千兆 DAC 上拉偏置電流。 | GDAC_IB_UPALL=0x0008 |
| 0x8082 | SRAM/間接 | SRAM_10M_AMP2 |  | G15 | 私有 | 10M 傳送幅度設定2，AMP_DN 調整下拉幅度，用於波形/EMI 調校。 | AMP_DN=0x0200 |
| 0x8084 | SRAM/間接 | SRAM_IMPEDANCE |  | G15 | 私有 | 驅動阻抗設定，RX_DRIVING_MASK 設定接收/驅動阻抗，影響回波與匹配。 | RX_DRIVING_MASK=0x6000 |
| 0xA387 | 其他 | DEVICE_ID_THINKPAD_USB_C_DOCK_GEN2 |  | G16 | 常量 | Lenovo ThinkPad USB-C Dock Gen2 塢站裝置標識常量，用於識別特定 OEM 塢站，非暫存器。 |  |
| 0xA400 | SRAM/間接 | OCP_BASE_MII |  | G4 | 私有 | 標準 MII/MDIO 暫存器組的 OCP 對映基址(0xA400)。Clause22 暫存器按 reg*2 偏移訪問。 |  |
| 0xA41A | SRAM/間接 | OCP_EEE_AR |  | G8 | 私有 | EEE 間接訪問暫存器。FUN_ADDR 選擇位址、FUN_DATA 選擇資料視窗，用於 EEE 子暫存器間接讀寫。 | FUN_ADDR=0x0000; FUN_DATA=0x4000 |
| 0xA41C | SRAM/間接 | OCP_EEE_DATA |  | G8 | 私有 | EEE 間接訪問資料暫存器，配合 OCP_EEE_AR 讀寫 EEE 引數。 |  |
| 0xA420 | SRAM/間接 | OCP_PHY_STATUS |  | G4 | 私有 | PHY 全域性狀態機。PHY_STAT_MASK 取狀態：EXT_INIT(擴充初始化)、LAN_ON(鏈路正常)、PWRDN(斷電)等。 | PHY_STAT_MASK=0x0007; PHY_STAT_EXT_INIT=2; PHY_STAT_LAN_ON=3; PHY_STAT_PWRDN=5 |
| 0xA424 | SRAM/間接 | OCP_INTR_EN |  | G4 | 私有 | PHY 中斷使能。INTR_SPEED_FORCE 強制速度相關中斷。 | INTR_SPEED_FORCE=BIT(3) |
| 0xA42C | SRAM/間接 | OCP_NCTL_CFG |  | G4 | 私有 | NIC/模擬控制設定。PGA_RETURN_EN 使能可程式設計增益放大器返回路徑。 | PGA_RETURN_EN=BIT(1) |
| 0xA430 | SRAM/間接 | OCP_POWER_CFG |  | G5 | 私有 | PHY 電源設定。EN_ALDPS 使能自動鏈路下降節能；EN_10M_PLLOFF 允許 10M 關 PLL；EEE_CLKDIV_EN 使能 EEE 時脈分頻。 | EEE_CLKDIV_EN=0x8000; EN_ALDPS=0x0004; EN_10M_PLLOFF=0x0001 |
| 0xA432 | SRAM/間接 | OCP_EEE_CFG |  | G8 | 私有 | EEE 設定。EEE10_EN 使能 10M EEE；CTAP_SHORT_EN 使能線纜抽頭/短距檢測。 | CTAP_SHORT_EN=0x0040; EEE10_EN=0x0010 |
| 0xA436 | SRAM/間接 | OCP_SRAM_ADDR |  | G4 | 私有 | PHY SRAM 間接訪問位址暫存器。 |  |
| 0xA438 | SRAM/間接 | OCP_SRAM_DATA |  | G4 | 私有 | PHY SRAM 間接訪問資料暫存器，配合 addr 讀寫 PHY 內部 SRAM。 |  |
| 0xA442 | SRAM/間接 | OCP_DOWN_SPEED |  | G5 | 私有 | 降速/時脈設定。EN_EEE_* 控制各速率 EEE；EN_10M_CLKDIV 使能 10M 時脈分頻；EN_10M_BGOFF 關閉 10M 帶隙以省電。 | EN_EEE_CMODE=BIT(14); EN_EEE_1000=BIT(13); EN_EEE_100=BIT(12); EN_10M_CLKDIV=BIT(11); EN_10M_BGOFF=0x0080 |
| 0xA5C4 | SRAM/間接 | OCP_EEE_ABLE |  | G8 | 私有 | 本端 EEE 能力暫存器（支援的速率能力）。 |  |
| 0xA5D0 | SRAM/間接 | OCP_EEE_ADV |  | G8 | 私有 | EEE 通告(advertise)暫存器，自協商時通告 EEE 能力。 |  |
| 0xA5D2 | SRAM/間接 | OCP_EEE_LPABLE |  | G8 | 私有 | 鏈路夥伴 EEE 能力(link partner ability)暫存器。 |  |
| 0xA5D4 | SRAM/間接 | OCP_10GBT_CTRL |  | G4 | 私有 | 多速率/10G BASE-T 控制。RTL_ADV2_5G_F_R 通告 2.5G 能力。 | RTL_ADV2_5G_F_R=BIT(5) |
| 0xA5D6 | SRAM/間接 | OCP_10GBT_STAT |  | G4 | 私有 | 多速率/10G BASE-T 狀態暫存器。 |  |
| 0xA6D0 | SRAM/間接 | OCP_EEE_LPABLE2 |  | G8 | 私有 | 第二組鏈路夥伴 EEE 能力（高速率頁）。 |  |
| 0xA6D4 | SRAM/間接 | OCP_EEE_ADV2 |  | G8 | 私有 | 第二組 EEE 通告（高速率頁）。 |  |
| 0xA6EC | SRAM/間接 | OCP_EEE_ABLE2 |  | G8 | 私有 | 第二組本端 EEE 能力（高速率頁）。 |  |
| 0xA708 | SRAM/間接 | OCP_PHY_STATE |  | G4 | 私有 | PHY 狀態。TXDIS_STATE 傳送禁止狀態；ABD_STATE 模擬/偏置狀態。 | TXDIS_STATE=0x01; ABD_STATE=0x02 |
| 0xB41E | USB | USB_USB2PHY |  | G9 | 私有 | USB2.0 PHY 控制。USB2PHY_SUSPEND 掛起 PHY；USB2PHY_L1 進入 L1 低功耗。 | USB2PHY_SUSPEND=0x0001; USB2PHY_L1=0x0002 |
| 0xB426 | USB | USB_SSPHYLINK1 |  | G9 | 私有 | SuperSpeed PHY 鏈路控制1。DELAY_PHY_PWR_CHG 延遲 PHY 電源切換以穩定。 | DELAY_PHY_PWR_CHG=BIT(1) |
| 0xB428 | USB | USB_SSPHYLINK2 | word | G9 | 私有 | SuperSpeed PHY 鏈路控制2。pwd_dn_scale_mask 設定斷電/下電比例引數。 | pwd_dn_scale_mask=0x3ffe |
| 0xB45E | USB | USB_L1_CTRL |  | G6 | 私有 | USB2.0 L1 鏈路電源管理控制。 |  |
| 0xB460 | USB | USB_U2P3_CTRL |  | G9 | 私有 | USB2-PHY3/U2P3 電源控制。U2P3_ENABLE 使能該電源域；RX_DETECT8 接收器檢測。 | U2P3_ENABLE=0x0001; RX_DETECT8=BIT(3) |
| 0xB464 | USB | USB_CSR_DUMMY1 |  | G10 | 私有 | CSR 測試/功能暫存器1。DYNAMIC_BURST 使能動態突發傳輸以提升匯流排效率。 | DYNAMIC_BURST=0x0001 |
| 0xB466 | USB | USB_CSR_DUMMY2 |  | G10 | 私有 | CSR 測試/功能暫存器2。EP4_FULL_FC 使能端點滿時流控。 | EP4_FULL_FC=0x0001 |
| 0xB800 | SRAM/間接 | OCP_PHY_PATCH_STAT |  | G4 | 私有 | PHY 補丁狀態。PATCH_READY 表示 ramcode 補丁就緒。 | PATCH_READY=BIT(6) |
| 0xB808 | USB | USB_DEV_STAT |  | G9 | 公開 | USB 裝置連線狀態。STAT_SPEED_MASK 取當前 USB 速率：HIGH(高速)、FULL(全速)等。 | STAT_SPEED_MASK=0x0006; STAT_SPEED_HIGH=0x0000; STAT_SPEED_FULL=0x0002 |
| 0xB820 | SRAM/間接 | OCP_PHY_PATCH_CMD |  | G4 | 私有 | PHY 補丁命令。PATCH_REQUEST 請求載入/執行 ramcode。 | PATCH_REQUEST=BIT(4) |
| 0xB82E | SRAM/間接 | OCP_PHY_LOCK |  | G4 | 私有 | PHY 補丁鎖。PATCH_LOCK 鎖定補丁載入狀態。 | PATCH_LOCK=BIT(0) |
| 0xB82E | SRAM/間接 | SRAM_PHY_LOCK |  | G16 | 常量 | 該宏在驅動中歸併了 PHY 鎖、收發描述符數量、緩衝尺寸、控制請求碼、位元組使能等一組常量，非單一暫存器。 | PHY_PATCH_LOCK=0x0001; RTL8152_MAX_TX=4; RTL8152_MAX_RX=10; INTBUFSIZE=2; RTL8152_RX_MAX_PENDING=4096; RTL8152_RXFG_HEADSZ=256; RTL8152_TXFG_HEADSZ=256; INTR_LINK=0x0004; RTL8152_REQT_READ=0xc0; RTL8152_REQT_WRITE=0x40; RTL8152_REQ_GET_REGS=0x05; RTL8152_REQ_SET_REGS=0x05; BYTE_EN_DWORD=0xff; BYTE_EN_WORD=0x33; BYTE_EN_BYTE=0x11; BYTE_EN_SIX_BYTES=0x3f; BYTE_EN_START_MASK=0x0f; BYTE_EN_END_MASK=0xf0; RTL8152_RMS=(VLAN_ETH_FRAME_LEN + ETH_FCS_LEN); RTL8153_RMS=RTL8153_MAX_PACKET; RTL8152_TX_TIMEOUT=(5 * HZ); RTL_MAX_SG_NUM=(MAX_SKB_FRAGS + 1) |
| 0xB87C | SRAM/間接 | OCP_SRAM2_ADDR |  | G4 | 私有 | 第二組 PHY SRAM 間接訪問位址。 |  |
| 0xB87E | SRAM/間接 | OCP_SRAM2_DATA |  | G4 | 私有 | 第二組 PHY SRAM 間接訪問資料。 |  |
| 0xBC06 | SRAM/間接 | OCP_ADC_CFG |  | G9 | 私有 | ADC 模擬前端設定。ADC_EN 使能模數轉換；CKADSEL_L 時脈/ADC 選擇；EN_EMI_L 降低 EMI。 | CKADSEL_L=0x0100; ADC_EN=0x0080; EN_EMI_L=0x0040 |
| 0xBCFC | SRAM/間接 | OCP_ADC_IOFFSET |  | G9 | 私有 | ADC 電流偏置偏移校準暫存器。 |  |
| 0xC000 | PLA(乙太網路路) | PLA_IDR |  | G2 | 公開 | Individual/MAC 位址暫存器(6 位元組)，當前生效的 MAC 位址，可讀寫。 |  |
| 0xC010 | PLA(乙太網路路) | PLA_RCR | dword | G2 | 公開 | 接收設定暫存器。AAP 接收所有實體位址；APM 物理多播；AM 多播；AB 廣播；SLOT_EN 使能時隙。 | RCR_AAP=0x00000001; RCR_APM=0x00000002; RCR_AM=0x00000004; RCR_AB=0x00000008; RCR_ACPT_ALL=(RCR_AAP \| RCR_APM \| RCR_AM \| RCR_AB); SLOT_EN=BIT(11) |
| 0xC012 | PLA(乙太網路路) | PLA_RCR1 |  | G2 | 私有 | 接收設定擴充1。INNER_VLAN/OUTER_VLAN 控制內/外層 VLAN 過濾。 | OUTER_VLAN=BIT(7); INNER_VLAN=BIT(6) |
| 0xC016 | PLA(乙太網路路) | PLA_RMS | word | G2 | 公開 | 接收最大幀長度(Rx Max Size)，限制單幀最大位元組數。 |  |
| 0xC0A0 | PLA(乙太網路路) | PLA_RXFIFO_CTRL0 | byte/dword | G3 | 私有 | 接收 FIFO 控制0，設定閾值1（NORMAL/OOB 兩種閾值）。 | RXFIFO_THR1_NORMAL=0x00080002; RXFIFO_THR1_OOB=0x01800003 |
| 0xC0A2 | PLA(乙太網路路) | PLA_RXFIFO_FULL | byte/word | G3 | 私有 | 接收 FIFO 滿閾值，RXFIFO_FULL_MASK 設定滿水位。 | RXFIFO_FULL_MASK=0xfff |
| 0xC0A4 | PLA(乙太網路路) | PLA_RXFIFO_CTRL1 | dword/word | G3 | 私有 | 接收 FIFO 控制1，閾值2（FULL/HIGH/OOB/NORMAL）。 | RXFIFO_THR2_FULL=0x00000060; RXFIFO_THR2_HIGH=0x00000038; RXFIFO_THR2_OOB=0x0000004a; RXFIFO_THR2_NORMAL=0x00a0 |
| 0xC0A6 | PLA(乙太網路路) | PLA_RX_FIFO_FULL | word | G3 | 私有 | 接收 FIFO 滿狀態/閾值暫存器。 |  |
| 0xC0A8 | PLA(乙太網路路) | PLA_RXFIFO_CTRL2 | dword/word | G3 | 私有 | 接收 FIFO 控制2，閾值3（多檔水位）。 | RXFIFO_THR3_FULL=0x00000078; RXFIFO_THR3_HIGH=0x00000048; RXFIFO_THR3_OOB=0x0000005a; RXFIFO_THR3_NORMAL=0x0110 |
| 0xC0AA | PLA(乙太網路路) | PLA_RX_FIFO_EMPTY | word | G3 | 私有 | 接收 FIFO 空閾值/狀態暫存器。 |  |
| 0xC0B0 | PLA(乙太網路路) | PLA_DMY_REG0 |  | G2 | 私有 | 啞/功能暫存器0。ECM_ALDPS 控制 ECM 模式自動鏈路下降節能。 | ECM_ALDPS=0x0002 |
| 0xC0B4 | PLA(乙太網路路) | PLA_FMC |  | G2 | 私有 | 多播過濾控制。FCR_MCU_EN 使能多播過濾/MCU 控制。 | FMC_FCR_MCU_EN=0x0001 |
| 0xC0B6 | PLA(乙太網路路) | PLA_CFG_WOL | word | G7 | 公開 | WOL 設定。MAGIC_EN 使能 Magic Packet 喚醒。 | MAGIC_EN=0x0001 |
| 0xC0BC | PLA(乙太網路路) | PLA_TEREDO_CFG | byte | G7 | 私有 | Teredo 隧道設定。TEREDO_SEL 選擇；WAKE_MASK/RS_EVENT_MASK 喚醒與事件；OOB_TEREDO_EN 帶外使能。 | TEREDO_SEL=0x8000; TEREDO_WAKE_MASK=0x7f00; TEREDO_RS_EVENT_MASK=0x00fe; OOB_TEREDO_EN=0x0001 |
| 0xC0C4 | PLA(乙太網路路) | PLA_TEREDO_WAKE_BASE | word | G7 | 私有 | Teredo 喚醒基址暫存器。 |  |
| 0xC416 | SRAM/間接 | OCP_SYSCLK_CFG |  | G5 | 私有 | 系統時脈設定，控制系統時脈分頻/門控。 |  |
| 0xCBF8 | USB | USB_CONNECT_TIMER | word | G10 | 私有 | 連線定時器。 |  |
| 0xCBFC | USB | USB_MSC_TIMER | word | G10 | 私有 | MSC(自動安裝/大容量儲存)定時器。 |  |
| 0xCD00 | PLA(乙太網路路) | PLA_MAR |  | G2 | 公開 | 多播位址雜湊表暫存器組，按 CRC 雜湊過濾組播位址。 |  |
| 0xCD54 | USB | USB_OUTER_FW_VER |  | G11 | 私有 | 外部(outer)韌體版本號。 |  |
| 0xCFC0 | USB | USB_BURST_SIZE | word | G10 | 私有 | 突發傳輸尺寸設定。 |  |
| 0xCFCA | USB | USB_FW_FIX_EN0 |  | G11 | 私有 | 韌體修復使能0。FW_FIX_SUSPEND 掛起相關修復。 | FW_FIX_SUSPEND=BIT(14) |
| 0xCFCC | USB | USB_FW_FIX_EN1 |  | G11 | 私有 | 韌體修復使能1。FW_IP_RESET_EN IP 復位修復。 | FW_IP_RESET_EN=BIT(9) |
| 0xCFD6 | USB | USB_FW_PLA_VER | byte/word | G11 | 私有 | PLA 域韌體版本。 |  |
| 0xCFD7 | USB | USB_FW_USB_VER | byte | G11 | 私有 | USB 域韌體版本。 |  |
| 0xCFD8 | USB | USB_LPM_CONFIG |  | G6 | 私有 | USB 鏈路電源設定。LPM_U1U2_EN 使能 U1/U2 低功耗。 | LPM_U1U2_EN=BIT(0) |
| 0xCFDB | USB | USB_EFUSE | byte | G12 | 私有 | USB 側 eFuse 控制。PASS_THRU_MASK 直通掩碼。 | PASS_THRU_MASK=BIT(0) |
| 0xCFEE | USB | USB_ECM_OPTION |  | G10 | 私有 | ECM 選項。BYPASS_MAC_RESET 旁路 MAC 復位。 | BYPASS_MAC_RESET=BIT(5) |
| 0xCFEF | USB | USB_CSTMR | byte | G10 | 私有 | 客戶/定時器暫存器。FORCE_SUPER 強制 SuperSpeed。 | FORCE_SUPER=BIT(0) |
| 0xCFFF | USB | USB_MISC_2 |  | G6 | 私有 | 雜項2。UPS_NO_UPS 禁用 UPS；UPS_FORCE_PWR_DOWN 強制斷電。 | UPS_NO_UPS=BIT(7); UPS_FORCE_PWR_DOWN=BIT(0) |
| 0xD000 | PLA(乙太網路路) | PLA_BACKUP |  | G2 | 公開 | 出廠預設 MAC 備份暫存器，儲存 OTP/EEPROM 自動載入的硬體預設位址；IDR 丟失時可從此恢復。 |  |
| 0xD1A0 | PLA(乙太網路路) | PLA_BDC_CR |  | G10 | 私有 | BDC/批次控制。ALDPS_PROXY_MODE 節能代理模式。 | ALDPS_PROXY_MODE=0x0001 |
| 0xD26B | USB | USB_ECM_OP |  | G10 | 私有 | ECM 操作。EN_ALL_SPEED 使能所有速率。 | EN_ALL_SPEED=BIT(0) |
| 0xD284 | USB | USB_GPHY_CTRL | word | G4 | 私有 | GPHY 控制。GPHY_PATCH_DONE 補丁完成；BYPASS_FLASH 旁路 Flash；BACKUP_RESTRORE 備份恢復。 | GPHY_PATCH_DONE=BIT(2); BYPASS_FLASH=BIT(5); BACKUP_RESTRORE=BIT(6) |
| 0xD2CC | PLA(乙太網路路) | PLA_TEREDO_TIMER | dword | G7 | 私有 | Teredo 定時器。 |  |
| 0xD2E8 | PLA(乙太網路路) | PLA_REALWOW_TIMER | word | G7 | 私有 | RealWoW 遠端喚醒定時器（NAT 穿透保活/喚醒）。 |  |
| 0xD32A | USB | USB_SPEED_OPTION | word | G6 | 私有 | 速度/斷電選項。RG_PWRDN_EN 使能斷電；ALL_SPEED_OFF 關閉所有速率。 | RG_PWRDN_EN=BIT(8); ALL_SPEED_OFF=BIT(9) |
| 0xD334 | USB | USB_FW_CTRL |  | G11 | 私有 | 韌體控制。AUTO_SPEEDUP 自動加速；FLOW_CTRL_PATCH_OPT/2 流控補丁選項。 | FLOW_CTRL_PATCH_OPT=BIT(1); AUTO_SPEEDUP=BIT(3); FLOW_CTRL_PATCH_2=BIT(8) |
| 0xD340 | USB | USB_FC_TIMER | word | G10 | 私有 | 流控(Flow Control)定時器。CTRL_TIMER_EN 使能定時，用於 pause/流控幀計時。 | CTRL_TIMER_EN=BIT(15) |
| 0xD388 | PLA(乙太網路路) | PLA_UPHY_TIMER | word | G9 | 私有 | USB PHY 定時器。 |  |
| 0xD38A | PLA(乙太網路路) | PLA_SUSPEND_FLAG |  | G1 | 私有 | 掛起標誌。LINK_CHG_EVENT 鏈路變化事件。 | LINK_CHG_EVENT=BIT(0) |
| 0xD38C | PLA(乙太網路路) | PLA_INDICATE_FALG |  | G1 | 私有 | 狀態指示標誌。UPCOMING_RUNTIME_D3 即將進入 D3；PREBOOT_OPTION 預啟動選項。 | UPCOMING_RUNTIME_D3=BIT(0); PREBOOT_OPTION=BIT(1) |
| 0xD38C | PLA(乙太網路路) | PLA_MACDBG_PRE | word | G14 | 隱藏 | MAC 除錯(前置)。DEBUG_OE 除錯輸出使能；DEBUG_LTSSM 選擇 LTSSM 除錯訊號。 | DEBUG_OE=BIT(0); DEBUG_LTSSM=0x0082 |
| 0xD38E | PLA(乙太網路路) | PLA_MACDBG_POST | word | G14 | 隱藏 | MAC 除錯(後置)，同上，用於內部狀態機 LTSSM 觀測。 | DEBUG_OE=BIT(0); DEBUG_LTSSM=0x0082 |
| 0xD398 | PLA(乙太網路路) | PLA_EXTRA_STATUS | word | G4 | 私有 | 額外狀態。CUR_LINK_OK 鏈路正常；LINK_CHANGE_FLAG 鏈路變化；U3P3_CHECK_EN；POLL_LINK_CHG。 | CUR_LINK_OK=BIT(15); U3P3_CHECK_EN=BIT(7); LINK_CHANGE_FLAG=BIT(8); POLL_LINK_CHG=BIT(0) |
| 0xD3AE | PLA(乙太網路路) | PLA_GPHY_CTRL | word | G4 | 私有 | GPHY 控制。GPHY_FLASH 指示外部 SPI Flash 存在。 | GPHY_FLASH=BIT(1) |
| 0xD3CC | USB | USB_OUTSIDE_FW_VER |  | G11 | 私有 | 外部/外部載入韌體版本。 |  |
| 0xD406 | USB | USB_USB_CTRL |  | G9 | 私有 | USB 控制。CDC_ECM_EN 使能 ECM；RX_AGG_DISABLE 禁聚合；RX_ZERO_EN；RX_HDR32_EN 32 位頭；RX_END_TRANSFER_EN 結束傳輸。 | CDC_ECM_EN=BIT(3); RX_AGG_DISABLE=0x0010; RX_ZERO_EN=0x0080; RX_HDR32_EN=BIT(10); RX_END_TRANSFER_EN=BIT(11) |
| 0xD408 | USB | USB_PHY_CTRL |  | G9 | 私有 | USB PHY 控制暫存器。 |  |
| 0xD40A | USB | USB_TX_AGG | byte | G10 | 私有 | 傳送聚合控制。TX_AGG_MAX_THRESHOLD 聚合最大閾值。 | TX_AGG_MAX_THRESHOLD=0x03 |
| 0xD40C | USB | USB_RX_BUF_TH | dword | G10 | 私有 | 接收緩衝閾值，按 USB 速率(SS/HS/慢)設定閾值與 B 引數。 | RX_THR_SUPPER=0x0c350180; RX_THR_HIGH=0x7a120180; RX_THR_SLOW=0xffff0180; RX_THR_B=0x00010001 |
| 0xD41A | USB | USB_LPM_CTRL | byte | G6 | 私有 | USB LPM 控制。LPM_TIMER 選擇 500us/1ms/500ms 定時；FIFO_EMPTY_1FB；ROK_EXIT_LPM 接收就緒即退出。 | FIFO_EMPTY_1FB=0x30; LPM_TIMER_MASK=0x0c; LPM_TIMER_500MS=0x04; LPM_TIMER_1MS=0x08; LPM_TIMER_500US=0x0c; ROK_EXIT_LPM=0x02 |
| 0xD428 | USB | USB_USB_TIMER |  | G10 | 私有 | USB 定時器。 |  |
| 0xD42C | USB | USB_RX_EARLY_TIMEOUT | word | G10 | 私有 | 接收提前超時/合併(coalesce)定時，按速率設定等待時間。 | COALESCE_SUPER=85000U; COALESCE_HIGH=250000U; COALESCE_SLOW=524280U |
| 0xD42E | USB | USB_RX_EARLY_SIZE | word | G10 | 私有 | 接收提前尺寸閾值。 |  |
| 0xD432 | USB | USB_PM_CTRL_STATUS |  | G6 | 私有 | 電源管理控制/狀態。RESUME_INDICATE 恢復指示。 | RESUME_INDICATE=0x0001 |
| 0xD432 | USB | USB_RX_EXTRA_AGGR_TMR | word | G10 | 私有 | 額外接收聚合定時器。 |  |
| 0xD434 | USB | USB_TX_DMA | dword | G10 | 私有 | 傳送 DMA 控制。TEST_MODE_DISABLE 退出測試模式；TX_SIZE_ADJUST1 傳送尺寸調整。 | TEST_MODE_DISABLE=0x00000001; TX_SIZE_ADJUST1=0x00000100 |
| 0xD437 | USB | USB_UPT_RXDMA_OWN | byte | G10 | 私有 | USB 接收 DMA 歸屬。OWN_UPDATE/OWN_CLEAR 更新/清除歸屬位。 | OWN_UPDATE=BIT(0); OWN_CLEAR=BIT(1) |
| 0xD480 | USB | USB_UPHY3_MDCMDIO | dword | G9 | 私有 | USB PHY3 MDCMDIO 介面控制。 |  |
| 0xD490 | USB | USB_TOLERANCE |  | G9 | 私有 | 電氣容差/訊號補償設定。 |  |
| 0xD4B0 | USB | USB_BMU_RESET |  | G10 | 私有 | 緩衝管理單元復位。BMU_RESET_EP_IN/OUT 復位輸入/輸出端點。 | BMU_RESET_EP_IN=0x01; BMU_RESET_EP_OUT=0x02 |
| 0xD4B4 | USB | USB_BMU_CONFIG |  | G10 | 私有 | BMU 設定。ACT_ODMA 啟用輸出 DMA。 | ACT_ODMA=BIT(1) |
| 0xD4DA | USB | USB_U1U2_TIMER | word | G6 | 私有 | U1/U2 低功耗定時器。 |  |
| 0xD4E8 | USB | USB_FW_TASK |  | G11 | 私有 | 韌體任務控制。FC_PATCH_TASK 流控補丁任務。 | FC_PATCH_TASK=BIT(1) |
| 0xD4EE | USB | USB_RX_AGGR_NUM |  | G10 | 私有 | 接收聚合數量。RX_AGGR_NUM_MASK 最大聚合幀數。 | RX_AGGR_NUM_MASK=0x1ff |
| 0xD5D6 | USB | USB_ADV_ADDR | word | G10 | 私有 | 高階命令位址暫存器。 |  |
| 0xD5D8 | USB | USB_ADV_DATA | dword | G10 | 私有 | 高階命令資料暫存器。 |  |
| 0xD5DC | USB | USB_ADV_CMD | word | G10 | 私有 | 高階命令。ADV_CMD_BUSY/WR 忙與寫；ADV_CMD_BMU/IP 選擇 BMU/IP 目標。 | ADV_CMD_BUSY=BIT(0); ADV_CMD_WR=BIT(1); ADV_CMD_BMU=0; ADV_CMD_IP=BIT(2) |
| 0xD630 | USB | USB_TGPHY_ADDR | word | G4 | 私有 | 2.5G/高速 PHY(tgphy)間接訪問位址。 |  |
| 0xD632 | USB | USB_TGPHY_DATA | word | G4 | 私有 | tgphy 間接訪問資料。 |  |
| 0xD634 | USB | USB_TGPHY_CMD | word | G4 | 私有 | tgphy 訪問命令。TGPHY_CMD_BUSY/WR 忙與寫控制。 | TGPHY_CMD_BUSY=BIT(0); TGPHY_CMD_WR=BIT(1) |
| 0xD800 | USB | USB_UPS_CTRL |  | G5 | 私有 | USB 節能(UPS)控制。POWER_CUT 使能電源切斷。 | POWER_CUT=0x0100 |
| 0xD80A | USB | USB_POWER_CUT |  | G5 | 私有 | 電源切斷控制。PWR_EN 電源使能；PHASE2_EN 第二階段；UPS_EN/USP_PREWAKE 節能與預喚醒。 | PWR_EN=0x0001; PHASE2_EN=0x0008; UPS_EN=BIT(4); USP_PREWAKE=BIT(5) |
| 0xD81A | USB | USB_MISC_0 | word | G5 | 私有 | 雜項0。PCUT_STATUS 電源切斷狀態；AD_MASK 模擬/斷電掩碼。 | PCUT_STATUS=0x0001; AD_MASK=0xfee0 |
| 0xD81F | USB | USB_MISC_1 | byte | G5 | 私有 | 雜項1。BD_MASK/BND_MASK/BL_MASK 各類斷電/繫結/空白掩碼。 | BD_MASK=BIT(0); BND_MASK=BIT(2); BL_MASK=BIT(3) |
| 0xD824 | USB | USB_AFE_CTRL2 |  | G9 | 私有 | 模擬前端控制2。SEN_VAL_MASK 檢測值；SEN_VAL_NORMAL 正常檢測；SEL_RXIDLE 選擇接收空閒。 | SEN_VAL_MASK=0xf800; SEN_VAL_NORMAL=0xa000; SEL_RXIDLE=0x0100 |
| 0xD826 | USB | USB_UPHY_XTAL |  | G9 | 私有 | USB PHY/晶振控制。OOBS_POLLING 帶外輪詢。 | OOBS_POLLING=BIT(8) |
| 0xD842 | USB | USB_UPS_CFG | word | G5 | 私有 | UPS 設定。SAW_CNT_1MS_MASK 1ms 計數；MID_REVERSE MDI 反轉控制。 | SAW_CNT_1MS_MASK=0x0fff; MID_REVERSE=BIT(5) |
| 0xD848 | USB | USB_UPS_FLAGS | dword | G5 | 私有 | UPS 標誌集，集中使能：調諧、時脈分頻、ALDPS、各速率 EEE、Green、流控等（19 個標誌位）。 | UPS_FLAGS_R_TUNE=BIT(0); UPS_FLAGS_EN_10M_CKDIV=BIT(1); UPS_FLAGS_250M_CKDIV=BIT(2); UPS_FLAGS_EN_ALDPS=BIT(3); UPS_FLAGS_CTAP_SHORT_DIS=BIT(4); UPS_FLAGS_EN_100M_EEE=BIT(9); UPS_FLAGS_EN_1000M_EEE=BIT(10); UPS_FLAGS_EN_2500M_EEE=BIT(11); UPS_FLAGS_EN_5000M_EEE=BIT(12); UPS_FLAGS_EN_10G_EEE=BIT(13); UPS_FLAGS_SPEED_MASK=(0xf << 16); UPS_FLAGS_EN_EEE=BIT(20); UPS_FLAGS_EN_500M_EEE=BIT(21); UPS_FLAGS_EN_EEE_CKDIV=BIT(22); UPS_FLAGS_EEE_PLLOFF_100=BIT(23); UPS_FLAGS_EEE_PLLOFF_GIGA=BIT(24); UPS_FLAGS_EEE_CMOD_LV_EN=BIT(25); UPS_FLAGS_EN_GREEN=BIT(26); UPS_FLAGS_EN_FLOW_CTR=BIT(27) |
| 0xDC48 | PLA(乙太網路路) | PLA_PKG_DET |  | G4 | 私有 | 封裝檢測。PKG_MASK 取封裝標識（如區分 QFN68/QFN100）。 | PKG_MASK=0x1e |
| 0xDC6A | PLA(乙太網路路) | PLA_POL_GPIO_CTRL | word | G4 | 私有 | GPIO/PHY 補丁控制。POL_GPHY_PATCH 觸發 PHY 補丁；DACK_DET_EN 應答檢測。 | DACK_DET_EN=BIT(15); POL_GPHY_PATCH=BIT(4) |
| 0xDD00 | PLA(乙太網路路) | PLA_EFUSE_DATA | word | G12 | 私有 | eFuse 資料暫存器。 |  |
| 0xDD02 | PLA(乙太網路路) | PLA_EFUSE_CMD | word | G12 | 私有 | eFuse 命令。EFUSE_READ_CMD 讀命令；EFUSE_DATA_BIT16 第16位。 | EFUSE_READ_CMD=BIT(15); EFUSE_DATA_BIT16=BIT(7) |
| 0xDD90 | PLA(乙太網路路) | PLA_LEDSEL |  | G13 | 公開 | LED 選擇暫存器(0xDD90)，設定各 LED 腳位的鏈路/活動/速率動作。 |  |
| 0xDD92 | PLA(乙太網路路) | PLA_LED_FEATURE |  | G13 | 私有 | LED 功能/模式控制，LED_MODE_MASK 選擇 LED 模式。 | LED_MODE_MASK=0x0700 |
| 0xDE00 | PLA(乙太網路路) | PLA_PHYAR |  | G4 | 公開 | PHY 訪問暫存器(MDIO)，寫 PHYAR_FLAG 觸發，對內部 PHY 執行 Clause22 暫存器讀寫。 | PHYAR_FLAG=0x80000000 |
| 0xE004 | PLA(乙太網路路) | PLA_BOOT_CTRL | word | G1 | 公開 | 啟動控制。AUTOLOAD_DONE 指示晶片內韌體/設定自動載入完成。 | AUTOLOAD_DONE=0x0002 |
| 0xE007 | PLA(乙太網路路) | PLA_LWAKE_CTRL_REG |  | G7 | 私有 | LAN 喚醒腳位控制。LANWAKE_PIN 設定 LANWAKEB 輸出。 | LANWAKE_PIN=BIT(7) |
| 0xE022 | PLA(乙太網路路) | PLA_GPHY_INTR_IMR | word | G4 | 私有 | GPHY 中斷遮蔽。GPHY_STS_MSK 狀態遮蔽；SPEED_DOWN_MSK 降速；SPDWN_RXDV_MSK/SPDWN_LINKCHG_MSK 接收就緒與鏈路變化遮蔽。 | GPHY_STS_MSK=0x0001; SPEED_DOWN_MSK=0x0002; SPDWN_RXDV_MSK=0x0004; SPDWN_LINKCHG_MSK=0x0008 |
| 0xE040 | PLA(乙太網路路) | PLA_EEE_CR |  | G8 | 公開 | EEE 控制。EEE_RX_EN/EEE_TX_EN 使能接收/傳送節能。 | EEE_RX_EN=0x0001; EEE_TX_EN=0x0002 |
| 0xE04C | PLA(乙太網路路) | PLA_EEE_TXTWSYS | word | G8 | 私有 | EEE TWSI/系統傳送定時器。 |  |
| 0xE058 | PLA(乙太網路路) | PLA_EEE_TXTWSYS_2P5G | word | G8 | 私有 | 2.5G 速率 EEE 傳送定時器。 |  |
| 0xE080 | PLA(乙太網路路) | PLA_EEEP_CR |  | G7 | 私有 | EEPROM/喚醒控制。EEEP_CR_EEEP_TX 傳送相關 EEPROM 控制。 | EEEP_CR_EEEP_TX=0x0002 |
| 0xE0C0 | PLA(乙太網路路) | PLA_MAC_PWR_CTRL | word | G5 | 私有 | MAC 電源控制1。D3_CLK_GATED_EN D3 時脈門控；MCU_CLK_RATIO 設定 MCU 時脈比例；ALDPS_SPDWN_RATIO 節能降速比例。 | D3_CLK_GATED_EN=0x00004000; MCU_CLK_RATIO=0x07010f07; MCU_CLK_RATIO_MASK=0x0f0f0f0f; ALDPS_SPDWN_RATIO=0x0f87 |
| 0xE0CA | PLA(乙太網路路) | PLA_MAC_PWR_CTRL2 |  | G5 | 私有 | MAC 電源控制2。MAC_CLK_SPDWN_EN MAC 時脈降速；EEE_SPDWN_RATIO EEE 降速比例。 | EEE_SPDWN_RATIO=0x8007; MAC_CLK_SPDWN_EN=BIT(15); EEE_SPDWN_RATIO_MASK=0xff |
| 0xE0CC | PLA(乙太網路路) | PLA_MAC_PWR_CTRL3 |  | G5 | 私有 | MAC 電源控制3。各事件時脈降速使能：L1/U1U2/SUSPEND/PKT_AVAIL/MCU。 | PLA_MCU_SPDWN_EN=BIT(14); PKT_AVAIL_SPDWN_EN=0x0100; SUSPEND_SPDWN_EN=0x0004; U1U2_SPDWN_EN=0x0002; L1_SPDWN_EN=0x0001 |
| 0xE0CE | PLA(乙太網路路) | PLA_MAC_PWR_CTRL4 |  | G5 | 私有 | MAC 電源控制4。多檔時脈/電源降速：EEE、TP1000/500/100、IDLE、RXDV、PWRSAVE、TX10M 空閒。 | PWRSAVE_SPDWN_EN=0x1000; RXDV_SPDWN_EN=0x0800; TX10MIDLE_EN=0x0100; IDLE_SPDWN_EN=BIT(6); TP100_SPDWN_EN=0x0020; TP500_SPDWN_EN=0x0010; TP1000_SPDWN_EN=0x0008; EEE_SPDWN_EN=0x0001 |
| 0xE404 | USB | USB_WDT1_CTRL | byte | G6 | 私有 | 看門狗定時器1 控制。WTD1_EN 使能，用於鏈路/掛起超時監控。 | WTD1_EN=BIT(0) |
| 0xE428 | PLA(乙太網路路) | PLA_WDT6_CTRL | word | G6 | 私有 | 看門狗定時器6 控制。WDT6_SET_MODE 設定工作模式。 | WDT6_SET_MODE=0x0010 |
| 0xE43C | USB | USB_WDT11_CTRL |  | G6 | 私有 | 看門狗定時器11 控制。TIMER11_EN 使能。 | TIMER11_EN=0x0001 |
| 0xE610 | PLA(乙太網路路) | PLA_TCR0 | word | G3 | 公開 | 傳送設定暫存器0。TCR0_TX_EMPTY 傳送空；TCR0_AUTO_FIFO 自動 FIFO 管理。 | TCR0_TX_EMPTY=0x0800; TCR0_AUTO_FIFO=0x0080 |
| 0xE612 | PLA(乙太網路路) | PLA_TCR1 |  | G3 | 私有 | 傳送設定暫存器1。VERSION_MASK 取版本；IFG_MASK 設定幀間間隔(96/144ns)。 | VERSION_MASK=0x7cf0; IFG_MASK=(BIT(3) \| BIT(9) \| BIT(8)); IFG_144NS=BIT(9); IFG_96NS=(BIT(9) \| BIT(8)) |
| 0xE615 | PLA(乙太網路路) | PLA_MTPS | byte | G3 | 私有 | 傳送多包/介質選擇。MTPS_JUMBO/DEFAULT 設定 jumbo 與預設的 FIFO 包閾值。 | MTPS_JUMBO=(12 * 1024 / 64); MTPS_DEFAULT=(6 * 1024 / 64) |
| 0xE618 | PLA(乙太網路路) | PLA_TXFIFO_CTRL | dword/word | G3 | 私有 | 傳送 FIFO 控制，設定傳送閾值（NORMAL/NORMAL2）。 | TXFIFO_THR_NORMAL=0x00400008; TXFIFO_THR_NORMAL2=0x01000008 |
| 0xE61A | PLA(乙太網路路) | PLA_TXFIFO_FULL | word | G3 | 私有 | 傳送 FIFO 滿閾值/狀態暫存器。 |  |
| 0xE800 | PLA(乙太網路路) | PLA_RSTTALLY |  | G2 | 私有 | 統計計數器復位。TALLY_RESET 清零 tally。 | TALLY_RESET=0x0001 |
| 0xE813 | PLA(乙太網路路) | PLA_CR | byte | G2 | 公開 | 命令暫存器。CR_RST 復位；CR_RE 接收使能；CR_TE 傳送使能。 | CR_RST=0x10; CR_RE=0x08; CR_TE=0x04 |
| 0xE81C | PLA(乙太網路路) | PLA_CRWECR | byte | G2 | 私有 | 設定寫使能/CR 寫控制。CRWECR_CONFIG 允許設定；CRWECR_NORAML 普通模式。 | CRWECR_NORAML=0x00; CRWECR_CONFIG=0xc0 |
| 0xE81E | PLA(乙太網路路) | PLA_CONFIG12 |  | G2 | 私有 | MAC 設定暫存器1/2（速度、雙工、鏈路等基礎設定）。 |  |
| 0xE820 | PLA(乙太網路路) | PLA_CONFIG34 | word | G2 | 私有 | MAC 設定暫存器3/4。LINK_ON_WAKE_EN/LINK_OFF_WAKE_EN 鏈路上下喚醒使能。 | LINK_ON_WAKE_EN=0x0010; LINK_OFF_WAKE_EN=0x0008 |
| 0xE822 | PLA(乙太網路路) | PLA_CONFIG5 | word | G2 | 私有 | MAC 設定暫存器5。BWF/MWF/UWF_EN 廣播/多播/單播喚醒幀；SPI_EN 使能 SPI；LAN_WAKE_EN 區域網喚醒。 | BWF_EN=0x0040; MWF_EN=0x0020; UWF_EN=0x0010; SPI_EN=BIT(3); LAN_WAKE_EN=0x0002 |
| 0xE84C | PLA(乙太網路路) | PLA_PHY_PWR |  | G5 | 私有 | PHY 電源控制。TX_10M_IDLE_EN 10M 空閒節能；PFM_PWM_SWITCH 電源模式切換；TEST_IO_OFF 測試關斷。 | TX_10M_IDLE_EN=0x0080; PFM_PWM_SWITCH=0x0040; TEST_IO_OFF=BIT(4) |
| 0xE84F | PLA(乙太網路路) | PLA_OOB_CTRL | byte | G1 | 私有 | 帶外(Out-Of-Band)控制。NOW_IS_OOB 當前帶外；LINK_LIST_READY 連結串列就緒；DIS_MCU_CLROOB；TX/RXFIFO_EMPTY 空標誌。 | NOW_IS_OOB=0x80; TXFIFO_EMPTY=0x20; RXFIFO_EMPTY=0x10; LINK_LIST_READY=0x02; DIS_MCU_CLROOB=0x01; FIFO_EMPTY=(TXFIFO_EMPTY \| RXFIFO_EMPTY) |
| 0xE854 | PLA(乙太網路路) | PLA_CPCR |  | G2 | 私有 | C+ 命令暫存器。FLOW_CTRL_EN 使能流控；CPCR_RX_VLAN 接收 VLAN 處理。 | FLOW_CTRL_EN=BIT(0); CPCR_RX_VLAN=0x0040 |
| 0xE858 | PLA(乙太網路路) | PLA_MISC_0 |  | G2 | 私有 | MAC 雜項控制0。 |  |
| 0xE85A | PLA(乙太網路路) | PLA_MISC_1 |  | G2 | 私有 | MAC 雜項控制1。RXDY_GATED_EN 使能接收就緒時脈門控。 | RXDY_GATED_EN=0x0008 |
| 0xE86C | PLA(乙太網路路) | PLA_OCP_GPHY_BASE | word | G4 | 私有 | GPHY 私有暫存器間接訪問的頁基址選擇，配合 0xB000 視窗訪問廠商 PHY 擴充暫存器。 |  |
| 0xE890 | PLA(乙太網路路) | PLA_TALLYCNT |  | G2 | 私有 | 網路統計計數器組（收發 OK/錯誤/廣播/多播等）。 |  |
| 0xE8DE | PLA(乙太網路路) | PLA_SFF_STS_7 |  | G4 | 私有 | 特殊功能狀態。RE_INIT_LL 重新初始化鏈路；MCU_BORW_EN MCU 緩衝/讀寫使能。 | RE_INIT_LL=0x8000; MCU_BORW_EN=0x4000 |
| 0xE908 | PLA(乙太網路路) | PLA_PHYSTATUS | word | G4 | 公開 | PHY 狀態暫存器，反映鏈路、速度、雙工、收發狀態等。 |  |
| 0xE90A | PLA(乙太網路路) | PLA_CONFIG6 |  | G2 | 私有 | MAC 設定暫存器6。LANWAKE_CLR_EN 控制喚醒清除。 | LANWAKE_CLR_EN=BIT(0) |
| 0xE952 | PLA(乙太網路路) | PLA_USB_CFG |  | G2 | 私有 | MAC/USB 設定。EN_G_LIP/EN_XG_LIP 使能 5G/10G 低功耗空閒(LIP)。 | EN_XG_LIP=BIT(1); EN_G_LIP=BIT(2) |
| 0xFC26 | PLA(乙太網路路) | PLA_BP_BA | word | G14 | 隱藏 | 8051 斷點基址(Break Point Base)，配合 BP0~15 設定斷點位址。 |  |
| 0xFC28 | PLA(乙太網路路) | PLA_BP_0 | word | G14 | 隱藏 | 斷點0 位址暫存器。 |  |
| 0xFC2A | PLA(乙太網路路) | PLA_BP_1 | word | G14 | 隱藏 | 斷點1 位址暫存器。 |  |
| 0xFC2C | PLA(乙太網路路) | PLA_BP_2 | word | G14 | 隱藏 | 斷點2 位址暫存器。 |  |
| 0xFC2E | PLA(乙太網路路) | PLA_BP_3 | word | G14 | 隱藏 | 斷點3 位址暫存器。 |  |
| 0xFC30 | PLA(乙太網路路) | PLA_BP_4 | word | G14 | 隱藏 | 斷點4 位址暫存器。 |  |
| 0xFC32 | PLA(乙太網路路) | PLA_BP_5 | word | G14 | 隱藏 | 斷點5 位址暫存器。 |  |
| 0xFC34 | PLA(乙太網路路) | PLA_BP_6 | word | G14 | 隱藏 | 斷點6 位址暫存器。 |  |
| 0xFC36 | PLA(乙太網路路) | PLA_BP_7 | word | G14 | 隱藏 | 斷點7 位址暫存器。 |  |
| 0xFC38 | PLA(乙太網路路) | PLA_BP_EN | byte/word | G14 | 隱藏 | 斷點使能暫存器，開啟斷點匹配。 |  |
| 0xFC38 | PLA(乙太網路路) | PLA_BP_8 | word | G14 | 隱藏 | 斷點8 位址暫存器。 |  |
| 0xFC38 | USB | USB_BP_8 | word | G14 | 隱藏 | USB 域斷點8。 |  |
| 0xFC3A | PLA(乙太網路路) | PLA_BP_9 | word | G14 | 隱藏 | 斷點9 位址暫存器。 |  |
| 0xFC3A | USB | USB_BP_9 | word | G14 | 隱藏 | USB 域斷點9。 |  |
| 0xFC3C | PLA(乙太網路路) | PLA_BP_10 | word | G14 | 隱藏 | 斷點10 位址暫存器。 |  |
| 0xFC3C | USB | USB_BP_10 | word | G14 | 隱藏 | USB 域斷點10。 |  |
| 0xFC3E | PLA(乙太網路路) | PLA_BP_11 | word | G14 | 隱藏 | 斷點11 位址暫存器。 |  |
| 0xFC3E | USB | USB_BP_11 | word | G14 | 隱藏 | USB 域斷點11。 |  |
| 0xFC40 | PLA(乙太網路路) | PLA_BP_12 | word | G14 | 隱藏 | 斷點12 位址暫存器。 |  |
| 0xFC40 | USB | USB_BP_12 | word | G14 | 隱藏 | USB 域斷點12。 |  |
| 0xFC42 | PLA(乙太網路路) | PLA_BP_13 | word | G14 | 隱藏 | 斷點13 位址暫存器。 |  |
| 0xFC42 | USB | USB_BP_13 | word | G14 | 隱藏 | USB 域斷點13。 |  |
| 0xFC44 | PLA(乙太網路路) | PLA_BP_14 | word | G14 | 隱藏 | 斷點14 位址暫存器。 |  |
| 0xFC44 | USB | USB_BP_14 | word | G14 | 隱藏 | USB 域斷點14。 |  |
| 0xFC46 | PLA(乙太網路路) | PLA_BP_15 | word | G14 | 隱藏 | 斷點15 位址暫存器。 |  |
| 0xFC46 | USB | USB_BP_15 | word | G14 | 隱藏 | USB 域斷點15。 |  |
| 0xFC48 | PLA(乙太網路路) | PLA_BP2_EN | word | G14 | 隱藏 | 第二組斷點使能。 |  |
| 0xFC48 | USB | USB_BP2_EN | word | G14 | 隱藏 | USB 域第二組斷點使能。 |  |
| 0xFFFE0000 | 其他 | RX_LEN_MASK_2 |  | G16 | 常量 | 接收長度掩碼常量(32 位)，用於解析接收描述符中的幀長度欄位，非 OCP 暫存器。 |  |
