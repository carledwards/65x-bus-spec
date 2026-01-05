# Monitor / Breakout Card

> **Version 0.1 Draft**

## Purpose

The Monitor/Breakout card provides passive or near-passive monitoring of the system bus. It exposes all relevant bus signals to external headers for connection to logic analyzers, oscilloscopes, or other debugging tools.

This card is an ideal first board to build as it requires minimal components and allows verification of bus activity before committing to more complex designs.

---

## Requirements

### Electrical

| Requirement | Value |
|-------------|-------|
| Bus Loading | High-impedance inputs only |
| Signal Driving | None (passive monitoring) |
| Pull-ups/Pull-downs | None on bus signals |
| Buffering | Optional, using 74HCT or 74LVC family |

### Bus Interface

This card connects to the following signals from the [main specification](SPECIFICATION.md):

| Signal | Pin(s) | Usage |
|--------|--------|-------|
| A0–A15 | A1–A16 | Address bus (monitor only) |
| D0–D7 | A17–A24 | Data bus (monitor only) |
| PHI2 | A26 | Clock (monitor only) |
| RW_n | A25 | Read/Write (monitor only) |
| SYNC | A27 | Opcode fetch (monitor only) |
| RESET_n | B1 | Reset (monitor only) |
| IRQ_n | B2 | Interrupt request (monitor only) |
| NMI_n | B3 | Non-maskable interrupt (monitor only) |
| GND | A29–A32, B8–B32 | Ground reference |

### External Connectors

Two 2×20 pin (40-pin) 0.1" pitch shrouded IDC headers:

#### Header A — Address Bus

| Pin | Signal | Pin | Signal |
|-----|--------|-----|--------|
| 1 | A0 | 2 | GND |
| 3 | A1 | 4 | GND |
| 5 | A2 | 6 | GND |
| 7 | A3 | 8 | GND |
| 9 | A4 | 10 | GND |
| 11 | A5 | 12 | GND |
| 13 | A6 | 14 | GND |
| 15 | A7 | 16 | GND |
| 17 | A8 | 18 | GND |
| 19 | A9 | 20 | GND |
| 21 | A10 | 22 | GND |
| 23 | A11 | 24 | GND |
| 25 | A12 | 26 | GND |
| 27 | A13 | 28 | GND |
| 29 | A14 | 30 | GND |
| 31 | A15 | 32 | GND |
| 33 | NC | 34 | GND |
| 35 | NC | 36 | GND |
| 37 | NC | 38 | GND |
| 39 | NC | 40 | GND |

#### Header B — Data + Control

| Pin | Signal | Pin | Signal |
|-----|--------|-----|--------|
| 1 | D0 | 2 | GND |
| 3 | D1 | 4 | GND |
| 5 | D2 | 6 | GND |
| 7 | D3 | 8 | GND |
| 9 | D4 | 10 | GND |
| 11 | D5 | 12 | GND |
| 13 | D6 | 14 | GND |
| 15 | D7 | 16 | GND |
| 17 | PHI2 | 18 | GND |
| 19 | RW_n | 20 | GND |
| 21 | SYNC | 22 | GND |
| 23 | RESET_n | 24 | GND |
| 25 | IRQ_n | 26 | GND |
| 27 | NMI_n | 28 | GND |
| 29 | NC | 30 | GND |
| 31 | NC | 32 | GND |
| 33 | NC | 34 | GND |
| 35 | NC | 36 | GND |
| 37 | NC | 38 | GND |
| 39 | NC | 40 | GND |

### Power

| Requirement | Value |
|-------------|-------|
| Input Voltage | +5V from backplane (C1–C6) |
| Current Draw | < 50 mA (buffers only) |
| Onboard Regulation | None required |

---

## Exclusions

This card explicitly does **not** include:

- LEDs on bus lines (adds load, complexity)
- Clock generation
- CPU or memory
- Active bus driving
- Address decoding logic

---

## Implementation Notes

### Optional Buffering

If buffering is desired to protect bus signals or improve signal integrity to long cables:

- Use 74HCT245 or 74LVC245 configured as unidirectional inputs
- Direction pin tied to input mode
- Enable always active

### Component Suggestions

| Component | Part Number | Quantity |
|-----------|-------------|----------|
| Bus Buffer (optional) | 74HCT245 | 3 (A0–A7, A8–A15, D0–D7) |
| IDC Header | 2×20 0.1" shrouded | 2 |
| Decoupling | 100 nF ceramic | 3–4 |
| DIN 41612 | Type C, 96-pin, right-angle | 1 |

### PCB Considerations

- Header placement should allow easy ribbon cable routing
- Label all header pins clearly on silkscreen
- Consider keyed headers to prevent incorrect insertion

---

## Revision History

| Version | Date | Changes |
|---------|------|---------|
| 0.1 | 2026-01 | Initial draft |

