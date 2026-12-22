# MOSAIC Template Files

Blank KiCad templates for making your own MOSAIC boards.

Each folder holds a KiCad project for one kind of MOSAIC board, with nothing on it but what every board of that kind must have: the right outline, size, connectors, and mounting holes. Start from a template and add your own circuit, and your board will fit the MOSAIC stack, frame, and slots.

> **Status:** the core board and function board templates are ready. The processor board template is still being made; its folder describes what it will contain.

| Folder | Kind of board | What the template gives you |
| :----- | :------------ | :-------------------------- |
| [`core-boards`](core-boards) | Core boards: the 89 × 89 mm boards that stack in the frame, such as the Main Board and Power Board | The shared core board outline (cut north-west corner, three rounded corners, cable channel notches), four plated, grounded M3 mounting holes, the cut-corner stripe, and the stacking headers already placed: header 1 (one 2 × 20, assembled by JLCPCB) and header 2 (two 2 × 10, soldered by hand), with every pin labelled |
| [`function-boards`](function-boards) | Function boards: 65 × 38 mm MicroMod function modules that add one feature, such as a radio or sensor | The function board outline at 0.80 mm thick, the M.2 edge connector with MicroMod function board pin names, the M2.5 mounting notches, power and ground already wired, and design rules for the card edge |
| [`processor-boards`](processor-boards) | Processor boards: 22 × 22 mm MicroMod processor modules that hold the satellite's microcontroller | The processor board outline, the M.2 edge connector with MicroMod processor pin names, and the M2.5 mounting hole |

## How to use a template

1. Install [KiCad](https://www.kicad.org/) (free). All MOSAIC boards are designed in KiCad.
2. Download this repository, or click **Code > Download ZIP**.
3. Copy the folder for the kind of board you want to make, and rename it for your board.
4. Open the project in KiCad 10 or later, and rename it: **File > Save As** in the project manager.
5. Add your circuit to the schematic, then place and route it on the board. Do not move the outline, headers, edge connector, or mounting holes: they are what make the board fit MOSAIC.
6. Before you order boards, check your design against the rules in the [MOSAIC Design Document](https://github.com/MOSAIC-Satellite/design-spec). In particular:
   - Function boards and processor boards must be ordered **0.80 mm thick**. Most manufacturers default to 1.6 mm, which does not fit the M.2 slot.
   - Core boards are ordered 1.6 mm thick.
   - Run KiCad's electrical rules check (ERC) and design rules check (DRC), and fix or explain every error.
   - Put the Gerber, BOM, and component position files in a `production` folder.

The exact dimensions and pin assignments every template follows are in the MOSAIC Design Document and its data files, in the [design-spec](https://github.com/MOSAIC-Satellite/design-spec) repository. If a template and the Design Document disagree, the Design Document is correct: please open an issue.

## Related repositories

- [design-spec](https://github.com/MOSAIC-Satellite/design-spec): the MOSAIC Design Document, stacking header pinout, and processor compatibility table
- [function_boards](https://github.com/MOSAIC-Satellite/function_boards) and [memory_modules](https://github.com/MOSAIC-Satellite/memory_modules): finished MOSAIC modules you can build or learn from
- [mosaicsat.org](https://www.mosaicsat.org): MOSAIC documentation

## License

The templates are released under the CERN Open Hardware Licence Version 2 - Weakly Reciprocal (CERN-OHL-W v2). See [LICENSE.txt](LICENSE.txt).
