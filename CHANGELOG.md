# Changelog

All notable changes to the SerialRecord library for Processing will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- CHANGELOG.md to track version history
- CONTRIBUTING.md with guidelines for contributors
- ROADMAP.md outlining future feature plans
- Named constants for magic numbers (INITIAL_LINES_TO_SKIP, STARTUP_GRACE_PERIOD_MS, ERROR_SUPPRESSION_PERIOD_MS)
- Documentation warnings about public array field exposure

### Changed
- **BREAKING**: Updated Processing dependencies from 3.3.7 to 4.3
- Updated Java target from 1.7 to 1.8 for consistency with compiler settings
- Replaced deprecated `StringBuffer` with `StringBuilder` for better performance
- Changed `portMap` from `HashMap` to `ConcurrentHashMap` for thread safety
- Improved error reporting logic to correctly suppress errors during startup and report them after stabilization
- Changed `Boolean` wrapper to primitive `boolean` in Utils.java

### Fixed
- **Critical**: Fixed error reporting logic that was inverted (errors were only reported in first second, then silenced forever)
- **Critical**: Fixed `read(int[] values)` method that ignored its parameter
- **Critical**: Fixed potential thread safety issues with static HashMap
- Fixed typo in comment: "errros" → "errors"

### Security
- Improved thread safety by using ConcurrentHashMap for port connection management

## [0.4.1] - 2023-XX-XX

### Changed
- Log to canvas erases previous message, even if line length shrank
- User observer-like pattern for sending tx, rx -> CanvasLogger
- Move pRxLine, pTxLine to canvas logger
- Fix javadoc errors; exclude internal classes

## Previous Versions

Version history before 0.4.1 is not documented in this changelog.
See the [git commit history](https://github.com/osteele/Processing_SerialRecord/commits/) for details.

[Unreleased]: https://github.com/osteele/Processing_SerialRecord/compare/v0.4.1...HEAD
[0.4.1]: https://github.com/osteele/Processing_SerialRecord/releases/tag/v0.4.1
