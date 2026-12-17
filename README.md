# Lyra

![Lyra Cover](./renders/cover.png)

Portable music player (72 x 46 mm, 8-layer PCB) with an RP2350A, IDC777-1 Bluetooth, microSD, landscape TFT screen, and three CS43131 DACs for 3.5 mm and 4.4 mm balanced outputs.

## What's on it

- RP2350A + 16 MB flash + 12 MHz crystal
- IDC777-1 Bluetooth module
- 3x CS43131 DACs (3.5 mm SE + 4.4 mm balanced)
- USB-C, BQ24075 charger, TPS63070 3.3V buck-boost, 1.8V & 3.0V TPS7A20 LDOs
- microSD slot, slide power switch, 4 playback buttons, boot/reset buttons
- 2-piece 3D-printed case ([top](./production/3d/lyra-case-top.stl), [bottom](./production/3d/lyra-case-bottom.stl))

## Renders

![Exploded Case](./renders/case_exploded.png)

![PCB and Display](./renders/lyra_pcb_display.png)

![Layer Stack](./renders/3d_layers.png)

![All Layers](./renders/layers/all_layers_overview.png)

<details>
<summary>All layers</summary>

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
- Case STLs & PCB STEP: [`/production/3d/`](./production/3d/)
- BOM, CPL, Schematic PDF: [`BOM.csv`](./BOM.csv), [`/production/assembly/`](./production/assembly/)
- DRC report: [`lyra-drc-report.json`](./production/lyra-drc-report.json)
