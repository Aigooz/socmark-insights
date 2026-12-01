# SocMark Insights

This repository publishes the rebuilt **手机性能排行** Android package and the
fixed update feed used by the app.

## Latest release

- Releases: <https://github.com/Aigooz/socmark-insights/releases/latest>
- Update manifest:
  <https://github.com/Aigooz/socmark-insights/releases/latest/download/update.json>
- Update page: in the app, open the side menu and choose **检查更新**

The app reads only this repository's fixed GitHub Releases endpoint. It verifies
the release metadata, APK size, SHA-256, package name, version code, minimum
Android version, debug flag, and signing certificate before opening the system
installer.

Downloads run inside the app with an HTTPS streaming client. Incomplete files
are kept as `.part` files and resumed with a validated HTTP Range request.
Progress, cancellation, and retry are handled directly instead of delegating to
the device's system download service.

## Retry policy

The updater does not persist a failure cooldown, retry limit, disabled flag, or
download circuit breaker. A network, storage, checksum, or signature failure can
always be retried manually, and an incomplete `.part` file can be resumed. Only
duplicate concurrent work is collapsed to avoid starting the same task twice.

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
