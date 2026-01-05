# 65x Bus Specification

> **Version 0.1 Draft**

## Overview

The 65x Bus is a modular backplane bus designed for WDC 65C02 microprocessor systems. It provides a standardized interface for CPU, memory, and peripheral cards using industry-standard Eurocard format and DIN 41612 connectors.

### Design Goals

- Simple, passive backplane architecture
- Compatible with hobbyist-friendly through-hole construction
- Suitable for clock speeds from 1–8 MHz
- Clear signal definitions to enable multi-vendor card compatibility

---

## System Specifications

### CPU Family

| Parameter | Value |
|-----------|-------|
| Supported CPU | WDC 65C02 |
| Bus Width | 16-bit address, 8-bit data |
| Logic Level | 5V TTL-compatible |
| Target Clock | 1–8 MHz |

### Physical Format

| Parameter | Value |
|-----------|-------|
| Board Format | Eurocard 3U |
| Board Width | 160 mm |
| Board Depth | 100 mm (standard) or 220 mm (extended) |
| Backplane Connector | DIN 41612 Type C (96-pin, 3 rows × 32 pins) |
| Backplane Type | Passive (no active components) |

### Card Depths

| Card Type | Depth | Notes |
|-----------|-------|-------|
| CPU, Clock/Reset, ROM/RAM | 100 mm | Standard depth |
| VIA I/O, I²C Utility | 100 mm | Standard depth |
| Monitor/Breakout | 100 mm | Standard depth |
| Prototype (5V, 3.3V) | 220 mm | Extended depth for maximum proto area |

*Note: Extended depth cards require a deeper enclosure but use the same DIN 41612 connector at the card edge.*

### DIN 41612 Connector Orientation

| Parameter | Value |
|-----------|-------|
| Backplane Connectors | Female, right-angle |
| Card Connectors | Male, right-angle |
| Row Order (card edge view) | A (left), B (center), C (right) |
| Pin 1 Location | Top of connector |
| Pin 32 Location | Bottom of connector |

```
Card Edge View (looking at card from component side):

         Pin 1 →  ○ ○ ○  ← Pin 1
                  ○ ○ ○
                  ○ ○ ○
                  : : :
                  ○ ○ ○
        Pin 32 →  ○ ○ ○  ← Pin 32
                  A B C
```

*Note: Row A carries address/data signals, Row B carries control and ground, Row C carries power.*

### Power Rails

| Rail | Pins | Purpose |
|------|------|---------|
| +5V | C1–C6 | Main logic power |
| +3.3V | C7–C10 | I²C and 3.3V peripherals |
| GND | A29–A32, B8–B32, C11–C14 | Ground |

---

## Pin Mapping

The DIN 41612 Type C connector has 96 pins arranged in three rows (A, B, C) of 32 pins each.

### Row A — Address, Data, and Core Signals

| Pin | Signal | Direction | Description |
|-----|--------|-----------|-------------|
| A1 | A0 | Output | Address bit 0 |
| A2 | A1 | Output | Address bit 1 |
| A3 | A2 | Output | Address bit 2 |
| A4 | A3 | Output | Address bit 3 |
| A5 | A4 | Output | Address bit 4 |
| A6 | A5 | Output | Address bit 5 |
| A7 | A6 | Output | Address bit 6 |
| A8 | A7 | Output | Address bit 7 |
| A9 | A8 | Output | Address bit 8 |
| A10 | A9 | Output | Address bit 9 |
| A11 | A10 | Output | Address bit 10 |
| A12 | A11 | Output | Address bit 11 |
| A13 | A12 | Output | Address bit 12 |
| A14 | A13 | Output | Address bit 13 |
| A15 | A14 | Output | Address bit 14 |
| A16 | A15 | Output | Address bit 15 |
| A17 | D0 | Bidirectional | Data bit 0 |
| A18 | D1 | Bidirectional | Data bit 1 |
| A19 | D2 | Bidirectional | Data bit 2 |
| A20 | D3 | Bidirectional | Data bit 3 |
| A21 | D4 | Bidirectional | Data bit 4 |
| A22 | D5 | Bidirectional | Data bit 5 |
| A23 | D6 | Bidirectional | Data bit 6 |
| A24 | D7 | Bidirectional | Data bit 7 |
| A25 | RW_n | Output | Read/Write (active-low = write) |
| A26 | PHI2 | Output | System clock phase 2 |
| A27 | SYNC | Output | Opcode fetch indicator |
| A28 | RDY | Input | Ready signal |
| A29 | GND | Power | Ground |
| A30 | GND | Power | Ground |
| A31 | GND | Power | Ground |
| A32 | GND | Power | Ground |

### Row B — Control, Sideband, and Ground

| Pin | Signal | Direction | Description |
|-----|--------|-----------|-------------|
| B1 | RESET_n | Open-drain | System reset (directly active, directly active-low) |
| B2 | IRQ_n | Open-drain | Interrupt request (directly active, active-low) |
| B3 | NMI_n | Open-drain | Non-maskable interrupt (directly active, active-low) |
| B4 | BE | Input | Bus enable |
| B5 | SO_n | Input | Set overflow flag (directly active-low) |
| B6 | I2C_SCL | Open-drain | I²C clock (3.3V) |
| B7 | I2C_SDA | Open-drain | I²C data (3.3V) |
| B8–B32 | GND | Power | Ground (25 pins) |

### Row C — Power and Expansion

| Pin | Signal | Direction | Description |
|-----|--------|-----------|-------------|
| C1–C6 | +5V | Power | +5V supply (6 pins) |
| C7–C10 | +3.3V | Power | +3.3V supply (4 pins) |
| C11–C14 | GND | Power | Ground (4 pins) |
| C15–C32 | RESERVED | — | Reserved for future use (18 pins) |

---

## Electrical Specifications

### Signal Levels

| Parameter | Min | Typ | Max | Unit |
|-----------|-----|-----|-----|------|
| VIH (Input High) | 2.0 | — | 5.5 | V |
| VIL (Input Low) | -0.3 | — | 0.8 | V |
| VOH (Output High) | 2.4 | — | — | V |
| VOL (Output Low) | — | — | 0.4 | V |

### Power Requirements

| Rail | Voltage | Tolerance |
|------|---------|-----------|
| +5V | 5.0V | ±5% |
| +3.3V | 3.3V | ±5% |

### I²C Sideband

| Parameter | Value |
|-----------|-------|
| Voltage Level | 3.3V |
| Pull-up Resistors | 4.7kΩ to +3.3V, on I²C master card |
| Speed | 100 kHz (standard mode) |
| Topology | Single master |

*Note: If no I²C master card is installed, the I²C lines may float. Pull-ups are only required when I²C functionality is used.*

---

## Bus Rules

### Clock (PHI2)

1. **Only one card may drive PHI2.** This is typically the Clock/Reset utility card.
2. PHI2 must be a clean, buffered signal with adequate drive strength for all cards.
3. Cards requiring a clock input shall use PHI2 from the bus.

### Reset (RESET_n)

1. **Only one card may assert RESET_n.** This is typically the Clock/Reset utility card.
2. RESET_n is directly active-low with open-drain drivers.
3. All cards must respond to RESET_n by initializing to a known state.

### Interrupts (IRQ_n, NMI_n)

1. IRQ_n and NMI_n are directly active-low, directly active lines.
2. Multiple cards may assert these signals using open-drain drivers.
3. A weak pull-up (10kΩ to +5V) should be provided by the CPU card or backplane.

### Data Bus

1. Only one device may drive the data bus at any time.
2. Devices must tri-state their data bus drivers when not selected.
3. Data is valid during the appropriate portion of the PHI2 cycle per 65C02 timing.

### Reserved Pins

1. Reserved pins (C15–C32) **must be left unconnected** on all cards.
2. Future specification revisions may assign these pins.

### Hot-Plugging

1. **Hot-plugging is not supported.**
2. All cards must be inserted and removed with power off.

---

## Memory Map

The 65x Bus defines a standard memory map to ensure compatibility between cards.

### Overview

```
$FFFF ┌────────────────────┐
      │                    │
      │    ROM (8 KB)      │  Boot code, vectors
      │                    │
$E000 ├────────────────────┤
      │                    │
      │    Available       │  Expansion, additional I/O
      │    (24 KB)         │
      │                    │
$9000 ├────────────────────┤
      │    I/O Space       │  Peripheral devices
      │    (4 KB)          │  16 × 256-byte slots
$8000 ├────────────────────┤
      │                    │
      │    RAM (32 KB)     │  General-purpose memory
      │                    │
$0000 └────────────────────┘
```

### Address Regions

| Region | Address Range | Size | Purpose |
|--------|---------------|------|---------|
| RAM | $0000–$7FFF | 32 KB | General-purpose memory |
| I/O | $8000–$8FFF | 4 KB | Peripheral devices (16 slots) |
| Available | $9000–$DFFF | 20 KB | Expansion, additional RAM/ROM/I/O |
| ROM | $E000–$FFFF | 8 KB | Boot code, reset vectors |

*Note: The 65C02 reset vector is at $FFFC–$FFFD, so ROM must be present at $E000–$FFFF.*

---

## I/O Address Map

The I/O region ($8000–$8FFF) is divided into 16 slots of 256 bytes each. Each I/O card uses jumpers to select which slot it occupies.

### I/O Slot Assignments

| Slot | Address Range | Default Assignment |
|------|---------------|-------------------|
| 0 | $8000–$80FF | VIA #1 (65C22) |
| 1 | $8100–$81FF | VIA #2 (expansion) |
| 2 | $8200–$82FF | I²C Mailbox |
| 3 | $8300–$83FF | User / Prototype |
| 4 | $8400–$84FF | User / Prototype |
| 5 | $8500–$85FF | User / Prototype |
| 6 | $8600–$86FF | User / Prototype |
| 7 | $8700–$87FF | Available |
| 8 | $8800–$88FF | Available |
| 9 | $8900–$89FF | Available |
| 10 | $8A00–$8AFF | Available |
| 11 | $8B00–$8BFF | Available |
| 12 | $8C00–$8CFF | Available |
| 13 | $8D00–$8DFF | Available |
| 14 | $8E00–$8EFF | Available |
| 15 | $8F00–$8FFF | Available |

*Defaults are suggestions only. Users may configure any slot for any device via jumpers.*

### Address Decode Jumpers

I/O cards use a 4-bit jumper block to select their slot by matching address bits A11–A8:

| Jumper | Address Bit | Weight |
|--------|-------------|--------|
| J3 | A11 | $800 |
| J2 | A10 | $400 |
| J1 | A9 | $200 |
| J0 | A8 | $100 |

**Example configurations:**

| Slot | Address | J3 | J2 | J1 | J0 |
|------|---------|----|----|----|----|
| 0 | $8000 | 0 | 0 | 0 | 0 |
| 1 | $8100 | 0 | 0 | 0 | 1 |
| 2 | $8200 | 0 | 0 | 1 | 0 |
| 3 | $8300 | 0 | 0 | 1 | 1 |
| 4 | $8400 | 0 | 1 | 0 | 0 |
| ... | ... | ... | ... | ... | ... |
| 15 | $8F00 | 1 | 1 | 1 | 1 |

### Address Decode Logic

Cards decode their slot using:
1. **A15 = 1** and **A14 = 0** and **A13 = 0** and **A12 = 0** (selects $8xxx)
2. **A11–A8** match jumper settings (selects specific slot)
3. **PHI2 = 1** (optional, for timing)

A typical implementation uses a 74HCT688 8-bit comparator or combinational logic with 74HCT series gates.

---

## Signal Reference

### Active-Low Signals

The following signals are active-low (directly active when directly driven low):

| Signal | Description |
|--------|-------------|
| RW_n | Read/Write (low = write) |
| RESET_n | System reset |
| IRQ_n | Interrupt request |
| NMI_n | Non-maskable interrupt |
| SO_n | Set overflow flag |

### Signal Naming Convention

| Suffix | Meaning | Example |
|--------|---------|---------|
| _n | Active-low signal | RESET_n, IRQ_n |
| (none) | Active-high signal | PHI2, SYNC |

*Note: The `_n` suffix is preferred for KiCad compatibility.*

---

## Minimum System

A functional 65x Bus system requires at minimum:

| Card | Purpose |
|------|---------|
| Backplane | Physical interconnect and power distribution |
| Clock/Reset | Provides PHI2 clock and RESET_n signal |
| CPU | WDC 65C02 processor |
| ROM/RAM | Program memory and working RAM |

Additional cards (VIA, I²C, prototype) are optional and add functionality.

---

## Design Notes

### Preferred Component Families

| Application | Recommended Parts |
|-------------|-------------------|
| Bus Buffers | 74HCT245, 74LVC245 |
| Logic Gates | 74HCT series |
| Level Shifters | 74LVC4245 (for 3.3V ↔ 5V) |

### Decoupling

- Each card should include 100 nF ceramic capacitors near power pins
- One bulk capacitor (10–47 µF) per card recommended

### Layout Considerations

- Keep bus traces short and direct
- Avoid stubs on high-frequency signals
- Ground plane recommended

---

## DiagModule Connector (Optional)

I/O cards with jumper-selectable addresses may include a standard connector for an optional diagnostic display daughter card. The DiagModule is a small piggyback PCB that mounts above the address decode logic, displaying the configured slot address.

### Purpose

- Display configured I/O slot address (e.g., "$8200")
- Visual indicator that the card is properly configured
- Optional activity indicator

### Physical Format

| Parameter | Value |
|-----------|-------|
| Connector | 1×8 pin header (0.1" pitch) |
| Mounting | Vertical piggyback above decode logic |
| Position | Front edge of card (user-visible) |

### Pinout

| Pin | Signal | Description |
|-----|--------|-------------|
| 1 | GND | Ground |
| 2 | VCC | Power (+5V or +3.3V, card-dependent) |
| 3 | SLOT0 | Slot address bit 0 (directly from jumper) |
| 4 | SLOT1 | Slot address bit 1 (directly from jumper) |
| 5 | SLOT2 | Slot address bit 2 (directly from jumper) |
| 6 | SLOT3 | Slot address bit 3 (directly from jumper) |
| 7 | SEL_n | Card/slot select (directly low when addressed) |
| 8 | GND | Ground |

### Signal Levels

- SLOT0–SLOT3: directly high when jumper closed, directly low when open
- SEL_n: directly low when card is being accessed
- VCC: +5V on 5V cards, +3.3V on 3.3V cards

### DiagModule Variants

| Variant | Display | MCU | Notes |
|---------|---------|-----|-------|
| LED | 4-digit 14-segment (HT16K33) | ATtiny1614 or similar | Retro aesthetic |
| OLED | 0.96" 128×64 SSD1306 | RP2040 or similar | More detail |

The DiagModule MCU reads SLOT0–3 at startup, calculates the address range from baked-in knowledge of the I/O map, and displays it. SEL_n can optionally drive an activity indicator.

### USB Programming (Optional)

DiagModule boards may include a USB-C connector for firmware updates. This is accessible from the front of the card cage.

---

## Revision History

| Version | Date | Changes |
|---------|------|---------|
| 0.2 | 2026-01 | Added DiagModule connector standard |
| 0.1 | 2026-01 | Initial draft |

