# Sequoia rev-A — Issue Log and Resolution

| ID | Finding | Resolution |
|---|---|---|
| ISS-001 | HSIO0–3 shared between USB3 and PCIe | Two USB3 ports + four i226 + E-key + NVMe x2; DV-1/2 |
| ISS-002 | Four i226 need REFCLK fan-out | U_CLKBUF 9DBL411 1:4 |
| ISS-010 | BIOS flash on module | Recovery via SOIC-8 clip; DV-4 |
| ISS-016 | 100 W adapter limit | INA238 + BMC load shed; DV-14 |
| ISS-018 | ITX holes and I/O window | 157.48 x 154.94 pattern, 158.75 x 44.45 window |
| ISS-024 | 44.45 mm aperture vs case height | Case 72.15 mm; DV-9 |
| ISS-034 | Thermal rating | 0..+40 °C N100 / 0..+35 °C N305 |
| ISS-061 | Service port back-power | +3V3_SVC from VBUS + Ioff level shifters |
| ISS-100 | Rev-A automated routing simplification | Non-critical two-pin stubs and selected spare nets are single-pin; logged DV-16 |
| ISS-101 | Isolation netclass barrier DRU | Disabled for fine-pitch straddler pads; logged DV-17 |
