# System Architecture

MIMIC separates host-side simulation logic from real-time peripheral handling on the STM32F411CEU6 BlackPill. The firmware itself is **sensor-agnostic**: it provides generic GPIO, UART, I2C, SPI, and per-instance 256-byte shadow register maps. Sensor-specific behavior lives entirely in Python (`mimic-sensors`).

## High-Level Flow

```mermaid
graph TD
    CLI["mimic CLI (click)"]
    Sensors["mimic-sensors (SensorBase plugins)"]
    Bridge["MimicBridge / I2CSlave / SPISlave"]
    UART2["STM32 USART2 (PA2/PA3, 115200 8N1)"]
    Parser["Command Parser & Dispatch Table"]
    GPIO["GPIO (Ports A, B, C, H)"]
    UART["USART1 (PA9/PA10) & USART6 (PA11/PA12)"]
    I2C["I2C1-3 (Master / Slave + 256B map each)"]
    SPI["SPI1-3 Master / SPI1 Slave (+ 256B map)"]
    DUT["External DUT / Sensor Hardware"]

    CLI --> Bridge
    Sensors --> Bridge
    Bridge -->|Text commands + CRLF| UART2
    UART2 --> Parser
    Parser --> GPIO
    Parser --> UART
    Parser --> I2C
    Parser --> SPI
    GPIO --> DUT
    UART --> DUT
    I2C --> DUT
    SPI --> DUT
```

## Command Execution Sequence

```mermaid
sequenceDiagram
    participant User as Python Script / CLI
    participant Bridge as MimicBridge
    participant MCU as STM32 Firmware (USART2)
    participant HW as Peripheral / Register Map

    User->>Bridge: bridge.execute("PIN_HIGH C13")
    Bridge->>MCU: "PIN_HIGH C13\r\n"
    MCU->>HW: Enable GPIOC clock, set PC13 HIGH
    MCU-->>Bridge: "OK: C13 = HIGH\r\n> "
    Bridge-->>User: ["OK: C13 = HIGH"]
```

## Design Boundaries

- **Firmware (`Mimic-Firmware`):** Stateless command server with interrupt-driven host RX (`512`-byte ring buffer), interrupt-driven I2C1–3 slave transactions, and interrupt-driven SPI1 register-map slave transactions. No hardcoded MPU6050 or BMP280 values.
- **Bridge (`Mimic-Bridge`):** Synchronous `pyserial` client that sends CRLF-terminated ASCII commands and reads until the `> ` prompt or timeout.
- **Sensors (`Mimic-Sensors`):** Python subclasses of `SensorBase` registered via `mimic.sensors` entry points. On startup, each emulator configures the STM32 peripheral and populates the corresponding shadow register map using `REG_SET` / `REG_DATA`.
