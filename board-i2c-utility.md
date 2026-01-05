# I²C Utility Card

> **Version 0.4 Draft**

## Purpose

The I²C Utility card provides a bridge between the 65x Bus and I²C peripheral devices. An onboard microcontroller handles I²C communication, presenting a simple mailbox interface to the 6502 CPU. This offloads timing-critical I²C operations from the main processor.

The card uses extended depth (220mm) to provide a large prototyping area for custom I²C-related circuits in addition to the core bridge functionality.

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
| Usable Area | Approximately 100 mm × 140 mm |
| Pad Style | Plated through-hole, individual pads |
| Power Rails | +5V, +3.3V, and GND along edges |

The extended depth provides room for both the I²C bridge circuitry and a general-purpose prototyping area for custom I²C-related circuits or additional logic.

### Card Layout

```
             FRONT EDGE (visible to user)
                       ^
+------------------------------------------------------+
|  +5V rail   +3.3V rail                               |
|  o o o o o o o o o o o o o o o o o o o o o o o o     |
+------------------------------------------------------+
|                                                      |
|  o o o o o o o o o o o o o o o o o o o o o o o o     |
|  o o o o o o o o o o o o o o o o o o o o o o o o     |
|  o o o o o o o o o o o o o o o o o o o o o o o o     |
|  o o o o o o o o o o o o o o o o o o o o o o o o     |
|                                                      |
|         FULL-WIDTH PROTOTYPING AREA                  |
|              (~100 x 140 mm)                         |
|                                                      |
|  o o o o o o o o o o o o o o o o o o o o o o o o     |
|  o o o o o o o o o o o o o o o o o o o o o o o o     |
|  o o o o o o o o o o o o o o o o o o o o o o o o     |
|  o o o o o o o o o o o o o o o o o o o o o o o o     |
|                                                      |
+------------------------------------------------------+  --- DiagModule
|                                         [DIAG]       |      daughter card
|  +-------+ +----------+ +------+ [Qwiic] [Debug]     |      mounts here
|  | Addr  | | Mailbox  | | MCU  |         1x8 hdr     |      (piggyback)
|  | Decode| | Logic    | |(I2C) |                     |
|  +-------+ +----------+ +------+                     |
|                                                      |
|  [J3 J2 J1 J0]  Slot Select Jumpers                  |
|                                                      |
+------------------------------------------------------+  ---
|                  DIN 41612 CONNECTOR                 |
+------------------------------------------------------+
                       v
             BACK EDGE (into backplane)

                  <-- 160 mm -->
```

### Architecture

| Component | Description |
|-----------|-------------|
| MCU | Microcontroller acting as I²C master |
| Mailbox | Shared registers for 6502 ↔ MCU communication |
| I²C Port | External connector for I²C peripherals |

```
┌─────────────┐     ┌──────────────┐     ┌─────────────┐
│   65C02     │<───>│   Mailbox    │<───>│     MCU     │<───> I2C Devices
│   (Bus)     │     │  Registers   │     │  (Master)   │
└─────────────┘     └──────────────┘     └─────────────┘
```

### MCU Requirements

| Requirement | Value |
|-------------|-------|
| I²C Support | Hardware I²C master |
| Voltage | 3.3V or 5V tolerant |
| Interface | 8-bit parallel to mailbox registers |
| Speed | Fast enough for 100 kHz I²C |

#### Suggested MCUs

| Part | Package | Notes |
|------|---------|-------|
| RP2040 | QFN-56 | Dual-core, flexible, 3.3V |
| ATmega328P | DIP-28 | Arduino-compatible, 5V |
| ATtiny1614 | SOIC-14 | Small, modern AVR |
| STM32F0 | LQFP-32 | ARM Cortex-M0, capable |

### I²C Interface

| Requirement | Value |
|-------------|-------|
| Voltage Level | 3.3V |
| Pull-ups | On this card (2.2kΩ–4.7kΩ) |
| Speed | 100 kHz (standard mode) |
| Topology | Single master (this card) |
| Connector | Qwiic / Stemma QT (JST-SH 4-pin) |

### Bus Interface

This card connects to the following signals per the [main specification](SPECIFICATION.md):

| Signal | Pin(s) | Direction | Description |
|--------|--------|-----------|-------------|
| A0–A15 | A1–A16 | Input | Address bus (for mailbox decode) |
| D0–D7 | A17–A24 | Bidirectional | Data bus |
| RW_n | A25 | Input | Read/Write control |
| PHI2 | A26 | Input | System clock |
| RESET_n | B1 | Input | System reset |
| IRQ_n | B2 | Output | Interrupt to CPU (directly active) |
| I2C_SCL | B6 | Output | I²C clock (directly active) |
| I2C_SDA | B7 | Bidirectional | I²C data |
| GND | A29–A32 | Power | Ground |
| +5V | C1–C6 | Power | Main supply |
| +3.3V | C7–C10 | Power | I²C supply (or generate locally) |

### Mailbox Registers

The mailbox provides a simple register interface for the 6502:

| Offset | Register | R/W | Description |
|--------|----------|-----|-------------|
| $00 | STATUS | R | Status flags |
| $01 | COMMAND | W | Command byte |
| $02 | ADDR | W | I²C device address (7-bit) |
| $03 | COUNT | R/W | Byte count |
| $04–$0F | DATA[0–11] | R/W | Data buffer (12 bytes) |

#### Status Register (Read)

| Bit | Name | Description |
|-----|------|-------------|
| 7 | BUSY | 1 = MCU is processing a command |
| 6 | ERROR | 1 = Last command had an error |
| 5 | ACK | 1 = Device acknowledged |
| 4–0 | — | Reserved |

#### Command Register (Write)

| Value | Command | Description |
|-------|---------|-------------|
| $00 | NOP | No operation |
| $01 | WRITE | Write COUNT bytes to I²C device |
| $02 | READ | Read COUNT bytes from I²C device |
| $03 | WRITE_READ | Write then read (combined transaction) |
| $04 | SCAN | Scan for devices (result in DATA) |

### Address Selection

Per the [I/O Address Map](SPECIFICATION.md#io-address-map), this card uses jumper-selectable addressing:

| Parameter | Value |
|-----------|-------|
| Default Slot | 2 ($8200–$82FF) |
| Slot Range | 0–15 (jumper selectable) |
| Registers Used | 16 bytes ($x0–$xF) |

#### Jumper Configuration

| Jumper | Address Bit | Default |
|--------|-------------|---------|
| J3 | A11 | Open (0) |
| J2 | A10 | Open (0) |
| J1 | A9 | Closed (1) |
| J0 | A8 | Open (0) |

**Default: Slot 2 = $8200** (J1 closed)

To select a different slot, close jumpers according to the [main specification](SPECIFICATION.md#address-decode-jumpers).

### Address Decode Logic

The mailbox is selected when:
1. A15=1, A14=0, A13=0, A12=0 (address is $8xxx)
2. A11–A8 match jumper settings (slot select)
3. A7–A4 = 0 (first 16 bytes of slot)

Use 74HCT688 comparator or equivalent logic for decode

### Power

| Requirement | Value |
|-------------|-------|
| Input Voltage | +5V from backplane |
| +3.3V | Generated onboard (LDO) or from backplane |
| Current Draw | < 100 mA |

---

## External Connectors

### I²C Port (Qwiic / Stemma QT)

| Pin | Signal | Description |
|-----|--------|-------------|
| 1 | GND | Ground |
| 2 | +3.3V | Power for I²C devices |
| 3 | SDA | I²C data |
| 4 | SCL | I²C clock |

Use JST-SH 4-pin connector for Qwiic/Stemma QT compatibility.

### Optional Debug Header

| Pin | Signal | Description |
|-----|--------|-------------|
| 1 | GND | Ground |
| 2 | TX | MCU UART TX (for debugging) |
| 3 | RX | MCU UART RX |
| 4 | RST | MCU reset |

---

## Exclusions

This card explicitly does **not** include:

- Direct CPU bus timing interaction beyond mailbox access
- Complex address decoding (beyond mailbox region)
- Acting as bus master / DMA
- High-speed I²C (400 kHz or faster)
- I²C slave mode

---

## Implementation Notes

### Prototyping Area Usage

The extended depth (220mm) provides approximately 100 × 140 mm of prototyping space. Suggested uses:

- Additional I²C buffer/multiplexer circuits
- Custom I²C device interfaces
- Signal conditioning for sensors
- LED indicators or display modules
- Additional Qwiic/Stemma QT connectors

The prototyping area has access to:
- +5V and GND power rails
- +3.3V from the onboard LDO
- Directly wired to MCU GPIO (if desired)

### DiagModule Connector (Optional)

The card includes a 1×8 pin header for an optional [DiagModule daughter card](SPECIFICATION.md#diagmodule-connector-optional). The DiagModule is a small piggyback PCB that mounts vertically above the decode logic, facing the front of the card cage.

#### Connector

| Pin | Signal | Source |
|-----|--------|--------|
| 1 | GND | Ground |
| 2 | VCC | +5V (or +3.3V from LDO) |
| 3 | SLOT0 | J0 jumper |
| 4 | SLOT1 | J1 jumper |
| 5 | SLOT2 | J2 jumper |
| 6 | SLOT3 | J3 jumper |
| 7 | SEL_n | Mailbox select from 74HCT688 |
| 8 | GND | Ground |

The DiagModule daughter card (sold/built separately) plugs into this header and displays the configured slot address. See [main specification](SPECIFICATION.md#diagmodule-connector-optional) for daughter card variants (LED or OLED).

*Note: DiagModule is entirely optional. Leave the header unpopulated if not needed.*

### Level Shifting

If using a 5V MCU with 3.3V I²C:
- Use level shifter (e.g., TXS0102, BSS138 circuit)
- Or use 3.3V-tolerant MCU with 5V I/O

If using a 3.3V MCU:
- MCU I/O is directly compatible with I²C
- Bus interface to 65x may need 5V tolerance or level shifting

### Mailbox Implementation Options

1. **Dual-Port SRAM**
   - Example: IDT7130 (1 KB dual-port)
   - Clean hardware solution, more complex

2. **Directly active Latches**
   - 74HCT574 (octal latch) for data
   - 74HCT245 for bidirectional data
   - MCU polls or uses interrupt

3. **MCU Direct I/O**
   - MCU GPIO directly interfaces to bus
   - Requires fast MCU response
   - Simplest for small mailboxes

### Interrupt Generation

The card can assert IRQ_n when:
- I²C transaction completes
- Error condition occurs
- Data is available

Use open-collector output to allow multiple interrupt sources.

### Firmware Responsibilities

The MCU firmware handles:
- Parsing commands from mailbox
- Performing I²C transactions
- Error handling and timeouts
- Updating status register
- Optional: device discovery, caching

### Component Suggestions

| Component | Part Number | Quantity |
|-----------|-------------|----------|
| MCU (I²C Bridge) | RP2040 or ATmega328P | 1 |
| Address Comparator | 74HCT688 | 1 |
| Jumper Block | 1×4 with shunts | 1 |
| 3.3V LDO | AMS1117-3.3 or similar | 1 |
| Level Shifter | TXS0102 | 1 (if needed) |
| Qwiic Connector | JST-SH 4-pin | 1–2 |
| DiagModule Header | 1×8 0.1" (optional) | 1 |
| Decoupling | 100 nF ceramic | 4–5 |
| Decoupling | 10 µF | 2 |
| I²C Pull-ups | 4.7kΩ | 2 |
| DIN 41612 | Type C, 96-pin, right-angle | 1 |

### Example Usage (6502 Code)

```asm
; Read 2 bytes from I²C device at address $50
; I²C card at default slot 2 = $8200

I2C_BASE    = $8200
I2C_STATUS  = I2C_BASE + 0
I2C_COMMAND = I2C_BASE + 1
I2C_ADDR    = I2C_BASE + 2
I2C_COUNT   = I2C_BASE + 3
I2C_DATA    = I2C_BASE + 4

CMD_READ    = $02

read_i2c:
    ; Wait for not busy
@wait:
    LDA I2C_STATUS
    BMI @wait           ; Bit 7 = BUSY

    ; Set device address
    LDA #$50
    STA I2C_ADDR

    ; Set byte count
    LDA #2
    STA I2C_COUNT

    ; Issue read command
    LDA #CMD_READ
    STA I2C_COMMAND

    ; Wait for completion
@wait2:
    LDA I2C_STATUS
    BMI @wait2

    ; Check for error
    AND #$40            ; Bit 6 = ERROR
    BNE @error

    ; Read data
    LDA I2C_DATA        ; First byte
    STA result
    LDA I2C_DATA+1      ; Second byte
    STA result+1
    RTS

@error:
    ; Handle error
    RTS
```

---

## Revision History

| Version | Date | Changes |
|---------|------|---------|
| 0.4 | 2026-01 | DiagModule now piggyback daughter card; full-width proto area |
| 0.3 | 2026-01 | Added optional DiagModule with USB-C and 14-seg LED/OLED display |
| 0.2 | 2026-01 | Extended to 220mm depth, added prototyping area |
| 0.1 | 2026-01 | Initial draft |

