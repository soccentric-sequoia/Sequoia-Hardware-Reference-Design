# Sequoia rev-A — Thermal Design

| Row | N100 STD | N100 FULL | N305 STD | N305 FULL |
|---|---|---|---|---|
| Mu module (PL1 + module overhead) | 9.0 | 9.0 | 18.0 | 18.0 |
| NVMe sustained write | 5.0 | 5.0 | 5.0 | 5.0 |
| 4x i226 | 2.4 | 2.4 | 2.4 | 2.4 |
| Wi-Fi (FULL) | 0 | 2.0 | 0 | 2.0 |
| 5G (FULL) | 0 | 4.0 | 0 | 4.0 |
| Logic | 2.5 | 2.5 | 2.5 | 2.5 |
| Amp loss | 0.9 | 0.9 | 0.9 | 0.9 |
| Converter losses internal | 2.76 | 3.42 | 3.76 | 4.42 |
| Converter losses external | 2.61 | 2.61 | 2.61 | 2.61 |
| Input path | 0.30 | 0.30 | 0.30 | 0.30 |
| **Total inside box (W)** | **25.5** | **32.1** | **35.5** | **42.1** |
| dT top at G=1.3 W/K (K) | 19.6 | 24.7 | 27.3 | 32.4 |

Conduction path: Mu pad → Mu pedestal → TopHeatsink; NVMe pad → NVMe pedestal;
i226 pad → i226 pedestal bar; 5G pad → 5G boss. Convective/radiative area of fins
plus case walls gives estimated G = 1.3 W/K (measured in prototype test T11).
Rating: 0..+40 °C N100 / 0..+35 °C N305; top exceeds 60 °C at rated ambient →
IEC 60417-5041 hot-surface marking mandatory.
Prototype T11: chamber at 40/35 °C, stress-ng + iperf3 x4 + NVMe fio + 5G + amp,
2 h; pass = no throttling below PL1. Measured G replaces 1.3 if lower.
