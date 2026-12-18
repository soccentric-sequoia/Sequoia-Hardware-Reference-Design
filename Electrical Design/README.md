# Sequoia — Electrical Design

Sequoia rev-A: LattePanda Mu Mini-ITX carrier and fanless enclosure. This folder holds the electrical design: the KiCad project for the 8-layer 170 × 170 mm 1.6 mm thick PCB, with the fabrication, assembly, BOM, 3D and ERC/DRC outputs generated from it. The enclosure is in [Mechanical Design](../Mechanical%20Design/). [Back to overview](../README.md).

![Sequoia PCB, 3D view](images/Sequoia-pcb.png)

## Board

- Size: 170 × 170 mm, 8 layers, 1.6 mm thick
- Max component height: 2.5 mm bottom
- Mounting holes: 9

The design has 448 parts and 532 nets across 13 schematic sheets.

## Schematic sheets

| # | Sheet | Content |
|---|---|---|
| 8.1 | Power_In | 12-24 V DC input, ideal diode, hot-swap, INA238 and +3V3_SB (22 parts) |
| 8.2 | Power_Rails | +12V, +5V_USB, +5V_SYS, +3V3, +3V3_LAN, +3V3_5G and +24V_DRW (74 parts) |
| 8.3 | Sequencing | Power-good chain, PERST#, BMC control and shed logic (41 parts) |
| 8.4 | Module | LattePanda Mu SO-DIMM socket, board-ID EEPROM and SMBus (7 parts) |
| 8.5 | Storage_M2 | M.2 M-key NVMe, E-key Wi-Fi, B-key 5G and nano-SIMs (21 parts) |
| 8.6 | Ethernet | Four Intel i226-V 2.5GbE controllers, clock buffer and magjacks (36 parts) |
| 8.7 | USB | USB 3.2 A, USB-C, USB 2.0 hubs, VBUS switches and headers (54 parts) |
| 8.8 | Display | Stacked DP/HDMI, eDP panel, backlight and panel power (25 parts) |
| 8.9 | Audio | ALC897 codec, front audio header, jacks and 2x10 W amplifier (12 parts) |
| 8.10 | Serial_POS | COM1-4, pin-9 power select, cash drawer and GPIO (30 parts) |
| 8.11 | BMC_CAN_GPIO | STM32G0B1 BMC, isolated CAN-FD, DI/DO and front panel (27 parts) |
| 8.12 | Service | Service USB-C, FT4232H bridge, level shifters, SWD and TPM (25 parts) |
| 8.13 | Front_Panel | Front-panel header, buttons, LEDs, fan and battery (74 parts) |

## Bill of materials

| Variant | Line items | Parts placed | Manufacturers |
|---|---|---|---|
| STD | 254 | 435 | 40 |
| FULL | 262 | 446 | 41 |

CSV and XLSX lists are in [`bom/`](bom/). The same data is in `docs/bom-summary.md`.

## Verification

| Check | Result |
|---|---|
| ERC | 0 violations |
| DRC | 0 violations, 0 unconnected items, 0 schematic parity errors |

Full reports are in [`reports/`](reports/). Results are published as reported.

## Folder guide

| Path | Contents |
|---|---|
| `kicad/` | KiCad project: hierarchical schematic, PCB, symbol and footprint libraries, design rules |
| `fab/` | Fabrication data: Gerbers and drill files, IPC-2581, IPC-D-356 netlist, ODB++ |
| `assembly/` | Pick-and-place and test-point lists |
| `bom/` | Bills of materials per variant (CSV, XLSX) and the approved vendor list |
| `3d/` | 3D model (STEP), board outline (DXF) and renders |
| `reports/` | ERC and DRC reports (JSON and text) |
| `docs/` | Schematic, fabrication and assembly PDFs, plus generated overview, BOM and verification summaries |
| `images/` | Images used by this README |
| `interface.yaml` | Electrical-to-mechanical interface contract (identical to the copy in the mechanical folder) |

## Using this as a starting point

This is a complete reference design. To build your own product from it:

1. Open `kicad/Sequoia.kicad_pro` in KiCad.
2. Change the board outline, connectors and parts for your product, then update the schematic and layout.
3. Re-run ERC and DRC and regenerate the Gerbers, drill files, BOM and pick-and-place.
4. If the outline, mounting holes or connector positions moved, update `interface.yaml` in both folders (Electrical Design and Mechanical Design), then re-run the enclosure fit check.

The design files are native KiCad and FreeCAD projects, so they can be edited directly. The scripts that generated them are not part of this repository. Re-verify everything before you order boards or tooling.

## Changelog

### rev-A

- Initial release: schematic, routed PCB, fabrication and assembly outputs, and enclosure model.

## License

Copyright 2026 Soccentric. This source describes Open Hardware and is licensed under the CERN-OHL-P v2 (permissive). You may use, modify and distribute it, including commercially, provided the license text and notices are kept. See [LICENSE](../LICENSE) for the full text.
