# GridStat Hardware

Production PCB design files for GridStat's sensor board — a custom 4-layer
PCB (ESP32-S3 + accelerometer) that mounts inside any football helmet,
samples at 3200Hz, and streams impact data over BLE.

Board revision: **PCB1 v4** (2026-07-30)

## Contents

- `gerber/` — Gerber (RS-274X) fabrication files, drill files, flying probe
  test data, and ordering notes for the 4-layer board (top/bottom copper,
  two inner layers, silkscreen, solder mask, paste mask, board outline).
- `bom/` — Bill of materials (component designators, footprints, values,
  manufacturer/supplier part numbers).
- `pick-and-place/` — Pick-and-place (CPL) data for SMT assembly (component
  placement coordinates, rotation, side).

## Related repos

- [gridstat-firmware](https://github.com/AlexH3388/gridstat-firmware) — ESP32-S3 firmware
- [Gridstat](https://github.com/AlexH3388/Gridstat) — iOS app
- [gridstat-marketing](https://github.com/AlexH3388/gridstat-marketing) — gridstat.org
