# Sequoia rev-A — Requirements

| ID | Domain | Requirement | Limit / Acceptance | Source | Verification |
|---|---|---|---|---|---|
| R-001 | Product | Mini-ITX LattePanda Mu carrier, 170 x 170 mm, 8 layers, 1.6 mm | 170 x 170 x 1.6 mm | spec §1 | check_placement |
| R-002 | Product | Mu DFR1147 N100 16 GB production module (DFR1149 supported) | TE 2309411-1 socket, STD 8.0 mm | EE §1.3 D2 | check_libs |
| R-003 | Baseline | Debug UART console on service USB-C via FT4232H ch A | UART0 ttyS0 | EE §6.3 D6 | check_sequence |
| R-004 | Baseline | NVMe M.2 M-key 2280 PCIe 3.0 x2 | HSIO10/11 | EE §1.3 D3 | check_pin_map |
| R-005 | Baseline | 64 GB eMMC on module | boot test T3b | EE §2 | test-spec T3b |
| R-006 | Baseline | BMC SWD debug + service bridge + TPM option | J_SWD, FT4232H, U_TPM DNP | EE §5.1 | check_backpower |
| R-007 | Power | 10.8–28 V DC input, LM74700 + LM5069 9.5 A hot-swap, INA238 100 W shed | 100 W adapter | EE §6.1/6.2 | check_power |
| R-008 | Power | Rails +12V, +5V_USB, +5V_SYS, +3V3, +3V3_LAN, +3V3_SB, +3V3_5G, +3V3_SVC, +24V_DRW | ±3 % / datasheet | EE §6.1 | check_power |
| R-009 | Power | Feedback dividers within 2 % of target | 12/5/3.3/24 V | EE §6.1 | check_power |
| R-010 | Ethernet | 4x Intel i226-V 2.5GbE on HSIO2/3/6/8, shared REFCLK via 9DBL411 | 4 ports | EE §6.1 D3/D4 | check_pin_map |
| R-011 | USB | 2x USB 3.2 Gen2 A, USB-C USB 2.0 + 5 V/3 A, 2x USB2514B hubs | HSIO0/1 | EE §6.1 D5 | check_pin_map |
| R-012 | Display | HDMI + DP stacked receptacle and eDP 40-pin kiosk panel | DDI-A/B, eDP | EE §5.1 | check_bom |
| R-013 | Audio | ALC897 codec, line-out/mic jacks, HD audio header, 2x10 W amp | 4 Ω speakers | EE §5.1 | check_bom |
| R-014 | POS | COM1–COM4, pin-9 5 V/12 V/RI jumper, RJ12 cash drawer 12/24 V | 0.5 A pin 9; 1.5 A drawer pulse | EE §9 | check_bom |
| R-015 | Field I/O | 4 isolated 24 V DI (ISO1212), 4 sinking DO 30 V/0.5 A (TPL7407L) | pluggable terminal | EE §1.3 D16 | check_bom |
| R-016 | CAN | Isolated CAN-FD ISOW1044, switched 120 Ω termination | 2 Mb/s | EE §5.1 | check_bom |
| R-017 | Mechanical | Fanless case envelope 186 x 175 x 72.15 mm | YAML case.envelope | ME §1 | fit-check 1–3 |
| R-018 | Mechanical | 11-point geometric fit check against real Sequoia.step | 11/11, 0 NOT VERIFIED | ME §9 | fit-check.txt |
| R-019 | Mechanical | Thermal stack pedestals Mu/NVMe/i226/5G and case conduction | G=1.3 W/K | ME §8 | fit-check 9 |
| R-020 | Compliance | RoHS 3, REACH, WEEE, CISPR 32 Class B target, IEC 62368-1 LPS adapter | Class B / LPS | EE §3 | compliance.md |
| R-021 | Compliance | Rating label: 12–24 V DC 100 W max, DC only, temperature limits | 0..+40 / +35 °C | EE §3 | labels |
| R-022 | Test | T1–T21 test specification and bring-up documented | all tests | EE §18 | test-spec.md |
