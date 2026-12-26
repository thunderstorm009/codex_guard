# CodexGuard Roadmap

This roadmap describes intended work, not promises or completed capabilities. Priorities may change as the project receives feedback. Please open an issue before beginning substantial work so scope and security implications can be discussed.

## Current release: 0.1.0

CodexGuard 0.1.0 is an early, independent, MIT-licensed release of an offline, read-only heuristic auditor for selected AI-agent configuration and instruction files.

Current scope:
- Seven heuristic checks (CG-001 through CG-007).
- Bounded discovery and reads for supported file types.
- Text, JSON, and Markdown reports.
- Redaction of selected common secret patterns.
- Synthetic vulnerable and hardened fixtures.
- CLI, architecture, threat-model, security-boundary, and usage documentation.

See [CHANGELOG.md](CHANGELOG.md), [Project Status](docs/project-status.md), and [Experiment Results](docs/experiment-results.md). Historical test evidence is dated and must not be interpreted as a fresh CI run.

## Priorities

### P0 — Reliability and release hygiene
- [ ] Run the full test suite on currently supported Python versions in clean environments and publish fresh, reproducible results.
- [ ] Add or verify hosted GitHub Actions checks for tests, linting, dependency auditing, and secret scanning; record actual run links.
- [ ] Verify source distribution and wheel contents, installation from a clean environment, and CLI entry points.
- [ ] Review dependency pins and supported Python versions; clearly distinguish compatibility from security-supported runtimes.
- [ ] Establish a repeatable release checklist and publish signed/versioned release notes when release tooling is available.

### P1 — Detection quality
- [ ] Build a documented rule test matrix covering positive, negative, boundary, malformed, and platform-specific cases.
- [ ] Measure false positives and false negatives against a clearly described synthetic corpus.
- [ ] Add rule-specific confidence and evidence guidance without presenting heuristic matches as proof of exploitability.
- [ ] Expand supported configuration patterns only when they can be parsed safely as inert data.
- [ ] Document detection gaps and configuration formats that are intentionally out of scope.

### P1 — Portability and filesystem safety
- [ ] Exercise filesystem traversal tests on Linux, macOS, and Windows.
- [ ] Review descriptor/no-follow behavior and document platform-specific guarantees.
- [ ] Expand regression coverage for symlinks, path replacement races, unusual file types, permission errors, and resource limits.
- [ ] Keep scan-time behavior offline and avoid intentional writes to the scan target.

### P2 — Developer experience
- [ ] Add concise examples for common Codex project layouts and explain exactly which files are discovered.
- [ ] Improve machine-readable report schema documentation and consider a schema version.
- [ ] Add a practical integration guide for local developer workflows and CI, without implying CodexGuard enforces agent permissions.
- [ ] Improve packaging and installation guidance after a distribution channel is established.

### P2 — Community and maintenance
- [ ] Triage issues and label bounded documentation, test, and rule improvements as good first issues.
- [ ] Review external contributions with a security-focused checklist.
- [ ] Publish a support policy for bug reports and security-sensitive reports.
- [ ] Track compatibility changes in the changelog.

## Out of scope unless separately designed and reviewed

- Executing scanned scripts, hooks, MCP servers, or repository instructions.
- Automatically changing or deleting project configuration.
- Claiming that a clean scan proves a repository or agent setup is safe.
- Enforcing access control over Codex or other AI agents.
- Uploading scanned repository contents or reports to a remote service.

## How to influence the roadmap

Open a GitHub issue with the problem, a minimal synthetic example, expected behavior, security impact, and any compatibility considerations. For a proposed rule, include both positive and negative examples and explain likely false positives.

Roadmap items are proposals until implemented, tested, documented, and released.
