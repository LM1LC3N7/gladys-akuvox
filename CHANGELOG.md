# Changelog

All notable changes to this integration are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [semantic versioning](https://semver.org/).

Describe each change under `## [Unreleased]` as you make it. The Release
workflow moves that section under the version it ships, and the section becomes
the notes of the version's GitHub Release.

## [Unreleased]

## [0.1.5] - 2026-12-08

## [0.1.4] - 2026-12-08

## [0.1.3] - 2026-12-08

### Changed

- Trademark notice for Akuvox (no logo on the cover)

## [0.1.2] - 2026-12-02

### Security

- `ws` 8.23.1 in the lock (GHSA-37g9-w4hg-h9qr, memory exhaustion from unbounded pong replies; dependency of the integration SDK).

## [0.1.1] - 2026-11-06

### Added

- First version: Akuvox door phones and access controllers over their local
  HTTP API (none, Basic or Digest authentication), several devices.
- State of the door relays (read only) and one opening push button per relay,
  off by default, in automatic-close mode, never sent again.
- Scene triggers from the door log (door opened, access denied) and the call
  log (call).
- Refused credentials kept in `/data` (a salted 8-bit fingerprint) so a device
  is not asked again in a loop; lifted by new credentials or the test button.

[Unreleased]: https://github.com/LM1LC3N7/gladys-akuvox/compare/v0.1.5...HEAD
[0.1.5]: https://github.com/LM1LC3N7/gladys-akuvox/compare/v0.1.4...v0.1.5
[0.1.4]: https://github.com/LM1LC3N7/gladys-akuvox/compare/v0.1.3...v0.1.4
[0.1.3]: https://github.com/LM1LC3N7/gladys-akuvox/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/LM1LC3N7/gladys-akuvox/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/LM1LC3N7/gladys-akuvox/releases/tag/v0.1.1
