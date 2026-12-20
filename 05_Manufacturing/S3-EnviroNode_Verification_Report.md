# Release report - ESP32S3_IoT_Sensor Rev A (design-only, not fabricated)

Generated 2026-11-25T08:59:07+00:00 with 10.0.3. Fabricator target: JLCPCB 2-layer 1.6 mm ENIG.

**Decision:** SOFTWARE GATES PASS - awaiting human engineering approval (gate 10); design-only revision, not physically verified

## Gates

| Gate | Check | Result | Detail |
|---|---|---|---|
| 1 | Project integrity / environment | PASS | [PASS] environment: KiCad 10.0.3, 0 problem(s) |
| 2 | ERC | PASS | [PASS] erc: 0 open, 0 waived, 0 undocumented exclusions |
| 3 | DRC + schematic parity (zones refilled) | PASS | [PASS] drc: 0 errors, 0 warnings, 2 waived, 0 undocumented exclusions (zones refilled + saved) |
| 3 | Design rules intact after DRC save | PASS | PASS: all JLCPCB rules + net classes set |
| 4 | Component inventory vs schematic + BOM | PASS | [PASS] pcb_inventory: 60 parts, 66 nets, board 70.05x44.05 mm, 567 tracks, 105 vias, 0 mismatch(es) |
| 4 | Footprints, 3D models, datasheet record | PASS | [PASS] footprints: 60 footprints, 0 issue(s), 2 warning(s) |
| 5 | BOM audit | PASS | [PASS] bom_audit: 60 lines, 34 unique MPNs, 0 issue(s) |
| 6 | Engineering calculations (test_calc.py) | PASS | 21/21 pass |
| 6 | Schematic netlist design checks | PASS | 23/23 pass, 66 nets in netlist |
| 7 | Manufacturing export | PASS | [PASS] export: 7/7 export steps ok |
| 8 | Independent Gerber/drill/BOM/CPL verification + SHA256 | PASS | [PASS] manufacturing: 8 gerbers, 133 drill hits, 21 files hashed, 0 issue(s) |
| 9 | Open engineering issues | PASS | 0 open |
| 10 | Human engineering approval | pending | PENDING - human sign-off required |

## Check results

- **DRC** - PASS: 0 errors, 0 warnings, 2 waived, 0 undocumented exclusions (zones refilled + saved)
- **ERC** - PASS: 0 open, 0 waived, 0 undocumented exclusions
- **bom_audit** - PASS: 60 lines, 34 unique MPNs, 0 issue(s)
- **environment** - PASS: KiCad 10.0.3, 0 problem(s)
- **export** - PASS: 7/7 export steps ok
- **footprints** - PASS: 60 footprints, 0 issue(s), 2 warning(s)
- **manufacturing** - PASS: 8 gerbers, 133 drill hits, 21 files hashed, 0 issue(s)
- **pcb_inventory** - PASS: 60 parts, 66 nets, board 70.05x44.05 mm, 567 tracks, 105 vias, 0 mismatch(es)

## Exception register

| ID | Check | Location | Severity | Approval | Justification |
|---|---|---|---|---|---|
| EX-001 | footprints/datasheet_record | J2 (battery connector) | minor | approved | Pitch (2.0 mm), circuit count, body 7.9 x 6.0 (+2.6) mm and height 5.5 mm checked against the catalogue p4; the KiCad JST generator is the industry-common source for this part and the pads are larger than the contacts, so solderability risk is low. |
| EX-002 | footprints/datasheet_record | J3 (Qwiic connector) | minor | approved | Pitch 1.0 mm, 4 circuits + 2 mounting pads and Qwiic pin order (GND, 3V3, SDA, SCL) checked; land pattern from KiCad JST generator. |
| EX-003 | drc/silk_edge_clearance | U5 ESP32-S3-WROOM-1 antenna end, left board edge (x 93.85-100 mm) | cosmetic (warning) | approved | Deliberate: Espressif ESP32-S3 HW design guidelines prefer the PCB antenna placed outside the base board (best RF, no copper under antenna). Silk beyond the outline is simply not printed by the fab; no copper is involved. |
| EX-004 | manufacturing/outside_outline | F.Silkscreen Gerber, x 93.8-100 mm (U5 antenna overhang) | cosmetic | approved | Same root cause as EX-003: the ESP32-S3 module antenna deliberately overhangs the board edge; only the module silk outline is affected. Copper, mask and paste layers are all inside the outline (checked). |

## Engineering issues

| ID | Area | Description | Status |
|---|---|---|---|
| ISS-001 | PCB routing | v2 70x44 board not fully routed | CLOSED | route_all.sh (USB+VBUS+CC breakout, GND fan-out 48/49 vias, all nets); DRC 0 unconnected, 0 copper errors 2026-11-25 |
| ISS-002 | 3D models | STEP models missing for J1, J2, SW1/SW2, U6 custom footprints (KiCad 10 has none) | CLOSED | 05_Scripts/make_3d_models.py (OpenCASCADE) from datasheet dimensions; check_libs PASS |
| ISS-003 | Silkscreen | silk_overlap / silk_over_copper / silk_edge_clearance after re-placement | CLOSED | fix_silk.py: 52 refs placed 1.0/0.15 mm, 8 dense-area refs on F.Fab/assembly only, battery +/- marks (R-BAT-01); U5 antenna silk = EX-003 |
| ISS-004 | Footprint J1 | KiCad stock HRO TYPE-C-31-M-12 pads/slots differed from the HRO recommended layout (VBUS/GND x, pad length, rear slot) | CLOSED | footprint corrected 2026-11-22; FOOTPRINT_DATASHEET_RECORD.csv |
| ISS-005 | Mechanical J1 | receptacle sat 0.51 mm behind the board edge (datasheet: PCB edge 5.79 mm from peg holes) | CLOSED | J1 moved to y=140.81 so the edge line matches |
| ISS-006 | Footprints J2/J3 | land pattern from KiCad JST generator, catalogue lacks pad table | WAIVED | EX-001, EX-002 |
| ISS-007 | Mount pins | J2/J3 mounting tabs were no-connect -> DRC unconnected pairs | CLOSED | tied to GND in schematic 2026-11-22; ERC 0, netlist 23/23 |
| ISS-008 | BOM | BOM_MASTER Value text differed from schematic values (ratings in the value field) | CLOSED | Rating column added, values aligned; audit_bom PASS |
| ISS-009 | Datasheets | superseded AP2112 datasheet still in 02_Datasheets beside AP7361C | CLOSED | moved to 02_Datasheets/_superseded |
| ISS-011 | Requirement R-SNS-01 | v2 re-placement had no thermal-isolation slot between the SHT40 corner and the LDO/ESP32 | CLOSED | 1.0 mm NPTH slot added (board_geom.SLOTS), router + stitching treat it as board edge; found by the 2026-11-22 rules check |
| ISS-012 | Requirement R-SYS-03 | board size 70 x 44 differs from the original ~50 x 35 target | CLOSED | requirement updated (user-approved re-place for routing quality) |
| ISS-013 | Thermals | J1 shell + GND pads had a single thermal spoke (starved) | CLOSED | shell SH and A1/A12/B1/B12 set to solid zone connection (footprint + board) |
| ISS-010 | Validation | design-only revision: no prototype, measurements or first-article inspection | ACCEPTED | Level 3 (physical) verification not applicable until a board is built |

## Verification levels

- **Level 1 - software verified:** the gates above (ERC, DRC + parity, inventory, footprints, BOM, independent Gerber/drill parse, hashes).
- **Level 2 - engineering verified:** 03_Calculations/CALCULATIONS.md (21 tests), footprint datasheet record (01_Requirements/FOOTPRINT_DATASHEET_RECORD.csv), protection review. Simplified IPC-2221 / closed-form models, not field-solver or thermal simulation.
- **Level 3 - physically verified:** NONE. This is a design-only portfolio revision; no board has been built, measured or first-article inspected.

No automated pass replaces accountable human engineering approval.
