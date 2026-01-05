# Backplane Board

> **Version 0.1 Draft**

## Purpose

The Backplane board provides the passive interconnect for all 65x Bus cards. It distributes power, routes all bus signals between slots, and provides the physical mounting structure for the system.

This is a **passive backplane** — it contains no active components, logic, or buffering.

---

## Requirements

### Physical

| Parameter | Value |
|-----------|-------|
| Slot Count | 6 |
| Connector Type | DIN 41612 Type C, 96-pin, female, right-angle |
| Slot Pitch | 20.32 mm (0.8") center-to-center |
| Board Dimensions | Approximately 160 mm × 120 mm |
| Mounting | 4× M3 mounting holes at corners |

### Slot Layout

```
┌────────────────────────────────────────────────────────────────────────┐
│  ┌──────┐  ┌──────┐  ┌──────┐  ┌──────┐  ┌──────┐  ┌──────┐            │
│  │Slot 1│  │Slot 2│  │Slot 3│  │Slot 4│  │Slot 5│  │Slot 6│            │
│  │      │  │      │  │      │  │      │  │      │  │      │            │
│  └──────┘  └──────┘  └──────┘  └──────┘  └──────┘  └──────┘            │
│                                                                        │
│  [PWR IN]                                              [PWR LED]       │
└────────────────────────────────────────────────────────────────────────┘
```

### Power Input

| Parameter | Value |
|-----------|-------|
| Main Input | +5V DC, 3A minimum capacity |
| Connector | 2.1mm barrel jack (center positive) or screw terminal |
| Secondary Input | +3.3V DC (optional, or generate from +5V) |
| Protection | Polarity protection diode, resettable fuse (PTC) |

#### Power Input Options

**Option A: Single +5V Input**
- External +5V power supply
- Onboard 3.3V LDO regulator for I²C rail
- Simpler, single supply

**Option B: Dual +5V / +3.3V Input**
- Separate external supplies
- No onboard regulation
- Higher 3.3V current capacity

### Power Distribution

| Rail | Source Pins | Distribution |
|------|-------------|--------------|
| +5V | C1–C6 | Wide trace or power plane to all slots |
| +3.3V | C7–C10 | Trace or plane to all slots |
| GND | A29–A32, B8–B32, C11–C14 | Ground plane (recommended) |

#### Power Budget

| Rail | Per-Slot Allocation | Total (6 slots) |
|------|---------------------|-----------------|
| +5V | 500 mA | 3.0 A |
| +3.3V | 100 mA | 600 mA |

*Note: Actual consumption depends on cards installed. Size power supply accordingly.*

### Bus Signal Routing

All bus signals are connected across all 6 slots:

#### Row A Signals (directly across all slots)

| Signal | Pins | Routing |
|--------|------|---------|
| A0–A15 | A1–A16 | Parallel bus trace |
| D0–D7 | A17–A24 | Parallel bus trace |
| RW_n | A25 | Single trace |
| PHI2 | A26 | Single trace (consider buffering stub length) |
| SYNC | A27 | Single trace |
| RDY | A28 | Single trace |
| GND | A29–A32 | Ground plane |

#### Row B Signals (directly across all slots)

| Signal | Pins | Routing |
|--------|------|---------|
| RESET_n | B1 | Single trace |
| IRQ_n | B2 | Single trace (directly active directly active) |
| NMI_n | B3 | Single trace (directly active directly active) |
| BE | B4 | Single trace |
| SO | B5 | Single trace |
| I2C_SCL | B6 | Single trace |
| I2C_SDA | B7 | Single trace |
| GND | B8–B32 | Ground plane |

#### Row C Signals

| Signal | Pins | Routing |
|--------|------|---------|
| +5V | C1–C6 | Power plane/wide trace |
| +3.3V | C7–C10 | Power trace |
| GND | C11–C14 | Ground plane |
| CLK_EN | C15 | Single trace |
| BUS_HALT | C16 | Single trace |
| DEVSEL0–3 | C17–C20 | Single trace each |
| RESERVED | C21–C32 | No connection |

---

## Connectors

### DIN 41612 Slot Connectors

| Parameter | Value |
|-----------|-------|
| Type | DIN 41612 Type C, 96-pin (3 rows × 32) |
| Gender | Female |
| Orientation | Right-angle, through-hole |
| Quantity | 6 |

#### Suggested Part Numbers

| Manufacturer | Part Number | Notes |
|--------------|-------------|-------|
| TE Connectivity | 5650473-5 | Right-angle, through-hole |
| Amphenol | 86093967113755ELF | Right-angle |
| Harting | 09 03 196 6921 | Right-angle |

### Power Input Connector

| Option | Connector | Rating |
|--------|-----------|--------|
| Barrel Jack | 2.1mm ID, 5.5mm OD | 5A |
| Screw Terminal | 2-position, 5.08mm pitch | 10A |

### Optional: Power LED

- Single green LED indicating +5V present
- 1kΩ current limiting resistor

---

## Electrical

### Power Protection

| Protection | Component | Purpose |
|------------|-----------|---------|
| Reverse Polarity | Schottky diode (SS34) or P-FET | Prevent damage from reversed supply |
| Overcurrent | Resettable PTC fuse (3A) | Protect against shorts |
| Bulk Decoupling | 100 µF electrolytic | Stabilize power rails |

### Decoupling

| Location | Capacitor | Quantity |
|----------|-----------|----------|
| Power input | 100 µF electrolytic | 1 |
| Power input | 100 nF ceramic | 1 |
| Per slot (optional) | 100 nF ceramic | 6 |

### Trace/Plane Sizing

| Rail | Minimum Width | Recommended |
|------|---------------|-------------|
| +5V | 2 mm | Power plane or 3+ mm trace |
| +3.3V | 1 mm | 2 mm trace |
| GND | — | Dedicated ground plane |
| Signals | 0.3 mm | 0.5 mm for bus signals |

---

## Exclusions

This board explicitly does **not** include:

- Active components (buffers, logic)
- Bus termination resistors
- Clock generation or distribution buffers
- Voltage regulation (unless Option A is chosen)
- Hot-plug support circuitry
- Card presence detection

---

## Implementation Notes

### PCB Stackup

For a 4-layer board (recommended):

| Layer | Purpose |
|-------|---------|
| Top | Signal routing, connectors |
| Inner 1 | Ground plane |
| Inner 2 | +5V power plane |
| Bottom | Signal routing, power input |

A 2-layer board is possible but requires careful power trace routing.

### Signal Integrity

At target clock speeds (1–8 MHz), signal integrity is generally not critical, but:

- Keep clock (PHI2) trace as short/direct as possible
- Minimize stubs on high-frequency signals
- Ground plane helps reduce crosstalk

### Mechanical

| Feature | Recommendation |
|---------|----------------|
| Mounting Holes | 4× M3, 3.2mm diameter |
| Standoff Height | 10mm minimum (clear solder joints) |
| Card Guides | Optional, 3U Eurocard guides available |
| Enclosure | 19" rack mount or custom enclosure |

### Component Suggestions

| Component | Part Number | Quantity |
|-----------|-------------|----------|
| DIN 41612 Female | TE 5650473-5 or equiv. | 6 |
| Barrel Jack | CUI PJ-002A | 1 |
| Screw Terminal | Phoenix 1729018 (alt) | 1 |
| PTC Fuse | Bourns MF-R300 (3A) | 1 |
| Schottky Diode | SS34 (3A, 40V) | 1 |
| Bulk Cap | 100 µF / 16V electrolytic | 1 |
| Decoupling | 100 nF ceramic | 7 |
| LED (green) | 3mm through-hole | 1 |
| LED Resistor | 1kΩ 1/4W | 1 |
| 3.3V LDO (opt) | AMS1117-3.3 | 1 |

### Schematic Block Diagram

```
                         BACKPLANE
    ┌──────────────────────────────────────────────────────────┐
    │                                                          │
    │  +5V ──[Fuse]──[Diode]──┬──────────► C1-C6 ──► All slots │
    │                         │                                │
    │                         v                                │
    │                     [100µF]                              │
    │                         │                                │
    │                         v                                │
    │  GND ───────────────────┴──────────► C11-C14 ► All slots │
    │                                                          │
    │  Row A signals ◄──────────────────────────────► All slots│
    │  Row B signals ◄──────────────────────────────► All slots│
    │                                                          │
    │  +3.3V (optional or via LDO) ──────► C7-C10 ──► All slots│
    │                                                          │
    │     ┌────────┐ ┌────────┐ ┌────────┐       ┌────────┐    │
    │     │ Slot 1 │ │ Slot 2 │ │ Slot 3 │  ...  │ Slot 6 │    │
    │     └────────┘ └────────┘ └────────┘       └────────┘    │
    │                                                          │
    └──────────────────────────────────────────────────────────┘
```

---

## Revision History

| Version | Date | Changes |
|---------|------|---------|
| 0.1 | 2026-01 | Initial draft |

