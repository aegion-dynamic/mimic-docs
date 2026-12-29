# MIMIC Governance

This document describes how the MIMIC project is governed under Aegion Dynamic Solutions LLP.

## Project Roles

### Maintainers
Maintainers hold write access across the MIMIC repositories, review and merge pull requests, triage issues, and coordinate releases.

**Current Maintainer:**
- [@Karthik-Sarvan](https://github.com/Karthik-Sarvan) — Aegion Dynamic Solutions LLP

**Becoming a Maintainer:**
Sustained contribution across code, tests, docs, or community support (typically 5+ merged PRs over at least 3 months, plus a track record of constructive reviews and issue triage), nominated and approved by an existing maintainer.

### Reviewers
Trusted contributors invited by maintainers after consistent domain contributions (typically 3+ merged PRs in a repository) to help review pull requests.

### Contributors
Anyone who submits a merged PR, reproducible bug report, hardware test result, or documentation improvement.

## Decision Making

### Day-to-Day Changes
Bug fixes, documentation corrections, unit tests, and minor backward-compatible features proceed via standard pull requests on `main`.

### Significant Changes
For changes affecting the serial protocol, default hardware pinout, public Python APIs (`MimicBridge` / `SensorBase`), or adding a new MCU target, please open a [GitHub Discussion](https://github.com/aegion-dynamic/mimic-docs/discussions) (proposal / mini-RFC) before writing large amounts of code. Once consensus is reached and recorded in the discussion or a linked issue, implementation can proceed.

Aegion Dynamic retains final stewardship authority to keep the four repositories aligned and maintainable.

## Code of Conduct Enforcement
Enforcement is handled by the maintainers per [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).
