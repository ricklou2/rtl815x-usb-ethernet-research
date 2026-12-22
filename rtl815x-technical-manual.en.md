> [**English**](rtl815x-technical-manual.en.md) · [简体中文](rtl815x-technical-manual.md) · [繁體中文](rtl815x-technical-manual.zh-Hant.md)

# RTL815x Full-Series Technical Research Manual

> This manual is a **verbatim merge** of five independent research documents with no content removed; to keep navigation uniform, heading levels inside each part are shifted down by one level.

> **Sources**: Realtek official datasheets (RTL8152B/8152BN/8153/8153B/8153C/8156B), official schematics, the official Linux driver r8152 v2.22.1 (195 OCP registers, 338 indirect access points), RTL8201/8211/8125/8221 related materials, vendor DAL source code and community resources.

> **Attribute convention**: Public = visible in the datasheet; Private = Realtek proprietary register; Hidden = debug/breakpoint type; Constant = non-addressable.

> Companion structured data: full CSV register table reproduced in the Appendix (list of 195 registers).

## Table of contents

- **[Part 1: Series comparison and internal architecture analysis](#part-1-series-comparison-and-internal-principles-analysis)**
    - [RTL815x series USB Ethernet chip comparison and internal principles](#rtl815x-series-usb-ethernet-chip-comparison-and-internal-principles-analysis)
        - [1. Series overview: one "USB ↔ Ethernet" conversion route, generation by speed](#1-series-overview-the-same-usb--ethernet-conversion-route-divided-into-generations-by-speed)
        - [2. Side-by-side key specifications](#2-side-by-side-comparison-of-key-specifications)
        - [3. Internal chip architecture (layer-by-layer breakdown with the driver)](#3-internal-chip-architecture-layer-by-layer-breakdown-with-the-driver)
        - [4. Initialisation flow (taking r8153 as an example, r8153_init)](#4-initialisation-flow-taking-r8153-as-an-example-r8153_init)
        - [5. Conclusions](#5-conclusions)
- **[Part 2: In-depth analysis of operating principles and transport protocols](#part-2-in-depth-analysis-of-operating-principles-and-transport-protocols)**
    - [RTL815x operating principles and transport protocols in depth](#rtl815x-operating-principles-and-transport-protocols-in-depth)
        - [1. Chip positioning and overall architecture](#i-chip-positioning-and-overall-architecture)
        - [2. How the USB device side works](#ii-how-the-usb-device-side-works)
        - [3. How the Ethernet side works](#iii-how-the-ethernet-side-works)
        - [4. Data path and transport protocols (the core)](#iv-data-path-and-transport-protocols-the-core)
        - [5. Hardware offloads](#v-hardware-offloads)
        - [6. BMU, FIFOs and internal DMA](#vi-bmu-fifos-and-internal-dma)
        - [7. Firmware loading (key topic)](#vii-firmware-loading-key-topic)
        - [8. Power management](#viii-power-management)
        - [9. Control protocols and observability (summary)](#ix-control-protocols-and-observability-summary)
        - [10. End-to-end flow summary](#x-end-to-end-flow-summary)
- **[Part 3: Driverless models vs vendor drivers — principles and initialisation](#part-3-driverless-models-vs-vendor-drivers--principles-and-initialisation)**
    - [RTL815x driverless models vs vendor drivers: principles and initialisation](#rtl815x-driverless-models-vs-vendor-drivers-principles-and-initialisation-process)
        - [1. Clarifying the two meanings of "driverless"](#i-clarifying-the-two-meanings-of-driverless)
        - [2. Overview of USB Ethernet host driver models](#ii-overview-of-usb-ethernet-host-driver-models)
        - [3. RTL815x dual-personality design: one chip, multiple USB configurations](#iii-rtl815xs-dual-personality-design-one-chip-multiple-usb-configurations)
        - [4. The essential difference in how they work](#iv-fundamental-difference-in-operating-principles)
        - [5. Initialisation flow (power-on to packet I/O) compared — the core difference](#v-initialisation-flow-power-on-to-packet-io-compared--the-core-difference)
        - [6. How the mode is selected and switched](#vi-how-the-mode-is-selected-and-switched)
        - [7. Driverless support across operating systems](#vii-driverless-behaviour-across-operating-systems)
        - [8. Embedded selection recommendations](#viii-embedded-selection-recommendations)
        - [9. One-sentence summary](#ix-one-sentence-summary)
- **[Part 4: Register / control interface detailed reference (quick reference)](#part-4-register--control-interface-detailed-reference-quick-reference)**
    - [RTL815x register / control interface detailed reference](#rtl815x-register--control-interface-detailed-reference)
        - [1. Host control interface (USB vendor control transfers)](#i-host-control-interface-usb-vendor-control-transfers)
        - [2. Detailed OCP register tables (grouped by function)](#ii-detailed-ocp-register-tables-grouped-by-function)
        - [3. Internal PHY registers (cross-referenced with RTL8201/8211/8125B)](#iii-internal-phy-registers-cross-referenced-with-rtl820182118125b)
        - [4. Linux operation examples](#iv-linux-operation-examples)
- **[Part 5: In-depth technical manual — registers / control interface / RTCT / microcode](#part-5-in-depth-technical-manual--registers--control-interface--rtct--microcode)**
    - [RTL815x in-depth technical manual: registers / control interface / RTCT / microcode](#rtl815x-in-depth-technical-manual-registers--control-interface--rtct--microcode)
        - [1. Host control interface (USB vendor control transfers)](#i-host-control-interface-usb-vendor-control-transfers)
        - [2. Register access mechanisms (direct OCP plus two indirect windows)](#ii-register-access-mechanisms-direct-ocp-plus-two-indirect-windows)
        - [3. OCP registers explained item by item (195 items, with bit fields and examples)](#iii-ocp-registers-explained-item-by-item-195-items-with-bit-fields-and-examples)
        - [4. Complete indirect-window address table (338 access points)](#iv-complete-indirect-window-address-table-338-access-points)
        - [5. RTCT cable diagnostics (Realtek Cable Test) — full conversion formulas](#v-rtct-cable-diagnostics-realtek-cable-test--complete-conversion-formulas)
        - [6. Complete PHY microcode / ramcode data](#vi-complete-phy-microcode--ramcode-data)
        - [7. Linux operation examples](#vii-linux-operation-examples)
- **[Appendix: Complete RTL815x register data table (verbatim CSV, 195 entries)](#appendix-complete-rtl815x-register-data-table-verbatim-csv-195-entries)**

---

# Part 1: Series comparison and internal principles analysis

## RTL815x series USB Ethernet chip comparison and internal principles analysis

> Sources: Realtek official datasheets (RTL8152B / 8152BN / 8153 / 8153B / 8156B), official schematics (RTL8152_53_SCH), and Realtek official Linux driver r8152 v2.22.1 source code.
> In this text "driver version" means the driver's internal `enum rtl_version`, and "hardware version code" means the value reported by the chip's PLA_TCR0 register.

---

### 1. Series overview: the same "USB ↔ Ethernet" conversion route, divided into generations by speed

RTL815x is Realtek's family of **USB-to-Ethernet single-chip** adapters; all of them follow the same design paradigm:

- One end is a **USB device controller** (SIE + USB PHY) facing the host;
- The other end is an **integrated Ethernet MAC + Ethernet PHY** (DSP + mixed-signal) facing the cable;
- Between them sits an **on-chip FIFO / BMU (Buffer Management Unit)** decoupling two buses of different speeds;
- A built-in **8051-compatible MCU** runs firmware and autonomously handles link, power, wake-up and protocol proxy tasks;
- Built-in **LDO / switching regulator (SWR)** and **OTP** memory minimise the BOM.

Each generation differs essentially in three things: **USB interface generation, line speed, and package/integration level**.

#### 1.1 Driver version vs marketing model mapping (confirmed from `rtl_ops_init` and the version-code switch in r8152.c)

| Driver version | Hardware version code | Chip model | Driver family (ops) | Speed tier | RX buffer |
| --- | --- | --- | --- | --- | --- |
| RTL_VER_01 | 0x4C00 | RTL8152 (1st gen) | r8152b | 10/100 | 16 KB |
| RTL_VER_02 | 0x4C10 | RTL8152 stepping | r8152b | 10/100 | 16 KB |
| RTL_VER_03 | 0x5C00 | RTL8153A (1st gen) | r8153 | 10/100/1000 | 16/32 KB |
| RTL_VER_04 | 0x5C10 | RTL8153A stepping | r8153 | Gigabit | 16/32 KB |
| RTL_VER_05 | 0x5C20 | RTL8153A stepping | r8153 | Gigabit | 16/32 KB |
| RTL_VER_06 | 0x5C30 | RTL8153A stepping | r8153 | Gigabit | 16/32 KB |
| RTL_VER_07 | 0x4800 | RTL8152B | r8152b | 10/100 | 16 KB |
| RTL_VER_08 | 0x6000 | RTL8153B | r8153b | Gigabit | 32 KB |
| RTL_VER_09 | 0x6010 | RTL8153B stepping | r8153b | Gigabit | 32 KB |
| RTL_TEST_01 | 0x7010 | RTL8156 test silicon | r8156 | 2.5G | 48 KB |
| RTL_VER_10 | 0x7020 | RTL8156A | r8156 | 2.5G | 48 KB |
| RTL_VER_11 | 0x7030 | RTL8156A stepping | r8156 | 2.5G | 48 KB |
| RTL_VER_12 | 0x7400 | RTL8156B | r8156b | 2.5G | 48 KB |
| RTL_VER_13 | 0x7410 | RTL8156B stepping | r8156b | 2.5G | 48 KB |
| RTL_VER_14 | 0x6400 | RTL8153C | r8153c | Gigabit | 32 KB |
| RTL_VER_15 | 0x7420 | RTL8156B stepping | r8156b | 2.5G | 48 KB |
| RTL_VER_16 | 0x1030 | RTL8157 | r8157 | 5G | 32 KB |
| RTL_VER_17 | 0x2020 | RTL8159 | r8159 | 10G | 48 KB |

> Version identification mechanism: the driver issues vendor control requests over EP0 to read **PLA_TCR0** and takes `(data >> 16) & VERSION_MASK`; VER_17 additionally reads **PLA_PKG_DET** to distinguish QFN68 (0x1e/0x1c) from QFN100 (0x18/0x1a). In other words, it **identifies the chip by its self-reported hardware version rather than relying solely on USB PID**, so one PID can map to multiple chips and vice versa.

---

### 2. Side-by-side comparison of key specifications

| Item | RTL8152B | RTL8152BN | RTL8153(A) | RTL8153B | RTL8156B(S) | RTL8157 | RTL8159 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Host interface | USB 2.0 | USB 2.0 | USB 3.0 | USB 3.0 | USB 3.0 | USB 3.x | USB 3.x |
| Line speed | 10/100 | 10/100 | 10/100/1000 | Same as left | +2.5G (802.3bz) | +5G | +10G |
| package | QFN 24 | QFN 48 | QFN 48 | QFN 40 | QFN 56 | QFN(driver) | QFN 68/100 |
| Built-in regulator | LDO | LDO | SWR + LDO | SWR + LDO | SWR only on 8156BS | — | — |
| Non-volatile storage | OTP | OTP | OTP (can replace EEPROM) | OTP | OTP | OTP | OTP |
| Jumbo frames | — | — | 9 KB | 9 KB | 16 KB | Supported | Supported |
| USB driverless model | CDC-ECM | CDC-ECM | CDC-ECM | CDC-ECM | CDC-ECM + **CDC-NCM** | NCM | NCM |
| Wake pattern sets | — | — | 16 sets | **32 sets** | Supported | Supported | Supported |
| SuperSpeed LPM | — | — | U1/U2 | U1/U2/U3 | U1/U2/U3 | U1/U2/U3 | U1/U2/U3 |
| Crystal/clock | 25/48 MHz | 25/48 MHz | 25/48 MHz | 25 MHz | 25 MHz | 25 MHz | 25 MHz |
| PXE boot | — | — | — | Legacy + UEFI | Supported | Supported | Supported |
| Distinctive features | Low-cost 100M | Multi-pin 100M | Mainstream Gigabit | Compact low-power Gigabit | 2.5G Lite, thermal management | 5G | 10G |

#### Selection key points
- **Only 100M needed, minimal size/cost**: RTL8152B (QFN24); choose 8152BN (QFN48) if more GPIOs or compatibility with older designs are required.
- **Mainstream Gigabit**: use **RTL8153B (QFN40, 8 fewer pins than 8153, doubled wake patterns, U3/PXE support)** for new designs; 8153C is the follow-on Gigabit part with further process/power optimisation.
- **2.5G**: **RTL8156B** — Jumbo increased to 16K and NCM added; the variant with SWR is called **8156BS** (saves an external power IC).
- **5G / 10G**: RTL8157 / RTL8159; the 10G part comes in QFN68 and QFN100 packages.

---

### 3. Internal chip architecture (layer-by-layer breakdown with the driver)

#### 3.1 Overall block diagram

```
        Host                                                    Ethernet cable (RJ45)
   ┌──────────────────────────────────────────────────────────────────────────┐
   │                                                                          │
   │  USB domain (MCU_TYPE_USB=0x0000)          Ethernet/PLA domain (=0x0100) │
   │ ┌──────────────┐   ┌──────────────┐        ┌──────────────┐ ┌───────────┐  │
   │ │  USB PHY    │──▶│ SIE serial IF│  FIFO  │ Ethernet MAC │▶│ Ethernet PHY│──▶ MDI
   │ │ 2.0/3.x     │◀──│ engine (HW)  │◀─BMU──▶│ (3/4-speed)  │◀│ DSP+analog  │◀── diff pairs
   │ └──────────────┘   └──────────────┘        └──────────────┘ └───────────┘  │
   │     EP0 control   EP1 IN  EP2 OUT  EP3 INT         RX/TX FIFO   register / statistics       │
   └───────────────┬───────────────────────────────────────┬───────────────────┘
                   │        8051-compatible MCU (firmware + patch) │
                   │  Autonomous: link / power / WOL / ARP / NS proxy │
                   ▼                                        ▼
            Power / clock: LDO / SWR, crystal, clock tree, OTP
```

#### 3.2 Control plane: OCP registers + vendor control transfers

The chip internally exposes two **OCP (Open Core Protocol) slave address spaces**, both accessed uniformly by the driver through EP0 vendor requests:

- `MCU_TYPE_USB = 0x0000`: USB-domain registers (SIE, USB PHY, BMU, endpoints, USB LPM);
- `MCU_TYPE_PLA = 0x0100`: PLA/Ethernet-domain registers (MAC, FIFOs, Ethernet PHY, statistics counters, version numbers).

The driver's `generic_ocp_read/write` conventions (r8152.c):

- USB control transfers: `bRequest = 0x05`, `bmRequestType = 0xC0 (read) / 0x40 (write)`;
- `wValue = register address `, `wIndex = Type | byte enable (byte_en)`;
- 16-bit addresses that **must be 4-byte aligned**; per-chunk limits: 64 bytes for reads, 512 bytes for writes;
- Higher layers wrap these into convenience helpers such as `ocp_read_byte/word/dword` and `ocp_*_set_bits`.

Significance: **control/configuration travels over the slow, reliable control pipe while data travels over high-speed bulk pipes — the two are separated**.

#### 3.3 Data plane: bulk endpoints + aggregation + NAPI

USB endpoint roles:

| Endpoint | Type | Direction | Purpose |
| --- | --- | --- | --- |
| EP0 | Control | Bidirectional | Enumeration + OCP register read/write |
| EP1 | Bulk-IN | Device → Host | Ethernet packet receive (RX) |
| EP2 | Bulk-OUT | Host → Device | Ethernet packet transmit (TX) |
| EP3 | Interrupt-IN | Device → Host | Status: link, ALDPS, EEE, speed/duplex, flow control |

**Receive path (RX)**
1. The driver pre-submits a number of bulk URBs; incoming data lands in the `rx_agg` aggregation page buffer;
2. `read_bulk_callback` links completed buffers onto the `rx_done` list and calls `napi_schedule`;
3. NAPI polling in `__r8152_poll` runs in softirq context, parsing descriptors one by one, checking checksum status, extracting skbs and passing them up the stack;
4. Buffers are recycled and resubmitted as URBs. When the link goes down all bulk URBs are cancelled to avoid pointless resubmission.

**Transmit path (TX)**
1. Kernel skbs first enter `tx_queue`;
2. A tasklet (`tx_tl`) **aggregates** multiple skbs into one `tx_agg` buffer, writing a TX descriptor header in front of each packet;
3. One bulk URB sends the batch; on completion `write_bulk_callback` recycles the buffers to `tx_free` and triggers the next batch;
4. When the device's TX FIFO is full it returns NRDY for hardware flow control, while multiple Ethernet frames can be queued inside the FIFO at once.

**Why aggregate**: every USB transfer has bus-transaction overhead. Packing several short frames into one bulk transfer, together with the on-chip FIFO, sharply reduces per-packet overhead and CPU interrupt/URB counts — this is key to reaching the full data rates of the series.

#### 3.4 Descriptors: v1 and v2 generations

- **v1 (`rx_desc`/`tx_desc`)**: early 8152/8153 — 6 dwords for RX and 2 dwords for TX.
- **v2 (`rx_desc_v2`/`tx_desc_v2`)**: newer 8156/8157/8159 — 4 dwords for RX with rearranged fields (length bit fields, checksum/VLAN flag positions change), and TX carries a fixed signature `TX_SIG = 0x15<<27`.

The driver selects descriptor size and alignment in `r8152_desc_init` according to version; this layout difference is one of the reasons the old and new data planes are incompatible and require separate ops families.

#### 3.5 Hardware offload capabilities

Control bits in the descriptors map directly to hardware engines:

- **Checksums**: IPv4/IPv6/TCP/UDP checksum computation on TX (`TCP_CS/IPV4_CS…`); checksum results and failure flags (`IPF/TCPF/UDPF`) reported on RX;
- **Segmentation offload TSO/LSO**: `GTSENDV4/V6`, `MSS`, first/last-segment flags `FS/LS`, supporting Large Send v1/v2 and Giant Send;
- **VLAN**: `TX_VLAN_TAG` insert/RX strip 802.1Q tag;
- hardware **CRC**, 802.3x **flow control (pause)**, 802.1p priority;
- **Sleep-state protocol offload**: in D3 the hardware answers **ARP (IPv4) / NS (IPv6)** on behalf of the host, and supports ECMA-393 ProxZzzy proxying and RealWoW (NAT-traversal Wake-on-LAN), preventing frequent host wake-ups.

#### 3.6 Power and clock management

Three layers work together:

1. **USB link LPM**: SuperSpeed **U1/U2/U3** and high-speed **L1/L2**, plus internal power gating such as UPS, U2P3 and queue wake; the driver's `*_runtime_enable` carefully sequences entry/exit per chip version.
2. **Linux runtime power management**: selective suspend / runtime PM — automatic suspend when idle, wake on new URBs (`usb_autopm`).
3. **Line-side energy saving**: **EEE (802.3az) Low Power Idle (LPI)**, link-down power saving, PHY power-down (BMCR PDOWN), and Green Ethernet adjusting power by cable length; the 8156 also integrates smart thermal management that disables 2.5G capability when overheating.

**Wake sources**: Magic Packet (6×FF + 16× target MAC), multiple groups of 128-byte masked wake patterns, link changes, WPD, GPIO/WakeUp pins, and **XTAL-less WOL** (stopping the crystal oscillator during low-power sniffing).

#### 3.7 Firmware patch (Patch) Mechanism

- The on-chip 8051 MCU ships with base firmware from the factory and loads it automatically after power-on (the driver polls `AUTOLOAD_DONE`);
- The driver writes embedded **8051 machine-code arrays** (such as `r8156_patch_code`, `r8157_patch_code`) into MCU RAM over OCP and sets **breakpoint registers (`USB_BP_*`)** to hook specific flows, fixing or enhancing firmware behaviour without changing silicon;
- Patch names corresponding to each version can be seen in debug interface `ocp` strings (such as `USB_patch_code_20220314_v4`, `tgphy_ramcode…`).

---

### 4. Initialisation flow (taking r8153 as an example, r8153_init)

1. Disable U1/U2 to prevent entering low power states during configuration;
2. Read **PLA_BOOT_CTRL** and wait for `AUTOLOAD_DONE` (MCU firmware ready);
3. Check PHY status, clear **PDOWN** in MDIO BMCR, and confirm the LAN side is powered up;
4. Apply stepping-specific configuration such as ADC/USB PHY and dynamic burst (DYNAMIC_BURST);
5. Configure endpoint flow control (EP4_FULL_FC), disable the watchdog and configure LEDs;
6. Configure FIFO empty thresholds and LPM timers;
7. Upload the corresponding **patch**; at `open` time, run `nic_reset` → enable RX/TX → submit bulk URBs.

`rtl8152_nic_reset` likewise uses three reset methods depending on version: early chips poll `CR_RST` in PLA_CR, 8156 test silicon follows the BMU/CDC-ECM switching sequence, and newer chips only clear CR_RE/CR_TE.

---

### 5. Conclusions

- **RTL815x is not a collection of chips with different architectures, but iterations of one "USB controller + FIFO/BMU + Ethernet MAC/PHY + 8051 MCU" single-chip platform along the speed axis**: 8152 (Fast Ethernet / USB 2) → 8153 (Gigabit / USB 3) → 8156 (2.5G) → 8157 (5G) → 8159 (10G); letter suffixes (B/C/N/S) denote revisions of process, package, power supply and features.
- The driver covers the whole series with one framework: **unified OCP control interface + per-family `rtl_ops` + v1/v2 descriptors + aggregated bulk/NAPI**; differences mainly lie in version codes, descriptors, buffer sizes, LPM and PHY configuration tables.
- Three main threads for understanding the internal principles: **the control plane (EP0 vendor requests accessing PLA and USB domain registers), the data plane (bulk + aggregation + FIFOs + NAPI), and the autonomous plane (8051 firmware + patches + power/wake/protocol proxying)**.

---

# Part 2: In-depth analysis of operating principles and transport protocols

## RTL815x operating principles and transport protocols in depth

> This part focuses on the **internal operating principles, end-to-end transport protocols, hardware offloads and firmware loading mechanism** of Realtek's RTL815x USB-to-Ethernet single-chip series.
> The content is structured around the actual implementation of the official Linux driver r8152 v2.22.1, cross-verified with the RTL8152/8153/8156B datasheets and RTL8211/8221/8125 related material.
> Bit-by-bit register definitions are in the companion *RTL815x In-Depth Technical Manual*; this part does not repeat bit tables, but explains how it runs, how data flows, and who does the work.

---

### I. Chip positioning and overall architecture

#### 1.1 It is essentially a "protocol translation + data movement" chip

The problem RTL815x solves is translating the host's **USB packets** into **Ethernet frames** on the cable side, and vice versa. It is not a simple level shifter: a single chip integrates two complete link controllers, a shared memory system and a micro-controller responsible for scheduling.

Understanding the whole chip only requires grasping **three main threads**:

| Main thread | Physical carrier | Who leads | Content |
| --- | --- | --- | --- |
| **Data plane** | EP1/EP2 bulk endpoints + on-chip FIFOs | Hardware BMU moves data automatically | The Ethernet frames themselves — high throughput and low CPU overhead required |
| **Control plane** | EP0 vendor control transfers | Host driver | Register read/write, configuration, PHY access, status queries |
| **Autonomous plane** | On-chip 8051 MCU + ROM | The chip itself | Power-on auto-load, FIFO scheduling, exception handling, power-saving decisions |

This division of labour — data via hardware, control via endpoints, scheduling by the MCU — is the master principle behind every mechanism below.

#### 1.2 Internal module overview

```
        USB  host  (Host Controller)
   ┌──────────────────────────────────────┐
   │ D+/D- (USB2)   SSTX/SSRX (USB3)       │
   └───────┬──────────────────┬────────────┘
           ▼                  ▼
   ┌──────────────────────────────────┐
   │  USB PHY (2.0/3.0/3.2  analog  TX/RX )  │
   ├──────────────────────────────────┤
   │  USB SIE / device controller (enum/endpoints) │  ← EP0/1/2/3
   ├──────────────────────────────────┤
   │  Control/status registers (USB domain OCP)    │
   └───────────────┬──────────────────┘
                   │  internal  OCP  bus  +  internal  DMA
   ┌───────────────▼──────────────────┐
   │        BMU / FIFO (shared storage)            │  ← buffering, aggregation, backpressure
   │   TX FIFO  │  RX FIFO  │  descriptor    │
   └──────┬───────────────┬───────────┘
          │               │
   ┌──────▼──────┐  ┌─────▼───────────────────┐
   │ Ethernet MAC│  │  8051-compatible MCU (auto) │
   │ filter/CRC/ │  │  ROM firmware + patches     │
   │ VLAN/TSO    │  └─────────────────────────┘
   └──────┬──────┘
          │ On-chip GMII/RGMII-style interface
   ┌──────▼──────────────────────────┐
   │  Ethernet PHY (DSP + AFE + 4 MDI)           │
   │  Fast PHY / GPHY / tgphy                     │
   └──────┬──────────────────────────┘
          ▼  4 differential pairs (MDI0~MDI3)
        RJ45 /  magnetics 
   ┌──────────────────────────────────┐
   │ Power: LDO/SWR; OTP/eFUSE; optional         │
   │ EEPROM, optional SPI Flash (config/ramcode) │
   └──────────────────────────────────┘
```

#### 1.3 Platform iterated along the speed axis while keeping one architecture

| Model | USB side | Ethernet side | Internal PHY name |
| --- | --- | --- | --- |
| RTL8152 / B / BN | USB 2.0 High-Speed | 10/100M | Fast Ethernet PHY (related to RTL8201) |
| RTL8153 / B / C | USB 3.0/3.1 SuperSpeed | 10/100/1000M | GPHY (related to RTL8211) |
| RTL8156 / B | USB 3.2 Gen1 | 100M~2.5G | tgphy (related to RTL8125/8221) |
| RTL8157 | USB 3.2 Gen2 | 100M~5G | tgphy |
| RTL8159 | USB 3.2 Gen2 | 100M~10G | tgphy |

Letter suffixes B/C/N/S denote revisions of process, package and power scheme; they do not change the architecture above.

---

### II. How the USB device side works

#### 2.1 USB PHY and SIE

- **USB PHY**: the analog front end — restores serial bit streams on D+/D- (USB2) or the SSTX/SSRX differential pairs (USB3) into digital signals and drives them in the opposite direction.
- **SIE (Serial Interface Engine)**: the core of the USB device controller; in hardware it handles USB bit encoding (NRZI/8b10b/128b132b), CRC, bit stuffing, ACK/NAK handshakes, token parsing and endpoint selection. All of this is done entirely in hardware; firmware does not parse packets individually.

#### 2.2 Endpoint model

The chip exposes 4 endpoints with clear roles:

| Endpoint | Type | Direction | Max packet | Responsibility |
| --- | --- | --- | --- | --- |
| EP0 | Control | Bidirectional | Control transfer | Enumeration, vendor register access |
| EP1 | Bulk-IN | Device → Host | 1024 B | Ethernet packet receive |
| EP2 | Bulk-OUT | Host → Device | 1024 B | Ethernet packet transmit |
| EP3 | Interrupt-IN | Device → Host | Interrupt | Status events (link / speed / EEE / ALDPS) |

The data plane uses bulk only: USB does not guarantee real-time latency for bulk transfers, but guarantees reliable delivery (retransmit on error, CRC checking), which matches Ethernet's need for reliable delivery with timing handled above.

#### 2.3 Enumeration and descriptors

After power-on the host completes standard USB enumeration over EP0: reading the device descriptor (Realtek VID = `0x0BDA`, PID distinguishing models such as 0x8153/0x8156), configuration descriptor, interface and endpoint descriptors. Default descriptor values come from on-chip OTP/ROM and can be overridden by an external EEPROM (for example to customise VID/PID).

#### 2.4 Control transfers (the physical format of the control plane)

All host register accesses are encapsulated as **vendor control transfers** on EP0 with fixed fields:

| Field | Value | Meaning |
| --- | --- | --- |
| bmRequestType | `0xC0` read / `0x40` write | Vendor type, device recipient |
| bRequest | `0x05` | Realtek register access (same code for GET/SET) |
| wValue | 16-bit register address | Must be 4-byte aligned |
| wIndex high byte | MCU type | `0x0100` = PLA Ethernet domain, `0x0000` = USB domain |
| wIndex low byte | byte enable | DWORD=`0xFF`, WORD=`0x33`, BYTE=`0x11`, 6B=`0x3F` |
| Data stage | Buffer | Single-chunk limit: read ≤ 64 B, write ≤ 512 B |

#### 2.5 USB link low power (LPM)

The USB side supports link-level power saving: L1 (LPM/LPM-L1) for USB2 and U1/U2 for USB3 (shutting down parts of the transceiver when idle while keeping fast recovery possible). Enabling is controlled by `USB_LPM_CONFIG` and `LPM_CTRL`; LPM is entered on sustained idle or system suspend and exited on incoming traffic or a wake event.

---

### III. How the Ethernet side works

#### 3.1 Ethernet MAC engine

The MAC is the management layer of Ethernet frames, doing in hardware:

- **Frame delimiting**: inserting/stripping preamble and SFD and handling the interpacket gap (IPG).
- **Address filtering**: perfect filtering on destination MAC (unicast), multicast hash filtering and broadcast control to decide accept or drop.
- **CRC32 generation and checking**: appends FCS on transmit and checks FCS on receive, flagging errors.
- **VLAN handling**: can insert/strip 802.1Q tags in hardware.
- **Segmentation (TSO)**: can split one large TCP segment into multiple MSS-sized frames in hardware.
- **Flow control**: generates and responds to 802.3x PAUSE frames.

#### 3.2 Ethernet PHY (the DSP is the core)

The PHY turns the MAC's digital frames into analog signals on the twisted pair. Its core is a **DSP subsystem**:

- **Encoding/modulation**: Gigabit/2.5G use 4D-PAM5 (5-level pulse-amplitude modulation, 4 pairs simultaneously bidirectional full duplex); Fast Ethernet uses MLT-3 / multi-level signalling.
- **Adaptive equalisation**: compensates cable frequency attenuation, with echo cancellation, near-end crosstalk (NEXT) cancellation and automatic gain control (AGC).
- **Clock recovery (CDR)**: recovers timing from the received signal.
- **Internal MDI termination**: on-chip termination resistors reduce BOM.
- **Auto-negotiation (AN)**: negotiates speed, duplex, flow control and EEE capability with the link partner.
- **Diagnostics**: TDR cable testing (RTCT), loopback, polarity / pair-swap detection.

Many PHY algorithm parameters are not fixed and must be loaded at initialisation as **ramcode (DSP microcode) and calibration parameters** — an important part of firmware loading (see chapter VII).

#### 3.3 The on-chip MAC-to-PHY interface

The MAC and PHY sit on the same die and connect through an on-chip parallel interface (GMII/RGMII style, 8-bit at 1GBaud equivalent for Gigabit) with no external pins. That is why the "internal PHY has no standalone model number" — it is a module rather than a separate RTL8211/8201 chip, even though its DSP shares lineage.

---

### IV. Data path and transport protocols (the core)

#### 4.1 Transmit direction TX (host → cable)

```
 host  network stack  sk_buff
   │ Driver prepends a TX descriptor to the frame (offload instructions)
   ▼
EP2 Bulk-OUT URB
   │ USB SIE  RX packets ,  checksum 
   ▼
 internal  DMA / BMU
   │ Frame written per descriptor
   ▼
TX FIFO (buffering, aggregation)
   │ MAC dequeues by schedule
   ▼
Ethernet MAC: preamble/CRC (or TSO segmentation / VLAN / checksums)
   ▼
 on-chip  interface  → PHY DSP: 4D-PAM5  modulation ,  driver 
   ▼
MDI differential pairs → magnetics → RJ45
```

#### 4.2 Receive direction RX (cable → host)

```
Cable analog signal → PHY: equalisation / crosstalk cancellation / clock recovery / decoding
   ▼
MAC: delimiting, address filtering, CRC check
   ▼
RX FIFO (buffering, multi-frame aggregation)
   ▼
BMU packaging: prepends an RX descriptor to each frame (length / checksum / VLAN / error flags)
   ▼
EP1 Bulk-IN URB (1024 B packets, multiple frames can be aggregated into one URB)
   ▼
Driver parses descriptors and rebuilds sk_buffs frame by frame up the stack
```

#### 4.3 Aggregation — the key to high-efficiency USB NICs

USB transactions have fixed overhead (token, handshake, microframe scheduling on every transfer). If one Ethernet frame equals one USB transfer, efficiency for short frames (such as 64 B) is extremely low. The chip therefore supports **bidirectional aggregation**: packing multiple frames into one large bulk transfer and separating boundaries with descriptors.

- **TX aggregation**: the driver packs multiple skbs into a 16 KB aggregation buffer (`agg_buf_sz = 16384`) with a descriptor before each frame and sends it in one EP2 transfer. `USB_TX_AGG` controls thresholds.
- **RX aggregation**: the chip writes multiple received frames consecutively into a 16 KB buffer separated by RX descriptors and reports them in one EP1 transfer; `USB_RX_AGGR_NUM` and `USB_RX_EXTRA_AGGR_TMR` control frame count and timeout (balancing latency).

Aggregation sharply reduces USB transaction counts and host interrupts — key to high throughput and low CPU usage — but relies on descriptors to delimit each frame.

#### 4.4 Descriptor formats (the instruction/status language between host and chip)

The driver has two descriptor generations corresponding to two platforms:

| Platform | Descriptor | Size | Alignment |
| --- | --- | --- | --- |
| RTL8152/8153(v1) | `rx_desc`/`tx_desc` | 24 B(6 dword) | RX 8/TX 4 |
| RTL8156/8157/8159(v2) | `rx_desc_v2`/`tx_desc_v2` | 16 B(4 dword) | 16 |

**Key fields of TX descriptors (instructions from host to chip):**

| Field | Meaning |
| --- | --- |
| TX_FS / TX_LS | First fragment / last fragment (one frame can span multiple descriptors) |
| LGSEND / GTSENDV4 / GTSENDV6 | Large-segment send (TSO), IPv4/IPv6 giant TCP send |
| GTTCPHO / MSS | TCP header offset, maximum segment size (for TSO) |
| UDP_CS/TCP_CS/IPV4_CS/IPV6_CS | Ask hardware to compute the corresponding checksum |
| TX_VLAN_TAG | Ask hardware to insert a VLAN tag |
| TX_LEN | Data length carried by this descriptor |

**Key fields of RX descriptors (status from chip to host):**

| Field | Meaning |
| --- | --- |
| RX_LEN (v1 low 15 bits / v2 high field) | Length of this frame |
| RD_CRC | CRC error flag |
| RD_UDP_CS/TCP_CS/IPV4_CS/IPV6_CS | Hardware already verified the corresponding checksum |
| IPF/UDPF/TCPF | IP/UDP/TCP checksum failure flags |
| RX_VLAN_TAG | Frame carried a VLAN tag (already stripped by hardware) |

#### 4.5 Flow control and backpressure

When a FIFO approaches full, the system applies backpressure step by step to avoid dropping frames:

1. RX FIFO exceeds threshold → MAC sends a **PAUSE frame** (802.3x) to the link partner, asking it to pause transmission.
2. If the host cannot drain fast enough (slow USB scheduling), the BMU regulates via NAKs / flow-control timers (`USB_FC_TIMER`, `RX_BUF_TH`).
3. When the TX FIFO has insufficient space, the MAC pauses fetching from the FIFO and the BMU holds back DMA.

#### 4.6 Memory model and alignment

- RX uses whole pages (`alloc_pages` + compound pages) to hold 16 KB aggregation buffers, aligned with `rx_agg_align` to ease DMA and subsequent zero-copy handling.
- Descriptors and data are strictly aligned per platform (different for v1/v2) so hardware can parse them correctly.

---

### V. Hardware offloads

#### 5.1 Why hardware offloads are needed

A USB NIC's CPU is on the host, not on the NIC. If all protocol processing (checksums, segmentation, VLAN) were done by the host CPU, high throughput would consume a great deal of CPU. RTL815x pushes parallelisable, fixed-rule work down into MAC/descriptor hardware: the host only writes instructions in descriptors and hardware executes them.

#### 5.2 Hardware capabilities declared by the driver (netdev features)

The driver declares these to the kernel at initialisation (`netdev->hw_features`):

| Capability flag | Offload function | Execution site |
| --- | --- | --- |
| `NETIF_F_RXCSUM` | receive checksum checksum | MAC + RX descriptor |
| `NETIF_F_IP_CSUM` | IPv4/TCP/UDP transmit checksum | TX descriptor + MAC |
| `NETIF_F_IPV6_CSUM` | IPv6 transmit checksum | TX descriptor + MAC |
| `NETIF_F_SG` | Scatter-Gather scatter-gather transmit | BMU/DMA |
| `NETIF_F_TSO` | IPv4 TCP large-segment offload (TSO) | MAC segmentation engine |
| `NETIF_F_TSO6` | IPv6 TCP segmentation | MAC segmentation engine |
| `NETIF_F_FRAGLIST` | Fragment-list handling | BMU |
| `NETIF_F_HW_VLAN_CTAG_TX` | Hardware VLAN tag insertion on TX | MAC |
| `NETIF_F_HW_VLAN_CTAG_RX` | Hardware VLAN tag stripping on RX | MAC |

#### 5.3 Each offload mechanism in detail

**Checksum offload**
- Transmit: the kernel does not have to compute TCP/UDP/IP checksums byte by byte; it only sets a bit in the TX descriptor (such as `TCP_CS`) and supplies the TCP header offset, and MAC hardware computes and fills the checksum during transmission.
- Receive: after MAC hardware verifies a checksum, it sets verified/failed flags in the RX descriptor (`RD_TCP_CS`, `TCPF`), letting the kernel skip software checksumming or fall back to recomputing.
- Model difference: the earliest `RTL_VER_01` disables RXCSUM (`netdev->features &= ~NETIF_F_RXCSUM`); the rest support it.

**TCP segmentation offload (TSO/GSO)**
- The kernel can hand a TCP segment up to 64 KB to the NIC, supplying MSS and TCP header offset in the TX descriptor (`LGSEND`, `MSS`, `GTTCPHO`); MAC hardware automatically splits it into MSS-sized frames and supplies CRC/IP headers for each.
- Greatly reduces kernel segmentation work and memory copying. Limited by the aggregation buffer, the driver sets a TSO maximum size (`RTL_LIMITED_TSO_SIZE`, related to the 16 KB buffer and descriptor size).

**VLAN hardware offload**
- Transmit: the kernel submits untagged frames, the descriptor sets `TX_VLAN_TAG`, and the MAC inserts the 802.1Q tag.
- Receive: the MAC recognises and strips the tag, sets `RX_VLAN_TAG` in the RX descriptor with the VID, and the kernel reconstructs it.

**address filtering (receive offload)**
Hardware performs perfect filtering plus multicast hashing, dropping non-matching frames directly without consuming FIFO space, USB bandwidth or host attention.

#### 5.4 Cooperation with the host network stack

The kernel can toggle these features at runtime with `ethtool -K`; the driver translates changes into registers in `set_features` (for example VLAN enable `rtl_rx_vlan_en`). When a capability is unavailable in a specific link state (such as certain USB2 paths), the driver dynamically clears the corresponding feature and falls back to software handling, prioritising correctness.

#### 5.5 Interrupt/event aggregation

The EP3 interrupt endpoint merges link, speed, duplex, EEE and ALDPS events into combined reports instead of one USB interrupt per event; the driver further reduces host overhead by combining polling with NAPI-style batch processing.

---

### VI. BMU, FIFOs and internal DMA

#### 6.1 BMU (Buffer Management Unit)

The BMU is the data plane's traffic hub, handling automatically in hardware:

- Managing allocation and recycling of TX/RX FIFOs.
- Executing internal DMA to move data between USB endpoints, FIFOs and the MAC without byte-by-byte MCU involvement.
- Handling aggregation/de-aggregation and delimiting frame boundaries per descriptors.
- Maintaining FIFO watermarks (thresholds) and triggering flow control and scheduling.

#### 6.2 FIFO allocation

The on-chip FIFO is shared SRAM, dynamically split into TX/RX capacity by model and speed (`TXFIFO_CTRL`, `RXFIFO_CTRL0/1/2`). Higher-speed models need larger buffers to absorb rate mismatches and bursts between the USB and Ethernet sides.

#### 6.3 Boundary between autonomy and hardware

The 8051 MCU handles **policy and scheduling** (when to aggregate, when to save power, exception recovery), while the BMU handles **the actual data movement**. High-speed data flow therefore does not consume MCU compute, and the MCU intervenes only on configuration changes or exceptions.

---

### VII. Firmware loading (key topic)

#### 7.1 The three-layer firmware model (the most misunderstood part)

On RTL815x, firmware is not a single file, but three kinds of things from different sources with different lifecycles:

| Layer | Content | Storage location | Loaded by host? |
| --- | --- | --- | --- |
| 1. Main 8051 MCU firmware | Base program and scheduling logic of the autonomous core | **Mask ROM burned on-chip** | No — runs automatically at power-on |
| 2. Configuration data | MAC address, USB descriptors, hardware parameters | On-chip OTP/eFUSE, optional external EEPROM | No — auto-loaded |
| 3. PHY ramcode | DSP microcode and analog calibration | Arrays embedded in the driver, or optional SPI Flash | Yes — sent by the driver (as patches) |

#### 7.2 Power-on boot sequence

```
 power up / reset 
  ▼
The 8051 starts fetching instructions from on-chip ROM (no host firmware required)
  ▼
ROM code initialises OTP/clock/power and reads configuration from OTP (or EEPROM)
  ▼
Autoload: configures MAC, USB descriptors and basic FIFO/PHY settings
  ▼
Sets AUTOLOAD_DONE (0x0002) in PLA_BOOT_CTRL
  ▼
Host driver enumerates the device and polls for AUTOLOAD_DONE
```

In resume/initialisation paths the driver **loops waiting for AUTOLOAD_DONE** (at most 500 × 20 ms):

```c
for (i = 0; i < 500; i++) {
    ocp_read_word(tp, MCU_TYPE_PLA, PLA_BOOT_CTRL, &ocp_data);
    if (ocp_data & AUTOLOAD_DONE) break;
    msleep(20);
}
```

**Key conclusion: the driver never loads a complete 8051 firmware image**, because that part is already running from ROM; the driver only waits for the handshake and then uploads partial patches and PHY ramcode.

#### 7.3 What the driver uploads are patches, not complete firmware

- The 8051 firmware lives in ROM, and Realtek corrects individual logic pieces with partial patches inside the driver (similar to microcode updates) rather than replacing the whole program.
- The driver gains write access and uploads patches through mechanisms such as `rtl_phy_patch_request` and `rtl_patch_key_set`, together with patch keys written to specific indirect addresses.

#### 7.4 PHY ramcode loading process

PHY DSP programs/parameters are loaded through the indirect window (corresponding SRAM registers 0xA436/0xA438, SRAM2 0xB87C/0xB87E):

1. Read the ready bits at `0xA420` (bits 1:0 = 3) to confirm access is possible.
2. Read indirect address `0x801E` to check whether it is already loaded (version marker), avoiding duplicate loading.
3. Write a patch key (such as `0x8024`) to obtain authorisation.
4. Lock with `Lock Main` (`0xA46A`) and write the arrays entry by entry into the indirect window in the order **n0 → n1 → n2 → uc2 (NC&UC stage) → uc (UC stage)**.
5. Write data, release the lock and write the version marker.
6. Trigger a PHY reset and restart auto-negotiation.

These n0~uc arrays are the microcode reproduced in full in the companion manual; on RTL8156/8157/8159 they share direct lineage with RTL8221/8125.

#### 7.5 Roles of external EEPROM and SPI Flash

- **EEPROM (optional)**: stores configuration overriding OTP — custom VID/PID, MAC, USB parameters, PHY parameters. When present it takes precedence over OTP defaults.
- **SPI Flash (optional, unpopulated by default)**: used to hold PHY ramcode and Windows auto-install data. In reference schematics this device is marked Reserved and can be bypassed with `BYPASS_FLASH`. The standard data layout has **no MAC field**, so SPI Flash is not suitable for storing the MAC address.
- Density requirement: SPI Flash must be at least 2 Mb to support autoload.

#### 7.6 MAC address sources and priority

| Priority | Source | Notes |
| --- | --- | --- |
| 1 | Device tree `local-mac-address` (embedded) | Read first by the driver's `eth_platform_get_mac_address` |
| 2 | External EEPROM | Custom configuration |
| 3 | On-chip OTP/eFUSE | Factory default, most reliable |
| 4 | Runtime `ip link set` | Written to IDR, reverts to default after power loss |

The MAC address is ultimately written into MAC register `PLA_IDR` (0xC000); `PLA_BACKUP` additionally holds a backup of the factory default.

#### 7.7 Version identification

The driver reads version bits from `PLA_TCR0` (`(data >> 16) & VERSION_MASK`) and maps them to a specific model enum, then checks `PLA_PKG_DET` for package type (QFN68/QFN100), using both to select the matching ops, descriptor version and firmware/ramcode sequence.

---

### VIII. Power management

#### 8.1 Power generation and power domains

- On-chip **LDO (linear regulator) / SWR (switching regulator)** generates the voltages each block needs from USB 5V across multiple power domains (USB domain, core domain, PHY analog domain) that can be powered down independently.
- `MAC_PWR_CTRL 1~4`, `UPS_CTRL` and `POWER_CUT` control power-up/down sequencing of the domains.

#### 8.2 UPS (USB Power Saving / power cut)

Supports cutting most power rails during idle/suspend (power cut), keeping only the minimal circuits needed for wake-up. `UPS_EN` and `PHASE2_EN` in `USB_POWER_CUT` control staged power-down; on wake it pre-wakes (`USP_PREWAKE`), waits for autoload again and re-runs PHY configuration.

#### 8.3 ALDPS(Link Down Power Saving)

When no cable is plugged in (confirmed after about 3 seconds), the chip enters link-down power saving and shuts down most PHY circuits; the ALDPS status bit in `PHYSR` reflects this state and it recovers automatically when a cable is connected.

#### 8.4 EEE(Energy Efficient Ethernet)

When a link is idle it enters low-power (quiet) mode and wakes quickly on data (wake), with capability confirmed with the link partner during negotiation. MAC-side and PHY-side EEE are controlled by different registers and support multiple rates such as 100M/1G/2.5G.

#### 8.5 At runtime power management (Runtime PM)

Combining with USB bus PM, the driver requests suspend (autosuspend) when the device is idle and resumes on incoming traffic or wake events; the resume path re-runs the handshake and PHY configuration to guarantee correct state.

---

### IX. Control protocols and observability (summary)

- Every host configuration ultimately goes through **EP0 vendor control transfers (0x05) → OCP registers**; private PHY spaces are accessed one level further through indirect windows (0xA436/0xB87C).
- Runtime observability: `ethtool` (link, statistics, EEPROM, ring, offloads), EP3 interrupt events and driver statistics counters.
- The internal PHY has fixed address 32 and is not attached to an external `mii_bus`, so external mdio tools generally cannot enumerate it; it must be accessed via the vendor interface.

---

### X. End-to-end flow summary

1. **Power-on**: the 8051 runs from ROM, OTP/EEPROM configuration is auto-loaded and AUTOLOAD_DONE is set.
2. **Enumeration**: the host identifies VID/PID over EP0; the driver waits for the handshake and identifies version and package.
3. **Configuration**: the driver configures MAC/FIFO/PHY via vendor control transfers and uploads PHY ramcode (n0~uc) and local patches.
4. **Ready**: MAC filtering active, PHY auto-negotiation complete, link status reported over EP3.
5. **Packet I/O**: data is moved automatically via bulk endpoints + BMU + FIFOs with multi-frame aggregation, and offloads are executed by hardware per descriptors.
6. **Power saving**: when idle, power is staged down via LPM/EEE/ALDPS/UPS and quickly restored after event wake-up.

The core idea of the whole design is: **let hardware BMU and MAC/PHY handle parallelisable data movement and protocol work, let the 8051 focus on scheduling and exceptions, and let the host issue policy rather than process every byte** — achieving high-throughput, low-CPU, quickly power-saving Ethernet connectivity on a host-driven bus like USB.

---

# Part 3: Driverless models vs vendor drivers — principles and initialisation

## RTL815x driverless models vs vendor drivers: principles and initialisation process

> This part clarifies a commonly confused question: why does the same RTL815x chip sometimes work plug-and-play (driverless) and sometimes require the Realtek driver? What are the fundamental differences between these two models in **protocol encapsulation, host visibility, capability boundaries and power-on initialisation**?
> Conclusions are based on the r8152 v2.22.1 source code, the mainline kernel `r8153_ecm` patch, official Realtek statements and actual behaviour across operating systems.

---

### I. Clarifying the two meanings of driverless

Many people lump not having to install a driver manually under driverless, but engineering-wise two completely different mechanisms must be distinguished:

| Concept | Mechanism | Essence |
| --- | --- | --- |
| **Standard class-driverless (true driverless)** | The device enumerates as a USB standard class **CDC-ECM / CDC-NCM** device, and the OS's built-in generic class driver binds directly | A generic driver that does not understand Realtek proprietary registers |
| **Built into kernel/OS (de-facto driverless)** | The **vendor driver r8152** is already built into the kernel or shipped via Windows Update, so the user never installs it manually | Still a vendor driver, with full capabilities |

> Example: plug an RTL8153 into a mainstream Linux machine (kernel 5.x+) and the user experiences driverless operation, yet `lsmod` shows **r8152** (the vendor driver, just bundled with the kernel). Plug the same chip in a dock where it enumerates as CDC-ECM and **cdc_ether** (the generic class driver) is loaded instead. User experience is the same; internal paths are entirely different.

---

### II. Overview of USB Ethernet host driver models

USB identifies devices with a three-byte class / subclass / protocol tuple, by which the host picks a driver. Common USB Ethernet models:

| Model | Interface class / subclass | Host driver (Linux example) | Standardisation | Used by RTL815x? |
| --- | --- | --- | --- | --- |
| **CDC-ECM** | 0x02 COMM / 0x06 ETHERNET | `cdc_ether` | USB-IF standard | Yes (Gigabit family, e.g. 8153) |
| **CDC-NCM** | 0x02 COMM / 0x0D NCM | `cdc_ncm` | USB-IF standard (upgrade of ECM) | Yes (2.5G+ family, e.g. 8156) |
| **CDC-EEM** | 0x02 / 0x0C | `cdc_eem` | USB-IF standard | No |
| **RNDIS** | 0xE0 / 0x01 (Microsoft variant) | `rndis_host` | Microsoft de-facto standard | Not primary on this chip |
| **Vendor class** | 0xFF VENDOR_SPEC | `r8152` | Realtek proprietary | Yes (main working mode) |
| **UEFI UNDI** | Firmware-phase interface | `RtkUsbUndiDxe` | UEFI/PXE spec | Yes (network boot, before OS loads) |

---

### III. RTL815x's dual-personality design: one chip, multiple USB configurations

#### 3.1 Key point: mode switching via multiple configurations, not two chips

A USB device can expose multiple **Configurations (`bConfigurationValue`)**, each with its own interface descriptors. RTL815x uses this mechanism to build two personalities into the same chip:

```
                       RTL815x single chip
   ┌──────────────────────────────────────────────┐
   │  Configuration A (vendor configuration, usually bConfig=1) │
   │     interface  bInterfaceClass = 0xFF (Vendor)       │──→  host  r8152  driver 
   │                                               │
   │  Configuration B (CDC configuration, e.g. bConfig=2/3)      │
   │     interface  bInterfaceClass = 0x02 (COMM)          │──→  host  cdc_ether /
   │    Subclass = 0x06 ECM or 0x0D NCM                         │    cdc_ncm generic driver
   └──────────────────────────────────────────────┘
        The host chooses the active personality via SET_CONFIGURATION
```

The device ID macros in the driver clearly register three match entries for each PID:

```c
#define REALTEK_USB_DEVICE(vend, prod) { \
    USB_DEVICE_INTERFACE_CLASS(vend, prod, USB_CLASS_VENDOR_SPEC) }, { \
    USB_DEVICE_AND_INTERFACE_INFO(vend, prod, USB_CLASS_COMM, \
        USB_CDC_SUBCLASS_ETHERNET, USB_CDC_PROTO_NONE) }, { \
    USB_DEVICE_AND_INTERFACE_INFO(vend, prod, USB_CLASS_COMM, \
        USB_CDC_SUBCLASS_NCM, USB_CDC_PROTO_NONE) }
```

#### 3.2 Registers related to control mode

| Register | Address | Key bits | Purpose |
| --- | --- | --- | --- |
| `USB_USB_CTRL` | — | `CDC_ECM_EN` = BIT(3) | enable CDC-ECM data path |
| `USB_ECM_OPTION` | 0xCFEE | `BYPASS_MAC_RESET` = BIT(5) | Bypass MAC reset during ECM switching |
| `USB_ECM_OP` | 0xD26B | `EN_ALL_SPEED` = BIT(0) | Enable ECM at all speeds |

#### 3.3 Which personality enumerates by default is decided by OTP / EEPROM

At power-on the 8051 reads configuration bits in OTP (or an external EEPROM) to decide which Configuration to SET by default. OEMs can make a product default to CDC in EEPROM (common for docks and thin clients) or default to Vendor (common for retail adapters).

---

### IV. Fundamental difference in operating principles

#### 4.1 Driverless (CDC) mode: leaving complexity on the device side

When the device enumerates as a CDC class device, **the on-chip 8051 firmware plays the role of a standard CDC device**:

- Internally it wires standard CDC data endpoints to the MAC/FIFO and handles all Realtek proprietary details on behalf of the host.
- The host's generic driver sends/receives purely per USB-IF standards and **cannot see or access OCP registers at all** — it cannot do private PHY configuration, upload ramcode, or finely control LED/EEE/WOL.
- Capabilities available to the host are limited to whatever standard class descriptors can declare.

**Data encapsulation difference between the two CDC modes:**

- **ECM**: basically one USB transfer per Ethernet frame — simple structure, but inefficient for short frames.
- **NCM**: defines **NTB (NCM Transfer Block) aggregation** at the standard level — multiple Ethernet frames are packed into one NTB, and each frame is delimited inside by an NTH (NTB header, signature `NCMH`), NDP (datagram pointer tables, signatures `NCM0`/`NCM1`) and offset+length pointer pairs. This is aggregation built into the standard protocol itself, letting 2.5G links remain efficient even under a generic driver.

> Contrast: aggregation in Vendor mode is Realtek's proprietary 16KB `agg_buf` plus private descriptors; aggregation in NCM mode is the USB-standard NTB. **The goal is the same (amortising USB transaction overhead), but protocol formats and drivers are completely different.**

#### 4.2 Vendor driver (r8152) mode: putting control in the host's hands

When a device enumerates as Vendor class, the r8152 driver reads/writes OCP directly through EP0 vendor control transfers (`bRequest=0x05`):

- It can identify chip version/package, upload local 8051 patches and download full PHY ramcode (n0~uc).
- It can configure all private offloads (TSO/TSO6, checksums, VLAN, SG), EEE, WOL, flow control, private PHY parameters and temperature/RTCT diagnostics.
- The data plane uses private TX/RX descriptors plus private aggregation, giving the host complete observability and configurability over the chip.

#### 4.3 Capability boundary comparison

| Capability | CDC driverless (generic driver) | Vendor + r8152 |
| --- | --- | --- |
| Basic Ethernet TX/RX | ✅ | ✅ |
| standard NTB/Private aggregation | NCM supports/ECM not supported | ✅ Private aggregation |
| Checksum offload | Limited by standard class support | ✅ Full (incl. IPv6) |
| TSO segmentation | Generally not supported | ✅ TSO/TSO6 |
| hardware VLAN insert/strip | partial supports | ✅ full |
| host access OCP/PHY register | ❌ | ✅ |
| Uploading ramcode / firmware patches | ❌ (device-autonomous) | ✅ |
| Fine configuration of WOL / EEE / LED | Limited | ✅ |
| Diagnostics such as RTCT/TDR, temperature | ❌ | ✅ |
| Cross-platform plug-and-play | ✅ Strong | Depends on whether driver is built in |

---

### V. Initialisation flow (power-on to packet I/O) compared — the core difference

#### 5.1 CDC driverless mode initialisation flow

```
1. Power-on: 8051 boots from on-chip ROM; the autoload stage completes all work [autonomously]
   ├─ Read OTP/EEPROM configuration
   ├─ Load PHY ramcode and perform analog calibration itself
   └─ Configure MAC/FIFO/PHY and start auto-negotiation (host not involved at all)
2. Device enumerates as CDC Configuration: bInterfaceClass=0x02, subclass ECM/NCM
3. Host generic drivers cdc_ether / cdc_ncm match and bind automatically
4. Standard SET_CONFIGURATION / SET_INTERFACE, exchange MAC address
5. Packet I/O starts immediately
```

**Characteristics**: the host **never waits for AUTOLOAD_DONE, loads no firmware and writes no private registers**. All PHY/DSP initialisation is handled independently by the 8051 during the autoload stage. This requires the ramcode built into on-chip ROM/OTP to be sufficiently complete.

#### 5.2 Vendor + r8152 mode initialisation flow

```
1. Power-on: 8051 likewise boots from ROM and runs autoload, setting AUTOLOAD_DONE
2. Device enumerates as Vendor Configuration: bInterfaceClass=0xFF
③ r8152 probe: 
   ├─ Checks bInterfaceClass == USB_CLASS_VENDOR_SPEC, otherwise returns -ENODEV (yields to CDC)
   ├─ rtl_check_vendor_ok() vendor-readiness check
   └─ rtl8152_get_version() reads version; returns -ENODEV if unknown
4. usb_reset_device() resets the device
5. Polls waiting for AUTOLOAD_DONE (at most 500 × msleep(20ms), about 10 s)
6. Selects `rtl_ops` by version/package (determines descriptor v1/v2, FIFO layout, ramcode sequence)
7. Host deeply participates in configuration:
   ├─ Upload local 8051 patches
   ├─ Upload PHY ramcode via indirect windows (n0→n1→n2→uc2→uc)
   ├─  configuration  MAC(IDR)/RCR/RMS, FIFO, BMU,  aggregation , VLAN
   └─ hw_phy_cfg + set_speed start the PHY and negotiation
8. Register netdev and NAPI, declare offload features, enter packet I/O
```

#### 5.3 Summary of initialisation differences

| Aspect | CDC driverless | Vendor + r8152 |
| --- | --- | --- |
| Interface class at enumeration | 0x02 (COMM) | 0xFF (VENDOR) |
| Bound driver | Generic cdc_ether/ncm | Vendor r8152 |
| Who loads PHY ramcode | 8051 autonomously | Host driver uploads |
| Does host wait for AUTOLOAD_DONE | No | Yes (500×20ms) |
| Reconfigure after usb_reset | No | Yes |
| Does host write private registers | No | Extensively |
| Where initialisation effort lives | Entirely on device | Device + host cooperation |
| Customisation / diagnostics level | Low | High |

---

### VI. How the mode is selected and switched

#### 6.1 Division of labour in mainline kernel: mutually exclusive decision between r8152 and r8153_ecm

Kernel 5.11 introduced a standalone module **r8153_ecm** (based on cdc_ether, with relative MII functions). Both drivers call `rtl8152_get_version()` in probe:

- Returns **non-zero** (device recognised by vendor driver) → taken over by **r8152 in Vendor mode**.
- Returns **0** (r8152 not compiled in, or device unsupported by r8152) → taken over by **r8153_ecm in ECM mode** using standard protocols.

This guarantees: use the vendor driver if possible, with a generic fallback otherwise.

#### 6.2 udev rules forcing switch to the Vendor configuration

Realtek's driver package includes `50-usb-realtek-net.rules`, which changes `bConfigurationValue` to the vendor configuration when the device is plugged in:

```
ENV{REALTEK_MODE1}="1"
ENV{REALTEK_MODE2}="3"
ATTR{idVendor}=="0bda", ATTR{idProduct}=="815[2,3,5,6,7,a]",
  ATTR{bConfigurationValue}!="$env{REALTEK_MODE1}",
  ATTR{bConfigurationValue}="$env{REALTEK_MODE1}"
```

#### 6.3 r8152's yielding logic

Although r8152's ID table lists CDC entries, its probe returns `-ENODEV` immediately for non-Vendor class interfaces:

```c
if (intf->cur_altsetting->desc.bInterfaceClass != USB_CLASS_VENDOR_SPEC)
    return -ENODEV;
```

In other words, r8152 only takes over Vendor interfaces and actively leaves CDC interfaces to generic drivers, avoiding contention between two drivers.

#### 6.4 Real-world failure case (consequences of picking the wrong mode)

On Proxmox / some Debian systems, an RTL8156 was plugged in and wrongly taken over by generic **cdc_ncm**, resulting in negotiation of **2.5G half duplex** only and broken bridge/VLAN/LACP behaviour. The fix was exactly the udev rule above (or manually unbinding `cdc_ncm`) so the device switches to Vendor configuration and is taken over by the kernel's own r8152 — full duplex and all features immediately recovered, **without compiling Realtek's standalone driver**. This case vividly shows that choosing the right driver model affects actual capabilities far more than whether networking works at all.

---

### VII. Driverless behaviour across operating systems

| OS | Generic CDC driverless | Vendor driver status |
| --- | --- | --- |
| Linux (newer kernels) | cdc_ether / cdc_ncm built in | r8152 is mainline; built in by default in most distros |
| macOS | NCM built in (`com.apple.driver.usb.cdc.ncm`); 8153 uses AppleUserECM | Realtek package installable on older versions; newer systems mostly use built-in drivers |
| Windows 10/11 | Partial NCM/ECM support | Realtek driver installed automatically via Windows Update |
| Older Windows 7/8 | Partial built-in ECM from 8.1 | Manual install needed, or auto-install via SPI Flash |
| ChromeOS | Built-in CDC driver | Plug and play |
| Android | Kernel cdc_ether support | Docks / OTG scenarios use ECM |
| UEFI/PXE | Not applicable | RtkUsbUndiDxe (UNDI) handles pre-boot networking |

---

### VIII. Embedded selection recommendations

1. **Prioritising universality, closed systems, or systems where drivers cannot be installed** (docks, thin clients, Android accessories, cross-platform demos): default the device to CDC (NCM preferred over ECM), trading some private offloads for maximum compatibility.
2. **Prioritising full line rate, all offloads, low host CPU, diagnosability and manageability** (servers, soft routers, NAS, industrial gateways): default the device to Vendor and ensure the system ships r8152 (mainline Linux is sufficient — usually no need for Realtek's standalone package).
3. **Avoiding accidental takeover by generic drivers**: deploy udev rules or pin `bConfigurationValue` in the device tree/configuration.
4. **PXE / network boot**: use RtkUsbUndiDxe — it is a stack independent of the in-OS driver; do not conflate the two.

---

### IX. One-sentence summary

**CDC driverless hides all Realtek proprietary details behind the on-device 8051 and presents only a standard NIC to the outside: the host uses a generic driver, initialisation relies entirely on device autonomy, and capabilities are limited in exchange for maximum compatibility. Vendor driver mode exposes all OCP via the Vendor class and the host's r8152 deeply participates in handshake, ramcode and register configuration, unlocking full capabilities at the cost of depending on a driver.** The two switch via the chip's multiple USB Configurations, and `r8153_ecm` plus udev rules make the choice: vendor when available, generic fallback otherwise.

---

# Part 4: Register / control interface detailed reference (quick reference)

## RTL815x register / control interface detailed reference
> Sources: Realtek official Linux driver r8152 v2.22.1 (195 OCP registers, bit-field definitions), RTL8152/8153/8156B datasheets, mainline kernel r8152 and community materials.
> Attributes: **Public** = visible in datasheet; **Private** = Realtek vendor register; **Hidden** = debug/breakpoint type; **Constant** = non-addressable register.
> Note: MAC and PHY are both on-chip modules. The host uniformly accesses OCP registers via EP0 vendor control transfers; the data plane uses bulk endpoints.

### I. Host control interface (USB vendor control transfers)
| Field | Value | Description |
| --- | --- | --- |
| bmRequestType | 0xC0 / 0x40 | Control transfer direction: 0xC0 = device→host (read), 0x40 = host→device (write), vendor type |
| bRequest | 0x05 | Realtek register access request code (both GET/SET_REGS are 0x05) |
| wValue | Register address | 16-bit OCP register address, must be 4-byte aligned |
| wIndex high byte | MCU_TYPE | 0x0100 = PLA (Ethernet domain), 0x0000 = USB domain — selects target address space |
| wIndex low byte | byte_en | Byte enable mask selecting valid bytes for this access |
| Data stage | data buffer | Read/write data; single-chunk limit: 64 bytes read, 512 bytes write |
| BYTE_EN_DWORD | 0xFF | Whole 32 bits (all 4 bytes enabled) |
| BYTE_EN_WORD | 0x33 | Two 16-bit words enabled |
| BYTE_EN_BYTE | 0x11 | Single-byte enable |
| BYTE_EN_SIX_BYTES | 0x3F | 6 bytes (MAC address access) |
| MCU_TYPE_PLA | 0x0100 | PLA / Ethernet OCP slave address space |
| MCU_TYPE_USB | 0x0000 | USB OCP slave address space |

#### USB endpoints
| Endpoint | Type | Direction | Purpose |
| --- | --- | --- | --- |
| EP0 | Control | Bidirectional | Enumeration + OCP register read/write |
| EP1 | Bulk-IN | Device → Host | Ethernet receive, max packet 1024 bytes |
| EP2 | Bulk-OUT | Host → Device | Ethernet transmit |
| EP3 | Interrupt-IN | Device → Host | Status: link/ALDPS/EEE/speed/duplex/flow control |

### II. Detailed OCP register tables (grouped by function)

#### G1 Boot and out-of-band (OOB) handshake (4 items)
| Address | domain | register | width | Attribute | Function description | Bit-field definition |
| --- | --- | --- | --- | --- | --- | --- |
| 0xD38A | PLA (Ethernet) | PLA_SUSPEND_FLAG | — | Private | Suspend flag. LINK_CHG_EVENT = link change event. | LINK_CHG_EVENT = BIT(0) |
| 0xD38C | PLA (Ethernet) | PLA_INDICATE_FALG | — | Private | Status indication flags. UPCOMING_RUNTIME_D3 = about to enter D3; PREBOOT_OPTION = pre-boot option. | UPCOMING_RUNTIME_D3 = BIT(0)<br>PREBOOT_OPTION = BIT(1) |
| 0xE004 | PLA (Ethernet) | PLA_BOOT_CTRL | word | Public | start control.AUTOLOAD_DONE indicate on-chip firmware/configuration autoload complete. | AUTOLOAD_DONE = 0x0002 |
| 0xE84F | PLA (Ethernet) | PLA_OOB_CTRL | byte | Private | Out-of-band control. NOW_IS_OOB = currently out-of-band; LINK_LIST_READY = link list ready; DIS_MCU_CLROOB; TX/RXFIFO_EMPTY = empty flags. | NOW_IS_OOB = 0x80<br>TXFIFO_EMPTY = 0x20<br>RXFIFO_EMPTY = 0x10<br>LINK_LIST_READY = 0x02<br>DIS_MCU_CLROOB = 0x01<br>FIFO_EMPTY = (TXFIFO_EMPTY / RXFIFO_EMPTY) |

#### G2 MAC core registers (20 items)
| Address | domain | register | width | Attribute | Function description | Bit-field definition |
| --- | --- | --- | --- | --- | --- | --- |
| 0xC000 | PLA (Ethernet) | PLA_IDR | — | Public | Individual/MAC address register (6 bytes); currently active MAC address, read/write. | — |
| 0xC010 | PLA (Ethernet) | PLA_RCR | dword | Public | Receive configuration register. AAP = accept all physical addresses; APM = physical multicast; AM = multicast; AB = broadcast; SLOT_EN = enable slot. | RCR_AAP = 0x00000001<br>RCR_APM = 0x00000002<br>RCR_AM = 0x00000004<br>RCR_AB = 0x00000008<br>RCR_ACPT_ALL = (RCR_AAP / RCR_APM / RCR_AM / RCR_AB)<br>SLOT_EN = BIT(11) |
| 0xC012 | PLA (Ethernet) | PLA_RCR1 | — | Private | Receive configuration extension 1. INNER_VLAN/OUTER_VLAN control inner/outer VLAN filtering. | OUTER_VLAN = BIT(7)<br>INNER_VLAN = BIT(6) |
| 0xC016 | PLA (Ethernet) | PLA_RMS | word | Public | Receive maximum frame size (Rx Max Size), limits maximum bytes per frame. | — |
| 0xC0B0 | PLA (Ethernet) | PLA_DMY_REG0 | — | Private | Dummy/function register 0. ECM_ALDPS controls auto link-down power saving in ECM mode. | ECM_ALDPS = 0x0002 |
| 0xC0B4 | PLA (Ethernet) | PLA_FMC | — | Private | multicast filtering control.FCR_MCU_EN enable multicast filtering/MCU control. | FMC_FCR_MCU_EN = 0x0001 |
| 0xCD00 | PLA (Ethernet) | PLA_MAR | — | Public | Multicast address hash table register bank; filters multicast addresses by CRC hash. | — |
| 0xD000 | PLA (Ethernet) | PLA_BACKUP | — | Public | Factory-default MAC backup register; stores the hardware default address auto-loaded from OTP/EEPROM, from which IDR can be restored if lost. | — |
| 0xE800 | PLA (Ethernet) | PLA_RSTTALLY | — | Private | statistics counter reset.TALLY_RESET clear to zero tally. | TALLY_RESET = 0x0001 |
| 0xE813 | PLA (Ethernet) | PLA_CR | byte | Public | command register.CR_RST reset; CR_RE receive enable; CR_TE transmit enable. | CR_RST = 0x10<br>CR_RE = 0x08<br>CR_TE = 0x04 |
| 0xE81C | PLA (Ethernet) | PLA_CRWECR | byte | Private | configuration write enable/CR write control.CRWECR_CONFIG allow configuration; CRWECR_NORAML normal mode. | CRWECR_NORAML = 0x00<br>CRWECR_CONFIG = 0xc0 |
| 0xE81E | PLA (Ethernet) | PLA_CONFIG12 | — | Private | MAC configuration registers 1/2 (basic settings such as speed, duplex, link). | — |
| 0xE820 | PLA (Ethernet) | PLA_CONFIG34 | word | Private | MAC configuration register 3/4.LINK_ON_WAKE_EN/LINK_OFF_WAKE_EN link up down wake enable. | LINK_ON_WAKE_EN = 0x0010<br>LINK_OFF_WAKE_EN = 0x0008 |
| 0xE822 | PLA (Ethernet) | PLA_CONFIG5 | word | Private | MAC configuration register 5. BWF/MWF/UWF_EN = broadcast/multicast/unicast wake frames; SPI_EN = enable SPI; LAN_WAKE_EN = LAN wake enable. | BWF_EN = 0x0040<br>MWF_EN = 0x0020<br>UWF_EN = 0x0010<br>SPI_EN = BIT(3)<br>LAN_WAKE_EN = 0x0002 |
| 0xE854 | PLA (Ethernet) | PLA_CPCR | — | Private | C+ command register. FLOW_CTRL_EN = enable flow control; CPCR_RX_VLAN = RX VLAN processing. | FLOW_CTRL_EN = BIT(0)<br>CPCR_RX_VLAN = 0x0040 |
| 0xE858 | PLA (Ethernet) | PLA_MISC_0 | — | Private | MAC miscellaneous control 0. | — |
| 0xE85A | PLA (Ethernet) | PLA_MISC_1 | — | Private | MAC miscellaneous control 1.RXDY_GATED_EN enable RX ready clock gating. | RXDY_GATED_EN = 0x0008 |
| 0xE890 | PLA (Ethernet) | PLA_TALLYCNT | — | Private | Network statistics counter bank (TX/RX OK, errors, broadcast, multicast, etc.). | — |
| 0xE90A | PLA (Ethernet) | PLA_CONFIG6 | — | Private | MAC configuration register 6.LANWAKE_CLR_EN control wake clear. | LANWAKE_CLR_EN = BIT(0) |
| 0xE952 | PLA (Ethernet) | PLA_USB_CFG | — | Private | MAC/USB configuration. EN_G_LIP/EN_XG_LIP enable 5G/10G Low Power Idle (LIP). | EN_XG_LIP = BIT(1)<br>EN_G_LIP = BIT(2) |

#### G3 TX/RX FIFO control (11 items)
| Address | domain | register | width | Attribute | Function description | Bit-field definition |
| --- | --- | --- | --- | --- | --- | --- |
| 0xC0A0 | PLA (Ethernet) | PLA_RXFIFO_CTRL0 | byte/dword | Private | RX FIFO control 0; sets threshold 1 (NORMAL and OOB thresholds). | RXFIFO_THR1_NORMAL = 0x00080002<br>RXFIFO_THR1_OOB = 0x01800003 |
| 0xC0A2 | PLA (Ethernet) | PLA_RXFIFO_FULL | byte/word | Private | receive FIFO full threshold, RXFIFO_FULL_MASK set full watermark. | RXFIFO_FULL_MASK = 0xfff |
| 0xC0A4 | PLA (Ethernet) | PLA_RXFIFO_CTRL1 | dword/word | Private | receive FIFO control 1, threshold 2(FULL/HIGH/OOB/NORMAL). | RXFIFO_THR2_FULL = 0x00000060<br>RXFIFO_THR2_HIGH = 0x00000038<br>RXFIFO_THR2_OOB = 0x0000004a<br>RXFIFO_THR2_NORMAL = 0x00a0 |
| 0xC0A6 | PLA (Ethernet) | PLA_RX_FIFO_FULL | word | Private | receive FIFO full status/threshold register. | — |
| 0xC0A8 | PLA (Ethernet) | PLA_RXFIFO_CTRL2 | dword/word | Private | RX FIFO control 2; threshold 3 (multiple watermark levels). | RXFIFO_THR3_FULL = 0x00000078<br>RXFIFO_THR3_HIGH = 0x00000048<br>RXFIFO_THR3_OOB = 0x0000005a<br>RXFIFO_THR3_NORMAL = 0x0110 |
| 0xC0AA | PLA (Ethernet) | PLA_RX_FIFO_EMPTY | word | Private | receive FIFO empty threshold/status register. | — |
| 0xE610 | PLA (Ethernet) | PLA_TCR0 | word | Public | transmit configuration register 0.TCR0_TX_EMPTY transmit empty; TCR0_AUTO_FIFO auto FIFO management. | TCR0_TX_EMPTY = 0x0800<br>TCR0_AUTO_FIFO = 0x0080 |
| 0xE612 | PLA (Ethernet) | PLA_TCR1 | — | Private | TX configuration register 1. VERSION_MASK extracts version; IFG_MASK sets interpacket gap (96/144 ns). | VERSION_MASK = 0x7cf0<br>IFG_MASK = (BIT(3) / BIT(9) / BIT(8))<br>IFG_144NS = BIT(9)<br>IFG_96NS = (BIT(9) / BIT(8)) |
| 0xE615 | PLA (Ethernet) | PLA_MTPS | byte | Private | TX multi-packet / medium selection. MTPS_JUMBO/DEFAULT set jumbo and default FIFO packet thresholds. | MTPS_JUMBO = (12 * 1024 / 64)<br>MTPS_DEFAULT = (6 * 1024 / 64) |
| 0xE618 | PLA (Ethernet) | PLA_TXFIFO_CTRL | dword/word | Private | TX FIFO control; sets TX thresholds (NORMAL/NORMAL2). | TXFIFO_THR_NORMAL = 0x00400008<br>TXFIFO_THR_NORMAL2 = 0x01000008 |
| 0xE61A | PLA (Ethernet) | PLA_TXFIFO_FULL | word | Private | transmit FIFO full threshold/status register. | — |

#### G4 PHY access and status (MDIO / indirect / tgphy) (27 items)
| Address | domain | register | width | Attribute | Function description | Bit-field definition |
| --- | --- | --- | --- | --- | --- | --- |
| 0xA400 | SRAM/indirect | OCP_BASE_MII | — | Private | OCP mapping base address (0xA400) of the standard MII/MDIO register bank. Clause 22 registers are accessed at reg*2 offsets. | — |
| 0xA420 | SRAM/indirect | OCP_PHY_STATUS | — | Private | PHY global state machine. PHY_STAT_MASK extracts state: EXT_INIT (extended init), LAN_ON (link normal), PWRDN (power down), etc. | PHY_STAT_MASK = 0x0007<br>PHY_STAT_EXT_INIT = 2<br>PHY_STAT_LAN_ON = 3<br>PHY_STAT_PWRDN = 5 |
| 0xA424 | SRAM/indirect | OCP_INTR_EN | — | Private | PHY interrupt enable.INTR_SPEED_FORCE force speed related interrupt. | INTR_SPEED_FORCE = BIT(3) |
| 0xA42C | SRAM/indirect | OCP_NCTL_CFG | — | Private | NIC/analog control configuration. PGA_RETURN_EN enables the programmable-gain-amplifier return path. | PGA_RETURN_EN = BIT(1) |
| 0xA436 | SRAM/indirect | OCP_SRAM_ADDR | — | Private | PHY SRAM indirect access address register. | — |
| 0xA438 | SRAM/indirect | OCP_SRAM_DATA | — | Private | PHY SRAM indirect access data register, works with addr read/write PHY internal SRAM. | — |
| 0xA5D4 | SRAM/indirect | OCP_10GBT_CTRL | — | Private | Multi-rate / 10GBASE-T control. RTL_ADV2_5G_F_R advertises 2.5G capability. | RTL_ADV2_5G_F_R = BIT(5) |
| 0xA5D6 | SRAM/indirect | OCP_10GBT_STAT | — | Private | Multi-rate / 10GBASE-T status register. | — |
| 0xA708 | SRAM/indirect | OCP_PHY_STATE | — | Private | PHY status.TXDIS_STATE transmit disable status; ABD_STATE analog/bias status. | TXDIS_STATE = 0x01<br>ABD_STATE = 0x02 |
| 0xB800 | SRAM/indirect | OCP_PHY_PATCH_STAT | — | Private | PHY patch status.PATCH_READY indicates ramcode patch ready. | PATCH_READY = BIT(6) |
| 0xB820 | SRAM/indirect | OCP_PHY_PATCH_CMD | — | Private | PHY patch command.PATCH_REQUEST request load/execute ramcode. | PATCH_REQUEST = BIT(4) |
| 0xB82E | SRAM/indirect | OCP_PHY_LOCK | — | Private | PHY patch lock.PATCH_LOCK lock patch loading status. | PATCH_LOCK = BIT(0) |
| 0xB87C | SRAM/indirect | OCP_SRAM2_ADDR | — | Private | Second group PHY SRAM indirect access address. | — |
| 0xB87E | SRAM/indirect | OCP_SRAM2_DATA | — | Private | Second group PHY SRAM indirect access data. | — |
| 0xD284 | USB | USB_GPHY_CTRL | word | Private | GPHY control. GPHY_PATCH_DONE = patch done; BYPASS_FLASH = bypass Flash; BACKUP_RESTRORE = restore from backup. | GPHY_PATCH_DONE = BIT(2)<br>BYPASS_FLASH = BIT(5)<br>BACKUP_RESTRORE = BIT(6) |
| 0xD398 | PLA (Ethernet) | PLA_EXTRA_STATUS | word | Private | extra status.CUR_LINK_OK link normal; LINK_CHANGE_FLAG link change; U3P3_CHECK_EN; POLL_LINK_CHG. | CUR_LINK_OK = BIT(15)<br>U3P3_CHECK_EN = BIT(7)<br>LINK_CHANGE_FLAG = BIT(8)<br>POLL_LINK_CHG = BIT(0) |
| 0xD3AE | PLA (Ethernet) | PLA_GPHY_CTRL | word | Private | GPHY control. GPHY_FLASH indicates external SPI Flash is present. | GPHY_FLASH = BIT(1) |
| 0xD630 | USB | USB_TGPHY_ADDR | word | Private | 2.5G/high speed PHY(tgphy) indirect access address. | — |
| 0xD632 | USB | USB_TGPHY_DATA | word | Private | tgphy indirect access data. | — |
| 0xD634 | USB | USB_TGPHY_CMD | word | Private | tgphy access command.TGPHY_CMD_BUSY/WR busy and write control. | TGPHY_CMD_BUSY = BIT(0)<br>TGPHY_CMD_WR = BIT(1) |
| 0xDC48 | PLA (Ethernet) | PLA_PKG_DET | — | Private | Package detection. PKG_MASK extracts package ID (e.g. distinguishing QFN68/QFN100). | PKG_MASK = 0x1e |
| 0xDC6A | PLA (Ethernet) | PLA_POL_GPIO_CTRL | word | Private | GPIO/PHY patch control. POL_GPHY_PATCH triggers PHY patch; DACK_DET_EN = acknowledge detection. | DACK_DET_EN = BIT(15)<br>POL_GPHY_PATCH = BIT(4) |
| 0xDE00 | PLA (Ethernet) | PLA_PHYAR | — | Public | PHY access register (MDIO); writing PHYAR_FLAG triggers Clause 22 register read/write on the internal PHY. | PHYAR_FLAG = 0x80000000 |
| 0xE022 | PLA (Ethernet) | PLA_GPHY_INTR_IMR | word | Private | GPHY interrupt mask.GPHY_STS_MSK status mask; SPEED_DOWN_MSK downshift; SPDWN_RXDV_MSK/SPDWN_LINKCHG_MSK RX ready and link change mask. | GPHY_STS_MSK = 0x0001<br>SPEED_DOWN_MSK = 0x0002<br>SPDWN_RXDV_MSK = 0x0004<br>SPDWN_LINKCHG_MSK = 0x0008 |
| 0xE86C | PLA (Ethernet) | PLA_OCP_GPHY_BASE | word | Private | Page base selection for indirect access to GPHY private registers; works with the 0xB000 window to access vendor PHY extension registers. | — |
| 0xE8DE | PLA (Ethernet) | PLA_SFF_STS_7 | — | Private | Special function status. RE_INIT_LL = re-initialise link; MCU_BORW_EN = MCU buffer/read-write enable. | RE_INIT_LL = 0x8000<br>MCU_BORW_EN = 0x4000 |
| 0xE908 | PLA (Ethernet) | PLA_PHYSTATUS | word | Public | PHY status register reflecting link, speed, duplex, TX/RX status, etc. | — |

#### G5 Power, clock and power domains (14 items)
| Address | domain | register | width | Attribute | Function description | Bit-field definition |
| --- | --- | --- | --- | --- | --- | --- |
| 0xA430 | SRAM/indirect | OCP_POWER_CFG | — | Private | PHY power configuration. EN_ALDPS enables ALDPS; EN_10M_PLLOFF allows PLL off at 10M; EEE_CLKDIV_EN enables EEE clock divider. | EEE_CLKDIV_EN = 0x8000<br>EN_ALDPS = 0x0004<br>EN_10M_PLLOFF = 0x0001 |
| 0xA442 | SRAM/indirect | OCP_DOWN_SPEED | — | Private | Downshift / clock configuration. EN_EEE_* control EEE at each speed; EN_10M_CLKDIV enables 10M clock divider; EN_10M_BGOFF turns off the 10M bandgap to save power. | EN_EEE_CMODE = BIT(14)<br>EN_EEE_1000 = BIT(13)<br>EN_EEE_100 = BIT(12)<br>EN_10M_CLKDIV = BIT(11)<br>EN_10M_BGOFF = 0x0080 |
| 0xC416 | SRAM/indirect | OCP_SYSCLK_CFG | — | Private | System clock configuration; controls system clock divider/gating. | — |
| 0xD800 | USB | USB_UPS_CTRL | — | Private | USB power saving (UPS) control. POWER_CUT enables power cut. | POWER_CUT = 0x0100 |
| 0xD80A | USB | USB_POWER_CUT | — | Private | Power-cut control. PWR_EN = power enable; PHASE2_EN = second phase; UPS_EN/USP_PREWAKE = power saving and pre-wake. | PWR_EN = 0x0001<br>PHASE2_EN = 0x0008<br>UPS_EN = BIT(4)<br>USP_PREWAKE = BIT(5) |
| 0xD81A | USB | USB_MISC_0 | word | Private | Miscellaneous 0. PCUT_STATUS = power-cut status; AD_MASK = analog/power-down mask. | PCUT_STATUS = 0x0001<br>AD_MASK = 0xfee0 |
| 0xD81F | USB | USB_MISC_1 | byte | Private | Miscellaneous 1. BD_MASK/BND_MASK/BL_MASK = various power-down / bonding / blanking masks. | BD_MASK = BIT(0)<br>BND_MASK = BIT(2)<br>BL_MASK = BIT(3) |
| 0xD842 | USB | USB_UPS_CFG | word | Private | UPS configuration. SAW_CNT_1MS_MASK = 1 ms count; MID_REVERSE = MDI reversal control. | SAW_CNT_1MS_MASK = 0x0fff<br>MID_REVERSE = BIT(5) |
| 0xD848 | USB | USB_UPS_FLAGS | dword | Private | UPS flag bank enabling in one place: tuning, clock divider, ALDPS, per-speed EEE, Green, flow control, etc. (19 flag bits). | UPS_FLAGS_R_TUNE = BIT(0)<br>UPS_FLAGS_EN_10M_CKDIV = BIT(1)<br>UPS_FLAGS_250M_CKDIV = BIT(2)<br>UPS_FLAGS_EN_ALDPS = BIT(3)<br>UPS_FLAGS_CTAP_SHORT_DIS = BIT(4)<br>UPS_FLAGS_EN_100M_EEE = BIT(9)<br>UPS_FLAGS_EN_1000M_EEE = BIT(10)<br>UPS_FLAGS_EN_2500M_EEE = BIT(11)<br>UPS_FLAGS_EN_5000M_EEE = BIT(12)<br>UPS_FLAGS_EN_10G_EEE = BIT(13)<br>UPS_FLAGS_SPEED_MASK = (0xf << 16)<br>UPS_FLAGS_EN_EEE = BIT(20)<br>UPS_FLAGS_EN_500M_EEE = BIT(21)<br>UPS_FLAGS_EN_EEE_CKDIV = BIT(22)<br>UPS_FLAGS_EEE_PLLOFF_100 = BIT(23)<br>UPS_FLAGS_EEE_PLLOFF_GIGA = BIT(24)<br>UPS_FLAGS_EEE_CMOD_LV_EN = BIT(25)<br>UPS_FLAGS_EN_GREEN = BIT(26)<br>UPS_FLAGS_EN_FLOW_CTR = BIT(27) |
| 0xE0C0 | PLA (Ethernet) | PLA_MAC_PWR_CTRL | word | Private | MAC power control 1.D3_CLK_GATED_EN D3 clock gating; MCU_CLK_RATIO set MCU clock ratio; ALDPS_SPDWN_RATIO power saving downshift ratio. | D3_CLK_GATED_EN = 0x00004000<br>MCU_CLK_RATIO = 0x07010f07<br>MCU_CLK_RATIO_MASK = 0x0f0f0f0f<br>ALDPS_SPDWN_RATIO = 0x0f87 |
| 0xE0CA | PLA (Ethernet) | PLA_MAC_PWR_CTRL2 | — | Private | MAC power control 2.MAC_CLK_SPDWN_EN MAC clock downshift; EEE_SPDWN_RATIO EEE downshift ratio. | EEE_SPDWN_RATIO = 0x8007<br>MAC_CLK_SPDWN_EN = BIT(15)<br>EEE_SPDWN_RATIO_MASK = 0xff |
| 0xE0CC | PLA (Ethernet) | PLA_MAC_PWR_CTRL3 | — | Private | MAC power control 3. Per-event clock slow-down enables: L1/U1U2/SUSPEND/PKT_AVAIL/MCU. | PLA_MCU_SPDWN_EN = BIT(14)<br>PKT_AVAIL_SPDWN_EN = 0x0100<br>SUSPEND_SPDWN_EN = 0x0004<br>U1U2_SPDWN_EN = 0x0002<br>L1_SPDWN_EN = 0x0001 |
| 0xE0CE | PLA (Ethernet) | PLA_MAC_PWR_CTRL4 | — | Private | MAC power control 4. Multi-level clock/power slow-down: EEE, TP1000/500/100, IDLE, RXDV, PWRSAVE, TX10M idle. | PWRSAVE_SPDWN_EN = 0x1000<br>RXDV_SPDWN_EN = 0x0800<br>TX10MIDLE_EN = 0x0100<br>IDLE_SPDWN_EN = BIT(6)<br>TP100_SPDWN_EN = 0x0020<br>TP500_SPDWN_EN = 0x0010<br>TP1000_SPDWN_EN = 0x0008<br>EEE_SPDWN_EN = 0x0001 |
| 0xE84C | PLA (Ethernet) | PLA_PHY_PWR | — | Private | PHY power control. TX_10M_IDLE_EN = 10M idle power saving; PFM_PWM_SWITCH = power mode switch; TEST_IO_OFF = test shutoff. | TX_10M_IDLE_EN = 0x0080<br>PFM_PWM_SWITCH = 0x0040<br>TEST_IO_OFF = BIT(4) |

#### G6 USB link low power (LPM) and watchdogs (10 items)
| Address | domain | register | width | Attribute | Function description | Bit-field definition |
| --- | --- | --- | --- | --- | --- | --- |
| 0xB45E | USB | USB_L1_CTRL | — | Private | USB2.0 L1 link power management control. | — |
| 0xCFD8 | USB | USB_LPM_CONFIG | — | Private | USB link power configuration.LPM_U1U2_EN enable U1/U2 low power. | LPM_U1U2_EN = BIT(0) |
| 0xCFFF | USB | USB_MISC_2 | — | Private | miscellaneous 2.UPS_NO_UPS disable UPS; UPS_FORCE_PWR_DOWN force power down. | UPS_NO_UPS = BIT(7)<br>UPS_FORCE_PWR_DOWN = BIT(0) |
| 0xD32A | USB | USB_SPEED_OPTION | word | Private | Speed / power-down options. RG_PWRDN_EN enables power down; ALL_SPEED_OFF turns off all speeds. | RG_PWRDN_EN = BIT(8)<br>ALL_SPEED_OFF = BIT(9) |
| 0xD41A | USB | USB_LPM_CTRL | byte | Private | USB LPM control. LPM_TIMER selects 500 us/1 ms/500 ms timing; FIFO_EMPTY_1FB; ROK_EXIT_LPM exits as soon as RX ready. | FIFO_EMPTY_1FB = 0x30<br>LPM_TIMER_MASK = 0x0c<br>LPM_TIMER_500MS = 0x04<br>LPM_TIMER_1MS = 0x08<br>LPM_TIMER_500US = 0x0c<br>ROK_EXIT_LPM = 0x02 |
| 0xD432 | USB | USB_PM_CTRL_STATUS | — | Private | power management control/status.RESUME_INDICATE resume indicate. | RESUME_INDICATE = 0x0001 |
| 0xD4DA | USB | USB_U1U2_TIMER | word | Private | U1/U2 low power timer. | — |
| 0xE404 | USB | USB_WDT1_CTRL | byte | Private | Watchdog timer 1 control. WTD1_EN enables it, used for link/suspend timeout monitoring. | WTD1_EN = BIT(0) |
| 0xE428 | PLA (Ethernet) | PLA_WDT6_CTRL | word | Private | Watchdog timer 6 control. WDT6_SET_MODE sets operating mode. | WDT6_SET_MODE = 0x0010 |
| 0xE43C | USB | USB_WDT11_CTRL | — | Private | Watchdog timer 11 control. TIMER11_EN enables it. | TIMER11_EN = 0x0001 |

#### G7 Wake-up / WOL / remote wake (7 items)
| Address | domain | register | width | Attribute | Function description | Bit-field definition |
| --- | --- | --- | --- | --- | --- | --- |
| 0xC0B6 | PLA (Ethernet) | PLA_CFG_WOL | word | Public | WOL configuration.MAGIC_EN enable Magic Packet wake. | MAGIC_EN = 0x0001 |
| 0xC0BC | PLA (Ethernet) | PLA_TEREDO_CFG | byte | Private | Teredo tunnelling configuration. TEREDO_SEL = select; WAKE_MASK/RS_EVENT_MASK = wake and event; OOB_TEREDO_EN = out-of-band enable. | TEREDO_SEL = 0x8000<br>TEREDO_WAKE_MASK = 0x7f00<br>TEREDO_RS_EVENT_MASK = 0x00fe<br>OOB_TEREDO_EN = 0x0001 |
| 0xC0C4 | PLA (Ethernet) | PLA_TEREDO_WAKE_BASE | word | Private | Teredo wake base address register. | — |
| 0xD2CC | PLA (Ethernet) | PLA_TEREDO_TIMER | dword | Private | Teredo timer. | — |
| 0xD2E8 | PLA (Ethernet) | PLA_REALWOW_TIMER | word | Private | RealWoW remote wake timer (NAT traversal keep-alive / wake). | — |
| 0xE007 | PLA (Ethernet) | PLA_LWAKE_CTRL_REG | — | Private | LAN wake pin control.LANWAKE_PIN configuration LANWAKEB output. | LANWAKE_PIN = BIT(7) |
| 0xE080 | PLA (Ethernet) | PLA_EEEP_CR | — | Private | EEPROM/wake control.EEEP_CR_EEEP_TX transmit related EEPROM control. | EEEP_CR_EEEP_TX = 0x0002 |

#### G8 EEE (Energy-Efficient Ethernet) (12 items)
| Address | domain | register | width | Attribute | Function description | Bit-field definition |
| --- | --- | --- | --- | --- | --- | --- |
| 0xA41A | SRAM/indirect | OCP_EEE_AR | — | Private | EEE indirect access register.FUN_ADDR select address, FUN_DATA select data window, used for EEE sub- register indirect read/write. | FUN_ADDR = 0x0000<br>FUN_DATA = 0x4000 |
| 0xA41C | SRAM/indirect | OCP_EEE_DATA | — | Private | EEE indirect access data register, works with OCP_EEE_AR read/write EEE parameters. | — |
| 0xA432 | SRAM/indirect | OCP_EEE_CFG | — | Private | EEE configuration. EEE10_EN enables 10M EEE; CTAP_SHORT_EN enables cable-tap/short-reach detection. | CTAP_SHORT_EN = 0x0040<br>EEE10_EN = 0x0010 |
| 0xA5C4 | SRAM/indirect | OCP_EEE_ABLE | — | Private | Local EEE capability register (supported speed capabilities). | — |
| 0xA5D0 | SRAM/indirect | OCP_EEE_ADV | — | Private | EEE advertise (advertise) register, auto-negotiation advertise EEE capability. | — |
| 0xA5D2 | SRAM/indirect | OCP_EEE_LPABLE | — | Private | link partner EEE capability (link partner ability) register. | — |
| 0xA6D0 | SRAM/indirect | OCP_EEE_LPABLE2 | — | Private | Second group link-partner EEE capabilities (high-speed page). | — |
| 0xA6D4 | SRAM/indirect | OCP_EEE_ADV2 | — | Private | Second group EEE advertisement (high-speed page). | — |
| 0xA6EC | SRAM/indirect | OCP_EEE_ABLE2 | — | Private | Second group local EEE capabilities (high-speed page). | — |
| 0xE040 | PLA (Ethernet) | PLA_EEE_CR | — | Public | EEE control.EEE_RX_EN/EEE_TX_EN enable receive/transmit power saving. | EEE_RX_EN = 0x0001<br>EEE_TX_EN = 0x0002 |
| 0xE04C | PLA (Ethernet) | PLA_EEE_TXTWSYS | word | Private | EEE TWSI / system transmit timer. | — |
| 0xE058 | PLA (Ethernet) | PLA_EEE_TXTWSYS_2P5G | word | Private | 2.5G speed EEE transmit timer. | — |

#### G9 USB/analog PHY, AFE and ADC (14 items)
| Address | domain | register | width | Attribute | Function description | Bit-field definition |
| --- | --- | --- | --- | --- | --- | --- |
| 0xB41E | USB | USB_USB2PHY | — | Private | USB 2.0 PHY control. USB2PHY_SUSPEND suspends the PHY; USB2PHY_L1 enters L1 low power. | USB2PHY_SUSPEND = 0x0001<br>USB2PHY_L1 = 0x0002 |
| 0xB426 | USB | USB_SSPHYLINK1 | — | Private | SuperSpeed PHY link control 1. DELAY_PHY_PWR_CHG delays PHY power switching for stability. | DELAY_PHY_PWR_CHG = BIT(1) |
| 0xB428 | USB | USB_SSPHYLINK2 | word | Private | SuperSpeed PHY link control 2. pwd_dn_scale_mask sets power-down ratio parameter. | pwd_dn_scale_mask = 0x3ffe |
| 0xB460 | USB | USB_U2P3_CTRL | — | Private | USB2-PHY3/U2P3 power control. U2P3_ENABLE enables this power domain; RX_DETECT8 = receiver detection. | U2P3_ENABLE = 0x0001<br>RX_DETECT8 = BIT(3) |
| 0xB808 | USB | USB_DEV_STAT | — | Public | USB device connection status. STAT_SPEED_MASK extracts current USB speed: HIGH, FULL, etc. | STAT_SPEED_MASK = 0x0006<br>STAT_SPEED_HIGH = 0x0000<br>STAT_SPEED_FULL = 0x0002 |
| 0xBC06 | SRAM/indirect | OCP_ADC_CFG | — | Private | ADC analog front-end configuration. ADC_EN enables ADC; CKADSEL_L = clock/ADC select; EN_EMI_L reduces EMI. | CKADSEL_L = 0x0100<br>ADC_EN = 0x0080<br>EN_EMI_L = 0x0040 |
| 0xBCFC | SRAM/indirect | OCP_ADC_IOFFSET | — | Private | ADC current bias offset calibration register. | — |
| 0xD388 | PLA (Ethernet) | PLA_UPHY_TIMER | word | Private | USB PHY timer. | — |
| 0xD406 | USB | USB_USB_CTRL | — | Private | USB control. CDC_ECM_EN enables ECM; RX_AGG_DISABLE disables aggregation; RX_ZERO_EN; RX_HDR32_EN 32-bit header; RX_END_TRANSFER_EN end transfer. | CDC_ECM_EN = BIT(3)<br>RX_AGG_DISABLE = 0x0010<br>RX_ZERO_EN = 0x0080<br>RX_HDR32_EN = BIT(10)<br>RX_END_TRANSFER_EN = BIT(11) |
| 0xD408 | USB | USB_PHY_CTRL | — | Private | USB PHY control register. | — |
| 0xD480 | USB | USB_UPHY3_MDCMDIO | dword | Private | USB PHY3 MDCMDIO interface control. | — |
| 0xD490 | USB | USB_TOLERANCE | — | Private | Electrical tolerance / signal compensation configuration. | — |
| 0xD824 | USB | USB_AFE_CTRL2 | — | Private | Analog front-end control 2. SEN_VAL_MASK = sense value; SEN_VAL_NORMAL = normal detection; SEL_RXIDLE = select RX idle. | SEN_VAL_MASK = 0xf800<br>SEN_VAL_NORMAL = 0xa000<br>SEL_RXIDLE = 0x0100 |
| 0xD826 | USB | USB_UPHY_XTAL | — | Private | USB PHY / crystal control. OOBS_POLLING = out-of-band polling. | OOBS_POLLING = BIT(8) |

#### G10 Data aggregation / DMA / BMU (24 items)
| Address | domain | register | width | Attribute | Function description | Bit-field definition |
| --- | --- | --- | --- | --- | --- | --- |
| 0xB464 | USB | USB_CSR_DUMMY1 | — | Private | CSR test/function register 1. DYNAMIC_BURST enables dynamic burst transfers to improve bus efficiency. | DYNAMIC_BURST = 0x0001 |
| 0xB466 | USB | USB_CSR_DUMMY2 | — | Private | CSR test/Function register 2.EP4_FULL_FC enable endpoint full flow control. | EP4_FULL_FC = 0x0001 |
| 0xCBF8 | USB | USB_CONNECT_TIMER | word | Private | connection timer. | — |
| 0xCBFC | USB | USB_MSC_TIMER | word | Private | MSC (auto-install / mass storage) timer. | — |
| 0xCFC0 | USB | USB_BURST_SIZE | word | Private | Burst transfer size configuration. | — |
| 0xCFEE | USB | USB_ECM_OPTION | — | Private | ECM options. BYPASS_MAC_RESET bypasses MAC reset. | BYPASS_MAC_RESET = BIT(5) |
| 0xCFEF | USB | USB_CSTMR | byte | Private | Customer/timer register. FORCE_SUPER forces SuperSpeed. | FORCE_SUPER = BIT(0) |
| 0xD1A0 | PLA (Ethernet) | PLA_BDC_CR | — | Private | BDC / bulk control. ALDPS_PROXY_MODE = power-saving proxy mode. | ALDPS_PROXY_MODE = 0x0001 |
| 0xD26B | USB | USB_ECM_OP | — | Private | ECM operation.EN_ALL_SPEED enable all speed. | EN_ALL_SPEED = BIT(0) |
| 0xD340 | USB | USB_FC_TIMER | word | Private | Flow-control timer. CTRL_TIMER_EN enables timing, used for PAUSE/flow-control frame timing. | CTRL_TIMER_EN = BIT(15) |
| 0xD40A | USB | USB_TX_AGG | byte | Private | transmit aggregation control.TX_AGG_MAX_THRESHOLD aggregation maximum threshold. | TX_AGG_MAX_THRESHOLD = 0x03 |
| 0xD40C | USB | USB_RX_BUF_TH | dword | Private | Receive buffer thresholds; sets thresholds and B parameter by USB speed (SS/HS/slow). | RX_THR_SUPPER = 0x0c350180<br>RX_THR_HIGH = 0x7a120180<br>RX_THR_SLOW = 0xffff0180<br>RX_THR_B = 0x00010001 |
| 0xD428 | USB | USB_USB_TIMER | — | Private | USB timer. | — |
| 0xD42C | USB | USB_RX_EARLY_TIMEOUT | word | Private | RX early timeout / coalescing timer; sets wait time by speed. | COALESCE_SUPER = 85000U<br>COALESCE_HIGH = 250000U<br>COALESCE_SLOW = 524280U |
| 0xD42E | USB | USB_RX_EARLY_SIZE | word | Private | RX early size threshold. | — |
| 0xD432 | USB | USB_RX_EXTRA_AGGR_TMR | word | Private | extra receive aggregation timer. | — |
| 0xD434 | USB | USB_TX_DMA | dword | Private | TX DMA control. TEST_MODE_DISABLE exits test mode; TX_SIZE_ADJUST1 adjusts TX size. | TEST_MODE_DISABLE = 0x00000001<br>TX_SIZE_ADJUST1 = 0x00000100 |
| 0xD437 | USB | USB_UPT_RXDMA_OWN | byte | Private | USB RX DMA ownership. OWN_UPDATE/OWN_CLEAR update/clear ownership bits. | OWN_UPDATE = BIT(0)<br>OWN_CLEAR = BIT(1) |
| 0xD4B0 | USB | USB_BMU_RESET | — | Private | Buffer Management Unit reset. BMU_RESET_EP_IN/OUT reset input/output endpoints. | BMU_RESET_EP_IN = 0x01<br>BMU_RESET_EP_OUT = 0x02 |
| 0xD4B4 | USB | USB_BMU_CONFIG | — | Private | BMU configuration. ACT_ODMA activates output DMA. | ACT_ODMA = BIT(1) |
| 0xD4EE | USB | USB_RX_AGGR_NUM | — | Private | RX aggregation count. RX_AGGR_NUM_MASK = maximum number of aggregated frames. | RX_AGGR_NUM_MASK = 0x1ff |
| 0xD5D6 | USB | USB_ADV_ADDR | word | Private | advanced command address register. | — |
| 0xD5D8 | USB | USB_ADV_DATA | dword | Private | advanced command data register. | — |
| 0xD5DC | USB | USB_ADV_CMD | word | Private | advanced command.ADV_CMD_BUSY/WR busy and write; ADV_CMD_BMU/IP select BMU/IP target. | ADV_CMD_BUSY = BIT(0)<br>ADV_CMD_WR = BIT(1)<br>ADV_CMD_BMU = 0<br>ADV_CMD_IP = BIT(2) |

#### G11 Firmware version and control (9 items)
| Address | domain | register | width | Attribute | Function description | Bit-field definition |
| --- | --- | --- | --- | --- | --- | --- |
| 0x801E | SRAM/indirect | SRAM_GPHY_FW_VER | — | Private | Gigabit/2.5G PHY internal SRAM firmware (ramcode) version number; the driver checks this to decide whether a patch update needs to be downloaded. | — |
| 0xCD54 | USB | USB_OUTER_FW_VER | — | Private | external (outer) firmware version number. | — |
| 0xCFCA | USB | USB_FW_FIX_EN0 | — | Private | Firmware fix enable 0. FW_FIX_SUSPEND = suspend-related fix. | FW_FIX_SUSPEND = BIT(14) |
| 0xCFCC | USB | USB_FW_FIX_EN1 | — | Private | Firmware fix enable 1. FW_IP_RESET_EN = IP reset fix. | FW_IP_RESET_EN = BIT(9) |
| 0xCFD6 | USB | USB_FW_PLA_VER | byte/word | Private | PLA domain firmware version. | — |
| 0xCFD7 | USB | USB_FW_USB_VER | byte | Private | USB domain firmware version. | — |
| 0xD334 | USB | USB_FW_CTRL | — | Private | Firmware control. AUTO_SPEEDUP = automatic speedup; FLOW_CTRL_PATCH_OPT/2 = flow-control patch options. | FLOW_CTRL_PATCH_OPT = BIT(1)<br>AUTO_SPEEDUP = BIT(3)<br>FLOW_CTRL_PATCH_2 = BIT(8) |
| 0xD3CC | USB | USB_OUTSIDE_FW_VER | — | Private | external/external load firmware version. | — |
| 0xD4E8 | USB | USB_FW_TASK | — | Private | Firmware task control. FC_PATCH_TASK = flow-control patch task. | FC_PATCH_TASK = BIT(1) |

#### G12 eFuse (3 items)
| Address | domain | register | width | Attribute | Function description | Bit-field definition |
| --- | --- | --- | --- | --- | --- | --- |
| 0xCFDB | USB | USB_EFUSE | byte | Private | USB-side eFuse control. PASS_THRU_MASK = pass-through mask. | PASS_THRU_MASK = BIT(0) |
| 0xDD00 | PLA (Ethernet) | PLA_EFUSE_DATA | word | Private | eFuse data register. | — |
| 0xDD02 | PLA (Ethernet) | PLA_EFUSE_CMD | word | Private | eFuse command.EFUSE_READ_CMD read command; EFUSE_DATA_BIT16 16 bits. | EFUSE_READ_CMD = BIT(15)<br>EFUSE_DATA_BIT16 = BIT(7) |

#### G13 LED control (2 items)
| Address | domain | register | width | Attribute | Function description | Bit-field definition |
| --- | --- | --- | --- | --- | --- | --- |
| 0xDD90 | PLA (Ethernet) | PLA_LEDSEL | — | Public | LED selection register (0xDD90); configures link/activity/speed behaviour of each LED pin. | — |
| 0xDD92 | PLA (Ethernet) | PLA_LED_FEATURE | — | Private | LED Function/mode control, LED_MODE_MASK select LED mode. | LED_MODE_MASK = 0x0700 |

#### G14 Hidden debug: breakpoints / MACDBG (30 items)
| Address | domain | register | width | Attribute | Function description | Bit-field definition |
| --- | --- | --- | --- | --- | --- | --- |
| 0xD38C | PLA (Ethernet) | PLA_MACDBG_PRE | word | Hidden | MAC debug (pre). DEBUG_OE = debug output enable; DEBUG_LTSSM = select LTSSM debug signals. | DEBUG_OE = BIT(0)<br>DEBUG_LTSSM = 0x0082 |
| 0xD38E | PLA (Ethernet) | PLA_MACDBG_POST | word | Hidden | MAC debug (post), same as above, for observing the internal LTSSM state machine. | DEBUG_OE = BIT(0)<br>DEBUG_LTSSM = 0x0082 |
| 0xFC26 | PLA (Ethernet) | PLA_BP_BA | word | Hidden | 8051 breakpoint base address (Break Point Base); works with BP0~15 to set breakpoint addresses. | — |
| 0xFC28 | PLA (Ethernet) | PLA_BP_0 | word | Hidden | breakpoint 0 address register. | — |
| 0xFC2A | PLA (Ethernet) | PLA_BP_1 | word | Hidden | breakpoint 1 address register. | — |
| 0xFC2C | PLA (Ethernet) | PLA_BP_2 | word | Hidden | breakpoint 2 address register. | — |
| 0xFC2E | PLA (Ethernet) | PLA_BP_3 | word | Hidden | breakpoint 3 address register. | — |
| 0xFC30 | PLA (Ethernet) | PLA_BP_4 | word | Hidden | breakpoint 4 address register. | — |
| 0xFC32 | PLA (Ethernet) | PLA_BP_5 | word | Hidden | breakpoint 5 address register. | — |
| 0xFC34 | PLA (Ethernet) | PLA_BP_6 | word | Hidden | breakpoint 6 address register. | — |
| 0xFC36 | PLA (Ethernet) | PLA_BP_7 | word | Hidden | breakpoint 7 address register. | — |
| 0xFC38 | PLA (Ethernet) | PLA_BP_EN | byte/word | Hidden | Breakpoint enable register; turns on breakpoint matching. | — |
| 0xFC38 | PLA (Ethernet) | PLA_BP_8 | word | Hidden | breakpoint 8 address register. | — |
| 0xFC38 | USB | USB_BP_8 | word | Hidden | USB domain breakpoint 8. | — |
| 0xFC3A | PLA (Ethernet) | PLA_BP_9 | word | Hidden | breakpoint 9 address register. | — |
| 0xFC3A | USB | USB_BP_9 | word | Hidden | USB domain breakpoint 9. | — |
| 0xFC3C | PLA (Ethernet) | PLA_BP_10 | word | Hidden | breakpoint 10 address register. | — |
| 0xFC3C | USB | USB_BP_10 | word | Hidden | USB domain breakpoint 10. | — |
| 0xFC3E | PLA (Ethernet) | PLA_BP_11 | word | Hidden | breakpoint 11 address register. | — |
| 0xFC3E | USB | USB_BP_11 | word | Hidden | USB domain breakpoint 11. | — |
| 0xFC40 | PLA (Ethernet) | PLA_BP_12 | word | Hidden | breakpoint 12 address register. | — |
| 0xFC40 | USB | USB_BP_12 | word | Hidden | USB domain breakpoint 12. | — |
| 0xFC42 | PLA (Ethernet) | PLA_BP_13 | word | Hidden | breakpoint 13 address register. | — |
| 0xFC42 | USB | USB_BP_13 | word | Hidden | USB domain breakpoint 13. | — |
| 0xFC44 | PLA (Ethernet) | PLA_BP_14 | word | Hidden | breakpoint 14 address register. | — |
| 0xFC44 | USB | USB_BP_14 | word | Hidden | USB domain breakpoint 14. | — |
| 0xFC46 | PLA (Ethernet) | PLA_BP_15 | word | Hidden | breakpoint 15 address register. | — |
| 0xFC46 | USB | USB_BP_15 | word | Hidden | USB domain breakpoint 15. | — |
| 0xFC48 | PLA (Ethernet) | PLA_BP2_EN | word | Hidden | Second group breakpoint enable. | — |
| 0xFC48 | USB | USB_BP2_EN | word | Hidden | USB-domain second group breakpoint enable. | — |

#### G15 SRAM analog and Green Ethernet (5 items)
| Address | domain | register | width | Attribute | Function description | Bit-field definition |
| --- | --- | --- | --- | --- | --- | --- |
| 0x8011 | SRAM/indirect | SRAM_GREEN_CFG | — | Private | Green Ethernet configuration. GREEN_ETH_EN enables Green Ethernet; R_TUNE_EN enables TX amplitude/resistance auto-tuning to dynamically reduce power with cable length. | GREEN_ETH_EN = BIT(15)<br>R_TUNE_EN = BIT(11) |
| 0x8012 | SRAM/indirect | SRAM_LPF_CFG | — | Private | Low-power function (LPF) configuration. LPF_AUTO_TUNE enables low-pass filter / analog parameter auto-tuning. | LPF_AUTO_TUNE = 0x8000 |
| 0x8080 | SRAM/indirect | SRAM_10M_AMP1 | — | Private | 10M TX amplitude/bias configuration 1; GDAC_IB_UPALL adjusts Gigabit DAC pull-up bias current. | GDAC_IB_UPALL = 0x0008 |
| 0x8082 | SRAM/indirect | SRAM_10M_AMP2 | — | Private | 10M TX amplitude configuration 2; AMP_DN adjusts pull-down amplitude for waveform/EMI tuning. | AMP_DN = 0x0200 |
| 0x8084 | SRAM/indirect | SRAM_IMPEDANCE | — | Private | Driver impedance configuration; RX_DRIVING_MASK sets receive/driver impedance, affecting echo and matching. | RX_DRIVING_MASK = 0x6000 |

#### G16 Constants / special (non-registers) (3 items)
| Address | domain | register | width | Attribute | Function description | Bit-field definition |
| --- | --- | --- | --- | --- | --- | --- |
| 0xA387 | Other | DEVICE_ID_THINKPAD_USB_C_DOCK_GEN2 | — | Constant | Lenovo ThinkPad USB-C Dock Gen2 dock device identifier constant, used to recognise specific OEM docks; not a register. | — |
| 0xB82E | SRAM/indirect | SRAM_PHY_LOCK | — | Constant | In the driver this macro group bundles constants for PHY lock, TX/RX descriptor counts, buffer sizes, control request codes and byte enables; not a single register. | PHY_PATCH_LOCK = 0x0001<br>RTL8152_MAX_TX = 4<br>RTL8152_MAX_RX = 10<br>INTBUFSIZE = 2<br>RTL8152_RX_MAX_PENDING = 4096<br>RTL8152_RXFG_HEADSZ = 256<br>RTL8152_TXFG_HEADSZ = 256<br>INTR_LINK = 0x0004<br>RTL8152_REQT_READ = 0xc0<br>RTL8152_REQT_WRITE = 0x40<br>RTL8152_REQ_GET_REGS = 0x05<br>RTL8152_REQ_SET_REGS = 0x05<br>BYTE_EN_DWORD = 0xff<br>BYTE_EN_WORD = 0x33<br>BYTE_EN_BYTE = 0x11<br>BYTE_EN_SIX_BYTES = 0x3f<br>BYTE_EN_START_MASK = 0x0f<br>BYTE_EN_END_MASK = 0xf0<br>RTL8152_RMS = (VLAN_ETH_FRAME_LEN + ETH_FCS_LEN)<br>RTL8153_RMS = RTL8153_MAX_PACKET<br>RTL8152_TX_TIMEOUT = (5 * HZ)<br>RTL_MAX_SG_NUM = (MAX_SKB_FRAGS + 1) |
| 0xFFFE0000 | Other | RX_LEN_MASK_2 | — | Constant | Receive-length mask constant (32-bit) used to parse the frame-length field in RX descriptors; not an OCP register. | — |

### III. Internal PHY registers (cross-referenced with RTL8201/8211/8125B)

The internal PHY is an on-chip module at fixed MDIO address 32 with no standalone model number; its register layout shares lineage with standalone RTL8211 (Gigabit) / RTL8201 (Fast Ethernet), and tgphy at 2.5G+ shares lineage with RTL8125B. The host has three access channels:

| channel | access mechanism | range |
| --- | --- | --- |
| Standard MDIO (Clause 22) | OCP_BASE_MII=0xA400; PHY register `reg` maps to OCP address 0xA400+reg×2; via r8152_mdio_read/write | IEEE 802.3 standard registers 0x00~0x0F — generic, identical to RTL8201/8211 |
| GPHY vendor private (Gigabit / 100M) | Write high 4 bits of address to PLA_OCP_GPHY_BASE to select page, low 12 bits map to 0xB000 window; via r8152_phy_read/write | Realtek private registers 0xA4xx~0xB8xx, including PHY patch, EEE, ADC, SRAM, power |
| tgphy (2.5G/5G/10G) | USB_TGPHY_ADDR=0xD630 / DATA=0xD632 / CMD=0xD634 (BUSY=bit0, WR=bit1); via rtl_tgphy_access | 16-bit address indirect access, Clause 45 / MMD style, shares lineage with RTL8125B / RTL8153 10G PHY; used by r8156/57/59 |

#### 3.1 Standard Clause 22 MDIO register (0x00~0x0F)
| Reg | Name | OCP mapping | Attribute | Function | Bit fields |
| --- | --- | --- | --- | --- | --- |
| 0x00 | BMCR | 0xA400 | Public | Basic mode control register | RESET=0x8000 software reset; LOOPBACK=0x4000 loopback; SPEED_SEL_LSB=0x2000; AN_EN=0x1000 auto-negotiation enable; POWER_DOWN=0x0800; ISOLATE=0x0400; RESTART_AN=0x0200 restart AN; DUPLEX=0x0100 full duplex; COL_TEST=0x0080; SPEED_SEL_MSB=0x0040 |
| 0x01 | BMSR | 0xA402 | Public | Basic mode status register | 100BASE_T4=0x8000; 100TX_FDX=0x4000; 100TX_HDX=0x2000; 10T_FDX=0x1000; 10T_HDX=0x0800; EXTENDED_STATUS=0x0100; MF_PREAMBLE_SUPP=0x0040; AN_COMPLETE=0x0020; REMOTE_FAULT=0x0010; AN_ABLE=0x0008; LINK_STATUS=0x0004 (active low, read to clear); JABBER_DETECT=0x0002; EXTENDED_CAP=0x0001 |
| 0x02 | PHYID1 | 0xA404 | Public | PHY identifier upper 16 bits (OUI high bits) | Upper bits of Realtek OUI 0x000732 |
| 0x03 | PHYID2 | 0xA406 | Public | PHY identifier lower 16 bits (OUI low bits + model + revision) | Lower 6 bits of OUI + model number + revision |
| 0x04 | ANAR | 0xA408 | Public | auto-negotiation advertise (local capability) | NEXT_PAGE=0x8000; REMOTE_FAULT=0x2000; ASYMMETRIC_PAUSE=0x0800; PAUSE=0x0400; 100TX_FDX=0x0100; 100TX_HDX=0x0080; 10T_FDX=0x0040; 10T_HDX=0x0020; SELECTOR=0x001F(00001=802.3) |
| 0x05 | ANLPAR | 0xA40A | Public | Auto-negotiation link-partner ability (partner) | Same bit definitions as ANAR; also partner NEXT_PAGE, flow control and per-speed duplex abilities |
| 0x06 | ANER | 0xA40C | Public | auto-negotiation extended | PARALLEL_DETECT_FAULT=0x0010; LINK_PARTNER_NP_ABLE=0x0008; LOCAL_NP_ABLE=0x0004; NP_RECEIVED=0x0002; LINK_PARTNER_AN_ABLE=0x0001 |
| 0x07 | ANNPTR | 0xA40E | Public | Auto-negotiation next-page transmit register | NEXT_PAGE=0x8000; MSG_PAGE=0x2000; ACK2=0x0008; TOGGLE=0x0001; message/data code 0x07FF |
| 0x08 | ANNPRR | 0xA410 | Public | Auto-negotiation next-page receive register | Receives partner next page; bit definitions same as ANNPTR |
| 0x09 | GBCR | 0xA412 | Public | 1000Base-T control | TEST_MODE=0xE000; MASTER_SLAVE_MANUAL_EN=0x1000; MASTER_SLAVE_CONFIG=0x0800(1=Master); PORT_TYPE=0x0400(1=DTE); ADV_1000_FDX=0x0200; ADV_1000_HDX=0x0100 |
| 0x0A | GBSR | 0xA414 | Public | 1000Base-T status | MASTER_SLAVE_FAULT=0x8000; MASTER_SLAVE_RESULT=0x4000; LOCAL_RX_STATUS=0x2000; REMOTE_RX_STATUS=0x1000; LINK_PARTNER_1000FDX=0x0800; LINK_PARTNER_1000HDX=0x0400; IDLE_ERROR_CNT=0x00FF |
| 0x0B | — | 0xA416 | — | reserved | — |
| 0x0C | — | 0xA418 | — | reserved | — |
| 0x0D | MACR | 0xA41A | Public | MMD access control register (Clause 22 indirect access to MMD) | MMD_FUNC=0xC000 (00=address; 01=data; 10/11=reserved); DEVAD=0x001F selects MMD device number |
| 0x0E | MAADR | 0xA41C | Public | MMD access address/data register | works with MACR indirect read/write Clause 45 MMD register |
| 0x0F | GBESR | 0xA41E | Public | Gigabit extended status | 1000BASE_X_FDX=0x8000; 1000BASE_X_HDX=0x4000; 1000BASE_T_FDX=0x2000; 1000BASE_T_HDX=0x1000 |

#### 3.2 Realtek vendor extended register (0x10~0x1F)
| Reg | Name | OCP mapping | Attribute | Function | Bit fields |
| --- | --- | --- | --- | --- | --- |
| 0x10 | PCR | 0xA420 | Private | PHY specific control (8211B/C) | ASSERT_CRS=0x0800; FORCE_LINK=0x0400; MDI_MASK=0x0060; MDIX_AUTO=0x0040; MDIX_MANUAL=0x0020; CLK125_DIS=0x0010; JABBER_DIS=0x0001 |
| 0x11 | SSR | 0xA422 | Private | PHY specific status (8211B/C) | SPEED_MASK=0xC000(1000=0x8000, 100=0x4000); FDX=0x2000; PAGE_RCVD=0x1000; RESOLVED=0x0800; LINK=0x0400; MDI_XOVER=0x0040; ALDPS=0x0008; JABBER=0x0001 |
| 0x12 | INER | 0xA424 | Private | Interrupt enable | Interrupt masks for various PHY events (link, speed, AN, faults, etc.) |
| 0x13 | INSR | 0xA426 | Private | Interrupt status | Interrupt flags corresponding to INER, write 1 to clear |
| 0x18 | PHYCR1 | 0xA430 | Private | PHY specific control 1(8211F) | MDI_MM=0x0200 MDI/MDIX manual mode; MDI_MODE=0x0100(0=MDIX, 1=MDI); ALDPS_EN=0x0004 link power down power saving |
| 0x19 | PHYCR2 | 0xA432 | Private | PHY specific control 2(8211F) | TX driver, impedance, power down related vendor control |
| 0x1A | PHYSR | 0xA434 | Private | PHY specific status (8211F) | SPEED_MASK=0x0030(1000=0x0020, 100=0x0010); FDX=0x0008; LINK=0x0004; MDI=0x0002; JABBER=0x0001 |
| 0x1F | EPAGSR | 0xA43E | Private | Extended page select register | After writing an extended page number, registers 0x00~0x1E map to that page; common pages: 0xA42 interrupt, 0xA43 control, 0xA4A, 0xA6D (EEE/2.5G shadow) |

#### 3.3 Clause 45 MMD devices (tgphy / RTL8125B style, via MACR/MAADR or TGPHY indirect)
| Device number | Module | Content |
| --- | --- | --- |
| 1 | PMAPMA | Physical medium attachment / physical medium dependent, transceiver analog, DAC, driver |
| 3 | PCS | Physical coding sublayer, link status, EEE capability (0x14) |
| 7 | AN | Auto-negotiation, EEE advertisement 0x3C/0x3D, multi-rate AN |
| 30 | VS1 | vendor Private 1, Realtek DSP/ramcode/debug |
| 31 | VS2 | vendor Private 2, Hidden calibration and test register |

> Extended pages (select page via EPAGSR 0x1F) and MMD 30/31 vendor-private space contain a large number of undocumented DSP calibration, ramcode and hidden test registers; the driver writes them in batches via PHY patch arrays rather than publishing them bit by bit. These are the main source of the so-called private/hidden parts.

### IV. Linux operation examples

#### 1. Most common: ethtool / ip (no code needed)

```bash
# View link, speed, duplex, PHY statistics
ip link show enx00e04cxxxx
ethtool enx00e04cxxxx
ethtool -i enx00e04cxxxx          #  driver / version / bus 
ethtool -S enx00e04cxxxx          # PHY/ driver  statistics  counter 
ethtool -e enx00e04cxxxx          #  read EEPROM /OTP( driver  supports )
ethtool -g/-G enx00e04cxxxx       # view/set ring
ethtool -k/-K enx00e04cxxxx       # view/set offloads (checksum/TSO/VLAN)

# Change MAC at runtime (writes PLA_IDR; OTP default remains after power cycle)
sudo ip link set enx00e04cxxxx down
sudo ip link set enx00e04cxxxx address 00:e0:4c:11:22:33
sudo ip link set enx00e04cxxxx up
```

#### 2. Embedded: specify MAC in device tree (read first by the driver)

```dts
&usbhost {
    rtl8153: ethernet@1 {
        compatible = "realtek,rtl8153";
        reg = <1>;
        local-mac-address = [00 e0 4c 11 22 33];
    };
};
```

#### 3. Direct user-space register access: pyusb (vendor control transfers)

The core is EP0 control transfers: `bmRequestType=0xC0 (read)/0x40 (write)`, `bRequest=0x05`,
`wValue= register address `, `wIndex=MCU Type | byte enable `.

```python
# pip install pyusb
import usb.core, usb.util

VID, PID = 0x0bda, 0x8153            # set to actual PID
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

# Read MAC (PLA_IDR=0xC000, read 8 bytes, low 6 bytes valid)
raw = ocp_read(0xC000, MCU_PLA, BE_SIX, 8)
print("MAC =", ":".join(f"{b:02x}" for b in raw[:6]))

#  read  USB  device  status (USB_DEV_STAT=0xB808, USB  domain , dword)
st = ocp_read(0xB808, MCU_USB, BE_DWORD, 4)
print("DEV_STAT = 0x%02x" % st[0])
```

> Note: when the standard driver (r8152) is already bound to the device, issuing vendor requests from user space can conflict with the driver;
> for debugging, you can first `sudo unbind` the driver, or do it under your own firmware / driverless state. Addresses must be 4-byte aligned.

#### 4. User-space C version: libusb

```c
#include <libusb-1.0/libusb.h>
int main(void) {
    libusb_init(NULL);
    libusb_device_handle *h = libusb_open_device_with_vid_pid(
        NULL, 0x0bda, 0x8153);
    unsigned char buf[8] = {0};
    int transferred;
    /*  read  PLA_IDR: IN(0xC0), req=0x05, val=0xC000, index=0x0100|0x3f */
    libusb_control_transfer(h, 0xC0, 0x05, 0xC000,
        0x0100 | 0x3f, buf, 8, 1000);
    return 0;
}
```
Compile with: `gcc t.c $(pkg-config --cflags --libs libusb-1.0)`

#### 5. Inside a kernel driver: OCP interfaces provided by r8152 (when writing kernel modules)

```c
/* Single-byte/16-bit/32-bit read and write; type is MCU_TYPE_PLA / MCU_TYPE_USB */
int ocp_read_byte (struct r8152 *tp, u16 type, u16 addr, u8 *data);
int ocp_read_word (struct r8152 *tp, u16 type, u16 addr, u16 *data);
int ocp_read_dword(struct r8152 *tp, u16 type, u16 addr, u32 *data);
int ocp_write_byte (struct r8152 *tp, u16 type, u16 addr, u8 data);
int ocp_write_word (struct r8152 *tp, u16 type, u16 addr, u16 data);
int ocp_write_dword(struct r8152 *tp, u16 type, u16 addr, u32 data);

/* Convenience bit-manipulation macros */
ocp_word_set_bits(tp, MCU_TYPE_PLA, PLA_RCR, RCR_APM);
ocp_dword_clr_bits(tp, MCU_TYPE_USB, USB_LPM_CONFIG, LPM_U1U2_EN);

/* PHY  access :  standard  MDIO(OCP_BASE_MII  mapping )/  vendor  Private  / tgphy */
r8152_mdio_read(tp, MII_BMCR);
r8152_phy_read(tp, 0x????);     /* page selected via PLA_OCP_GPHY_BASE */
rtl_tgphy_access(tp, addr, &v, false);
```

#### 6. Points to watch with PHY debugging tools

- The internal PHY is an **on-chip module at fixed address 32** and is not attached to Linux's external `mii_bus`,
  so `mdio-tools`/`phytool` usually **cannot enumerate it**;
- To read/write PHY registers directly, use the **vendor control transfers** above (PLA_PHYAR or the GPHY indirect window),
  or use the `ethtool` statistics/EEPROM interfaces provided by the driver.

---

# Part 5: In-depth technical manual — registers / control interface / RTCT / microcode

## RTL815x in-depth technical manual: registers / control interface / RTCT / microcode

> Sources: Realtek official Linux driver r8152 v2.22.1 (195 OCP registers, 338 indirect access points), RTL8221B/8211/8201/8125 materials, vendor DAL source code and datasheets.
> Attributes: **Public** = in manual; **Private** = vendor register; **Hidden** = debug/breakpoint; **Constant** = non-addressable. Each register includes detailed notes and usage examples.

### I. Host control interface (USB vendor control transfers)

| Field | Value | Description |
| --- | --- | --- |
| bmRequestType | 0xC0/0x40 | 0xC0= read (device → host), 0x40= write (host → device), vendor Type |
| bRequest | 0x05 | Realtek register access (GET/SET_REGS are both 0x05) |
| wValue | register Address | 16 bits OCP address, 4-byte alignment |
| wIndex high byte | MCU_TYPE | 0x0100=PLA Ethernet domain, 0x0000=USB domain |
| wIndex low byte | byte_en | byte enable, select valid bytes |
| Data stage | buffer | Chunk limit: read 64B, write 512B |
| BYTE_EN_DWORD | 0xFF | All 32 bits |
| BYTE_EN_WORD | 0x33 | Two 16-bit words |
| BYTE_EN_BYTE | 0x11 | Single byte |
| BYTE_EN_SIX_BYTES | 0x3F | 6 bytes (MAC address) |

#### USB endpoints

| Endpoint | Type | Direction | Purpose |
| --- | --- | --- | --- |
| EP0 | Control | Bidirectional | Enumeration + OCP register read/write |
| EP1 | Bulk-IN | device → host | Ethernet receive, maximum packet 1024B |
| EP2 | Bulk-OUT | host → device | Ethernet transmit |
| EP3 | Interrupt-IN | device → host | link/ALDPS/EEE/speed/duplex/flow control |

### II. Register access mechanisms (direct OCP plus two indirect windows)

All host register accesses to the chip fall into two layers:

1. **Direct OCP registers**: addresses 0x8000~0xFFFF, read/written in one EP0 control transfer, split into PLA and USB address spaces.
2. **Indirect windows (SRAM)**: internal registers/microcode of the PHY DSP are not directly address-mapped; they are accessed via two pairs of index-data windows:

| window | index register | data register | Purpose |
| --- | --- | --- | --- |
| SRAM | OCP_SRAM_ADDR=0xA436 | OCP_SRAM_DATA=0xA438 | PHY DSP microcode/parameters/RTCT/temperature — main entry point |
| SRAM2 | OCP_SRAM2_ADDR=0xB87C | OCP_SRAM2_DATA=0xB87E | Second group of PHY private registers |

Access sequence: write the index register = target address first, then read/write the data register; consecutive accesses to the same index only require writing the data register repeatedly.

### III. OCP registers explained item by item (195 items, with bit fields and examples)

#### G1 Boot and out-of-band (OOB) handshake (4 items)

##### `0xD38A` PLA_SUSPEND_FLAG [Private]

- **Domain**: PLA (Ethernet)  **Access width**: dword  **Attribute**: Private
- **Function**: Suspend flag. LINK_CHG_EVENT = link change event.

| Bit fields | value |
| --- | --- |
| LINK_CHG_EVENT | BIT(0) |

**Example**

```python
# Read PLA_SUSPEND_FLAG @ 0xD38A (PLA (Ethernet), dword access)
raw = ocp_read(0xD38A, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Set LINK_CHG_EVENT (read-modify-write, keeping other bits unchanged)
ocp_write(0xD38A, MCU_PLA, BE_DWORD, val | LINK_CHG_EVENT)
```

##### `0xD38C` PLA_INDICATE_FALG [Private]

- **Domain**: PLA (Ethernet)  **Access width**: dword  **Attribute**: Private
- **Function**: Status indication flags. UPCOMING_RUNTIME_D3 = about to enter D3; PREBOOT_OPTION = pre-boot option.

| Bit fields | value |
| --- | --- |
| UPCOMING_RUNTIME_D3 | BIT(0) |
| PREBOOT_OPTION | BIT(1) |

**Example**

```python
# Read PLA_INDICATE_FALG @ 0xD38C (PLA (Ethernet), dword access)
raw = ocp_read(0xD38C, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Set UPCOMING_RUNTIME_D3 (read-modify-write, keeping other bits unchanged)
ocp_write(0xD38C, MCU_PLA, BE_DWORD, val | UPCOMING_RUNTIME_D3)
```

##### `0xE004` PLA_BOOT_CTRL [Public]

- **Domain**: PLA (Ethernet)  **Access width**: word  **Attribute**: Public
- **Function**: start control.AUTOLOAD_DONE indicate on-chip firmware/configuration autoload complete.

| Bit fields | value |
| --- | --- |
| AUTOLOAD_DONE | 0x0002 |

**Example**

```python
# Read PLA_BOOT_CTRL @ 0xE004 (PLA (Ethernet), word access)
raw = ocp_read(0xE004, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# Set AUTOLOAD_DONE (read-modify-write, keeping other bits unchanged)
ocp_write(0xE004, MCU_PLA, BE_WORD, val | AUTOLOAD_DONE)
```

##### `0xE84F` PLA_OOB_CTRL [Private]

- **Domain**: PLA (Ethernet)  **Access width**: byte  **Attribute**: Private
- **Function**: Out-of-band control. NOW_IS_OOB = currently out-of-band; LINK_LIST_READY = link list ready; DIS_MCU_CLROOB; TX/RXFIFO_EMPTY = empty flags.

| Bit fields | value |
| --- | --- |
| NOW_IS_OOB | 0x80 |
| TXFIFO_EMPTY | 0x20 |
| RXFIFO_EMPTY | 0x10 |
| LINK_LIST_READY | 0x02 |
| DIS_MCU_CLROOB | 0x01 |
| FIFO_EMPTY | (TXFIFO_EMPTY | RXFIFO_EMPTY) |

**Example**

```python
# Read PLA_OOB_CTRL @ 0xE84F (PLA (Ethernet), byte access)
raw = ocp_read(0xE84F, MCU_PLA, BE_BYTE, 1)
val = raw[0]
# Set NOW_IS_OOB (read-modify-write, keeping other bits unchanged)
ocp_write(0xE84F, MCU_PLA, BE_BYTE, val | NOW_IS_OOB)
```

#### G2 MAC core registers (20 items)

##### `0xC000` PLA_IDR [Public]

- **Domain**: PLA (Ethernet)  **Access width**: dword  **Attribute**: Public
- **Function**: Individual/MAC address register (6 bytes); currently active MAC address, read/write.

**Example**

```python
# Read PLA_IDR @ 0xC000 (PLA (Ethernet), dword access)
raw = ocp_read(0xC000, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Write back (PUB)
ocp_write(0xC000, MCU_PLA, BE_DWORD, val)
```

##### `0xC010` PLA_RCR [Public]

- **Domain**: PLA (Ethernet)  **Access width**: dword  **Attribute**: Public
- **Function**: Receive configuration register. AAP = accept all physical addresses; APM = physical multicast; AM = multicast; AB = broadcast; SLOT_EN = enable slot.

| Bit fields | value |
| --- | --- |
| RCR_AAP | 0x00000001 |
| RCR_APM | 0x00000002 |
| RCR_AM | 0x00000004 |
| RCR_AB | 0x00000008 |
| RCR_ACPT_ALL | (RCR_AAP | RCR_APM | RCR_AM | RCR_AB) |
| SLOT_EN | BIT(11) |

**Example**

```python
# Read PLA_RCR @ 0xC010 (PLA (Ethernet), dword access)
raw = ocp_read(0xC010, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Set RCR_AAP (read-modify-write, keeping other bits unchanged)
ocp_write(0xC010, MCU_PLA, BE_DWORD, val | RCR_AAP)
```

##### `0xC012` PLA_RCR1 [Private]

- **Domain**: PLA (Ethernet)  **Access width**: dword  **Attribute**: Private
- **Function**: Receive configuration extension 1. INNER_VLAN/OUTER_VLAN control inner/outer VLAN filtering.

| Bit fields | value |
| --- | --- |
| OUTER_VLAN | BIT(7) |
| INNER_VLAN | BIT(6) |

**Example**

```python
# Read PLA_RCR1 @ 0xC012 (PLA (Ethernet), dword access)
raw = ocp_read(0xC012, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Set OUTER_VLAN (read-modify-write, keeping other bits unchanged)
ocp_write(0xC012, MCU_PLA, BE_DWORD, val | OUTER_VLAN)
```

##### `0xC016` PLA_RMS [Public]

- **Domain**: PLA (Ethernet)  **Access width**: word  **Attribute**: Public
- **Function**: Receive maximum frame size (Rx Max Size), limits maximum bytes per frame.

**Example**

```python
# Read PLA_RMS @ 0xC016 (PLA (Ethernet), word access)
raw = ocp_read(0xC016, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# Write back (PUB)
ocp_write(0xC016, MCU_PLA, BE_WORD, val)
```

##### `0xC0B0` PLA_DMY_REG0 [Private]

- **Domain**: PLA (Ethernet)  **Access width**: dword  **Attribute**: Private
- **Function**: Dummy/function register 0. ECM_ALDPS controls auto link-down power saving in ECM mode.

| Bit fields | value |
| --- | --- |
| ECM_ALDPS | 0x0002 |

**Example**

```python
# Read PLA_DMY_REG0 @ 0xC0B0 (PLA (Ethernet), dword access)
raw = ocp_read(0xC0B0, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Set ECM_ALDPS (read-modify-write, keeping other bits unchanged)
ocp_write(0xC0B0, MCU_PLA, BE_DWORD, val | ECM_ALDPS)
```

##### `0xC0B4` PLA_FMC [Private]

- **Domain**: PLA (Ethernet)  **Access width**: dword  **Attribute**: Private
- **Function**: multicast filtering control.FCR_MCU_EN enable multicast filtering/MCU control.

| Bit fields | value |
| --- | --- |
| FMC_FCR_MCU_EN | 0x0001 |

**Example**

```python
# Read PLA_FMC @ 0xC0B4 (PLA (Ethernet), dword access)
raw = ocp_read(0xC0B4, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Set FMC_FCR_MCU_EN (read-modify-write, keeping other bits unchanged)
ocp_write(0xC0B4, MCU_PLA, BE_DWORD, val | FMC_FCR_MCU_EN)
```

##### `0xCD00` PLA_MAR [Public]

- **Domain**: PLA (Ethernet)  **Access width**: dword  **Attribute**: Public
- **Function**: Multicast address hash table register bank; filters multicast addresses by CRC hash.

**Example**

```python
# Read PLA_MAR @ 0xCD00 (PLA (Ethernet), dword access)
raw = ocp_read(0xCD00, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Write back (PUB)
ocp_write(0xCD00, MCU_PLA, BE_DWORD, val)
```

##### `0xD000` PLA_BACKUP [Public]

- **Domain**: PLA (Ethernet)  **Access width**: dword  **Attribute**: Public
- **Function**: Factory-default MAC backup register; stores the hardware default address auto-loaded from OTP/EEPROM, from which IDR can be restored if lost.

**Example**

```python
# Read PLA_BACKUP @ 0xD000 (PLA (Ethernet), dword access)
raw = ocp_read(0xD000, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Write back (PUB)
ocp_write(0xD000, MCU_PLA, BE_DWORD, val)
```

##### `0xE800` PLA_RSTTALLY [Private]

- **Domain**: PLA (Ethernet)  **Access width**: dword  **Attribute**: Private
- **Function**: statistics counter reset.TALLY_RESET clear to zero tally.

| Bit fields | value |
| --- | --- |
| TALLY_RESET | 0x0001 |

**Example**

```python
# Read PLA_RSTTALLY @ 0xE800 (PLA (Ethernet), dword access)
raw = ocp_read(0xE800, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Set TALLY_RESET (read-modify-write, keeping other bits unchanged)
ocp_write(0xE800, MCU_PLA, BE_DWORD, val | TALLY_RESET)
```

##### `0xE813` PLA_CR [Public]

- **Domain**: PLA (Ethernet)  **Access width**: byte  **Attribute**: Public
- **Function**: command register.CR_RST reset; CR_RE receive enable; CR_TE transmit enable.

| Bit fields | value |
| --- | --- |
| CR_RST | 0x10 |
| CR_RE | 0x08 |
| CR_TE | 0x04 |

**Example**

```python
# Read PLA_CR @ 0xE813 (PLA (Ethernet), byte access)
raw = ocp_read(0xE813, MCU_PLA, BE_BYTE, 1)
val = raw[0]
# Set CR_RST (read-modify-write, keeping other bits unchanged)
ocp_write(0xE813, MCU_PLA, BE_BYTE, val | CR_RST)
```

##### `0xE81C` PLA_CRWECR [Private]

- **Domain**: PLA (Ethernet)  **Access width**: byte  **Attribute**: Private
- **Function**: configuration write enable/CR write control.CRWECR_CONFIG allow configuration; CRWECR_NORAML normal mode.

| Bit fields | value |
| --- | --- |
| CRWECR_NORAML | 0x00 |
| CRWECR_CONFIG | 0xc0 |

**Example**

```python
# Read PLA_CRWECR @ 0xE81C (PLA (Ethernet), byte access)
raw = ocp_read(0xE81C, MCU_PLA, BE_BYTE, 1)
val = raw[0]
# Set CRWECR_NORAML (read-modify-write, keeping other bits unchanged)
ocp_write(0xE81C, MCU_PLA, BE_BYTE, val | CRWECR_NORAML)
```

##### `0xE81E` PLA_CONFIG12 [Private]

- **Domain**: PLA (Ethernet)  **Access width**: dword  **Attribute**: Private
- **Function**: MAC configuration registers 1/2 (basic settings such as speed, duplex, link).

**Example**

```python
# Read PLA_CONFIG12 @ 0xE81E (PLA (Ethernet), dword access)
raw = ocp_read(0xE81E, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Write back (PRV)
ocp_write(0xE81E, MCU_PLA, BE_DWORD, val)
```

##### `0xE820` PLA_CONFIG34 [Private]

- **Domain**: PLA (Ethernet)  **Access width**: word  **Attribute**: Private
- **Function**: MAC configuration register 3/4.LINK_ON_WAKE_EN/LINK_OFF_WAKE_EN link up down wake enable.

| Bit fields | value |
| --- | --- |
| LINK_ON_WAKE_EN | 0x0010 |
| LINK_OFF_WAKE_EN | 0x0008 |

**Example**

```python
# Read PLA_CONFIG34 @ 0xE820 (PLA (Ethernet), word access)
raw = ocp_read(0xE820, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# Set LINK_ON_WAKE_EN (read-modify-write, keeping other bits unchanged)
ocp_write(0xE820, MCU_PLA, BE_WORD, val | LINK_ON_WAKE_EN)
```

##### `0xE822` PLA_CONFIG5 [Private]

- **Domain**: PLA (Ethernet)  **Access width**: word  **Attribute**: Private
- **Function**: MAC configuration register 5. BWF/MWF/UWF_EN = broadcast/multicast/unicast wake frames; SPI_EN = enable SPI; LAN_WAKE_EN = LAN wake enable.

| Bit fields | value |
| --- | --- |
| BWF_EN | 0x0040 |
| MWF_EN | 0x0020 |
| UWF_EN | 0x0010 |
| SPI_EN | BIT(3) |
| LAN_WAKE_EN | 0x0002 |

**Example**

```python
# Read PLA_CONFIG5 @ 0xE822 (PLA (Ethernet), word access)
raw = ocp_read(0xE822, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# Set BWF_EN (read-modify-write, keeping other bits unchanged)
ocp_write(0xE822, MCU_PLA, BE_WORD, val | BWF_EN)
```

##### `0xE854` PLA_CPCR [Private]

- **Domain**: PLA (Ethernet)  **Access width**: dword  **Attribute**: Private
- **Function**: C+ command register. FLOW_CTRL_EN = enable flow control; CPCR_RX_VLAN = RX VLAN processing.

| Bit fields | value |
| --- | --- |
| FLOW_CTRL_EN | BIT(0) |
| CPCR_RX_VLAN | 0x0040 |

**Example**

```python
# Read PLA_CPCR @ 0xE854 (PLA (Ethernet), dword access)
raw = ocp_read(0xE854, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Set FLOW_CTRL_EN (read-modify-write, keeping other bits unchanged)
ocp_write(0xE854, MCU_PLA, BE_DWORD, val | FLOW_CTRL_EN)
```

##### `0xE858` PLA_MISC_0 [Private]

- **Domain**: PLA (Ethernet)  **Access width**: dword  **Attribute**: Private
- **Function**: MAC miscellaneous control 0.

**Example**

```python
# Read PLA_MISC_0 @ 0xE858 (PLA (Ethernet), dword access)
raw = ocp_read(0xE858, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Write back (PRV)
ocp_write(0xE858, MCU_PLA, BE_DWORD, val)
```

##### `0xE85A` PLA_MISC_1 [Private]

- **Domain**: PLA (Ethernet)  **Access width**: dword  **Attribute**: Private
- **Function**: MAC miscellaneous control 1.RXDY_GATED_EN enable RX ready clock gating.

| Bit fields | value |
| --- | --- |
| RXDY_GATED_EN | 0x0008 |

**Example**

```python
# Read PLA_MISC_1 @ 0xE85A (PLA (Ethernet), dword access)
raw = ocp_read(0xE85A, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Set RXDY_GATED_EN (read-modify-write, keeping other bits unchanged)
ocp_write(0xE85A, MCU_PLA, BE_DWORD, val | RXDY_GATED_EN)
```

##### `0xE890` PLA_TALLYCNT [Private]

- **Domain**: PLA (Ethernet)  **Access width**: dword  **Attribute**: Private
- **Function**: Network statistics counter bank (TX/RX OK, errors, broadcast, multicast, etc.).

**Example**

```python
# Read PLA_TALLYCNT @ 0xE890 (PLA (Ethernet), dword access)
raw = ocp_read(0xE890, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Write back (PRV)
ocp_write(0xE890, MCU_PLA, BE_DWORD, val)
```

##### `0xE90A` PLA_CONFIG6 [Private]

- **Domain**: PLA (Ethernet)  **Access width**: dword  **Attribute**: Private
- **Function**: MAC configuration register 6.LANWAKE_CLR_EN control wake clear.

| Bit fields | value |
| --- | --- |
| LANWAKE_CLR_EN | BIT(0) |

**Example**

```python
# Read PLA_CONFIG6 @ 0xE90A (PLA (Ethernet), dword access)
raw = ocp_read(0xE90A, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Set LANWAKE_CLR_EN (read-modify-write, keeping other bits unchanged)
ocp_write(0xE90A, MCU_PLA, BE_DWORD, val | LANWAKE_CLR_EN)
```

##### `0xE952` PLA_USB_CFG [Private]

- **Domain**: PLA (Ethernet)  **Access width**: dword  **Attribute**: Private
- **Function**: MAC/USB configuration. EN_G_LIP/EN_XG_LIP enable 5G/10G Low Power Idle (LIP).

| Bit fields | value |
| --- | --- |
| EN_XG_LIP | BIT(1) |
| EN_G_LIP | BIT(2) |

**Example**

```python
# Read PLA_USB_CFG @ 0xE952 (PLA (Ethernet), dword access)
raw = ocp_read(0xE952, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Set EN_XG_LIP (read-modify-write, keeping other bits unchanged)
ocp_write(0xE952, MCU_PLA, BE_DWORD, val | EN_XG_LIP)
```

#### G3 TX/RX FIFO control (11 items)

##### `0xC0A0` PLA_RXFIFO_CTRL0 [Private]

- **Domain**: PLA (Ethernet)  **Access width**: byte/dword  **Attribute**: Private
- **Function**: RX FIFO control 0; sets threshold 1 (NORMAL and OOB thresholds).

| Bit fields | value |
| --- | --- |
| RXFIFO_THR1_NORMAL | 0x00080002 |
| RXFIFO_THR1_OOB | 0x01800003 |

**Example**

```python
# Read PLA_RXFIFO_CTRL0 @ 0xC0A0 (PLA (Ethernet), byte/dword access)
raw = ocp_read(0xC0A0, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Set RXFIFO_THR1_NORMAL (read-modify-write, keeping other bits unchanged)
ocp_write(0xC0A0, MCU_PLA, BE_DWORD, val | RXFIFO_THR1_NORMAL)
```

##### `0xC0A2` PLA_RXFIFO_FULL [Private]

- **Domain**: PLA (Ethernet)  **Access width**: byte/word  **Attribute**: Private
- **Function**: receive FIFO full threshold, RXFIFO_FULL_MASK set full watermark.

| Bit fields | value |
| --- | --- |
| RXFIFO_FULL_MASK | 0xfff |

**Example**

```python
# Read PLA_RXFIFO_FULL @ 0xC0A2 (PLA (Ethernet), byte/word access)
raw = ocp_read(0xC0A2, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Set RXFIFO_FULL_MASK (read-modify-write, keeping other bits unchanged)
ocp_write(0xC0A2, MCU_PLA, BE_DWORD, val | RXFIFO_FULL_MASK)
```

##### `0xC0A4` PLA_RXFIFO_CTRL1 [Private]

- **Domain**: PLA (Ethernet)  **Access width**: dword/word  **Attribute**: Private
- **Function**: receive FIFO control 1, threshold 2(FULL/HIGH/OOB/NORMAL).

| Bit fields | value |
| --- | --- |
| RXFIFO_THR2_FULL | 0x00000060 |
| RXFIFO_THR2_HIGH | 0x00000038 |
| RXFIFO_THR2_OOB | 0x0000004a |
| RXFIFO_THR2_NORMAL | 0x00a0 |

**Example**

```python
# Read PLA_RXFIFO_CTRL1 @ 0xC0A4 (PLA (Ethernet), dword/word access)
raw = ocp_read(0xC0A4, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Set RXFIFO_THR2_FULL (read-modify-write, keeping other bits unchanged)
ocp_write(0xC0A4, MCU_PLA, BE_DWORD, val | RXFIFO_THR2_FULL)
```

##### `0xC0A6` PLA_RX_FIFO_FULL [Private]

- **Domain**: PLA (Ethernet)  **Access width**: word  **Attribute**: Private
- **Function**: receive FIFO full status/threshold register.

**Example**

```python
# Read PLA_RX_FIFO_FULL @ 0xC0A6 (PLA (Ethernet), word access)
raw = ocp_read(0xC0A6, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# Write back (PRV)
ocp_write(0xC0A6, MCU_PLA, BE_WORD, val)
```

##### `0xC0A8` PLA_RXFIFO_CTRL2 [Private]

- **Domain**: PLA (Ethernet)  **Access width**: dword/word  **Attribute**: Private
- **Function**: RX FIFO control 2; threshold 3 (multiple watermark levels).

| Bit fields | value |
| --- | --- |
| RXFIFO_THR3_FULL | 0x00000078 |
| RXFIFO_THR3_HIGH | 0x00000048 |
| RXFIFO_THR3_OOB | 0x0000005a |
| RXFIFO_THR3_NORMAL | 0x0110 |

**Example**

```python
# Read PLA_RXFIFO_CTRL2 @ 0xC0A8 (PLA (Ethernet), dword/word access)
raw = ocp_read(0xC0A8, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Set RXFIFO_THR3_FULL (read-modify-write, keeping other bits unchanged)
ocp_write(0xC0A8, MCU_PLA, BE_DWORD, val | RXFIFO_THR3_FULL)
```

##### `0xC0AA` PLA_RX_FIFO_EMPTY [Private]

- **Domain**: PLA (Ethernet)  **Access width**: word  **Attribute**: Private
- **Function**: receive FIFO empty threshold/status register.

**Example**

```python
# Read PLA_RX_FIFO_EMPTY @ 0xC0AA (PLA (Ethernet), word access)
raw = ocp_read(0xC0AA, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# Write back (PRV)
ocp_write(0xC0AA, MCU_PLA, BE_WORD, val)
```

##### `0xE610` PLA_TCR0 [Public]

- **Domain**: PLA (Ethernet)  **Access width**: word  **Attribute**: Public
- **Function**: transmit configuration register 0.TCR0_TX_EMPTY transmit empty; TCR0_AUTO_FIFO auto FIFO management.

| Bit fields | value |
| --- | --- |
| TCR0_TX_EMPTY | 0x0800 |
| TCR0_AUTO_FIFO | 0x0080 |

**Example**

```python
# Read PLA_TCR0 @ 0xE610 (PLA (Ethernet), word access)
raw = ocp_read(0xE610, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# Set TCR0_TX_EMPTY (read-modify-write, keeping other bits unchanged)
ocp_write(0xE610, MCU_PLA, BE_WORD, val | TCR0_TX_EMPTY)
```

##### `0xE612` PLA_TCR1 [Private]

- **Domain**: PLA (Ethernet)  **Access width**: dword  **Attribute**: Private
- **Function**: TX configuration register 1. VERSION_MASK extracts version; IFG_MASK sets interpacket gap (96/144 ns).

| Bit fields | value |
| --- | --- |
| VERSION_MASK | 0x7cf0 |
| IFG_MASK | (BIT(3) | BIT(9) | BIT(8)) |
| IFG_144NS | BIT(9) |
| IFG_96NS | (BIT(9) | BIT(8)) |

**Example**

```python
# Read PLA_TCR1 @ 0xE612 (PLA (Ethernet), dword access)
raw = ocp_read(0xE612, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Set VERSION_MASK (read-modify-write, keeping other bits unchanged)
ocp_write(0xE612, MCU_PLA, BE_DWORD, val | VERSION_MASK)
```

##### `0xE615` PLA_MTPS [Private]

- **Domain**: PLA (Ethernet)  **Access width**: byte  **Attribute**: Private
- **Function**: TX multi-packet / medium selection. MTPS_JUMBO/DEFAULT set jumbo and default FIFO packet thresholds.

| Bit fields | value |
| --- | --- |
| MTPS_JUMBO | (12 * 1024/64) |
| MTPS_DEFAULT | (6 * 1024/64) |

**Example**

```python
# Read PLA_MTPS @ 0xE615 (PLA (Ethernet), byte access)
raw = ocp_read(0xE615, MCU_PLA, BE_BYTE, 1)
val = raw[0]
# Set MTPS_JUMBO (read-modify-write, keeping other bits unchanged)
ocp_write(0xE615, MCU_PLA, BE_BYTE, val | MTPS_JUMBO)
```

##### `0xE618` PLA_TXFIFO_CTRL [Private]

- **Domain**: PLA (Ethernet)  **Access width**: dword/word  **Attribute**: Private
- **Function**: TX FIFO control; sets TX thresholds (NORMAL/NORMAL2).

| Bit fields | value |
| --- | --- |
| TXFIFO_THR_NORMAL | 0x00400008 |
| TXFIFO_THR_NORMAL2 | 0x01000008 |

**Example**

```python
# Read PLA_TXFIFO_CTRL @ 0xE618 (PLA (Ethernet), dword/word access)
raw = ocp_read(0xE618, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Set TXFIFO_THR_NORMAL (read-modify-write, keeping other bits unchanged)
ocp_write(0xE618, MCU_PLA, BE_DWORD, val | TXFIFO_THR_NORMAL)
```

##### `0xE61A` PLA_TXFIFO_FULL [Private]

- **Domain**: PLA (Ethernet)  **Access width**: word  **Attribute**: Private
- **Function**: transmit FIFO full threshold/status register.

**Example**

```python
# Read PLA_TXFIFO_FULL @ 0xE61A (PLA (Ethernet), word access)
raw = ocp_read(0xE61A, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# Write back (PRV)
ocp_write(0xE61A, MCU_PLA, BE_WORD, val)
```

#### G4 PHY access and status (MDIO/indirect/tgphy) (27 items)

##### `0xA400` OCP_BASE_MII [Private]

- **Domain**: SRAM/indirect  **Access width**: dword  **Attribute**: Private
- **Function**: OCP mapping base address (0xA400) of the standard MII/MDIO register bank. Clause 22 registers are accessed at reg*2 offsets.

**Example**

```python
# Read OCP_BASE_MII @ 0xA400 (SRAM/indirect, dword access)
raw = ocp_read(0xA400, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Write back (PRV)
ocp_write(0xA400, MCU_USB, BE_DWORD, val)
```

##### `0xA420` OCP_PHY_STATUS [Private]

- **Domain**: SRAM/indirect  **Access width**: dword  **Attribute**: Private
- **Function**: PHY global state machine. PHY_STAT_MASK extracts state: EXT_INIT (extended init), LAN_ON (link normal), PWRDN (power down), etc.

| Bit fields | value |
| --- | --- |
| PHY_STAT_MASK | 0x0007 |
| PHY_STAT_EXT_INIT | 2 |
| PHY_STAT_LAN_ON | 3 |
| PHY_STAT_PWRDN | 5 |

**Example**

```python
# Read OCP_PHY_STATUS @ 0xA420 (SRAM/indirect, dword access)
raw = ocp_read(0xA420, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Set PHY_STAT_MASK (read-modify-write, keeping other bits unchanged)
ocp_write(0xA420, MCU_USB, BE_DWORD, val | PHY_STAT_MASK)
```

##### `0xA424` OCP_INTR_EN [Private]

- **Domain**: SRAM/indirect  **Access width**: dword  **Attribute**: Private
- **Function**: PHY interrupt enable.INTR_SPEED_FORCE force speed related interrupt.

| Bit fields | value |
| --- | --- |
| INTR_SPEED_FORCE | BIT(3) |

**Example**

```python
# Read OCP_INTR_EN @ 0xA424 (SRAM/indirect, dword access)
raw = ocp_read(0xA424, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Set INTR_SPEED_FORCE (read-modify-write, keeping other bits unchanged)
ocp_write(0xA424, MCU_USB, BE_DWORD, val | INTR_SPEED_FORCE)
```

##### `0xA42C` OCP_NCTL_CFG [Private]

- **Domain**: SRAM/indirect  **Access width**: dword  **Attribute**: Private
- **Function**: NIC/analog control configuration. PGA_RETURN_EN enables the programmable-gain-amplifier return path.

| Bit fields | value |
| --- | --- |
| PGA_RETURN_EN | BIT(1) |

**Example**

```python
# Read OCP_NCTL_CFG @ 0xA42C (SRAM/indirect, dword access)
raw = ocp_read(0xA42C, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Set PGA_RETURN_EN (read-modify-write, keeping other bits unchanged)
ocp_write(0xA42C, MCU_USB, BE_DWORD, val | PGA_RETURN_EN)
```

##### `0xA436` OCP_SRAM_ADDR [Private]

- **Domain**: SRAM/indirect  **Access width**: dword  **Attribute**: Private
- **Function**: PHY SRAM indirect access address register.

**Example**

```python
# Read OCP_SRAM_ADDR @ 0xA436 (SRAM/indirect, dword access)
raw = ocp_read(0xA436, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Write back (PRV)
ocp_write(0xA436, MCU_USB, BE_DWORD, val)
```

##### `0xA438` OCP_SRAM_DATA [Private]

- **Domain**: SRAM/indirect  **Access width**: dword  **Attribute**: Private
- **Function**: PHY SRAM indirect access data register, works with addr read/write PHY internal SRAM.

**Example**

```python
# Read OCP_SRAM_DATA @ 0xA438 (SRAM/indirect, dword access)
raw = ocp_read(0xA438, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Write back (PRV)
ocp_write(0xA438, MCU_USB, BE_DWORD, val)
```

##### `0xA5D4` OCP_10GBT_CTRL [Private]

- **Domain**: SRAM/indirect  **Access width**: dword  **Attribute**: Private
- **Function**: Multi-rate / 10GBASE-T control. RTL_ADV2_5G_F_R advertises 2.5G capability.

| Bit fields | value |
| --- | --- |
| RTL_ADV2_5G_F_R | BIT(5) |

**Example**

```python
# Read OCP_10GBT_CTRL @ 0xA5D4 (SRAM/indirect, dword access)
raw = ocp_read(0xA5D4, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Set RTL_ADV2_5G_F_R (read-modify-write, keeping other bits unchanged)
ocp_write(0xA5D4, MCU_USB, BE_DWORD, val | RTL_ADV2_5G_F_R)
```

##### `0xA5D6` OCP_10GBT_STAT [Private]

- **Domain**: SRAM/indirect  **Access width**: dword  **Attribute**: Private
- **Function**: Multi-rate / 10GBASE-T status register.

**Example**

```python
# Read OCP_10GBT_STAT @ 0xA5D6 (SRAM/indirect, dword access)
raw = ocp_read(0xA5D6, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Write back (PRV)
ocp_write(0xA5D6, MCU_USB, BE_DWORD, val)
```

##### `0xA708` OCP_PHY_STATE [Private]

- **Domain**: SRAM/indirect  **Access width**: dword  **Attribute**: Private
- **Function**: PHY status.TXDIS_STATE transmit disable status; ABD_STATE analog/bias status.

| Bit fields | value |
| --- | --- |
| TXDIS_STATE | 0x01 |
| ABD_STATE | 0x02 |

**Example**

```python
# Read OCP_PHY_STATE @ 0xA708 (SRAM/indirect, dword access)
raw = ocp_read(0xA708, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Set TXDIS_STATE (read-modify-write, keeping other bits unchanged)
ocp_write(0xA708, MCU_USB, BE_DWORD, val | TXDIS_STATE)
```

##### `0xB800` OCP_PHY_PATCH_STAT [Private]

- **Domain**: SRAM/indirect  **Access width**: dword  **Attribute**: Private
- **Function**: PHY patch status.PATCH_READY indicates ramcode patch ready.

| Bit fields | value |
| --- | --- |
| PATCH_READY | BIT(6) |

**Example**

```python
# Read OCP_PHY_PATCH_STAT @ 0xB800 (SRAM/indirect, dword access)
raw = ocp_read(0xB800, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Set PATCH_READY (read-modify-write, keeping other bits unchanged)
ocp_write(0xB800, MCU_USB, BE_DWORD, val | PATCH_READY)
```

##### `0xB820` OCP_PHY_PATCH_CMD [Private]

- **Domain**: SRAM/indirect  **Access width**: dword  **Attribute**: Private
- **Function**: PHY patch command.PATCH_REQUEST request load/execute ramcode.

| Bit fields | value |
| --- | --- |
| PATCH_REQUEST | BIT(4) |

**Example**

```python
# Read OCP_PHY_PATCH_CMD @ 0xB820 (SRAM/indirect, dword access)
raw = ocp_read(0xB820, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Set PATCH_REQUEST (read-modify-write, keeping other bits unchanged)
ocp_write(0xB820, MCU_USB, BE_DWORD, val | PATCH_REQUEST)
```

##### `0xB82E` OCP_PHY_LOCK [Private]

- **Domain**: SRAM/indirect  **Access width**: dword  **Attribute**: Private
- **Function**: PHY patch lock.PATCH_LOCK lock patch loading status.

| Bit fields | value |
| --- | --- |
| PATCH_LOCK | BIT(0) |

**Example**

```python
# Read OCP_PHY_LOCK @ 0xB82E (SRAM/indirect, dword access)
raw = ocp_read(0xB82E, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Set PATCH_LOCK (read-modify-write, keeping other bits unchanged)
ocp_write(0xB82E, MCU_USB, BE_DWORD, val | PATCH_LOCK)
```

##### `0xB87C` OCP_SRAM2_ADDR [Private]

- **Domain**: SRAM/indirect  **Access width**: dword  **Attribute**: Private
- **Function**: Second group PHY SRAM indirect access address.

**Example**

```python
# Read OCP_SRAM2_ADDR @ 0xB87C (SRAM/indirect, dword access)
raw = ocp_read(0xB87C, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Write back (PRV)
ocp_write(0xB87C, MCU_USB, BE_DWORD, val)
```

##### `0xB87E` OCP_SRAM2_DATA [Private]

- **Domain**: SRAM/indirect  **Access width**: dword  **Attribute**: Private
- **Function**: Second group PHY SRAM indirect access data.

**Example**

```python
# Read OCP_SRAM2_DATA @ 0xB87E (SRAM/indirect, dword access)
raw = ocp_read(0xB87E, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Write back (PRV)
ocp_write(0xB87E, MCU_USB, BE_DWORD, val)
```

##### `0xD284` USB_GPHY_CTRL [Private]

- **Domain**: USB  **Access width**: word  **Attribute**: Private
- **Function**: GPHY control. GPHY_PATCH_DONE = patch done; BYPASS_FLASH = bypass Flash; BACKUP_RESTRORE = restore from backup.

| Bit fields | value |
| --- | --- |
| GPHY_PATCH_DONE | BIT(2) |
| BYPASS_FLASH | BIT(5) |
| BACKUP_RESTRORE | BIT(6) |

**Example**

```python
# Read USB_GPHY_CTRL @ 0xD284 (USB, word access)
raw = ocp_read(0xD284, MCU_USB, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# Set GPHY_PATCH_DONE (read-modify-write, keeping other bits unchanged)
ocp_write(0xD284, MCU_USB, BE_WORD, val | GPHY_PATCH_DONE)
```

##### `0xD398` PLA_EXTRA_STATUS [Private]

- **Domain**: PLA (Ethernet)  **Access width**: word  **Attribute**: Private
- **Function**: extra status.CUR_LINK_OK link normal; LINK_CHANGE_FLAG link change; U3P3_CHECK_EN; POLL_LINK_CHG.

| Bit fields | value |
| --- | --- |
| CUR_LINK_OK | BIT(15) |
| U3P3_CHECK_EN | BIT(7) |
| LINK_CHANGE_FLAG | BIT(8) |
| POLL_LINK_CHG | BIT(0) |

**Example**

```python
# Read PLA_EXTRA_STATUS @ 0xD398 (PLA (Ethernet), word access)
raw = ocp_read(0xD398, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# Set CUR_LINK_OK (read-modify-write, keeping other bits unchanged)
ocp_write(0xD398, MCU_PLA, BE_WORD, val | CUR_LINK_OK)
```

##### `0xD3AE` PLA_GPHY_CTRL [Private]

- **Domain**: PLA (Ethernet)  **Access width**: word  **Attribute**: Private
- **Function**: GPHY control. GPHY_FLASH indicates external SPI Flash is present.

| Bit fields | value |
| --- | --- |
| GPHY_FLASH | BIT(1) |

**Example**

```python
# Read PLA_GPHY_CTRL @ 0xD3AE (PLA (Ethernet), word access)
raw = ocp_read(0xD3AE, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# Set GPHY_FLASH (read-modify-write, keeping other bits unchanged)
ocp_write(0xD3AE, MCU_PLA, BE_WORD, val | GPHY_FLASH)
```

##### `0xD630` USB_TGPHY_ADDR [Private]

- **Domain**: USB  **Access width**: word  **Attribute**: Private
- **Function**: 2.5G/high speed PHY(tgphy) indirect access address.

**Example**

```python
# Read USB_TGPHY_ADDR @ 0xD630 (USB, word access)
raw = ocp_read(0xD630, MCU_USB, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# Write back (PRV)
ocp_write(0xD630, MCU_USB, BE_WORD, val)
```

##### `0xD632` USB_TGPHY_DATA [Private]

- **Domain**: USB  **Access width**: word  **Attribute**: Private
- **Function**: tgphy indirect access data.

**Example**

```python
# Read USB_TGPHY_DATA @ 0xD632 (USB, word access)
raw = ocp_read(0xD632, MCU_USB, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# Write back (PRV)
ocp_write(0xD632, MCU_USB, BE_WORD, val)
```

##### `0xD634` USB_TGPHY_CMD [Private]

- **Domain**: USB  **Access width**: word  **Attribute**: Private
- **Function**: tgphy access command.TGPHY_CMD_BUSY/WR busy and write control.

| Bit fields | value |
| --- | --- |
| TGPHY_CMD_BUSY | BIT(0) |
| TGPHY_CMD_WR | BIT(1) |

**Example**

```python
# Read USB_TGPHY_CMD @ 0xD634 (USB, word access)
raw = ocp_read(0xD634, MCU_USB, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# Set TGPHY_CMD_BUSY (read-modify-write, keeping other bits unchanged)
ocp_write(0xD634, MCU_USB, BE_WORD, val | TGPHY_CMD_BUSY)
```

##### `0xDC48` PLA_PKG_DET [Private]

- **Domain**: PLA (Ethernet)  **Access width**: dword  **Attribute**: Private
- **Function**: Package detection. PKG_MASK extracts package ID (e.g. distinguishing QFN68/QFN100).

| Bit fields | value |
| --- | --- |
| PKG_MASK | 0x1e |

**Example**

```python
# Read PLA_PKG_DET @ 0xDC48 (PLA (Ethernet), dword access)
raw = ocp_read(0xDC48, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Set PKG_MASK (read-modify-write, keeping other bits unchanged)
ocp_write(0xDC48, MCU_PLA, BE_DWORD, val | PKG_MASK)
```

##### `0xDC6A` PLA_POL_GPIO_CTRL [Private]

- **Domain**: PLA (Ethernet)  **Access width**: word  **Attribute**: Private
- **Function**: GPIO/PHY patch control. POL_GPHY_PATCH triggers PHY patch; DACK_DET_EN = acknowledge detection.

| Bit fields | value |
| --- | --- |
| DACK_DET_EN | BIT(15) |
| POL_GPHY_PATCH | BIT(4) |

**Example**

```python
# Read PLA_POL_GPIO_CTRL @ 0xDC6A (PLA (Ethernet), word access)
raw = ocp_read(0xDC6A, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# Set DACK_DET_EN (read-modify-write, keeping other bits unchanged)
ocp_write(0xDC6A, MCU_PLA, BE_WORD, val | DACK_DET_EN)
```

##### `0xDE00` PLA_PHYAR [Public]

- **Domain**: PLA (Ethernet)  **Access width**: dword  **Attribute**: Public
- **Function**: PHY access register (MDIO); writing PHYAR_FLAG triggers Clause 22 register read/write on the internal PHY.

| Bit fields | value |
| --- | --- |
| PHYAR_FLAG | 0x80000000 |

**Example**

```python
# Read PLA_PHYAR @ 0xDE00 (PLA (Ethernet), dword access)
raw = ocp_read(0xDE00, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Set PHYAR_FLAG (read-modify-write, keeping other bits unchanged)
ocp_write(0xDE00, MCU_PLA, BE_DWORD, val | PHYAR_FLAG)
```

##### `0xE022` PLA_GPHY_INTR_IMR [Private]

- **Domain**: PLA (Ethernet)  **Access width**: word  **Attribute**: Private
- **Function**: GPHY interrupt mask.GPHY_STS_MSK status mask; SPEED_DOWN_MSK downshift; SPDWN_RXDV_MSK/SPDWN_LINKCHG_MSK RX ready and link change mask.

| Bit fields | value |
| --- | --- |
| GPHY_STS_MSK | 0x0001 |
| SPEED_DOWN_MSK | 0x0002 |
| SPDWN_RXDV_MSK | 0x0004 |
| SPDWN_LINKCHG_MSK | 0x0008 |

**Example**

```python
# Read PLA_GPHY_INTR_IMR @ 0xE022 (PLA (Ethernet), word access)
raw = ocp_read(0xE022, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# Set GPHY_STS_MSK (read-modify-write, keeping other bits unchanged)
ocp_write(0xE022, MCU_PLA, BE_WORD, val | GPHY_STS_MSK)
```

##### `0xE86C` PLA_OCP_GPHY_BASE [Private]

- **Domain**: PLA (Ethernet)  **Access width**: word  **Attribute**: Private
- **Function**: Page base selection for indirect access to GPHY private registers; works with the 0xB000 window to access vendor PHY extension registers.

**Example**

```python
# Read PLA_OCP_GPHY_BASE @ 0xE86C (PLA (Ethernet), word access)
raw = ocp_read(0xE86C, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# Write back (PRV)
ocp_write(0xE86C, MCU_PLA, BE_WORD, val)
```

##### `0xE8DE` PLA_SFF_STS_7 [Private]

- **Domain**: PLA (Ethernet)  **Access width**: dword  **Attribute**: Private
- **Function**: Special function status. RE_INIT_LL = re-initialise link; MCU_BORW_EN = MCU buffer/read-write enable.

| Bit fields | value |
| --- | --- |
| RE_INIT_LL | 0x8000 |
| MCU_BORW_EN | 0x4000 |

**Example**

```python
# Read PLA_SFF_STS_7 @ 0xE8DE (PLA (Ethernet), dword access)
raw = ocp_read(0xE8DE, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Set RE_INIT_LL (read-modify-write, keeping other bits unchanged)
ocp_write(0xE8DE, MCU_PLA, BE_DWORD, val | RE_INIT_LL)
```

##### `0xE908` PLA_PHYSTATUS [Public]

- **Domain**: PLA (Ethernet)  **Access width**: word  **Attribute**: Public
- **Function**: PHY status register reflecting link, speed, duplex, TX/RX status, etc.

**Example**

```python
# Read PLA_PHYSTATUS @ 0xE908 (PLA (Ethernet), word access)
raw = ocp_read(0xE908, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# Write back (PUB)
ocp_write(0xE908, MCU_PLA, BE_WORD, val)
```

#### G5 Power, clock and power domains (14 items)

##### `0xA430` OCP_POWER_CFG [Private]

- **Domain**: SRAM/indirect  **Access width**: dword  **Attribute**: Private
- **Function**: PHY power configuration. EN_ALDPS enables ALDPS; EN_10M_PLLOFF allows PLL off at 10M; EEE_CLKDIV_EN enables EEE clock divider.

| Bit fields | value |
| --- | --- |
| EEE_CLKDIV_EN | 0x8000 |
| EN_ALDPS | 0x0004 |
| EN_10M_PLLOFF | 0x0001 |

**Example**

```python
# Read OCP_POWER_CFG @ 0xA430 (SRAM/indirect, dword access)
raw = ocp_read(0xA430, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Set EEE_CLKDIV_EN (read-modify-write, keeping other bits unchanged)
ocp_write(0xA430, MCU_USB, BE_DWORD, val | EEE_CLKDIV_EN)
```

##### `0xA442` OCP_DOWN_SPEED [Private]

- **Domain**: SRAM/indirect  **Access width**: dword  **Attribute**: Private
- **Function**: Downshift / clock configuration. EN_EEE_* control EEE at each speed; EN_10M_CLKDIV enables 10M clock divider; EN_10M_BGOFF turns off the 10M bandgap to save power.

| Bit fields | value |
| --- | --- |
| EN_EEE_CMODE | BIT(14) |
| EN_EEE_1000 | BIT(13) |
| EN_EEE_100 | BIT(12) |
| EN_10M_CLKDIV | BIT(11) |
| EN_10M_BGOFF | 0x0080 |

**Example**

```python
# Read OCP_DOWN_SPEED @ 0xA442 (SRAM/indirect, dword access)
raw = ocp_read(0xA442, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Set EN_EEE_CMODE (read-modify-write, keeping other bits unchanged)
ocp_write(0xA442, MCU_USB, BE_DWORD, val | EN_EEE_CMODE)
```

##### `0xC416` OCP_SYSCLK_CFG [Private]

- **Domain**: SRAM/indirect  **Access width**: dword  **Attribute**: Private
- **Function**: System clock configuration; controls system clock divider/gating.

**Example**

```python
# Read OCP_SYSCLK_CFG @ 0xC416 (SRAM/indirect, dword access)
raw = ocp_read(0xC416, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Write back (PRV)
ocp_write(0xC416, MCU_USB, BE_DWORD, val)
```

##### `0xD800` USB_UPS_CTRL [Private]

- **Domain**: USB  **Access width**: dword  **Attribute**: Private
- **Function**: USB power saving (UPS) control. POWER_CUT enables power cut.

| Bit fields | value |
| --- | --- |
| POWER_CUT | 0x0100 |

**Example**

```python
# Read USB_UPS_CTRL @ 0xD800 (USB, dword access)
raw = ocp_read(0xD800, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Set POWER_CUT (read-modify-write, keeping other bits unchanged)
ocp_write(0xD800, MCU_USB, BE_DWORD, val | POWER_CUT)
```

##### `0xD80A` USB_POWER_CUT [Private]

- **Domain**: USB  **Access width**: dword  **Attribute**: Private
- **Function**: Power-cut control. PWR_EN = power enable; PHASE2_EN = second phase; UPS_EN/USP_PREWAKE = power saving and pre-wake.

| Bit fields | value |
| --- | --- |
| PWR_EN | 0x0001 |
| PHASE2_EN | 0x0008 |
| UPS_EN | BIT(4) |
| USP_PREWAKE | BIT(5) |

**Example**

```python
# Read USB_POWER_CUT @ 0xD80A (USB, dword access)
raw = ocp_read(0xD80A, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Set PWR_EN (read-modify-write, keeping other bits unchanged)
ocp_write(0xD80A, MCU_USB, BE_DWORD, val | PWR_EN)
```

##### `0xD81A` USB_MISC_0 [Private]

- **Domain**: USB  **Access width**: word  **Attribute**: Private
- **Function**: Miscellaneous 0. PCUT_STATUS = power-cut status; AD_MASK = analog/power-down mask.

| Bit fields | value |
| --- | --- |
| PCUT_STATUS | 0x0001 |
| AD_MASK | 0xfee0 |

**Example**

```python
# Read USB_MISC_0 @ 0xD81A (USB, word access)
raw = ocp_read(0xD81A, MCU_USB, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# Set PCUT_STATUS (read-modify-write, keeping other bits unchanged)
ocp_write(0xD81A, MCU_USB, BE_WORD, val | PCUT_STATUS)
```

##### `0xD81F` USB_MISC_1 [Private]

- **Domain**: USB  **Access width**: byte  **Attribute**: Private
- **Function**: Miscellaneous 1. BD_MASK/BND_MASK/BL_MASK = various power-down / bonding / blanking masks.

| Bit fields | value |
| --- | --- |
| BD_MASK | BIT(0) |
| BND_MASK | BIT(2) |
| BL_MASK | BIT(3) |

**Example**

```python
# Read USB_MISC_1 @ 0xD81F (USB, byte access)
raw = ocp_read(0xD81F, MCU_USB, BE_BYTE, 1)
val = raw[0]
# Set BD_MASK (read-modify-write, keeping other bits unchanged)
ocp_write(0xD81F, MCU_USB, BE_BYTE, val | BD_MASK)
```

##### `0xD842` USB_UPS_CFG [Private]

- **Domain**: USB  **Access width**: word  **Attribute**: Private
- **Function**: UPS configuration. SAW_CNT_1MS_MASK = 1 ms count; MID_REVERSE = MDI reversal control.

| Bit fields | value |
| --- | --- |
| SAW_CNT_1MS_MASK | 0x0fff |
| MID_REVERSE | BIT(5) |

**Example**

```python
# Read USB_UPS_CFG @ 0xD842 (USB, word access)
raw = ocp_read(0xD842, MCU_USB, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# Set SAW_CNT_1MS_MASK (read-modify-write, keeping other bits unchanged)
ocp_write(0xD842, MCU_USB, BE_WORD, val | SAW_CNT_1MS_MASK)
```

##### `0xD848` USB_UPS_FLAGS [Private]

- **Domain**: USB  **Access width**: dword  **Attribute**: Private
- **Function**: UPS flag bank enabling in one place: tuning, clock divider, ALDPS, per-speed EEE, Green, flow control, etc. (19 flag bits).

| Bit fields | value |
| --- | --- |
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

**Example**

```python
# Read USB_UPS_FLAGS @ 0xD848 (USB, dword access)
raw = ocp_read(0xD848, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Set UPS_FLAGS_R_TUNE (read-modify-write, keeping other bits unchanged)
ocp_write(0xD848, MCU_USB, BE_DWORD, val | UPS_FLAGS_R_TUNE)
```

##### `0xE0C0` PLA_MAC_PWR_CTRL [Private]

- **Domain**: PLA (Ethernet)  **Access width**: word  **Attribute**: Private
- **Function**: MAC power control 1.D3_CLK_GATED_EN D3 clock gating; MCU_CLK_RATIO set MCU clock ratio; ALDPS_SPDWN_RATIO power saving downshift ratio.

| Bit fields | value |
| --- | --- |
| D3_CLK_GATED_EN | 0x00004000 |
| MCU_CLK_RATIO | 0x07010f07 |
| MCU_CLK_RATIO_MASK | 0x0f0f0f0f |
| ALDPS_SPDWN_RATIO | 0x0f87 |

**Example**

```python
# Read PLA_MAC_PWR_CTRL @ 0xE0C0 (PLA (Ethernet), word access)
raw = ocp_read(0xE0C0, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# Set D3_CLK_GATED_EN (read-modify-write, keeping other bits unchanged)
ocp_write(0xE0C0, MCU_PLA, BE_WORD, val | D3_CLK_GATED_EN)
```

##### `0xE0CA` PLA_MAC_PWR_CTRL2 [Private]

- **Domain**: PLA (Ethernet)  **Access width**: dword  **Attribute**: Private
- **Function**: MAC power control 2.MAC_CLK_SPDWN_EN MAC clock downshift; EEE_SPDWN_RATIO EEE downshift ratio.

| Bit fields | value |
| --- | --- |
| EEE_SPDWN_RATIO | 0x8007 |
| MAC_CLK_SPDWN_EN | BIT(15) |
| EEE_SPDWN_RATIO_MASK | 0xff |

**Example**

```python
# Read PLA_MAC_PWR_CTRL2 @ 0xE0CA (PLA (Ethernet), dword access)
raw = ocp_read(0xE0CA, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Set EEE_SPDWN_RATIO (read-modify-write, keeping other bits unchanged)
ocp_write(0xE0CA, MCU_PLA, BE_DWORD, val | EEE_SPDWN_RATIO)
```

##### `0xE0CC` PLA_MAC_PWR_CTRL3 [Private]

- **Domain**: PLA (Ethernet)  **Access width**: dword  **Attribute**: Private
- **Function**: MAC power control 3. Per-event clock slow-down enables: L1/U1U2/SUSPEND/PKT_AVAIL/MCU.

| Bit fields | value |
| --- | --- |
| PLA_MCU_SPDWN_EN | BIT(14) |
| PKT_AVAIL_SPDWN_EN | 0x0100 |
| SUSPEND_SPDWN_EN | 0x0004 |
| U1U2_SPDWN_EN | 0x0002 |
| L1_SPDWN_EN | 0x0001 |

**Example**

```python
# Read PLA_MAC_PWR_CTRL3 @ 0xE0CC (PLA (Ethernet), dword access)
raw = ocp_read(0xE0CC, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Set PLA_MCU_SPDWN_EN (read-modify-write, keeping other bits unchanged)
ocp_write(0xE0CC, MCU_PLA, BE_DWORD, val | PLA_MCU_SPDWN_EN)
```

##### `0xE0CE` PLA_MAC_PWR_CTRL4 [Private]

- **Domain**: PLA (Ethernet)  **Access width**: dword  **Attribute**: Private
- **Function**: MAC power control 4. Multi-level clock/power slow-down: EEE, TP1000/500/100, IDLE, RXDV, PWRSAVE, TX10M idle.

| Bit fields | value |
| --- | --- |
| PWRSAVE_SPDWN_EN | 0x1000 |
| RXDV_SPDWN_EN | 0x0800 |
| TX10MIDLE_EN | 0x0100 |
| IDLE_SPDWN_EN | BIT(6) |
| TP100_SPDWN_EN | 0x0020 |
| TP500_SPDWN_EN | 0x0010 |
| TP1000_SPDWN_EN | 0x0008 |
| EEE_SPDWN_EN | 0x0001 |

**Example**

```python
# Read PLA_MAC_PWR_CTRL4 @ 0xE0CE (PLA (Ethernet), dword access)
raw = ocp_read(0xE0CE, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Set PWRSAVE_SPDWN_EN (read-modify-write, keeping other bits unchanged)
ocp_write(0xE0CE, MCU_PLA, BE_DWORD, val | PWRSAVE_SPDWN_EN)
```

##### `0xE84C` PLA_PHY_PWR [Private]

- **Domain**: PLA (Ethernet)  **Access width**: dword  **Attribute**: Private
- **Function**: PHY power control. TX_10M_IDLE_EN = 10M idle power saving; PFM_PWM_SWITCH = power mode switch; TEST_IO_OFF = test shutoff.

| Bit fields | value |
| --- | --- |
| TX_10M_IDLE_EN | 0x0080 |
| PFM_PWM_SWITCH | 0x0040 |
| TEST_IO_OFF | BIT(4) |

**Example**

```python
# Read PLA_PHY_PWR @ 0xE84C (PLA (Ethernet), dword access)
raw = ocp_read(0xE84C, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Set TX_10M_IDLE_EN (read-modify-write, keeping other bits unchanged)
ocp_write(0xE84C, MCU_PLA, BE_DWORD, val | TX_10M_IDLE_EN)
```

#### G6 USB link low power (LPM) and watchdogs (10 items)

##### `0xB45E` USB_L1_CTRL [Private]

- **Domain**: USB  **Access width**: dword  **Attribute**: Private
- **Function**: USB2.0 L1 link power management control.

**Example**

```python
# Read USB_L1_CTRL @ 0xB45E (USB, dword access)
raw = ocp_read(0xB45E, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Write back (PRV)
ocp_write(0xB45E, MCU_USB, BE_DWORD, val)
```

##### `0xCFD8` USB_LPM_CONFIG [Private]

- **Domain**: USB  **Access width**: dword  **Attribute**: Private
- **Function**: USB link power configuration.LPM_U1U2_EN enable U1/U2 low power.

| Bit fields | value |
| --- | --- |
| LPM_U1U2_EN | BIT(0) |

**Example**

```python
# Read USB_LPM_CONFIG @ 0xCFD8 (USB, dword access)
raw = ocp_read(0xCFD8, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Set LPM_U1U2_EN (read-modify-write, keeping other bits unchanged)
ocp_write(0xCFD8, MCU_USB, BE_DWORD, val | LPM_U1U2_EN)
```

##### `0xCFFF` USB_MISC_2 [Private]

- **Domain**: USB  **Access width**: dword  **Attribute**: Private
- **Function**: miscellaneous 2.UPS_NO_UPS disable UPS; UPS_FORCE_PWR_DOWN force power down.

| Bit fields | value |
| --- | --- |
| UPS_NO_UPS | BIT(7) |
| UPS_FORCE_PWR_DOWN | BIT(0) |

**Example**

```python
# Read USB_MISC_2 @ 0xCFFF (USB, dword access)
raw = ocp_read(0xCFFF, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Set UPS_NO_UPS (read-modify-write, keeping other bits unchanged)
ocp_write(0xCFFF, MCU_USB, BE_DWORD, val | UPS_NO_UPS)
```

##### `0xD32A` USB_SPEED_OPTION [Private]

- **Domain**: USB  **Access width**: word  **Attribute**: Private
- **Function**: Speed / power-down options. RG_PWRDN_EN enables power down; ALL_SPEED_OFF turns off all speeds.

| Bit fields | value |
| --- | --- |
| RG_PWRDN_EN | BIT(8) |
| ALL_SPEED_OFF | BIT(9) |

**Example**

```python
# Read USB_SPEED_OPTION @ 0xD32A (USB, word access)
raw = ocp_read(0xD32A, MCU_USB, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# Set RG_PWRDN_EN (read-modify-write, keeping other bits unchanged)
ocp_write(0xD32A, MCU_USB, BE_WORD, val | RG_PWRDN_EN)
```

##### `0xD41A` USB_LPM_CTRL [Private]

- **Domain**: USB  **Access width**: byte  **Attribute**: Private
- **Function**: USB LPM control. LPM_TIMER selects 500 us/1 ms/500 ms timing; FIFO_EMPTY_1FB; ROK_EXIT_LPM exits as soon as RX ready.

| Bit fields | value |
| --- | --- |
| FIFO_EMPTY_1FB | 0x30 |
| LPM_TIMER_MASK | 0x0c |
| LPM_TIMER_500MS | 0x04 |
| LPM_TIMER_1MS | 0x08 |
| LPM_TIMER_500US | 0x0c |
| ROK_EXIT_LPM | 0x02 |

**Example**

```python
# Read USB_LPM_CTRL @ 0xD41A (USB, byte access)
raw = ocp_read(0xD41A, MCU_USB, BE_BYTE, 1)
val = raw[0]
# Set FIFO_EMPTY_1FB (read-modify-write, keeping other bits unchanged)
ocp_write(0xD41A, MCU_USB, BE_BYTE, val | FIFO_EMPTY_1FB)
```

##### `0xD432` USB_PM_CTRL_STATUS [Private]

- **Domain**: USB  **Access width**: dword  **Attribute**: Private
- **Function**: power management control/status.RESUME_INDICATE resume indicate.

| Bit fields | value |
| --- | --- |
| RESUME_INDICATE | 0x0001 |

**Example**

```python
# Read USB_PM_CTRL_STATUS @ 0xD432 (USB, dword access)
raw = ocp_read(0xD432, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Set RESUME_INDICATE (read-modify-write, keeping other bits unchanged)
ocp_write(0xD432, MCU_USB, BE_DWORD, val | RESUME_INDICATE)
```

##### `0xD4DA` USB_U1U2_TIMER [Private]

- **Domain**: USB  **Access width**: word  **Attribute**: Private
- **Function**: U1/U2 low power timer.

**Example**

```python
# Read USB_U1U2_TIMER @ 0xD4DA (USB, word access)
raw = ocp_read(0xD4DA, MCU_USB, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# Write back (PRV)
ocp_write(0xD4DA, MCU_USB, BE_WORD, val)
```

##### `0xE404` USB_WDT1_CTRL [Private]

- **Domain**: USB  **Access width**: byte  **Attribute**: Private
- **Function**: Watchdog timer 1 control. WTD1_EN enables it, used for link/suspend timeout monitoring.

| Bit fields | value |
| --- | --- |
| WTD1_EN | BIT(0) |

**Example**

```python
# Read USB_WDT1_CTRL @ 0xE404 (USB, byte access)
raw = ocp_read(0xE404, MCU_USB, BE_BYTE, 1)
val = raw[0]
# Set WTD1_EN (read-modify-write, keeping other bits unchanged)
ocp_write(0xE404, MCU_USB, BE_BYTE, val | WTD1_EN)
```

##### `0xE428` PLA_WDT6_CTRL [Private]

- **Domain**: PLA (Ethernet)  **Access width**: word  **Attribute**: Private
- **Function**: Watchdog timer 6 control. WDT6_SET_MODE sets operating mode.

| Bit fields | value |
| --- | --- |
| WDT6_SET_MODE | 0x0010 |

**Example**

```python
# Read PLA_WDT6_CTRL @ 0xE428 (PLA (Ethernet), word access)
raw = ocp_read(0xE428, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# Set WDT6_SET_MODE (read-modify-write, keeping other bits unchanged)
ocp_write(0xE428, MCU_PLA, BE_WORD, val | WDT6_SET_MODE)
```

##### `0xE43C` USB_WDT11_CTRL [Private]

- **Domain**: USB  **Access width**: dword  **Attribute**: Private
- **Function**: Watchdog timer 11 control. TIMER11_EN enables it.

| Bit fields | value |
| --- | --- |
| TIMER11_EN | 0x0001 |

**Example**

```python
# Read USB_WDT11_CTRL @ 0xE43C (USB, dword access)
raw = ocp_read(0xE43C, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Set TIMER11_EN (read-modify-write, keeping other bits unchanged)
ocp_write(0xE43C, MCU_USB, BE_DWORD, val | TIMER11_EN)
```

#### G7 Wake-up / WOL / remote wake (7 items)

##### `0xC0B6` PLA_CFG_WOL [Public]

- **Domain**: PLA (Ethernet)  **Access width**: word  **Attribute**: Public
- **Function**: WOL configuration.MAGIC_EN enable Magic Packet wake.

| Bit fields | value |
| --- | --- |
| MAGIC_EN | 0x0001 |

**Example**

```python
# Read PLA_CFG_WOL @ 0xC0B6 (PLA (Ethernet), word access)
raw = ocp_read(0xC0B6, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# Set MAGIC_EN (read-modify-write, keeping other bits unchanged)
ocp_write(0xC0B6, MCU_PLA, BE_WORD, val | MAGIC_EN)
```

##### `0xC0BC` PLA_TEREDO_CFG [Private]

- **Domain**: PLA (Ethernet)  **Access width**: byte  **Attribute**: Private
- **Function**: Teredo tunnelling configuration. TEREDO_SEL = select; WAKE_MASK/RS_EVENT_MASK = wake and event; OOB_TEREDO_EN = out-of-band enable.

| Bit fields | value |
| --- | --- |
| TEREDO_SEL | 0x8000 |
| TEREDO_WAKE_MASK | 0x7f00 |
| TEREDO_RS_EVENT_MASK | 0x00fe |
| OOB_TEREDO_EN | 0x0001 |

**Example**

```python
# Read PLA_TEREDO_CFG @ 0xC0BC (PLA (Ethernet), byte access)
raw = ocp_read(0xC0BC, MCU_PLA, BE_BYTE, 1)
val = raw[0]
# Set TEREDO_SEL (read-modify-write, keeping other bits unchanged)
ocp_write(0xC0BC, MCU_PLA, BE_BYTE, val | TEREDO_SEL)
```

##### `0xC0C4` PLA_TEREDO_WAKE_BASE [Private]

- **Domain**: PLA (Ethernet)  **Access width**: word  **Attribute**: Private
- **Function**: Teredo wake base address register.

**Example**

```python
# Read PLA_TEREDO_WAKE_BASE @ 0xC0C4 (PLA (Ethernet), word access)
raw = ocp_read(0xC0C4, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# Write back (PRV)
ocp_write(0xC0C4, MCU_PLA, BE_WORD, val)
```

##### `0xD2CC` PLA_TEREDO_TIMER [Private]

- **Domain**: PLA (Ethernet)  **Access width**: dword  **Attribute**: Private
- **Function**: Teredo timer.

**Example**

```python
# Read PLA_TEREDO_TIMER @ 0xD2CC (PLA (Ethernet), dword access)
raw = ocp_read(0xD2CC, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Write back (PRV)
ocp_write(0xD2CC, MCU_PLA, BE_DWORD, val)
```

##### `0xD2E8` PLA_REALWOW_TIMER [Private]

- **Domain**: PLA (Ethernet)  **Access width**: word  **Attribute**: Private
- **Function**: RealWoW remote wake timer (NAT traversal keep-alive / wake).

**Example**

```python
# Read PLA_REALWOW_TIMER @ 0xD2E8 (PLA (Ethernet), word access)
raw = ocp_read(0xD2E8, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# Write back (PRV)
ocp_write(0xD2E8, MCU_PLA, BE_WORD, val)
```

##### `0xE007` PLA_LWAKE_CTRL_REG [Private]

- **Domain**: PLA (Ethernet)  **Access width**: dword  **Attribute**: Private
- **Function**: LAN wake pin control.LANWAKE_PIN configuration LANWAKEB output.

| Bit fields | value |
| --- | --- |
| LANWAKE_PIN | BIT(7) |

**Example**

```python
# Read PLA_LWAKE_CTRL_REG @ 0xE007 (PLA (Ethernet), dword access)
raw = ocp_read(0xE007, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Set LANWAKE_PIN (read-modify-write, keeping other bits unchanged)
ocp_write(0xE007, MCU_PLA, BE_DWORD, val | LANWAKE_PIN)
```

##### `0xE080` PLA_EEEP_CR [Private]

- **Domain**: PLA (Ethernet)  **Access width**: dword  **Attribute**: Private
- **Function**: EEPROM/wake control.EEEP_CR_EEEP_TX transmit related EEPROM control.

| Bit fields | value |
| --- | --- |
| EEEP_CR_EEEP_TX | 0x0002 |

**Example**

```python
# Read PLA_EEEP_CR @ 0xE080 (PLA (Ethernet), dword access)
raw = ocp_read(0xE080, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Set EEEP_CR_EEEP_TX (read-modify-write, keeping other bits unchanged)
ocp_write(0xE080, MCU_PLA, BE_DWORD, val | EEEP_CR_EEEP_TX)
```

#### G8 EEE (Energy-Efficient Ethernet) (12 items)

##### `0xA41A` OCP_EEE_AR [Private]

- **Domain**: SRAM/indirect  **Access width**: dword  **Attribute**: Private
- **Function**: EEE indirect access register.FUN_ADDR select address, FUN_DATA select data window, used for EEE sub- register indirect read/write.

| Bit fields | value |
| --- | --- |
| FUN_ADDR | 0x0000 |
| FUN_DATA | 0x4000 |

**Example**

```python
# Read OCP_EEE_AR @ 0xA41A (SRAM/indirect, dword access)
raw = ocp_read(0xA41A, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Set FUN_ADDR (read-modify-write, keeping other bits unchanged)
ocp_write(0xA41A, MCU_USB, BE_DWORD, val | FUN_ADDR)
```

##### `0xA41C` OCP_EEE_DATA [Private]

- **Domain**: SRAM/indirect  **Access width**: dword  **Attribute**: Private
- **Function**: EEE indirect access data register, works with OCP_EEE_AR read/write EEE parameters.

**Example**

```python
# Read OCP_EEE_DATA @ 0xA41C (SRAM/indirect, dword access)
raw = ocp_read(0xA41C, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Write back (PRV)
ocp_write(0xA41C, MCU_USB, BE_DWORD, val)
```

##### `0xA432` OCP_EEE_CFG [Private]

- **Domain**: SRAM/indirect  **Access width**: dword  **Attribute**: Private
- **Function**: EEE configuration. EEE10_EN enables 10M EEE; CTAP_SHORT_EN enables cable-tap/short-reach detection.

| Bit fields | value |
| --- | --- |
| CTAP_SHORT_EN | 0x0040 |
| EEE10_EN | 0x0010 |

**Example**

```python
# Read OCP_EEE_CFG @ 0xA432 (SRAM/indirect, dword access)
raw = ocp_read(0xA432, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Set CTAP_SHORT_EN (read-modify-write, keeping other bits unchanged)
ocp_write(0xA432, MCU_USB, BE_DWORD, val | CTAP_SHORT_EN)
```

##### `0xA5C4` OCP_EEE_ABLE [Private]

- **Domain**: SRAM/indirect  **Access width**: dword  **Attribute**: Private
- **Function**: Local EEE capability register (supported speed capabilities).

**Example**

```python
# Read OCP_EEE_ABLE @ 0xA5C4 (SRAM/indirect, dword access)
raw = ocp_read(0xA5C4, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Write back (PRV)
ocp_write(0xA5C4, MCU_USB, BE_DWORD, val)
```

##### `0xA5D0` OCP_EEE_ADV [Private]

- **Domain**: SRAM/indirect  **Access width**: dword  **Attribute**: Private
- **Function**: EEE advertise (advertise) register, auto-negotiation advertise EEE capability.

**Example**

```python
# Read OCP_EEE_ADV @ 0xA5D0 (SRAM/indirect, dword access)
raw = ocp_read(0xA5D0, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Write back (PRV)
ocp_write(0xA5D0, MCU_USB, BE_DWORD, val)
```

##### `0xA5D2` OCP_EEE_LPABLE [Private]

- **Domain**: SRAM/indirect  **Access width**: dword  **Attribute**: Private
- **Function**: link partner EEE capability (link partner ability) register.

**Example**

```python
# Read OCP_EEE_LPABLE @ 0xA5D2 (SRAM/indirect, dword access)
raw = ocp_read(0xA5D2, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Write back (PRV)
ocp_write(0xA5D2, MCU_USB, BE_DWORD, val)
```

##### `0xA6D0` OCP_EEE_LPABLE2 [Private]

- **Domain**: SRAM/indirect  **Access width**: dword  **Attribute**: Private
- **Function**: Second group link-partner EEE capabilities (high-speed page).

**Example**

```python
# Read OCP_EEE_LPABLE2 @ 0xA6D0 (SRAM/indirect, dword access)
raw = ocp_read(0xA6D0, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Write back (PRV)
ocp_write(0xA6D0, MCU_USB, BE_DWORD, val)
```

##### `0xA6D4` OCP_EEE_ADV2 [Private]

- **Domain**: SRAM/indirect  **Access width**: dword  **Attribute**: Private
- **Function**: Second group EEE advertisement (high-speed page).

**Example**

```python
# Read OCP_EEE_ADV2 @ 0xA6D4 (SRAM/indirect, dword access)
raw = ocp_read(0xA6D4, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Write back (PRV)
ocp_write(0xA6D4, MCU_USB, BE_DWORD, val)
```

##### `0xA6EC` OCP_EEE_ABLE2 [Private]

- **Domain**: SRAM/indirect  **Access width**: dword  **Attribute**: Private
- **Function**: Second group local EEE capabilities (high-speed page).

**Example**

```python
# Read OCP_EEE_ABLE2 @ 0xA6EC (SRAM/indirect, dword access)
raw = ocp_read(0xA6EC, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Write back (PRV)
ocp_write(0xA6EC, MCU_USB, BE_DWORD, val)
```

##### `0xE040` PLA_EEE_CR [Public]

- **Domain**: PLA (Ethernet)  **Access width**: dword  **Attribute**: Public
- **Function**: EEE control.EEE_RX_EN/EEE_TX_EN enable receive/transmit power saving.

| Bit fields | value |
| --- | --- |
| EEE_RX_EN | 0x0001 |
| EEE_TX_EN | 0x0002 |

**Example**

```python
# Read PLA_EEE_CR @ 0xE040 (PLA (Ethernet), dword access)
raw = ocp_read(0xE040, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Set EEE_RX_EN (read-modify-write, keeping other bits unchanged)
ocp_write(0xE040, MCU_PLA, BE_DWORD, val | EEE_RX_EN)
```

##### `0xE04C` PLA_EEE_TXTWSYS [Private]

- **Domain**: PLA (Ethernet)  **Access width**: word  **Attribute**: Private
- **Function**: EEE TWSI / system transmit timer.

**Example**

```python
# Read PLA_EEE_TXTWSYS @ 0xE04C (PLA (Ethernet), word access)
raw = ocp_read(0xE04C, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# Write back (PRV)
ocp_write(0xE04C, MCU_PLA, BE_WORD, val)
```

##### `0xE058` PLA_EEE_TXTWSYS_2P5G [Private]

- **Domain**: PLA (Ethernet)  **Access width**: word  **Attribute**: Private
- **Function**: 2.5G speed EEE transmit timer.

**Example**

```python
# Read PLA_EEE_TXTWSYS_2P5G @ 0xE058 (PLA (Ethernet), word access)
raw = ocp_read(0xE058, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# Write back (PRV)
ocp_write(0xE058, MCU_PLA, BE_WORD, val)
```

#### G9 USB/analog PHY, AFE and ADC (14 items)

##### `0xB41E` USB_USB2PHY [Private]

- **Domain**: USB  **Access width**: dword  **Attribute**: Private
- **Function**: USB 2.0 PHY control. USB2PHY_SUSPEND suspends the PHY; USB2PHY_L1 enters L1 low power.

| Bit fields | value |
| --- | --- |
| USB2PHY_SUSPEND | 0x0001 |
| USB2PHY_L1 | 0x0002 |

**Example**

```python
# Read USB_USB2PHY @ 0xB41E (USB, dword access)
raw = ocp_read(0xB41E, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Set USB2PHY_SUSPEND (read-modify-write, keeping other bits unchanged)
ocp_write(0xB41E, MCU_USB, BE_DWORD, val | USB2PHY_SUSPEND)
```

##### `0xB426` USB_SSPHYLINK1 [Private]

- **Domain**: USB  **Access width**: dword  **Attribute**: Private
- **Function**: SuperSpeed PHY link control 1. DELAY_PHY_PWR_CHG delays PHY power switching for stability.

| Bit fields | value |
| --- | --- |
| DELAY_PHY_PWR_CHG | BIT(1) |

**Example**

```python
# Read USB_SSPHYLINK1 @ 0xB426 (USB, dword access)
raw = ocp_read(0xB426, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Set DELAY_PHY_PWR_CHG (read-modify-write, keeping other bits unchanged)
ocp_write(0xB426, MCU_USB, BE_DWORD, val | DELAY_PHY_PWR_CHG)
```

##### `0xB428` USB_SSPHYLINK2 [Private]

- **Domain**: USB  **Access width**: word  **Attribute**: Private
- **Function**: SuperSpeed PHY link control 2. pwd_dn_scale_mask sets power-down ratio parameter.

| Bit fields | value |
| --- | --- |
| pwd_dn_scale_mask | 0x3ffe |

**Example**

```python
# Read USB_SSPHYLINK2 @ 0xB428 (USB, word access)
raw = ocp_read(0xB428, MCU_USB, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# Set pwd_dn_scale_mask (read-modify-write, keeping other bits unchanged)
ocp_write(0xB428, MCU_USB, BE_WORD, val | pwd_dn_scale_mask)
```

##### `0xB460` USB_U2P3_CTRL [Private]

- **Domain**: USB  **Access width**: dword  **Attribute**: Private
- **Function**: USB2-PHY3/U2P3 power control. U2P3_ENABLE enables this power domain; RX_DETECT8 = receiver detection.

| Bit fields | value |
| --- | --- |
| U2P3_ENABLE | 0x0001 |
| RX_DETECT8 | BIT(3) |

**Example**

```python
# Read USB_U2P3_CTRL @ 0xB460 (USB, dword access)
raw = ocp_read(0xB460, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Set U2P3_ENABLE (read-modify-write, keeping other bits unchanged)
ocp_write(0xB460, MCU_USB, BE_DWORD, val | U2P3_ENABLE)
```

##### `0xB808` USB_DEV_STAT [Public]

- **Domain**: USB  **Access width**: dword  **Attribute**: Public
- **Function**: USB device connection status. STAT_SPEED_MASK extracts current USB speed: HIGH, FULL, etc.

| Bit fields | value |
| --- | --- |
| STAT_SPEED_MASK | 0x0006 |
| STAT_SPEED_HIGH | 0x0000 |
| STAT_SPEED_FULL | 0x0002 |

**Example**

```python
# Read USB_DEV_STAT @ 0xB808 (USB, dword access)
raw = ocp_read(0xB808, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Set STAT_SPEED_MASK (read-modify-write, keeping other bits unchanged)
ocp_write(0xB808, MCU_USB, BE_DWORD, val | STAT_SPEED_MASK)
```

##### `0xBC06` OCP_ADC_CFG [Private]

- **Domain**: SRAM/indirect  **Access width**: dword  **Attribute**: Private
- **Function**: ADC analog front-end configuration. ADC_EN enables ADC; CKADSEL_L = clock/ADC select; EN_EMI_L reduces EMI.

| Bit fields | value |
| --- | --- |
| CKADSEL_L | 0x0100 |
| ADC_EN | 0x0080 |
| EN_EMI_L | 0x0040 |

**Example**

```python
# Read OCP_ADC_CFG @ 0xBC06 (SRAM/indirect, dword access)
raw = ocp_read(0xBC06, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Set CKADSEL_L (read-modify-write, keeping other bits unchanged)
ocp_write(0xBC06, MCU_USB, BE_DWORD, val | CKADSEL_L)
```

##### `0xBCFC` OCP_ADC_IOFFSET [Private]

- **Domain**: SRAM/indirect  **Access width**: dword  **Attribute**: Private
- **Function**: ADC current bias offset calibration register.

**Example**

```python
# Read OCP_ADC_IOFFSET @ 0xBCFC (SRAM/indirect, dword access)
raw = ocp_read(0xBCFC, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Write back (PRV)
ocp_write(0xBCFC, MCU_USB, BE_DWORD, val)
```

##### `0xD388` PLA_UPHY_TIMER [Private]

- **Domain**: PLA (Ethernet)  **Access width**: word  **Attribute**: Private
- **Function**: USB PHY timer.

**Example**

```python
# Read PLA_UPHY_TIMER @ 0xD388 (PLA (Ethernet), word access)
raw = ocp_read(0xD388, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# Write back (PRV)
ocp_write(0xD388, MCU_PLA, BE_WORD, val)
```

##### `0xD406` USB_USB_CTRL [Private]

- **Domain**: USB  **Access width**: dword  **Attribute**: Private
- **Function**: USB control. CDC_ECM_EN enables ECM; RX_AGG_DISABLE disables aggregation; RX_ZERO_EN; RX_HDR32_EN 32-bit header; RX_END_TRANSFER_EN end transfer.

| Bit fields | value |
| --- | --- |
| CDC_ECM_EN | BIT(3) |
| RX_AGG_DISABLE | 0x0010 |
| RX_ZERO_EN | 0x0080 |
| RX_HDR32_EN | BIT(10) |
| RX_END_TRANSFER_EN | BIT(11) |

**Example**

```python
# Read USB_USB_CTRL @ 0xD406 (USB, dword access)
raw = ocp_read(0xD406, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Set CDC_ECM_EN (read-modify-write, keeping other bits unchanged)
ocp_write(0xD406, MCU_USB, BE_DWORD, val | CDC_ECM_EN)
```

##### `0xD408` USB_PHY_CTRL [Private]

- **Domain**: USB  **Access width**: dword  **Attribute**: Private
- **Function**: USB PHY control register.

**Example**

```python
# Read USB_PHY_CTRL @ 0xD408 (USB, dword access)
raw = ocp_read(0xD408, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Write back (PRV)
ocp_write(0xD408, MCU_USB, BE_DWORD, val)
```

##### `0xD480` USB_UPHY3_MDCMDIO [Private]

- **Domain**: USB  **Access width**: dword  **Attribute**: Private
- **Function**: USB PHY3 MDCMDIO interface control.

**Example**

```python
# Read USB_UPHY3_MDCMDIO @ 0xD480 (USB, dword access)
raw = ocp_read(0xD480, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Write back (PRV)
ocp_write(0xD480, MCU_USB, BE_DWORD, val)
```

##### `0xD490` USB_TOLERANCE [Private]

- **Domain**: USB  **Access width**: dword  **Attribute**: Private
- **Function**: Electrical tolerance / signal compensation configuration.

**Example**

```python
# Read USB_TOLERANCE @ 0xD490 (USB, dword access)
raw = ocp_read(0xD490, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Write back (PRV)
ocp_write(0xD490, MCU_USB, BE_DWORD, val)
```

##### `0xD824` USB_AFE_CTRL2 [Private]

- **Domain**: USB  **Access width**: dword  **Attribute**: Private
- **Function**: Analog front-end control 2. SEN_VAL_MASK = sense value; SEN_VAL_NORMAL = normal detection; SEL_RXIDLE = select RX idle.

| Bit fields | value |
| --- | --- |
| SEN_VAL_MASK | 0xf800 |
| SEN_VAL_NORMAL | 0xa000 |
| SEL_RXIDLE | 0x0100 |

**Example**

```python
# Read USB_AFE_CTRL2 @ 0xD824 (USB, dword access)
raw = ocp_read(0xD824, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Set SEN_VAL_MASK (read-modify-write, keeping other bits unchanged)
ocp_write(0xD824, MCU_USB, BE_DWORD, val | SEN_VAL_MASK)
```

##### `0xD826` USB_UPHY_XTAL [Private]

- **Domain**: USB  **Access width**: dword  **Attribute**: Private
- **Function**: USB PHY / crystal control. OOBS_POLLING = out-of-band polling.

| Bit fields | value |
| --- | --- |
| OOBS_POLLING | BIT(8) |

**Example**

```python
# Read USB_UPHY_XTAL @ 0xD826 (USB, dword access)
raw = ocp_read(0xD826, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Set OOBS_POLLING (read-modify-write, keeping other bits unchanged)
ocp_write(0xD826, MCU_USB, BE_DWORD, val | OOBS_POLLING)
```

#### G10 Data aggregation / DMA / BMU (24 items)

##### `0xB464` USB_CSR_DUMMY1 [Private]

- **Domain**: USB  **Access width**: dword  **Attribute**: Private
- **Function**: CSR test/function register 1. DYNAMIC_BURST enables dynamic burst transfers to improve bus efficiency.

| Bit fields | value |
| --- | --- |
| DYNAMIC_BURST | 0x0001 |

**Example**

```python
# Read USB_CSR_DUMMY1 @ 0xB464 (USB, dword access)
raw = ocp_read(0xB464, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Set DYNAMIC_BURST (read-modify-write, keeping other bits unchanged)
ocp_write(0xB464, MCU_USB, BE_DWORD, val | DYNAMIC_BURST)
```

##### `0xB466` USB_CSR_DUMMY2 [Private]

- **Domain**: USB  **Access width**: dword  **Attribute**: Private
- **Function**: CSR test/Function register 2.EP4_FULL_FC enable endpoint full flow control.

| Bit fields | value |
| --- | --- |
| EP4_FULL_FC | 0x0001 |

**Example**

```python
# Read USB_CSR_DUMMY2 @ 0xB466 (USB, dword access)
raw = ocp_read(0xB466, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Set EP4_FULL_FC (read-modify-write, keeping other bits unchanged)
ocp_write(0xB466, MCU_USB, BE_DWORD, val | EP4_FULL_FC)
```

##### `0xCBF8` USB_CONNECT_TIMER [Private]

- **Domain**: USB  **Access width**: word  **Attribute**: Private
- **Function**: connection timer.

**Example**

```python
# Read USB_CONNECT_TIMER @ 0xCBF8 (USB, word access)
raw = ocp_read(0xCBF8, MCU_USB, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# Write back (PRV)
ocp_write(0xCBF8, MCU_USB, BE_WORD, val)
```

##### `0xCBFC` USB_MSC_TIMER [Private]

- **Domain**: USB  **Access width**: word  **Attribute**: Private
- **Function**: MSC (auto-install / mass storage) timer.

**Example**

```python
# Read USB_MSC_TIMER @ 0xCBFC (USB, word access)
raw = ocp_read(0xCBFC, MCU_USB, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# Write back (PRV)
ocp_write(0xCBFC, MCU_USB, BE_WORD, val)
```

##### `0xCFC0` USB_BURST_SIZE [Private]

- **Domain**: USB  **Access width**: word  **Attribute**: Private
- **Function**: Burst transfer size configuration.

**Example**

```python
# Read USB_BURST_SIZE @ 0xCFC0 (USB, word access)
raw = ocp_read(0xCFC0, MCU_USB, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# Write back (PRV)
ocp_write(0xCFC0, MCU_USB, BE_WORD, val)
```

##### `0xCFEE` USB_ECM_OPTION [Private]

- **Domain**: USB  **Access width**: dword  **Attribute**: Private
- **Function**: ECM options. BYPASS_MAC_RESET bypasses MAC reset.

| Bit fields | value |
| --- | --- |
| BYPASS_MAC_RESET | BIT(5) |

**Example**

```python
# Read USB_ECM_OPTION @ 0xCFEE (USB, dword access)
raw = ocp_read(0xCFEE, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Set BYPASS_MAC_RESET (read-modify-write, keeping other bits unchanged)
ocp_write(0xCFEE, MCU_USB, BE_DWORD, val | BYPASS_MAC_RESET)
```

##### `0xCFEF` USB_CSTMR [Private]

- **Domain**: USB  **Access width**: byte  **Attribute**: Private
- **Function**: Customer/timer register. FORCE_SUPER forces SuperSpeed.

| Bit fields | value |
| --- | --- |
| FORCE_SUPER | BIT(0) |

**Example**

```python
# Read USB_CSTMR @ 0xCFEF (USB, byte access)
raw = ocp_read(0xCFEF, MCU_USB, BE_BYTE, 1)
val = raw[0]
# Set FORCE_SUPER (read-modify-write, keeping other bits unchanged)
ocp_write(0xCFEF, MCU_USB, BE_BYTE, val | FORCE_SUPER)
```

##### `0xD1A0` PLA_BDC_CR [Private]

- **Domain**: PLA (Ethernet)  **Access width**: dword  **Attribute**: Private
- **Function**: BDC / bulk control. ALDPS_PROXY_MODE = power-saving proxy mode.

| Bit fields | value |
| --- | --- |
| ALDPS_PROXY_MODE | 0x0001 |

**Example**

```python
# Read PLA_BDC_CR @ 0xD1A0 (PLA (Ethernet), dword access)
raw = ocp_read(0xD1A0, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Set ALDPS_PROXY_MODE (read-modify-write, keeping other bits unchanged)
ocp_write(0xD1A0, MCU_PLA, BE_DWORD, val | ALDPS_PROXY_MODE)
```

##### `0xD26B` USB_ECM_OP [Private]

- **Domain**: USB  **Access width**: dword  **Attribute**: Private
- **Function**: ECM operation.EN_ALL_SPEED enable all speed.

| Bit fields | value |
| --- | --- |
| EN_ALL_SPEED | BIT(0) |

**Example**

```python
# Read USB_ECM_OP @ 0xD26B (USB, dword access)
raw = ocp_read(0xD26B, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Set EN_ALL_SPEED (read-modify-write, keeping other bits unchanged)
ocp_write(0xD26B, MCU_USB, BE_DWORD, val | EN_ALL_SPEED)
```

##### `0xD340` USB_FC_TIMER [Private]

- **Domain**: USB  **Access width**: word  **Attribute**: Private
- **Function**: Flow-control timer. CTRL_TIMER_EN enables timing, used for PAUSE/flow-control frame timing.

| Bit fields | value |
| --- | --- |
| CTRL_TIMER_EN | BIT(15) |

**Example**

```python
# Read USB_FC_TIMER @ 0xD340 (USB, word access)
raw = ocp_read(0xD340, MCU_USB, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# Set CTRL_TIMER_EN (read-modify-write, keeping other bits unchanged)
ocp_write(0xD340, MCU_USB, BE_WORD, val | CTRL_TIMER_EN)
```

##### `0xD40A` USB_TX_AGG [Private]

- **Domain**: USB  **Access width**: byte  **Attribute**: Private
- **Function**: transmit aggregation control.TX_AGG_MAX_THRESHOLD aggregation maximum threshold.

| Bit fields | value |
| --- | --- |
| TX_AGG_MAX_THRESHOLD | 0x03 |

**Example**

```python
# Read USB_TX_AGG @ 0xD40A (USB, byte access)
raw = ocp_read(0xD40A, MCU_USB, BE_BYTE, 1)
val = raw[0]
# Set TX_AGG_MAX_THRESHOLD (read-modify-write, keeping other bits unchanged)
ocp_write(0xD40A, MCU_USB, BE_BYTE, val | TX_AGG_MAX_THRESHOLD)
```

##### `0xD40C` USB_RX_BUF_TH [Private]

- **Domain**: USB  **Access width**: dword  **Attribute**: Private
- **Function**: Receive buffer thresholds; sets thresholds and B parameter by USB speed (SS/HS/slow).

| Bit fields | value |
| --- | --- |
| RX_THR_SUPPER | 0x0c350180 |
| RX_THR_HIGH | 0x7a120180 |
| RX_THR_SLOW | 0xffff0180 |
| RX_THR_B | 0x00010001 |

**Example**

```python
# Read USB_RX_BUF_TH @ 0xD40C (USB, dword access)
raw = ocp_read(0xD40C, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Set RX_THR_SUPPER (read-modify-write, keeping other bits unchanged)
ocp_write(0xD40C, MCU_USB, BE_DWORD, val | RX_THR_SUPPER)
```

##### `0xD428` USB_USB_TIMER [Private]

- **Domain**: USB  **Access width**: dword  **Attribute**: Private
- **Function**: USB timer.

**Example**

```python
# Read USB_USB_TIMER @ 0xD428 (USB, dword access)
raw = ocp_read(0xD428, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Write back (PRV)
ocp_write(0xD428, MCU_USB, BE_DWORD, val)
```

##### `0xD42C` USB_RX_EARLY_TIMEOUT [Private]

- **Domain**: USB  **Access width**: word  **Attribute**: Private
- **Function**: RX early timeout / coalescing timer; sets wait time by speed.

| Bit fields | value |
| --- | --- |
| COALESCE_SUPER | 85000U |
| COALESCE_HIGH | 250000U |
| COALESCE_SLOW | 524280U |

**Example**

```python
# Read USB_RX_EARLY_TIMEOUT @ 0xD42C (USB, word access)
raw = ocp_read(0xD42C, MCU_USB, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# Set COALESCE_SUPER (read-modify-write, keeping other bits unchanged)
ocp_write(0xD42C, MCU_USB, BE_WORD, val | COALESCE_SUPER)
```

##### `0xD42E` USB_RX_EARLY_SIZE [Private]

- **Domain**: USB  **Access width**: word  **Attribute**: Private
- **Function**: RX early size threshold.

**Example**

```python
# Read USB_RX_EARLY_SIZE @ 0xD42E (USB, word access)
raw = ocp_read(0xD42E, MCU_USB, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# Write back (PRV)
ocp_write(0xD42E, MCU_USB, BE_WORD, val)
```

##### `0xD432` USB_RX_EXTRA_AGGR_TMR [Private]

- **Domain**: USB  **Access width**: word  **Attribute**: Private
- **Function**: extra receive aggregation timer.

**Example**

```python
# Read USB_RX_EXTRA_AGGR_TMR @ 0xD432 (USB, word access)
raw = ocp_read(0xD432, MCU_USB, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# Write back (PRV)
ocp_write(0xD432, MCU_USB, BE_WORD, val)
```

##### `0xD434` USB_TX_DMA [Private]

- **Domain**: USB  **Access width**: dword  **Attribute**: Private
- **Function**: TX DMA control. TEST_MODE_DISABLE exits test mode; TX_SIZE_ADJUST1 adjusts TX size.

| Bit fields | value |
| --- | --- |
| TEST_MODE_DISABLE | 0x00000001 |
| TX_SIZE_ADJUST1 | 0x00000100 |

**Example**

```python
# Read USB_TX_DMA @ 0xD434 (USB, dword access)
raw = ocp_read(0xD434, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Set TEST_MODE_DISABLE (read-modify-write, keeping other bits unchanged)
ocp_write(0xD434, MCU_USB, BE_DWORD, val | TEST_MODE_DISABLE)
```

##### `0xD437` USB_UPT_RXDMA_OWN [Private]

- **Domain**: USB  **Access width**: byte  **Attribute**: Private
- **Function**: USB RX DMA ownership. OWN_UPDATE/OWN_CLEAR update/clear ownership bits.

| Bit fields | value |
| --- | --- |
| OWN_UPDATE | BIT(0) |
| OWN_CLEAR | BIT(1) |

**Example**

```python
# Read USB_UPT_RXDMA_OWN @ 0xD437 (USB, byte access)
raw = ocp_read(0xD437, MCU_USB, BE_BYTE, 1)
val = raw[0]
# Set OWN_UPDATE (read-modify-write, keeping other bits unchanged)
ocp_write(0xD437, MCU_USB, BE_BYTE, val | OWN_UPDATE)
```

##### `0xD4B0` USB_BMU_RESET [Private]

- **Domain**: USB  **Access width**: dword  **Attribute**: Private
- **Function**: Buffer Management Unit reset. BMU_RESET_EP_IN/OUT reset input/output endpoints.

| Bit fields | value |
| --- | --- |
| BMU_RESET_EP_IN | 0x01 |
| BMU_RESET_EP_OUT | 0x02 |

**Example**

```python
# Read USB_BMU_RESET @ 0xD4B0 (USB, dword access)
raw = ocp_read(0xD4B0, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Set BMU_RESET_EP_IN (read-modify-write, keeping other bits unchanged)
ocp_write(0xD4B0, MCU_USB, BE_DWORD, val | BMU_RESET_EP_IN)
```

##### `0xD4B4` USB_BMU_CONFIG [Private]

- **Domain**: USB  **Access width**: dword  **Attribute**: Private
- **Function**: BMU configuration. ACT_ODMA activates output DMA.

| Bit fields | value |
| --- | --- |
| ACT_ODMA | BIT(1) |

**Example**

```python
# Read USB_BMU_CONFIG @ 0xD4B4 (USB, dword access)
raw = ocp_read(0xD4B4, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Set ACT_ODMA (read-modify-write, keeping other bits unchanged)
ocp_write(0xD4B4, MCU_USB, BE_DWORD, val | ACT_ODMA)
```

##### `0xD4EE` USB_RX_AGGR_NUM [Private]

- **Domain**: USB  **Access width**: dword  **Attribute**: Private
- **Function**: RX aggregation count. RX_AGGR_NUM_MASK = maximum number of aggregated frames.

| Bit fields | value |
| --- | --- |
| RX_AGGR_NUM_MASK | 0x1ff |

**Example**

```python
# Read USB_RX_AGGR_NUM @ 0xD4EE (USB, dword access)
raw = ocp_read(0xD4EE, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Set RX_AGGR_NUM_MASK (read-modify-write, keeping other bits unchanged)
ocp_write(0xD4EE, MCU_USB, BE_DWORD, val | RX_AGGR_NUM_MASK)
```

##### `0xD5D6` USB_ADV_ADDR [Private]

- **Domain**: USB  **Access width**: word  **Attribute**: Private
- **Function**: advanced command address register.

**Example**

```python
# Read USB_ADV_ADDR @ 0xD5D6 (USB, word access)
raw = ocp_read(0xD5D6, MCU_USB, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# Write back (PRV)
ocp_write(0xD5D6, MCU_USB, BE_WORD, val)
```

##### `0xD5D8` USB_ADV_DATA [Private]

- **Domain**: USB  **Access width**: dword  **Attribute**: Private
- **Function**: advanced command data register.

**Example**

```python
# Read USB_ADV_DATA @ 0xD5D8 (USB, dword access)
raw = ocp_read(0xD5D8, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Write back (PRV)
ocp_write(0xD5D8, MCU_USB, BE_DWORD, val)
```

##### `0xD5DC` USB_ADV_CMD [Private]

- **Domain**: USB  **Access width**: word  **Attribute**: Private
- **Function**: advanced command.ADV_CMD_BUSY/WR busy and write; ADV_CMD_BMU/IP select BMU/IP target.

| Bit fields | value |
| --- | --- |
| ADV_CMD_BUSY | BIT(0) |
| ADV_CMD_WR | BIT(1) |
| ADV_CMD_BMU | 0 |
| ADV_CMD_IP | BIT(2) |

**Example**

```python
# Read USB_ADV_CMD @ 0xD5DC (USB, word access)
raw = ocp_read(0xD5DC, MCU_USB, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# Set ADV_CMD_BUSY (read-modify-write, keeping other bits unchanged)
ocp_write(0xD5DC, MCU_USB, BE_WORD, val | ADV_CMD_BUSY)
```

#### G11 Firmware version and control (9 items)

##### `0x801E` SRAM_GPHY_FW_VER [Private]

- **Domain**: SRAM/indirect  **Access width**: dword  **Attribute**: Private
- **Function**: Gigabit/2.5G PHY internal SRAM firmware (ramcode) version number; the driver checks this to decide whether a patch update needs to be downloaded.

**Example**

```python
# Read SRAM_GPHY_FW_VER @ 0x801E (SRAM/indirect, dword access)
raw = ocp_read(0x801E, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Write back (PRV)
ocp_write(0x801E, MCU_USB, BE_DWORD, val)
```

##### `0xCD54` USB_OUTER_FW_VER [Private]

- **Domain**: USB  **Access width**: dword  **Attribute**: Private
- **Function**: external (outer) firmware version number.

**Example**

```python
# Read USB_OUTER_FW_VER @ 0xCD54 (USB, dword access)
raw = ocp_read(0xCD54, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Write back (PRV)
ocp_write(0xCD54, MCU_USB, BE_DWORD, val)
```

##### `0xCFCA` USB_FW_FIX_EN0 [Private]

- **Domain**: USB  **Access width**: dword  **Attribute**: Private
- **Function**: Firmware fix enable 0. FW_FIX_SUSPEND = suspend-related fix.

| Bit fields | value |
| --- | --- |
| FW_FIX_SUSPEND | BIT(14) |

**Example**

```python
# Read USB_FW_FIX_EN0 @ 0xCFCA (USB, dword access)
raw = ocp_read(0xCFCA, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Set FW_FIX_SUSPEND (read-modify-write, keeping other bits unchanged)
ocp_write(0xCFCA, MCU_USB, BE_DWORD, val | FW_FIX_SUSPEND)
```

##### `0xCFCC` USB_FW_FIX_EN1 [Private]

- **Domain**: USB  **Access width**: dword  **Attribute**: Private
- **Function**: Firmware fix enable 1. FW_IP_RESET_EN = IP reset fix.

| Bit fields | value |
| --- | --- |
| FW_IP_RESET_EN | BIT(9) |

**Example**

```python
# Read USB_FW_FIX_EN1 @ 0xCFCC (USB, dword access)
raw = ocp_read(0xCFCC, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Set FW_IP_RESET_EN (read-modify-write, keeping other bits unchanged)
ocp_write(0xCFCC, MCU_USB, BE_DWORD, val | FW_IP_RESET_EN)
```

##### `0xCFD6` USB_FW_PLA_VER [Private]

- **Domain**: USB  **Access width**: byte/word  **Attribute**: Private
- **Function**: PLA domain firmware version.

**Example**

```python
# Read USB_FW_PLA_VER @ 0xCFD6 (USB, byte/word access)
raw = ocp_read(0xCFD6, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Write back (PRV)
ocp_write(0xCFD6, MCU_USB, BE_DWORD, val)
```

##### `0xCFD7` USB_FW_USB_VER [Private]

- **Domain**: USB  **Access width**: byte  **Attribute**: Private
- **Function**: USB domain firmware version.

**Example**

```python
# Read USB_FW_USB_VER @ 0xCFD7 (USB, byte access)
raw = ocp_read(0xCFD7, MCU_USB, BE_BYTE, 1)
val = raw[0]
# Write back (PRV)
ocp_write(0xCFD7, MCU_USB, BE_BYTE, val)
```

##### `0xD334` USB_FW_CTRL [Private]

- **Domain**: USB  **Access width**: dword  **Attribute**: Private
- **Function**: Firmware control. AUTO_SPEEDUP = automatic speedup; FLOW_CTRL_PATCH_OPT/2 = flow-control patch options.

| Bit fields | value |
| --- | --- |
| FLOW_CTRL_PATCH_OPT | BIT(1) |
| AUTO_SPEEDUP | BIT(3) |
| FLOW_CTRL_PATCH_2 | BIT(8) |

**Example**

```python
# Read USB_FW_CTRL @ 0xD334 (USB, dword access)
raw = ocp_read(0xD334, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Set FLOW_CTRL_PATCH_OPT (read-modify-write, keeping other bits unchanged)
ocp_write(0xD334, MCU_USB, BE_DWORD, val | FLOW_CTRL_PATCH_OPT)
```

##### `0xD3CC` USB_OUTSIDE_FW_VER [Private]

- **Domain**: USB  **Access width**: dword  **Attribute**: Private
- **Function**: external/external load firmware version.

**Example**

```python
# Read USB_OUTSIDE_FW_VER @ 0xD3CC (USB, dword access)
raw = ocp_read(0xD3CC, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Write back (PRV)
ocp_write(0xD3CC, MCU_USB, BE_DWORD, val)
```

##### `0xD4E8` USB_FW_TASK [Private]

- **Domain**: USB  **Access width**: dword  **Attribute**: Private
- **Function**: Firmware task control. FC_PATCH_TASK = flow-control patch task.

| Bit fields | value |
| --- | --- |
| FC_PATCH_TASK | BIT(1) |

**Example**

```python
# Read USB_FW_TASK @ 0xD4E8 (USB, dword access)
raw = ocp_read(0xD4E8, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Set FC_PATCH_TASK (read-modify-write, keeping other bits unchanged)
ocp_write(0xD4E8, MCU_USB, BE_DWORD, val | FC_PATCH_TASK)
```

#### G12 eFuse (3 items)

##### `0xCFDB` USB_EFUSE [Private]

- **Domain**: USB  **Access width**: byte  **Attribute**: Private
- **Function**: USB-side eFuse control. PASS_THRU_MASK = pass-through mask.

| Bit fields | value |
| --- | --- |
| PASS_THRU_MASK | BIT(0) |

**Example**

```python
# Read USB_EFUSE @ 0xCFDB (USB, byte access)
raw = ocp_read(0xCFDB, MCU_USB, BE_BYTE, 1)
val = raw[0]
# Set PASS_THRU_MASK (read-modify-write, keeping other bits unchanged)
ocp_write(0xCFDB, MCU_USB, BE_BYTE, val | PASS_THRU_MASK)
```

##### `0xDD00` PLA_EFUSE_DATA [Private]

- **Domain**: PLA (Ethernet)  **Access width**: word  **Attribute**: Private
- **Function**: eFuse data register.

**Example**

```python
# Read PLA_EFUSE_DATA @ 0xDD00 (PLA (Ethernet), word access)
raw = ocp_read(0xDD00, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# Write back (PRV)
ocp_write(0xDD00, MCU_PLA, BE_WORD, val)
```

##### `0xDD02` PLA_EFUSE_CMD [Private]

- **Domain**: PLA (Ethernet)  **Access width**: word  **Attribute**: Private
- **Function**: eFuse command.EFUSE_READ_CMD read command; EFUSE_DATA_BIT16 16 bits.

| Bit fields | value |
| --- | --- |
| EFUSE_READ_CMD | BIT(15) |
| EFUSE_DATA_BIT16 | BIT(7) |

**Example**

```python
# Read PLA_EFUSE_CMD @ 0xDD02 (PLA (Ethernet), word access)
raw = ocp_read(0xDD02, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# Set EFUSE_READ_CMD (read-modify-write, keeping other bits unchanged)
ocp_write(0xDD02, MCU_PLA, BE_WORD, val | EFUSE_READ_CMD)
```

#### G13 LED control (2 items)

##### `0xDD90` PLA_LEDSEL [Public]

- **Domain**: PLA (Ethernet)  **Access width**: dword  **Attribute**: Public
- **Function**: LED selection register (0xDD90); configures link/activity/speed behaviour of each LED pin.

**Example**

```python
# Read PLA_LEDSEL @ 0xDD90 (PLA (Ethernet), dword access)
raw = ocp_read(0xDD90, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Write back (PUB)
ocp_write(0xDD90, MCU_PLA, BE_DWORD, val)
```

##### `0xDD92` PLA_LED_FEATURE [Private]

- **Domain**: PLA (Ethernet)  **Access width**: dword  **Attribute**: Private
- **Function**: LED Function/mode control, LED_MODE_MASK select LED mode.

| Bit fields | value |
| --- | --- |
| LED_MODE_MASK | 0x0700 |

**Example**

```python
# Read PLA_LED_FEATURE @ 0xDD92 (PLA (Ethernet), dword access)
raw = ocp_read(0xDD92, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Set LED_MODE_MASK (read-modify-write, keeping other bits unchanged)
ocp_write(0xDD92, MCU_PLA, BE_DWORD, val | LED_MODE_MASK)
```

#### G14 Hidden debug: breakpoints / MACDBG (30 items)

##### `0xD38C` PLA_MACDBG_PRE [Hidden]

- **Domain**: PLA (Ethernet)  **Access width**: word  **Attribute**: Hidden
- **Function**: MAC debug (pre). DEBUG_OE = debug output enable; DEBUG_LTSSM = select LTSSM debug signals.

| Bit fields | value |
| --- | --- |
| DEBUG_OE | BIT(0) |
| DEBUG_LTSSM | 0x0082 |

**Example**

```python
# Read PLA_MACDBG_PRE @ 0xD38C (PLA (Ethernet), word access)
raw = ocp_read(0xD38C, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# Set DEBUG_OE (read-modify-write, keeping other bits unchanged)
ocp_write(0xD38C, MCU_PLA, BE_WORD, val | DEBUG_OE)
```

##### `0xD38E` PLA_MACDBG_POST [Hidden]

- **Domain**: PLA (Ethernet)  **Access width**: word  **Attribute**: Hidden
- **Function**: MAC debug (post), same as above, for observing the internal LTSSM state machine.

| Bit fields | value |
| --- | --- |
| DEBUG_OE | BIT(0) |
| DEBUG_LTSSM | 0x0082 |

**Example**

```python
# Read PLA_MACDBG_POST @ 0xD38E (PLA (Ethernet), word access)
raw = ocp_read(0xD38E, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# Set DEBUG_OE (read-modify-write, keeping other bits unchanged)
ocp_write(0xD38E, MCU_PLA, BE_WORD, val | DEBUG_OE)
```

##### `0xFC26` PLA_BP_BA [Hidden]

- **Domain**: PLA (Ethernet)  **Access width**: word  **Attribute**: Hidden
- **Function**: 8051 breakpoint base address (Break Point Base); works with BP0~15 to set breakpoint addresses.

**Example**

```python
# Read PLA_BP_BA @ 0xFC26 (PLA (Ethernet), word access)
raw = ocp_read(0xFC26, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# Write back (HID)
ocp_write(0xFC26, MCU_PLA, BE_WORD, val)
```

##### `0xFC28` PLA_BP_0 [Hidden]

- **Domain**: PLA (Ethernet)  **Access width**: word  **Attribute**: Hidden
- **Function**: breakpoint 0 address register.

**Example**

```python
# Read PLA_BP_0 @ 0xFC28 (PLA (Ethernet), word access)
raw = ocp_read(0xFC28, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# Write back (HID)
ocp_write(0xFC28, MCU_PLA, BE_WORD, val)
```

##### `0xFC2A` PLA_BP_1 [Hidden]

- **Domain**: PLA (Ethernet)  **Access width**: word  **Attribute**: Hidden
- **Function**: breakpoint 1 address register.

**Example**

```python
# Read PLA_BP_1 @ 0xFC2A (PLA (Ethernet), word access)
raw = ocp_read(0xFC2A, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# Write back (HID)
ocp_write(0xFC2A, MCU_PLA, BE_WORD, val)
```

##### `0xFC2C` PLA_BP_2 [Hidden]

- **Domain**: PLA (Ethernet)  **Access width**: word  **Attribute**: Hidden
- **Function**: breakpoint 2 address register.

**Example**

```python
# Read PLA_BP_2 @ 0xFC2C (PLA (Ethernet), word access)
raw = ocp_read(0xFC2C, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# Write back (HID)
ocp_write(0xFC2C, MCU_PLA, BE_WORD, val)
```

##### `0xFC2E` PLA_BP_3 [Hidden]

- **Domain**: PLA (Ethernet)  **Access width**: word  **Attribute**: Hidden
- **Function**: breakpoint 3 address register.

**Example**

```python
# Read PLA_BP_3 @ 0xFC2E (PLA (Ethernet), word access)
raw = ocp_read(0xFC2E, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# Write back (HID)
ocp_write(0xFC2E, MCU_PLA, BE_WORD, val)
```

##### `0xFC30` PLA_BP_4 [Hidden]

- **Domain**: PLA (Ethernet)  **Access width**: word  **Attribute**: Hidden
- **Function**: breakpoint 4 address register.

**Example**

```python
# Read PLA_BP_4 @ 0xFC30 (PLA (Ethernet), word access)
raw = ocp_read(0xFC30, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# Write back (HID)
ocp_write(0xFC30, MCU_PLA, BE_WORD, val)
```

##### `0xFC32` PLA_BP_5 [Hidden]

- **Domain**: PLA (Ethernet)  **Access width**: word  **Attribute**: Hidden
- **Function**: breakpoint 5 address register.

**Example**

```python
# Read PLA_BP_5 @ 0xFC32 (PLA (Ethernet), word access)
raw = ocp_read(0xFC32, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# Write back (HID)
ocp_write(0xFC32, MCU_PLA, BE_WORD, val)
```

##### `0xFC34` PLA_BP_6 [Hidden]

- **Domain**: PLA (Ethernet)  **Access width**: word  **Attribute**: Hidden
- **Function**: breakpoint 6 address register.

**Example**

```python
# Read PLA_BP_6 @ 0xFC34 (PLA (Ethernet), word access)
raw = ocp_read(0xFC34, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# Write back (HID)
ocp_write(0xFC34, MCU_PLA, BE_WORD, val)
```

##### `0xFC36` PLA_BP_7 [Hidden]

- **Domain**: PLA (Ethernet)  **Access width**: word  **Attribute**: Hidden
- **Function**: breakpoint 7 address register.

**Example**

```python
# Read PLA_BP_7 @ 0xFC36 (PLA (Ethernet), word access)
raw = ocp_read(0xFC36, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# Write back (HID)
ocp_write(0xFC36, MCU_PLA, BE_WORD, val)
```

##### `0xFC38` PLA_BP_EN [Hidden]

- **Domain**: PLA (Ethernet)  **Access width**: byte/word  **Attribute**: Hidden
- **Function**: Breakpoint enable register; turns on breakpoint matching.

**Example**

```python
# Read PLA_BP_EN @ 0xFC38 (PLA (Ethernet), byte/word access)
raw = ocp_read(0xFC38, MCU_PLA, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Write back (HID)
ocp_write(0xFC38, MCU_PLA, BE_DWORD, val)
```

##### `0xFC38` PLA_BP_8 [Hidden]

- **Domain**: PLA (Ethernet)  **Access width**: word  **Attribute**: Hidden
- **Function**: breakpoint 8 address register.

**Example**

```python
# Read PLA_BP_8 @ 0xFC38 (PLA (Ethernet), word access)
raw = ocp_read(0xFC38, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# Write back (HID)
ocp_write(0xFC38, MCU_PLA, BE_WORD, val)
```

##### `0xFC38` USB_BP_8 [Hidden]

- **Domain**: USB  **Access width**: word  **Attribute**: Hidden
- **Function**: USB domain breakpoint 8.

**Example**

```python
# Read USB_BP_8 @ 0xFC38 (USB, word access)
raw = ocp_read(0xFC38, MCU_USB, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# Write back (HID)
ocp_write(0xFC38, MCU_USB, BE_WORD, val)
```

##### `0xFC3A` PLA_BP_9 [Hidden]

- **Domain**: PLA (Ethernet)  **Access width**: word  **Attribute**: Hidden
- **Function**: breakpoint 9 address register.

**Example**

```python
# Read PLA_BP_9 @ 0xFC3A (PLA (Ethernet), word access)
raw = ocp_read(0xFC3A, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# Write back (HID)
ocp_write(0xFC3A, MCU_PLA, BE_WORD, val)
```

##### `0xFC3A` USB_BP_9 [Hidden]

- **Domain**: USB  **Access width**: word  **Attribute**: Hidden
- **Function**: USB domain breakpoint 9.

**Example**

```python
# Read USB_BP_9 @ 0xFC3A (USB, word access)
raw = ocp_read(0xFC3A, MCU_USB, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# Write back (HID)
ocp_write(0xFC3A, MCU_USB, BE_WORD, val)
```

##### `0xFC3C` PLA_BP_10 [Hidden]

- **Domain**: PLA (Ethernet)  **Access width**: word  **Attribute**: Hidden
- **Function**: breakpoint 10 address register.

**Example**

```python
# Read PLA_BP_10 @ 0xFC3C (PLA (Ethernet), word access)
raw = ocp_read(0xFC3C, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# Write back (HID)
ocp_write(0xFC3C, MCU_PLA, BE_WORD, val)
```

##### `0xFC3C` USB_BP_10 [Hidden]

- **Domain**: USB  **Access width**: word  **Attribute**: Hidden
- **Function**: USB domain breakpoint 10.

**Example**

```python
# Read USB_BP_10 @ 0xFC3C (USB, word access)
raw = ocp_read(0xFC3C, MCU_USB, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# Write back (HID)
ocp_write(0xFC3C, MCU_USB, BE_WORD, val)
```

##### `0xFC3E` PLA_BP_11 [Hidden]

- **Domain**: PLA (Ethernet)  **Access width**: word  **Attribute**: Hidden
- **Function**: breakpoint 11 address register.

**Example**

```python
# Read PLA_BP_11 @ 0xFC3E (PLA (Ethernet), word access)
raw = ocp_read(0xFC3E, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# Write back (HID)
ocp_write(0xFC3E, MCU_PLA, BE_WORD, val)
```

##### `0xFC3E` USB_BP_11 [Hidden]

- **Domain**: USB  **Access width**: word  **Attribute**: Hidden
- **Function**: USB domain breakpoint 11.

**Example**

```python
# Read USB_BP_11 @ 0xFC3E (USB, word access)
raw = ocp_read(0xFC3E, MCU_USB, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# Write back (HID)
ocp_write(0xFC3E, MCU_USB, BE_WORD, val)
```

##### `0xFC40` PLA_BP_12 [Hidden]

- **Domain**: PLA (Ethernet)  **Access width**: word  **Attribute**: Hidden
- **Function**: breakpoint 12 address register.

**Example**

```python
# Read PLA_BP_12 @ 0xFC40 (PLA (Ethernet), word access)
raw = ocp_read(0xFC40, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# Write back (HID)
ocp_write(0xFC40, MCU_PLA, BE_WORD, val)
```

##### `0xFC40` USB_BP_12 [Hidden]

- **Domain**: USB  **Access width**: word  **Attribute**: Hidden
- **Function**: USB domain breakpoint 12.

**Example**

```python
# Read USB_BP_12 @ 0xFC40 (USB, word access)
raw = ocp_read(0xFC40, MCU_USB, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# Write back (HID)
ocp_write(0xFC40, MCU_USB, BE_WORD, val)
```

##### `0xFC42` PLA_BP_13 [Hidden]

- **Domain**: PLA (Ethernet)  **Access width**: word  **Attribute**: Hidden
- **Function**: breakpoint 13 address register.

**Example**

```python
# Read PLA_BP_13 @ 0xFC42 (PLA (Ethernet), word access)
raw = ocp_read(0xFC42, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# Write back (HID)
ocp_write(0xFC42, MCU_PLA, BE_WORD, val)
```

##### `0xFC42` USB_BP_13 [Hidden]

- **Domain**: USB  **Access width**: word  **Attribute**: Hidden
- **Function**: USB domain breakpoint 13.

**Example**

```python
# Read USB_BP_13 @ 0xFC42 (USB, word access)
raw = ocp_read(0xFC42, MCU_USB, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# Write back (HID)
ocp_write(0xFC42, MCU_USB, BE_WORD, val)
```

##### `0xFC44` PLA_BP_14 [Hidden]

- **Domain**: PLA (Ethernet)  **Access width**: word  **Attribute**: Hidden
- **Function**: breakpoint 14 address register.

**Example**

```python
# Read PLA_BP_14 @ 0xFC44 (PLA (Ethernet), word access)
raw = ocp_read(0xFC44, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# Write back (HID)
ocp_write(0xFC44, MCU_PLA, BE_WORD, val)
```

##### `0xFC44` USB_BP_14 [Hidden]

- **Domain**: USB  **Access width**: word  **Attribute**: Hidden
- **Function**: USB domain breakpoint 14.

**Example**

```python
# Read USB_BP_14 @ 0xFC44 (USB, word access)
raw = ocp_read(0xFC44, MCU_USB, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# Write back (HID)
ocp_write(0xFC44, MCU_USB, BE_WORD, val)
```

##### `0xFC46` PLA_BP_15 [Hidden]

- **Domain**: PLA (Ethernet)  **Access width**: word  **Attribute**: Hidden
- **Function**: breakpoint 15 address register.

**Example**

```python
# Read PLA_BP_15 @ 0xFC46 (PLA (Ethernet), word access)
raw = ocp_read(0xFC46, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# Write back (HID)
ocp_write(0xFC46, MCU_PLA, BE_WORD, val)
```

##### `0xFC46` USB_BP_15 [Hidden]

- **Domain**: USB  **Access width**: word  **Attribute**: Hidden
- **Function**: USB domain breakpoint 15.

**Example**

```python
# Read USB_BP_15 @ 0xFC46 (USB, word access)
raw = ocp_read(0xFC46, MCU_USB, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# Write back (HID)
ocp_write(0xFC46, MCU_USB, BE_WORD, val)
```

##### `0xFC48` PLA_BP2_EN [Hidden]

- **Domain**: PLA (Ethernet)  **Access width**: word  **Attribute**: Hidden
- **Function**: Second group breakpoint enable.

**Example**

```python
# Read PLA_BP2_EN @ 0xFC48 (PLA (Ethernet), word access)
raw = ocp_read(0xFC48, MCU_PLA, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# Write back (HID)
ocp_write(0xFC48, MCU_PLA, BE_WORD, val)
```

##### `0xFC48` USB_BP2_EN [Hidden]

- **Domain**: USB  **Access width**: word  **Attribute**: Hidden
- **Function**: USB-domain second group breakpoint enable.

**Example**

```python
# Read USB_BP2_EN @ 0xFC48 (USB, word access)
raw = ocp_read(0xFC48, MCU_USB, BE_WORD, 2)
val = raw[0] | (raw[1] << 8)
# Write back (HID)
ocp_write(0xFC48, MCU_USB, BE_WORD, val)
```

#### G15 SRAM analog and Green Ethernet (5 items)

##### `0x8011` SRAM_GREEN_CFG [Private]

- **Domain**: SRAM/indirect  **Access width**: dword  **Attribute**: Private
- **Function**: Green Ethernet configuration. GREEN_ETH_EN enables Green Ethernet; R_TUNE_EN enables TX amplitude/resistance auto-tuning to dynamically reduce power with cable length.

| Bit fields | value |
| --- | --- |
| GREEN_ETH_EN | BIT(15) |
| R_TUNE_EN | BIT(11) |

**Example**

```python
# Read SRAM_GREEN_CFG @ 0x8011 (SRAM/indirect, dword access)
raw = ocp_read(0x8011, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Set GREEN_ETH_EN (read-modify-write, keeping other bits unchanged)
ocp_write(0x8011, MCU_USB, BE_DWORD, val | GREEN_ETH_EN)
```

##### `0x8012` SRAM_LPF_CFG [Private]

- **Domain**: SRAM/indirect  **Access width**: dword  **Attribute**: Private
- **Function**: Low-power function (LPF) configuration. LPF_AUTO_TUNE enables low-pass filter / analog parameter auto-tuning.

| Bit fields | value |
| --- | --- |
| LPF_AUTO_TUNE | 0x8000 |

**Example**

```python
# Read SRAM_LPF_CFG @ 0x8012 (SRAM/indirect, dword access)
raw = ocp_read(0x8012, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Set LPF_AUTO_TUNE (read-modify-write, keeping other bits unchanged)
ocp_write(0x8012, MCU_USB, BE_DWORD, val | LPF_AUTO_TUNE)
```

##### `0x8080` SRAM_10M_AMP1 [Private]

- **Domain**: SRAM/indirect  **Access width**: dword  **Attribute**: Private
- **Function**: 10M TX amplitude/bias configuration 1; GDAC_IB_UPALL adjusts Gigabit DAC pull-up bias current.

| Bit fields | value |
| --- | --- |
| GDAC_IB_UPALL | 0x0008 |

**Example**

```python
# Read SRAM_10M_AMP1 @ 0x8080 (SRAM/indirect, dword access)
raw = ocp_read(0x8080, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Set GDAC_IB_UPALL (read-modify-write, keeping other bits unchanged)
ocp_write(0x8080, MCU_USB, BE_DWORD, val | GDAC_IB_UPALL)
```

##### `0x8082` SRAM_10M_AMP2 [Private]

- **Domain**: SRAM/indirect  **Access width**: dword  **Attribute**: Private
- **Function**: 10M TX amplitude configuration 2; AMP_DN adjusts pull-down amplitude for waveform/EMI tuning.

| Bit fields | value |
| --- | --- |
| AMP_DN | 0x0200 |

**Example**

```python
# Read SRAM_10M_AMP2 @ 0x8082 (SRAM/indirect, dword access)
raw = ocp_read(0x8082, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Set AMP_DN (read-modify-write, keeping other bits unchanged)
ocp_write(0x8082, MCU_USB, BE_DWORD, val | AMP_DN)
```

##### `0x8084` SRAM_IMPEDANCE [Private]

- **Domain**: SRAM/indirect  **Access width**: dword  **Attribute**: Private
- **Function**: Driver impedance configuration; RX_DRIVING_MASK sets receive/driver impedance, affecting echo and matching.

| Bit fields | value |
| --- | --- |
| RX_DRIVING_MASK | 0x6000 |

**Example**

```python
# Read SRAM_IMPEDANCE @ 0x8084 (SRAM/indirect, dword access)
raw = ocp_read(0x8084, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Set RX_DRIVING_MASK (read-modify-write, keeping other bits unchanged)
ocp_write(0x8084, MCU_USB, BE_DWORD, val | RX_DRIVING_MASK)
```

#### G16 Constants / special (non-registers) (3 items)

##### `0xA387` DEVICE_ID_THINKPAD_USB_C_DOCK_GEN2 [ Constant ]

- **Domain**: Other  **Access width**: dword  **Attribute**: Constant
- **Function**: Lenovo ThinkPad USB-C Dock Gen2 dock device identifier constant, used to recognise specific OEM docks; not a register.

**Example**

```python
# Read DEVICE_ID_THINKPAD_USB_C_DOCK_GEN2 @ 0xA387 (Other, dword access)
raw = ocp_read(0xA387, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
```

##### `0xB82E` SRAM_PHY_LOCK [ Constant ]

- **Domain**: SRAM/indirect  **Access width**: dword  **Attribute**: Constant
- **Function**: In the driver this macro group bundles constants for PHY lock, TX/RX descriptor counts, buffer sizes, control request codes and byte enables; not a single register.

| Bit fields | value |
| --- | --- |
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

**Example**

```python
# Read SRAM_PHY_LOCK @ 0xB82E (SRAM/indirect, dword access)
raw = ocp_read(0xB82E, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
# Set PHY_PATCH_LOCK (read-modify-write, keeping other bits unchanged)
ocp_write(0xB82E, MCU_USB, BE_DWORD, val | PHY_PATCH_LOCK)
```

##### `0xFFFE0000` RX_LEN_MASK_2 [ Constant ]

- **Domain**: Other  **Access width**: dword  **Attribute**: Constant
- **Function**: Receive-length mask constant (32-bit) used to parse the frame-length field in RX descriptors; not an OCP register.

**Example**

```python
# Read RX_LEN_MASK_2 @ 0xFFFE0000 (Other, dword access)
raw = ocp_read(0xFFFE0000, MCU_USB, BE_DWORD, 4)
val = raw[0] | (raw[1]<<8) | (raw[2]<<16) | (raw[3]<<24)
```

### IV. Complete indirect-window address table (338 access points)

| Window | Address | Access method | Appears in function |
| --- | --- | --- | --- |
| sram | 0x0000 | write | rtl_patch_key_set |
| sram | 0x8011 | clr_bits, set_bits | r8153b_hw_phy_cfg, rtl_green_en |
| sram | 0x8012 | set_bits, write | r8153_hw_phy_cfg, r8159_hw_phy_cfg |
| sram | 0x8014 | write_w0w1 | r8156_hw_phy_cfg |
| sram | 0x8015 | write_w0w1 | r8156_hw_phy_cfg |
| sram | 0x8016 | write, write_w0w1 | ?, r8156_hw_phy_cfg |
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
| sram | 0x80B5 | write | ?, r8156b_hw_phy_cfg |
| sram | 0x80B6 | write | ? |
| sram | 0x80B7 | write | ?, r8156b_hw_phy_cfg |
| sram | 0x80B8 | write | ? |
| sram | 0x80B9 | write | ? |
| sram | 0x80BA | write, write_w0w1 | ?, r8156b_hw_phy_cfg |
| sram | 0x80BB | write | ? |
| sram | 0x80BC | write | ? |
| sram | 0x80BD | write, write_w0w1 | ?, r8156b_hw_phy_cfg |
| sram | 0x80BE | write | ? |
| sram | 0x80BF | write | ? |
| sram | 0x80C0 | write | ? |
| sram | 0x80C1 | write | ? |
| sram | 0x80C7 | write | r8156b_hw_phy_cfg |
| sram | 0x80C9 | write | ?, r8156b_hw_phy_cfg |
| sram | 0x80CA | write | ? |
| sram | 0x80CB | write | ?, r8156b_hw_phy_cfg |
| sram | 0x80CC | write | ? |
| sram | 0x80CD | write | ? |
| sram | 0x80CE | write_w0w1 | r8156b_hw_phy_cfg |
| sram | 0x80D0 | write | ? |
| sram | 0x80D1 | write_w0w1 | r8156b_hw_phy_cfg |
| sram | 0x80D8 | write | ? |
| sram | 0x80DA | write | r8156b_hw_phy_cfg |
| sram | 0x80DC | write_w0w1 | r8156_hw_phy_cfg, r8156b_hw_phy_cfg |
| sram | 0x80DD | write | ?, r8156b_hw_phy_cfg |
| sram | 0x80DE | write | ? |
| sram | 0x80DF | set_bits, write, write_w0w1 | ?, r8156_hw_phy_cfg, r8156b_hw_phy_cfg |
| sram | 0x80E0 | write | ? |
| sram | 0x80E1 | clr_bits, write | ?, r8156_hw_phy_cfg |
| sram | 0x80E2 | write | ? |
| sram | 0x80E3 | write | ? |
| sram | 0x80E4 | write | ? |
| sram | 0x80E6 | write | ? |
| sram | 0x80E8 | write | ? |
| sram | 0x80EA | write, write_w0w1 | r8156_hw_phy_cfg |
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
| sram | 0x817C | set_bits, write | r8156b_hw_phy_cfg, r8159_hw_phy_cfg |
| sram | 0x817D | set_bits, write_w0w1 | r8156b_hw_phy_cfg, r8159_hw_phy_cfg |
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
| sram | 0x8FF1 | write | ?, r8156b_hw_phy_cfg |
| sram | 0x8FF2 | write | ? |
| sram | 0x8FF3 | write | ? |
| sram | 0x8FF4 | write | ?, r8156b_hw_phy_cfg |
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
| sram | 0x8FFF | write, write_w0w1 | ?, r8156b_hw_phy_cfg |
| sram | 0xA000 | write | ?, r8153_firmware, r8156_firmware, r8156_ram_code |
| sram | 0xA002 | write | ?, r8153_firmware, r8156_firmware, r8156_ram_code |
| sram | 0xA004 | write | ?, r8153_firmware, r8156_firmware, r8156_ram_code |
| sram | 0xA006 | write | ?, r8153_firmware, r8156_firmware, r8156_ram_code |
| sram | 0xA008 | write | ?, r8156_firmware, r8156_ram_code |
| sram | 0xA012 | write | ?, r8153_firmware, r8156_firmware, r8156_ram_code |
| sram | 0xA014 | write | ?, r8153_firmware |
| sram | 0xA016 | write | ?, r8156_firmware, r8156_ram_code |
| sram | 0xA01A | write | ?, r8153_firmware |
| sram | 0xA020 | write | ?, r8156_firmware, r8156_ram_code |
| sram | 0xA022 | write | ?, r8156_firmware, r8156_ram_code |
| sram | 0xA024 | write | ?, r8156_firmware, r8156_ram_code |
| sram | 0xA026 | write | ?, r8156_firmware, r8156_ram_code |
| sram | 0xA080 | write | ?, r8156_ram_code |
| sram | 0xA082 | write | ?, r8156_ram_code |
| sram | 0xA084 | write | ?, r8156_ram_code |
| sram | 0xA086 | write | ?, r8156_ram_code |
| sram | 0xA088 | write | ?, r8156_ram_code |
| sram | 0xA08A | write | ?, r8156_ram_code |
| sram | 0xA08C | write | ?, r8156_ram_code |
| sram | 0xA08E | write | ?, r8156_ram_code |
| sram | 0xA090 | write | ?, r8156_ram_code |
| sram | 0xA100 | write | ? |
| sram | 0xA102 | write | ? |
| sram | 0xA104 | write | ?, r8156_ram_code |
| sram | 0xA106 | write | ?, r8156_ram_code |
| sram | 0xA108 | write | ?, r8156_ram_code |
| sram | 0xA10A | write | ?, r8156_ram_code |
| sram | 0xA10C | write | ?, r8156_ram_code |
| sram | 0xA10E | write | ?, r8156_ram_code |
| sram | 0xA110 | write | ? |
| sram | 0xB818 | write | ? |
| sram | 0xB81A | write | ? |
| sram | 0xB81C | write | ? |
| sram | 0xB81E | write | ? |
| sram | 0xB820 | write | ?, r8153_firmware |
| sram | 0xB82E | write | r8156_firmware, rtl_patch_key_set |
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
| sram2 | 0x80A2 | write | r8156_firmware, r8156_hw_phy_cfg |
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
| sram2 | 0x814F | write, write_w0w1 | r8156b_hw_phy_cfg, r8157_hw_phy_cfg |
| sram2 | 0x8150 | write_w0w1 | r8157_hw_phy_cfg |
| sram2 | 0x8153 | write | r8156b_hw_phy_cfg |
| sram2 | 0x8154 | write_w0w1 | r8159_hw_phy_cfg |
| sram2 | 0x8157 | write, write_w0w1 | r8156_hw_phy_cfg, r8156b_hw_phy_cfg |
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
| sram2 | 0x8647 | write, write_w0w1 | r8157_hw_phy_cfg, r8159_hw_phy_cfg |
| sram2 | 0x8649 | write | r8159_hw_phy_cfg |
| sram2 | 0x864B | write_w0w1 | r8157_hw_phy_cfg, r8159_hw_phy_cfg |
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
| sram2 | 0x8FFE | write, write_w0w1 | r8156b_hw_phy_cfg, r8157_hw_phy_cfg, r8159_hw_phy_cfg |
| sram2 | 0x8FFF | write_w0w1 | r8157_hw_phy_cfg |

> Among them, consecutive address ranges (such as 0x80B5~0x8FFF, 0xA000~0xA110, 0xB8xx) are DSP machine code/ramcode without standalone bit meanings; the rest are nameable configuration/status registers.

### V. RTCT cable diagnostics (Realtek Cable Test) — complete conversion formulas

#### 5.1 Principle and positioning

RTCT is Realtek's **proprietary TDR (Time-Domain Reflectometry)** mechanism: the PHY sends pulses onto a wire pair and
measures the time and amplitude of reflected echoes to determine **fault type and physical distance** of each pair (A/B/C/D, corresponding to MDI0~MDI3).
It is the same mechanism as the cable diagnostics of standalone PHYs (RTL8211/8221/8125), except that on RTL815x it is accessed indirectly via USB vendor
control transfers rather than over a standalone MDIO bus.

- **Not listed in public datasheets**; mainline OpenWrt/kernel r8152 does not implement `ethtool --cable-test` (returns not supported).
- Available through vendor DAL (`Rtl8226b_*`) and direct register access.
- **10M links do not support RTCT**; both offline (no link) and online (100M/1G/2.5G) measurements work, using different result registers.

#### 5.2 Control register 0xA422 (MMD31 / PLA indirect, bit by bit)

| Bit | Name | Type | Meaning |
| : ---: | ------ | : ---: | ------ |
| 15 | rtct_done | RO/RC | 1 = test complete; write 0 to clear before starting |
| 7 | RTCT_CH_D | RW | Select wire pair D |
| 6 | RTCT_CH_C | RW | Select wire pair C |
| 5 | RTCT_CH_B | RW | Select wire pair B |
| 4 | RTCT_CH_A | RW | Select wire pair A |
| 0 | RTCT_ENABLE | SC | write 1 start, hardware auto clear to zero |

#### 5.3 Offline (no link) test flow

1. Read `0xA434` (PHYSR) to confirm there is no link.
2. Read-modify-write `0xA422`, write 0 to bit 15 to clear the done flag, and **wait 1 ms** for the chip to reset internal state.
3. Set bits 4~7 to select the wire pairs to test (all four pairs = 0xF0).
4. Set bit 0 = 1 to start (so `0xA422 = 0x00F1` at this point).
5. Poll bit 15 until rtct_done=1.

#### 5.4 Offline results: length / status index (via 0xA436→0xA438)

| wire pair | length index (write A436) | status index (write A436) |
| : ---: | : ---: | : ---: |
| A | `0x8029` | `0x8027` |
| B | `0x802D` | `0x802B` |
| C | `0x8031` | `0x802F` |
| D | `0x8035` | `0x8033` |

**Complete length conversion (offline, unit cm):**

\[
L_{\text{cm}}=\frac{\text{phydata}\times 100}{80}=\text{phydata}\times 1.25
\]

Here `phydata` is the raw 16-bit count read back from `0xA438` after writing the length index; the factor 100/80 converts DSP counts to centimetres.
Numerical examples (integer division, identical to vendor C code):

| phydata | Calculation | Length (cm) | Length (m) |
| : ---: | : ---: | : ---: | : ---: |
| 80 | 80×100/80 | 100 | 1.00 |
| 100 | 100×100/80 | 125 | 1.25 |
| 200 | 200×100/80 | 250 | 2.50 |
| 400 | 400×100/80 | 500 | 5.00 |

**Complete status conversion (offline, vendor `Rtl8226b_rtctResult_convert`):**

| raw value | status | Meaning |
| : ---: | ------ | ------ |
| `0x60` | Normal | Pair intact (96) |
| `0x48` | Open | open (72) |
| `0x50` | Short | short (80) |
| `0x42` | Mismatch-Open | Impedance mismatch — open (>130 Ω) |
| `0x44` | Mismatch-Short | Impedance mismatch — short (<77 Ω) |
| other | FAILURE | reserved/abnormal |

#### 5.5 Online (link up) results: read directly by speed

Online results **do not go through 0xA436 indexing** — dedicated registers are read directly; raw counts are in metres, ×100 converts to centimetres.

| Speed | Register | Valid bits | Full conversion formula |
| : ---: | : ---: | : ---: | ------ |
| 100M | `0xA880` | bit7: 0 | rxLen=txLen=(phydata & 0xFF)×100 |
| 1G | `0xA880` | bit7:0 | Length per pair = (phydata & 0xFF)×100 |
| 2.5G | `0xACBA` | bit9:2 | Length per pair = ((phydata & 0x3FC)>>2)×100 |
| 10M | — | — | not supported |

Numerical examples:
- 100M/1G: reading `0xA880` returns 30 → 30×100 = **3000 cm = 30 m**.
- 2.5G: reading `0xACBA` returns 0x0078 (=120), (120 & 0x3FC)>>2 = 30 → 30×100 = **3000 cm = 30 m**.

#### 5.6 Temperature sensor (same indirect window, 2.5G smart thermal management)

| Item | Register / index | Full conversion |
| ------ | : ---: | ------ |
| Function enable | A436=`0x817D`, read A438 bit12 | 1 = temperature sensing enabled (default on) |
| current temperature | `0xBD84` bit9: 0 | \(T(°C)=(\text{phydata}\ \&\ 0x3FF)/2\) |
| overheating threshold | `0xB54C` bit15: 6 | \(T_{th}(°C)=((\text{phydata}\ \&\ 0xFFC0)>>6)/2\) |

Numerical examples:
- `0xBD84`=0x0064(100)→ 100/2 = **50 °C**.
- `0xB54C`=0x1000(4096)→ (4096>>6)/2 = 4096/128 = **32 °C**.

#### 5.7 Complete C implementation (directly portable, register names identical to vendor)

```c
/* Start: offline four-pair RTCT */
u16 v;
read_mmd31(0xA422, &v);
v &= ~BIT(15);                 /* clear done */
write_mmd31(0xA422, v);
mdelay(1);
v |= BIT(7)|BIT(6)|BIT(5)|BIT(4);  /* select ABCD */
write_mmd31(0xA422, v);
write_mmd31(0xA422, v | BIT(0));   /*  start  */

do { read_mmd31(0xA422, &v); } while (!(v & BIT(15)));  /* wait for completion */

/* Offline: pair A length and status */
u16 raw;
write_mmd31(0xA436, 0x8029); read_mmd31(0xA438, &raw);
u32 len_cm = (u32)raw * 100 / 80;     /*  length  cm */
write_mmd31(0xA436, 0x8027); read_mmd31(0xA438, &raw);
/* raw: 0x60 normal / 0x48 open / 0x50 short / 0x42 mismatch-open / 0x44 mismatch-short */

/* Online 2.5G length */
read_mmd31(0xACBA, &raw);
u32 len = ((raw & 0x3FC) >> 2) * 100; /* cm */
```

> On RTL815x, `read_mmd31/write_mmd31` correspond to the r8152 driver's `sram_read/sram_write`
> (OCP_SRAM_ADDR=0xA436, OCP_SRAM_DATA=0xA438), both ultimately issued via EP0 vendor control transfers.

### VI. Complete PHY microcode / ramcode data

#### 6.1 What microcode is and how it is loaded

The microcode here is not the firmware of the main 8051 MCU (which lives in on-chip ROM), but the **executable ramcode
and analog parameter patches for the PHY DSP**. At initialisation the host writes them into the PHY's instruction/data SRAM via the indirect window (0xA436/0xA438)
to correct DSP algorithms, calibrate the analog front end, and adjust TX amplitude/impedance/equaliser settings.

Vendor loading order (see 8.1.4): first lock with `Lock Main`, then follow **n0 → n1 → n2 → uc2** (NC&UC stage),
then **uc** (UC stage), and finally write data, release the lock and trigger a PHY reset.

#### 6.2 RTL815x applicability table (key)

| Vendor standalone PHY microcode | Corresponding function inside RTL815x | Applicable models | Lineage |
| --- | --- | --- | --- |
| n0/n1/n2/uc2/uc (MMD31) | `r8156_ram_code` / `r8156_firmware` | **RTL8156, 8156B (2.5G)** | tgphy shares **direct lineage, 1:1 correspondence** with RTL8221B/8125B |
| Same above (tgphy path) | `r8157_firmware` | **RTL8157 (5G), RTL8159 (10G)** | Same tgphy platform, higher speeds |
| Previous-generation GPHY microcode | `r8153_firmware` | RTL8153/8153B/8153C (Gigabit) | Shares lineage with RTL8211 — **different code, same loading mechanism** |
| Simple Fast Ethernet patch | `r8152b_firmware` | RTL8152/8152B/8152BN (Fast Ethernet) | Shares lineage with RTL8201, fewer parameters |

> Conclusion: the n0/n1/n2/uc2/uc sequences reproduced in full below **can be used directly on the internal tgphy of RTL8156/8157/8159**
> (physically the same DSP core — only the access entry changes from standalone MDIO to USB→OCP). For RTL8153/8152 only the mechanism can be referenced;
> the actual code values must come from the sequences in each chip's own `*_firmware` function and must not be mixed.

#### 6.3 Complete microcode sequences (copied entry by entry, unabridged)

Below are the vendor `MMD_REG` arrays with elements `{dev, addr, value}`: `dev` is fixed at 31, and `addr` is `0xA436` (index)
or `0xA438` (data); consecutive `0xA438` rows mean sequential writes under the same index.

##### 8.1.5 Complete microcode table data (ramcode copied entry by entry)

The tables below are vendor `MMD_REG` arrays with elements `{ dev, addr, value }`: `dev` is fixed at 31 (MMD31), `addr` is `0xa436` (index) or `0xa438` (data), and `value` is the value written; consecutive `0xa438` rows mean sequential writes under the same index. The following are the complete raw sequences without abridgement.

**n0(Rtl8226b_n0_ramcode)**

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

**n1(Rtl8226b_n1_ramcode)**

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

**n2(Rtl8226b_n2_ramcode)**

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

**uc2(Rtl8226b_uc2_ramcode)**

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

**uc(Rtl8226b_uc_ramcode)**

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

**data(Rtl8226b_data_ramcode)**

(Empty table — no entries in the vendor source code)

**isram_patch(Rtl8226b_isram_patch)**

(Empty table — no entries in the vendor source code)

> The above sequences are vendor internal DSP/analog microcode and parameters for which the vendor provides neither symbolic names nor bit-by-bit definitions; they are kept here verbatim in original order without speculating on field meanings.


### VII. Linux operation examples

#### 1. Most common: ethtool / ip (no code needed)

```bash
# View link, speed, duplex, PHY statistics
ip link show enx00e04cxxxx
ethtool enx00e04cxxxx
ethtool -i enx00e04cxxxx          #  driver / version / bus 
ethtool -S enx00e04cxxxx          # PHY/ driver  statistics  counter 
ethtool -e enx00e04cxxxx          #  read EEPROM /OTP( driver  supports )
ethtool -g/-G enx00e04cxxxx       # view/set ring
ethtool -k/-K enx00e04cxxxx       # view/set offloads (checksum/TSO/VLAN)

# Change MAC at runtime (writes PLA_IDR; OTP default remains after power cycle)
sudo ip link set enx00e04cxxxx down
sudo ip link set enx00e04cxxxx address 00:e0:4c:11:22:33
sudo ip link set enx00e04cxxxx up
```

#### 2. Embedded: specify MAC in device tree (read first by the driver)

```dts
&usbhost {
    rtl8153: ethernet@1 {
        compatible = "realtek,rtl8153";
        reg = <1>;
        local-mac-address = [00 e0 4c 11 22 33];
    };
};
```

#### 3. Direct user-space register access: pyusb (vendor control transfers)

The core is EP0 control transfers: `bmRequestType=0xC0 (read)/0x40 (write)`, `bRequest=0x05`,
`wValue= register address `, `wIndex=MCU Type | byte enable `.

```python
# pip install pyusb
import usb.core, usb.util

VID, PID = 0x0bda, 0x8153            # set to actual PID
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

# Read MAC (PLA_IDR=0xC000, read 8 bytes, low 6 bytes valid)
raw = ocp_read(0xC000, MCU_PLA, BE_SIX, 8)
print("MAC =", ":".join(f"{b:02x}" for b in raw[:6]))

#  read  USB  device  status (USB_DEV_STAT=0xB808, USB  domain , dword)
st = ocp_read(0xB808, MCU_USB, BE_DWORD, 4)
print("DEV_STAT = 0x%02x" % st[0])
```

> Note: when the standard driver (r8152) is already bound to the device, issuing vendor requests from user space can conflict with the driver;
> for debugging, you can first `sudo unbind` the driver, or do it under your own firmware / driverless state. Addresses must be 4-byte aligned.

#### 4. User-space C version: libusb

```c
#include <libusb-1.0/libusb.h>
int main(void) {
    libusb_init(NULL);
    libusb_device_handle *h = libusb_open_device_with_vid_pid(
        NULL, 0x0bda, 0x8153);
    unsigned char buf[8] = {0};
    int transferred;
    /*  read  PLA_IDR: IN(0xC0), req=0x05, val=0xC000, index=0x0100|0x3f */
    libusb_control_transfer(h, 0xC0, 0x05, 0xC000,
        0x0100 | 0x3f, buf, 8, 1000);
    return 0;
}
```
Compile with: `gcc t.c $(pkg-config --cflags --libs libusb-1.0)`

#### 5. Inside a kernel driver: OCP interfaces provided by r8152 (when writing kernel modules)

```c
/* Single-byte/16-bit/32-bit read and write; type is MCU_TYPE_PLA / MCU_TYPE_USB */
int ocp_read_byte (struct r8152 *tp, u16 type, u16 addr, u8 *data);
int ocp_read_word (struct r8152 *tp, u16 type, u16 addr, u16 *data);
int ocp_read_dword(struct r8152 *tp, u16 type, u16 addr, u32 *data);
int ocp_write_byte (struct r8152 *tp, u16 type, u16 addr, u8 data);
int ocp_write_word (struct r8152 *tp, u16 type, u16 addr, u16 data);
int ocp_write_dword(struct r8152 *tp, u16 type, u16 addr, u32 data);

/* Convenience bit-manipulation macros */
ocp_word_set_bits(tp, MCU_TYPE_PLA, PLA_RCR, RCR_APM);
ocp_dword_clr_bits(tp, MCU_TYPE_USB, USB_LPM_CONFIG, LPM_U1U2_EN);

/* PHY  access :  standard  MDIO(OCP_BASE_MII  mapping )/  vendor  Private  / tgphy */
r8152_mdio_read(tp, MII_BMCR);
r8152_phy_read(tp, 0x????);     /* page selected via PLA_OCP_GPHY_BASE */
rtl_tgphy_access(tp, addr, &v, false);
```

#### 6. Points to watch with PHY debugging tools

- The internal PHY is an **on-chip module at fixed address 32** and is not attached to Linux's external `mii_bus`,
  so `mdio-tools`/`phytool` usually **cannot enumerate it**;
- To read/write PHY registers directly, use the **vendor control transfers** above (PLA_PHYAR or the GPHY indirect window),
  or use the `ethtool` statistics/EEPROM interfaces provided by the driver.

---

# Appendix: Complete RTL815x register data table (verbatim CSV, 195 entries)

| Address | Domain | Register | Access width | Group | Attribute | Function description | Bit fields |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 0x8011 | SRAM/indirect | SRAM_GREEN_CFG | — | G15 | Private | Green Ethernet configuration. GREEN_ETH_EN enables Green Ethernet; R_TUNE_EN enables TX amplitude/resistance auto-tuning to dynamically reduce power with cable length. | GREEN_ETH_EN=BIT(15); R_TUNE_EN=BIT(11) |
| 0x8012 | SRAM/indirect | SRAM_LPF_CFG | — | G15 | Private | Low-power function (LPF) configuration. LPF_AUTO_TUNE enables low-pass filter / analog parameter auto-tuning. | LPF_AUTO_TUNE=0x8000 |
| 0x801E | SRAM/indirect | SRAM_GPHY_FW_VER | — | G11 | Private | Gigabit/2.5G PHY internal SRAM firmware (ramcode) version number; the driver checks this to decide whether a patch update needs to be downloaded. | — |
| 0x8080 | SRAM/indirect | SRAM_10M_AMP1 | — | G15 | Private | 10M TX amplitude/bias configuration 1; GDAC_IB_UPALL adjusts Gigabit DAC pull-up bias current. | GDAC_IB_UPALL=0x0008 |
| 0x8082 | SRAM/indirect | SRAM_10M_AMP2 | — | G15 | Private | 10M TX amplitude configuration 2; AMP_DN adjusts pull-down amplitude for waveform/EMI tuning. | AMP_DN=0x0200 |
| 0x8084 | SRAM/indirect | SRAM_IMPEDANCE | — | G15 | Private | Driver impedance configuration; RX_DRIVING_MASK sets receive/driver impedance, affecting echo and matching. | RX_DRIVING_MASK=0x6000 |
| 0xA387 | Other | DEVICE_ID_THINKPAD_USB_C_DOCK_GEN2 | — | G16 | Constant | Lenovo ThinkPad USB-C Dock Gen2 dock device identifier constant, used to recognise specific OEM docks; not a register. | — |
| 0xA400 | SRAM/indirect | OCP_BASE_MII | — | G4 | Private | OCP mapping base address (0xA400) of the standard MII/MDIO register bank. Clause 22 registers are accessed at reg*2 offsets. | — |
| 0xA41A | SRAM/indirect | OCP_EEE_AR |  | G8 | Private | EEE indirect access register.FUN_ADDR select address, FUN_DATA select data window, used for EEE sub- register indirect read/write. | FUN_ADDR=0x0000; FUN_DATA=0x4000 |
| 0xA41C | SRAM/indirect | OCP_EEE_DATA |  | G8 | Private | EEE indirect access data register, works with OCP_EEE_AR read/write EEE parameters. | |
| 0xA420 | SRAM/indirect | OCP_PHY_STATUS | — | G4 | Private | PHY global state machine. PHY_STAT_MASK extracts state: EXT_INIT (extended init), LAN_ON (link normal), PWRDN (power down), etc. | PHY_STAT_MASK=0x0007; PHY_STAT_EXT_INIT=2; PHY_STAT_LAN_ON=3; PHY_STAT_PWRDN=5 |
| 0xA424 | SRAM/indirect | OCP_INTR_EN |  | G4 | Private | PHY interrupt enable.INTR_SPEED_FORCE force speed related interrupt. | INTR_SPEED_FORCE=BIT(3) |
| 0xA42C | SRAM/indirect | OCP_NCTL_CFG | — | G4 | Private | NIC/analog control configuration. PGA_RETURN_EN enables the programmable-gain-amplifier return path. | PGA_RETURN_EN=BIT(1) |
| 0xA430 | SRAM/indirect | OCP_POWER_CFG | — | G5 | Private | PHY power configuration. EN_ALDPS enables ALDPS; EN_10M_PLLOFF allows PLL off at 10M; EEE_CLKDIV_EN enables EEE clock divider. | EEE_CLKDIV_EN=0x8000; EN_ALDPS=0x0004; EN_10M_PLLOFF=0x0001 |
| 0xA432 | SRAM/indirect | OCP_EEE_CFG | — | G8 | Private | EEE configuration. EEE10_EN enables 10M EEE; CTAP_SHORT_EN enables cable-tap/short-reach detection. | CTAP_SHORT_EN=0x0040; EEE10_EN=0x0010 |
| 0xA436 | SRAM/indirect | OCP_SRAM_ADDR |  | G4 | Private | PHY SRAM indirect access address register. | |
| 0xA438 | SRAM/indirect | OCP_SRAM_DATA |  | G4 | Private | PHY SRAM indirect access data register, works with addr read/write PHY internal SRAM. | |
| 0xA442 | SRAM/indirect | OCP_DOWN_SPEED | — | G5 | Private | Downshift / clock configuration. EN_EEE_* control EEE at each speed; EN_10M_CLKDIV enables 10M clock divider; EN_10M_BGOFF turns off the 10M bandgap to save power. | EN_EEE_CMODE=BIT(14); EN_EEE_1000=BIT(13); EN_EEE_100=BIT(12); EN_10M_CLKDIV=BIT(11); EN_10M_BGOFF=0x0080 |
| 0xA5C4 | SRAM/indirect | OCP_EEE_ABLE | — | G8 | Private | Local EEE capability register (supported speed capabilities). | — |
| 0xA5D0 | SRAM/indirect | OCP_EEE_ADV |  | G8 | Private | EEE advertise (advertise) register, auto-negotiation advertise EEE capability. | |
| 0xA5D2 | SRAM/indirect | OCP_EEE_LPABLE |  | G8 | Private | link partner EEE capability (link partner ability) register. | |
| 0xA5D4 | SRAM/indirect | OCP_10GBT_CTRL | — | G4 | Private | Multi-rate / 10GBASE-T control. RTL_ADV2_5G_F_R advertises 2.5G capability. | RTL_ADV2_5G_F_R=BIT(5) |
| 0xA5D6 | SRAM/indirect | OCP_10GBT_STAT | — | G4 | Private | Multi-rate / 10GBASE-T status register. | — |
| 0xA6D0 | SRAM/indirect | OCP_EEE_LPABLE2 | — | G8 | Private | Second group link-partner EEE capabilities (high-speed page). | — |
| 0xA6D4 | SRAM/indirect | OCP_EEE_ADV2 | — | G8 | Private | Second group EEE advertisement (high-speed page). | — |
| 0xA6EC | SRAM/indirect | OCP_EEE_ABLE2 | — | G8 | Private | Second group local EEE capabilities (high-speed page). | — |
| 0xA708 | SRAM/indirect | OCP_PHY_STATE |  | G4 | Private | PHY status.TXDIS_STATE transmit disable status; ABD_STATE analog/bias status. | TXDIS_STATE=0x01; ABD_STATE=0x02 |
| 0xB41E | USB | USB_USB2PHY | — | G9 | Private | USB 2.0 PHY control. USB2PHY_SUSPEND suspends the PHY; USB2PHY_L1 enters L1 low power. | USB2PHY_SUSPEND=0x0001; USB2PHY_L1=0x0002 |
| 0xB426 | USB | USB_SSPHYLINK1 | — | G9 | Private | SuperSpeed PHY link control 1. DELAY_PHY_PWR_CHG delays PHY power switching for stability. | DELAY_PHY_PWR_CHG=BIT(1) |
| 0xB428 | USB | USB_SSPHYLINK2 | word | G9 | Private | SuperSpeed PHY link control 2. pwd_dn_scale_mask sets power-down ratio parameter. | pwd_dn_scale_mask=0x3ffe |
| 0xB45E | USB | USB_L1_CTRL |  | G6 | Private | USB2.0 L1 link power management control. | |
| 0xB460 | USB | USB_U2P3_CTRL | — | G9 | Private | USB2-PHY3/U2P3 power control. U2P3_ENABLE enables this power domain; RX_DETECT8 = receiver detection. | U2P3_ENABLE=0x0001; RX_DETECT8=BIT(3) |
| 0xB464 | USB | USB_CSR_DUMMY1 | — | G10 | Private | CSR test/function register 1. DYNAMIC_BURST enables dynamic burst transfers to improve bus efficiency. | DYNAMIC_BURST=0x0001 |
| 0xB466 | USB | USB_CSR_DUMMY2 |  | G10 | Private | CSR test/Function register 2.EP4_FULL_FC enable endpoint full flow control. | EP4_FULL_FC=0x0001 |
| 0xB800 | SRAM/indirect | OCP_PHY_PATCH_STAT |  | G4 | Private | PHY patch status.PATCH_READY indicates ramcode patch ready. | PATCH_READY=BIT(6) |
| 0xB808 | USB | USB_DEV_STAT | — | G9 | Public | USB device connection status. STAT_SPEED_MASK extracts current USB speed: HIGH, FULL, etc. | STAT_SPEED_MASK=0x0006; STAT_SPEED_HIGH=0x0000; STAT_SPEED_FULL=0x0002 |
| 0xB820 | SRAM/indirect | OCP_PHY_PATCH_CMD |  | G4 | Private | PHY patch command.PATCH_REQUEST request load/execute ramcode. | PATCH_REQUEST=BIT(4) |
| 0xB82E | SRAM/indirect | OCP_PHY_LOCK |  | G4 | Private | PHY patch lock.PATCH_LOCK lock patch loading status. | PATCH_LOCK=BIT(0) |
| 0xB82E | SRAM/indirect | SRAM_PHY_LOCK | — | G16 | Constant | In the driver this macro group bundles constants for PHY lock, TX/RX descriptor counts, buffer sizes, control request codes and byte enables; not a single register. | PHY_PATCH_LOCK=0x0001; RTL8152_MAX_TX=4; RTL8152_MAX_RX=10; INTBUFSIZE=2; RTL8152_RX_MAX_PENDING=4096; RTL8152_RXFG_HEADSZ=256; RTL8152_TXFG_HEADSZ=256; INTR_LINK=0x0004; RTL8152_REQT_READ=0xc0; RTL8152_REQT_WRITE=0x40; RTL8152_REQ_GET_REGS=0x05; RTL8152_REQ_SET_REGS=0x05; BYTE_EN_DWORD=0xff; BYTE_EN_WORD=0x33; BYTE_EN_BYTE=0x11; BYTE_EN_SIX_BYTES=0x3f; BYTE_EN_START_MASK=0x0f; BYTE_EN_END_MASK=0xf0; RTL8152_RMS=(VLAN_ETH_FRAME_LEN + ETH_FCS_LEN); RTL8153_RMS=RTL8153_MAX_PACKET; RTL8152_TX_TIMEOUT=(5 * HZ); RTL_MAX_SG_NUM=(MAX_SKB_FRAGS + 1) |
| 0xB87C | SRAM/indirect | OCP_SRAM2_ADDR | — | G4 | Private | Second group PHY SRAM indirect access address. | — |
| 0xB87E | SRAM/indirect | OCP_SRAM2_DATA | — | G4 | Private | Second group PHY SRAM indirect access data. | — |
| 0xBC06 | SRAM/indirect | OCP_ADC_CFG | — | G9 | Private | ADC analog front-end configuration. ADC_EN enables ADC; CKADSEL_L = clock/ADC select; EN_EMI_L reduces EMI. | CKADSEL_L=0x0100; ADC_EN=0x0080; EN_EMI_L=0x0040 |
| 0xBCFC | SRAM/indirect | OCP_ADC_IOFFSET |  | G9 | Private | ADC current bias offset calibration register. | |
| 0xC000 | PLA (Ethernet) | PLA_IDR | — | G2 | Public | Individual/MAC address register (6 bytes); currently active MAC address, read/write. | — |
| 0xC010 | PLA (Ethernet) | PLA_RCR | dword | G2 | Public | Receive configuration register. AAP = accept all physical addresses; APM = physical multicast; AM = multicast; AB = broadcast; SLOT_EN = enable slot. | RCR_AAP=0x00000001; RCR_APM=0x00000002; RCR_AM=0x00000004; RCR_AB=0x00000008; RCR_ACPT_ALL=(RCR_AAP \| RCR_APM \| RCR_AM \| RCR_AB); SLOT_EN=BIT(11) |
| 0xC012 | PLA (Ethernet) | PLA_RCR1 | — | G2 | Private | Receive configuration extension 1. INNER_VLAN/OUTER_VLAN control inner/outer VLAN filtering. | OUTER_VLAN=BIT(7); INNER_VLAN=BIT(6) |
| 0xC016 | PLA (Ethernet) | PLA_RMS | word | G2 | Public | Receive maximum frame size (Rx Max Size), limits maximum bytes per frame. | — |
| 0xC0A0 | PLA (Ethernet) | PLA_RXFIFO_CTRL0 | byte/dword | G3 | Private | RX FIFO control 0; sets threshold 1 (NORMAL and OOB thresholds). | RXFIFO_THR1_NORMAL=0x00080002; RXFIFO_THR1_OOB=0x01800003 |
| 0xC0A2 | PLA (Ethernet) | PLA_RXFIFO_FULL | byte/word | G3 | Private | receive FIFO full threshold, RXFIFO_FULL_MASK set full watermark. | RXFIFO_FULL_MASK=0xfff |
| 0xC0A4 | PLA (Ethernet) | PLA_RXFIFO_CTRL1 | dword/word | G3 | Private | receive FIFO control 1, threshold 2(FULL/HIGH/OOB/NORMAL). | RXFIFO_THR2_FULL=0x00000060; RXFIFO_THR2_HIGH=0x00000038; RXFIFO_THR2_OOB=0x0000004a; RXFIFO_THR2_NORMAL=0x00a0 |
| 0xC0A6 | PLA (Ethernet) | PLA_RX_FIFO_FULL | word | G3 | Private | receive FIFO full status/threshold register. | |
| 0xC0A8 | PLA (Ethernet) | PLA_RXFIFO_CTRL2 | dword/word | G3 | Private | RX FIFO control 2; threshold 3 (multiple watermark levels). | RXFIFO_THR3_FULL=0x00000078; RXFIFO_THR3_HIGH=0x00000048; RXFIFO_THR3_OOB=0x0000005a; RXFIFO_THR3_NORMAL=0x0110 |
| 0xC0AA | PLA (Ethernet) | PLA_RX_FIFO_EMPTY | word | G3 | Private | receive FIFO empty threshold/status register. | |
| 0xC0B0 | PLA (Ethernet) | PLA_DMY_REG0 | — | G2 | Private | Dummy/function register 0. ECM_ALDPS controls auto link-down power saving in ECM mode. | ECM_ALDPS=0x0002 |
| 0xC0B4 | PLA (Ethernet) | PLA_FMC |  | G2 | Private | multicast filtering control.FCR_MCU_EN enable multicast filtering/MCU control. | FMC_FCR_MCU_EN=0x0001 |
| 0xC0B6 | PLA (Ethernet) | PLA_CFG_WOL | word | G7 | Public | WOL configuration.MAGIC_EN enable Magic Packet wake. | MAGIC_EN=0x0001 |
| 0xC0BC | PLA (Ethernet) | PLA_TEREDO_CFG | byte | G7 | Private | Teredo tunnelling configuration. TEREDO_SEL = select; WAKE_MASK/RS_EVENT_MASK = wake and event; OOB_TEREDO_EN = out-of-band enable. | TEREDO_SEL=0x8000; TEREDO_WAKE_MASK=0x7f00; TEREDO_RS_EVENT_MASK=0x00fe; OOB_TEREDO_EN=0x0001 |
| 0xC0C4 | PLA (Ethernet) | PLA_TEREDO_WAKE_BASE | word | G7 | Private | Teredo wake base address register. | |
| 0xC416 | SRAM/indirect | OCP_SYSCLK_CFG | — | G5 | Private | System clock configuration; controls system clock divider/gating. | — |
| 0xCBF8 | USB | USB_CONNECT_TIMER | word | G10 | Private | connection timer. | |
| 0xCBFC | USB | USB_MSC_TIMER | word | G10 | Private | MSC (auto-install / mass storage) timer. | — |
| 0xCD00 | PLA (Ethernet) | PLA_MAR | — | G2 | Public | Multicast address hash table register bank; filters multicast addresses by CRC hash. | — |
| 0xCD54 | USB | USB_OUTER_FW_VER |  | G11 | Private | external (outer) firmware version number. | |
| 0xCFC0 | USB | USB_BURST_SIZE | word | G10 | Private | Burst transfer size configuration. | — |
| 0xCFCA | USB | USB_FW_FIX_EN0 | — | G11 | Private | Firmware fix enable 0. FW_FIX_SUSPEND = suspend-related fix. | FW_FIX_SUSPEND=BIT(14) |
| 0xCFCC | USB | USB_FW_FIX_EN1 | — | G11 | Private | Firmware fix enable 1. FW_IP_RESET_EN = IP reset fix. | FW_IP_RESET_EN=BIT(9) |
| 0xCFD6 | USB | USB_FW_PLA_VER | byte/word | G11 | Private | PLA domain firmware version. | |
| 0xCFD7 | USB | USB_FW_USB_VER | byte | G11 | Private | USB domain firmware version. | |
| 0xCFD8 | USB | USB_LPM_CONFIG |  | G6 | Private | USB link power configuration.LPM_U1U2_EN enable U1/U2 low power. | LPM_U1U2_EN=BIT(0) |
| 0xCFDB | USB | USB_EFUSE | byte | G12 | Private | USB-side eFuse control. PASS_THRU_MASK = pass-through mask. | PASS_THRU_MASK=BIT(0) |
| 0xCFEE | USB | USB_ECM_OPTION | — | G10 | Private | ECM options. BYPASS_MAC_RESET bypasses MAC reset. | BYPASS_MAC_RESET=BIT(5) |
| 0xCFEF | USB | USB_CSTMR | byte | G10 | Private | Customer/timer register. FORCE_SUPER forces SuperSpeed. | FORCE_SUPER=BIT(0) |
| 0xCFFF | USB | USB_MISC_2 |  | G6 | Private | miscellaneous 2.UPS_NO_UPS disable UPS; UPS_FORCE_PWR_DOWN force power down. | UPS_NO_UPS=BIT(7); UPS_FORCE_PWR_DOWN=BIT(0) |
| 0xD000 | PLA (Ethernet) | PLA_BACKUP | — | G2 | Public | Factory-default MAC backup register; stores the hardware default address auto-loaded from OTP/EEPROM, from which IDR can be restored if lost. | — |
| 0xD1A0 | PLA (Ethernet) | PLA_BDC_CR | — | G10 | Private | BDC / bulk control. ALDPS_PROXY_MODE = power-saving proxy mode. | ALDPS_PROXY_MODE=0x0001 |
| 0xD26B | USB | USB_ECM_OP |  | G10 | Private | ECM operation.EN_ALL_SPEED enable all speed. | EN_ALL_SPEED=BIT(0) |
| 0xD284 | USB | USB_GPHY_CTRL | word | G4 | Private | GPHY control. GPHY_PATCH_DONE = patch done; BYPASS_FLASH = bypass Flash; BACKUP_RESTRORE = restore from backup. | GPHY_PATCH_DONE=BIT(2); BYPASS_FLASH=BIT(5); BACKUP_RESTRORE=BIT(6) |
| 0xD2CC | PLA (Ethernet) | PLA_TEREDO_TIMER | dword | G7 | Private | Teredo timer. | |
| 0xD2E8 | PLA (Ethernet) | PLA_REALWOW_TIMER | word | G7 | Private | RealWoW remote wake timer (NAT traversal keep-alive / wake). | — |
| 0xD32A | USB | USB_SPEED_OPTION | word | G6 | Private | Speed / power-down options. RG_PWRDN_EN enables power down; ALL_SPEED_OFF turns off all speeds. | RG_PWRDN_EN=BIT(8); ALL_SPEED_OFF=BIT(9) |
| 0xD334 | USB | USB_FW_CTRL | — | G11 | Private | Firmware control. AUTO_SPEEDUP = automatic speedup; FLOW_CTRL_PATCH_OPT/2 = flow-control patch options. | FLOW_CTRL_PATCH_OPT=BIT(1); AUTO_SPEEDUP=BIT(3); FLOW_CTRL_PATCH_2=BIT(8) |
| 0xD340 | USB | USB_FC_TIMER | word | G10 | Private | Flow-control timer. CTRL_TIMER_EN enables timing, used for PAUSE/flow-control frame timing. | CTRL_TIMER_EN=BIT(15) |
| 0xD388 | PLA (Ethernet) | PLA_UPHY_TIMER | word | G9 | Private | USB PHY timer. | |
| 0xD38A | PLA (Ethernet) | PLA_SUSPEND_FLAG | — | G1 | Private | Suspend flag. LINK_CHG_EVENT = link change event. | LINK_CHG_EVENT=BIT(0) |
| 0xD38C | PLA (Ethernet) | PLA_INDICATE_FALG | — | G1 | Private | Status indication flags. UPCOMING_RUNTIME_D3 = about to enter D3; PREBOOT_OPTION = pre-boot option. | UPCOMING_RUNTIME_D3=BIT(0); PREBOOT_OPTION=BIT(1) |
| 0xD38C | PLA (Ethernet) | PLA_MACDBG_PRE | word | G14 | Hidden | MAC debug (pre). DEBUG_OE = debug output enable; DEBUG_LTSSM = select LTSSM debug signals. | DEBUG_OE=BIT(0); DEBUG_LTSSM=0x0082 |
| 0xD38E | PLA (Ethernet) | PLA_MACDBG_POST | word | G14 | Hidden | MAC debug (post), same as above, for observing the internal LTSSM state machine. | DEBUG_OE=BIT(0); DEBUG_LTSSM=0x0082 |
| 0xD398 | PLA (Ethernet) | PLA_EXTRA_STATUS | word | G4 | Private | extra status.CUR_LINK_OK link normal; LINK_CHANGE_FLAG link change; U3P3_CHECK_EN; POLL_LINK_CHG. | CUR_LINK_OK=BIT(15); U3P3_CHECK_EN=BIT(7); LINK_CHANGE_FLAG=BIT(8); POLL_LINK_CHG=BIT(0) |
| 0xD3AE | PLA (Ethernet) | PLA_GPHY_CTRL | word | G4 | Private | GPHY control. GPHY_FLASH indicates external SPI Flash is present. | GPHY_FLASH=BIT(1) |
| 0xD3CC | USB | USB_OUTSIDE_FW_VER |  | G11 | Private | external/external load firmware version. | |
| 0xD406 | USB | USB_USB_CTRL | — | G9 | Private | USB control. CDC_ECM_EN enables ECM; RX_AGG_DISABLE disables aggregation; RX_ZERO_EN; RX_HDR32_EN 32-bit header; RX_END_TRANSFER_EN end transfer. | CDC_ECM_EN=BIT(3); RX_AGG_DISABLE=0x0010; RX_ZERO_EN=0x0080; RX_HDR32_EN=BIT(10); RX_END_TRANSFER_EN=BIT(11) |
| 0xD408 | USB | USB_PHY_CTRL |  | G9 | Private | USB PHY control register. | |
| 0xD40A | USB | USB_TX_AGG | byte | G10 | Private | transmit aggregation control.TX_AGG_MAX_THRESHOLD aggregation maximum threshold. | TX_AGG_MAX_THRESHOLD=0x03 |
| 0xD40C | USB | USB_RX_BUF_TH | dword | G10 | Private | Receive buffer thresholds; sets thresholds and B parameter by USB speed (SS/HS/slow). | RX_THR_SUPPER=0x0c350180; RX_THR_HIGH=0x7a120180; RX_THR_SLOW=0xffff0180; RX_THR_B=0x00010001 |
| 0xD41A | USB | USB_LPM_CTRL | byte | G6 | Private | USB LPM control. LPM_TIMER selects 500 us/1 ms/500 ms timing; FIFO_EMPTY_1FB; ROK_EXIT_LPM exits as soon as RX ready. | FIFO_EMPTY_1FB=0x30; LPM_TIMER_MASK=0x0c; LPM_TIMER_500MS=0x04; LPM_TIMER_1MS=0x08; LPM_TIMER_500US=0x0c; ROK_EXIT_LPM=0x02 |
| 0xD428 | USB | USB_USB_TIMER |  | G10 | Private | USB timer. | |
| 0xD42C | USB | USB_RX_EARLY_TIMEOUT | word | G10 | Private | RX early timeout / coalescing timer; sets wait time by speed. | COALESCE_SUPER=85000U; COALESCE_HIGH=250000U; COALESCE_SLOW=524280U |
| 0xD42E | USB | USB_RX_EARLY_SIZE | word | G10 | Private | RX early size threshold. | — |
| 0xD432 | USB | USB_PM_CTRL_STATUS |  | G6 | Private | power management control/status.RESUME_INDICATE resume indicate. | RESUME_INDICATE=0x0001 |
| 0xD432 | USB | USB_RX_EXTRA_AGGR_TMR | word | G10 | Private | extra receive aggregation timer. | |
| 0xD434 | USB | USB_TX_DMA | dword | G10 | Private | TX DMA control. TEST_MODE_DISABLE exits test mode; TX_SIZE_ADJUST1 adjusts TX size. | TEST_MODE_DISABLE=0x00000001; TX_SIZE_ADJUST1=0x00000100 |
| 0xD437 | USB | USB_UPT_RXDMA_OWN | byte | G10 | Private | USB RX DMA ownership. OWN_UPDATE/OWN_CLEAR update/clear ownership bits. | OWN_UPDATE=BIT(0); OWN_CLEAR=BIT(1) |
| 0xD480 | USB | USB_UPHY3_MDCMDIO | dword | G9 | Private | USB PHY3 MDCMDIO interface control. | |
| 0xD490 | USB | USB_TOLERANCE | — | G9 | Private | Electrical tolerance / signal compensation configuration. | — |
| 0xD4B0 | USB | USB_BMU_RESET | — | G10 | Private | Buffer Management Unit reset. BMU_RESET_EP_IN/OUT reset input/output endpoints. | BMU_RESET_EP_IN=0x01; BMU_RESET_EP_OUT=0x02 |
| 0xD4B4 | USB | USB_BMU_CONFIG | — | G10 | Private | BMU configuration. ACT_ODMA activates output DMA. | ACT_ODMA=BIT(1) |
| 0xD4DA | USB | USB_U1U2_TIMER | word | G6 | Private | U1/U2 low power timer. | |
| 0xD4E8 | USB | USB_FW_TASK | — | G11 | Private | Firmware task control. FC_PATCH_TASK = flow-control patch task. | FC_PATCH_TASK=BIT(1) |
| 0xD4EE | USB | USB_RX_AGGR_NUM | — | G10 | Private | RX aggregation count. RX_AGGR_NUM_MASK = maximum number of aggregated frames. | RX_AGGR_NUM_MASK=0x1ff |
| 0xD5D6 | USB | USB_ADV_ADDR | word | G10 | Private | advanced command address register. | |
| 0xD5D8 | USB | USB_ADV_DATA | dword | G10 | Private | advanced command data register. | |
| 0xD5DC | USB | USB_ADV_CMD | word | G10 | Private | advanced command.ADV_CMD_BUSY/WR busy and write; ADV_CMD_BMU/IP select BMU/IP target. | ADV_CMD_BUSY=BIT(0); ADV_CMD_WR=BIT(1); ADV_CMD_BMU=0; ADV_CMD_IP=BIT(2) |
| 0xD630 | USB | USB_TGPHY_ADDR | word | G4 | Private | 2.5G/high speed PHY(tgphy) indirect access address. | |
| 0xD632 | USB | USB_TGPHY_DATA | word | G4 | Private | tgphy indirect access data. | |
| 0xD634 | USB | USB_TGPHY_CMD | word | G4 | Private | tgphy access command.TGPHY_CMD_BUSY/WR busy and write control. | TGPHY_CMD_BUSY=BIT(0); TGPHY_CMD_WR=BIT(1) |
| 0xD800 | USB | USB_UPS_CTRL | — | G5 | Private | USB power saving (UPS) control. POWER_CUT enables power cut. | POWER_CUT=0x0100 |
| 0xD80A | USB | USB_POWER_CUT | — | G5 | Private | Power-cut control. PWR_EN = power enable; PHASE2_EN = second phase; UPS_EN/USP_PREWAKE = power saving and pre-wake. | PWR_EN=0x0001; PHASE2_EN=0x0008; UPS_EN=BIT(4); USP_PREWAKE=BIT(5) |
| 0xD81A | USB | USB_MISC_0 | word | G5 | Private | Miscellaneous 0. PCUT_STATUS = power-cut status; AD_MASK = analog/power-down mask. | PCUT_STATUS=0x0001; AD_MASK=0xfee0 |
| 0xD81F | USB | USB_MISC_1 | byte | G5 | Private | Miscellaneous 1. BD_MASK/BND_MASK/BL_MASK = various power-down / bonding / blanking masks. | BD_MASK=BIT(0); BND_MASK=BIT(2); BL_MASK=BIT(3) |
| 0xD824 | USB | USB_AFE_CTRL2 | — | G9 | Private | Analog front-end control 2. SEN_VAL_MASK = sense value; SEN_VAL_NORMAL = normal detection; SEL_RXIDLE = select RX idle. | SEN_VAL_MASK=0xf800; SEN_VAL_NORMAL=0xa000; SEL_RXIDLE=0x0100 |
| 0xD826 | USB | USB_UPHY_XTAL | — | G9 | Private | USB PHY / crystal control. OOBS_POLLING = out-of-band polling. | OOBS_POLLING=BIT(8) |
| 0xD842 | USB | USB_UPS_CFG | word | G5 | Private | UPS configuration. SAW_CNT_1MS_MASK = 1 ms count; MID_REVERSE = MDI reversal control. | SAW_CNT_1MS_MASK=0x0fff; MID_REVERSE=BIT(5) |
| 0xD848 | USB | USB_UPS_FLAGS | dword | G5 | Private | UPS flag bank enabling in one place: tuning, clock divider, ALDPS, per-speed EEE, Green, flow control, etc. (19 flag bits). | UPS_FLAGS_R_TUNE=BIT(0); UPS_FLAGS_EN_10M_CKDIV=BIT(1); UPS_FLAGS_250M_CKDIV=BIT(2); UPS_FLAGS_EN_ALDPS=BIT(3); UPS_FLAGS_CTAP_SHORT_DIS=BIT(4); UPS_FLAGS_EN_100M_EEE=BIT(9); UPS_FLAGS_EN_1000M_EEE=BIT(10); UPS_FLAGS_EN_2500M_EEE=BIT(11); UPS_FLAGS_EN_5000M_EEE=BIT(12); UPS_FLAGS_EN_10G_EEE=BIT(13); UPS_FLAGS_SPEED_MASK=(0xf << 16); UPS_FLAGS_EN_EEE=BIT(20); UPS_FLAGS_EN_500M_EEE=BIT(21); UPS_FLAGS_EN_EEE_CKDIV=BIT(22); UPS_FLAGS_EEE_PLLOFF_100=BIT(23); UPS_FLAGS_EEE_PLLOFF_GIGA=BIT(24); UPS_FLAGS_EEE_CMOD_LV_EN=BIT(25); UPS_FLAGS_EN_GREEN=BIT(26); UPS_FLAGS_EN_FLOW_CTR=BIT(27) |
| 0xDC48 | PLA (Ethernet) | PLA_PKG_DET | — | G4 | Private | Package detection. PKG_MASK extracts package ID (e.g. distinguishing QFN68/QFN100). | PKG_MASK=0x1e |
| 0xDC6A | PLA (Ethernet) | PLA_POL_GPIO_CTRL | word | G4 | Private | GPIO/PHY patch control. POL_GPHY_PATCH triggers PHY patch; DACK_DET_EN = acknowledge detection. | DACK_DET_EN=BIT(15); POL_GPHY_PATCH=BIT(4) |
| 0xDD00 | PLA (Ethernet) | PLA_EFUSE_DATA | word | G12 | Private | eFuse data register. | |
| 0xDD02 | PLA (Ethernet) | PLA_EFUSE_CMD | word | G12 | Private | eFuse command.EFUSE_READ_CMD read command; EFUSE_DATA_BIT16 16 bits. | EFUSE_READ_CMD=BIT(15); EFUSE_DATA_BIT16=BIT(7) |
| 0xDD90 | PLA (Ethernet) | PLA_LEDSEL | — | G13 | Public | LED selection register (0xDD90); configures link/activity/speed behaviour of each LED pin. | — |
| 0xDD92 | PLA (Ethernet) | PLA_LED_FEATURE |  | G13 | Private | LED Function/mode control, LED_MODE_MASK select LED mode. | LED_MODE_MASK=0x0700 |
| 0xDE00 | PLA (Ethernet) | PLA_PHYAR | — | G4 | Public | PHY access register (MDIO); writing PHYAR_FLAG triggers Clause 22 register read/write on the internal PHY. | PHYAR_FLAG=0x80000000 |
| 0xE004 | PLA (Ethernet) | PLA_BOOT_CTRL | word | G1 | Public | start control.AUTOLOAD_DONE indicate on-chip firmware/configuration autoload complete. | AUTOLOAD_DONE=0x0002 |
| 0xE007 | PLA (Ethernet) | PLA_LWAKE_CTRL_REG |  | G7 | Private | LAN wake pin control.LANWAKE_PIN configuration LANWAKEB output. | LANWAKE_PIN=BIT(7) |
| 0xE022 | PLA (Ethernet) | PLA_GPHY_INTR_IMR | word | G4 | Private | GPHY interrupt mask.GPHY_STS_MSK status mask; SPEED_DOWN_MSK downshift; SPDWN_RXDV_MSK/SPDWN_LINKCHG_MSK RX ready and link change mask. | GPHY_STS_MSK=0x0001; SPEED_DOWN_MSK=0x0002; SPDWN_RXDV_MSK=0x0004; SPDWN_LINKCHG_MSK=0x0008 |
| 0xE040 | PLA (Ethernet) | PLA_EEE_CR |  | G8 | Public | EEE control.EEE_RX_EN/EEE_TX_EN enable receive/transmit power saving. | EEE_RX_EN=0x0001; EEE_TX_EN=0x0002 |
| 0xE04C | PLA (Ethernet) | PLA_EEE_TXTWSYS | word | G8 | Private | EEE TWSI / system transmit timer. | — |
| 0xE058 | PLA (Ethernet) | PLA_EEE_TXTWSYS_2P5G | word | G8 | Private | 2.5G speed EEE transmit timer. | |
| 0xE080 | PLA (Ethernet) | PLA_EEEP_CR |  | G7 | Private | EEPROM/wake control.EEEP_CR_EEEP_TX transmit related EEPROM control. | EEEP_CR_EEEP_TX=0x0002 |
| 0xE0C0 | PLA (Ethernet) | PLA_MAC_PWR_CTRL | word | G5 | Private | MAC power control 1.D3_CLK_GATED_EN D3 clock gating; MCU_CLK_RATIO set MCU clock ratio; ALDPS_SPDWN_RATIO power saving downshift ratio. | D3_CLK_GATED_EN=0x00004000; MCU_CLK_RATIO=0x07010f07; MCU_CLK_RATIO_MASK=0x0f0f0f0f; ALDPS_SPDWN_RATIO=0x0f87 |
| 0xE0CA | PLA (Ethernet) | PLA_MAC_PWR_CTRL2 |  | G5 | Private | MAC power control 2.MAC_CLK_SPDWN_EN MAC clock downshift; EEE_SPDWN_RATIO EEE downshift ratio. | EEE_SPDWN_RATIO=0x8007; MAC_CLK_SPDWN_EN=BIT(15); EEE_SPDWN_RATIO_MASK=0xff |
| 0xE0CC | PLA (Ethernet) | PLA_MAC_PWR_CTRL3 | — | G5 | Private | MAC power control 3. Per-event clock slow-down enables: L1/U1U2/SUSPEND/PKT_AVAIL/MCU. | PLA_MCU_SPDWN_EN=BIT(14); PKT_AVAIL_SPDWN_EN=0x0100; SUSPEND_SPDWN_EN=0x0004; U1U2_SPDWN_EN=0x0002; L1_SPDWN_EN=0x0001 |
| 0xE0CE | PLA (Ethernet) | PLA_MAC_PWR_CTRL4 | — | G5 | Private | MAC power control 4. Multi-level clock/power slow-down: EEE, TP1000/500/100, IDLE, RXDV, PWRSAVE, TX10M idle. | PWRSAVE_SPDWN_EN=0x1000; RXDV_SPDWN_EN=0x0800; TX10MIDLE_EN=0x0100; IDLE_SPDWN_EN=BIT(6); TP100_SPDWN_EN=0x0020; TP500_SPDWN_EN=0x0010; TP1000_SPDWN_EN=0x0008; EEE_SPDWN_EN=0x0001 |
| 0xE404 | USB | USB_WDT1_CTRL | byte | G6 | Private | Watchdog timer 1 control. WTD1_EN enables it, used for link/suspend timeout monitoring. | WTD1_EN=BIT(0) |
| 0xE428 | PLA (Ethernet) | PLA_WDT6_CTRL | word | G6 | Private | Watchdog timer 6 control. WDT6_SET_MODE sets operating mode. | WDT6_SET_MODE=0x0010 |
| 0xE43C | USB | USB_WDT11_CTRL | — | G6 | Private | Watchdog timer 11 control. TIMER11_EN enables it. | TIMER11_EN=0x0001 |
| 0xE610 | PLA (Ethernet) | PLA_TCR0 | word | G3 | Public | transmit configuration register 0.TCR0_TX_EMPTY transmit empty; TCR0_AUTO_FIFO auto FIFO management. | TCR0_TX_EMPTY=0x0800; TCR0_AUTO_FIFO=0x0080 |
| 0xE612 | PLA (Ethernet) | PLA_TCR1 | — | G3 | Private | TX configuration register 1. VERSION_MASK extracts version; IFG_MASK sets interpacket gap (96/144 ns). | VERSION_MASK=0x7cf0; IFG_MASK=(BIT(3) \| BIT(9) \| BIT(8)); IFG_144NS=BIT(9); IFG_96NS=(BIT(9) \| BIT(8)) |
| 0xE615 | PLA (Ethernet) | PLA_MTPS | byte | G3 | Private | TX multi-packet / medium selection. MTPS_JUMBO/DEFAULT set jumbo and default FIFO packet thresholds. | MTPS_JUMBO=(12 * 1024 / 64); MTPS_DEFAULT=(6 * 1024 / 64) |
| 0xE618 | PLA (Ethernet) | PLA_TXFIFO_CTRL | dword/word | G3 | Private | TX FIFO control; sets TX thresholds (NORMAL/NORMAL2). | TXFIFO_THR_NORMAL=0x00400008; TXFIFO_THR_NORMAL2=0x01000008 |
| 0xE61A | PLA (Ethernet) | PLA_TXFIFO_FULL | word | G3 | Private | transmit FIFO full threshold/status register. | |
| 0xE800 | PLA (Ethernet) | PLA_RSTTALLY |  | G2 | Private | statistics counter reset.TALLY_RESET clear to zero tally. | TALLY_RESET=0x0001 |
| 0xE813 | PLA (Ethernet) | PLA_CR | byte | G2 | Public | command register.CR_RST reset; CR_RE receive enable; CR_TE transmit enable. | CR_RST=0x10; CR_RE=0x08; CR_TE=0x04 |
| 0xE81C | PLA (Ethernet) | PLA_CRWECR | byte | G2 | Private | configuration write enable/CR write control.CRWECR_CONFIG allow configuration; CRWECR_NORAML normal mode. | CRWECR_NORAML=0x00; CRWECR_CONFIG=0xc0 |
| 0xE81E | PLA (Ethernet) | PLA_CONFIG12 | — | G2 | Private | MAC configuration registers 1/2 (basic settings such as speed, duplex, link). | — |
| 0xE820 | PLA (Ethernet) | PLA_CONFIG34 | word | G2 | Private | MAC configuration register 3/4.LINK_ON_WAKE_EN/LINK_OFF_WAKE_EN link up down wake enable. | LINK_ON_WAKE_EN=0x0010; LINK_OFF_WAKE_EN=0x0008 |
| 0xE822 | PLA (Ethernet) | PLA_CONFIG5 | word | G2 | Private | MAC configuration register 5. BWF/MWF/UWF_EN = broadcast/multicast/unicast wake frames; SPI_EN = enable SPI; LAN_WAKE_EN = LAN wake enable. | BWF_EN=0x0040; MWF_EN=0x0020; UWF_EN=0x0010; SPI_EN=BIT(3); LAN_WAKE_EN=0x0002 |
| 0xE84C | PLA (Ethernet) | PLA_PHY_PWR | — | G5 | Private | PHY power control. TX_10M_IDLE_EN = 10M idle power saving; PFM_PWM_SWITCH = power mode switch; TEST_IO_OFF = test shutoff. | TX_10M_IDLE_EN=0x0080; PFM_PWM_SWITCH=0x0040; TEST_IO_OFF=BIT(4) |
| 0xE84F | PLA (Ethernet) | PLA_OOB_CTRL | byte | G1 | Private | Out-of-band control. NOW_IS_OOB = currently out-of-band; LINK_LIST_READY = link list ready; DIS_MCU_CLROOB; TX/RXFIFO_EMPTY = empty flags. | NOW_IS_OOB=0x80; TXFIFO_EMPTY=0x20; RXFIFO_EMPTY=0x10; LINK_LIST_READY=0x02; DIS_MCU_CLROOB=0x01; FIFO_EMPTY=(TXFIFO_EMPTY \| RXFIFO_EMPTY) |
| 0xE854 | PLA (Ethernet) | PLA_CPCR | — | G2 | Private | C+ command register. FLOW_CTRL_EN = enable flow control; CPCR_RX_VLAN = RX VLAN processing. | FLOW_CTRL_EN=BIT(0); CPCR_RX_VLAN=0x0040 |
| 0xE858 | PLA (Ethernet) | PLA_MISC_0 |  | G2 | Private | MAC miscellaneous control 0. | |
| 0xE85A | PLA (Ethernet) | PLA_MISC_1 |  | G2 | Private | MAC miscellaneous control 1.RXDY_GATED_EN enable RX ready clock gating. | RXDY_GATED_EN=0x0008 |
| 0xE86C | PLA (Ethernet) | PLA_OCP_GPHY_BASE | word | G4 | Private | Page base selection for indirect access to GPHY private registers; works with the 0xB000 window to access vendor PHY extension registers. | — |
| 0xE890 | PLA (Ethernet) | PLA_TALLYCNT | — | G2 | Private | Network statistics counter bank (TX/RX OK, errors, broadcast, multicast, etc.). | — |
| 0xE8DE | PLA (Ethernet) | PLA_SFF_STS_7 | — | G4 | Private | Special function status. RE_INIT_LL = re-initialise link; MCU_BORW_EN = MCU buffer/read-write enable. | RE_INIT_LL=0x8000; MCU_BORW_EN=0x4000 |
| 0xE908 | PLA (Ethernet) | PLA_PHYSTATUS | word | G4 | Public | PHY status register reflecting link, speed, duplex, TX/RX status, etc. | — |
| 0xE90A | PLA (Ethernet) | PLA_CONFIG6 |  | G2 | Private | MAC configuration register 6.LANWAKE_CLR_EN control wake clear. | LANWAKE_CLR_EN=BIT(0) |
| 0xE952 | PLA (Ethernet) | PLA_USB_CFG | — | G2 | Private | MAC/USB configuration. EN_G_LIP/EN_XG_LIP enable 5G/10G Low Power Idle (LIP). | EN_XG_LIP=BIT(1); EN_G_LIP=BIT(2) |
| 0xFC26 | PLA (Ethernet) | PLA_BP_BA | word | G14 | Hidden | 8051 breakpoint base address (Break Point Base); works with BP0~15 to set breakpoint addresses. | — |
| 0xFC28 | PLA (Ethernet) | PLA_BP_0 | word | G14 | Hidden | breakpoint 0 address register. | |
| 0xFC2A | PLA (Ethernet) | PLA_BP_1 | word | G14 | Hidden | breakpoint 1 address register. | |
| 0xFC2C | PLA (Ethernet) | PLA_BP_2 | word | G14 | Hidden | breakpoint 2 address register. | |
| 0xFC2E | PLA (Ethernet) | PLA_BP_3 | word | G14 | Hidden | breakpoint 3 address register. | |
| 0xFC30 | PLA (Ethernet) | PLA_BP_4 | word | G14 | Hidden | breakpoint 4 address register. | |
| 0xFC32 | PLA (Ethernet) | PLA_BP_5 | word | G14 | Hidden | breakpoint 5 address register. | |
| 0xFC34 | PLA (Ethernet) | PLA_BP_6 | word | G14 | Hidden | breakpoint 6 address register. | |
| 0xFC36 | PLA (Ethernet) | PLA_BP_7 | word | G14 | Hidden | breakpoint 7 address register. | |
| 0xFC38 | PLA (Ethernet) | PLA_BP_EN | byte/word | G14 | Hidden | Breakpoint enable register; turns on breakpoint matching. | — |
| 0xFC38 | PLA (Ethernet) | PLA_BP_8 | word | G14 | Hidden | breakpoint 8 address register. | |
| 0xFC38 | USB | USB_BP_8 | word | G14 | Hidden | USB domain breakpoint 8. | |
| 0xFC3A | PLA (Ethernet) | PLA_BP_9 | word | G14 | Hidden | breakpoint 9 address register. | |
| 0xFC3A | USB | USB_BP_9 | word | G14 | Hidden | USB domain breakpoint 9. | |
| 0xFC3C | PLA (Ethernet) | PLA_BP_10 | word | G14 | Hidden | breakpoint 10 address register. | |
| 0xFC3C | USB | USB_BP_10 | word | G14 | Hidden | USB domain breakpoint 10. | |
| 0xFC3E | PLA (Ethernet) | PLA_BP_11 | word | G14 | Hidden | breakpoint 11 address register. | |
| 0xFC3E | USB | USB_BP_11 | word | G14 | Hidden | USB domain breakpoint 11. | |
| 0xFC40 | PLA (Ethernet) | PLA_BP_12 | word | G14 | Hidden | breakpoint 12 address register. | |
| 0xFC40 | USB | USB_BP_12 | word | G14 | Hidden | USB domain breakpoint 12. | |
| 0xFC42 | PLA (Ethernet) | PLA_BP_13 | word | G14 | Hidden | breakpoint 13 address register. | |
| 0xFC42 | USB | USB_BP_13 | word | G14 | Hidden | USB domain breakpoint 13. | |
| 0xFC44 | PLA (Ethernet) | PLA_BP_14 | word | G14 | Hidden | breakpoint 14 address register. | |
| 0xFC44 | USB | USB_BP_14 | word | G14 | Hidden | USB domain breakpoint 14. | |
| 0xFC46 | PLA (Ethernet) | PLA_BP_15 | word | G14 | Hidden | breakpoint 15 address register. | |
| 0xFC46 | USB | USB_BP_15 | word | G14 | Hidden | USB domain breakpoint 15. | |
| 0xFC48 | PLA (Ethernet) | PLA_BP2_EN | word | G14 | Hidden | Second group breakpoint enable. | — |
| 0xFC48 | USB | USB_BP2_EN | word | G14 | Hidden | USB-domain second group breakpoint enable. | — |
| 0xFFFE0000 | Other | RX_LEN_MASK_2 | — | G16 | Constant | Receive-length mask constant (32-bit) used to parse the frame-length field in RX descriptors; not an OCP register. | — |
