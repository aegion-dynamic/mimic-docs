# MIMIC — Contributor Task List

*Concrete, ready-to-claim tasks grounded in the current codebase.*

**Effort tags:**
- `XS` — under 2 hours (ideal first contribution)
- `S` — half a day to a day
- `M` — a weekend or a few evenings
- `L` — multi-week; open a Discussion first

---

## High-Priority Foundations

- **Set up GitHub Actions CI in `Mimic-Firmware`** `S` `ci` `firmware`
  Build `STM32/` with `arm-none-eabi-gcc` on every push and PR, fail on compiler warnings, and report `arm-none-eabi-size` output.
- **Set up GitHub Actions CI in `Mimic-Bridge` and `Mimic-Sensors`** `XS` `ci` `python`
  Run `pytest` across supported Python versions (`3.9`–`3.12`) on every push and PR.
- **Add host-side C unit tests for `mimic_utils.c` and `Mimic_ParseCommand`** `S` `firmware` `testing`
  Compile pure C parsing functions on Linux `gcc` in CI and test edge cases (`ParsePin`, `ParseHexData`, quoted args, overlong lines).
- **Regenerate `STM32/Mimic.ioc` for `STM32F411CEU6` (or remove it)** `XS` `firmware`
  Align `Mimic.ioc` with the active 48-pin `STM32F411CEU6` BlackPill target.
- **Hardware-verify `I2C2`, `I2C3`, `SPI2`, and `SPI3` on a BlackPill** `S` `hardware` `testing`
  Test the newly wired BlackPill pin mappings (`I2C2`: `PB10/PB3`, `I2C3`: `PA8/PB4`, `SPI2`: `PB13-15`, `SPI3`: `PB3-5`) against a real sensor or logic analyzer and report results.

## Firmware Reliability

- **Add non-blocking DMA or ring-buffer TX for host UART** `M` `firmware`
  Replace blocking `HAL_UART_Transmit` in `mimic_core.c` with a TX ring buffer so responses never stall peripheral polling.
- **Extend SPI slave mode beyond `SPI1`** `M` `firmware`
  Support interrupt-driven register-map slave mode on `SPI2` (with configurable NSS/EXTI pin) so multiple SPI slaves can run.
- **Add `I2C_SLAVE_EVENTS` or write-dirty bitmask** `S` `firmware` `bridge`
  Expose a lightweight way for the host to detect which shadow registers were written by the master (replacing the old unused `wait_for_write()` stub).
- **Implement native `DAC_*` or `PWM` commands** `M` `firmware`
  Optionally expose STM32 timers (`PWM`) or native fast bit-bang DAC transfer for `DAC8552IDGKR.py` so analog output does not incur per-bit serial round-trips.
- **Add `CAPABILITIES` / protocol version command** `XS` `firmware` `bridge`
  Return firmware version, protocol version, and enabled peripherals as a structured line so `MimicBridge` can detect version skew on connect.
- **Remove legacy `USART6` / USB pin ambiguity note via optional USB-CDC transport** `L` `firmware`
  Investigate adding native USB CDC (`PA11/PA12`) as a build-time transport option alongside `USART2` (`PA2/PA3`).

## Bridge & Sensors

- **Add `MockTransport` / transport abstraction in `Mimic-Bridge`** `M` `python`
  Extract serial I/O behind a small transport interface so `TCP`/remote boards and tests plug in cleanly.
- **Add new `SensorBase` emulators** `S` `python` `sensors`
  Candidates: `BME280` (with humidity), `LIS3DH` / `ADXL345`, `INA219`, `AT24C32` EEPROM, or `$GPGGA` support in `GPSSimulator`.
- **Add YAML/JSON declarative sensor profile loader** `M` `python` `sensors`
  Let contributors define static/dynamic register maps without writing Python subclasses.
- **Clean up `DAC8552IDGKR.py` CLI vs library split** `S` `python`
  Separate the `DAC8552` driver class from the standalone diagnostic CLI (`examples/` or console script), and unify `voltage_to_code` / `code_to_voltage` scaling.
- **Verify `pip install` and quick-start flow on Linux, macOS, and Windows** `XS` `docs` `testing`
  Follow the Getting Started docs on a clean machine and report any friction.

## Documentation

- **Add logic analyzer captures for `I2C1` (MPU6050) and `SPI1` (BMP280)** `S` `docs` `testing`
  Commit real PulseView/scope screenshots illustrating working slave transactions.
- **Add a minimal wiring diagram (SVG) for `USART2` + `I2C1` + `SPI1` + `UART1`** `S` `docs`
  Supplement the real hardware photos in `Mimic-Docs/src/WIRING.md` with a clean pin-to-pin SVG schematic.
