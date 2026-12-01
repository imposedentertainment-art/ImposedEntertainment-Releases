# Imposed Entertainment for Android

Official public Android release channel for Imposed Entertainment.

- **App source:** kept private in `imposedentertainment-art/imposed-entertainment`.
- **Hosted build runner:** this public repository builds the private source, avoiding the exhausted Actions allowance on the private source repository.
- **Production APKs:** published here as GitHub Release assets.
- **In-app updates:** the app reads [latest.json](./latest.json), verifies the SHA-256 checksum and installed signing identity, then asks Android to install the update.

## Installation

Download the latest signed production APK from [Releases](../../releases). Install it on Android and approve the system installation prompt.

The first production installation may require removing an earlier preview-package build first. Preview builds use a different Android package identity and cannot update the production app.

## Build and release

The private source repository's `main` branch is the only release source. The hosted workflow checks for newer production versions and, after tests and release verification pass, publishes the signed APK as a GitHub Release asset and updates [latest.json](./latest.json).

There is no preview release channel. Feature branches are not published to this repository.

See [BUILD-SETUP.md](./BUILD-SETUP.md) for the production build and release process.

## Security

Production APKs must always use the same dedicated Imposed Entertainment release keystore. Never reuse another app's signing key or commit a keystore, password, or access token. The public update manifest is changed only after the published APK has been independently downloaded and its SHA-256 checksum verified.

Application source code and signing secrets are not stored in this repository.
