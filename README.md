# MobileMash Buddy

MobileMash Buddy is a custom companion PCB designed for the [MobileMash](https://github.com/redpig/mobilemash) physical button-mashing harness. It provides a compact, dedicated controller platform based on the **Seeed Studio XIAO ESP32-S3** microcontroller.

The board interfaces directly with the servo motors of the MobileMash harness while adding local physical control inputs for activation of functions and tuning without an attached computer (rotary encoder and push buttons).

---

## Features

- **Microcontroller:** Support for the ultra-compact Seeed Studio XIAO ESP32-S3.
- **Servo Control:** 3x servo PWM channels (compatible with SG90 micro servos):
  - **PWR** (Power button servo)
  - **VOL+** (Volume-up button servo)
  - **VOL-** (Volume-down button servo)
- **Interactive Controls:**
  - 1x Rotary Encoder (with integrated click switch) for menu navigation.
  - 1x General-purpose tactile push button (BTN1) for triggers / actions.
- **Display Support:** Header for a standard 4-pin I2C OLED display (SSD1306 128x64 or 128x32).
- **Power System:** Power via USB-C (for the XIAO and display) and external center-positive DC jack to supply dedicated power to the servo channels.

---

## Hardware Reference & Pinout

Below is the actual pin assignment table for the Seeed Studio XIAO ESP32-S3 as routed in the KiCad schematic:

| XIAO Pin Label | ESP32-S3 GPIO | Component / Label | Function / Role |
| :--- | :--- | :--- | :--- |
| **D0** | GPIO 1 | — | Unused / No Connect (NC) |
| **D1** | GPIO 2 | — | Unused / No Connect (NC) |
| **D2** | GPIO 3 | OLED Display - SDA | I2C Data |
| **D3** | GPIO 4 | OLED Display - SCL | I2C Clock |
| **D4** | GPIO 5 | Rotary Encoder - DT (B) | Input (ENC_B) |
| **D5** | GPIO 6 | Rotary Encoder - SW (Click) | Digital Input (ENC_SW) |
| **D6** | GPIO 43 | Push Button 1 | Digital Input (BTN1) |
| **D7** | GPIO 44 | Rotary Encoder - CLK (A) | Input (ENC_A) |
| **D8** | GPIO 21 | Servo 3 (VOL-) | PWM Control Signal (SERVO3) |
| **D9** | GPIO 7 | Servo 2 (VOL+) | PWM Control Signal (SERVO2) |
| **D10** | GPIO 8 | Servo 1 (PWR) | PWM Control Signal (SERVO1) |
| **3V3** | — | OLED Display - VCC | 3.3V Power Output for the Display |
| **GND** | — | Common Ground | Connected to OLED GND, button, encoder, and servo power GND |


---

## Repository Structure

- `mobilemashbuddy.kicad_pro` / `mobilemashbuddy.kicad_sch` / `mobilemashbuddy.kicad_pcb`: The core KiCad project, schematic, and board layout files.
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
