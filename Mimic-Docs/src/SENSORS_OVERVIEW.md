# Sensors & `SensorBase` (`mimic-sensors`)

`Mimic-Sensors` contains Python sensor emulators (built on `SensorBase`) plus a master-mode hardware driver for the TI `DAC8552`.

## Included Modules

| Module | Class | Type | Bus / Pins |
| :--- | :--- | :--- | :--- |
| `mpu6050.py` | `MPU6050Simulator` | Slave emulator | `I2C1–3` (default `I2C1`, `0x68`) |
| `bmp280.py` | `BMP280Simulator` | Slave emulator | `SPI1` slave or `I2C1–3` (default `SPI1`) |
| `gps.py` | `GPSSimulator` | UART stream | `USART1` (`PA9/PA10`) or `USART6` (`PA11/PA12`) |
| `DAC8552IDGKR.py` | `DAC8552` | **Master driver** | GPIO bit-bang or `SPI` master (physical chip) |

## `SensorBase` API

Defined in `mimic_sensors/base.py`:

```python
from abc import ABC, abstractmethod
from mimic.bridge import MimicBridge

class SensorBase(ABC):
    name: str = ""

    def __init__(self, bridge: MimicBridge, rate_hz: float = 10.0): ...

    @abstractmethod
    def setup(self) -> bool: ...

    @abstractmethod
    def step(self, t: float) -> None: ...

    def start(self) -> None: ...  # Calls setup(), then loops step(t) at rate_hz
    def stop(self) -> None: ...   # Stops the loop cleanly
```

## Plugin Discovery (`mimic.sensors`)

`Mimic-Bridge`'s CLI discovers sensors dynamically through Python entry points declared in `Mimic-Sensors/pyproject.toml`:

```toml
[project.entry-points."mimic.sensors"]
mpu6050 = "mimic_sensors.mpu6050:MPU6050Simulator"
bmp280 = "mimic_sensors.bmp280:BMP280Simulator"
gps = "mimic_sensors.gps:GPSSimulator"
```

Any third-party package can register additional `SensorBase` subclasses under the same `mimic.sensors` group without modifying `Mimic-Bridge`.

## Testing

```bash
pip install -e "./Mimic-Sensors[dev]"
pytest Mimic-Sensors
```
