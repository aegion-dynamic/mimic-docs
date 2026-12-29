# Contributing to MIMIC

Thank you for your interest in contributing to MIMIC — an open-source hardware bridge and sensor emulation toolkit by [Aegion Dynamic](https://github.com/aegion-dynamic).

This guide covers all four repositories:

| Repository | Language | Package / Output | Checks |
| :--- | :--- | :--- | :--- |
| [Mimic-Firmware](https://github.com/aegion-dynamic/Mimic-Firmware) | C (STM32 HAL) | `STM32/build/Mimic.{elf,hex,bin}` | `make -C STM32 clean all` (zero warnings) |
| [Mimic-Bridge](https://github.com/aegion-dynamic/Mimic-Bridge) | Python >=3.9 | `mimic-bridge` (CLI: `mimic`) | `pytest` |
| [Mimic-Sensors](https://github.com/aegion-dynamic/Mimic-Sensors) | Python >=3.9 | `mimic-sensors` | `pytest` |
| [mimic-docs](https://github.com/aegion-dynamic/mimic-docs) | Markdown / HTML | `Mimic-Docs/book/` | `mdbook build` |

---

## Ground Rules

1. **Be respectful.** Follow our [Code of Conduct](CODE_OF_CONDUCT.md).
2. **Keep PRs focused.** One bug fix, feature, or doc update per pull request.
3. **Never commit build artifacts or binaries.** Compiled objects (`STM32/build/`), `Mimic-Docs/book/`, `*.egg-info/`, and external tool binaries belong in `.gitignore` or GitHub Releases, never in git history.
4. **Document only what actually exists.** If you change commands, pins, or APIs, update `mimic-docs` in the same cycle. Do not write documentation for unimplemented features unless clearly marked as **Planned**.
5. **Verify before opening a PR.** Build the firmware, run `pytest` on Python repos, and run `mdbook build` on docs changes. If you changed hardware behavior, note which board and wiring you tested on.

---

## Local Setup

### Firmware (`Mimic-Firmware`)
Requires `arm-none-eabi-gcc` and `make` (plus `openocd` or `st-flash` for flashing):

```bash
git clone https://github.com/aegion-dynamic/Mimic-Firmware.git
cd Mimic-Firmware/STM32
make
```

### Python Packages (`Mimic-Bridge` and `Mimic-Sensors`)
Install in editable mode with dev dependencies:

```bash
git clone https://github.com/aegion-dynamic/Mimic-Bridge.git
git clone https://github.com/aegion-dynamic/Mimic-Sensors.git

pip install -e "./Mimic-Bridge[dev]"
pip install -e "./Mimic-Sensors[dev]"

pytest Mimic-Bridge
pytest Mimic-Sensors
```

### Documentation (`mimic-docs`)
Requires [`mdbook`](https://rust-lang.github.io/mdBook/) (`0.4.x`):

```bash
git clone https://github.com/aegion-dynamic/mimic-docs.git
cd mimic-docs/Mimic-Docs
mdbook build
```

---

## How to Contribute

1. **Pick a task** from [TASKS.md](TASKS.md) or open issues labeled `good first issue` / `help wanted`.
2. **Claim it** by commenting on the issue with `"I'd like to take this."` (If you don't have an update after two weeks, let us know or we'll reopen it for others.)
3. **Fork & branch** from `main` using a descriptive branch name (e.g., `fix/parse-pin-validation`, `feat/sensors-lis3dh`).
4. **Follow repository conventions:**
   - **`Mimic-Firmware` (C):** 4-space indentation, STM32 HAL conventions, keep MCU code **sensor-agnostic** (no hardcoded sensor IDs or calibration tables), use `Mimic_EnableGPIOClock()` and bounded string operations.
   - **`Mimic-Bridge` (Python):** PEP 8, type hints for public APIs, update `tests/test_bridge.py` using `FakeSerial` so changes stay testable without hardware.
   - **`Mimic-Sensors` (Python):** PEP 8, inherit slave emulators from `SensorBase` (implement `setup()` and `step(t)`), register CLI plugins under `[project.entry-points."mimic.sensors"]` in `pyproject.toml`, and add unit tests in `tests/`.
   - **`mimic-docs` (Markdown):** Concise, factual, verified against actual code and `HELP` output.
5. **Commit messages** use Conventional Commits:
   - `feat:` — new capability
   - `fix:` — bug fix
   - `docs:` — documentation only
   - `test:` — tests only
   - `refactor:` — restructuring without behavior change
   - `ci:` — build or workflow changes
6. **Open a PR** targeting `main`, fill out the PR template, link the issue (`Closes #...`), and list how you tested it.

---

## Significant Changes

Before starting major changes that affect:
- the serial protocol format between `Mimic-Firmware` and `Mimic-Bridge`,
- the default STM32F411CEU6 pinout (`USART2` host, `I2C1-3`, `SPI1-3`, `USART1/6`),
- the public `MimicBridge` or `SensorBase` API, or
- adding a new MCU target,

open a [GitHub Discussion](https://github.com/aegion-dynamic/mimic-docs/discussions) or issue first to align on design.

---

## Questions & Security

- General questions & design ideas: [GitHub Discussions](https://github.com/aegion-dynamic/mimic-docs/discussions)
- Security vulnerabilities: **do not** open a public issue — follow [SECURITY.md](SECURITY.md).
