# Sequoia rev-A Enclosure — Requirements

| ID | Requirement | Acceptance | Verification |
|---|---|---|---|
| REQ-001 | Envelope 186.0 x 175.0 x 72.15 mm | matches YAML case.envelope | fit-check 1–3 |
| REQ-002 | TopHeatsink 6063 extrusion fins along Y, 5 mm side walls | 16 mm fins, 2 mm thick, 7 mm pitch | fit-check 4 |
| REQ-003 | BaseTray 1.2 mm SECC with four #6-32 ITX standoffs | 6.35 mm standoff | fit-check 8 |
| REQ-004 | RearPanel 1.5 mm with standard 158.75 x 44.45 window only | matches YAML | fit-check 6 |
| REQ-005 | IOShield 0.5 mm with one opening per rear_io, webs >= 1.2 | body + 0.30 per side | fit-check 6 |
| REQ-006 | FrontPanel openings and six antenna holes | YAML front_edge/antennas | fit-check 7 |
| REQ-007 | CableExitPlate 1.5 mm on left wall with grommet holes | YAML cable_exit | fit-check 11 |
| REQ-008 | Thermal pedestals Mu/NVMe/i226/5G with pads | 5–60 % compression | fit-check 9, thermal.md |
| REQ-009 | Module latch envelopes clear with top off | no pedestal over latches | fit-check 9 |
| REQ-010 | Fit check against real Sequoia.step, 0 NOT VERIFIED connectors | 11/11 pass | fit-check.txt |
| REQ-011 | Labels 1:1 SVG/PDF including rating and DC-only warning | files in labels/ | check_outputs |
| REQ-012 | Thermal rating 0..+40 °C N100 / 0..+35 °C N305, hot-surface mark | thermal.md | docs review |
| REQ-013 | Drawings PDF per manufactured part + assembly instructions | files in drawings/ | check_outputs |
| REQ-014 | Mechanical BOM with purchased parts and finishes | Sequoia-mech-bom.csv | check_outputs |
