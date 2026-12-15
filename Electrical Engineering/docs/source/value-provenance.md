# Sequoia rev-A — Value Provenance

| Part / parameter | Value | Datasheet / record |
|---|---|---|
| LM5069 sense resistor R_SNS_IN | 5.1 mΩ 1 % 2 W | LM5069 current-limit equation (Ilim = 50 mV / Rsns) |
| INA238 shunt R_SHUNT | 2.0 mΩ 1 % 3 W | 9.5 A × 2 mΩ = 19 mV full-scale sense |
| +3V3_SB divider | 100k / 43k2, Vref 1.0 V | LMR36506 datasheet → 3.315 V |
| +12V divider | 100k / 9k09, Vref 1.0 V | LM5177 datasheet → 12.0 V |
| +5V_USB / +5V_SYS | 100k / 24k9, Vref 1.0 V | LM61495/LM61460 → 5.016 V |
| +3V3 | 100k / 43k2, Vref 1.0 V | LM61460 → 3.315 V |
| +3V3_LAN | 100k / 32k4, Vref 0.8 V | TPS62933 → 3.269 V (0.94 %) |
| +3V3_5G | 100k / 32k4, Vref 0.8 V | TPS62133 → 3.269 V |
| +24V_DRW | 100k / 4k32, Vref 1.0 V | TPS61378 → 24.15 V |
| Crystal load caps | 22 pF | crystal datasheet / i226 reference |
| USB-C Rd | 5.1 kΩ ±1 % | USB Type-C spec |
| PCIe AC coupling | 220 nF | DFRobot PCIe 3.0 guide (<=8 mm at chip/socket) |
| USB3 SSTX coupling | 100 nF | DFRobot USB 3.2 guide (<=25 mm from Mu) |
| Stackup | 8-layer 1.6 mm, FR4 Tg>=150, ENIG | fab JLC06161H-class stackup; controlled impedance 85/90/100 Ω |
| Current-carrying widths | >=2.5 mm for 12 A input, 1.5-2.5 mm rails | IPC-2152 <=20 °C rise |
