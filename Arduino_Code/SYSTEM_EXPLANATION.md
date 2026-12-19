# Archived Control Logic — 2025–26 Automated Multi-Vegetable Transplanter

> **Historical documentation:** This file describes the 2025–26 transplanter only. It does not describe the 2026–27 four-row autonomous weeder.

## Control logic overview

The 2025–26 machine used a pick-and-place sequence:

1. Lift planting mechanism.
2. Move to seedling position.
3. Lower mechanism.
4. Grab seedling.
5. Lift mechanism.
6. Return to planting position.
7. Lower mechanism.
8. Release seedling.

The sequence was repeated for multiple planting locations.

## Historical hardware

- Arduino Mega
- TB6600 stepper drivers
- NEMA 17 stepper motors
- DC worm-gear motor
- BTS7960 motor driver
- Step-down converter
- Two buck converters
- Limit-switch sensors

These are historical implementation notes for the transplanter. They must not be substituted for the 2026–27 weeder's current design baseline.

**Author:** Nafis Devtale  
**Role during 2025–26:** Electronics Team Lead  
**Competition:** SAEINDIA TIFAN 2026

For the current project, see [2026–27 Four-Row Autonomous Multirow Weeder](../2026-27_Multirow_Weeder/README.md).
