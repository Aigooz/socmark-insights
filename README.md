# SocMark Insights

This repository publishes the rebuilt **手机性能排行** Android package and the
fixed update feed used by the app.

## Download

Direct APK:

<https://github.com/Aigooz/socmark-insights/releases/download/v1.0.0/socmark-1.0.0-insights-signed.apk>

## Latest release

- Releases: <https://github.com/Aigooz/socmark-insights/releases/latest>
- Update manifest:
  <https://github.com/Aigooz/socmark-insights/releases/latest/download/update.json>
- Update page: in the app, tap the permanent **软件更新** card at the top of the
  home screen or **检查更新** in the header.

The app reads only this repository's fixed GitHub distribution endpoints. It verifies
the release metadata, APK size, SHA-256, package name, version code, minimum
Android version, debug flag, and signing certificate before opening the system
installer.

Update checks and APK transfers use this repository's `main` branch through
GitHub Raw first. If that endpoint is unavailable, the app automatically
retries the matching GitHub Releases asset.

Downloads run inside the app with an HTTPS streaming client. Incomplete files
are kept as `.part` files and resumed with a validated HTTP Range request.
Progress, cancellation, and retry are handled directly instead of delegating to
the device's system download service.

Starting with `1.0.0`, the home screen always shows the installed version and a
visible software-update entry. The app also checks when the home screen starts
or returns to the foreground. A newer release produces both an in-app banner
and a system notification. Android 5.0 and later schedules a persisted six-hour
`JobScheduler` check subject to normal system background policy. Android 13 and
later asks for notification permission.

## Simplified runtime

The simplified rebuild removes the legacy launcher, application subclass,
`FixService`, third-party commerce/advertising entry points, broad package
queries, unused network/status-bar permissions, and all bundled native
libraries. The manifest exposes only four activities: the simplified home,
data insights, product details, and the in-app updater.

The insight screen no longer waits on the old encrypted database. Its verified
snapshot paints immediately, and successful authority checks can only add
separately labeled records. This reduces dependence on the unavailable
upstream service while preserving the original data's source boundaries.

## Data status

The app remains offline-first. Its bundled snapshot is dated `2026-11-29` and
contains 190 verified rows covering 32 phones, 28 mobile SoCs, 14 desktop CPUs,
and 19 distinct desktop GPUs. Fifteen bundled product images are shown both
on the home screen and in the insight view.

Successful first-party and authoritative third-party page reads can add
separately labeled rows to the visible dataset. The upstream real-time service
was still returning an empty business payload when this release was built. The
app labels the bundled snapshot as offline data instead of presenting it as
the original live service.

## Retry policy

The updater does not persist a failure cooldown, retry limit, disabled flag, or
download circuit breaker. Transient transfer failures automatically reconnect
from the validated `.part` offset without a retry cap. A network, storage,
checksum, or signature failure can also be retried manually. Only duplicate
concurrent work is collapsed to avoid starting the same task twice, and a
single update version is notified only once to avoid repeated alerts.

## Signing and upgrade compatibility

These packages are rebuilt test-channel builds signed with:

`CN=SocMark Test Build, OU=Local Verification, O=Not Original Publisher, C=CN`

Certificate SHA-256:

`d87cc37c2a41c618b4c8d572a336bbce6b99f81a9061961cdeb6a5d7c4e933e7`

Android requires an update to use the same signing certificate as the installed
package. The original `5.3.1` package used a different, unavailable publisher
certificate. It therefore cannot be upgraded in place to this test channel.
Existing original-signature users must uninstall the old app before installing
the test build. Later builds from this repository can upgrade this test channel
in place as long as the certificate above remains unchanged.

This is not an official publisher release. The APK contains a rebuilt package
based on the user's local project and is distributed to validate the update
pipeline.

## Verification

Each release includes:

- the signed single-APK artifact;
- `update.json`, containing the version, size, SHA-256, and release notes;
- `SHA256SUMS`, containing checksums for every downloadable file.

Do not install a package whose SHA-256 or signing certificate differs from the
values published in the corresponding release.
