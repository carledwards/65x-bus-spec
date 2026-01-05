# CPU Card

> **Version 0.1 Draft**

## Purpose

The CPU card provides the central processing unit for the 65x Bus system. It contains the WDC 65C02 processor and connects the CPU's signals to the backplane bus.

This card is intentionally minimal—it relies on external clock, reset, and memory provided by other cards in the system.

---

## Requirements

### CPU

| Requirement | Value |
|-------------|-------|
| Processor | WDC 65C02 |
| Package | DIP-40 preferred |
| Clock Input | External (PHI2 from bus) |
| Voltage | 5V |

### Bus Interface

This card connects to the following signals per the [main specification](SPECIFICATION.md):

#### Address Bus (directly driving bus)

| Signal | Pin | CPU Pin (65C02) | Description |
|--------|-----|-----------------|-------------|
| A0–A15 | A1–A16 | 9–20, 22–25 | Address bus |

#### Data Bus (bidirectional)

| Signal | Pin | CPU Pin (65C02) | Description |
|--------|-----|-----------------|-------------|
| D0–D7 | A17–A24 | 33–26 | Data bus |

#### Control Signals

| Signal | Pin | CPU Pin (65C02) | Direction | Description |
|--------|-----|-----------------|-----------|-------------|
| PHI2 | A26 | 37 (PHI2) | Input | System clock |
| RW_n | A25 | 34 | Output | Read/Write |
| SYNC | A27 | 7 | Output | Opcode fetch |
| RDY | A28 | 2 | Input | Ready |
| RESET_n | B1 | 40 | Input | System reset |
| IRQ_n | B2 | 4 | Input | Interrupt request |
| NMI_n | B3 | 6 | Input | Non-maskable interrupt |
| BE | B4 | 36 | Input | Bus enable |
| SO_n | B5 | 38 | Input | Set overflow |

#### Power

| Signal | Pin | CPU Pin (65C02) | Description |
|--------|-----|-----------------|-------------|
| VDD | C1–C6 | 8, 21 | +5V supply |
| VSS | A29–A32 | 1, 21 | Ground |

### Electrical

| Requirement | Value |
|-------------|-------|
| Bus Buffering | None (direct connection) |
| Glue Logic | Minimal or none |
| Decoupling | Per WDC datasheet |

### Power

| Requirement | Value |
|-------------|-------|
| Input Voltage | +5V from backplane |
| Current Draw | < 50 mA (CPU only) |

---

## CPU Pin Mapping

### WDC 65C02 (40-pin DIP)

| CPU Pin | Signal | Bus Signal | Bus Pin |
|---------|--------|------------|---------|
| 1 | VSS | GND | A29–A32 |
| 2 | RDY | RDY | A28 |
| 3 | PHI1O | — | NC |
| 4 | IRQ_n | IRQ_n | B2 |
| 5 | NC | — | — |
| 6 | NMI_n | NMI_n | B3 |
| 7 | SYNC | SYNC | A27 |
| 8 | VDD | +5V | C1–C6 |
| 9 | A0 | A0 | A1 |
| 10 | A1 | A1 | A2 |
| 11 | A2 | A2 | A3 |
| 12 | A3 | A3 | A4 |
| 13 | A4 | A4 | A5 |
| 14 | A5 | A5 | A6 |
| 15 | A6 | A6 | A7 |
| 16 | A7 | A7 | A8 |
| 17 | A8 | A8 | A9 |
| 18 | A9 | A9 | A10 |
| 19 | A10 | A10 | A11 |
| 20 | A11 | A11 | A12 |
| 21 | VSS | GND | A29–A32 |
| 22 | A12 | A12 | A13 |
| 23 | A13 | A13 | A14 |
| 24 | A14 | A14 | A15 |
| 25 | A15 | A15 | A16 |
| 26 | D7 | D7 | A24 |
| 27 | D6 | D6 | A23 |
| 28 | D5 | D5 | A22 |
| 29 | D4 | D4 | A21 |
| 30 | D3 | D3 | A20 |
| 31 | D2 | D2 | A19 |
| 32 | D1 | D1 | A18 |
| 33 | D0 | D0 | A17 |
| 34 | RW_n | RW_n | A25 |
| 35 | NC | — | — |
| 36 | BE | BE | B4 |
| 37 | PHI2 | PHI2 | A26 |
| 38 | SO_n | SO | B5 |
| 39 | PHI2O | — | NC |
| 40 | RES_n | RESET_n | B1 |

---

## Exclusions

This card explicitly does **not** include:

- Clock generation (uses PHI2 from bus)
- Reset generation (uses RESET_n from bus)
- ROM or RAM
- I/O devices or peripherals
- Address decoding logic
- Bus buffering (unless explicitly specified)

---

## Implementation Notes

### CPU Socket

- Use a high-quality 40-pin DIP socket
- Machine-pin sockets recommended for reliability
- Consider ZIF socket for development

### Decoupling

Per WDC recommendations:
- 100 nF ceramic capacitor close to each VDD pin
- 10 µF bulk capacitor on the card

### BE (Bus Enable) Handling

The BE pin controls whether the CPU drives the bus:
- When BE is HIGH, CPU drives address, data, and control
- When BE is LOW, CPU tri-states its outputs

Options:
1. Tie BE HIGH via pull-up resistor (default)
2. Connect to bus BE signal for DMA or debugging

### Unused Inputs

- SO_n (Set Overflow): Tie HIGH via 10kΩ pull-up if unused
- RDY: Tie HIGH via 10kΩ pull-up if not using wait states

### Component Suggestions

| Component | Part Number | Quantity |
|-----------|-------------|----------|
| CPU | WDC W65C02S6TPG-14 | 1 |
| DIP Socket | 40-pin machined | 1 |
| Decoupling | 100 nF ceramic | 2 |
| Bulk Cap | 10 µF electrolytic | 1 |
| Pull-up Resistor | 10kΩ | 2–3 |
| DIN 41612 | Type C, 96-pin, right-angle | 1 |

### Schematic Block Diagram

```
                       ┌─────────────────────────────────────┐
                       │            WDC 65C02                │
                       │                                     │
   PHI2 (A26) ────────>│ PHI2                          A0  ─────> A0 (A1)
   RESETn (B1) ───────>│ RESn                          A1  ─────> A1 (A2)
   IRQn (B2) ─────────>│ IRQn                          ...       ...
   NMIn (B3) ─────────>│ NMIn                          A15 ─────> A15 (A16)
   BE (B4) ───────────>│ BE                                 │
   SO (B5) ───────────>│ SOn                           D0  <───> D0 (A17)
   RDY (A28) ─────────>│ RDY                           D1  <───> D1 (A18)
                       │                               ...       ...
   +5V (C1-C6) ───────>│ VDD                           D7  <───> D7 (A24)
   GND (A29-A32) ─────>│ VSS                                │
                       │                               R/Wn ────> R/Wn (A25)
                       │                               SYNC ────> SYNC (A27)
                       └─────────────────────────────────────┘
```

---

## Revision History

| Version | Date | Changes |
|---------|------|---------|
| 0.1 | 2026-01 | Initial draft |

