# MobileMash Buddy

MobileMash Buddy is a custom companion PCB designed for the [MobileMash](https://github.com/redpig/mobilemash) physical button-mashing harness. It provides a compact, dedicated controller platform based on the **Seeed Studio XIAO ESP32-S3** microcontroller.

The board interfaces directly with the servo motors of the MobileMash harness while adding physical control inputs (rotary encoder and push buttons) and visual status feedback via an I2C OLED display.

---

## Features

- **Microcontroller:** Support for the ultra-compact Seeed Studio XIAO ESP32-S3.
- **Servo Control:** Up to 3x servo PWM channels (compatible with SG90 micro servos).
- **Interactive Controls:**
  - 1x Rotary Encoder (with integrated click switch) for menu navigation.
  - 2x Tactile Push Buttons for general-purpose input / triggers.
- **Display Support:** Header for a standard 4-pin I2C OLED display (SSD1306 128x64).
- **Power System:** Dual power capability (USB-C power via the XIAO board, and external center-positive DC connector to supply high-current power to the servos).

---

## Hardware Reference & Pinout

Below is the pin assignment table for the Seeed Studio XIAO ESP32-S3 on this board:

| XIAO Pin Label | ESP32-S3 GPIO | Component | Function / Role |
| :--- | :--- | :--- | :--- |
| **D0** | GPIO 1 | Servo 1 | PWM Control Signal |
| **D1** | GPIO 2 | Servo 2 | PWM Control Signal |
| **D2** | GPIO 3 | Servo 3 | PWM Control Signal |
| **D3** | GPIO 4 | Rotary Encoder - CLK (A) | Interrupt Input (INPUT_PULLUP) |
| **D4** | GPIO 5 | Rotary Encoder - DT (B) | Interrupt Input (INPUT_PULLUP) |
| **D5** | GPIO 6 | Rotary Encoder - SW (Click) | Digital Input (INPUT_PULLUP) |
| **D6** | GPIO 43 | Unused / Spare | Available for future expansion |
| **D7** | GPIO 44 | Push Button 1 | Digital Input (INPUT_PULLUP) |
| **D8** | GPIO 21 | Push Button 2 | Digital Input (INPUT_PULLUP) |
| **D9** | GPIO 7 | OLED Display - SDA | Default Hardware I2C Data |
| **D10** | GPIO 8 | OLED Display - SCL | Default Hardware I2C Clock |
| **3V3** | — | OLED Display - VCC | 3.3V Power Output for the Display |
| **GND** | — | Common Ground | Connected to OLED GND, buttons, and servo power GND |

*Note: For detailed hardware routing, check [BOARD_CONNECTIONS.md](BOARD_CONNECTIONS.md).*

---

## Repository Structure

- `mobilemashbuddy.kicad_pro` / `mobilemashbuddy.kicad_sch` / `mobilemashbuddy.kicad_pcb`: The core KiCad project, schematic, and board layout files.
- `BOARD_CONNECTIONS.md`: Pin mapping documentation.
- `lib/`: KiCad footprint and symbol libraries, including:
  - Custom symbols/footprints for the Seeed Studio XIAO ESP32-S3.
  - Footprints for the SSD1306 OLED module and vertical Alps EC11E rotary encoder.
- `Polarity_marking_center_positive.svg`: Graphic file for the power jack polarity indicator.

---

## Getting Started

1. **Open in KiCad:**
   Open the `mobilemashbuddy.kicad_pro` project using KiCad (compatible with KiCad 8.0 / 9.0).
2. **Manufacture the Board:**
   Export the Gerber and drill files from KiCad to manufacture the PCB at any standard fabrication house.
3. **Assemble:**
   Solder the components using the schematic reference. Be sure to check polarities on the power input connector and capacitors.
4. **Firmware:**
   Upload appropriate control firmware to the Seeed Studio XIAO ESP32-S3 to control the servos and interface with the [MobileMash](https://github.com/redpig/mobilemash) system.

---

## License

This project is licensed under the Apache License 2.0. See the `LICENSE` file for details.
