# Changelog

All notable changes to Portpult. Format based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), versions follow [Semantic Versioning](https://semver.org/). Packages are only published on the [download page](https://landwehr.dev/portpult/download).

## [0.1.2] - December 2026

### Security
- Updated the JSON library `serde_json` from 1.0.154 to 1.0.157 (RUSTSEC-2026-0649, RUSTSEC-2026-0650).

### Changed
- License text in the app and the terms of use no longer name COPR. Unchanged copies may still be passed on free of charge, for example through Flathub, as long as the license notice stays intact.
- Terms of use for Portpult (app), version 7 December 2026, shown again at first start.
- Update check now offers version 0.1.2.

## [0.1.1] - December 2026

### Changed
- License text in the app: unchanged copies may be passed on free of charge; modified versions may not.
- Terms of use for Portpult (app), version 6 December 2026, also shown at first start.
- Update check now offers version 0.1.1.

## [0.1.0] - December 2026

First public release, for Linux x86_64 (`.deb`, `.rpm`).

### Free
- Sessions and workbenches, several servers open side by side.
- SFTP file transfer with conflict handling (skip, rename, replace).
- Editor for files on the server.
- Server diagnostics: live metrics, change timeline per session, connection diagnosis.
- Keys and security: system keyring, FIDO2 security keys, key library, host key change warning.
- Interface in German, English, French and Spanish; free color palettes.

### Pro
- Vault, install helper, production guard, evidence (change log and checksum reports), runbooks, folder compare, jump hosts and tunnels.
- Planned, not part of 0.1.0: operations (check profiles, server overview, several hosts side by side).

[0.1.2]: https://landwehr.dev/portpult/download
[0.1.1]: https://landwehr.dev/portpult/download
[0.1.0]: https://landwehr.dev/portpult/download
