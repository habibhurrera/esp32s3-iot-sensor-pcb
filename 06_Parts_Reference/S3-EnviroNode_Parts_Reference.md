# S3-EnviroNode - parts reference (every reference designator)

Generated from the schematic netlist and BOM_MASTER.csv by `05_Scripts/make_parts_reference.py`.

## How to read a reference designator

| Letter | Means |
|---|---|
| J | connector |
| U | integrated circuit / module |
| Q | transistor (MOSFET) |
| D | diode, TVS/ESD diode or LED |
| R | resistor |
| C | capacitor |
| F | fuse |
| FB | ferrite bead |
| SW | push button |
| H | mounting hole |

## Connector pinouts

### J4 - GPIO header (2.54 mm, pin 1 = square pad)

| Pin | Signal | ESP32-S3 capability |
|---|---|---|
| 1 | +3V3 | 3.3 V output from U4 (keep external load <= 100 mA: LDO thermal budget is 300 mA total) |
| 2 | GND | ground |
| 3 | GPIO4 | digital I/O, PWM, ADC1_CH3, TOUCH4 |
| 4 | GPIO5 | digital I/O, PWM, ADC1_CH4, TOUCH5 |
| 5 | GPIO6 | digital I/O, PWM, ADC1_CH5, TOUCH6 |
| 6 | GPIO7 | digital I/O, PWM, ADC1_CH6, TOUCH7 |
| 7 | GPIO15 | digital I/O, PWM, ADC2_CH4 (not while Wi-Fi is on), XTAL_32K_P |
| 8 | GPIO16 | digital I/O, PWM, ADC2_CH5 (not while Wi-Fi is on), XTAL_32K_N |

All six header GPIOs are digital inputs/outputs with PWM, and all can also read analog voltages (0-3.1 V usable range with 12 dB attenuation). GPIO4-7 use ADC1 (always available); GPIO15/16 use ADC2, which the ESP-IDF Wi-Fi driver also uses - read them with Wi-Fi off, or prefer GPIO4-7 for analog.

### J3 - Qwiic I2C (JST-SH 1.0 mm)

| Pin | Signal |
|---|---|
| 1 | GND |
| 2 | +3V3 |
| 3 | I2C_SDA (ESP32 GPIO8) |
| 4 | I2C_SCL (ESP32 GPIO9) |

### J2 - battery (JST-PH 2.0 mm)

| Pin | Signal |
|---|---|
| 1 | battery + (BAT_IN_P, through reverse-polarity FET Q3) |
| 2 | battery - (BAT_N, through protection FETs Q2) |

### J1 - USB-C

VBUS (A4/A9/B4/B9) = 5 V in, D+ (A6/B6) and D- (A7/B7) = USB 2.0 to ESP32 GPIO20/19, CC1/CC2 (A5/B5) = 5.1 k pull-downs, GND (A1/A12/B1/B12) and shield = ground, SBU not used.

## ESP32-S3 pins used

| Module pin | GPIO / function | Used for |
|---|---|---|
| 1 | GND | GND |
| 2 | 3V3 | +3V3 |
| 3 | EN | EN |
| 4 | IO4 | GPIO4 |
| 5 | IO5 | GPIO5 |
| 6 | IO6 | GPIO6 |
| 7 | IO7 | GPIO7 |
| 8 | IO15 | GPIO15 |
| 9 | IO16 | GPIO16 |
| 12 | IO8 | I2C_SDA |
| 13 | USB | USB_DN |
| 14 | USB | USB_DP |
| 17 | IO9 | I2C_SCL |
| 18 | IO10 | VBAT_SENSE |
| 20 | IO12 | LED_USER |
| 27 | IO0 | BOOT |
| 40 | GND | GND |
| 41 | GND | GND |

Free (not connected) module pins are left unconnected on purpose; GPIO35-37 are used internally by the octal PSRAM.

## Every part

### USB-C Input & Protection

#### J1 - USB-C 16P

- **What it is:** connector; SMD 16P package
- **What it does:** USB-C receptacle: the board's power input (5 V) and the USB 2.0 data link used to program and talk to the ESP32-S3.
- **Part:** TYPE-C-31-M-12 (Korea Hroparts Elec), LCSC C165948
- **Datasheet:** 02_Datasheets/J1_TYPE-C-31-M-12.pdf
- **Pins:** A1 GND -> GND; A4 VBUS -> VBUS; A5 CC1 -> local net (J1 CC1); A6 D+ -> USB_C_DP; A7 D- -> USB_C_DN; A8 SBU1 -> not connected; A9 VBUS -> VBUS; A12 GND -> GND; B1 GND -> GND; B4 VBUS -> VBUS; B5 CC2 -> local net (J1 CC2); B6 D+ -> USB_C_DP; B7 D- -> USB_C_DN; B8 SBU2 -> not connected; B9 VBUS -> VBUS; B12 GND -> GND; SH SHIELD -> GND

#### F1 - 1.5A hold

- **What it is:** fuse; 1206 package
- **What it does:** Resettable polyfuse in the USB 5 V line: opens on a short or overload (1.5 A hold / 3 A trip) and resets itself when cool.
- **Part:** SMD1206P150TF (RUILON (Shenzhen Ruilongyuan)), LCSC C20802
- **Datasheet:** 02_Datasheets/F1_SMD1206P_series.pdf
- **Pins:** 1 -> VBUS; 2 -> VBUS_F

#### D1 - SMF6.0A

- **What it is:** diode, TVS/ESD diode or LED; SOD-123FL package
- **What it does:** TVS diode on USB 5 V: clamps voltage spikes and hot-plug surges; sustained over-voltage makes it conduct and trip F1.
- **Part:** SMF6.0A (MDD (Microdiode)), LCSC C123790
- **Datasheet:** 02_Datasheets/D1_SMF6.0A.pdf
- **Pins:** 1 A1 -> VBUS_F; 2 A2 -> GND

#### U1 - USBLC6-2SC6

- **What it is:** integrated circuit / module; SOT-23-6 package
- **What it does:** USB ESD protection array: protects the D+/D- data lines (and VBUS reference) against static discharge from the cable.
- **Part:** USBLC6-2SC6 (STMicroelectronics), LCSC C7519
- **Datasheet:** 02_Datasheets/U1_USBLC6-2SC6.pdf
- **Pins:** 1 I/O1 -> USB_C_DN; 2 GND -> GND; 3 I/O2 -> USB_C_DP; 4 I/O2 -> USB_DP; 5 VBUS -> VBUS_F; 6 I/O1 -> USB_DN

#### R1 - 5.1k 1%

- **What it is:** resistor; 0402 package
- **What it does:** 5.1 kOhm CC1 pull-down: tells a USB-C charger this board is a 5 V sink so it switches VBUS on (Type-C spec).
- **Part:** 0402WGF5101TCE (UNI-ROYAL), LCSC C25905
- **Datasheet:** 02_Datasheets/R_0402WGF_UniRoyal.pdf
- **Pins:** 1 -> local net (J1 CC1); 2 -> GND

#### R2 - 5.1k 1%

- **What it is:** resistor; 0402 package
- **What it does:** 5.1 kOhm CC2 pull-down: same as R1 for the other plug orientation (each CC pin needs its own resistor).
- **Part:** 0402WGF5101TCE (UNI-ROYAL), LCSC C25905
- **Datasheet:** 02_Datasheets/R_0402WGF_UniRoyal.pdf
- **Pins:** 1 -> local net (J1 CC2); 2 -> GND

#### C1 - 22uF 25V

- **What it is:** capacitor; 0805 package
- **What it does:** 22 uF bulk capacitor on the fused USB 5 V rail: absorbs load steps and cable inductance.
- **Part:** CL21A226MAQNNNE (Samsung Electro-Mechanics), LCSC C45783
- **Datasheet:** 02_Datasheets/C_CL21A226MAQNNNE.pdf
- **Pins:** 1 -> VBUS_F; 2 -> GND

#### C2 - 100nF 16V

- **What it is:** capacitor; 0402 package
- **What it does:** 100 nF high-frequency decoupling on the fused USB 5 V rail.
- **Part:** CL05B104KO5NNNC (Samsung Electro-Mechanics), LCSC C1525
- **Datasheet:** 02_Datasheets/C_CL05B104KO5NNNC.pdf
- **Pins:** 1 -> VBUS_F; 2 -> GND

### Li-ion Charger

#### U2 - MCP73831T-2ACI/OT

- **What it is:** integrated circuit / module; SOT-23-5 package
- **What it does:** Li-ion / LiPo linear charger: charges the cell with constant current then constant voltage to 4.20 V.
- **Part:** MCP73831T-2ACI/OT (Microchip), LCSC C424093
- **Datasheet:** 02_Datasheets/U2_MCP73831.pdf
- **Pins:** 1 STAT -> local net (D2 K); 2 V -> GND; 3 V -> VBAT; 4 V -> VBUS_F; 5 PROG -> local net (U2 PROG)

#### R3 - 2k 1%

- **What it is:** resistor; 0402 package
- **What it does:** Charge-current program resistor: 2.00 kOhm sets 500 mA (I = 1000 V / R).
- **Part:** 0402WGF2001TCE (UNI-ROYAL), LCSC C4109
- **Datasheet:** 02_Datasheets/R_0402WGF_UniRoyal.pdf
- **Pins:** 1 -> local net (U2 PROG); 2 -> GND

#### C3 - 4.7uF 16V

- **What it is:** capacitor; 0603 package
- **What it does:** Charger input capacitor (4.7 uF, datasheet minimum).
- **Part:** CL10A475KO8NNNC (Samsung Electro-Mechanics), LCSC C19666
- **Datasheet:** 02_Datasheets/C_CL10A475KO8NNNC.pdf
- **Pins:** 1 -> VBUS_F; 2 -> GND

#### C4 - 4.7uF 16V

- **What it is:** capacitor; 0603 package
- **What it does:** Charger output / battery-side capacitor (4.7 uF, keeps the loop stable with no battery).
- **Part:** CL10A475KO8NNNC (Samsung Electro-Mechanics), LCSC C19666
- **Datasheet:** 02_Datasheets/C_CL10A475KO8NNNC.pdf
- **Pins:** 1 -> VBAT; 2 -> GND

#### D2 - Green LED

- **What it is:** diode, TVS/ESD diode or LED; 0603 package
- **What it does:** Green LED: lit while the battery is charging (charger STAT pin).
- **Part:** KT-0603G (KENTO), LCSC C12624
- **Datasheet:** 02_Datasheets/LED_KT-0603G.pdf
- **Pins:** 1 K -> local net (D2 K); 2 A -> local net (D2 A)

#### R4 - 1k 1%

- **What it is:** resistor; 0402 package
- **What it does:** Current-limit resistor for the charge LED D2.
- **Part:** 0402WGF1001TCE (UNI-ROYAL), LCSC C11702
- **Datasheet:** 02_Datasheets/R_0402WGF_UniRoyal.pdf
- **Pins:** 1 -> VBUS_F; 2 -> local net (D2 A)

### Power Path

#### Q1 - AO3401A

- **What it is:** transistor (MOSFET); SOT-23 package
- **What it does:** P-MOSFET load switch of the power path: connects the battery to the system only when USB is absent.
- **Part:** AO3401A (Alpha & Omega), LCSC C15127
- **Datasheet:** 02_Datasheets/Q_AO3401A.pdf
- **Pins:** 1 G -> VBUS_F; 2 S -> VSYS; 3 D -> VBAT

#### D3 - B5819W

- **What it is:** diode, TVS/ESD diode or LED; SOD-123 package
- **What it does:** Schottky diode: feeds the system rail from USB 5 V when plugged in (low drop, blocks back-feed).
- **Part:** B5819W SL (Jiangsu Changjing Electronics (CJ)), LCSC C8598
- **Datasheet:** 02_Datasheets/D3_B5819W.pdf
- **Pins:** 1 K -> VSYS; 2 A -> VBUS_F

#### R5 - 100k 1%

- **What it is:** resistor; 0402 package
- **What it does:** Q1 gate pull-down: turns the battery path on when USB is removed.
- **Part:** 0402WGF1003TCE (UNI-ROYAL), LCSC C25741
- **Datasheet:** 02_Datasheets/R_0402WGF_UniRoyal.pdf
- **Pins:** 1 -> VBUS_F; 2 -> GND

### Battery Protection & Reverse Polarity

#### U3 - DW01A

- **What it is:** integrated circuit / module; SOT-23-6 package
- **What it does:** Battery protection IC: watches the cell and cuts it off on over-charge (4.30 V), over-discharge (2.50 V), over-current or short.
- **Part:** DW01A (PUOLOP), LCSC C351410
- **Datasheet:** 02_Datasheets/U3_DW01A.pdf
- **Pins:** 1 OD -> local net (Q2 G1); 2 CS -> local net (U3 CS); 3 OC -> local net (Q2 G2); 4 TD -> not connected; 5 VCC -> local net (U3 VCC); 6 GND -> BAT_N

#### Q2 - FS8205A

- **What it is:** transistor (MOSFET); SOT-23-6 package
- **What it does:** Dual N-MOSFET switch driven by U3: the actual on/off switch in the battery negative line.
- **Part:** FS8205A (FUXINSEMI), LCSC C908265
- **Datasheet:** 02_Datasheets/Q2_FS8205A.pdf
- **Pins:** 1 S1 -> BAT_N; 2 D -> FS_D; 3 S2 -> GND; 4 G2 -> local net (Q2 G2); 5 D -> FS_D; 6 G1 -> local net (Q2 G1)

#### R6 - 100R 1%

- **What it is:** resistor; 0402 package
- **What it does:** Supply filter resistor for U3 (with C5): keeps load transients out of the protection IC.
- **Part:** 0402WGF1000TCE (UNI-ROYAL), LCSC C25076
- **Datasheet:** 02_Datasheets/R_0402WGF_UniRoyal.pdf
- **Pins:** 1 -> VBAT; 2 -> local net (U3 VCC)

#### C5 - 100nF 16V

- **What it is:** capacitor; 0402 package
- **What it does:** Supply filter capacitor for U3.
- **Part:** CL05B104KO5NNNC (Samsung Electro-Mechanics), LCSC C1525
- **Datasheet:** 02_Datasheets/C_CL05B104KO5NNNC.pdf
- **Pins:** 1 -> local net (U3 VCC); 2 -> BAT_N

#### R7 - 1k 1%

- **What it is:** resistor; 0402 package
- **What it does:** Current-sense input resistor for U3's over-current / charger-detect pin.
- **Part:** 0402WGF1001TCE (UNI-ROYAL), LCSC C11702
- **Datasheet:** 02_Datasheets/R_0402WGF_UniRoyal.pdf
- **Pins:** 1 -> local net (U3 CS); 2 -> GND

#### Q3 - AO3401A

- **What it is:** transistor (MOSFET); SOT-23 package
- **What it does:** P-MOSFET reverse-polarity protection: if the battery is plugged in backwards it stays off and nothing is damaged.
- **Part:** AO3401A (Alpha & Omega), LCSC C15127
- **Datasheet:** 02_Datasheets/Q_AO3401A.pdf
- **Pins:** 1 G -> local net (Q3 G); 2 S -> VBAT; 3 D -> BAT_IN_P

#### R8 - 10k 1%

- **What it is:** resistor; 0402 package
- **What it does:** Gate resistor for Q3.
- **Part:** 0402WGF1002TCE (UNI-ROYAL), LCSC C25744
- **Datasheet:** 02_Datasheets/R_0402WGF_UniRoyal.pdf
- **Pins:** 1 -> local net (Q3 G); 2 -> GND

#### J2 - JST PH 2P

- **What it is:** connector; SMD 2P 2.0 mm package
- **What it does:** 2-pin JST-PH battery connector for one Li-ion / LiPo cell (pin 1 +, pin 2 -, marked on the board).
- **Part:** S2B-PH-SM4-TB(LF)(SN) (JST), LCSC C295747
- **Datasheet:** 02_Datasheets/J2_JST_PH.pdf
- **Pins:** 1 -> BAT_IN_P; 2 -> BAT_N; MP MountPin -> GND

### 3.3 V Regulator

#### U4 - AP7361C-33E-13

- **What it is:** integrated circuit / module; SOT-223 package
- **What it does:** 3.3 V low-dropout regulator (1 A): makes the 3V3 rail for the ESP32-S3, sensor and header.
- **Part:** AP7361C-33E-13 (Diodes Inc), LCSC C500795
- **Datasheet:** 02_Datasheets/U4_AP7361C.pdf
- **Pins:** 1 VI -> VSYS; 2 GND -> GND; 3 VO -> +3V3

#### C6 - 10uF 10V

- **What it is:** capacitor; 0603 package
- **What it does:** LDO input capacitor (10 uF).
- **Part:** CL10A106KP8NNNC (Samsung Electro-Mechanics), LCSC C19702
- **Datasheet:** 02_Datasheets/C_CL10A106KP8NNNC.pdf
- **Pins:** 1 -> VSYS; 2 -> GND

#### C7 - 10uF 10V

- **What it is:** capacitor; 0603 package
- **What it does:** LDO output capacitor (10 uF) - required for regulator stability.
- **Part:** CL10A106KP8NNNC (Samsung Electro-Mechanics), LCSC C19702
- **Datasheet:** 02_Datasheets/C_CL10A106KP8NNNC.pdf
- **Pins:** 1 -> +3V3; 2 -> GND

### Battery Monitor

#### R9 - 100k 1%

- **What it is:** resistor; 0402 package
- **What it does:** Battery-voltage divider top resistor (100 kOhm).
- **Part:** 0402WGF1003TCE (UNI-ROYAL), LCSC C25741
- **Datasheet:** 02_Datasheets/R_0402WGF_UniRoyal.pdf
- **Pins:** 1 -> VBAT; 2 -> VBAT_SENSE

#### R10 - 100k 1%

- **What it is:** resistor; 0402 package
- **What it does:** Battery-voltage divider bottom resistor (100 kOhm): halves the battery voltage for the ADC (GPIO10).
- **Part:** 0402WGF1003TCE (UNI-ROYAL), LCSC C25741
- **Datasheet:** 02_Datasheets/R_0402WGF_UniRoyal.pdf
- **Pins:** 1 -> VBAT_SENSE; 2 -> GND

#### C8 - 100nF 16V

- **What it is:** capacitor; 0402 package
- **What it does:** Filter / sample capacitor on the battery-sense ADC input.
- **Part:** CL05B104KO5NNNC (Samsung Electro-Mechanics), LCSC C1525
- **Datasheet:** 02_Datasheets/C_CL05B104KO5NNNC.pdf
- **Pins:** 1 -> VBAT_SENSE; 2 -> GND

### ESP32-S3 MCU

#### U5 - ESP32-S3-WROOM-1-N16R8

- **What it is:** integrated circuit / module; SMD 25.5x18 mm package
- **What it does:** ESP32-S3-WROOM-1 module (16 MB flash, 8 MB PSRAM): the processor with Wi-Fi + Bluetooth LE and native USB.
- **Part:** ESP32-S3-WROOM-1-N16R8 (Espressif Systems), LCSC C2913202
- **Datasheet:** 02_Datasheets/U5_ESP32-S3-WROOM-1.pdf
- **Pins:** 1 GND -> GND; 2 3V3 -> +3V3; 3 EN -> EN; 4 IO4 -> GPIO4; 5 IO5 -> GPIO5; 6 IO6 -> GPIO6; 7 IO7 -> GPIO7; 8 IO15 -> GPIO15; 9 IO16 -> GPIO16; 10 IO17 -> not connected; 11 IO18 -> not connected; 12 IO8 -> I2C_SDA; 13 USB -> USB_DN; 14 USB -> USB_DP; 15 IO3 -> not connected; 16 IO46 -> not connected; 17 IO9 -> I2C_SCL; 18 IO10 -> VBAT_SENSE; 19 IO11 -> not connected; 20 IO12 -> LED_USER; 21 IO13 -> not connected; 22 IO14 -> not connected; 23 IO21 -> not connected; 24 IO47 -> not connected; 25 IO48 -> not connected; 26 IO45 -> not connected; 27 IO0 -> BOOT; 28 IO35 -> not connected; 29 IO36 -> not connected; 30 IO37 -> not connected; 31 IO38 -> not connected; 32 IO39 -> not connected; 33 IO40 -> not connected; 34 IO41 -> not connected; 35 IO42 -> not connected; 36 RXD0 -> not connected; 37 TXD0 -> not connected; 38 IO2 -> not connected; 39 IO1 -> not connected; 40 GND -> GND; 41 GND -> GND

#### C9 - 22uF 25V

- **What it is:** capacitor; 0805 package
- **What it does:** 22 uF bulk capacitor at the module 3V3 pin (Espressif guideline, handles Wi-Fi TX current bursts).
- **Part:** CL21A226MAQNNNE (Samsung Electro-Mechanics), LCSC C45783
- **Datasheet:** 02_Datasheets/C_CL21A226MAQNNNE.pdf
- **Pins:** 1 -> +3V3; 2 -> GND

#### C10 - 100nF 16V

- **What it is:** capacitor; 0402 package
- **What it does:** 100 nF high-frequency decoupling at the module 3V3 pin.
- **Part:** CL05B104KO5NNNC (Samsung Electro-Mechanics), LCSC C1525
- **Datasheet:** 02_Datasheets/C_CL05B104KO5NNNC.pdf
- **Pins:** 1 -> +3V3; 2 -> GND

#### R11 - 10k 1%

- **What it is:** resistor; 0402 package
- **What it does:** EN pull-up: keeps the module enabled; with C11 gives a clean power-on reset delay.
- **Part:** 0402WGF1002TCE (UNI-ROYAL), LCSC C25744
- **Datasheet:** 02_Datasheets/R_0402WGF_UniRoyal.pdf
- **Pins:** 1 -> +3V3; 2 -> EN

#### C11 - 1uF 25V

- **What it is:** capacitor; 0402 package
- **What it does:** EN delay capacitor: holds the module in reset until 3V3 is stable.
- **Part:** CL05A105KA5NQNC (Samsung Electro-Mechanics), LCSC C52923
- **Datasheet:** 02_Datasheets/C_CL05A105KA5NQNC.pdf
- **Pins:** 1 -> EN; 2 -> GND

### Buttons & LEDs

#### SW1 - RESET

- **What it is:** push button; SMD 5.1x5.1 package
- **What it does:** RESET button: pulls EN low to restart the ESP32-S3.
- **Part:** TS-1187A-B-A-B (XKB Connection), LCSC C318884
- **Datasheet:** 02_Datasheets/SW_TS-1187A.pdf
- **Pins:** 1 -> EN; 2 -> GND

#### SW2 - BOOT

- **What it is:** push button; SMD 5.1x5.1 package
- **What it does:** BOOT button: holds GPIO0 low at reset to enter the USB bootloader (only needed if auto-upload fails).
- **Part:** TS-1187A-B-A-B (XKB Connection), LCSC C318884
- **Datasheet:** 02_Datasheets/SW_TS-1187A.pdf
- **Pins:** 1 -> BOOT; 2 -> GND

#### D4 - ESD9B5.0ST5G

- **What it is:** diode, TVS/ESD diode or LED; SOD-923 package
- **What it does:** ESD diode on the RESET (EN) button line.
- **Part:** ESD9B5.0ST5G (onsemi), LCSC C111566
- **Datasheet:** 02_Datasheets/D_ESD9B5.0ST5G.pdf
- **Pins:** 1 A1 -> EN; 2 A2 -> GND

#### D5 - ESD9B5.0ST5G

- **What it is:** diode, TVS/ESD diode or LED; SOD-923 package
- **What it does:** ESD diode on the BOOT (GPIO0) button line.
- **Part:** ESD9B5.0ST5G (onsemi), LCSC C111566
- **Datasheet:** 02_Datasheets/D_ESD9B5.0ST5G.pdf
- **Pins:** 1 A1 -> BOOT; 2 A2 -> GND

#### D6 - Red LED

- **What it is:** diode, TVS/ESD diode or LED; 0603 package
- **What it does:** Red user LED, driven by GPIO12 - free for your firmware.
- **Part:** KT-0603R (KENTO), LCSC C2286
- **Datasheet:** 02_Datasheets/LED_KT-0603.pdf
- **Pins:** 1 K -> GND; 2 A -> local net (D6 A)

#### R12 - 1k 1%

- **What it is:** resistor; 0402 package
- **What it does:** Current-limit resistor for the user LED D6.
- **Part:** 0402WGF1001TCE (UNI-ROYAL), LCSC C11702
- **Datasheet:** 02_Datasheets/R_0402WGF_UniRoyal.pdf
- **Pins:** 1 -> LED_USER; 2 -> local net (D6 A)

#### D7 - Red LED

- **What it is:** diode, TVS/ESD diode or LED; 0603 package
- **What it does:** Red power LED: on whenever the 3.3 V rail is up.
- **Part:** KT-0603R (KENTO), LCSC C2286
- **Datasheet:** 02_Datasheets/LED_KT-0603.pdf
- **Pins:** 1 K -> GND; 2 A -> local net (D7 A)

#### R13 - 1k 1%

- **What it is:** resistor; 0402 package
- **What it does:** Current-limit resistor for the power LED D7.
- **Part:** 0402WGF1001TCE (UNI-ROYAL), LCSC C11702
- **Datasheet:** 02_Datasheets/R_0402WGF_UniRoyal.pdf
- **Pins:** 1 -> +3V3; 2 -> local net (D7 A)

### Sensor

#### U6 - SHT40-AD1B

- **What it is:** integrated circuit / module; DFN-4 1.5x1.5 package
- **What it does:** SHT40 temperature + relative-humidity sensor, I2C address 0x44, placed on the slot-isolated corner.
- **Part:** SHT40-AD1B-R2 (Sensirion), LCSC C2909890
- **Datasheet:** 02_Datasheets/U6_SHT40.pdf
- **Pins:** 1 SDA -> I2C_SDA; 2 SCL -> I2C_SCL; 3 VDD -> local net (U6 VDD); 4 VSS -> GND

#### FB1 - 600R@100MHz

- **What it is:** ferrite bead; 0603 package
- **What it does:** Ferrite bead: filters noise from the 3V3 rail before it reaches the sensor.
- **Part:** GZ1608D601TF (Sunlord), LCSC C1002
- **Datasheet:** 02_Datasheets/FB_GZ1608D601TF.pdf
- **Pins:** 1 -> +3V3; 2 -> local net (U6 VDD)

#### C12 - 100nF 16V

- **What it is:** capacitor; 0402 package
- **What it does:** 100 nF decoupling at the sensor supply pin.
- **Part:** CL05B104KO5NNNC (Samsung Electro-Mechanics), LCSC C1525
- **Datasheet:** 02_Datasheets/C_CL05B104KO5NNNC.pdf
- **Pins:** 1 -> local net (U6 VDD); 2 -> GND

#### R14 - 4.7k 1%

- **What it is:** resistor; 0402 package
- **What it does:** 4.7 kOhm I2C SDA pull-up to 3.3 V.
- **Part:** 0402WGF4701TCE (UNI-ROYAL), LCSC C25900
- **Datasheet:** 02_Datasheets/R_0402WGF_UniRoyal.pdf
- **Pins:** 1 -> +3V3; 2 -> I2C_SDA

#### R15 - 4.7k 1%

- **What it is:** resistor; 0402 package
- **What it does:** 4.7 kOhm I2C SCL pull-up to 3.3 V.
- **Part:** 0402WGF4701TCE (UNI-ROYAL), LCSC C25900
- **Datasheet:** 02_Datasheets/R_0402WGF_UniRoyal.pdf
- **Pins:** 1 -> +3V3; 2 -> I2C_SCL

### Expansion Connectors & ESD

#### J3 - JST SH 4P

- **What it is:** connector; SMD 4P 1.0 mm package
- **What it does:** Qwiic / STEMMA QT compatible 4-pin JST-SH I2C connector (3.3 V) for plug-in sensors and displays.
- **Part:** SM04B-SRSS-TB(LF)(SN) (JST), LCSC C160404
- **Datasheet:** 02_Datasheets/J3_JST_SH.pdf
- **Pins:** 1 -> GND; 2 -> +3V3; 3 -> I2C_SDA; 4 -> I2C_SCL; MP MountPin -> GND

#### J4 - Header 1x8

- **What it is:** connector; THT 2.54 mm package
- **What it does:** 8-pin 2.54 mm GPIO header: 3V3, GND and six ESP32-S3 GPIOs (all digital, all analog-capable) for your own circuits.
- **Part:** PZ254V-11-08P (XFCN), LCSC C492407
- **Datasheet:** 02_Datasheets/J4_PZ254V-11-08P.pdf
- **Pins:** 1 -> +3V3; 2 -> GND; 3 -> GPIO4; 4 -> GPIO5; 5 -> GPIO6; 6 -> GPIO7; 7 -> GPIO15; 8 -> GPIO16

#### U7 - SRV05-4

- **What it is:** integrated circuit / module; SOT-23-6 package
- **What it does:** ESD protection array on the Qwiic I2C lines (SDA, SCL).
- **Part:** SRV05-4.TCT (Semtech), LCSC C13612
- **Datasheet:** 02_Datasheets/U7_SRV05-4.pdf
- **Pins:** 1 IO1 -> I2C_SDA; 2 VN -> GND; 3 IO2 -> I2C_SCL; 4 IO3 -> not connected; 5 VP -> +3V3; 6 IO4 -> not connected

#### D8 - ESD9B5.0ST5G

- **What it is:** diode, TVS/ESD diode or LED; SOD-923 package
- **What it does:** ESD diode on header pin 3 (GPIO4).
- **Part:** ESD9B5.0ST5G (onsemi), LCSC C111566
- **Datasheet:** 02_Datasheets/D_ESD9B5.0ST5G.pdf
- **Pins:** 1 A1 -> GPIO4; 2 A2 -> GND

#### D9 - ESD9B5.0ST5G

- **What it is:** diode, TVS/ESD diode or LED; SOD-923 package
- **What it does:** ESD diode on header pin 4 (GPIO5).
- **Part:** ESD9B5.0ST5G (onsemi), LCSC C111566
- **Datasheet:** 02_Datasheets/D_ESD9B5.0ST5G.pdf
- **Pins:** 1 A1 -> GPIO5; 2 A2 -> GND

#### D10 - ESD9B5.0ST5G

- **What it is:** diode, TVS/ESD diode or LED; SOD-923 package
- **What it does:** ESD diode on header pin 5 (GPIO6).
- **Part:** ESD9B5.0ST5G (onsemi), LCSC C111566
- **Datasheet:** 02_Datasheets/D_ESD9B5.0ST5G.pdf
- **Pins:** 1 A1 -> GPIO6; 2 A2 -> GND

#### D11 - ESD9B5.0ST5G

- **What it is:** diode, TVS/ESD diode or LED; SOD-923 package
- **What it does:** ESD diode on header pin 6 (GPIO7).
- **Part:** ESD9B5.0ST5G (onsemi), LCSC C111566
- **Datasheet:** 02_Datasheets/D_ESD9B5.0ST5G.pdf
- **Pins:** 1 A1 -> GPIO7; 2 A2 -> GND

#### D12 - ESD9B5.0ST5G

- **What it is:** diode, TVS/ESD diode or LED; SOD-923 package
- **What it does:** ESD diode on header pin 7 (GPIO15).
- **Part:** ESD9B5.0ST5G (onsemi), LCSC C111566
- **Datasheet:** 02_Datasheets/D_ESD9B5.0ST5G.pdf
- **Pins:** 1 A1 -> GPIO15; 2 A2 -> GND

#### D13 - ESD9B5.0ST5G

- **What it is:** diode, TVS/ESD diode or LED; SOD-923 package
- **What it does:** ESD diode on header pin 8 (GPIO16).
- **Part:** ESD9B5.0ST5G (onsemi), LCSC C111566
- **Datasheet:** 02_Datasheets/D_ESD9B5.0ST5G.pdf
- **Pins:** 1 A1 -> GPIO16; 2 A2 -> GND

### Mechanical

#### H1 - M2.5 hole

- **What it is:** mounting hole
- **What it does:** M2.5 mounting hole (plated, tied to GND).
- **Part:** drilled + plated hole in the PCB (nothing to buy)
- **Datasheet:** n/a (mechanical, ISO 273 M2.5 clearance)
- **Pins:** 1 -> GND

#### H2 - M2.5 hole

- **What it is:** mounting hole
- **What it does:** M2.5 mounting hole (plated, tied to GND); also anchors the sensor corner.
- **Part:** drilled + plated hole in the PCB (nothing to buy)
- **Datasheet:** n/a (mechanical, ISO 273 M2.5 clearance)
- **Pins:** 1 -> GND

