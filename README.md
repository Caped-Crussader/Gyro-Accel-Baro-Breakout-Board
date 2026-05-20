# Sensor Fusion Breakout Board

A compact multi-sensor breakout board combining three high-performance sensors on a single PCB with a shared SPI bus, onboard power regulation, and dual JST-GH connectors.

<img width="2469" height="2344" alt="images" src="https://github.com/user-attachments/assets/8c714fcc-0eed-4f1e-995b-f3bad4b4caf0" />


---

## Sensors

| Sensor | Type | Interface |
|--------|------|-----------|
| ICM-45686 | 6-axis IMU (Accel + Gyro) | SPI |
| BMI088 | 6-axis IMU (Accel + Gyro) | SPI |
| BMP581 | Barometric Pressure | SPI |

---

## Features

- **Shared SPI bus** — MISO/MOSI/SCK shared across all sensors, independent CS per sensor
- **Onboard 3.3V LDO** — NCP167BMX330TBG (500mA, 75dB PSRR)
- **Dual-input power mux** — TPS2121RUXR for seamless supply switchover
- **Ferrite bead filtering** — per-sensor supply isolation
- **GND shielding** — individual copper pour + via stitching around each sensor
- **Interrupt outputs** — ICM INT, BMP INT, BMI INT1/INT3 broken out
- **Dual JST-GH connectors** — 4-pin SPI bus + 8-pin CS/INT

---

## Connectors

### J1 — BM04B-GHS-TBT (4-pin) — SPI Bus
| Pin | Signal |
|-----|--------|
| 1 | MISO |
| 2 | MOSI |
| 3 | SCK |
| 4 | GND |

### J2 — BM08B-GHS-TBT (8-pin) — CS + INT
| Pin | Signal |
|-----|--------|
| 1 | CS_ICM45686 |
| 2 | CS_BMI_ACC |
| 3 | CS_BMI_GYR |
| 4 | CS_BMP581 |
| 5 | INT_ICM |
| 6 | INT_BMP |
| 7 | INT1_BMI |
| 8 | INT3_BMI |

### J3 — BM03B-GHS-TBT (3-pin) — Power Input
| Pin | Signal |
|-----|--------|
| 1 | VIN (5V) |
| 2 | GND |
| 3 | +3.3V |

---

## Power

| Parameter | Value |
|-----------|-------|
| Input voltage | 5V via J3 |
| Onboard regulated output | 3.3V |
| LDO max current | 500mA |
| All sensor VDD | 3.3V |

---

## Board Specs

| Parameter | Value |
|-----------|-------|
| Dimensions | 30 × 30mm |
| Layers | 2 (signal top, GND bottom) |
| Mounting | 4× M2 holes |
| Connectors | JST-GH 1.25mm pitch |

---

## SPI Configuration

All three sensors operate in SPI mode. Protocol select pins are hardwired on the board:

- **BMI088 PS pin** → GND (SPI mode)
- **BMP581 CSB** → active-low chip select
- **ICM-45686 AP_CS** → active-low chip select

Maximum recommended SPI clock: **8 MHz**

---

## Schematic & Layout

- `sen_breakout.kicad_pro` — Project file
- `sen_breakout.kicad_sch` — Top-level schematic
- `sensors.kicad_sch` — Sensor sub-sheet
- `pwr.kicad_sch` — Power and connectors sub-sheet

---
