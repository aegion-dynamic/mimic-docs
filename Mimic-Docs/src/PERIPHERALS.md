# Peripherals & Shadow Register Maps

## GPIO
Ports `A`, `B`, `C`, and `H` are supported (matching the 48-pin STM32F411CEU6 BlackPill). All `PIN_*` commands automatically enable the port clock. `PIN_HIGH`/`PIN_LOW` do **not** change pin direction — call `PIN_SET_OUT` first.

## UART & RS485
- `USART2` (`PA2` TX / `PA3` RX) is permanently reserved for the host command link at `115200 8N1`.
- `USART1` (`PA9` TX / `PA10` RX) and `USART6` (`PA11` TX / `PA12` RX) are available for user commands and GPS emulation.
- `USART6` shares pins with USB D-/D+, so prefer `USART1` unless USB is disconnected or power-only.
- `UART_RS485` toggles a user-chosen `DE` pin around `HAL_UART_Transmit` and waits for `UART_FLAG_TC` before releasing it.
- `UART_RECV` and `UART_POLL` are blocking within their timeout/count bounds (`UART_POLL` requires count `1`–`1000` so it cannot hang the MCU).

## I2C (`I2C1`–`I2C3`)
- **Master mode:** supports `1000`–`400000` Hz (`I2C_SCAN`, `I2C_WRITE`, `I2C_READ`, `I2C_WRITE_READ`).
- **Slave mode:** 7-bit addressing (`0x01`–`0x7F`), clock stretching enabled (`NoStretchMode = DISABLE`), analog/digital filters left at HAL default.
  - When a master writes to the slave, the **first byte** sets that instance's register pointer `i2c_reg_addr[idx]`. Each subsequent byte writes directly into `i2c_register_map[idx][addr]` and increments `addr` (wrapping `uint8_t` 255 → 0).
  - When a master reads from the slave, bytes stream sequentially from `&i2c_register_map[idx][addr]`.
- Each instance owns an isolated 256-byte shadow map (`I2C 1`, `I2C 2`, `I2C 3`).

## SPI (`SPI1`–`SPI3`)
- **Master mode:** supported on `SPI1`–`SPI3`, configurable `CPOL`/`CPHA`, `8`/`16`-bit data size, `MSB`/`LSB` first, and optional automatic `CS_PIN` handling.
  - The prescaler helper chooses the fastest divisor where `PCLK / div <= requested_speed` (so the bus never exceeds the requested clock rate).
- **Slave mode:** currently implemented on **`SPI1` only** (`PA4` hardware NSS, `PA5` SCK, `PA6` MISO, `PA7` MOSI, 8-bit).
  - Falling edge on `PA4` (`EXTI4`) resets the transaction state (`expect_data = 0`).
  - **First byte:** bit 7 selects read (`1`) or write (`0`); bits `6..0` select the 7-bit register index (`0x00`–`0x7F`) in `spi_register_map[0]`.
  - **Subsequent bytes:** auto-increment the 7-bit index (`& 0x7F`), streaming out `spi_register_map[0][addr]` (and updating it when bit 7 was `0`).
  - No DMA is used; test fast masters starting at `100 kHz`–`1 MHz` and increase as your wiring allows.

## Generic Shadow Register Map Separation
Unlike older versions that shared one global array, `i2c_register_map[3][256]` and `spi_register_map[3][256]` are completely separate. You can emulate an I2C sensor on `I2C1` and an SPI sensor on `SPI1` without register collisions.
