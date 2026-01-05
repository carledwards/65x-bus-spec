# 65x Bus Specification

> **Version 0.1 Draft** — This specification is a work in progress.

A modular backplane bus specification for WDC 65C02 based computer systems. This project defines a standardized bus architecture using Eurocard 3U format boards with DIN 41612 connectors.

## Specifications

- **[Bus Specification](SPECIFICATION.md)** — Core bus architecture, pin mapping, electrical requirements, and bus rules

### Board Specifications

| Board | Description |
|-------|-------------|
| [Backplane](board-backplane.md) | 6-slot passive backplane with power input |
| [Monitor/Breakout](board-monitor-breakout.md) | Passive bus monitoring with IDC headers for logic analyzers |
| [Clock + Reset](board-clock-reset.md) | System clock generation and reset supervisor |
| [CPU Card](board-cpu.md) | WDC 65C02 processor card |
| [ROM/RAM](board-rom-ram.md) | System memory (SRAM + ROM/Flash) |
| [VIA I/O](board-via-io.md) | 65C22 VIA parallel I/O with dual port headers |
| [I²C Utility](board-i2c-utility.md) | MCU-based I²C bridge with mailbox registers |
| [5V Prototype](board-prototype-5v.md) | 5V prototyping card with address decode |
| [3.3V Prototype](board-prototype-3v3.md) | 3.3V prototyping card with level shifters |

## Project Status

This specification is in early draft form (v0.1). The goal is to provide a foundation for building modular 6502-family computers with a well-defined, passive backplane architecture.

## License

This specification is licensed under the **Creative Commons Attribution 4.0 International License (CC-BY-4.0)**.

You are free to implement this specification in hardware or software, including for commercial purposes, provided attribution is given.
