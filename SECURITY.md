# Security

## Update trust boundary

The client pins the update manifest to:

`https://github.com/Aigooz/socmark-insights/releases/latest/download/update.json`

The APK URL is derived from a strictly validated asset name in that manifest.
The updater does not accept arbitrary URLs, a custom DNS resolver, a custom
`TrustManager`, or a hostname-verifier override.

The application downloads the APK itself over HTTPS and follows at most five
redirects, all of which must remain on `github.com` or
`*.githubusercontent.com`. Incomplete data stays in a `.part` file and is
resumed only when the server returns a matching HTTP `Content-Range`. Network
or validation failures do not create a persisted cooldown or disabled state.

Before invoking the Android installer, the client checks:

1. the update manifest's package name, version, minimum SDK, size, and SHA-256;
2. the downloaded file length and SHA-256;
3. the APK package name, version code, version name, and debug flag;
4. the APK certificate set against the currently installed package.

Android performs the final signing and downgrade checks in the system installer.

## Reporting a problem

Open a private security advisory in this repository. Do not attach signing keys,
passwords, tokens, or personal data.
