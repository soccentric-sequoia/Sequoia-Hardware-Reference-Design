# Contract Change Proposal — Sequoia rev-A

No org repository contract has been edited. Proposed changes for the owning contracts:

1. `Sequoia-Configuration/board-manifests/sequoia.json`: `board_name` → "Sequoia rev-A (LattePanda Mu N100 16 GB)", model `lattepanda-mu-n100`.
2. Console naming: `ttyS0` = console (service USB-C, FT4232H ch A); COM1 `ttyS1`, COM2 `ttyUSB0`, COM3/COM4 `ttyUSB1`/`ttyUSB2`.
3. `can0` comes from `gs_usb` on the STM32G0B1 BMC; add a `bmc` peripheral kind; remove invalid `gpiochip0` LED/recovery/termination entries.
4. `eth0`–`eth3` = 4x 2.5GbE i226-V (`igc`) ordered by PCI path (HSIO2, 3, 6, 8).
5. Remove `spidev0.0` (no user SPI on the carrier); add `wwan0` (FULL M.2 B-key).
6. HAL: PCIe Gen3 7 lanes / NVMe x2, USB3 count 2, ETH 2500 Mb/s, CPU max 3.4/3.8 GHz, GPU EU 24/32.
7. `meta-sequoia` kernel fragment: `igc`, `i915`, `gs_usb`, `ftdi_sio`, `xr_serial`, `iwlwifi`, `qmi_wwan`/`option`, `snd_hda_codec_realtek`.
