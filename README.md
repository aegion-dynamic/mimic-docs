# MIMIC Documentation

Documentation, landing page, and community governance files for the **MIMIC** hardware bridge and sensor emulation project by Aegion Dynamic Solutions LLP.

## Repositories

| Repository | Package / Output | Language | Purpose |
| :--- | :--- | :--- | :--- |
| [Mimic-Firmware](https://github.com/aegion-dynamic/Mimic-Firmware) | `Mimic.bin` / `Mimic.elf` | C | STM32F411CEU6 (BlackPill) serial command & slave emulation firmware |
| [Mimic-Bridge](https://github.com/aegion-dynamic/Mimic-Bridge) | `mimic-bridge` (CLI: `mimic`) | Python | Serial bridge library, interactive terminal, and plugin-based `simulate` CLI |
| [Mimic-Sensors](https://github.com/aegion-dynamic/Mimic-Sensors) | `mimic-sensors` | Python | `SensorBase`, sensor emulators (`mpu6050`, `bmp280`, `gps`), and `DAC8552` master driver |
| [mimic-docs](https://github.com/aegion-dynamic/mimic-docs) | GitHub Pages (`mdBook`) | Markdown / HTML | Technical documentation, landing page, and contribution guidelines |

## Building the Documentation Locally

Requires [`mdbook`](https://rust-lang.github.io/mdBook/).

```bash
cd Mimic-Docs
mdbook build
mdbook serve   # Optional local preview
```

Output is generated in `Mimic-Docs/book/` (gitignored) and deployed by [.github/workflows/mdbook.yml](.github/workflows/mdbook.yml).

## Community Files

- [CONTRIBUTING.md](CONTRIBUTING.md) — How to contribute across all repositories
- [TASKS.md](TASKS.md) — Curated contributor tasks grounded in the current codebase
- [GOVERNANCE.md](GOVERNANCE.md) — Roles and decision-making process
- [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) — Contributor Covenant v2.1
- [SECURITY.md](SECURITY.md) — Private vulnerability reporting
- [MAINTAINERS.md](MAINTAINERS.md) — Current maintainers

## License

MIT License — see [LICENSE](LICENSE).
