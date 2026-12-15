# Sequoia rev-A — Test Specification

| Test | Limit / acceptance |
|---|---|
| T1 | 10.8/12/24/28 V input, reverse polarity, OV 30.5 V, ILIM 9.5 A, shed at 95 W/ALERT 100 W | pass |
| T2 | All rails in spec; G3-off <=0.5 W; S5 WoL <=2 W | pass |
| T3/T3b | BIOS POST console `ttyS0`; boot NVMe, USB, PXE each LAN; eMMC recovery | pass |
| T4 | 4x 2.5GbE iperf3 >=2.35 Gb/s simultaneously; LAN1–4 = eth0–3 by path | pass |
| T5 | NVMe Gen3 x2 >=1.6 GB/s; USB3 >=900 MB/s both rear A; USB-C 480 Mb/s | pass |
| T6 | HDMI 4K60 + DP 4K60 + eDP panel/backlight | pass |
| T7 | COM1–4 loopbacks; pin-9 truth table RI/5 V/12 V; drawer kick/sense/surge | pass |
| T8 | CAN-FD 2 Mb/s gs_usb + termination; BMC watchdog/LEDs/REC | pass |
| T9 | Audio line-out/mic/front header/speakers 2x10 W; mute during drawer | pass |
| T10 | FULL Wi-Fi/BT + 5G SIM1/SIM2 | pass |
| T11 | Thermal chamber 40 °C N100 / 35 °C N305; no throttling for 2 h | pass |
| T12 | BIOS recovery SOIC-8 clip on sample | pass |
| T13 | DI 24 V threshold/isolation; DO 0.5 A relay coil | pass |
| T14 | TPM: PTT default; SLB9672 FIT with PTT off | pass |
| T15 | Board-ID EEPROM read-back | pass |
| T16 | BMC DFU/SWD/flash/FT ch D BOOT0/NRST | pass |
| T17 | USB2 front/touch/powered/USB-C 480 Mb/s | pass |
| T18 | WoL from S5 each LAN; no wake G3 | pass |
| T19 | Sequencing scope PG/EN/PERST#; per-net back-drive | pass |
| T20 | Service port with Mu off/on; back-power <1 mA | pass |
| T21 | Intel DCI over upper rear USB-A (BIOS option) | pass |
