# Lyra

![Lyra Cover](./renders/cover.png)

Lyra is a compact `72 × 46 mm` portable Hi-Fi audio player built around an `RP2350A`, an `IDC777-1` Bluetooth audio module, and three `CS43131-CNZR` DACs driving both `3.5 mm` single-ended and `4.4 mm` Pentaconn balanced outputs. It's a 4-layer `1.6 mm` FR4 board with USB-C charging, Li-Po power path management, microSD storage, tactile media buttons, and a floating landscape TFT over an 8-pin FPC connector.

I wanted an all-in-one Snowsky Echo Mini–inspired player without stacking breakout boards, so the MCU, isolated `1.8 V` LDO rails, level translators, DAC stages, and wireless module all sit on one dense 4-layer PCB tucked inside a simple 2-piece M2-bolted enclosure. The landscape display mounts into a recessed pocket in the top shell right above `RP2350A`, looping its flex cable down into `FPC1`, while a single-cell Li-Po pouch battery sits cleanly underneath `B.Cu` inside the bottom shell.

## How to put it together

1. Print [`lyra-case-bottom.stl`](./production/3d/lyra-case-bottom.stl) and [`lyra-case-top.stl`](./production/3d/lyra-case-top.stl) in PLA or PETG (`0.16–0.20 mm` layer height; the top shell prints flat face-down with no supports on the cosmetic face)
2. Drop the landscape TFT glass into the internal display pocket on the underside of the top shell and slide its 8-pin ribbon into `FPC1` (`FH34D-8S-0.5SH`), locking the ZIF latch
3. Seat the `48 × 30 mm` (max ~5 mm thick) 1S Li-Po pouch battery in the bottom shell bay and plug its `JST-PH` lead into `J2` on `B.Cu`
4. Set the routed PCB onto the four corner M2 standoffs (`H1`–`H4`), align the USB-C, `3.5 mm`, `4.4 mm`, microSD, and tactile switch cutouts, close the top shell, and fasten with four `M2 × 10 mm` socket-head screws
5. Before fabricating the PCB from [`/hardware/lyra/`](./hardware/lyra/) using [`BOM.csv`](./BOM.csv), resolve the remaining KiCad DRC items noted below (via annular/drill size, `1` clearance, `1` dangling track, `16` GND zone islands, and syncing `SW4`–`SW7` to `TS36CA-0.6-250gf-031` in sheet 10)
6. Plug in USB-C, hold `BOOT` (`SW3`) + tap `RESET` (`SW2`) through the top-shell pinholes (or use `SWCLK`/`SWDIO` test pads `TP301`/`TP302`) to flash firmware

## Pictures

![Lyra Exploded Case Assembly](./renders/case_exploded.png)

![Lyra PCB with Floating Display](./renders/lyra_pcb_display.png)

![Lyra 3D Exploded Layer Stack](./renders/3d_layers.png)

![All PCB Layers Overview](./renders/layers/all_layers_overview.png)

<details>
<summary>Copper layers full res</summary>

| Layer | Preview | Layer | Preview |
|---|---|---|---|
| **F.Cu** (Top) | ![F.Cu](./renders/layers/01_F_Cu.png) | **In1.Cu** (Inner 1) | ![In1.Cu](./renders/layers/02_In1_Cu.png) |
| **In2.Cu** (Inner 2) | ![In2.Cu](./renders/layers/03_In2_Cu.png) | **B.Cu** (Bottom) | ![B.Cu](./renders/layers/04_B_Cu.png) |

</details>

![Lyra Schematic Sheets Overview](./renders/schematic.png)

## Files and CAD

- **3D Models & Case:** [`/production/3d/`](./production/3d/) with [`lyra-pcb.step`](./production/3d/lyra-pcb.step), [`lyra-case-bottom.stl`](./production/3d/lyra-case-bottom.stl), and [`lyra-case-top.stl`](./production/3d/lyra-case-top.stl) (`76.6 × 50.6 × 18.3 mm` assembled outer envelope, `4× M2` counterbored bosses, cutouts for USB-C, `4.4 mm`, `3.5 mm`, microSD, `SW1`–`SW7`, and landscape display window)
- **KiCad 10 Hardware:** [`/hardware/lyra/`](./hardware/lyra/) (`lyra.kicad_sch` + 10 hierarchical sheets `sheet1_usbc_charger.kicad_sch`–`sheet10_buttons.kicad_sch`, `lyra.kicad_pcb`, `lyra.kicad_pro`)
- **Production & Assembly:** [`/production/`](./production/), [`/production/assembly/`](./production/assembly/) ([`BOM.csv`](./production/assembly/BOM.csv), [`lyra-CPL-pos.csv`](./production/assembly/lyra-CPL-pos.csv), [`lyra-schematic.pdf`](./production/assembly/lyra-schematic.pdf)), and [`lyra-drc-report.json`](./production/lyra-drc-report.json)
- **Libraries and Renders:** [`/libs/`](./libs/), [`/renders/`](./renders/), and [`/renders/layers/`](./renders/layers/)

## Quick hardware notes

- **Power & Charging:** 16-pin USB-C (`J1`) with `5.1 kΩ` CC pulldowns (`R1`, `R2`) and `USBLC6-2SC6` (`U1`) ESD protection into a `BQ24075RGT` (`U2`) power-path Li-Po charger (`~500 mA` `ILIM`, `~247 mA` fast charge, NTC thermistor `TH1`), feeding a `TPS63070RNMR` (`U3`) buck-boost regulated to `3.3 V` (`TPS63070` + `1.5 µH` `U4`) with a slide power switch (`SW1`) and `1:2` `BAT_ADC` divider (`R22`, `R23`)
- **MCU & Storage:** `RP2350A` (`U5`, QFN-60) with `16 MB` QSPI flash (`U6`, `W25Q128JVP`), `12 MHz` crystal (`Y1`), `BOOT`/`RESET` tactile switches (`SW3`/`SW2`), `SWD` test pads (`TP301`, `TP302`), and a Molex `104031-0811` push-push microSD slot (`J4`) with `33 Ω` series damping resistors
- **Bluetooth Audio:** `IDC777-1` BLE module (`U7`) tucked in the top-left corner with a full copper keepout (`BT_ANT_KEEPOUT`) across all 4 layers beneath the ceramic chip antenna
- **Isolated Audio Architecture:** Four `TPS7A20` ultra-low-noise LDOs (`U8`–`U10` at `1.8 V` for `1V8_A`, `1V8_D`, `1V8_CP`; `U17` at `3.0 V` for `3V0_LCD`), `SN74AXC4T245` (`U11`) I2S level translator, `PCA9306` (`U12`) I2C level translator, `74LVC2G125` (`U13`) clock buffer, and three `CS43131-CNZR` DACs — `U14` driving `3.5 mm` TRS (`J3`), and `U15`/`U16` in dual-mono differential mode driving `4.4 mm` balanced (`J6`)
- **Display & Controls:** `SN74LVC244ARKSR` (`U18`) display SPI buffer into `FPC1` (`FH34D-8S-0.5SH`) with high-side PWM backlight driver (`Q6`, `Q7`) and four edge-actuated `TS36CA-0.6-250gf-031` media buttons (`SW4`–`SW7`) hardware-debounced with `10 kΩ / 100 nF` RC networks

## BOM

Main CSV is [`BOM.csv`](./BOM.csv) and copied identically to [`production/assembly/BOM.csv`](./production/assembly/BOM.csv) (derived from the placed PCB parts; 219 components across 59 line items, plus enclosure and battery hardware).

| Designators | Part / Value | Footprint | Qty |
|---|---|---|---|
| `U5` | `RP2350A` Dual Cortex-M33 MCU | `RP2350A_QFN60` | 1 |
| `U6` | `W25Q128JVP` 16 MB QSPI Flash | `WSON-8-1EP_6x5mm` | 1 |
| `U7` | `IDC777-1` BLE Audio Module | `IDC777-1_60Pad_11.8x22.2mm` | 1 |
| `U14,U15,U16` | `CS43131-CNZR` Hi-Fi DAC | `TQFN-40_L5.0-W5.0-P0.40` | 3 |
| `U2` | `BQ24075RGT` Li-Po Charger + Power Path | `VQFN-16_3x3mm` | 1 |
| `U3` | `TPS63070RNMR` 3.3 V Buck-Boost | `VQFN-15_L3.0-W2.5` | 1 |
| `U4` | `SRP4020TA-1R5M` 1.5 µH Inductor | `IND-SMD_L4.5-W4.1` | 1 |
| `L1` | `3.3uH` Inductor (RP2350 VREG) | `L_Abracon_AOTA-B201610S` | 1 |
| `U8,U9,U10` | `TPS7A2018PDBVR` 1.8 V LDO | `SOT-23-5` | 3 |
| `U17` | `TPS7A2030PDBVR` 3.0 V LDO (LCD) | `SOT-23-5` | 1 |
| `U11` | `SN74AXC4T245RSVR` 4-bit Translator | `UQFN-16_L2.6-W1.8` | 1 |
| `U12` | `PCA9306DC` I2C Translator | `VSSOP-8_2.3x2mm` | 1 |
| `U13` | `74LVC2G125` Dual Clock Buffer | `VSSOP-8_2.3x2mm` | 1 |
| `U18` | `SN74LVC244ARKSR` Octal LCD Buffer | `VQFN-20_2.5x4.5mm` | 1 |
| `U1` | `USBLC6-2SC6` USB ESD Array | `SOT-23-6` | 1 |
| `Y1` | `ABM8-272-T3` 12 MHz Crystal | `Crystal_SMD_3225-4Pin` | 1 |
| `Q3,Q7` | `AO3401A` P-MOSFET | `SOT-23` | 2 |
| `Q1,Q2,Q4,Q5,Q6` | `MMBT3904` NPN Transistor | `SOT-23` | 5 |
| `J1` | `TYPE-C-31-M-12` USB-C Receptacle | `USB_C_Receptacle_HRO_TYPE-C-31-M-12` | 1 |
| `J2` | `S2B-PH-SM4-TB` Battery Header | `JST_PH_S2B-PH-SM4-TB` | 1 |
| `J3` | `SJ-3523-SMT-TR` 3.5 mm TRS Jack | `SJ-3523-SMT_Physical_Pins` | 1 |
| `J6` | `GT-3321667P-01` 4.4 mm Balanced Jack | `AUDIO-TH_GT-3321667P-01` | 1 |
| `J4` | `104031-0811` Push-Push microSD | `microSD_HC_Molex_104031-0811` | 1 |
| `FPC1` | `FH34D-8S-0.5SH` 8-pin 0.5 mm FPC | `FPC-SMD_8P-P0.50` | 1 |
| `SW1` | `SSSS810701` Slide Power Switch | `SW-SMD_SSSS810701` | 1 |
| `SW2,SW3` | `PTS810SJK250SMTRLFS` Tact Switch | `PTS810_Physical_Pins` | 2 |
| `SW4,SW5,SW6,SW7` | `TS36CA-0.6-250gf-031` Edge Switch | `SW-SMD_SHOU_TS36CA-0.6` | 4 |
| `FB1,FB2` | `220Ω @100MHz` Ferrite Bead | `L_0805_2012Metric` | 2 |
| `TH1` | `10k` NTC Thermistor | `SolderWire-0.15sqmm_1x02` | 1 |
| `TP301,TP302,TP305` | `SWCLK`, `SWDIO`, `GND` Test Pads | `TestPoint_Pad_D1.0mm` | 3 |
| `C*` | Passives (`15 pF` – `22 µF` MLCCs) | `0402` / `0603` / `0805` | 104 |
| `R*` | Resistors (`0 Ω` – `470 kΩ`) | `R_0402_1005Metric` | 67 |
| *Mechanical* | 2-Piece Case (`lyra-case-top/bottom.stl`) | 3D Printed PLA/PETG + `4× M2×10mm` | 1 set |
| *Display & Battery* | Landscape SPI TFT (8-pin 0.5 mm FPC) + 1S Li-Po | `~31×17.6 mm` TFT + `≤48×30×4.5 mm` Li-Po | 1 set |
