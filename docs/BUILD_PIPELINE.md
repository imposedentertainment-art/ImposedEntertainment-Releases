# Android release pipeline

The public release repository contains signed APK releases and update metadata. Application source remains in the private `imposed-entertainment` repository.

## Automated build
The `Build and publish Imposed Entertainment` workflow reads the Android project from the private source repository's `main` branch, compares its version/versionCode with `latest.json`, runs Android unit tests, builds and signs the release APK, verifies package identity and signing certificate, and publishes the APK with a SHA-256 checksum.

## Release verification
A successful publication creates a version tag, attaches `ImposedEntertainment-<version>.apk`, and updates `latest.json` with the version, versionCode, download URL, checksum and release notes. A build is not considered published until the tag, APK asset and matching update metadata are all present.
