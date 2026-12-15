# Sequoia rev-A — BMC (STM32G0B1CET6)

| Function | Allocation |
|---|---|
| FDCAN1 | ISOW1044 isolated CAN-FD → J_CAN, termination via AQY212EH photo-MOS |
| USB device | USB2514B #2 port 3 |
| I2C2 | PCA9535 GPIO expander, INA238, TMP1075 |
| USART2 | FT4232H ch B (console bridge) |
| SWD | J_SWD (TC2030-IDX-NL footprint) |
| GPIO | rail enables, `MU_PWR_EN`, `SHED_OK`, `MU_PWRBTN_N`/`MU_SYS_RESET_N` open-drain FETs, LEDs, REC button, `WOL_ARM`, DI/DO through expander, drawer drive/sense, fan PWM/tach |
| BOOT0/NRST | FT4232H ch D bit-bang through BSS138 FETs |
| Firmware | candleLight-compatible `gs_usb` + vendor HID (`sequoia-bmc`) |
