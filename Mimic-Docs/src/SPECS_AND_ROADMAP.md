# Specifications & Roadmap

Hardware capabilities of the **STM32F411CEU6 (BlackPill)** platform, current `v1.1` support, and planned multi-function modes.

## Current Release (`v1.1`)

| Area | Specification |
| :--- | :--- |
| **Target MCU** | STM32F411CEU6 (Cortex-M4F, 100 MHz, 512 KB Flash, 128 KB SRAM, 3.3V logic) |
| **Host Interface** | `USART2` (`PA2` TX / `PA3` RX) at `115200 8N1` (ASCII commands, `> ` prompt) |
| **GPIO** | Ports `A`, `B`, `C`, `H` (digital I/O, pull-up/down, mode inspection) |
| **UART** | `USART1` (`PA9/PA10`) & `USART6` (`PA11/PA12`), RS485 DE support, loopback test |
| **I2C** | `I2C1–3` master (`1–400 kHz`) and interrupt-driven 7-bit slave (256 B map each) |
| **SPI** | `SPI1–3` master (`CPOL`/`CPHA`, 8/16-bit, MSB/LSB, auto-CS); `SPI1` slave (256 B map) |
| **Python Bridge** | Synchronous `mimic-bridge` library (`MimicBridge`, `I2CSlave`, `SPISlave`) & `mimic` CLI |
| **Sensor Plugins** | `mimic-sensors` (`SensorBase`, `mpu6050`, `bmp280`, `gps`, `DAC8552` master driver) |
| **Flash / RAM Used** | `~44 KB` Flash / `~5 KB` SRAM (`-Og` build) |

## On-Chip Silicon Budget (STM32F411CEU6)

Peripherals available on the chip for upcoming modes:

- **1× 12-bit ADC (`ADC1`)** — up to `2.4 MSPS`, 10 external channels (`PA0–PA7`, `PB0–PB1`)
- **8× Timers** — `TIM1` (advanced), `TIM2`/`TIM5` (32-bit), `TIM3`/`TIM4`, `TIM9`–`TIM11`
- **2× DMA controllers** (`DMA1`, `DMA2`, 16 streams total)
- **USB OTG FS** (`PA11`/`PA12`, 12 Mbps via the onboard USB-C port)
- **I2S** (multiplexed on `SPI` blocks) and **SDIO**
- **External expansion** — CAN bus (via SPI controller such as `MCP2515` + transceiver) and precision analog output (already started via `DAC8552`)

> **Hardware note:** `STM32F411CEU6` operates at `3.3V` logic (use level shifters for `5V` buses) and does not include an internal DAC or bxCAN peripheral; both are supported through external front-end modules.

## Roadmap (Planned Modes)

| Phase | Capability | Notes |
| :--- | :--- | :--- |
| **Transport** | Native USB CDC (`PA11/PA12`) + framed binary/CRC mode | High-throughput streaming (enables scope & logic capture) |
| **Timing & Events** | `TIM` PWM output, input capture, frequency/pulse counter, async GPIO edge events | Replaces host polling with hardware-timed measurement |
| **Logic Analyzer** | `TIM` + `DMA2` parallel GPIO port sampling (`SUMP`/PulseView compatible) | ~`1–10 MSPS` burst into SRAM buffer (`~96 KB` capture) |
| **Oscilloscope** | `ADC1` + `DMA2` buffered capture (`0–3.3V` safe input range) | ~`100 kSPS`–`2 MSPS` burst capture; external analog front-end for ±voltages |
| **Protocols & Buses** | External CAN (`MCP2515` over SPI), 1-Wire, I2S, RS485 framing | Modular protocol backends reusing shared transport |
| **Bridge & Sensors** | `AsyncMimicBridge`, YAML/JSON sensor profiles, `MockTransport`, Flash-saved standalone profiles | Tracked in [`TASKS.md`](https://github.com/aegion-dynamic/mimic-docs/blob/main/TASKS.md) |
| **Portability (Multi-MCU)** | `mimic_hal.h` + `boards/<target>/` + `CAPABILITIES` handshake | Clean board-support boundary so new MCUs plug in without rewriting the core parser or Python bridge |
| **Easy Install** | Pre-built `.bin`/`.uf2` GitHub Releases, WebFlasher / DFU flashing, single `pip` / `pipx` install | Users run Mimic without installing `arm-none-eabi-gcc` |
| **Register-Level Lab** | Allowlisted peripheral `MEM_READ` / `MEM_WRITE` + SVD-driven bitfield explorer | Inspect and modify real ARM peripheral registers (RCC, GPIO, USART, I2C, SPI, NVIC, EXTI) alongside high-level commands |
| **Reliability & Scale** | Host-side C tests, CI firmware builds, `MockTransport`, framed binary/CRC protocol, automated HIL tests | Deterministic behavior across releases and board targets |
| **Host Tooling** | Live waveform/protocol viewer (desktop or WebSerial) | Consumes framed binary stream |
