# Imposed Entertainment for Android

Official public Android release channel for Imposed Entertainment.

- **App source:** kept private in `imposedentertainment-art/imposed-entertainment`.
- **APK releases:** published here as GitHub Release assets.
- **In-app updates:** the app reads [latest.json](./latest.json), verifies the SHA-256 checksum and signing certificate, then asks Android to install the update.

## Installation

No installable APK has been published yet. When the first signed release is ready, it will appear under [Releases](../../releases).

## Security

Every production APK must be signed with the same dedicated Imposed Entertainment release keystore. Never reuse another app's signing key. The update manifest is changed only after the published APK has been downloaded again and its SHA-256 checksum verified.

The repository contains release binaries and public update metadata only. Application source code and signing secrets are not stored here.
