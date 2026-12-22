# Function board template

A blank KiCad project for a MOSAIC function board: a 65 × 38 mm MicroMod function module that plugs into a function slot on the Main Board or Payload Board.

<img src="images/function_board_template_3d.png" alt="The function board template in the KiCad 3D viewer" width="400">

## What is already done

- **Outline:** the MicroMod function board outline, with the M.2 key E card edge and the two M2.5 screw notches.
- **Thickness:** the board stackup is 0.80 mm (rule M2). Keep it at 0.80 mm when you order.
- **Card edge connector (J1):** every pin the Main Board uses has a symbol pin, named as on the SparkFun MicroMod function board pinout and the Main Board slots.
- **Power:** VCC (pads 72 and 74), 3.3V (pad 73), and GND are wired, with power flags.
- **Ground:** a ground pour fills both faces. The GND fingers are tied into it, and three vias join the top and bottom mounting pads at each screw notch.
- **Unused pins:** every other pin has a no-connect flag, so the empty template passes ERC.
- **Design rules:** `MOSAIC_function_board_template.kicad_dru` allows the 0.15 mm spacing between the card edge pads and lets the fingers and mounting pads reach the board edge. The empty template passes DRC with no violations.
- **Labels:** the board name ("Function Board Template"), version (v0.1), and license text on the top silkscreen, and a filled-in title block.
- **Logos:** the MOSAIC and open source hardware logos on the top silkscreen near the card edge, and above the title block on the schematic. On the board they are footprints (`MOSAIC_logo_8mm`, `OSHW_logo_9mm`) in the project's footprint library, so you can move them.
- **Font:** the board name and "MOSAIC" use Noto Sans ExtraBold. The font is embedded in the board file, so it looks the same on any computer.

## How to use it

1. Copy this whole folder somewhere outside this repository.
2. Open `MOSAIC_function_board_template.kicad_pro` in KiCad 10 or later, then use **File > Save As** in the project manager to give the project your board's name. KiCad renames the schematic, board, and design rules files to match. Do not rename them by hand.
3. In the schematic, delete the no-connect flag (X) on a pin before you wire to it. The notes on the sheet show which processor pin each function board pin reaches in slot 0 and slot 1.
4. Change the title block and the silkscreen name and version to your own. The version must match on the board, in the files, and in your change log (rule R5).
5. Lay out the board inside the outline. Do not move J1, the outline, or the mounting pads.
6. Run ERC and DRC and fix or explain every violation (rule R2). Refill the zones (press **B**) before you run DRC.
7. Put the Gerber files, `bom.csv`, and `positions.csv` in a `production` folder (rule R4), and order the board **0.80 mm thick**.

## Signals to know about

- **VCC** is the Main Board's raw supply from the battery or USB, about 3.7 to 5 V. Never connect it to a processor pin (rule E2). Use **3.3V** for logic.
- **F0 to F7** are the function board GPIO names from the MicroMod standard. They are not the processor's G pins: F0 reaches D0 in slot 0, and F3 reaches G0. See the table on the schematic.
- **EEPROM_A0** is tied to GND in slot 0 and to 3.3 V in slot 1, so an EEPROM on the board answers at a different I2C address in each slot.

The rules referred to here are in the [MOSAIC Design Document](https://github.com/MOSAIC-Satellite/design-spec).
