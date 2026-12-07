---
title: "lyra"
github: "https://github.com/FBIopeningUPP/lyra"
description: "lyra"
created_at: "2026-12-02"
total_time: "3h 36m"
---

# December 3, 2026: schematic done
<!-- fabricate:entry 4437 -->

## Lyra — full schematic complete (10 sheets, ERC-clean & PCB-ready)

I’ve wrapped up the complete 10-sheet schematic for **Lyra**, my compact (`72 × 46 mm` target footprint) portable Bluetooth + USB-C + microSD Hi-Fi audio player. The goal is to integrate dual-output audiophile DAC hardware, isolated power domains, wireless audio, local storage, and display control onto a single cohesive PCB rather than cobbling breakout boards together.

Rather than relying on `global_label` spaghetti across files, all **48 cross-sheet signals** are routed through explicit `hierarchical_label`s and sheet pins on the A3 root sheet so every power rail and bus boundary is easy to audit at a glance.

![Lyra root schematic hierarchy](https://fabricate.hackclub-assets.com/7268d85a8241ff60bd20472b808a0b833f7ed102204fba55ed92f276de2e49b6/image-png/lyra.png)

---

### 1. USB-C, ESD protection & Li-Po charger

Power enters through a 16-pin USB-C receptacle configured as a 5 V sink with dedicated `5.1 kΩ` pull-downs on both `CC1` and `CC2`. USB 2.0 differential lines pass through a `USBLC6-2SC6` TVS ESD array right at the connector and `27 Ω` series PHY termination resistors (`USB_DP`/`USB_DM`) into the MCU.

Battery management is handled by a `BQ24075RGT` linear charger + power-path controller:
- `R_ILIM = 3.09 kΩ` (~500 mA input current limit) and `R_ISET = 3.6 kΩ` (~247 mA fast-charge current)
- `47 kΩ` safety timer (`CHG_TMR`) and a battery-mounted `10 kΩ` NTC thermistor on `TS`
- `SYS` power-path output keeps charging independent of the main load switch
- An inverting `MMBT3904` transistor stage senses `VBUS` and pulls `VBUS_N` low on `GPIO27` so firmware knows immediately when USB is plugged in

![USB-C charger schematic](https://fabricate.hackclub-assets.com/28fb91f7cb139d33e7c933563b55c30dae335da085e1d03d411eb0d1235adda8/image-png/lyra-01-usbc-charger.png)

---

### 2. 3.3V buck-boost power & battery telemetry

Because a single-cell Li-Po swings from ~4.2 V down to ~3.0 V, a simple LDO would drop out early—so `SYS` feeds a `TPS63070RNMR` buck-boost converter with a `1.5 µH` `SRP4020TA-1R5M` inductor (`BUCK_L1`/`BUCK_L2`). Its feedback divider (`316 kΩ` / `100 kΩ` against the `0.8 V` reference) sets `VOUT ≈ 3.328 V` with `PS/SYNC` grounded for light-load efficiency.

Power switching uses an `SSSS810701` slide switch paired with an `AO3401A` P-MOSFET / `MMBT3904` control stage, plus a high-impedance `470 kΩ / 470 kΩ` (1:2) divider feeding `BAT_ADC` into the RP2350’s `ADC0` (`GPIO26`) for battery percentage monitoring.

![3.3V power schematic](https://fabricate.hackclub-assets.com/47cbf3659762b46960b239c74b2bf1ef82c190e2e4247165250cc4ae89f7d63f/image-png/lyra-02-3v3-power.png)

---

### 3. RP2350A MCU core

The brain of Lyra is a Raspberry Pi `RP2350A` (QFN-60) paired with `16 MB` (`128 Mbit`) of QSPI flash (`W25Q128JVP`) and a `12 MHz` crystal (`ABM8-272-T3` with `15 pF` load caps).

- Internal `1.1 V` core switching regulator (`VREG_LX` → `3.3 µH` inductor → `1V1`)
- Dedicated decoupling on `IOVDD`, `DVDD`, `ADC_AVDD`, and `VREG_AVDD`
- Tactile `PTS810` switches for `RUN` (hardware reset) and `BOOTSEL` (QSPI `SS#`), plus `SWCLK`/`SWDIO` debug taps
- All 48 system I/O lines broken out cleanly across SPI (microSD & display), UART/PCM (BLE), I2S + I2C (audio), PWM (backlight), charger control, and buttons

![RP2350 core schematic](https://fabricate.hackclub-assets.com/4999226b769af94e767386dd4ba2032ff3744df06d6df5d5ae6785b9b851ef1a/image-png/lyra-03-rp2350-core.png)

---

### 4. Bluetooth audio module

Wireless audio is handled by an `IDC777-1` BLE audio module running on `3V3`.
- **Control**: `UART_TX`/`UART_RX` are properly crossed to `RP2350A` `GPIO1`/`GPIO0` through `33 Ω` series damping resistors (`BT_UART_RX_M` / `BT_UART_TX_M`), alongside reset (`BT_RST_CTL`) and system control (`BT_SYS`).
- **Audio**: `PCM_OUT` feeds `BT_PCM_IN_M` (`GPIO7`), while buffered `BT_BCLK_BUF` and `BT_LRCK_BUF` clocks feed `PCM_CLK` and `PCM_SYNC` through series resistors.
- All 34 unused module pads are explicitly marked `no_connect` so ERC stays clean.

![Bluetooth schematic](https://fabricate.hackclub-assets.com/abb75dc141f57a001af2422ab7eb59077d7fe3dfc1fed706edc4ad86e84bd649/image-png/lyra-04-ble.png)

---

### 5. Isolated 1.8V analog & digital LDO rails

To keep switching noise and digital ground bounce out of the DAC analog stage, three separate `TPS7A20` ultra-low-noise LDOs step `3V3` down into isolated `1.8 V` domains:
- `1V8_A`: analog supply (`VA`) for the DACs
- `1V8_D`: digital core (`VD`/`VL`) and `1.8 V` logic translation
- `1V8_CP`: integrated DAC charge-pump supply (`VCP`) and `DAC_VP`

![1.8V power schematic](https://fabricate.hackclub-assets.com/2e0a63829c4da05c7166e75a4f72c8094807034a30fc3b14b0f825b66016c223/image-png/lyra-05-1v8-power.png)

---

### 6. Voltage-level translation & clock buffering

Because the `RP2350A` runs at `3.3 V` while the `CS43131` DACs use `1.8 V` I/O (`VL`), this sheet bridges every signal safely:
- **`SN74AXC4T245RSVR`**: 4-bit dual-supply level translator shifting `I2S_BCLK`, `I2S_LRCK`, `I2S_DOUT`, and `MCLK_M` from `3V3` → `1V8_D` (with `33 Ω` series termination on `DAC_SDIN`/`DAC_MCLK`, gated by `DAC_HOLD`).
- **`PCA9306DC`**: Bidirectional passive-FET I2C level translator bridging `I2C_SCL`/`I2C_SDA` (`3V3`) ↔ `DAC_SCL`/`DAC_SDA` (`1V8_D`), with `4.7 kΩ` pull-ups on both voltage domains and a `200 kΩ` reference bias tying `VREF2` and `EN` (`I2C_BIAS`).
- **`74LVC2G125`**: Dual tri-state buffer generating isolated `BT_BCLK_BUF` and `BT_LRCK_BUF` clocks from `I2S_BCLK`/`I2S_LRCK` under `DAC_HOLD` gating, plus an `MMBT3904` reset inverter generating active-low `DAC_RST_N`.

![Audio interface schematic](https://fabricate.hackclub-assets.com/496791090047844ecbc64b775a18fba0c8cb63a5195b4cfdc46010a1781fca0e/image-png/lyra-06-audio-if.png)

---

### 7. Triple CS43131 DAC array & 3.5 mm / 4.4 mm balanced outputs

Instead of compromising between single-ended and balanced outputs, Lyra runs **three `CS43131-CNZR` DACs** on the shared `1.8 V` I2C and I2S buses, each strapped to its own I2C address:
- **`U14` (Stereo SE DAC, `ADR = GND`)**: Acts as the I2S clock master (`DAC_BCLK_SRC` / `DAC_LRCK_SRC` through `33 Ω` resistors) and drives the `3.5 mm` TRS headphone jack (`J3`, `SJ-3523-SMT-TR`).
- **`U15` (Left Mono DAC, `ADR = 4.99 kΩ` to `GND`)** & **`U16` (Right Mono DAC, `ADR = 1V8_D`)**: Configured as I2S slaves receiving `DAC_BCLK` and `DAC_LRCK`, outputting fully differential `BAL_L_P`/`BAL_L_N` and `BAL_R_P`/`BAL_R_N` signals into the `4.4 mm` Pentaconn-style balanced jack (`J6`, `GT-3321667P-01`).

Every DAC has its dual internal charge pumps (`FLY_VA_*`, `FLY_CP_*`, `VCP_FILT_*`) and `FILT+`/`FILT-` reference rails decoupled with `2.2 µF` / `15 µF` / `100 nF` capacitors, `HPREFA`/`HPREFB` grounded for clean amplifier feedback referencing, and factory `TSO` pins left floating.

![DAC and audio schematic](https://fabricate.hackclub-assets.com/a446249241e950556ebac977952ec64e554f443103c95b08f9779a44d71d8c5b/image-png/lyra-07-dac-audio.png)

---

### 8. Display & PWM backlight driver

To give the LCD a clean, noise-free `3.0 V` supply, a dedicated `TPS7A20` LDO (`U17`) steps `3V3` down to `3V0_LCD`. SPI display signals (`LCD_SCK_M`, `LCD_MOSI_M`, `LCD_DC_M`, `LCD_CS_M`, `LCD_RST_M`) are level-matched and buffered through an `SN74LVC244ARKSR` (`U18`) into the 8-pin `0.5 mm` ZIF FPC connector (`FPC1`, `FH34D-8S-0.5SH`), with `100 kΩ` default bias resistors on `CS` and `RST`.

Backlight brightness is driven by `BL_PWM` (`GPIO12`) through a two-transistor high-side switch (`MMBT3904` + `AO3401A` P-MOSFET) and a `33 Ω` current-limiting resistor into `LCD_LEDA`.

![Display schematic](https://fabricate.hackclub-assets.com/1af14b50b87e1d490ea2f483d0fc10644902efb4874714d8fab05f676f0884b3/image-png/lyra-08-display.png)

---

### 9. microSD storage

Local FLAC/WAV/MP3 playback is backed by a Molex `104031-0811` push-push microSD slot (`J4`) on `3V3` (`10 µF` + `100 nF` local decoupling). `SD_SCK_M`, `SD_MOSI_M`, and `SD_MISO_M` include `33 Ω` series damping resistors to tame SPI edge ringing, and all data/command lines (`DAT1`, `DAT2`, `CS`, `MOSI`, `MISO`) have `47 kΩ` pull-ups to `3V3`.

![microSD schematic](https://fabricate.hackclub-assets.com/73ba1ac70da37f9a3b707da98c4a7e9fd4c2e59d0c63b9ef154d9bf1e523928c/image-png/lyra-09-microsd.png)

---

### 10. Tactile controls & hardware debounce

Four `PTS810` side-actuated tactile switches (`SW4`–`SW7` for `BTN_MINUS`, `BTN_PLAY`, `BTN_MODE`, `BTN_PLUS`) connect to `GPIO20`–`GPIO23`, each equipped with a `10 kΩ` pull-up to `3V3` and a `100 nF` capacitor to `GND` for clean hardware RC debouncing (`τ ≈ 1 ms`).

![Buttons schematic](https://fabricate.hackclub-assets.com/ff9a5ecdbdf45a544840b77adb8330668a6bb74cf40da28e7240b4d8ca7ffa83/image-png/lyra-10-buttons.png)

---

### Verification & what’s next

Before moving to layout, I ran full KiCad ERC, BOM, and netlist checks across all 10 sheets:
- **0** annotation errors or duplicate references
- **0** missing footprints in the BOM
- **0** dangling wires, dangling labels, unconnected pins, or undriven power rails

Next up is **PCB layout** inside the `72 × 46 mm` mechanical outline (`Lyra_Placement_Reference_72x46mm`): carefully partitioning the switching buck-boost (`TPS63070`) and BLE RF keep-out away from the `1.8 V` analog `CS43131` DAC islands, keeping charge-pump loops tight, and routing differential audio/USB pairs cleanly.

Timelapse: https://lapse.hackclub.com/timelapse/hgs98LRkbIf2
Timelapse: https://lapse.hackclub.com/timelapse/oaSovVA7aCp_
Timelapse: https://lapse.hackclub.com/timelapse/9UsMZeV7fYNB

**Total time spent: 2h 6m**

# December 3, 2026 (entry 2): Lyra — component placement done
<!-- fabricate:entry 4545 -->

finally finished placing all 219 parts across both sides of the board 116 on top and 103 on bottom and got drc clean with 0 courtyard overlaps 0 shorts and 0 clearance errors so im finally ready to route this thing
![](https://fabricate.hackclub-assets.com/b9db3808f4fbb0326edf905fe8aebecacf0b17942ca2195f9316c32f568c761a/image-png/image.png)
![](https://fabricate.hackclub-assets.com/493ff35c42bc159eb96714308824f840ffbcf5901b738defadfdb75dc4ae0e7c/image-png/image.png)
here is basically how everything ended up on the pcb
buttons and echo mini vibe
my main inspiration for this is the snowsky echo mini so i set it up like a tiny landscape cassette player with the buttons along the top edge. swapped the 4 main playback switches sw4 to sw7 from vertical push buttons to right angle TS36CA-0.6 side switches so they stick out the edge with their 10k pullups and 100nF debounce caps right behind them. the power slide switch sw1 sits on the corner and reset and boot sw2 sw3 are over by usb c
fixing the landscape display and fpc
since im running the mikroe 6587 screen in landscape the flex cable comes out of the short 17.6 mm edge not the long bottom edge. before i had fpc1 at the bottom which would have forced a weird 90 degree bend so i shifted the screen box clear of the bluetooth module with a 4.3 mm gap and rotated fpc1 90 degrees under the right side of the screen. now the flex just folds 180 degrees straight underneath into the connector without hitting the 3.5mm or 4.4mm jacks. u18 buffer and q6 q7 backlight stuff sit right next to it
bluetooth rf corner
kept the idc777-1 ble module u7 untouched in the top left corner with the 4 layer antenna keepout under the antenna end series resistors right at the pins and q4 reset next to it
usb c charger and power
usb c j1 and usblc6 esd protection with 27 ohm resistors sit on the left front edge. behind and below that on the back layer i put the bq24075 charger u2 the smd jst ph battery connector j2 thermistor th1 and the tps63070 buck boost u3 with its 1.5uh inductor u4 so all the noisy switching stuff stays on the left side away from audio
rp2350a core and microsd
rp2350a u5 flash u6 12mhz crystal y1 3.3uh inductor l1 and decoupling caps sit in the middle with the swclk swdio gnd pads tp301 tp302 tp305 on the back right under the mcu. bottom right has the molex microsd slot j4 opening at the edge and all its pullup and series resistors plus caps sit right under its pins on the back layer
audio section
put the three 1.8v tps7a20 ldos u8 u9 u10 and fb2 on the back right below the dacs. between the rp2350 and the dacs i grouped the level shifters u11 u12 u13 and q5 so i2s and i2c can just run straight across left to right. rotated u15 and u16 balanced dacs 90 degrees on top so their outputs point right at the 4.4mm jack j6 and put u14 single ended dac on the back rotated -90 degrees right behind the 3.5mm jack j3 keeping clear of its mounting holes and clustering each dac's charge pump and filter caps right next to its own pins
cleanup before routing
shrunk decoupling and crystal caps to 0402 so theres actual space to route around the qfns changed the mechanical mounting holes on sw1 j6 and sw4 to sw7 to non plated np_thru_hole so drc doesnt yell about missing copper rings and fixed the missing and scuffed 3d models so the 3d render actually looks right
next up is setting up the ground and power planes and routing everything

Timelapse: https://lapse.hackclub.com/timelapse/IW263eIs_vXH
Timelapse: https://lapse.hackclub.com/timelapse/DubAPQvSfrwW

**Total time spent: 1h 30m**
