# Troubleshooting

## 1. Board Not Detected (`No Mimic board found`)
- Confirm the USB-to-TTL adapter is connected to **`USART2`** (`PA2` TX → adapter `RXD`, `PA3` RX → adapter `TXD`, `GND` → `GND`), **not** `PA9`/`PA10` or the USB-C port.
- Check serial port permissions on Linux (`dialout` group) or specify `--port` explicitly.
- Verify the adapter is set to **3.3V** logic and baud rate is `115200`.

## 2. `mimic simulate` Reports No Sensor Plugins Installed
- Install `mimic-sensors` in the same Python environment as `mimic-bridge`:
  ```bash
  pip install -e ./Mimic-Sensors
  ```
- Confirm entry points are registered by running `pip show mimic-sensors`.

## 3. I2C Slave Not Detected by DUT
- Verify common `GND` between the BlackPill and DUT.
- Add external `4.7 kOhm` pull-up resistors from `SCL` and `SDA` to `3.3V` (STM32 internal pull-ups alone are weak).
- Confirm you are using `PB6`/`PB7` (`I2C1`), `PB10`/`PB3` (`I2C2`), or `PA8`/`PB4` (`I2C3`).
- Inspect the shadow map over serial with `REG_GET I2C 1 0x75 1`.

## 4. SPI1 Slave Returns Zeroes or Corrupted Bytes
- Confirm `PA4` (`CS`) is wired to the DUT chip-select line; the falling edge on `PA4` resets transaction framing via `EXTI4`.
- Confirm you used **7-bit masked** register addresses (`0x50` for BMP280 ID `0xD0`, `0x08` for `0x88`, `0x77` for `0xF7`).
- Lower the DUT SPI clock to `100 kHz`–`500 kHz` first; SPI slave runs via byte-by-byte interrupts without DMA.

## 5. `make flash` Fails to Connect
- Check SWD wiring (`3.3V`, `GND`, `SWDIO`/`PA13`, `SWCLK`/`PA14`).
- Try holding `NRST` while starting `openocd` or `st-flash`, or check `udev` rules for ST-Link on Linux.
