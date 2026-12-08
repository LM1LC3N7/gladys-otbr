# Changelog

All notable changes to this integration are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [semantic versioning](https://semver.org/).

Describe each change under `## [Unreleased]` as you make it. The Release
workflow moves that section under the version it ships, and the section becomes
the notes of the version's GitHub Release.

## [Unreleased]

## [0.1.3] - 2026-12-08

### Changed

- Cover: the official logo of OpenThread (with its trademark notice)

## [0.1.2] - 2026-12-03

### Security

- `ws` 8.23.1 in the lock (GHSA-37g9-w4hg-h9qr, memory exhaustion from unbounded pong replies; dependency of the integration SDK).

### Fixed

- The User-Agent now carries the real version (it said 0.1.0).

## [0.1.1] - 2026-11-11

### Added

- First version: one OpenThread Border Router read through its local REST API
  (`GET /node`, `GET /node/dataset/active`): Thread role, Thread network up,
  Thread routers, network name, channel, PAN ID, extended PAN ID, active
  dataset present, last action; camelCase and PascalCase servers.
- The network key and the PSKc of the active dataset are never kept, logged,
  shown, published nor written to `/data`.
- "Disable Thread" and "Enable Thread" buttons of the configuration screen,
  refused unless allowed, two clicks, the same border router checked, the
  outcome read back; never a switch nor a feature of the device.

### Fixed

- A Thread action is refused while the configuration was not read again from
  Gladys after a reconnection (the option may have changed meanwhile).
- After a change of address, the device of the old border router is marked
  unreachable.
- `http://host:80` keeps port 80; the outcome of an action is kept under the
  address of the click; a 429/5xx met by a click pauses; a refused PUT is read
  again 20 s later; the restart status says when the first reading comes; an
  action no longer waits for the publication of the reading it cuts; an
  action ends within 45 s.

[Unreleased]: https://github.com/LM1LC3N7/gladys-otbr/compare/v0.1.3...HEAD
[0.1.3]: https://github.com/LM1LC3N7/gladys-otbr/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/LM1LC3N7/gladys-otbr/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/LM1LC3N7/gladys-otbr/releases/tag/v0.1.1
