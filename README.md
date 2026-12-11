# Lyra

![Lyra Cover](./renders/cover.png)

Lyra is a 72 x 46 mm portable music player I designed in KiCad. It runs on an RP2350A, uses an IDC777-1 Bluetooth module, plays from microSD, and has three CS43131 DACs for both 3.5 mm and 4.4 mm balanced headphone outputs.

I wanted a tiny Snowsky Echo Mini style player on one 8-layer board instead of wiring breakout boards together. The screen sits over the RP2350A in the top case half with its flex cable going down into FPC1, and a small 1S Li-Po battery sits under the board in the bottom half.

## What is on the board

- RP2350A + 16 MB flash + 12 MHz crystal
- IDC777-1 Bluetooth module (top left corner with copper keepout under the antenna)
- Three CS43131 DACs (one for 3.5 mm SE, two in mono for 4.4 mm balanced)
- USB-C with ESD protection, BQ24075 battery charger, TPS63070 3.3V buck-boost
- Separate 1.8V TPS7A20 LDOs for the DAC analog, digital, and charge pump rails, plus a 3.0V LDO for the display
- MicroSD slot, slide power switch, 4 side playback buttons, plus boot/reset buttons

## Case and assembly

1. Print [`lyra-case-top.stl`](./production/3d/lyra-case-top.stl) and [`lyra-case-bottom.stl`](./production/3d/lyra-case-bottom.stl)
2. Drop the landscape display into the top shell cutout and plug its 8-pin flex into `FPC1`
3. Put a 1S Li-Po battery (up to ~48 x 30 x 4.5 mm) in the bottom shell and plug it into `J2`
4. Put the PCB on the corner standoffs, close the top, and bolt it together with four M2 x 10 mm screws
5. Flash over USB-C using the BOOT / RESET pinholes or the SWD pads

## Renders

![Exploded Case](./renders/case_exploded.png)

![PCB and Display](./renders/lyra_pcb_display.png)

![Layer Stack](./renders/3d_layers.png)

![All Layers](./renders/layers/all_layers_overview.png)

<details>
<summary>All layers full res</summary>

| Layer | Preview | Layer | Preview |
|---|---|---|---|
| **F.Cu** | ![F.Cu](./renders/layers/01_F_Cu.png) | **In1.Cu** | ![In1.Cu](./renders/layers/02_In1_Cu.png) |
| **In2.Cu** | ![In2.Cu](./renders/layers/03_In2_Cu.png) | **In3.Cu** | ![In3.Cu](./renders/layers/04_In3_Cu.png) |
| **In4.Cu** | ![In4.Cu](./renders/layers/05_In4_Cu.png) | **In5.Cu** | ![In5.Cu](./renders/layers/06_In5_Cu.png) |
| **In6.Cu** | ![In6.Cu](./renders/layers/07_In6_Cu.png) | **B.Cu** | ![B.Cu](./renders/layers/08_B_Cu.png) |
| **F.Mask** | ![F.Mask](./renders/layers/09_F_Mask.png) | **B.Mask** | ![B.Mask](./renders/layers/10_B_Mask.png) |
| **F.SilkS** | ![F.SilkS](./renders/layers/11_F_SilkS.png) | **B.SilkS** | ![B.SilkS](./renders/layers/12_B_SilkS.png) |

</details>

![Schematic](./renders/schematic.png)

## Files

- KiCad project: [`/hardware/lyra/`](./hardware/lyra/)
- Case STLs and board STEP: [`/production/3d/`](./production/3d/)
- BOM, CPL, schematic PDF: [`/production/assembly/`](./production/assembly/) and [`BOM.csv`](./BOM.csv)
- DRC report: [`lyra-drc-report.json`](./production/lyra-drc-report.json)

## BOM

Full CSV is [`BOM.csv`](./BOM.csv) (also copied to [`production/assembly/BOM.csv`](./production/assembly/BOM.csv), 219 placed parts across 59 line items).

| Designators | Part / Value | Footprint | Qty |
|---|---|---|---|
| `U5` | `RP2350A` | `RP2350A_QFN60` | 1 |
| `U6` | `W25Q128JVP` | `WSON-8-1EP_6x5mm` | 1 |
| `U7` | `IDC777-1` | `IDC777-1_60Pad_11.8x22.2mm` | 1 |
| `U14,U15,U16` | `CS43131-CNZR` | `TQFN-40_L5.0-W5.0-P0.40` | 3 |
| `U2` | `BQ24075RGT` | `VQFN-16_3x3mm` | 1 |
| `U3` | `TPS63070RNMR` | `VQFN-15_L3.0-W2.5` | 1 |
| `U4` | `SRP4020TA-1R5M` | `IND-SMD_L4.5-W4.1` | 1 |
| `L1` | `3.3uH` | `L_Abracon_AOTA-B201610S` | 1 |
| `U8,U9,U10` | `TPS7A2018PDBVR` | `SOT-23-5` | 3 |
| `U17` | `TPS7A2030PDBVR` | `SOT-23-5` | 1 |
| `U11` | `SN74AXC4T245RSVR` | `UQFN-16_L2.6-W1.8` | 1 |
| `U12` | `PCA9306DC` | `VSSOP-8_2.3x2mm` | 1 |
| `U13` | `74LVC2G125` | `VSSOP-8_2.3x2mm` | 1 |
| `U18` | `SN74LVC244ARKSR` | `VQFN-20_2.5x4.5mm` | 1 |
| `U1` | `USBLC6-2SC6` | `SOT-23-6` | 1 |
| `Y1` | `ABM8-272-T3` | `Crystal_SMD_3225-4Pin` | 1 |
| `Q3,Q7` | `AO3401A` | `SOT-23` | 2 |
| `Q1,Q2,Q4,Q5,Q6` | `MMBT3904` | `SOT-23` | 5 |
| `J1` | `TYPE-C-31-M-12` | `USB_C_Receptacle_HRO_TYPE-C-31-M-12` | 1 |
| `J2` | `S2B-PH-SM4-TB` | `JST_PH_S2B-PH-SM4-TB` | 1 |
| `J3` | `SJ-3523-SMT-TR` | `SJ-3523-SMT_Physical_Pins` | 1 |
| `J6` | `GT-3321667P-01` | `AUDIO-TH_GT-3321667P-01` | 1 |
| `J4` | `104031-0811` | `microSD_HC_Molex_104031-0811` | 1 |
| `FPC1` | `FH34D-8S-0.5SH` | `FPC-SMD_8P-P0.50` | 1 |
| `SW1` | `SSSS810701` | `SW-SMD_SSSS810701` | 1 |
| `SW2,SW3` | `PTS810SJK250SMTRLFS` | `PTS810_Physical_Pins` | 2 |
| `SW4,SW5,SW6,SW7` | `TS36CA-0.6-250gf-031` | `SW-SMD_SHOU_TS36CA-0.6` | 4 |
| `FB1,FB2` | `220Ω @100MHz` | `L_0805_2012Metric` | 2 |
| `TH1` | `10k` NTC | `SolderWire-0.15sqmm_1x02` | 1 |
| `TP301,TP302,TP305` | `SWCLK`, `SWDIO`, `GND` | `TestPoint_Pad_D1.0mm` | 3 |
| `C*` | `15 pF` – `22 µF` MLCCs | `0402` / `0603` / `0805` | 104 |
| `R*` | `0 Ω` – `470 kΩ` | `R_0402_1005Metric` | 67 |
| *Case* | `lyra-case-top/bottom.stl` | 3D Printed + `4× M2×10mm` | 1 set |
| *Display & Battery* | Landscape SPI TFT + 1S Li-Po | `~31×17.6 mm` TFT + `≤48×30×4.5 mm` Li-Po | 1 set |
