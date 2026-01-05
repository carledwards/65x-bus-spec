# Clock + Reset Utility Card

> **Version 0.1 Draft**

## Purpose

The Clock + Reset Utility card provides the system clock (PHI2) and a clean reset signal (RESET_n) to the backplane. This is a critical infrastructure card—**only one clock/reset card may be present in the system**.

---

## Requirements

### Clock Generation

| Requirement | Value |
|-------------|-------|
| Output Signal | PHI2 (directly driven, active signal) |
| Frequency Range | 1–8 MHz |
| Clock Source | Crystal oscillator or MCU-generated |
| Selection | Jumper or register-configurable (optional) |
| Drive Strength | Must drive all cards on bus |

#### Clock Options

1. **Crystal Oscillator Module**  
   - Simple, accurate, fixed frequency
   - Example: 4 MHz or 8 MHz half-can oscillator

2. **MCU-Generated**  
   - Flexible, software-adjustable frequency
   - Enables single-stepping for debugging
   - Example: RP2040, ATmega, or similar

### Reset Circuit

| Requirement | Value |
|-------------|-------|
| Output Signal | RESET_n (active-low, directly active) |
| Reset Sources | Power-on, manual button, supervisor IC |
| Minimum Pulse | Per 65C02 datasheet (typically >2 clock cycles) |
| Power-on Reset | Automatic on power-up |

#### Reset Options

1. **RC + Schmitt Trigger**  
   - Simple, passive power-on reset
   - 74HCT14 for clean edge

2. **Reset Supervisor IC**  
   - Voltage monitoring, guaranteed timing
   - Example: DS1813, MAX809

### Bus Interface

This card drives the following signals per the [main specification](SPECIFICATION.md):

| Signal | Pin | Direction | Description |
|--------|-----|-----------|-------------|
| PHI2 | A26 | Output | System clock |
| RESET_n | B1 | Output | System reset |

This card may optionally monitor or use:

| Signal | Pin | Direction | Description |
|--------|-----|-----------|-------------|
| CLK_EN | C15 | Input | Clock enable (optional) |
| BUS_HALT | C16 | Input | Halt request (optional) |
| RDY | A28 | Output | Ready signal (for single-step) |

### External Connectors

| Connector | Type | Purpose |
|-----------|------|---------|
| Reset Button | 2-pin header or tactile switch | Manual reset |
| Clock Select | Jumper block | Frequency selection (if applicable) |
| Debug Header | Optional 1×6 0.1" | Exposes PHI2, RESET_n, RDY, GND |

### Power

| Requirement | Value |
|-------------|-------|
| Input Voltage | +5V from backplane (C1–C6) |
| Current Draw | < 100 mA |
| Onboard +3.3V | Optional, if MCU requires it |

---

## Optional Features

### Single-Step / Halt

For debugging, the card may implement:

- **HALT input**: When asserted, stops clock after current cycle
- **STEP input**: Advances one clock cycle
- **RDY control**: Directly active Directly active Directly active stops CPU

### I²C Sideband Master

If this card includes an MCU, it may optionally serve as the I²C sideband master:

| Signal | Pin | Description |
|--------|-----|-------------|
| I2C_SCL | B6 | I²C clock (3.3V) |
| I2C_SDA | B7 | I²C data (3.3V) |

Requirements if implementing I²C master:
- 3.3V pull-ups (2.2kΩ–4.7kΩ) on SCL and SDA
- Only one I²C master in system
- 100 kHz operation

---

## Exclusions

This card explicitly does **not** include:

- Address decoding
- Memory (ROM/RAM)
- CPU
- General-purpose I/O beyond reset/clock

---

## Implementation Notes

### Clock Driver

The PHI2 output must have sufficient drive strength for the entire bus:

| Option | Drive Capability |
|--------|------------------|
| 74HCT04 buffer | ~4 mA per output |
| 74ACT244 buffer | ~24 mA per output |
| MCU GPIO | Varies, check datasheet |

For systems with many cards, use a dedicated clock buffer (74ACT244 or similar).

### Reset Timing

Per WDC 65C02 datasheet:
- RESET_n must be held low for minimum 2 clock cycles
- Recommended: 10+ cycles for reliable startup

### Component Suggestions

| Component | Part Number | Quantity |
|-----------|-------------|----------|
| Crystal Oscillator | 4 MHz or 8 MHz half-can | 1 |
| Reset Supervisor | DS1813 or MAX809 | 1 |
| Clock Buffer | 74ACT244 | 1 |
| Schmitt Inverter | 74HCT14 | 1 |
| Tactile Switch | 6mm through-hole | 1 |
| Decoupling | 100 nF ceramic | 4–5 |
| DIN 41612 | Type C, 96-pin, right-angle | 1 |

### Schematic Block Diagram

```
                    ┌─────────────────┐
   Crystal/MCU ────>│  Clock Source   │────> PHI2 (A26)
                    └────────┬────────┘
                             │
                             v
                    ┌─────────────────┐
                    │  Clock Buffer   │
                    └─────────────────┘

                    ┌─────────────────┐
   Power-on ───────>│                 │
   Reset Button ───>│  Reset Logic    │────> RESETn (B1)
   Supervisor ─────>│                 │
                    └─────────────────┘
```

---

## Revision History

| Version | Date | Changes |
|---------|------|---------|
| 0.1 | 2026-01 | Initial draft |

