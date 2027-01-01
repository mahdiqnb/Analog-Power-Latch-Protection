# Analog Power Latch & Input Protection

## Overview

This project presents a discrete analog power-control circuit with input protection. An ESP32 controls the power-latch state after the device starts.

The goal is to turn the device on with a momentary push button, keep it powered after the ESP32 boots, and allow the microcontroller to request a controlled shutdown.

## Features

- Push-button power-on and power-off control
- Power hold controlled by the ESP32
- Push-button state sensing by the ESP32
- Reverse-polarity input protection using MOSFETs
- Adjustable input overvoltage protection based on the TL431
- Discrete implementation using analog components

## Operating Principle

### 1. Power-on

Pressing and holding the power button activates the latch circuit and connects the device to its input supply.

### 2. Power hold

After the ESP32 starts, it keeps the latch active through:

`ESP_POWER_CNTRL`

### 3. Power-off

When the device is on, pressing the button again is detected by the ESP32 through:

`ESP_POWER_Sense`

The ESP32 then changes its control output to release the latch. This disconnects the device from the input supply.

## Input Protection

### Reverse-polarity protection

MOSFETs are used in the input power path to protect the circuit against reversed supply polarity.

### Overvoltage protection

A TL431-based circuit monitors the input voltage. When the input exceeds the configured threshold, the protection circuit disconnects the supply path.

> The actual trip threshold and protection behavior must be verified from the component values and tested on the hardware.

## Repository Structure

```text
Analog-Power-Latch-Protection/
├── README.md
├── README_EN.md
├── Simulation/
│   └── .gitkeep
├── Hardware/
│   └── .gitkeep
└── Images/
    └── .gitkeep
```

- **Simulation:** Circuit simulation files
- **Hardware:** Schematic and hardware-related files
- **Images:** Project images and videos

## Main Components

| Component | Purpose |
|---|---|
| ESP32 | Power-state control |
| MOSFETs | Power switching and reverse-polarity protection |
| TL431 | Adjustable reference and overvoltage detection |
| BJTs | Discrete control stages |
| TPS5430 | Buck voltage converter |

## Design Approach

Instead of using a dedicated power-management IC, this project uses discrete analog components to implement the power latch and input protection functions. This approach makes the individual circuit stages directly accessible for analysis and debugging.

## Project Status

- [x] Initial circuit design
- [x] Circuit simulation
- [ ] Complete documentation and add final project files
- [ ] Validate protection behavior on physical hardware

## Important Note

Simulation alone does not confirm the performance of a protection circuit. Trip thresholds, transient response, and fault-condition behavior must also be tested on the physical hardware.

---

**Designed and developed by: Mehdi Ghanbarian**
