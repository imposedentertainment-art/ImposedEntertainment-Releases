# Imposed Entertainment for Android

Official public Android release channel for Imposed Entertainment.

## Current production release

**Imposed Entertainment 3.2.1** (version code **44**) is the current production release.

### 3.2.1 highlights
- The Community feed is cleaner, with the oversized promotional panel and duplicate profile carousel removed; profile discovery remains in its own tab.
- Error messages are now short and human-readable instead of exposing raw JSON, backend diagnostics, Java/Kotlin exception text or stack-like output.
- Technical error details remain available in Android logs for debugging.
- Profile editor errors now appear inside the editor, refreshes clear stale errors, and profile selection labels no longer expose file names.
- Social usernames continue to use the canonical username from Imposed ID instead of a generated local identifier.
- Owner and Staff accounts have Feed, Discover and Profile navigation in Imposed Community.
- Owner and Staff can customise their personal biography, profile photo and banner.
- Canonical usernames, account tiers and store-facing artist/group identities remain controlled by their authoritative systems.
- Artist accounts retain their artist-facing workspace and profile identity.
- User-tier social feed, discovery, likes and comments remain marked Coming Soon while a separate social storage provider is evaluated.

The signed Android APK is published as a GitHub Release asset. The in-app updater reads [latest.json](./latest.json).

- **App source:** kept private in `imposedentertainment-art/imposed-entertainment`.
- **Hosted build runner:** this public repository builds the private source, avoiding the exhausted Actions allowance on the private source repository.
- **Production APKs:** published here as GitHub Release assets.
- **In-app updates:** the app reads [latest.json](./latest.json), verifies the SHA-256 checksum and installed signing identity, then asks Android to install the update.

## Installation

[Download Imposed Entertainment 3.2.1 for Android](https://github.com/imposedentertainment-art/ImposedEntertainment-Releases/releases/download/v3.2.1/ImposedEntertainment-3.2.1.apk)

Install it on Android and approve the system installation prompt.

The first production installation may require removing an earlier preview-package build first. Preview builds use a different Android package identity and cannot update the production app.

## Build and release

The private source repository's `main` branch is the only release source. The hosted workflow compares the source `versionName` and `versionCode` with [latest.json](./latest.json); it builds only when the source is a newer version and its version code has increased. After signing and package verification pass, it publishes the APK as a GitHub Release asset and updates the manifest. A push to this public release repository also starts an immediate check of the current private source.

There is no preview release channel. Feature branches are not published to this repository.

For every production release, the private source is validated on the isolated hosted Android runner with JVM unit tests, compact-screen Compose UI tests and debug APK assembly. The production publisher separately verifies package identity, version, persistent signing certificate, APK alignment and the downloaded APK checksum before updating the manifest.

A successful workflow status alone does not mean an APK was built: the production build, unit-test, signing, package and checksum-verification steps must all complete, and the APK must appear as a release asset before a version is considered published.

See [BUILD-SETUP.md](./BUILD-SETUP.md) for the production build and release process.

## Security

Production APKs must always use the same dedicated Imposed Entertainment release keystore. Never reuse another app's signing key or commit a keystore, password, or access token. The public update manifest is changed only after the published APK has been independently downloaded and its SHA-256 checksum verified.

Application source code and signing secrets are not stored in this repository.

## About GitHub's “Source code” links

GitHub automatically generates the **Source code (zip)** and **Source code (tar.gz)** links shown on release pages. GitHub currently provides no repository setting or release API option to remove those generated links. They are snapshots of this public release repository only (the workflow, documentation and update manifest); they do **not** contain the Android application source. The only installable application download is the explicitly named `ImposedEntertainment-<version>.apk` release asset. The complete Android source remains in the private `imposed-entertainment` repository.
