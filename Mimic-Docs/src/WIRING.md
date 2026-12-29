# Wiring & Pinout

The current MIMIC firmware targets the **STM32F411CEU6 BlackPill** (48-pin package, **3.3V logic**). Always connect a common `GND` between the BlackPill, your USB-to-TTL adapter, and any external DUT.

![STM32F411 BlackPill top view](img/black_pill_real.jpg)

## 1. Programming (ST-Link V2 via SWD)

![ST-Link V2 programmer](img/stlink_real.jpg)

| ST-Link V2 | BlackPill | Notes |
| :--- | :--- | :--- |
| `3.3V` | `3V3` | Target power (do not feed 5V here) |
| `GND` | `GND` | Common ground |
| `SWDIO` | `DIO` (`PA13`) | SWD data |
| `SWCLK` | `CLK` (`PA14`) | SWD clock |

<img src="img/mimic_pinout.png" alt="STM32F411 BlackPill connected to an ST-Link V2 programmer" style="max-width: 480px; width: 100%; height: auto; display: block; margin: 16px 0; border-radius: 6px;">

## 2. Host Control Link (`USART2`, 115200 8N1)

MIMIC currently communicates with your PC over **`USART2`** using a **3.3V** USB-to-TTL adapter (such as a CP2102). Native USB CDC over the BlackPill USB-C port is **not** implemented yet.

![CP2102 USB-to-TTL serial adapter](img/usb_ttl_real.jpg)

| USB-to-TTL Adapter | BlackPill | Notes |
| :--- | :--- | :--- |
| `TXD` | `PA3` (`USART2_RX`) | Host to STM32 |
| `RXD` | `PA2` (`USART2_TX`) | STM32 to Host |
| `GND` | `GND` | Common ground |

## 3. Peripheral Pin Map (STM32F411CEU6 BlackPill)

| Peripheral | Mode(s) | Pins | Notes |
| :--- | :--- | :--- | :--- |
| `USART2` | Host CLI (reserved) | `PA2` (TX), `PA3` (RX) | Fixed `115200 8N1` |
| `USART1` | Peripheral UART / RS485 | `PA9` (TX), `PA10` (RX) | Default for GPS emulation |
| `USART6` | Peripheral UART / RS485 | `PA11` (TX), `PA12` (RX) | Shared with USB D-/D+ (power-only USB if used) |
| `I2C1` | Master / Slave | `PB6` (SCL), `PB7` (SDA) | Default for MPU6050 / BMP280 I2C |
| `I2C2` | Master / Slave | `PB10` (SCL), `PB3` (SDA) | `PB3` uses AF9 on STM32F411 |
| `I2C3` | Master / Slave | `PA8` (SCL), `PB4` (SDA) | `PB4` uses AF9 on STM32F411 |
| `SPI1` | Master / Slave | `PA5` (SCK), `PA6` (MISO), `PA7` (MOSI), `PA4` (NSS) | Register-map slave supported on `SPI1` only |
| `SPI2` | Master only | `PB13` (SCK), `PB14` (MISO), `PB15` (MOSI) | Pass `CS_PIN` or use `SPI_CS` |
| `SPI3` | Master only | `PB3` (SCK), `PB4` (MISO), `PB5` (MOSI) | Shares `PB3`/`PB4` with `I2C2`/`I2C3` |
| User LED | Output | `PC13` | Active LOW on BlackPill |

> **Pull-ups:** I2C enables internal pull-ups on the STM32, which are weak (~40 kOhm). Add external `4.7 kOhm` pull-ups to `3.3V` on `SCL` and `SDA` for reliable 100–400 kHz communication.
