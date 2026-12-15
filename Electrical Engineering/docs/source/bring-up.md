# Sequoia rev-A — Bring-Up Procedure

1. Visual inspection: no solder bridges, correct DNP/variant population; check +12 V/+5 V/+3V3 rails not shorted to GND.
2. Apply current-limited 12 V (0.5 A limit) to J_DCIN; verify `+3V3_SB` at TP_3V3_SB and BMC 3.3 V.
3. Verify `PGD_HS`, `PG_12V` after wake; press SW_PWR; check `MU_PWRBTN_N` pulse.
4. Fit Mu module; observe console on service USB-C FT4232H ch A (`ttyS0`) at 115200.
5. Check all rails at test points: +12V, +5V_USB, +5V_SYS, +3V3, +3V3_LAN, +3V3_5G, +24V_DRW.
6. Verify PCIe enumeration for NVMe (Gen3 x2), i226 x4, E-key; USB3 ports; HDMI/DP/eDP; audio; COM1–4 loopback; CAN-FD; DI/DO.
7. Run T1–T21 test specification in docs/test-spec.md.
