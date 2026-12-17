---
title: "lyra"
github: "https://github.com/FBIopeningUPP/lyra"
description: "lyra"
created_at: "2026-12-02"
total_time: "3h 36m"
---

# December 3, 2026: schematic done
<!-- fabricate:entry 4437 -->

## Lyra — full schematic done

finished the 10-sheet schematic for Lyra (72 x 46 mm portable bluetooth + usb-c + microsd music player). wanted everything on one board instead of wiring breakout boards together. used hierarchical labels on the root sheet so all 48 signals between sheets stay easy to follow.

![Lyra root schematic hierarchy](https://fabricate.hackclub-assets.com/7268d85a8241ff60bd20472b808a0b833f7ed102204fba55ed92f276de2e49b6/image-png/lyra.png)

---

### 1. USB-C and charger

5V comes in through a 16-pin USB-C port with 5.1k pull-downs on CC1/CC2, a USBLC6-2SC6 for ESD, and 27 ohm series resistors on D+/D-.

battery charging uses a BQ24075RGT:
- 3.09k on ILIM (~500 mA) and 3.6k on ISET (~247 mA)
- 47k safety timer + 10k NTC thermistor
- an MMBT3904 stage pulls GPIO27 low when USB is plugged in

![USB-C charger schematic](https://fabricate.hackclub-assets.com/28fb91f7cb139d33e7c933563b55c30dae335da085e1d03d411eb0d1235adda8/image-png/lyra-01-usbc-charger.png)

---

### 2. 3.3V power and battery sense

used a TPS63070RNMR buck-boost with a 1.5 uH inductor and 316k / 100k feedback resistors for ~3.3V across the whole battery range. power switch is an SSSS810701 slide switch with an AO3401A + MMBT3904 stage, plus a 470k / 470k divider to GPIO26 for battery voltage.

![3.3V power schematic](https://fabricate.hackclub-assets.com/47cbf3659762b46960b239c74b2bf1ef82c190e2e4247165250cc4ae89f7d63f/image-png/lyra-02-3v3-power.png)

---

### 3. RP2350A core

RP2350A with 16 MB QSPI flash (W25Q128JVP) and a 12 MHz crystal (15 pF caps).

- 3.3 uH inductor on the internal 1.1V regulator
- PTS810 buttons for RUN and BOOTSEL, plus SWCLK/SWDIO pads

![RP2350 core schematic](https://fabricate.hackclub-assets.com/4999226b769af94e767386dd4ba2032ff3744df06d6df5d5ae6785b9b851ef1a/image-png/lyra-03-rp2350-core.png)

---

### 4. Bluetooth

IDC777-1 BLE module on 3.3V. UART TX/RX go to GPIO1/GPIO0 through 33 ohm resistors, PCM_OUT goes to GPIO7, and buffered clocks feed PCM_CLK and PCM_SYNC. unused pads are marked no_connect.

![Bluetooth schematic](https://fabricate.hackclub-assets.com/abb75dc141f57a001af2422ab7eb59077d7fe3dfc1fed706edc4ad86e84bd649/image-png/lyra-04-ble.png)

---

### 5. 1.8V LDOs

three separate TPS7A20 1.8V LDOs so the DAC analog (`1V8_A`), digital (`1V8_D`), and charge pump (`1V8_CP`) rails stay isolated from switching noise.

![1.8V power schematic](https://fabricate.hackclub-assets.com/2e0a63829c4da05c7166e75a4f72c8094807034a30fc3b14b0f825b66016c223/image-png/lyra-05-1v8-power.png)

---

### 6. Level shifting

RP2350A is 3.3V and the CS43131s are 1.8V, so I used an SN74AXC4T245RSVR for I2S/MCLK, a PCA9306DC for I2C, and a 74LVC2G125 to buffer the BT clocks plus an MMBT3904 for `DAC_RST_N`.

![Audio interface schematic](https://fabricate.hackclub-assets.com/496791090047844ecbc64b775a18fba0c8cb63a5195b4cfdc46010a1781fca0e/image-png/lyra-06-audio-if.png)

---

### 7. Triple CS43131 DACs

three CS43131-CNZR DACs on the same 1.8V I2S/I2C bus:
- `U14` (ADR = GND): I2S master driving the 3.5 mm jack (`J3`)
- `U15` (4.99k to GND) & `U16` (1V8_D): mono slaves driving the 4.4 mm balanced jack (`J6`)

![DAC and audio schematic](https://fabricate.hackclub-assets.com/a446249241e950556ebac977952ec64e554f443103c95b08f9779a44d71d8c5b/image-png/lyra-07-dac-audio.png)

---

### 8. Display and backlight

dedicated 3.0V TPS7A20 LDO (`U17`) for the LCD, an SN74LVC244ARKSR buffer into the 8-pin 0.5 mm FPC connector (`FPC1`), and an MMBT3904 + AO3401A PWM backlight driver on GPIO12.

![Display schematic](https://fabricate.hackclub-assets.com/1af14b50b87e1d490ea2f483d0fc10644902efb4874714d8fab05f676f0884b3/image-png/lyra-08-display.png)

---

### 9. microSD

Molex 104031-0811 push-push microSD slot on 3.3V with 33 ohm series resistors on SCK/MOSI/MISO and 47k pull-ups.

![microSD schematic](https://fabricate.hackclub-assets.com/73ba1ac70da37f9a3b707da98c4a7e9fd4c2e59d0c63b9ef154d9bf1e523928c/image-png/lyra-09-microsd.png)

---

### 10. Buttons

four side switches (`SW4`–`SW7`) on GPIO20–GPIO23 with 10k pull-ups and 100 nF debounce caps.

![Buttons schematic](https://fabricate.hackclub-assets.com/ff9a5ecdbdf45a544840b77adb8330668a6bb74cf40da28e7240b4d8ca7ffa83/image-png/lyra-10-buttons.png)

---

### ERC check

ran ERC and BOM checks across all 10 sheets (0 errors, 0 missing footprints, 0 unconnected pins). next up is placing everything on the 72 x 46 mm PCB.

Timelapse: https://lapse.hackclub.com/timelapse/hgs98LRkbIf2
Timelapse: https://lapse.hackclub.com/timelapse/oaSovVA7aCp_
Timelapse: https://lapse.hackclub.com/timelapse/9UsMZeV7fYNB

**Total time spent: 2h 6m**

# December 3, 2026 (entry 2): Lyra — component placement done
<!-- fabricate:entry 4545 -->

finally finished placing all 219 parts across both sides of the board (116 on top and 103 on bottom) and got DRC clean with 0 courtyard overlaps, 0 shorts, and 0 clearance errors so im finally ready to route this thing.

![](https://fabricate.hackclub-assets.com/b9db3808f4fbb0326edf905fe8aebecacf0b17942ca2195f9316c32f568c761a/image-png/image.png)

![](https://fabricate.hackclub-assets.com/493ff35c42bc159eb96714308824f840ffbcf5901b738defadfdb75dc4ae0e7c/image-png/image.png)

here is basically how everything ended up on the pcb:

### buttons and echo mini vibe

my main inspiration for this is the snowsky echo mini so i set it up like a tiny landscape cassette player with the buttons along the top edge. swapped the 4 main playback switches `SW4` to `SW7` from vertical push buttons to right angle `TS36CA-0.6` side switches so they stick out the edge with their 10k pullups and 100nF debounce caps right behind them. the power slide switch `SW1` sits on the corner and reset and boot (`SW2`, `SW3`) are over by usb-c.

### fixing the landscape display and fpc

since im running the mikroe 6587 screen in landscape the flex cable comes out of the short 17.6 mm edge not the long bottom edge. before i had `FPC1` at the bottom which would have forced a weird 90 degree bend so i shifted the screen box clear of the bluetooth module with a 4.3 mm gap and rotated `FPC1` 90 degrees under the right side of the screen. now the flex just folds 180 degrees straight underneath into the connector without hitting the 3.5mm or 4.4mm jacks. `U18` buffer and `Q6`/`Q7` backlight stuff sit right next to it.

### bluetooth rf corner

kept the `IDC777-1` ble module `U7` untouched in the top left corner with the antenna keepout under the antenna end, series resistors right at the pins, and `Q4` reset next to it.

### usb-c charger and power

usb-c `J1` and `USBLC6` esd protection with 27 ohm resistors sit on the left front edge. behind and below that on the back layer i put the `BQ24075` charger `U2`, the smd jst-ph battery connector `J2`, thermistor `TH1`, and the `TPS63070` buck-boost `U3` with its 1.5uH inductor `U4` so all the noisy switching stuff stays on the left side away from audio.

### rp2350a core and microsd

`RP2350A` `U5`, flash `U6`, 12mhz crystal `Y1`, 3.3uH inductor `L1` and decoupling caps sit in the middle with the `SWCLK`/`SWDIO`/`GND` pads (`TP301`, `TP302`, `TP305`) on the back right under the mcu. bottom right has the molex microsd slot `J4` opening at the edge and all its pullup and series resistors plus caps sit right under its pins on the back layer.

### audio section

put the three 1.8v `TPS7A20` ldos (`U8`, `U9`, `U10`) and `FB2` on the back right below the dacs. between the rp2350 and the dacs i grouped the level shifters (`U11`, `U12`, `U13`, `Q5`) so i2s and i2c can just run straight across left to right. rotated `U15` and `U16` balanced dacs 90 degrees on top so their outputs point right at the 4.4mm jack `J6`, and put `U14` single ended dac on the back rotated -90 degrees right behind the 3.5mm jack `J3` keeping clear of its mounting holes and clustering each dac's charge pump and filter caps right next to its own pins.

### cleanup before routing

shrunk decoupling and crystal caps to 0402 so theres actual space to route around the qfns, changed the mechanical mounting holes on `SW1`, `J6`, and `SW4`–`SW7` to non-plated `np_thru_hole` so drc doesnt yell about missing copper rings, and fixed the missing and scuffed 3d models so the 3d render actually looks right.

next up is setting up the ground and power planes and routing everything.

Timelapse: https://lapse.hackclub.com/timelapse/IW263eIs_vXH
Timelapse: https://lapse.hackclub.com/timelapse/DubAPQvSfrwW

**Total time spent: 1h 30m**
