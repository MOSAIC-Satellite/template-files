# Processor board template

A blank KiCad project for a MOSAIC processor board: a 22 × 22 mm MicroMod processor module that plugs into the processor slot of the Main Board or Payload Board and holds the satellite's microcontroller.

<img src="images/processor_board_template_3d.png" alt="The processor board template in the KiCad 3D viewer" width="400">

## What is already done

- **Outline:** the MicroMod processor board outline, taken from SparkFun's own processor board files (`M.2-CARD-E-22` in the [MicroMod ESP32 Processor](https://github.com/sparkfun/MicroMod_ESP32_Processor) design): 22 × 22 mm, with the M.2 key E card edge and the M2.5 screw notch. The outline is part of J1's footprint, so it cannot drift away from the card edge.
- **Layers and thickness:** two copper layers, top and bottom (F.Cu and B.Cu), on one 0.71 mm FR4 core with 35 µm copper and solder mask on each face: 0.80 mm in all (rule M2). The card edge needs both faces, since the odd-numbered fingers are on the top and the even-numbered fingers on the bottom. If your board needs more routing room, you can change it to four layers in **Board Setup > Physical Stackup**, but keep the total at 0.80 mm (JLCPCB's 4-layer service offers 0.8 mm boards). Order it 0.80 mm thick either way.
- **Card edge (J1):** all 67 gold fingers. Every pin has its SparkFun MicroMod processor pin name, so your board works in any MicroMod carrier (rules C2 and C3).
- **Screw notch:** a 3.5 mm half-circle notch for the M2.5 screw, 22 mm from the card tip and 4 mm right of the centre line (seen from the top, fingers down), as on SparkFun's processors and the Main Board's processor slot. A grounded copper ring surrounds it on both faces, joined by three vias, so the screw and standoff ground the board.
- **Power:** 3.3V (pads 2 and 74) and GND are wired, with power flags. On the board, pads 2 and 74 are joined on the bottom layer just above the fingers.
- **Ground:** a ground pour fills both faces above the card edge. The GND fingers are tied into it.
- **Unused pins:** every other pin has a no-connect flag, so the empty template passes ERC.
- **Design rules:** `MOSAIC_processor_board_template.kicad_dru` allows the 0.15 mm spacing between the card edge fingers and lets the fingers and the screw notch pad reach the board edge. The empty template passes DRC with no violations.
- **Labels:** the board name ("Processor Board Template", in Noto Sans ExtraBold, embedded in the board file) and version (v0.1) on the top silkscreen; the name, version, and license on the bottom; and a filled-in title block.
- **Logos:** a 4.5 mm MOSAIC logo and the open source hardware gear on the top silkscreen, and the full logos above the title block on the schematic. The board logos are footprints (`MOSAIC_logo_4.5mm`, `OSHW_gear_4mm`) made small for this card, with the gaps between the MOSAIC tiles kept at least 0.17 mm wide so they print. Move or delete them to make room.
- **Origin:** the drill/place (aux) origin and grid origin are at the centre of the card tip.

## How to use it

1. Copy this whole folder somewhere outside this repository.
2. Open `MOSAIC_processor_board_template.kicad_pro` in KiCad 10 or later, then use **File > Save As** in the project manager to give the project your board's name. KiCad renames the schematic, board, and design rules files to match. Do not rename them by hand.
3. In the schematic, delete the no-connect flag (X) on a pin before you wire to it.
4. Connect each MicroMod signal to the processor pin that the MicroMod standard expects for it. `MicroMod_Processor_Compatibility.csv` in [design-spec](https://github.com/MOSAIC-Satellite/design-spec) shows how SparkFun's processors do it, and which signals reach the stacking headers.
5. Change the title block and the silkscreen name and version to your own. The version must match on the board, in the files, and in your change log (rule R5).
6. Lay out the board inside the outline. Do not move J1: it carries the outline, the fingers, and the screw notch.
7. Run ERC and DRC and fix or explain every violation (rule R2). Refill the zones (press **B**) before you run DRC.
8. Put the Gerber files, `bom.csv`, and `positions.csv` in a `production` folder (rule R4), and order the board **0.80 mm thick**.

## Things to know

- **3.3V** comes from the Main Board's regulator, which supplies the whole satellite with 1 A (rule E5). List your board's typical and peak current.
- **No signal reaching the processor may exceed 3.3 V** (rule E2), including BATT_VIN/3, which the carrier divides down for you.
- **Bottom face:** the card sits close to the carrier board. SparkFun's processors put only thin parts, such as a WSON flash chip, on the bottom. Check the space under the card in your slot before you place anything there.
- **Card edge finish:** the fingers slide in and out of the slot. A hard-wearing finish such as ENIG helps them last.

The rules referred to here are in the [MOSAIC Design Document](https://github.com/MOSAIC-Satellite/design-spec).

## Credits

The card outline, finger layout, and screw notch pad are adapted from SparkFun's MicroMod processor board design ([MicroMod ESP32 Processor](https://github.com/sparkfun/MicroMod_ESP32_Processor)), which SparkFun releases under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) (rule D3).
