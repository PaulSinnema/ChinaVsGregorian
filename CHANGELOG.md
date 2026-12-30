# Changelog

All notable changes to this project are documented in this file.

## [1.0.8] - 2026-12-30
### Added
- CHANGELOG.md.

## [1.0.7] - 2026-12-30
### Added
- Date of birth can also be entered as a Chinese date (year, month incl. leap month, day); Gregorian and Chinese input stay in sync.
- Reusable `ChineseDateInput` component, also used by the Chinese → Gregorian converter.

### Changed
- Default date of birth is now Chinese 1981, month 11, day 23 (18 December 1981 Gregorian).

## [1.0.6] - 2026-10-27
### Changed
- README.md translated to English.

## [1.0.5] - 2026-10-27
### Added
- README.md.

## [1.0.4] - 2026-10-27
### Added
- Chinese birthday section: Gregorian date of birth and target year, lunar birthday in that year, regular birthday and a 10-year overview with the difference in days.

## [1.0.3] - 2026-10-27
### Fixed
- Local debug ports changed to 7331/5431; 5311 and 5331 fall within a Windows-reserved port range.

## [1.0.2] - 2026-10-27
### Fixed
- First attempt to fix the local port binding error (`SocketException 10013`).

## [1.0.1] - 2026-10-27
### Added
- Initial version: Blazor WebAssembly single-page app.
- Gregorian → Chinese and Chinese → Gregorian conversion, Chinese New Year table.
- Version number shown top-right.
- GitHub Pages deployment (`deploy.yml`) with automatic update via `version.json`, bypassing the GitHub Pages and browser cache.
