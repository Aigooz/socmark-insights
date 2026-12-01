# Changelog

## 6.0.1 (233)

- Added in-app GitHub Releases update checks.
- Added resumable system downloads outside the app process.
- Added strict update-manifest parsing and fixed-source validation.
- Added APK size, SHA-256, package, version, SDK, debug, and certificate checks.
- Added Android unknown-source permission handling and system-installer launch.
- Kept unlimited manual retry with no persisted download circuit breaker.

## 6.0.0 (232)

- Update-channel verification baseline used to test an in-place upgrade from
  `6.0.0` to `6.0.1`.
