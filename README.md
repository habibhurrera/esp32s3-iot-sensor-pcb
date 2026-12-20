# HurreraTech S3-EnviroNode
**ESP32-S3 battery-powered Wi-Fi / BLE temperature & humidity sensor node**
Designed by Muhammad Hurrera (HurreraTech) in KiCad 10 - 2-layer, 70 x 44 mm, JLCPCB-ready.

![Hero](03_3D_Model/S3-EnviroNode_3D_Hero.png)

## What it is
A complete, manufacturable IoT sensor board: USB-C charging and programming, a 1-cell Li-ion battery with full
on-board protection, a 3.3 V regulator sized for Wi-Fi transmit peaks, a Sensirion SHT40 sensor on a thermally
isolated corner, a Qwiic I2C port and an ESD-protected GPIO header.

## Features
- **MCU:** ESP32-S3-WROOM-1 (Wi-Fi + BLE 5), native USB on GPIO19/20, antenna past the board edge (no copper under it)
- **USB-C:** 5.1 k CC pull-downs, 1.5 A polyfuse, TVS on VBUS, USBLC6 ESD on D+/D-
- **Charging:** MCP73831, 500 mA (R_PROG 2.00 k), charge LED, automatic USB/battery power path
- **Battery protection:** DW01A + FS8205A (over-charge 4.30 V, over-discharge 2.50 V, over-current 2.0-3.4 A, short),
  P-FET reverse-polarity block, polarity marked on silkscreen
- **3.3 V rail:** AP7361C 1 A LDO, junction temperature 94.5 C worst case at 40 C ambient (calculated)
- **Sensor:** SHT40 with ferrite-filtered supply, 1 mm milled slot isolating it from the LDO/MCU heat
- **Expansion:** Qwiic (JST-SH) I2C with ESD array, 8-pin 2.54 mm GPIO header with ESD diode on every line
- **Labelled pins:** GPIO number on every header pin plus PWR / IO/ADC1 / IO/ADC2 groups on the front; full pinout table
  (digital / ADC / touch, Qwiic, battery) printed on the back of the board
- **Monitoring:** battery voltage divider to the ADC (21 uA), reset + boot buttons, power and user LEDs

## Engineering highlights
- Every value calculated and documented (21 automated calculation tests): charge current, fuse derating, TVS,
  LDO thermal, minimum battery voltage, protection trip current, divider, USB 90-ohm pair geometry
- Custom footprints checked against the original manufacturer drawings; custom 3D models built from datasheet dimensions
- JLCPCB rules: 0.15/0.15 mm track/space, 0.3/0.6 mm vias, 0.5 mm copper-to-edge, power traces 0.5 mm (IPC-2221)
- Net classes for power and USB, length-matched USB pairs, GND via fan-out on every pad, stitched ground planes
- Industrial release checks: ERC 0, DRC 0 with schematic parity, independent Gerber/drill verification, BOM/CPL
  cross-check, SHA-256 release manifest

## Folder contents
| Folder | Files |
|---|---|
| `01_Schematic` | Schematic PDF (vector), SVG, high-resolution PNG |
| `02_PCB_Layout` | Top copper + silk, bottom copper, both layers (PNG + SVG), multi-page layer PDF |
| `03_3D_Model` | 3D renders (top, bottom, front/back isometric, hero) + full-board STEP for enclosure design |
| `04_KiCad_Source` | Complete KiCad 10 project (opens directly: libraries + 3D models included), also as ZIP |
| `05_Manufacturing` | JLCPCB Gerber + drill ZIP, JLC BOM + CPL, full BOM with MPN/LCSC, assembly drawing, verification report |
| `06_Parts_Reference` | Every reference designator (J1, U6, Q2 ...) explained: what it is, what it does, exact part, datasheet, every pin and its net; connector pinouts and ESP32-S3 pin usage (MD + PDF) |

## Status (honest)
Design-only portfolio revision: verified in software and by engineering calculation; **not yet fabricated or
measured** on a real board.
