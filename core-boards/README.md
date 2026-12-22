# Core board template

A blank KiCad project for a MOSAIC core board: an 89 × 89 mm board that stacks in the frame, like the Main Board and the Power Board.

<img src="images/core_board_template_3d.png" alt="The core board template in the KiCad 3D viewer, with both stacking headers fitted" width="400">

## What is already done

- **Outline:** the shared core board outline from Section 5.6 of the Design Document (rule M1): 89 × 89 mm, the north-west corner cut at 45° (4 mm), the other three corners rounded to 3 mm, and the three cable channel notches (5 mm deep: west y = 22.5–51 mm, east y = 13–51 mm and 59–76 mm). The inside corners of the notches have a 1 mm radius, which the board maker's router leaves anyway.
- **Origin:** the drill/place (aux) origin and the grid origin are at the south-west corner, so positions on the board match the Design Document's x and y.
- **Thickness:** the stackup is 1.6 mm, 2 layers.
- **Corner holes (H1–H4):** M3, plated, with a ground pad on both faces joined by eight vias, and connected to GND (rule E9).
- **Header 1 (J1):** one 2 × 20, centered on the south edge, pin 1 at x = 20.37 mm in the outer row.
- **Header 2 (J2, J3):** two 2 × 10 on the north edge, pin 1 at x = 18.46 mm in the outer row, with the 6.35 mm gap between the nearest pins (rule S15). J3 keeps header 2's pin numbers 21 to 40.
- **Pin names:** every header pin has its signal name from the Design Document, Section 5.2, and `Stacking_Header_Pinout.csv`. Signals have global labels; power pins have power symbols (BATT_RAW, VSYS, 5V_USB, USB_RAW, 3V3, RTC_3V, QWIIC_3V3, and GND). The project symbol library has these power symbols for your own sheets.
- **Power pins joined:** BATT_RAW (pins 1 and 2), VSYS (5 and 6), and 3V3 (11 to 14) of header 2 are joined on the bottom layer, so DRC passes. Net classes set 1.3 mm tracks for BATT_RAW and VSYS (up to 3 A, rule S24) and 0.6 mm for the other power nets.
- **Ground:** a GND pour fills both faces.
- **Silkscreen (both faces):** the cut-corner stripe (rule S19), pin 1 and pin numbers, "HEADER 1" and "HEADER 2", and an arrow showing which face is up (rule S16). On the top face: the board name ("Core Board Template", Noto Sans ExtraBold, embedded in the board file), the version (v0.1), the license, and the MOSAIC and open source hardware logos.
- **Keep-outs:** rule areas stop parts from being placed on the S19 stripe or within 1 mm of a cable channel (rule B1). The custom rules in `MOSAIC_core_board_template.kicad_dru` flag any part within 4 mm of a corner hole center or in the header bands (rule B7), other than the headers and holes themselves.
- **Checks:** the empty template passes ERC and DRC (with schematic parity) with no violations.

## The stacking headers

| | Header 1 (J1) | Header 2 (J2, J3) |
| :-- | :-- | :-- |
| Part | 2 × 20, 2.54 mm, long-pin stacking header: BOOMELE `2.54-2*20PFemale longPC104`, [LCSC C35165](https://www.lcsc.com/product-detail/female-headers_boomele-boom-precision-elec-2-54-2-20ppc104_C35165.html) | Two 2 × 10, 2.54 mm, long-pin stacking headers |
| Size and rating | 3 A per pin. An 8.5 mm socket on a 2.54 mm base strip, so the top is 11.04 mm above the board; 12.46 mm pins below it ([datasheet](https://datasheet.lcsc.com/datasheet/pdf/85841ab83578e60f1e18a5a4af674ba7.pdf?productCode=C35165)) | At least 3 A per pin (rule S24), with 12 to 13.5 mm pins. Best: the same 8.5 mm socket on a 2.54 mm base as header 1, so both headers stand at the same height |
| Assembly | JLCPCB fits it (through-hole assembly) | Marked **DNP** (do not populate). Buy them separately and solder them by hand (rule P4) |

In December 2026 JLCPCB's parts library had C35165 in stock (about 2,000), but no 2 × 10 long-pin stacking header. The only other 2 × 20 long-pin header there, ZHOURI `PC104-2*20` (C5307344), is rated 2.5 A, below rule S24, so header 1 has no substitute yet (rule P2). Check stock again before you order. JLCPCB's listing gives C35165 an 8.3 mm insulation height and 12.3 mm pins, but the datasheet and 3D model show the 8.5 mm socket on a 2.54 mm base and 12.46 mm pins. With 16 mm spacers, the next board's pins then engage about 7.5 mm, more than the 4.5 mm in Section 5.1, and a four-board stack is about 2.5 mm taller (about 80.4 mm instead of 77.9 mm), which still fits the frame.

Solder header 2 with the board fitted on an assembled stack or a jig, so that both parts line up with header 1 (rule S17).

J1's 3D model is the LCSC/EasyEDA model of C35165, in `MOSAIC_core_board_footprints.3dshapes`. It shows the long pins and is included when you export the board as STEP. J2 and J3 use KiCad's standard 2.54 mm socket model, which shows short pins.

## How to use it

1. Copy this whole folder somewhere outside this repository.
2. Open `MOSAIC_core_board_template.kicad_pro` in KiCad 10 or later. In the project manager, use **File > Save As** to give the project your board's name. KiCad renames the schematic, board, and design rules files to match. Do not rename them by hand.
3. In the schematic, draw your circuit and connect it to a header pin with a global label or power symbol of the same name. Header pins your board does not use pass straight through the stack, so they need nothing.
4. Keep a rail's PWR_FLAG unless your board is that rail's one source (rule S10). Then your supply drives it, and the flag can go.
5. Change the title block and the silkscreen name and version to your own. The version must match on the board, in the files, and in your change log (rule R5).
6. Lay out the board. Do not move the outline, the headers, or the corner holes. Follow the layout rules in Section 5.6 (B1 to B8), and use the function and processor slot positions given there if your board has slots.
7. Run ERC and DRC and fix or explain every violation (rule R2). Refill the zones (press **B**) before you run DRC.
8. Put the Gerber files, `bom.csv`, and `positions.csv` in a `production` folder (rule R4). Leave J2 and J3 out of the JLCPCB files: turn on the option to exclude DNP parts when you export the BOM and the position file (`--exclude-dnp` in `kicad-cli`). Order the board **1.6 mm thick**.

## Things to know

- **ERC setting:** the check "label connected to only one pin" is turned off in this project. On a core board, every header pin your circuit does not use has a label on that pin and nothing else, because it only passes through the stack.
- **Signal ownership:** many header signals (UART, D, PWM, A, G, SDIO, audio, USB data, SWD, and the STACK_CS lines) must be driven by only one board in the stack. Check the "Can boards share it?" column of `Stacking_Header_Pinout.csv` before you use one.
- **I2C pull-ups:** only the Main Board may fit pull-ups on I2C, I2C1, and I2C_INT# (rule S21).
- **3.3 V logic:** no signal that reaches a processor pin may go above 3.3 V (rule E2).

The rules referred to here are in the [MOSAIC Design Document](https://github.com/MOSAIC-Satellite/design-spec).
