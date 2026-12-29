# Serial Command Reference

Commands are case-insensitive ASCII lines terminated by `\r` or `\n` (max `256` bytes, up to `8` arguments, double-quoted arguments allowed for strings with spaces). Every command ends with the `> ` prompt. Responses begin with `OK`, `ERROR`, or `TIMEOUT`.

## GPIO

| Command | Alias | Arguments | Description |
| :--- | :--- | :--- | :--- |
| `PIN_STATUS` | `PS` | `<PIN>` | Show mode, output type, speed, pull, and state |
| `PIN_SET_OUT` | `PSO` | `<PIN>` | Configure pin as push-pull output |
| `PIN_SET_IN` | `PSI` | `<PIN> [UP\|DOWN\|NONE]` | Configure pin as input with optional pull |
| `PIN_HIGH` | `PH` | `<PIN>` | Drive pin HIGH (`3.3V`) |
| `PIN_LOW` | `PL` | `<PIN>` | Drive pin LOW (`0V`) |
| `PIN_READ` | `PR` | `<PIN>` | Read digital pin state |
| `PIN_TOGGLE` | `PT` | `<PIN>` | Toggle pin output state |
| `PIN_MODE` | `PM` | `<PIN> <IN\|OUT\|AF\|AN>` | Set raw GPIO mode |

Pin names accept `A5` or `PA5` across ports `A`, `B`, `C`, and `H` (pins `0`–`15`).

## UART (`1` = `USART1`, `6` = `USART6`; `USART2` is reserved for host)

| Command | Alias | Arguments | Description |
| :--- | :--- | :--- | :--- |
| `UART_INIT` | `UI` | `<1\|6> <BAUD> [N\|E\|O] [1\|2]` | Initialize UART (`300`–`3000000` baud) |
| `UART_SEND` | `US` | `<1\|6> <DATA>` | Send text (supports `\r`, `\n`, `\t`, `\\`) |
| `UART_RECV` | `UR` | `<1\|6> <LEN> [TIMEOUT_MS]` | Receive `1`–`64` bytes (returns hex) |
| `UART_POLL` | `UP` | `<1\|6> <MSG> <COUNT> [DELAY_MS]` | Send `MSG` + CRLF `1`–`1000` times |
| `UART_RS485` | — | `<1\|6> <DE_PIN> [1\|0]` | Configure RS485 DE pin (default active HIGH) |
| `UART_TEST` | — | `<1\|6>` | Loopback test (requires TX→RX jumper) |
| `UART_STATUS` | — | — | Show host and peripheral UART state |

## SPI (`1`–`3` master; `1` interrupt-driven register-map slave)

| Command | Alias | Arguments | Description |
| :--- | :--- | :--- | :--- |
| `SPI_INIT` | `SI` | `<1-3> <MASTER\|SLAVE> <SPEED_HZ> [CPOL] [CPHA] [8\|16] [MSB\|LSB] [CS_PIN]` | Initialize SPI (`100`–`50000000` Hz; slave requires SPI1 & 8-bit) |
| `SPI_SEND` | `SS` | `<1-3> <HEX>` | Transmit `1`–`64` bytes (auto-asserts `CS_PIN` if set) |
| `SPI_RECV` | `SR` | `<1-3> <LEN> [TIMEOUT_MS]` | Receive `1`–`64` bytes |
| `SPI_TRANSFER` | `ST` | `<1-3> <HEX>` | Full-duplex transfer, prints RX hex |
| `SPI_CS` | `SCS` | `<PIN> <HIGH\|LOW>` | Manually drive a chip-select GPIO pin |
| `SPI_STATUS` | — | — | Show SPI instance states and pins |

## I2C (`1`–`3` master or slave)

| Command | Alias | Arguments | Description |
| :--- | :--- | :--- | :--- |
| `I2C_INIT` | `II` | `<1-3> <MASTER\|SLAVE> <SPEED_HZ\|HEX_ADDR>` | Init master (`1000`–`400000` Hz) or 7-bit slave (`0x01`–`0x7F`) |
| `I2C_SCAN` | `IS` | `<1-3>` | Scan master bus (`0x01`–`0x7F`) |
| `I2C_WRITE` | `IW` | `<1-3> <HEX_ADDR> <HEX>` | Master write `1`–`64` bytes |
| `I2C_READ` | `IR` | `<1-3> <HEX_ADDR> <LEN>` | Master read `1`–`64` bytes |
| `I2C_WRITE_READ` | `IWR` | `<1-3> <HEX_ADDR> <WRITE_HEX> <READ_LEN>` | Master write-then-read (`HAL_I2C_Mem_Read` for 1–2 byte reg addresses) |
| `I2C_STATUS` | — | — | Show I2C instance states and pins |

## Shadow Register Maps

Each I2C instance (`1`–`3`) and SPI instance (`1`–`3`) has its own independent 256-byte (`0x00`–`0xFF`) shadow map:

| Command | Alias | Arguments | Description |
| :--- | :--- | :--- | :--- |
| `REG_SET` | `RS` | `<I2C\|SPI> <INST> <REG> <VAL>` | Set a single register byte (`0x..` or decimal) |
| `REG_DATA` | `RD` | `<I2C\|SPI> <INST> <START_REG> <HEX>` | Write contiguous hex bytes starting at `START_REG` |
| `REG_GET` | `RG` | `<I2C\|SPI> <INST> <START_REG> [LEN]` | Read `1`–`64` bytes from the shadow map |

## System

| Command | Alias | Description |
| :--- | :--- | :--- |
| `HELP` | `?` | Print concise command summary |
| `VERSION` | `VER` | Print firmware version, target, host UART, build timestamp |
| `STATUS` | — | Print uptime, host UART baud, enabled GPIO clocks |
| `RESET` | — | Trigger `NVIC_SystemReset()` |
