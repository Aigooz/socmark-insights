# Changelog

## 1.0.0 (10000)

- Reset the public version line to `1.0.0`; version code `10000` keeps updates
  monotonic for devices already running the earlier test channel.
- Added a permanent software-update card at the top of the home screen. It
  shows the installed version and opens the in-app GitHub Releases updater.
- Added coordinated light and dark themes across the home, product details,
  ranking insights, update screen, and error feedback.
- Added product dossiers with official imagery, key specifications, complete
  verified fields, benchmark results, comparison, and source verification.
- Added the official upcoming-product rail and the vivo S70 series
  pre-announcement without presenting unverified specifications as facts.
- Bundled 190 verified leaderboard rows, eight authoritative ranking entries,
  and 15 official product images.
- Kept GitHub-only HTTPS downloads with size, SHA-256, package, version,
  minimum SDK, debug-flag, and signing-certificate verification.

## 6.3.0 (251)

- Added automatic foreground update checks on every home-screen resume.
- Added a home update banner and an Android update notification for strictly
  newer releases.
- Added notification permission handling on Android 13 and later.
- Added a persisted six-hour `JobScheduler` update check on Android 5.0 and
  later.
- Kept Android 15-20 startup safe by isolating the API 21 job implementation
  behind a compatibility entry point.
- De-duplicated repeated alerts for the same release without adding a failure
  cooldown, retry cap, disabled flag, or download circuit breaker.
- Retained unlimited in-task reconnect, validated Range continuation, and the
  complete APK integrity and signing checks.

## 6.2.0 (250)

- Removed the legacy application, launcher, more than forty old activities,
  `FixService`, JD/Kepler and advertising entry points, broad package queries,
  unused Wi-Fi/status-bar permissions, and every bundled native library.
- Reduced the runtime manifest to exactly three activities: simplified home,
  data insights, and the in-app updater.
- Made the verified snapshot paint immediately instead of attempting to open
  the legacy encrypted database before showing usable data.
- Kept first-party and authoritative third-party page checks as separately
  labeled supplements rather than treating them as the unavailable live API.
- Added clearer timeout, DNS, and connection-failure messages to update checks.
- Added build and regression guards that reject legacy runtime declarations
  and native libraries.
- Retained unlimited in-task reconnect, validated Range continuation, and the
  complete APK size, SHA-256, package, version, SDK, debug, and certificate
  verification chain without a download circuit breaker.
- Reduced the signed APK from 14,342,037 bytes to 9,024,345 bytes and kept the
  same test-channel signing certificate for in-place upgrades from 6.0.2 onward.

## 6.1.2 (244)

- Removed the remaining legacy-style double navigation from the home and
  data-insight screens.
- Compressed filters, toolbar actions, charts, product cards, and panels so
  the snapshot, four product images, ranking, and main data entry remain
  visible sooner.
- Added a compact section locator for ranking, full list, trend, composition,
  distribution, and source verification.
- Kept the bundled snapshot dated 2026-11-29 with 190 verified rows and
  fourteen bundled product images.
- Kept the empty upstream live-service boundary explicit; successful
  authoritative page verification remains separately labeled and is not
  represented as the original live API.

## 6.1.1 (243)

- Kept the concise offline-first home and data-insight flow introduced in
  6.1.0.
- Added automatic in-task reconnect for interrupted GitHub updates while
  preserving validated HTTP Range continuation.
- Retained unlimited retry with no persisted download circuit breaker.
- Applied the same green visual system to the in-app updater.
- Preserved the strict APK size, SHA-256, package, version, SDK, debug-flag,
  and signing-certificate checks.
- Added no claim that the empty upstream real-time service has recovered.

## 6.1.0 (242)

- Replaced the legacy launcher with a concise local-first home screen.
- Added direct phone imagery to the first screen and the insight view.
- Bundled 190 verified rows dated 2026-11-29: 32 phones, 28 mobile SoCs,
  14 desktop CPUs, and 19 distinct desktop GPUs.
- Unified ranking, comparison, trend, composition, and source verification
  behind one data-insight entry.
- Kept the live service failure path explicit; empty upstream responses are not
  presented as live data.

## 6.0.3 (235)

- Replaced the system download service with an in-app HTTPS streaming
  downloader.
- Added accurate byte progress, cancellation, `.part` resumption, and HTTP
  Range validation.
- Kept unlimited manual retry with no persisted failure cooldown, disabled
  flag, retry cap, or download circuit breaker.
- Preserved strict HTTPS host checks and APK size, SHA-256, package, version,
  minimum SDK, debug-flag, and signing-certificate verification.

## 6.0.2 (234)

- Moved the update transfer into the app to avoid system downloader scheduling
  and proxy incompatibilities.
- Preserved the fixed GitHub Releases manifest and the complete APK validation
  chain introduced in 6.0.1.

## 6.0.1 (233)

- Added in-app GitHub Releases update checks.
- Added resumable update downloads.
- Added strict update-manifest parsing and fixed-source validation.
- Added APK size, SHA-256, package, version, SDK, debug, and certificate checks.
- Added Android unknown-source permission handling and system-installer launch.
- Kept unlimited manual retry with no persisted download circuit breaker.

## 6.0.0 (232)

- Update-channel verification baseline used to test an in-place upgrade from
  `6.0.0` to `6.0.1`.
