# NeonCore

<div align="center">

<img src="images/Board.png" alt="NeonCore PCB" width="750"/>

### RP2040 Cyberpunk Development Badge

A custom-designed cyberpunk-inspired embedded development badge featuring an RP2040 microcontroller, vibrant RGB lighting, OLED graphics, rechargeable battery management, and an expandable hardware platform for interactive applications.

</div>

---

# Overview

NeonCore is a compact RP2040-powered embedded development badge that blends functional electronics with artistic PCB design. Designed entirely in KiCad, the board serves as both a programmable development platform and a visually distinctive cyberpunk-themed badge.

The project integrates a graphical OLED display, addressable RGB LEDs, rechargeable Li-Po battery management, external flash memory, and user peripherals into a portable hardware platform suitable for embedded development, demonstrations, and maker projects.

---

# Features

- RP2040 Dual-Core Cortex-M0+ Microcontroller
- USB Type-C Programming & Power
- Rechargeable Li-Po Battery Support
- MCP73831 Battery Charging Circuit
- ME6211 3.3V Low-Dropout Regulator
- 1.3" OLED Display Interface
- 16 × SK6812 Mini Addressable RGB LEDs
- External QSPI Flash Memory
- Onboard Buzzer
- Hardware Power Switch
- GPIO Expansion Headers
- Custom Cyberpunk PCB Artwork
- Manufacturing Ready Design

---

# PCB Preview

## Board Layout

<img src="images/Board.png" alt="NeonCore PCB Layout" width="750"/>

---

# Hardware Specifications

| Component | Description |
|------------|-------------|
| MCU | RP2040 Dual-Core Cortex-M0+ |
| Programming Interface | USB Type-C |
| Display | 1.3" OLED |
| RGB Lighting | 16 × SK6812 Mini LEDs |
| External Storage | QSPI Flash |
| Battery | 3.7V Li-Po |
| Charging IC | MCP73831 |
| Voltage Regulator | ME6211 3.3V |
| Audio | Piezo Buzzer |
| PCB Layers | 4 |
| Design Tool | KiCad |

---

# System Architecture

### Processing

- RP2040 Dual-Core Microcontroller
- USB Programming Interface
- External QSPI Flash Memory

### User Interface

- 1.3" OLED Display
- 16 Individually Addressable RGB LEDs
- Onboard Buzzer
- User Controls

### Power Management

- USB Type-C Input
- Rechargeable Li-Po Battery
- MCP73831 Charging Circuit
- ME6211 Low-Dropout Voltage Regulator
- Hardware Power Switch

### Expandability

- GPIO Expansion Headers
- Firmware Customization
- Peripheral Integration

---

# Applications

- Interactive Development Badge
- Embedded Systems Platform
- RP2040 Learning Board
- Maker Projects
- Conference Badge
- PCB Art Showcase
- Educational Electronics
- Hackathon Projects

---

# Design Highlights

- Cyberpunk-inspired PCB artwork
- Compact four-layer PCB layout
- Integrated battery charging and power management
- Rich visual interface with OLED and RGB LEDs
- Portable rechargeable design
- Expandable RP2040 hardware platform

---

# Skills Demonstrated

- PCB Design
- Embedded Hardware Development
- RP2040 Hardware Integration
- USB Type-C Design
- Power Management
- Li-Po Charging Circuit Design
- RGB LED Integration
- OLED Display Interface
- Multi-Layer PCB Layout
- Design for Manufacturing (DFM)

---

# Manufacturing Files

This repository contains:

- Gerber Files
- Drill Files
- PCB Images
- Schematic Documentation

The fabrication files are compatible with:

- JLCPCB
- PCBWay
- NextPCB
- OSH Park

---

# Repository Structure

```text
NeonCore/
├── README.md
├── images/
│   └── Board.png
├── docs/
│   └── Schematic.pdf
└── fabrication/
    ├── Gerber Files
    ├── Drill Files
    └── Job File
```

---

# Tools Used

- KiCad
- RP2040
- Git
- GitHub

---

# Project Status

✔ Schematic Designed

✔ PCB Layout Completed

✔ Multi-Layer Routing Completed

✔ Design Rule Check (DRC) Passed

✔ Gerber Files Generated

  PCB Fabricated

⬜ Assembly

⬜ Firmware Development

---

# Future Improvements

- Interactive Games
- USB HID Support
- Custom Animations
- Low-Power Sleep Modes
- Sensor Expansion
- Wireless Connectivity
- Audio Effects
- Companion Desktop Application

---

# License

Shared for educational and hardware development purposes.

---

<div align="center">

Designed using KiCad

**RP2040 • Embedded Systems • PCB Art • Open Hardware**

</div>
