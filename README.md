# Energy Desk Project 2: Adaptive Brightness Controller

A real-time adaptive brightness controller built on the STM32L476RG Nucleo board. The system reads ambient light levels through an LDR sensor and automatically adjusts LED brightness using PWM — no manual input required.

---

## How It Works

When the room is bright, the LED dims. When it gets dark, the LED brightens. This mimics the behaviour of automatic lighting systems found in modern buildings and energy-efficient environments, controlled entirely by the microcontroller responding to its environment in real time.

---

## Components Used

| Component | Description |
|---|---|
| STM32L476RG Nucleo Board | Main microcontroller |
| LDR (Light Dependent Resistor) | Ambient light sensor |
| LED | Output indicator |
| Resistor | Current limiting for LED and voltage divider for LDR |
| Breadboard | Prototyping platform |
| Jumper Wires | Connections |

---

## Tools and Software

- **STM32CubeMX** — Pin configuration and peripheral setup
- **VS Code** — Code editor
- **ST-LINK GDB Server** — Flashing and debugging
- **Embedded C** — Programming language

---

## How It Was Built

1. Configured ADC and PWM timer pins in STM32CubeMX
2. Generated base project code
3. Wrote firmware in Embedded C to read ADC values from the LDR
4. Mapped ADC readings to PWM duty cycle values
5. Tested on hardware with iterative debugging

---

## Wiring Overview

```
STM32 Nucleo Board
      |
      |--- ADC Pin --- [ LDR ] --- [ Resistor ] --- GND
      |
      |--- PWM Pin --- [ Resistor ] --- [ LED ] --- GND
```

---

## Lessons Learned

This project involved a lot of trial and error. Loose breadboard connections caused unexpected behaviour. Small configuration settings in CubeMX turned out to be critical. Debugging taught me to slow down and verify every layer, from hardware connections to firmware logic.

---

## Demo

📹 Watch the demo video here: [Add link after uploading]

---

## About This Series

This is part of the **Energy Desk** project series, where I document my learning journey across renewable energy, embedded systems, and control systems as I work to connect these fields in meaningful ways.

---

## Author

**Claudia Asare**
[LinkedIn Profile](https://www.linkedin.com/in/claudiaasare38) | [GitHub Profile](https://github.com/claudiaasare38-sketch)
