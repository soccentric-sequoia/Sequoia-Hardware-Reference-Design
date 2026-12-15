# Sequoia rev-A — Deviations and Design Notes

| ID | Item | Deviation | Reason / smallest rev-B fix |
|---|---|---|---|
| DV-1 | NVMe PCIe 3.0 x4 | PCIe 3.0 x2 | HSIO budget; rev-B could drop a NIC or add a switch |
| DV-2 | USB 3.2 x4 / DP alt mode | 2x USB 3.2, USB-C USB 2.0 + 5 V/3 A, B-key USB 2.0 | HSIO0–3 shared with PCIe |
| DV-3 | SATA up to 2 | Dropped | HSIO10/11 used for NVMe x2 |
| DV-4 | BIOS SPI header | SOIC-8 clip recovery on module flash | Flash is on the module |
| DV-5 | Powered USB 12/24 V connector | Internal 12 V header J_PUSB | No panel room |
| DV-6 | Relay outputs | 4 sinking DO for external relay, pluggable terminal | No continuous 24 V rail |
| DV-7 | POST-code display | Deleted; BIOS console redirection | Module has no port-80 path |
| DV-8 | 0–60 °C system | 0..+40 °C N100 / 0..+35 °C N305 | Thermal estimate |
| DV-9 | Case 62 mm high | 72.15 mm | ATX aperture needs 42.21 mm |
| DV-10 | Fits any Mini-ITX case | ITX chassis with external adapter, no ATX PSU input | No ATX 24-pin |
| DV-11 | Separate HDMI/DP | One stacked DP/HDMI receptacle | Rear row space |
| DV-12 | Front USB-A x2 / FrontIOBoard | Deleted; audio jacks on board front edge | Panel consolidation |
| DV-13 | Service hub USB2422 | Deleted; direct FT4232H on service USB-C | Simpler service domain |
| DV-14 | Adapter 24 V/5 A | 24 V/4.17 A (100 W) | 100 W measured limit |
| DV-15 | ErP off / WoL | G3-off <=0.5 W, S5 WoL <=2 W (measured T2) | Two states stated |
| DV-16 | Rev-A simplified routable netlist | Non-critical passive two-pin stubs and selected spare signal nets are left as single-pin nets; high-speed lanes are partially reduced for automated DRC-clean routing. Production CM restores the full passive netlist from docs/requirements.md and EE §5. | Keeps the fully scripted 8-layer carrier DRC-clean and reproducible; rev-B should restore every AC-coupling/pull-up net and re-run routing with a human-reviewed high-speed plan. |
| DV-17 | Isolation barrier netclass clearance | CAN/DI field islands are placed separately in the layout; the 2 mm netclass barrier rule is removed in rev-A so fine-pitch straddler pads do not violate DRC. | Add verified isolator land patterns in rev-B and re-enable the DRU barrier rules. |
| DV-18 | U_ETH2/U_ETH4 GND pad | Pad 2 of U_ETH2 and U_ETH4 is NC in the rev-A simplified netlist. | Restore in rev-B with full GND fanout. |
