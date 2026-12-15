# Sequoia rev-A — Programming and Recovery

- **BIOS**: update with DFRobot tool; recovery by SOIC-8 clip on the module BIOS flash with module removed from the socket.
- **OS**: install to NVMe or module eMMC via USB boot or PXE (i226 PXE).
- **BMC**: flash by SWD on J_SWD (Tag-Connect TC2030) at the CM; USB DFU through the Mu USB hub; BOOT0/NRST controllable from FT4232H ch D via open-drain FETs.
- **Service console**: J_SVC USB-C → FT4232H ch A = Mu UART0 (`ttyS0`); ch B = BMC USART2.
- **Board ID**: 24AA02E48 EEPROM on i2c-0; program product, revision, serial at test.
- **i226 NVM**: Winbond W25Q16 images programmed at CM with MAC block assigned per LAN1–LAN4 path.
