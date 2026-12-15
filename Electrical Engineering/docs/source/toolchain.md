# Sequoia rev-A — Toolchain

| Tool | Version / invocation |
|---|---|
| Docker image | `sequoia-build:kicad10.0.8-freecad26.3` (docker/Dockerfile) |
| KiCad | 10.0.8 (kicad-cli, pcbnew Python) |
| FreeCAD | 26.3.0 (headless freecadcmd) |
| Freerouting | v2.1.0 jar present in image (optional USE_FREEROUTING=1) |
| Python | system python3 with numpy, pyyaml, pillow in image |

Exports used: gerbers, excellon drill + map, IPC-D-356, IPC-2581, ODB++, pos CSV,
STEP (`--drill-origin --subst-models --force`), DXF outline, PDF (schematic, fab,
assembly), ERC/DRC JSON + text, BOM CSV/XLSX.
