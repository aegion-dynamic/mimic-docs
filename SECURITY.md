# Security Policy

## Supported Versions

Only the `main` branch and the latest tagged release of each repository are supported for security fixes.

| Version | Supported |
| :--- | :--- |
| `main` | Yes |
| Latest release | Yes |
| Older releases | No |

## Reporting a Vulnerability

Please **do not** report security vulnerabilities in public GitHub issues.

Report privately via:
1. GitHub Security Advisory ("Report a vulnerability") on the affected repository, or
2. Email: `hello@aegiondynamic.com` (please prefix subject with `[SECURITY] MIMIC`).

Please include the affected repository, branch/commit, steps to reproduce, and impact.

## Scope
- Command parsing / buffer safety issues in `Mimic-Firmware`
- Unsafe code or dependency issues in `Mimic-Bridge` and `Mimic-Sensors`
- GitHub Actions workflow or supply-chain issues across the repositories
