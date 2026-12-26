# Releasing CodexGuard

This document is the maintainer checklist for preparing a tagged release. A release is not complete until the checks below have been run against the exact commit being tagged and the resulting evidence is published.

## Current published version

The project metadata currently declares version `0.1.0` in `pyproject.toml`. The corresponding history is recorded in [CHANGELOG.md](../CHANGELOG.md). The 2026-11-15 verification notes are historical local evidence; they are not a substitute for a fresh run on the release commit.

## Install from a checkout

Requirements: Python 3.9 or newer, Git, and pip.

```sh
git clone https://github.com/thunderstorm009/codex_guard.git
cd codex_guard
python -m venv .venv
. .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -e .
codexguard --help
codexguard version
```

On Windows PowerShell, activate with `.venv\\Scripts\\Activate.ps1`.

## Reproducible verification

Run from the repository root in a clean environment. Use the project's declared optional dependency groups:

```sh
python -m pip install -e ".[test,dev]"
python -m pytest -v
ruff check codexguard tests
bandit -q -r codexguard
python -m pip check
```

Build and inspect the package:

```sh
python -m pip install build
python -m build
python -m pip install --force-reinstall dist/*.whl
codexguard --help
codexguard version
```

Run both synthetic fixture scans. The vulnerable fixture is expected to report findings and return exit code 1; the hardened fixture is expected to return 0:

```sh
codexguard scan fixtures/vulnerable --format json
codexguard scan fixtures/hardened --format json
```

The first command's non-zero exit is expected when findings meet the configured threshold. Capture output and exit status without exposing any real credentials. Never use production secrets or private configuration as test data.

If using the Docker example, follow [Docker Guide](docker-guide.md). Docker checks are supplementary and do not prove complete isolation.

## Before tagging

- [ ] Confirm the version in `pyproject.toml` and add a matching dated section to [CHANGELOG.md](../CHANGELOG.md).
- [ ] Run the full test suite and all selected static/dependency/security checks on the exact commit.
- [ ] Record OS, Python and tool versions, exact commands, outcomes, exit codes, and any skipped checks.
- [ ] Verify both synthetic fixtures and inspect report redaction.
- [ ] Review the wheel/source distribution and clean-environment installation.
- [ ] Review the diff for accidental credentials, personal data, generated files, and unverified claims.
- [ ] Confirm GitHub Actions results have completed successfully; link the actual workflow runs in the release notes. A workflow file alone is not evidence of a passing run.
- [ ] Confirm the MIT licence and documentation are included in the source distribution/repository.
- [ ] Create an annotated version tag (for example, `v0.1.0`) pointing at the verified commit and publish release notes copied from the matching changelog section.
- [ ] Attach artifacts only if they were built from the tagged commit and their provenance is clear.

## Release evidence template

Copy this section into the release notes or a dated verification record:

- Version and commit:
- Date:
- OS / architecture:
- Python version(s):
- Dependency/tool versions:
- Exact test command and result:
- Ruff / Bandit / dependency audit results:
- Package build and clean-install result:
- Vulnerable fixture: files / findings / errors / exit code:
- Hardened fixture: files / findings / errors / exit code:
- Hosted CI workflow run URLs:
- Docker result (if run):
- Known limitations and skipped checks:

Do not describe a check as passing unless it was run against the stated commit. Keep historical results clearly labelled as historical.
