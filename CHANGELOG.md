# Changelog

All notable changes to CodexGuard are documented here. This project follows a simple versioned release format. Dates and verification claims are included only where supported by project records.

## [0.1.0] — 2026-11-15

First published release.

### Added
- Offline, read-only command-line scanner for selected Codex configuration, environment example, and project instruction files.
- Seven heuristic security checks, CG-001 through CG-007.
- Text, JSON, and Markdown reports, severity filtering, and documented exit codes.
- Bounded filesystem discovery and reads, symlink-aware traversal, sanitized errors, and selected common-secret redaction.
- Synthetic vulnerable and hardened fixtures.
- Python package metadata and the `codexguard` console entry point.
- Docker usage example and security-focused documentation, including architecture, threat model, security boundaries, and CLI reference.
- MIT licence.

### Verification recorded for 0.1.0
The project's [Experiment Results](docs/experiment-results.md) and [Project Status](docs/project-status.md) record a local Python 3.12.16 pre-publication verification on 2026-11-15: 63 tests passed with pytest 9.0.3; Ruff and Bandit reported clean; pip-audit reported no known vulnerabilities for the listed dependency sets; package/CLI checks passed; synthetic vulnerable and hardened fixture scans produced the documented outcomes.

These are historical, locally recorded results, not a claim that hosted GitHub Actions passed or that this commit has been freshly tested. The same records explicitly state that remote CI was not run at the time. Re-run checks before relying on this release in a production environment.

[0.1.0]: https://github.com/thunderstorm009/codex_guard/tree/main
