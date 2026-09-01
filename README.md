# 🚗 Lane Detection Car — CUERT Logic Lane Competition

> An autonomous lane-following robot built on the **STM32F103C8T6** (Blue Pill) microcontroller, developed for the **CUERT (Cairo University Engineering Racing Team) Logic Lane Competition**.

---

## 📌 Table of Contents

- [Overview](#overview)
- [Hardware](#hardware)
- [Pin Configuration](#pin-configuration)
- [Motor Control Logic](#motor-control-logic)
- [Sensor Logic](#sensor-logic)
- [PWM & Timer Configuration](#pwm--timer-configuration)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Building & Flashing](#building--flashing)
- [Team](#team)

---

## Overview

This project implements a **lane-following autonomous car** that uses IR reflectance sensors to detect lane boundaries and controls two DC motors via PWM to keep the car centered on the track.

The car reads three IR sensors (left, right-1, right-2) and makes real-time decisions to drive **forward**, turn **left**, or turn **right** based on the sensor state.

---

## Hardware

| Component              | Details                          |
|------------------------|----------------------------------|
| Microcontroller        | STM32F103C8T6 (Blue Pill)        |
| Package                | LQFP48                           |
| System Clock           | 72 MHz (HSE × PLL ×9)            |
| Motor Driver           | L298N or equivalent (H-Bridge)   |
| IR Sensors             | 3 × Reflectance / Line sensors   |
| Motors                 | 2 × DC gear motors               |
| Power Supply           | External (motors) + 3.3V (MCU)   |
| Toolchain              | STM32CubeIDE + STM32CubeMX       |
| HAL Library            | STM32Cube FW_F1 V1.8.6           |

---

## Pin Configuration

### Sensor Inputs (GPIOA — Inputs)

| Signal | Pin   | Pull     | Description              |
|--------|-------|----------|--------------------------|
| `sl`   | PA11  | PULL-UP  | Left sensor              |
| `sr1`  | PA12  | PULL-UP  | Right sensor 1           |
| `sr2`  | PA15  | No pull  | Right sensor 2           |

> **Note:** Sensor reads `GPIO_PIN_RESET` (LOW) when over the line, `GPIO_PIN_SET` (HIGH) when off the line (with pull-up).

### Motor Control Outputs (GPIOB — Outputs)

| Signal | Pin  | Description                        |
|--------|------|------------------------------------|
| `ml2`  | PB4  | Motor Left — direction pin 2       |
| `ml1`  | PB5  | Motor Left — direction pin 1       |
| `mr2`  | PB6  | Motor Right — direction pin 2      |
| `mr1`  | PB7  | Motor Right — direction pin 1      |

### PWM Outputs (Motor Speed)

| Timer Channel | Pin  | Function                     |
|---------------|------|------------------------------|
| TIM2 CH3      | PB10 | Enable / speed — Right motor |
| TIM4 CH4      | PB9  | Enable / speed — Left motor  |

---

## Motor Control Logic

Five movement functions are implemented in [`main.c`](Core/Src/main.c):

| Function     | Left Motor    | Right Motor   | Left PWM | Right PWM |
|--------------|---------------|---------------|----------|-----------|
| `forward()`  | Forward       | Forward       | 10000    | 10000     |
| `backward()` | Backward      | Backward      | 3000     | 3000      |
| `left()`     | Backward      | Forward       | 40000    | 10000     |
| `right()`    | Forward       | Backward      | 10000    | 40000     |
| `stop()`     | —             | —             | 0        | 0         |

> PWM values are 16-bit (0–65535). Timer period is set to 65535.

---

## Sensor Logic

The main loop reads the three sensors and decides on a movement:

```c
if (sl == RESET && sr1 == RESET && sr2 == RESET)  → forward()   // All off-line
if (sl == SET   && (sr1 == RESET || sr2 == RESET)) → left()      // Left on-line → turn left
if (sl == RESET && (sr1 == SET   || sr2 == SET  )) → right()     // Right on-line → turn right
if (sl == SET   && sr1 == SET    && sr2 == SET   ) → forward()   // All on-line (junction) → forward
```

> The active sensor logic is currently commented out in the main loop (being tuned). The car is set to `left()` for testing.

---

## PWM & Timer Configuration

Both timers are configured for **PWM Mode 1** with the following settings:

| Parameter         | Value               |
|-------------------|---------------------|
| Prescaler         | 0 (no division)     |
| Counter Mode      | Up                  |
| Period            | 65535               |
| Clock Division    | DIV1                |
| Auto-reload       | Disabled            |
| PWM Mode          | PWM1 (active high)  |
| Output Polarity   | High                |

- **TIM2 Channel 3** → PB10 → Right motor speed
- **TIM4 Channel 4** → PB9 → Left motor speed

---

## Project Structure

```
CUERT_Logic_Lane_Competition/
│
├── Core/
│   ├── Inc/
│   │   ├── main.h                  # Application header
│   │   ├── stm32f1xx_hal_conf.h    # HAL configuration
│   │   └── stm32f1xx_it.h          # Interrupt handler declarations
│   │
│   ├── Src/
│   │   ├── main.c                  # Main application (motor + sensor logic)
│   │   ├── stm32f1xx_hal_msp.c     # HAL MSP initialization
│   │   ├── stm32f1xx_it.c          # Interrupt handlers
│   │   ├── system_stm32f1xx.c      # System clock setup
│   │   ├── syscalls.c              # Syscall stubs (newlib)
│   │   └── sysmem.c                # Heap memory management
│   │
│   └── Startup/
│       └── startup_stm32f103c8tx.s # Startup assembly file
│
├── Drivers/
│   ├── CMSIS/                      # ARM CMSIS core headers
│   └── STM32F1xx_HAL_Driver/       # STM32 HAL peripheral drivers
│
├── Lane_Detection_Car.ioc          # STM32CubeMX project file
├── STM32F103C8TX_FLASH.ld          # Linker script (Flash)
└── README.md
```

---

## Getting Started

### Prerequisites

- [STM32CubeIDE](https://www.st.com/en/development-tools/stm32cubeide.html) (v1.17.0 or later)
- STM32CubeMX (bundled with CubeIDE)
- ST-Link V2 programmer (or equivalent)
- STM32F1 HAL firmware package (`STM32Cube FW_F1 V1.8.6`)

### Import the Project

1. Open **STM32CubeIDE**.
2. Go to **File → Import → Existing Projects into Workspace**.
3. Browse to `workspace_1.17.0/Lane_Detection_Car/` and select `CUERT_Logic_Lane_Competition`.
4. Click **Finish**.

---

## Building & Flashing

### Build

```
Project → Build Project  (or Ctrl+B)
```

### Flash

1. Connect ST-Link to the Blue Pill's SWD pins (`SWDIO`, `SWCLK`, `GND`, `3.3V`).
2. Go to **Run → Debug Configurations** → select `Lane_Detection_Car Debug`.
3. Click **Debug** or **Run** to flash and start the program.

> The debug launch configuration is pre-configured in `Lane_Detection_Car Debug.launch`.

---

## Team

**CUERT — Cairo University Engineering Racing Team**
*Logic Lane Competition — Autonomous Robot Division*

---

## License

This project uses STM32 HAL drivers licensed under STMicroelectronics terms.  
See the `LICENSE` file in the STM32 HAL component directory for details.
