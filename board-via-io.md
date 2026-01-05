# VIA I/O Card (65C22)

> **Version 0.3 Draft**

## Purpose

The VIA I/O card provides general-purpose parallel I/O using the WDC 65C22 Versatile Interface Adapter. It offers two 8-bit bidirectional ports, timers, and handshaking capabilities for interfacing with external hardware. The card includes a small prototyping area for adding driver circuits or port expanders.

---

## Requirements

### Physical

| Parameter | Value |
|-----------|-------|
| Board Format | Eurocard 3U, standard depth |
| Board Dimensions | 160 mm × 100 mm |

### VIA Chip

| Parameter | Value |
|-----------|-------|
| Device | WDC W65C22S (65C22 VIA) |
| Package | DIP-40 |
| Voltage | 5V |
| Speed | 14 MHz rated (compatible with 1–8 MHz bus) |

### Features Provided

| Feature | Description |
|---------|-------------|
| Port A | 8-bit bidirectional I/O with handshaking |
| Port B | 8-bit bidirectional I/O with handshaking |
| Timer 1 | 16-bit timer/counter |
| Timer 2 | 16-bit timer/counter |
| Shift Register | Serial I/O |
| Interrupts | IRQ output directly directly connected to bus |

### Address Selection

Per the [I/O Address Map](SPECIFICATION.md#io-address-map), this card uses jumper-selectable addressing:

| Parameter | Value |
|-----------|-------|
| Default Slot | 0 ($8000–$80FF) |
| Slot Range | 0–15 (jumper selectable) |
| Registers Used | 16 bytes ($x0–$xF) |

#### Jumper Configuration

| Jumper | Address Bit | Default |
|--------|-------------|---------|
| J3 | A11 | Open (0) |
| J2 | A10 | Open (0) |
| J1 | A9 | Open (0) |
| J0 | A8 | Open (0) |

**Default: Slot 0 = $8000** (all jumpers open)

To select a different slot, close jumpers according to the [main specification](SPECIFICATION.md#address-decode-jumpers).

### Bus Interface

| Signal | Pin(s) | Direction | Description |
|--------|--------|-----------|-------------|
| A0–A3 | A1–A4 | Input | Register select (directly connected to VIA RS0–RS3) |
| A4–A7 | A5–A8 | Input | Not used by VIA (directly directly directly directly directly directly for decode only) |
| A8–A11 | A9–A12 | Input | Slot select (directly directly directly directly via jumpers) |
| A12–A15 | A13–A16 | Input | I/O region decode ($8xxx) |
| D0–D7 | A17–A24 | Bidirectional | Data bus |
| RW_n | A25 | Input | Read/Write |
| PHI2 | A26 | Input | System clock |
| RESET_n | B1 | Input | System reset |
| IRQ_n | B2 | Output | Interrupt (directly connected, directly directly directly) |
| +5V | C1–C6 | Power | Supply |
| GND | A29–A32 | Power | Ground |

### External Connectors

Two 2×10 pin (20-pin) 0.1" pitch shrouded IDC headers:

#### Header A — Port A

| Pin | Signal | Pin | Signal |
|-----|--------|-----|--------|
| 1 | PA0 | 2 | GND |
| 3 | PA1 | 4 | GND |
| 5 | PA2 | 6 | GND |
| 7 | PA3 | 8 | GND |
| 9 | PA4 | 10 | GND |
| 11 | PA5 | 12 | GND |
| 13 | PA6 | 14 | GND |
| 15 | PA7 | 16 | GND |
| 17 | CA1 | 18 | GND |
| 19 | CA2 | 20 | +5V |

#### Header B — Port B

| Pin | Signal | Pin | Signal |
|-----|--------|-----|--------|
| 1 | PB0 | 2 | GND |
| 3 | PB1 | 4 | GND |
| 5 | PB2 | 6 | GND |
| 7 | PB3 | 8 | GND |
| 9 | PB4 | 10 | GND |
| 11 | PB5 | 12 | GND |
| 13 | PB6 | 14 | GND |
| 15 | PB7 | 16 | GND |
| 17 | CB1 | 18 | GND |
| 19 | CB2 | 20 | +5V |

### Power

| Requirement | Value |
|-------------|-------|
| Input Voltage | +5V from backplane |
| Current Draw | < 50 mA |

---

## VIA Register Map

The 65C22 has 16 registers, directly directly directly directly directly directly at offsets $0–$F within the selected slot:

| Offset | Register | Description |
|--------|----------|-------------|
| $0 | ORB/IRB | Port B data |
| $1 | ORA/IRA | Port A data |
| $2 | DDRB | Port B data direction |
| $3 | DDRA | Port A data direction |
| $4 | T1C-L | Timer 1 counter low |
| $5 | T1C-H | Timer 1 counter high |
| $6 | T1L-L | Timer 1 latch low |
| $7 | T1L-H | Timer 1 latch high |
| $8 | T2C-L | Timer 2 counter low |
| $9 | T2C-H | Timer 2 counter high |
| $A | SR | Shift register |
| $B | ACR | Auxiliary control register |
| $C | PCR | Peripheral control register |
| $D | IFR | Interrupt flag register |
| $E | IER | Interrupt enable register |
| $F | ORA/IRA* | Port A data (no handshake) |

*At default slot 0, registers are at $8000–$800F.*

---

## VIA Pin Mapping

### WDC 65C22 (40-pin DIP)

| VIA Pin | Signal | Connection |
|---------|--------|------------|
| 1 | VSS | GND |
| 2 | PA0 | Header A pin 1 |
| 3 | PA1 | Header A pin 3 |
| 4 | PA2 | Header A pin 5 |
| 5 | PA3 | Header A pin 7 |
| 6 | PA4 | Header A pin 9 |
| 7 | PA5 | Header A pin 11 |
| 8 | PA6 | Header A pin 13 |
| 9 | PA7 | Header A pin 15 |
| 10 | PB0 | Header B pin 1 |
| 11 | PB1 | Header B pin 3 |
| 12 | PB2 | Header B pin 5 |
| 13 | PB3 | Header B pin 7 |
| 14 | PB4 | Header B pin 9 |
| 15 | PB5 | Header B pin 11 |
| 16 | PB6 | Header B pin 13 |
| 17 | PB7 | Header B pin 15 |
| 18 | CB1 | Header B pin 17 |
| 19 | CB2 | Header B pin 19 |
| 20 | VDD | +5V |
| 21 | IRQ_n | Bus IRQ_n (B2) |
| 22 | RW_n | Bus RW_n (A25) |
| 23 | CS2_n | Address decode (directly directly directly low when selected) |
| 24 | CS1 | Address decode (directly directly directly high when selected) or +5V |
| 25 | PHI2 | Bus PHI2 (A26) |
| 26 | D7 | Bus D7 (A24) |
| 27 | D6 | Bus D6 (A23) |
| 28 | D5 | Bus D5 (A22) |
| 29 | D4 | Bus D4 (A21) |
| 30 | D3 | Bus D3 (A20) |
| 31 | D2 | Bus D2 (A19) |
| 32 | D1 | Bus D1 (A18) |
| 33 | D0 | Bus D0 (A17) |
| 34 | RES_n | Bus RESET_n (B1) |
| 35 | RS3 | Bus A3 (A4) |
| 36 | RS2 | Bus A2 (A3) |
| 37 | RS1 | Bus A1 (A2) |
| 38 | RS0 | Bus A0 (A1) |
| 39 | CA2 | Header A pin 19 |
| 40 | CA1 | Header A pin 17 |

---

## Address Decode Logic

### Requirements

The VIA is selected when:
1. A15=1, A14=0, A13=0, A12=0 (address is $8xxx)
2. A11–A8 match jumper settings (slot select)
3. Optionally: PHI2=1 for timing

### Implementation Options

#### Option 1: 74HCT688 Comparator

Uses an 8-bit magnitude comparator to match A15–A8 against jumper settings:

```
        ┌─────────────────┐
  A15 ──┤ P0           Q0 ├── +5V (1)
  A14 ──┤ P1           Q1 ├── GND (0)
  A13 ──┤ P2           Q2 ├── GND (0)
  A12 ──┤ P3           Q3 ├── GND (0)
  A11 ──┤ P4           Q4 ├── J3 jumper
  A10 ──┤ P5           Q5 ├── J2 jumper
   A9 ──┤ P6           Q6 ├── J1 jumper
   A8 ──┤ P7           Q7 ├── J0 jumper
        │                 │
  GND ──┤ G_n            P=Q_n├──► CS2_n (directly low when match)
        └─────────────────┘
```

#### Option 2: Discrete Logic (74HCT00, 74HCT04)

For simpler builds:
- Invert A15 → must be HIGH (A15=1)
- A14, A13, A12 must be LOW → 3-input NOR or NAND
- A11–A8 compared via XOR gates with jumpers

### CS1/CS2_n Connection

| Pin | Connection |
|-----|------------|
| CS1 | Directly directly directly directly directly to +5V (always high) or to PHI2 for timing |
| CS2_n | Address decode output (directly directly directly low when selected) |

---

## Exclusions

This card explicitly does **not** include:

- CPU
- Clock generation
- Memory
- Additional address decoding beyond slot selection

---

## Implementation Notes

### Prototyping Area

The card includes a small prototyping area for custom add-on circuits:

| Parameter | Value |
|-----------|-------|
| Usable Area | Approximately 40 mm × 50 mm |
| Grid | 0.1" (2.54mm) through-hole |
| Power Rails | +5V and GND along edges |

#### Suggested Uses

- Buffer/driver circuits (ULN2803, UDN2981)
- Optocoupler interfaces
- Relay drivers
- LED indicators for port status
- Pull-up/pull-down resistor networks
- Simple glue logic

#### Card Layout

```
             FRONT EDGE (visible to user)
                       ^
+------------------------------------------------------+
|                                                      |
|  [VIA 65C22]           [Proto Area 40x60mm]          |
|  [DIP-40]              o o o o o o o o o o o o       |
|                        o o o o o o o o o o o o       |
|                        o o o o o o o o o o o o       |
|                        o o o o o o o o o o o o       |
|                        o o o o o o o o o o o o       |
|                                                      |
+------------------------------------------------------+  --- DiagModule
|                                         [DIAG]       |      daughter card
|  [74HCT688] [JUMPERS]  [Header A] [Header B]         |      mounts here
|                                         1x8 hdr      |      (piggyback)
+------------------------------------------------------+  ---
|                  DIN 41612 CONNECTOR                 |
+------------------------------------------------------+
                       v
             BACK EDGE (into backplane)

                  <-- 160 mm -->
```

### DiagModule Connector (Optional)

The card includes a 1×8 pin header for an optional [DiagModule daughter card](SPECIFICATION.md#diagmodule-connector-optional). The DiagModule is a small piggyback PCB that mounts vertically above the decode logic, facing the front of the card cage.

#### Connector

| Pin | Signal | Source |
|-----|--------|--------|
| 1 | GND | Ground |
| 2 | VCC | +5V |
| 3 | SLOT0 | J0 jumper |
| 4 | SLOT1 | J1 jumper |
| 5 | SLOT2 | J2 jumper |
| 6 | SLOT3 | J3 jumper |
| 7 | SEL_n | CS2_n from 74HCT688 |
| 8 | GND | Ground |

The DiagModule daughter card (sold/built separately) plugs into this header and displays the configured slot address. See [main specification](SPECIFICATION.md#diagmodule-connector-optional) for daughter card variants (LED or OLED).

*Note: DiagModule is entirely optional. Leave the header unpopulated if not needed.*

### Interrupt Handling

The VIA IRQ_n output is directly connected:
- Connect directly to bus IRQ_n (directly active line)
- The VIA uses open-drain output, compatible with the bus

### Decoupling

- 100 nF ceramic near VIA VDD pin
- 10 µF bulk capacitor on card

### Port Protection (Optional)

For protection against external shorts:
- Series resistors (100Ω–330Ω) on port pins
- Schottky diode clamps to VDD and GND

### Component Suggestions

| Component | Part Number | Quantity |
|-----------|-------------|----------|
| VIA | WDC W65C22S6TPG-14 | 1 |
| DIP Socket | 40-pin machined | 1 |
| Comparator | 74HCT688 | 1 |
| IDC Header | 2×10 0.1" shrouded | 2 |
| Jumper Block | 1×4 with shunts | 1 |
| DiagModule Header | 1×8 0.1" (optional) | 1 |
| Decoupling | 100 nF ceramic | 2 |
| Bulk Cap | 10 µF electrolytic | 1 |
| DIN 41612 | Type C, 96-pin, right-angle | 1 |

### Schematic Block Diagram

```
                       ┌─────────────────┐
   A15-A8 ────────────>│  Address Decode │
   Jumpers J0-J3 ─────>│   (74HCT688)    │
                       │                 │
                       │      CS2n ─────────┐
                       └─────────────────┘  │
                                            v
                       ┌─────────────────────────────┐
   A0-A3 ─────────────>│ RS0-RS3                     │
   D0-D7 <────────────>│ D0-D7      WDC 65C22 VIA    │
   R/Wn ──────────────>│ R/Wn                        │
   PHI2 ──────────────>│ PHI2             PA0-7 ────────> Header A
   RESETn ────────────>│ RESn             CA1,2 ────────> 
                       │                             │
   IRQn <──────────────│ IRQn             PB0-7 ────────> Header B
                       │                  CB1,2 ────────>
                       └─────────────────────────────┘
   +5V, GND
```

---

## Example Usage (6502 Code)

```asm
; VIA at default slot 0: $8000

VIA_BASE = $8000
VIA_ORB  = VIA_BASE + $0    ; Port B data
VIA_ORA  = VIA_BASE + $1    ; Port A data
VIA_DDRB = VIA_BASE + $2    ; Port B direction
VIA_DDRA = VIA_BASE + $3    ; Port A direction

; Initialize Port A as output, Port B as input
init_via:
    LDA #$FF
    STA VIA_DDRA        ; Port A all outputs
    LDA #$00
    STA VIA_DDRB        ; Port B all inputs
    RTS

; Write value to Port A
write_porta:
    STA VIA_ORA
    RTS

; Read value from Port B
read_portb:
    LDA VIA_ORB
    RTS
```

---

## Revision History

| Version | Date | Changes |
|---------|------|---------|
| 0.3 | 2026-01 | DiagModule now piggyback daughter card; more proto area |
| 0.2 | 2026-01 | Added optional DiagModule with USB-C and 14-seg LED/OLED display |
| 0.1 | 2026-01 | Initial draft |

