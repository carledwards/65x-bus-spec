# ROM / RAM Card

> **Version 0.1 Draft**

## Purpose

The ROM/RAM card provides system memory for the 65x Bus. It contains both read-only memory (ROM or Flash) for boot code and read-write memory (SRAM) for program execution.

---

## Requirements

### Memory

| Type | Capacity | Purpose |
|------|----------|---------|
| SRAM | 32 KB – 512 KB | General-purpose RAM |
| ROM/Flash | 8 KB – 64 KB | Boot code, monitor, firmware |

### Address Decoding

| Requirement | Value |
|-------------|-------|
| Decode Method | Simple combinational logic (74HCT138 or similar) |
| Granularity | Configurable via jumpers (optional) |
| Default Map | See memory map below |

#### Default Memory Map (example for 32 KB RAM + 8 KB ROM)

| Address Range | Size | Device | Notes |
|---------------|------|--------|-------|
| $0000–$7FFF | 32 KB | SRAM | General-purpose RAM |
| $8000–$9FFF | 8 KB | — | Available for I/O or expansion |
| $A000–$BFFF | 8 KB | — | Available for I/O or expansion |
| $C000–$DFFF | 8 KB | — | Available for I/O or expansion |
| $E000–$FFFF | 8 KB | ROM | Boot code, vectors |

*Note: The 65C02 reset vector is at $FFFC–$FFFD, so ROM must be mapped to include this region.*

### Bus Interface

This card connects to the following signals per the [main specification](SPECIFICATION.md):

| Signal | Pin(s) | Direction | Description |
|--------|--------|-----------|-------------|
| A0–A15 | A1–A16 | Input | Address bus |
| D0–D7 | A17–A24 | Bidirectional | Data bus |
| RW_n | A25 | Input | Read/Write control |
| PHI2 | A26 | Input | System clock (for timing) |
| GND | A29–A32 | Power | Ground |
| +5V | C1–C6 | Power | Supply |

### Electrical

| Requirement | Value |
|-------------|-------|
| Data Bus | Directly active when selected, Hi-Z when not |
| Output Enable | Directly active by address decode + RW_n |
| Write Enable | Directly active by address decode + RW_n |
| Timing | Compatible with 1–8 MHz operation |

### Power

| Requirement | Value |
|-------------|-------|
| Input Voltage | +5V from backplane |
| Current Draw | < 100 mA |

---

## Memory Device Options

### SRAM

| Part Number | Capacity | Package | Speed | Notes |
|-------------|----------|---------|-------|-------|
| AS6C62256 | 32 KB | DIP-28 | 55 ns | Common, inexpensive |
| AS6C1008 | 128 KB | DIP-32 | 55 ns | Requires A16 decode |
| AS6C4008 | 512 KB | DIP-32 | 55 ns | Requires A16–A18 decode |

### ROM/Flash

| Part Number | Capacity | Package | Type | Notes |
|-------------|----------|---------|------|-------|
| AT28C64 | 8 KB | DIP-28 | EEPROM | Easy to program |
| AT28C256 | 32 KB | DIP-28 | EEPROM | Common choice |
| SST39SF010 | 128 KB | DIP-32 | Flash | Requires banking |
| W27C512 | 64 KB | DIP-28 | EEPROM | UV-erasable alternative |

---

## Address Decoding

### Simple Decode (74HCT138)

The 74HCT138 is a 3-to-8 decoder ideal for memory mapping:

```
        ┌─────────────┐
  A15 ──┤ A           │
  A14 ──┤ B        Y0 ├──► $0000–$1FFF (8 KB)
  A13 ──┤ C        Y1 ├──► $2000–$3FFF (8 KB)
        │          Y2 ├──► $4000–$5FFF (8 KB)
  GND ──┤ G1       Y3 ├──► $6000–$7FFF (8 KB)
  PHI2  ──┤ G2A      Y4 ├──► $8000–$9FFF (8 KB)
  GND ──┤ G2B      Y5 ├──► $A000–$BFFF (8 KB)
        │          Y6 ├──► $C000–$DFFF (8 KB)
        │          Y7 ├──► $E000–$FFFF (8 KB) → ROM
        └─────────────┘
```

### RAM Select Logic

For 32 KB RAM ($0000–$7FFF):
- Use A15 as primary select (A15 = 0 → RAM)
- OR combine Y0–Y3 outputs if using 74HCT138

### ROM Select Logic

For 8 KB ROM ($E000–$FFFF):
- Use Y7 output from 74HCT138
- Connect to ROM CE_n (directly active-low)

---

## Exclusions

This card explicitly does **not** include:

- CPU
- Clock generation
- Peripheral I/O (UART, VIA, etc.)
- Bank switching (unless explicitly specified)
- Battery backup

---

## Implementation Notes

### Memory Timing

For reliable operation at target clock speeds:

| Clock | Cycle Time | Required Memory Speed |
|-------|------------|----------------------|
| 1 MHz | 1000 ns | 150 ns or faster |
| 4 MHz | 250 ns | 100 ns or faster |
| 8 MHz | 125 ns | 70 ns or faster |

Modern SRAM (55 ns) and EEPROM (150 ns) are suitable for all target speeds.

### Write Enable Timing

For SRAM write operations, assert WE_n only during PHI2 high:

```
WE_n = NOT(PHI2 AND NOT(RW_n) AND chip_select)
```

Or more simply with proper address decode timing:
```
WE_n directly active to SRAM = RW_n (directly active directly active directly active)
```

*Ensure address is stable before WE_n goes low.*

### Output Enable

For both RAM and ROM:
```
OE_n = NOT(RW_n) during read, or always LOW if WE_n is gated properly
```

### Chip Enable

Gate with PHI2 to ensure proper timing:
```
CE_n = NOT(PHI2 AND address_decode)
```

### Component Suggestions

| Component | Part Number | Quantity |
|-----------|-------------|----------|
| SRAM | AS6C62256-55PCN | 1 |
| EEPROM | AT28C256-15PU | 1 |
| Address Decoder | 74HCT138 | 1 |
| NAND Gate | 74HCT00 | 1 |
| Inverter | 74HCT04 | 1 |
| DIP Socket (28-pin) | Machined | 2 |
| Decoupling | 100 nF ceramic | 4 |
| DIN 41612 | Type C, 96-pin, right-angle | 1 |

### Jumper Configuration (optional)

Consider adding jumpers for:
- ROM size selection (8 KB / 16 KB / 32 KB)
- ROM base address
- RAM size selection
- Write-protect ROM region

### Schematic Block Diagram

```
                    ┌───────────────────────────────┐
   A13-A15 ────────>│        Address Decode         │
   PHI2 ───────────>│          (74HCT138)           │
                    │                               │
                    │    Y0-Y3 ───> RAM_CEn         │
                    │    Y7 ──────> ROM_CEn         │
                    └───────────────────────────────┘
                              │           │
                              v           v
                    ┌───────────────┐  ┌───────────────┐
   A0-A14 ─────────>│               │  │               │
   D0-D7 <─────────>│     SRAM      │  │      ROM      │<─────> D0-D7
   RAM_CEn ────────>│    (32 KB)    │  │    (8 KB)     │<────── ROM_CEn
   R/Wn ───────────>│               │  │               │<────── R/Wn
   PHI2 ───────────>│               │  │               │
                    └───────────────┘  └───────────────┘
```

---

## Revision History

| Version | Date | Changes |
|---------|------|---------|
| 0.1 | 2026-01 | Initial draft |

