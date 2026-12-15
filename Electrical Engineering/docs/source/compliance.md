# Sequoia rev-A — Compliance and Protection

| Area | Requirement | Implementation |
|---|---|---|
| Safety | IEC/UL 62368-1, LPS/PS2 external 100 W adapter | DC input from LPS adapter; LM5069 9.5 A current limit; 100 W INA238 ALERT load shed |
| Surge/ESD | IEC 61000-4-2 ±8 kV contact / ±15 kV air; input surge | SMBJ33A on VIN; ESD arrays on every external USB/HDMI/DP/COM/service pin; drawer TVS array |
| EMC | CISPR 32 / EN 55032 Class B, FCC Part 15 B | shielded connectors bonded to GND_CHASSIS, IOShield and gasketed enclosure |
| Environment | RoHS 3, REACH, WEEE, ErP | lead-free ENIG, halogen-free FR4; standby budget in EE §6.2 |
| Label | DC only: 12–24 V DC, 100 W max, 24 V AC not supported; 0..+40 °C (N100) / 0..+35 °C (N305); hot-surface symbol | rating label SVG/PDF in build/enclosure/labels |
| Protection checklist | TVS_IN, LM74700 reverse, LM5069 OV/UV/ILIM, bulk capacitors, current-limited VBUS/COM pin-9/backlight/powered-USB, GND_CHASSIS ↔ GND 0 Ω option | as built in design.py |
