# Sequoia rev-A — Enclosure Release Report

## 1. Summary
Fanless Mini-ITX case: TopHeatsink (6063 extrusion + CNC), BaseTray (1.2 mm SECC),
RearPanel, IOShield, FrontPanel, CableExitPlate (5052 / 301 stainless), ButtonCap,
LightPipes and AntennaPlugs. Overall 186.0 x 175.0 x 72.15 mm.

## 2. Gates
All enclosure gates in docs/enclosure/gates.md pass; 11/11 geometric fit checks
against the real build/3d/Sequoia.step pass with 0 NOT VERIFIED connectors.

## 3. Fit check
See build/enclosure/fit-check.txt for hashes, envelope, openings, web, pedestals,
latches, PCB cavity and cable exit results.

## 4. Deviations / YAML requests
See docs/enclosure/deviations.md and yaml-change-request.md.

## 5. Thermal
See docs/enclosure/thermal.md (25.5–42.1 W inside box, G=1.3 W/K, T11 validates).

## 6. Package
`build/release/Sequoia-rev-A-enclosure.zip` with step/, stl/, drawings/, bom/,
labels/, source/ and docs/; SHA-256 printed by `make release`.
