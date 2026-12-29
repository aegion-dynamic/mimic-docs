# Firmware Overview

`Mimic-Firmware` is a bare-metal STM32 HAL application built with `arm-none-eabi-gcc` and GNU `make` for the **STM32F411CEU6** (100 MHz system clock from HSI + PLL).

## Source Layout (`Mimic-Firmware/STM32/Core/`)

| File | Responsibility |
| :--- | :--- |
| `Src/main.c` | `HAL_Init`, 100 MHz HSI PLL clock config, `MX_GPIO_Init`, `MX_USART2_UART_Init`, super-loop |
| `Src/usart.c` | `USART2` host init and MSP GPIO/clock setup for `USART1`, `USART2`, `USART6` |
| `Src/stm32f4xx_hal_msp.c` | Global MSP setup (`NVIC_PRIORITYGROUP_4`) |
| `Src/stm32f4xx_it.c` | IRQ handlers for `USART1/2/6`, `I2C1-3` EV/ER, `EXTI4`, `SPI1` |
| `Src/mimic_core.c` | Host RX ring buffer (`512` B), quote-aware parser, command dispatch table |
| `Src/mimic_gpio.c` | `PIN_*` commands (ports `A`, `B`, `C`, `H`) |
| `Src/mimic_uart.c` | `UART_*` commands (`USART1`, `USART6`, RS485 DE control) |
| `Src/mimic_i2c.c` | `I2C_*` commands, `I2C1-3` slave callbacks, generic `REG_SET`/`REG_DATA`/`REG_GET` |
| `Src/mimic_spi.c` | `SPI_*` commands (`SPI1-3` master), `SPI1` interrupt-driven register-map slave |
| `Src/mimic_sys.c` | `HELP`, `VERSION`, `STATUS`, `RESET` |
| `Src/mimic_utils.c` | Port/pin parser (`Mimic_ParsePin`), hex parser (`Mimic_ParseHexData`), `Mimic_EnableGPIOClock` |

## Execution & Interrupt Model

- **Main loop:** Non-blocking poll of the `512`-byte `USART2` RX circular buffer; dispatches each `\r`/`\n`-terminated command and prints `> ` when done; calls `Mimic_SPI_Sync()` when `SPI1` slave mode is active.
- **NVIC Priority Grouping:** `NVIC_PRIORITYGROUP_4` (4 preemption bits, 0 subpriority bits):
  - `USART2_IRQn`: priority `1` (host RX capture; clears ORE/NE/FE errors and re-arms RX IT)
  - `I2C1-3_EV_IRQn` / `I2C1-3_ER_IRQn`: priority `2`
  - `SPI1_IRQn` / `EXTI4_IRQn`: priority `3`
  - `SysTick`: HAL default (`0`)

## Memory Footprint (current `build/Mimic.elf`)

The STM32F411CEU6 has **512 KB Flash** and **128 KB SRAM**. Compiled with `-Og`:

| Section | Size |
| :--- | :--- |
| `text` (Flash code + rodata) | `~44.2 KB` |
| `data` (initialized RAM) | `92 B` |
| `bss` (zero-init RAM, incl. 6 × 256 B register maps + 512 B RX buffer) | `~5.0 KB` |

## Build Targets (`STM32/Makefile`)

- `make` — compiles `build/Mimic.elf`, `build/Mimic.hex`, and `build/Mimic.bin`
- `make clean` — removes `build/`
- `make flash` — builds and programs `build/Mimic.elf` via OpenOCD + ST-Link

> **Note:** `STM32/Mimic.ioc` is a legacy CubeMX file kept for reference only. The active firmware build targets `STM32F411CEU6`.
