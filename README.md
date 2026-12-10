<div align="center">

# Aper-Oculus

**Open-source AMD Kria K26 carrier board for high-speed cameras**

[![KiCad 5.1.10](https://img.shields.io/badge/KiCad-5.1.10-314CB0?style=for-the-badge&logo=kicad&logoColor=white)](https://www.kicad.org/blog/2021/05/KiCad-5.1.10-Release/)
[![Board V1](https://img.shields.io/badge/Board-V1-2E7D32?style=for-the-badge)](#current-state)
[![SOM Kria K26](https://img.shields.io/badge/SOM-Kria_K26-B71C1C?style=for-the-badge)](#which-som-fits)
[![License GPL-3.0](https://img.shields.io/badge/License-GPL--3.0-57606A?style=for-the-badge)](LICENSE)

<img src="docs/images/aper-oculus-v1.png" width="820" alt="Aper-Oculus V1 carrier board, SOM side, rendered in KiCad 10">

</div>

> [!NOTE]
> **The design files are in KiCad 5.1.10 format.** The V1 renders on this page were made in KiCad 10.

Aper-Oculus (part number APT-KRIA-FMC) connects a Sony SLVS-EC image sensor, two MIPI cameras and an FMC card to one Kria K26 SOM. It is the reference platform for ApotheoTech's SLVS-EC, CoaXPress and NVMe IP cores. An IMU and a barometer are on board for drone work.

Build it from the files here, or [order an assembled board](https://www.apotheotech.com/dev-boards/aper-oculus).

## Current state

As of December 9, 2026.

| | Status | Details |
|---|---|---|
| **Design files** | ✅ KiCad 5.1.10 | Schematic, 16-layer layout, project libraries and Gerbers |
| **Design checks** | ✅ Routed and in sync | Fully routed, layout matches the schematic |
| **Board** | ✅ V1 | Built and running, [made to order](https://www.apotheotech.com/dev-boards/aper-oculus) |
| **SLVS-EC** | ✅ Validated | Sony IMX530, IMX547 and IMX421 on 2 lanes |
| **Linux** | ✅ Boots | PetaLinux 2025.2 and Ubuntu 24.04 from microSD, with a desktop on DisplayPort |
| **PIC firmware** | 🟡 Basic | Starts all supplies, handles the reset button and the MIPI camera resets. Still open: reading the FMC card's EEPROM and setting VADJ from it |
| **Pin constraints** | 🟡 MIPI only | There is an [XDC for the two MIPI connectors](https://github.com/ApotheoTech/gtaylormb_imx219/blob/main/aper-oculus.xdc). SLVS-EC and FMC pins are only in the [schematic](PDFS/APT-KRIA-FMC.pdf) so far |
| **Datasheet** | ⬜ Planned | Until then, use the [schematic](PDFS/APT-KRIA-FMC.pdf) and the tables below |

## The board

147.4 x 90 mm, 16 layers, 1.6 mm thick. Four 3.4 mm mounting holes on a 140.6 x 83.2 mm pattern.

**SOM side** (KiCad layer BOT_16)

<img src="docs/images/connectors-som-side.png" alt="SOM side with all connectors labelled">

**Sensor side** (KiCad layer TOP_01)

<img src="docs/images/connectors-sensor-side.png" alt="Sensor side with the SLVS-EC connector, microSD slot and boot switch labelled">

| | Interface | What is wired |
|---|---|---|
| J21 | SLVS-EC sensor | FRAMOS 60-pin connector. 2 lanes into GTH receivers, I2C or SPI control, sync and trigger lines |
| J1 | FMC (VITA 57.1) | HPC connector. All 34 LA pairs, 4 GTH TX, 2 GTH RX, GBTCLK0, CLK0, CLK1. The HA and HB pairs are not connected |
| J13, J14 | 2x MIPI CSI-2 | 4 lanes each, 22-pin Raspberry Pi pinout |
| J4 | DisplayPort | 2 lanes from the PS |
| J5 | USB 3.0 host | Type A |
| J7 | SATA | One port, data only. Power the drive separately |
| J6 | microSD | SD 3.0, bootable |
| J8 | Micro USB | JTAG and UART through an FT4232H |
| J9 | JTAG | 14-pin, 2 mm, for an AMD programming cable |
| U9, IC22 | Motion and pressure | ICM-42688-P 6-axis IMU, MS5611 barometer |
| J2, J10 | Power in, power switch | 12 V DC, 5.5 x 2.5 mm plug, center positive |
| S1, S2, U5 | Reset, firmware update, boot mode | Two buttons and a 4-position switch |
| J11, J12, J15, J16 | Headers | 12 V fan, I2C for the Si5332 clock generator, PIC programming, watchdog |

| With a K26 SOM and a CoaXPress FMC card | With a FRAMOS sensor module |
|---|---|
| <img src="docs/images/with-som-and-fmc.jpg" alt="Carrier with SOM and FMC card"> | <img src="docs/images/with-framos-sensor.jpg" alt="Carrier with FRAMOS sensor module"> |

<sub>These two renders show the first layout, before the board grew by 10 mm for the USB Type A connector and got its power switch.</sub>

## Which SOM fits

You need a K26 SOM with **both** 240-pin connectors: a production K26 or the SOM from the KR260 kit. The SOM from the KV260 kit has only one and does not work here.

## Block diagram

```mermaid
flowchart LR
    SENS(["SLVS-EC sensor<br/>J21"]):::cam
    MIPI(["2x MIPI camera<br/>J13, J14"]):::cam
    ENV["IMU and barometer"]:::cam
    FMC(["FMC card<br/>J1"]):::fmc
    subgraph SOM["Kria K26 SOM"]
        PL["Programmable logic<br/>GTH and I/O banks"]:::core
        PS["Processing system<br/>PS-GTR and MIO"]:::core
    end
    CLK["Clocks<br/>Si570, Si5332, 200 MHz"]:::ctl
    PIC["PIC supervisor<br/>supplies and resets"]:::ctl
    DP(["DisplayPort<br/>J4"]):::port
    USB(["USB 3.0 host<br/>J5"]):::port
    SATA(["SATA<br/>J7"]):::port
    SD[("microSD<br/>J6")]:::mem
    DBG(["USB JTAG, UART<br/>J8"]):::port
    SENS == "2 lanes" ==> PL
    MIPI == "2x 4 lanes" ==> PL
    ENV --> PL
    FMC <== "4 TX, 2 RX, 34 LA" ==> PL
    PL <--> PS
    PS == "2 lanes" ==> DP
    PS <==> USB
    PS <==> SATA
    PS <--> SD
    PS <--> DBG
    CLK -. "reference clocks" .-> SOM
    PIC -. "power-up, reset" .-> SOM
    classDef port fill:#eceff1,stroke:#455a64,color:#000
    classDef fmc  fill:#c8e6c9,stroke:#2e7d32,color:#000
    classDef cam  fill:#bbdefb,stroke:#1565c0,color:#000
    classDef mem  fill:#e1bee7,stroke:#6a1b9a,color:#000
    classDef ctl  fill:#ffe0b2,stroke:#e65100,color:#000
    classDef core fill:#bbdefb,stroke:#1565c0,stroke-width:3px,color:#000
    style SOM fill:none,stroke:#78909c,stroke-dasharray:6 4
```

Blue is sensor input and the SOM, green the FMC card, purple storage, orange clocks and supervision. Thick arrows are high-speed lanes, dotted arrows are clocks and control.

## First power-up

1. Mount the SOM on J17 and J3.
2. Put a bootable card in J6. The [PetaLinux and Ubuntu guide](https://github.com/ApotheoTech/ao_petalinux_display) builds one.
3. Set boot switch U5 to `1110` (M3 M2 M1 M0) to boot from the card. A closed switch is 0.
4. Connect J8 to a PC and open the serial console at 115200 8N1.
5. Plug 12 V into J2 and slide J10 to ON.

> [!WARNING]
> **Keep VADJ between 1.2 and 1.8 V.** It supplies the FMC card and the SOM's I/O banks at the same time. With a FRAMOS sensor attached it has to stay at 1.8 V, which is the default.

## Open the design

1. Install KiCad 5.1.10 or newer. Older Windows installers are in the [KiCad archive](https://downloads.kicad.org/kicad/windows/explore/stable).
2. Open `APT-KRIA-FMC.pro`. The project brings its own symbol and footprint libraries, so there is nothing to set up.

To build V1 as it is, send out `Gerber_APT_KRIA_FMC_2_8_23.zip`. If you plot your own set and KiCad asks to refill the zones, choose **Continue without Refill** to get the same copper.

## What is in this repository

```
Aper-Oculus
├── APT-KRIA-FMC.pro                  open this one
├── APT-KRIA-FMC.sch                  top sheet, plus one .sch per section
├── APT-KRIA-FMC.kicad_pcb            16-layer layout
├── APT-KRIA-FMC-rescue.lib           rescued Si570 symbol
├── ApotheoTech.lib                   project symbols
├── ApotheoTech_CXP_Lib.pretty/       project footprints
├── 3d_models/                        STEP models for the 3D viewer
├── Gerber_APT_KRIA_FMC_2_8_23.zip    Gerbers and drill files for V1
├── APT-KRIA-FMC.html                 bill of materials, open it in a browser
├── PDFS/                             schematic as PDF, 20 sheets
├── SW/SI5332_Clock_Builder/          ClockBuilder Pro project for the Si5332
├── Renders/                          renders of the first layout
├── docs/images/                      pictures in this README
└── LICENSE                           GPL-3.0
```

## Software and related projects

| Project | What it is |
|---|---|
| [Aper-Oculus_PIC_SW](https://github.com/ApotheoTech/Aper-Oculus_PIC_SW) | Firmware for the PIC supervisor, programmed through J15 |
| [ao_petalinux_display](https://github.com/ApotheoTech/ao_petalinux_display) | PetaLinux 2025.2 and Ubuntu 24.04 on this board, step by step |
| [gtaylormb_imx219](https://github.com/ApotheoTech/gtaylormb_imx219) | Raspberry Pi camera v2 (IMX219) over MIPI to DisplayPort, 1080p at 30 fps |
| [APT-V01-FMC](https://github.com/ApotheoTech/APT-V01-FMC) | GPIO FMC card |
| [SLVS-EC RX](https://www.apotheotech.com/ip-cores/slvs-ec), [CoaXPress 2.1](https://www.apotheotech.com/ip-cores/cxp), [NVMe](https://www.apotheotech.com/ip-cores/nvme) | IP cores with a reference design for this board, licensed separately |

## Updates

### 12/09/2026

New README, with V1 renders made in KiCad 10. The design files are in KiCad 5.1.10 format.

<details>
<summary>Older updates</summary>

### 12/21/2023

Fixed some small resistor part numbers, mostly been working on FPGA design side of things. Restructuring repository for easier movement.

### 11/29/2022

I've been waiting for 4 months for 1 part! Now that it has arrived production can commence, which will take about a month. Testing and space for respin is reserved for February. March is tentative launch date.

For board updates: fixed massive issue with Raspberry Pi connectors not being correct, also made SLVS-EC lanes length matched and shorter to ensure better signal integrity. Remember to take extreme caution for CMOS chips that support SLVS-EC and SLVS! The output lane number might change based on the mode you're selecting!

### 5/28/2022

The board's size was increased by 10mm to simplify layout and add a USB A 3.0 connector to the board. The layer count was also increased from 14 to 16 to accommodate necessary power for the board.
Changed power control device from IGLOO Nano to PIC for ability to follow IPMI FMC standard, by reading IPMI EEPROM on FMC and setting VADJ to correct voltage before releasing board reset, and establishing CC_PL_GOOD.

</details>

## License

Copyright 2023-2026 ApotheoTech LLC. The hardware design files are released under the [GPL-3.0](LICENSE). The IP cores are separate products and are not covered by it.

Questions: [info@apotheotech.com](mailto:info@apotheotech.com)
