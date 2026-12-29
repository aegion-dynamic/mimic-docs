# Bridge Library & CLI (`mimic-bridge`)

`Mimic-Bridge` provides the synchronous Python API (`mimic`) and the `mimic` command-line tool (built with `pyserial` and `click`).

## Installation

```bash
pip install -e ./Mimic-Bridge
```

To install `mimic-sensors` as well:

```bash
pip install -e ./Mimic-Sensors
```

## CLI Usage

```bash
# Auto-detect the BlackPill on available serial ports and open the interactive shell
mimic

# Specify port and baud rate explicitly
mimic --port /dev/ttyUSB0 --baud 115200

# Show CLI version or help
mimic --version
mimic --help

# Run a sensor plugin discovered via 'mimic.sensors' entry points
mimic simulate mpu6050
mimic simulate bmp280 --protocol spi
mimic simulate bmp280 --protocol i2c
mimic simulate gps --instance 1
```

Inside the interactive shell, type firmware commands directly (e.g., `VERSION`, `STATUS`, `HELP`, `PIN_SET_OUT C13`, `PIN_LOW C13`). Type `exit` or press `Ctrl+C` to quit.

## Python API

### `MimicBridge`

```python
from mimic import MimicBridge, I2CSlave, SPISlave

with MimicBridge(port=None, baud=115200, timeout=1.0) as bridge:
    print(bridge.execute("VERSION"))
    bridge.execute("PIN_SET_OUT C13")
    bridge.execute("PIN_LOW C13")
```

- `discover_ports() -> List[str]` — lists available serial ports via `pyserial`.
- `connect() -> bool` — sends `VERSION` and checks for `"MIMIC"` in the response.
- `disconnect() -> None` — closes the serial port.
- `send_command(cmd: str) -> None` — writes `f"{cmd}\r\n"` and flushes.
- `read_response() -> List[str]` — reads until the trailing `> ` prompt or `timeout`, returning stripped non-empty lines.
- `execute(cmd: str) -> List[str]` — calls `send_command` then `read_response`.
- Context manager (`with MimicBridge() as bridge:`) connects on entry (raising `RuntimeError` if not found) and disconnects on exit.

### `I2CSlave` and `SPISlave`

Both wrap the firmware's generic shadow register commands (`REG_SET`, `REG_DATA`, `REG_GET`), automatically chunking bulk writes into `32`-byte commands:

```python
i2c = I2CSlave(bridge, instance=1)
assert i2c.init(0x68)
i2c.set_register(0x75, 0x68)
i2c.set_registers(0x3B, [0x00, 0x01, 0x00, 0x02])
print(i2c.get_registers(0x3B, 4))
```

```python
spi = SPISlave(bridge, instance=1)  # SPI1 slave only in current firmware
assert spi.init(speed=1000000, cpol=0, cpha=0)
spi.set_register(0x50, 0x58)  # 7-bit masked address for 0xD0
```

## Examples & Tests

- `examples/gpio_blink.py` — toggles `PC13` and speeds up when `PB0` is pulled LOW.
- `examples/button_wait.py` — blocks until `PB0` goes LOW.
- `tests/test_bridge.py` — zero-hardware `pytest` suite using a `FakeSerial` stub (`pytest Mimic-Bridge`).
