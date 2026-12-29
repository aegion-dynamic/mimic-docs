# Welcome to MIMIC

**MIMIC** is an open-source hardware bridge and sensor emulation toolkit built around the **STM32F411CEU6 (BlackPill)**. It lets a host computer control MCU pins and buses over serial and configure the BlackPill to act as a register-mapped I2C/SPI slave or UART NMEA source for testing another microcontroller (the device under test, or DUT).

## Project Structure

MIMIC is split into four repositories:

| Repository | Package / Output | Role |
| :--- | :--- | :--- |
| [Mimic-Firmware](https://github.com/aegion-dynamic/Mimic-Firmware) | `STM32/build/Mimic.{elf,hex,bin}` | C firmware running on STM32F411CEU6 (BlackPill) |
| [Mimic-Bridge](https://github.com/aegion-dynamic/Mimic-Bridge) | `mimic-bridge` (CLI: `mimic`) | Synchronous Python serial bridge, interactive terminal, and plugin CLI |
| [Mimic-Sensors](https://github.com/aegion-dynamic/Mimic-Sensors) | `mimic-sensors` | `SensorBase`, slave emulators (`mpu6050`, `bmp280`, `gps`), and `DAC8552` master driver |
| [mimic-docs](https://github.com/aegion-dynamic/mimic-docs) | Static docs (`mdBook`) | Documentation, landing page, and contribution guidelines |

## Current Hardware Target

- **Supported MCU:** STM32F411CEU6 (48-pin BlackPill, 3.3V logic)
- **Host link:** `USART2` (`PA2` TX / `PA3` RX) via a 3.3V USB-to-TTL adapter at `115200 8N1`
- **Programmer:** ST-Link V2 over SWD (`PA13` SWDIO / `PA14` SWCLK)

> **Note:** Every feature documented in this book reflects the current code in `main`. Hardware specs and planned modes (logic analyzer, oscilloscope, USB CDC, CAN, DMA, PWM, async bridge) are tracked in [Specifications & Roadmap](./SPECS_AND_ROADMAP.md).
