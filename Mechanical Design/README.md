# Sequoia — Mechanical Design

Sequoia rev-A: LattePanda Mu Mini-ITX carrier and fanless enclosure. This folder holds the mechanical design: the FreeCAD enclosure model with STEP and STL exports, drawings, labels, a mechanical BOM and the board-to-enclosure fit check. The board is in [Electrical Design](../Electrical%20Design/). [Back to overview](../README.md).

![Sequoia enclosure, 3D view](images/Sequoia-enclosure.png)

## Enclosure

|  |  |
|---|---|
| Overall size | 186.0 x 175.0 x 72.15 mm (X x Y x Z incl. fins, without feet) |
| Parts | antenna-plug, base-tray, button-cap, cable-exit-plate, front-panel, io-shield, light-pipe, rear-panel, top-heatsink |
| Model | Sequoia-Enclosure-FULL.FCStd, Sequoia-Enclosure.FCStd |

## Mechanical bill of materials

| Part | Qty | Description |
|---|---|---|
| top-heatsink | 1 | 6063-T5 extrusion + CNC |
| base-tray | 1 | SECC 1.2 mm |
| rear-panel | 1 | 5052-H32 1.5 mm |
| io-shield | 1 | Stainless 1.4301 0.5 mm |
| front-panel | 1 | 5052-H32 1.5 mm |
| cable-exit-plate | 1 | 5052-H32 1.5 mm |
| button-cap | 1 | PC |
| light-pipe | 3 | PC optical |
| antenna-plug | 6 | ABS |
| gap-pad | 4 | Soft thermal pad 1.5 mm >=3 W/mK |
| screw-M3x6 | 22 | Stainless A2 |
| screw-6-32x50 | 4 | Stainless A2 |
| feet-rubber | 4 | 3M SJ5302 |
| emi-gasket | 1 set | Fabric-over-foam 5x3 mm |
| grommet-16mm | 3 | Split rubber grommet |

The full list is in [`Sequoia-mech-bom.csv`](Sequoia-mech-bom.csv).

## Board-to-enclosure fit check

11 of 11 checks pass. Results are published as reported; details and measured values are in [`fit-check.txt`](fit-check.txt).

| # | Check | Result |
|---|---|---|
| 01 | Envelope X matches YAML | PASS |
| 02 | Envelope Y matches YAML | PASS |
| 03 | Envelope Z matches YAML | PASS |
| 04 | All manufactured parts present | PASS |
| 05 | Real PCB STEP imported | PASS |
| 06 | IOShield openings match rear_io and webs >= 1.2 | PASS |
| 07 | FrontPanel openings and 6 antenna holes | PASS |
| 08 | ITX mounting holes and standoffs align | PASS |
| 09 | Pedestals within heat-source footprints / latches clear | PASS |
| 10 | No case/PCB solid interference | PASS |
| 11 | Cable exit window and PCB cavity fit | PASS |

## Folder guide

| Path | Contents |
|---|---|
| `*.FCStd` | FreeCAD parametric enclosure model |
| `*.step` | Part and assembly STEP models |
| `*.stl` | Part STL meshes |
| `*mech-bom.csv` | Mechanical bill of materials |
| `drawings/` | 2D drawings of each part and the assembly (PDF) |
| `labels/` | Label and legend artwork (PDF/SVG) |
| `reference/` | The board's STEP model the enclosure was fitted against |
| `fit-check.txt` | Board-to-enclosure fit check results and assumptions |
| `images/` | Images used by this README |
| `interface.yaml` | Electrical-to-mechanical interface contract (identical to the copy in the electrical folder) |

## Drawings

- [`Sequoia-assembly-instructions.pdf`](drawings/Sequoia-assembly-instructions.pdf)
- [`antenna-plug.pdf`](drawings/antenna-plug.pdf)
- [`base-tray.pdf`](drawings/base-tray.pdf)
- [`button-cap.pdf`](drawings/button-cap.pdf)
- [`cable-exit-plate.pdf`](drawings/cable-exit-plate.pdf)
- [`front-panel.pdf`](drawings/front-panel.pdf)
- [`io-shield.pdf`](drawings/io-shield.pdf)
- [`light-pipe.pdf`](drawings/light-pipe.pdf)
- [`rear-panel.pdf`](drawings/rear-panel.pdf)
- [`top-heatsink.pdf`](drawings/top-heatsink.pdf)

## Using this as a starting point

This is a complete reference design. To build your own product from it:

1. Open the `.FCStd` model in FreeCAD, or start from the STEP files in any CAD tool.
2. Change the enclosure to match your board: outline, openings and mounting positions.
3. Replace `reference/*.step` with your own board's STEP export from Electrical Design/3d/ and check the board against the enclosure for interference.
4. Keep `interface.yaml` identical in both folders; it is the contract between them.

The design files are native KiCad and FreeCAD projects, so they can be edited directly. The scripts that generated them are not part of this repository. Re-verify everything before you order boards or tooling.

## Changelog

### rev-A

- Initial release: schematic, routed PCB, fabrication and assembly outputs, and enclosure model.

## License

Copyright 2026 Soccentric. This source describes Open Hardware and is licensed under the CERN-OHL-P v2 (permissive). You may use, modify and distribute it, including commercially, provided the license text and notices are kept. See [LICENSE](../LICENSE) for the full text.
