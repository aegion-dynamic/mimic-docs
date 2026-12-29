# Setup & Quick Start

## 1. Prerequisites

- **Hardware:** STM32F411CEU6 BlackPill, ST-Link V2 programmer, 3.3V USB-to-TTL adapter (e.g., CP2102), jumper wires
- **Firmware toolchain:** `arm-none-eabi-gcc`, `make`, and `openocd` or `st-flash`
- **Host software:** Python `3.9+`

## 2. Build and Flash Firmware

```bash
git clone https://github.com/aegion-dynamic/Mimic-Firmware.git
cd Mimic-Firmware/STM32
make
```

This creates `build/Mimic.elf`, `build/Mimic.hex`, and `build/Mimic.bin`.

Flash using OpenOCD:

```bash
make flash
```

Or using `st-flash`:

```bash
st-flash write build/Mimic.bin 0x08000000
```

## 3. Connect Host Serial

Wire your USB-to-TTL adapter to `USART2` (`PA2` TX -> adapter `RXD`, `PA3` RX -> adapter `TXD`, `GND` -> `GND`). See [Wiring & Pinout](./WIRING.md).

On Linux, ensure your user belongs to the `dialout` group so you do not need `sudo`:

```bash
sudo usermod -aG dialout "$USER"
```

## 4. Install Python Packages

```bash
git clone https://github.com/aegion-dynamic/Mimic-Bridge.git
git clone https://github.com/aegion-dynamic/Mimic-Sensors.git

pip install -e ./Mimic-Bridge
pip install -e ./Mimic-Sensors
```

## 5. Verify Connection

Launch the interactive CLI (auto-detects the board by sending `VERSION`):

```bash
mimic
```

Or pass the port explicitly:

```bash
mimic --port /dev/ttyUSB0   # Linux / macOS
mimic --port COM3           # Windows
```

Inside the shell, test the onboard LED (`PC13` is active LOW):

```text
mimic > VERSION
MIMIC Firmware v1.1.0
Target: STM32F411CEU6 BlackPill
Host: USART2 (PA2 TX / PA3 RX)
...
mimic > PIN_SET_OUT C13
OK: C13 configured as OUTPUT
mimic > PIN_LOW C13
OK: C13 = LOW
mimic > PIN_HIGH C13
OK: C13 = HIGH
```

## 6. Start a Sensor Emulation

```bash
mimic simulate mpu6050
mimic simulate bmp280 --protocol spi
mimic simulate bmp280 --protocol i2c
mimic simulate gps --instance 1
```
