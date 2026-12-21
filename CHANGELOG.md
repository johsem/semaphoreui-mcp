# Changelog

User-facing changes are recorded here. Versions follow `MAJOR.MINOR.PATCH`;
prerelease versions use Python's `a`, `b` or `rc` suffixes. Before version 1.0,
minor releases may change interfaces; release notes will identify migration steps.

## Unreleased

### Added

- A hardened systemd service template and setup instructions for Linux hosts,
  with the unit included in source distributions.
- An opt-in core tool profile for common project and task workflows, while
  retaining the complete catalogue as the default.
- Contributor guidance, issue and pull request templates, private security
  reporting instructions, and a documented catalogue maintenance process.
- Automated dependency updates and broader Python compatibility checks.
- A release workflow with validated version tags, GitHub distribution assets and
  checksums, multi-platform GHCR containers, and optional PyPI Trusted Publishing.

### Changed

- Update uv to 0.13.17 in Docker and CI to protect cached files during wheel
  installation.
- Updated uv in the container and CI installers to 0.13.13 for signed-URL
  credential redaction and package-index authentication fixes.
- Updated uv in the container and CI installers to 0.13.10 for the ZIP archive
  validation fix (GHSA-vjvj-3m3f-fgmm).
- Require OpenTelemetry API 1.45.2 or newer for the trace-context parsing
  security fix in package installs as well as locked environments.
- Added live Community smoke coverage for Semaphore v2.20.23 and documented
  the workflow route change outside that test.
- Documented Semaphore v2.19.18's configurable login-session inactivity timeout
  and the pending live validation while its Community image is unavailable.
- Clarified that the bundled Semaphore schema source version is provenance, not a
  runtime version restriction; removed fixed tool counts from user-facing copy.
- Added live compatibility checks against older, catalogue-source and prerelease
  Semaphore versions.

The repository currently declares version `0.1.0`. These entries describe work
awaiting a tagged release; they do not imply that packages have been published.
