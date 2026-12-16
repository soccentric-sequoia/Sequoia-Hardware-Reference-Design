# Sequoia rev-A

Product: Sequoia  
Revision: A

## Board

- Size: 170.0 x 170.0 mm, 8 layers, 1.6 mm
- Corner radius: n/a mm
- Max component height: n/a mm top, 2.5 mm bottom
- Mounting holes: 9
- Edge connectors: 0
- LEDs: 0

## Design

- Parts: 448 (ALL, DNP, FULL variants)
- Nets: 532

## Schematic sheets

| # | Sheet | Content |
|---|---|---|
| 8.1 | Power_In | 12-24 V DC input, ideal diode, hot-swap, INA238 and +3V3_SB (22 parts) |
| 8.2 | Power_Rails | +12V, +5V_USB, +5V_SYS, +3V3, +3V3_LAN, +3V3_5G and +24V_DRW (74 parts) |
| 8.3 | Sequencing | Power-good chain, PERST#, BMC control and shed logic (41 parts) |
| 8.4 | Module | LattePanda Mu SO-DIMM socket, board-ID EEPROM and SMBus (7 parts) |
| 8.5 | Storage_M2 | M.2 M-key NVMe, E-key Wi-Fi, B-key 5G and nano-SIMs (21 parts) |
| 8.6 | Ethernet | Four Intel i226-V 2.5GbE controllers, clock buffer and magjacks (36 parts) |
| 8.7 | USB | USB 3.2 A, USB-C, USB 2.0 hubs, VBUS switches and headers (54 parts) |
| 8.8 | Display | Stacked DP/HDMI, eDP panel, backlight and panel power (25 parts) |
| 8.9 | Audio | ALC897 codec, front audio header, jacks and 2x10 W amplifier (12 parts) |
| 8.10 | Serial_POS | COM1-4, pin-9 power select, cash drawer and GPIO (30 parts) |
| 8.11 | BMC_CAN_GPIO | STM32G0B1 BMC, isolated CAN-FD, DI/DO and front panel (27 parts) |
| 8.12 | Service | Service USB-C, FT4232H bridge, level shifters, SWD and TPM (25 parts) |
| 8.13 | Front_Panel | Front-panel header, buttons, LEDs, fan and battery (74 parts) |
