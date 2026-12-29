# GPS (UART NMEA Emulator)

`GPSSimulator` streams checksummed NMEA 0183 **`$GPRMC`** sentences over `USART1` (default, `9600` baud) or `USART6`.

## Wiring (`USART1`, default)

| BlackPill | DUT | Signal |
| :--- | :--- | :--- |
| `PA9` (`USART1_TX`) | `RX` | NMEA data output |
| `PA10` (`USART1_RX`) | `TX` | Optional |
| `GND` | `GND` | Common ground |

> **Tip:** Prefer `USART1` (`--instance 1`) over `USART6` (`--instance 6`), because `PA11`/`PA12` are shared with the BlackPill USB D-/D+ lines.

## Sentence Format

Each tick (`1 Hz` default) increments latitude and longitude by `0.0001°` (starting at `12.9716, 77.5946`) and emits a `$GPRMC` sentence with a bitwise XOR checksum:

```text
$GPRMC,123519,A,1258.2960,N,07735.6760,E,0.0,0.0,160526,,,A*XX
```

`GPSSimulator` currently emits `$GPRMC` only (not `$GPGGA`, `$GPGSV`, or `$GPGLL`) and does not yet include a CSV/KML/GPX trajectory file loader.

## Usage

```bash
mimic simulate gps --instance 1
```

Or from Python:

```python
from mimic import MimicBridge
from mimic_sensors import GPSSimulator

with MimicBridge() as bridge:
    GPSSimulator(bridge, instance=1, baud=9600, lat=12.9716, lon=77.5946).start()
```
