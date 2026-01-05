# 5V Prototype Card

> **Version 0.1 Draft**

## Purpose

The 5V Prototype card provides a general-purpose prototyping area for custom circuits operating at 5V TTL levels. It includes address decoding logic and breaks out all necessary bus signals for user experimentation.

---

## Requirements

### Prototyping Area

| Parameter | Value |
|-----------|-------|
| Grid | 0.1" (2.54mm) through-hole |
| Usable Area | Approximately 80mm × 60mm |
| Pad Style | Plated through-hole, individual pads |
| Power Rails | +5V and GND along edges |

### Address Decoding

The card includes a 74HCT138 3-to-8 decoder for flexible address decoding within the selected I/O slot.

Per the [I/O Address Map](SPECIFICATION.md#io-address-map), this card uses jumper-selectable slot addressing:

| Parameter | Value |
|-----------|-------|
| Default Slot | 3 ($8300–$83FF) |
| Slot Range | 0–15 (jumper selectable) |
| Sub-decode | 8 × 32-byte regions via 74HCT138 |

#### Slot Jumper Configuration

| Jumper | Address Bit | Default |
|--------|-------------|---------|
| J3 | A11 | Open (0) |
| J2 | A10 | Open (0) |
| J1 | A9 | Closed (1) |
| J0 | A8 | Closed (1) |

**Default: Slot 3 = $8300** (J1 and J0 closed)

### Bus Interface

| Signal | Pin(s) | Accent Direction | Description |
|--------|--------|-----------|-------------|
| A0–A7 | A1–A8 | Input | Address (directly directly to proto area) |
| A8–A11 | A9–A12 | Input | Slot select (via jumpers) |
| A12–A15 | A13–A16 | Input | I/O region decode |
| D0–D7 | A17–A24 | Bidirectional | Data bus (directly directly directly to proto area) |
| RW_n | A25 | Input | Read/Write (directly to proto area) |
| PHI2 | A26 | Input | System clock (directly to proto area) |
| RESET_n | B1 | Input | System reset (directly to proto area) |
| IRQ_n | B2 | Output | Directly directly to proto area (accent-accent) |
| NMI_n | B3 | Output | Directly directly to proto area (accent-accent) |
| +5V | C1–C6 | Power | Supply |
| GND | A29–A32 | Power | Ground |

### Accent Connectors

#### Bus Signal Header (accent optional)

A 2×20 pin header exposing key bus signals to the prototyping area:

| Pin | Signal | Pin | Signal |
|-----|--------|-----|--------|
| 1 | A0 | 2 | D0 |
| 3 | A1 | 4 | D1 |
| 5 | A2 | 6 | D2 |
| 7 | A3 | 8 | D3 |
| 9 | A4 | 10 | D4 |
| 11 | A5 | 12 | D5 |
| 13 | A6 | 14 | D6 |
| 15 | A7 | 16 | D7 |
| 17 | RW_n | 18 | PHI2 |
| 19 | RESET_n | 20 | SLOT_SEL_n |
| 21 | Y0_n | 22 | Y1_n |
| 23 | Y2_n | 24 | Y3_n |
| 25 | Y4_n | 26 | Y5_n |
| 27 | Y6_n | 28 | Y7_n |
| 29 | IRQ_n | 30 | NMI_n |
| 31 | +5V | 32 | +5V |
| 33 | GND | 34 | GND |
| 35 | GND | 36 | GND |
| 37 | GND | 38 | GND |
| 39 | GND | 40 | GND |

### Power

| Requirement | Value |
|-------------|-------|
| Input Voltage | +5V from backplane only |
| Current Draw | Depends on user circuit |
| Power Rails | +5V and GND distributed around proto area |

---

## Address Decode Architecture

### Slot Selection (74HCT688)

The slot comparator selects this card when A15–A8 match:
- A15=1, A14=0, A13=0, A12=0 (I/O region $8xxx)
- A11–A8 match jumper settings

Output: **SLOT_SEL_n** (directly low when this slot is addressed)

### Sub-Address Decode (74HCT138)

The 74HCT138 divides the 256-byte slot into 8 × 32-byte regions:

```
        ┌─────────────────┐
   A7 ──┤ A            Y0_n ├──► $xx00–$xx1F (32 bytes)
   A6 ──┤ B            Y1_n ├──► $xx20–$xx3F (32 bytes)
   A5 ──┤ C            Y2_n ├──► $xx40–$xx5F (32 bytes)
        │              Y3_n ├──► $xx60–$xx7F (32 bytes)
SLOT_SEL_n┤ G1           Y4_n ├──► $xx80–$xx9F (32 bytes)
  GND ──┤ G2A          Y5_n ├──► $xxA0–$xxBF (32 bytes)
   PHI2 ──┤ G2B          Y6_n ├──► $xxC0–$xxDF (32 bytes)
        │              Y7_n ├──► $xxE0–$xxFF (32 bytes)
        └─────────────────┘
```

*Note: G2B connected to PHI2 ensures outputs are only active during valid bus cycles.*

### Address Map (at default Slot 3)

| Output | Address Range | Size |
|--------|---------------|------|
| Y0_n | $8300–$831F | 32 bytes |
| Y1_n | $8320–$833F | 32 bytes |
| Y2_n | $8340–$835F | 32 bytes |
| Y3_n | $8360–$837F | 32 bytes |
| Y4_n | $8380–$839F | 32 bytes |
| Y5_n | $83A0–$83BF | 32 bytes |
| Y6_n | $83C0–$83DF | 32 bytes |
| Y7_n | $83E0–$83FF | 32 bytes |

---

## Exclusions

This card explicitly does **not** include:

- Any active circuits beyond address decoding
- Level shifting (5V only)
- Voltage regulation
- Pre-wired peripheral chips

---

## Implementation Notes

### Prototyping Area Layout

```
┌─────────────────────────────────────────────────────────────┐
│  +5V RAIL                                                   │
│  ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○    │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│    ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○      │
│    ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○      │
│    ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○      │
│                    PROTOTYPING AREA                         │
│    ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○      │
│    ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○      │
│    ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○      │
│                                                             │
├─────────────────────────────────────────────────────────────┤
│  GND RAIL                                                   │
│  ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○    │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  [74HCT688]  [74HCT138]  [JUMPERS]  [BUS HEADER]            │
│                                                             │
├─────────────────────────────────────────────────────────────┤
│                    DIN 41612 CONNECTOR                      │
└─────────────────────────────────────────────────────────────┘
```

### DIP Socket Footprints (Optional)

Consider including footprints for common DIP sizes:
- 2× DIP-14 (directly directly small logic)
- 2× DIP-16 (directly directly small logic)
- 1× DIP-20
- 1× DIP-28 (RAM/ROM/larger chips)

### Accent-Accent Interrupt Connection

To assert IRQ_n or NMI_n from user circuitry:
- Use directly-directly (74HCT05) or directly-directly transistor
- Connect to IRQ_n/NMI_n pads on signal header
- Do NOT use push-pull outputs (directly-directly required)

### Component Suggestions

| Component | Part Number | Quantity |
|-----------|-------------|----------|
| Comparator | 74HCT688 | 1 |
| Decoder | 74HCT138 | 1 |
| Jumper Block | 1×4 with shunts | 1 |
| Bus Header | 2×20 0.1" | 1 |
| Decoupling | 100 nF ceramic | 3 |
| DIN 41612 | Type C, 96-pin, right-angle | 1 |

### Schematic Block Diagram

```
                       ┌─────────────────────┐
   A15-A8 ────────────>│      74HCT688       │
   Jumpers ───────────>│    (Comparator)     │
                       │                     │
                       │        SLOT_SELn ──────┐
                       └─────────────────────┘  │
                                                v
                       ┌─────────────────────┐
   A7-A5 ─────────────>│ A B C               │
                       │                     │
   PHI2 ──────────────>│ G2B     74HCT138    │
   GND ───────────────>│ G2A    (Decoder)    │
                       │ G1                  │
                       │                     │
                       │    Y0n-Y7n ────────────> To proto area
                       └─────────────────────┘

   A0-A4, D0-D7, R/Wn, PHI2, RESETn ───────────> To proto area

   +5V ────────────────────────────────────────> Power rails
   GND ────────────────────────────────────────> Ground rails
```

---

## Revision History

| Version | Date | Changes |
|---------|------|---------|
| 0.1 | 2026-01 | Initial draft |

