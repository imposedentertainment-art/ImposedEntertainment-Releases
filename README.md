# Imposed Entertainment for Android

Official public Android release channel for Imposed Entertainment.

- **App source:** kept private in `imposedentertainment-art/imposed-entertainment`.
- **Hosted build runner:** this public repository builds the private source, avoiding the exhausted Actions allowance on the private source repository.
- **APK releases:** published here as GitHub Release assets.
- **In-app updates:** the app reads [latest.json](./latest.json), verifies the SHA-256 checksum and installed signing identity, then asks Android to install the update.

## Installation

No installable APK has been published yet. The first APK will appear under [Releases](../../releases) after the initial feature-branch build is verified and a production release is approved.

## Build and release

See [BUILD-SETUP.md](./BUILD-SETUP.md) for the one-time secrets setup, feature-branch testing, and automatic production release process.

The hosted workflow polls private source `main` every five minutes. It publishes only a higher verified app version. Feature-branch test builds are non-production previews and must not be installed over a production copy.

## Security

Production APKs must always use the same dedicated Imposed Entertainment release keystore. Never reuse another app's signing key or commit a keystore, password, or access token. The public update manifest is changed only after the published APK has been independently downloaded and its SHA-256 checksum verified.

Application source code and signing secrets are not stored in this repository.
