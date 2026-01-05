# 3.3V Prototype Card

> **Version 0.3 Draft**

## Purpose

The 3.3V Prototype card provides a large prototyping area for circuits operating at 3.3V logic levels. It uses extended depth (220mm) to maximize prototyping space. The card includes bidirectional level shifters to safely interface 3.3V devices with the 5V system bus, making it ideal for modern sensors, displays, and microcontrollers.

---

## Requirements

### Physical

| Parameter | Value |
|-----------|-------|
| Board Format | Eurocard 3U, extended depth |
| Board Dimensions | 160 mm × 220 mm |

### Prototyping Area

| Parameter | Value |
|-----------|-------|
| Grid | 0.1" (2.54mm) through-hole |
| Usable Area | Approximately 140 mm × 160 mm |
| Pad Style | Plated through-hole, individual pads |
| Logic Level | 3.3V throughout proto area |
| Power Rails | +3.3V and GND along edges |

### Level Shifting

| Parameter | Value |
|-----------|-------|
| Bus Side | 5V TTL |
| Proto Side | 3.3V LVCMOS |
| Data Bus | Bidirectional (directly controlled) |
| Address/Control | Unidirectional (5V → 3.3V) |
| Shifter ICs | 74LVC245 or equivalent |

### Address Decoding

Per the [I/O Address Map](SPECIFICATION.md#io-address-map), this card uses jumper-selectable slot addressing:

| Parameter | Value |
|-----------|-------|
| Default Slot | 4 ($8400–$84FF) |
| Slot Range | 0–15 (jumper selectable) |
| Sub-decode | 8 × 32-byte regions via 74LVC138 |

#### Slot Jumper Configuration

| Jumper | Address Bit | Default |
|--------|-------------|---------|
| J3 | A11 | Open (0) |
| J2 | A10 | Closed (1) |
| J1 | A9 | Open (0) |
| J0 | A8 | Open (0) |

**Default: Slot 4 = $8400** (J2 closed)

### Bus Interface

| Signal | Pin(s) | Direction | Level Shifted |
|--------|--------|-----------|---------------|
| A0–A7 | A1–A8 | Input | Yes (5V → 3.3V) |
| A8–A15 | A9–A16 | Input | For decode only |
| D0–D7 | A17–A24 | Bidirectional | Yes (5V ↔ 3.3V) |
| RW_n | A25 | Input | Yes (5V → 3.3V) |
| PHI2 | A26 | Input | Yes (5V → 3.3V) |
| RESET_n | B1 | Input | Yes (5V → 3.3V) |
| IRQ_n | B2 | Output | Yes (3.3V → 5V, open-drain) |
| NMI_n | B3 | Output | Yes (3.3V → 5V, open-drain) |
| +5V | C1–C6 | Power | Input to LDO |
| +3.3V | C7–C10 | Power | Or generate locally |
| GND | A29–A32 | Power | Common ground |

### Power

| Requirement | Value |
|-------------|-------|
| Input Voltage | +5V from backplane |
| 3.3V Source | Onboard LDO regulator |
| 3.3V Capacity | 500 mA (typical LDO) |
| Current Draw | Depends on user circuit |

---

## Level Shifter Architecture

### Data Bus (Bidirectional)

The data bus uses 74LVC245 configured for bidirectional operation:

```
        5V Side                    3.3V Side
        ───────                    ─────────
                    ┌─────────┐
   D0 (5V) ◄───────►│         │◄───────► D0 (3.3V)
   D1 (5V) ◄───────►│ 74LVC245│◄───────► D1 (3.3V)
   D2 (5V) ◄───────►│         │◄───────► D2 (3.3V)
   D3 (5V) ◄───────►│   VCC=  │◄───────► D3 (3.3V)
   D4 (5V) ◄───────►│   3.3V  │◄───────► D4 (3.3V)
   D5 (5V) ◄───────►│         │◄───────► D5 (3.3V)
   D6 (5V) ◄───────►│   DIR ◄─┼───────── RW_n (directly directly)
   D7 (5V) ◄───────►│   OE_n ◄──┼───────── SLOT_SEL_n
                    └─────────┘
```

**Direction Control:**
- RW_n = 1 (Read): Data flows B→A (3.3V proto → 5V bus)
- RW_n = 0 (Write): Data flows A→B (5V bus → 3.3V proto)

*Note: 74LVC245 is 5V-tolerant on inputs when VCC=3.3V*

### Address & Control (Unidirectional)

Address and control signals only flow from bus to proto area:

```
        5V Side                    3.3V Side
        ───────                    ─────────
                    ┌─────────┐
   A0 (5V) ────────►│         │────────► A0 (3.3V)
   A1 (5V) ────────►│ 74LVC245│────────► A1 (3.3V)
   A2 (5V) ────────►│         │────────► A2 (3.3V)
   A3 (5V) ────────►│  VCC=   │────────► A3 (3.3V)
   A4 (5V) ────────►│  3.3V   │────────► A4 (3.3V)
   A5 (5V) ────────►│         │────────► A5 (3.3V)
   A6 (5V) ────────►│  DIR=0  │────────► A6 (3.3V)
   A7 (5V) ────────►│  OE_n=GND │────────► A7 (3.3V)
                    └─────────┘

                    ┌─────────┐
   RW_n (5V)────────►│ 74LVC245│────────► RW_n (3.3V)
   PHI2 (5V) ────────►│ (partial│────────► PHI2 (3.3V)
   RESET_n (5V)──────►│  use)   │────────► RESET_n (3.3V)
                    └─────────┘
```

### Interrupt Outputs (3.3V → 5V)

For IRQ_n and NMI_n directly directly connection from 3.3V circuits:

```
   Proto IRQ_n (3.3V) ──┬──[4.7kΩ]──► +5V
                      │
                      └──► Bus IRQ_n (B2)
```

Use 3.3V-tolerant directly-drain/directly-collector outputs, pulled up to 5V on the bus side.

---

## Address Decode Architecture

### Slot Selection

Uses 74LVC688 (3.3V) or 74HCT688 (5V side) comparator:

| Chip | Power | Notes |
|------|-------|-------|
| 74HCT688 | 5V | Before level shift, directly compares 5V address |
| 74LVC688 | 3.3V | After level shift, requires shifted address |

*Recommendation: Use 74HCT688 on 5V side for simpler design.*

### Sub-Address Decode (74LVC138)

Operates at 3.3V, divides slot into 8 regions:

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
        (All signals at 3.3V)
```

---

## Connectors

### Proto Area Signal Header

A 2×20 pin header at 3.3V levels:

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
| 31 | +3.3V | 32 | +3.3V |
| 33 | GND | 34 | GND |
| 35 | GND | 36 | GND |
| 37 | GND | 38 | GND |
| 39 | +5V | 40 | +5V |

*Note: All signals except +5V are at 3.3V levels.*

### I²C / Qwiic Connector (Optional)

| Pin | Signal |
|-----|--------|
| 1 | GND |
| 2 | +3.3V |
| 3 | SDA |
| 4 | SCL |

---

## Exclusions

This card explicitly does **not** include:

- Pre-wired peripheral devices
- High-speed signals (optimized for ≤8 MHz)
- Accent-accent protection (user responsibility)

---

## Implementation Notes

### 3.3V Regulator

| Component | Value |
|-----------|-------|
| Type | LDO (Low dropout) |
| Output | 3.3V |
| Capacity | 500 mA minimum |
| Example | AMS1117-3.3, LD1117-3.3 |

Include input and output capacitors per LDO datasheet (typically 10µF each).

### Level Shifter Selection

| Chip | Package | Notes |
|------|---------|-------|
| 74LVC245 | DIP-20, SOIC-20 | 5V-tolerant, bidirectional |
| 74LVCH245 | DIP-20, SOIC-20 | With bus-hold |
| TXS0108E | TSSOP-20 | Auto-direction, slower |

*74LVC245 recommended for simplicity and availability in DIP.*

### Card Layout (Extended Depth)

```
             FRONT EDGE (visible to user)
                       ^
+------------------------------------------------------+
|  +3.3V RAIL                                          |
|  o o o o o o o o o o o o o o o o o o o o o o o o     |
+------------------------------------------------------+
|                                                      |
|  o o o o o o o o o o o o o o o o o o o o o o o o     |
|  o o o o o o o o o o o o o o o o o o o o o o o o     |
|  o o o o o o o o o o o o o o o o o o o o o o o o     |
|  o o o o o o o o o o o o o o o o o o o o o o o o     |
|                                                      |
|       FULL-WIDTH 3.3V PROTOTYPING AREA               |
|              (~140 x 160 mm)                         |
|                                                      |
|  o o o o o o o o o o o o o o o o o o o o o o o o     |
|  o o o o o o o o o o o o o o o o o o o o o o o o     |
|  o o o o o o o o o o o o o o o o o o o o o o o o     |
|  o o o o o o o o o o o o o o o o o o o o o o o o     |
|                                                      |
+------------------------------------------------------+
|  GND RAIL                                            |
|  o o o o o o o o o o o o o o o o o o o o o o o o     |
+------------------------------------------------------+  --- DiagModule
|                                         [DIAG]       |      daughter card
|  [LDO] [74LVC245x3] [74HCT688] [138] [JUMPERS] [HDR] |      mounts here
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
| 2 | VCC | +3.3V (from LDO) |
| 3 | SLOT0 | J0 jumper |
| 4 | SLOT1 | J1 jumper |
| 5 | SLOT2 | J2 jumper |
| 6 | SLOT3 | J3 jumper |
| 7 | SEL_n | SLOT_SEL_n from 74HCT688 |
| 8 | GND | Ground |

The DiagModule daughter card (sold/built separately) plugs into this header and displays the configured slot address. See [main specification](SPECIFICATION.md#diagmodule-connector-optional) for daughter card variants (LED or OLED).

*Note: DiagModule connector provides 3.3V. Use 3.3V-compatible DiagModule variant.*

### Component Suggestions

| Component | Part Number | Quantity |
|-----------|-------------|----------|
| 3.3V LDO | AMS1117-3.3 | 1 |
| Level Shifter (data) | 74LVC245 | 1 |
| Level Shifter (addr) | 74LVC245 | 1 |
| Level Shifter (ctrl) | 74LVC245 | 1 (partial) |
| Slot Comparator | 74HCT688 | 1 |
| Decoder | 74LVC138 | 1 |
| Jumper Block | 1×4 with shunts | 1 |
| Proto Header | 2×20 0.1" | 1 |
| DiagModule Header | 1×8 0.1" (optional) | 1 |
| Decoupling | 100 nF ceramic | 8 |
| LDO Input Cap | 10 µF ceramic | 1 |
| LDO Output Cap | 10 µF ceramic | 1 |
| DIN 41612 | Type C, 96-pin, right-angle | 1 |

### Schematic Block Diagram

```
   +5V ────────┬──────────────────────────────────────────>
               │
               v
          ┌─────────┐
          │   LDO   │
          │  3.3V   │
          └────┬────┘
               │
               v +3.3V
   ┌───────────┴──────────────────────────────────────────┐
   │                                                      │
   │  ┌────────────┐  ┌────────────┐  ┌────────────┐      │
   │  │  74LVC245  │  │  74LVC245  │  │  74LVC245  │      │
   │  │  Data Bus  │  │  Address   │  │  Control   │      │
   │  │  (Bidir)   │  │ (5V>3.3V)  │  │ (5V>3.3V)  │      │
   │  └─────┬──────┘  └─────┬──────┘  └─────┬──────┘      │
   │        │               │               │             │
   │        v               v               v             │
   │  ┌───────────────────────────────────────────────┐   │
   │  │              PROTO AREA (3.3V)                │   │
   │  └───────────────────────────────────────────────┘   │
   │                                                      │
   └──────────────────────────────────────────────────────┘

   D0-D7 (5V) <────────────────────────────> Data Shifter
   A0-A7 (5V) ─────────────────────────────> Addr Shifter
   R/Wn, PHI2, RESETn (5V) ────────────────> Ctrl Shifter
```

---

## Revision History

| Version | Date | Changes |
|---------|------|---------|
| 0.3 | 2026-01 | DiagModule now piggyback daughter card; full-width proto area restored |
| 0.2 | 2026-01 | Revised layout: DiagModule at front-right, added USB-C, 14-seg LED option |
| 0.1 | 2026-01 | Initial draft |

