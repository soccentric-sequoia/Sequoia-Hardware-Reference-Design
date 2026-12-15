# Sequoia rev-A — Power Sequencing

1. VIN valid (10.8–28 V, OV cut 30.5 V): LM5069 PGD → `VIN_PROT`.
2. LMR36506 `+3V3_SB` up; BMC released from reset.
3. Wake event: power button, front-panel header, AC-restore flag or WoL.
4. BMC asserts `MU_PWR_EN`; LM5177 `+12V` up (`PG_12V`).
5. After Mu standby-ready time BMC pulses `MU_PWRBTN_N` 100 ms.
6. Mu raises `SLP_S3_N`; carrier S0 rails enable (`+5V_SYS`, `+5V_USB`, `+3V3`, `+3V3_LAN`).
7. `CARRIER_PG` from four PGs; TPS3808 adds 100 ms → `CARRIER_PG_D`.
8. `PERST# = PLT_RST# AND CARRIER_PG_D` to NVMe/E-key/i226.
9. BMC enables shed-able loads when input power <95 W and INA238 ALERT clear.
States: G3-off ≤0.5 W; S5 with WoL ≤2 W; S0 full load with 100 W shed.
