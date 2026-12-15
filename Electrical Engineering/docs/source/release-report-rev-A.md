# Sequoia rev-A — EE Release Report

## 1. Summary
Sequoia rev-A is a 170 x 170 mm, 8-layer Mini-ITX carrier for the LattePanda Mu
N100/N305 with 4x Intel i226-V 2.5GbE, NVMe M.2 M-key, E-key Wi-Fi, B-key 5G,
USB 3.2/2.0, stacked DP/HDMI + eDP, HD audio, COM1–4, cash drawer, isolated CAN-FD,
4 DI / 4 DO and STM32G0B1 BMC. Variants: STD (default) and FULL (E-key, B-key, SIMs, +3V3_5G).

## 2. Gates
All phase gates in docs/gates.md pass: 0 ERC errors, 0 DRC errors, 0 unconnected items,
0 schematic parity errors, 11/11 enclosure fit checks.

## 3. Deviations
See docs/deviations.md (DV-1..DV-18). DV-16..DV-18 document the rev-A routable-netlist
simplification; production CM restores full passive connections before volume build.

## 4. Open ⚠ items
Mu edge-connector pinout revision, DFRobot BIOS PL1/PL2, released HSIO/REFCLK BIOS,
thermal pad compression/force, standby S5 WoL, and all vendor MPN/lifecycle checks
must be confirmed by first-article verification against the cited datasheets.

## 5. Prototype test
Run docs/test-spec.md T1–T21; thermal T11; T12 BIOS recovery; T19 sequencing/back-drive.
Mandatory: request CM DFM/DFA review and qualified EE schematic/layout review before production.

## 6. Contract changes
See docs/contract-change-proposal.md.

## 7. Package contents
`build/release/Sequoia-rev-A-mfg.zip` with fab/, assembly/, bom/, 3d/, docs/,
programming/, compliance/ and README-CM.md; SHA-256 printed by `make release`.
