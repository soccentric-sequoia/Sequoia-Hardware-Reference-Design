# Sequoia-Hardware-Reference-Design

LattePanda Mu Mini-ITX carrier board and fanless enclosure, revision A.

This repository holds the KiCad electrical design, the FreeCAD enclosure and the files made from them: fabrication outputs, bills of materials, drawings and check reports. It is for hardware engineers who want to review, change or build the design. It contains no software.

![Sequoia board](Electrical%20Design/images/Sequoia-pcb.png)

## Features

- LattePanda Mu module socket; 12-24 V DC input
- 4x 2.5 Gigabit Ethernet (i226-V), USB 3.2 and USB-C, DisplayPort, HDMI, eDP, audio
- M.2 M-key NVMe (PCIe 3.0 x2)
- 4 serial ports, isolated CAN FD, 4 digital inputs, 4 digital outputs, cash-drawer output
- STM32G0B1 board management controller, service USB-C port (FT4232H), TPM
- Two build variants: `STD`, and `FULL`, which adds M.2 E-key Wi-Fi, M.2 B-key 5G with 2 SIMs

## Status

Revision A is a reference design. No built board, bring-up, first-article inspection or certification is recorded in this repository.

Known gaps:

- **Clean tool reports only.** ERC and DRC report no violations and no unconnected items. That does not show that a built board works.
- **Open values.** 58 values in `interface.yaml` carry a warning sign because they still need to be confirmed.
- **Reports list errors only.** ERC and DRC warnings are not included.

## Design data

| Item | Value |
|---|---|
| Board | 8-layer, 170 x 170 mm, 1.6 mm thick |
| Schematic | 13 sheets, 448 parts, 532 nets |
| BOM `STD`, lines / placed parts | 254 / 435 |
| BOM `FULL`, lines / placed parts | 262 / 446 |
| ERC | 0 violations |
| DRC | 0 violations, 0 unconnected items |
| Enclosure | 186.0 x 175.0 x 72.15 mm with fins |
| Fit check | 11 of 11 checks pass |
| Design ambient range | 0 to +40 C with the N100 module, 0 to +35 C with the N305 (not tested) |

The ERC and DRC reports were made with KiCad 10.0.8 on 2026-12-16.

## Requirements

- KiCad 10 for the schematic and board; older versions cannot open these files
- FreeCAD for the enclosure. The models were saved with a 26.3 development build, so an older release may not open them correctly
- Any STEP, STL or PDF viewer if you only want to look

## Quick start

```bash
git clone https://github.com/soccentric-sequoia/Sequoia-Hardware-Reference-Design.git
cd Sequoia-Hardware-Reference-Design
```

Then open these files:

| To see | Open |
|---|---|
| Schematic and board | [`kicad/Sequoia.kicad_pro`](Electrical%20Design/kicad/Sequoia.kicad_pro) in KiCad |
| Schematic without KiCad | [`docs/schematic.pdf`](Electrical%20Design/docs/schematic.pdf) |
| Enclosure | [`Sequoia-Enclosure.FCStd`](Mechanical%20Design/Sequoia-Enclosure.FCStd) in FreeCAD |
| Enclosure, `FULL` variant | [`Sequoia-Enclosure-FULL.FCStd`](Mechanical%20Design/Sequoia-Enclosure-FULL.FCStd) in FreeCAD |
| Board and enclosure together | [`Sequoia-assembly.step`](Mechanical%20Design/Sequoia-assembly.step) |

## Outputs

Paths are inside `Electrical Design/`:

| Output | Path |
|---|---|
| Gerber and drill files | `fab/gerbers/`, `fab/drill/` |
| Other fabrication formats | `fab/Sequoia.ipc2581.xml`, `fab/Sequoia-odb.zip` |
| Electrical test netlist | `fab/Sequoia.ipc356` |
| Pick-and-place, test points | `assembly/pos.csv`, `assembly/testpoints.csv` |
| Bills of materials | `bom/Sequoia-rev-A-bom-STD.csv`, `bom/Sequoia-rev-A-bom-FULL.csv` (also `.xlsx`) |
| Approved vendors | `bom/avl.csv` |
| Fabrication and assembly drawings | `docs/fab-drawing.pdf`, `docs/assembly-top.pdf`, `docs/assembly-bottom.pdf` |
| 3D model and outline | `3d/Sequoia.step`, `3d/Sequoia-outline.dxf` |
| Check reports | `reports/erc.rpt`, `reports/drc.rpt` (also `.json`) |

In `Mechanical Design/`, each enclosure part has a STEP and an STL file. The parts list is `Sequoia-mech-bom.csv`, the drawings are in `drawings/` and the label artwork is in `labels/`.

## Changing the design

The board and the enclosure share one contract, `interface.yaml`, with the outline, holes, connectors and heights. A copy sits in each design folder, and the two must stay identical.

1. Change the schematic or board in KiCad, and run ERC and DRC again.
2. Update both `interface.yaml` copies if anything mechanical moved.
3. Export the board STEP and copy it to `Mechanical Design/reference/`.
4. Update the enclosure and check the fit again.
5. Export the fabrication files, BOMs and drawings again.

The scripts that generated the outputs and ran the fit check are not in this repository.

## Checks

There are no automated tests. The recorded checks are:

- [ERC report](Electrical%20Design/reports/erc.rpt) and [DRC report](Electrical%20Design/reports/drc.rpt)
- [Electrical verification](Electrical%20Design/docs/verification.md): summary of the ERC, DRC and fit-check results
- [Fit check](Mechanical%20Design/fit-check.txt): board against enclosure

## Repository layout

| Path | Contents |
|---|---|
| `Electrical Design/kicad/` | KiCad project, symbol library, pinout and placement data |
| `Electrical Design/fab/`, `assembly/`, `bom/`, `3d/` | Manufacturing outputs |
| `Electrical Design/docs/`, `reports/` | Schematic PDF, drawings, verification notes, ERC and DRC reports |
| `Mechanical Design/` | FreeCAD model, part files, drawings, labels and fit check |
| `docs/` | Overview, getting started, system diagram |

## How it fits

![How Sequoia-Hardware-Reference-Design fits in](docs/diagrams/system.drawio.svg)

It is the carrier and enclosure for the LattePanda board that the Sequoia software targets. No software repository was found to include its files.

## Documentation

- [Electrical design](Electrical%20Design/README.md) and [electrical overview](Electrical%20Design/docs/overview.md)
- [Mechanical design](Mechanical%20Design/README.md)
- [BOM summary](Electrical%20Design/docs/bom-summary.md)
- [mu-pin-usage.md](Electrical%20Design/docs/mu-pin-usage.md): which module pins the board uses
- [Overview](docs/overview.md), [getting started](docs/getting-started.md) and [changelog](CHANGELOG.md)

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Report security problems as described in [SECURITY.md](SECURITY.md).

## License

Dual licensed: CERN-OHL-P-2.0 ([LICENSE](LICENSE)) or a [proprietary license](LICENSE-PROPRIETARY.md). Third-party code keeps its own license.
