# Hosted Android production build setup

This public release repository builds the Android app from the private source repository. GitHub Actions runs from this public repository, so the exhausted Actions allowance on the private source repository is not used.

## Release source and channel

- The only permitted release source is private source branch `main`.
- This repository publishes production APKs only. There is no preview APK or preview release channel.
- The hosted workflow checks for a newer app version, runs the Android unit tests, builds the production release APK, verifies its package identity, version, alignment and signing certificate, then publishes it as a GitHub Release asset.
- After publication, the workflow downloads the release asset again, verifies its SHA-256 checksum, and updates `latest.json`.

## One-time repository secrets

Open **Settings → Secrets and variables → Actions → New repository secret** in this public repository.

### Private source checkout token

The workflow needs a fine-grained personal access token with:
- Resource owner: `imposedentertainment-art`
- Repository access: only `imposed-entertainment`
- Repository permissions: **Contents: Read-only**

The secret name is:

`IMPOSED_SOURCE_TOKEN`

This token lets the public release workflow read the private app source. It is not included in the APK or written to Git.

### Production signing key

Use the existing Imposed Entertainment keystore created for this app. Do not generate a replacement key and do not upload the keystore to either repository.

The following four secrets must remain configured with the verified values:

| Secret | Value |
|---|---|
| `IMPOSED_SIGNING_KEYSTORE_B64` | Base64 contents of the existing release keystore |
| `IMPOSED_SIGNING_STORE_PASSWORD` | Keystore password |
| `IMPOSED_SIGNING_KEY_ALIAS` | `imposed-entertainment` |
| `IMPOSED_SIGNING_KEY_PASSWORD` | Key password |

Do not paste any secret into ChatGPT, issues, commits, workflow files, or public repository files. The signing key is restored only on the hosted runner for a trusted production build.

## Production release process

1. Complete and review the app changes in the private source repository.
2. Merge the approved changes into private source `main`.
3. Increase both `versionCode` and `versionName` in `android/app/build.gradle.kts` for each new app release.
4. The hosted workflow detects the newer production version, runs unit tests, builds the signed release APK, and verifies the package identity, version, APK alignment and signing certificate.
5. The workflow publishes the APK as a GitHub Release asset, downloads that asset again, verifies its SHA-256 checksum, and only then updates `latest.json`.

The app's update screen reads the public manifest, downloads the release asset, checks the SHA-256, package name, version and installed signing certificate, then opens Android's installer for user confirmation.

## Public repository contents and GitHub source archives

This repository is a release/distribution channel, not the app's source repository. It contains only release automation, documentation and the update manifest. GitHub automatically displays generated “Source code (zip)” and “Source code (tar.gz)” snapshots on release pages; GitHub does not currently offer a supported way to disable or remove these generated links. Those snapshots contain only this public repository's files and never the Android app source. Users should install only the explicitly named `ImposedEntertainment-<version>.apk` release asset. The full Android application source remains private in `imposedentertainment-art/imposed-entertainment`.

## Installation and signing

The production Android package is `com.imposedentertainment.app`. Earlier preview-package builds use `com.imposedentertainment.app.preview` and are separate Android installations; they cannot be installed as in-place updates to the production package.

Do not change the production keystore after the first public release. Android will reject updates signed by a different key.

The hosted workflow runs every five minutes and also starts immediately when `main` in this release repository receives a push. After merging a newer version into the private source repository's `main`, this scheduled check detects it and starts the production build; a push here can be used to request an immediate check.

## Build failure correction — Android 1.0.7

The first production build attempt for source version 1.0.7 (versionCode 8) reached Kotlin compilation and failed in `ImposedEntertainmentApp.kt`:

- The independent artist-profile `AlertDialog` had been placed inside the `LazyColumn` builder because the list scope was not closed. The closing brace was restored so the dialog is in the enclosing `@Composable` function scope.
- The shared `Line` divider colour referenced by account, staff and notification UI had been removed from the theme. It was restored in `ui/theme/Theme.kt` using the existing outline colour (`#30384B`).

These source corrections were committed to private source `main` as `bda17948132a234e75eea01ceb3f2d36a5f34435` and `937f66bf3c31285b0e27a59e7b874dc10cec196d`. A subsequent production workflow run must pass Kotlin compilation, unit tests, release assembly, APK identity/signature verification and publication before 1.0.7 is considered released.

A follow-up compiler pass exposed a second scope issue in the same account screen: the update-check footer also belongs inside the `LazyColumn`, while the artist-profile dialog must be outside it. The footer remains a list item and the dialog now follows the list closure. This correction is on private source `main` as `d19022292c8ea4c2b060d829cd17f0b77a7f7f6a`.

The follow-up source correction also keeps the app-update footer inside the `LazyColumn` (as an `item`) while closing the list before the independent artist dialog. This exact scope arrangement is committed to private source `main` as `da9b76a306f1c7268bda6107d25e6f533af9d280`.

The next compiler pass confirmed the app source now compiles, then exposed stale unit-test calls to `WorkspaceReleasePolicy.visibleReleases`: both omitted the required `isOwnerWorkspace` argument. The artist and label tests now explicitly pass `false` for that flag in private source `main` commit `745e16bb425dc991ac1df964a8e371671c7210ed`.

## Production build request — Imposed Entertainment 1.0.8

- Private source: `imposedentertainment-art/imposed-entertainment` branch `main`
- Merged source commit: `db7796414a3b8d8b53eb22390bd1836f133302cd`
- Source version: `1.0.8` (version code `9`)
- Change set: private source PR #45, distinct Owner, Staff, Artist and User experiences plus network request and catalogue fixes

This documentation commit requests an immediate run of the existing production workflow. The workflow must run the source unit tests, assemble the release APK, validate the existing production signing identity, and publish only after checksum verification. No manifest, signing secret, keystore, or application backend configuration has been changed manually.

## Build retry — Imposed Entertainment 1.0.8

- Follow-up private source commit: `98af2cb59f36b6885485f8253316d37d106ad8b6`
- Previous run: [#36](https://github.com/imposedentertainment-art/ImposedEntertainment-Releases/actions/runs/46719515852)
- Failure isolated to a duplicate `.getOrDefault(false)` in the royalty period validation expression. The duplicate fallback has been removed; no signing, backend or manifest changes were made.

This documentation update requests a fresh run of the existing production workflow against private source `main`.

## Production build result — Imposed Entertainment 1.0.8

- Workflow run: [#37 — successful](https://github.com/imposedentertainment-art/ImposedEntertainment-Releases/actions/runs/46719895965)
- Corrected private source commit: `98af2cb59f36b6885485f8253316d37d106ad8b6`
- Release: [Imposed Entertainment 1.0.8](https://github.com/imposedentertainment-art/ImposedEntertainment-Releases/releases/tag/v1.0.8)
- APK asset: [ImposedEntertainment-1.0.8.apk](https://github.com/imposedentertainment-art/ImposedEntertainment-Releases/releases/download/v1.0.8/ImposedEntertainment-1.0.8.apk)
- APK size: `3,920,249` bytes
- Published SHA-256: `7f52520465889f995d9f3d3e654e06422a9460f0ddbcea7ad9e17ea8d8b9f00c`

Run #37 passed the unit-test and release-assembly step, APK package/version/icon/alignment/signature validation, artifact upload, and publication. The post-publish download and checksum verification also passed before `latest.json` was updated to version `1.0.8`, version code `9`. The published APK is signed with the existing production identity; no replacement keystore was created. The failed first attempt (#36) did not publish or change the manifest.
## Production build request — Imposed Entertainment 1.1.1

- Private source repository: `imposedentertainment-art/imposed-entertainment`
- Merged source commit: `8b94e1b17a1dc72b65569f930e57a46ae0c5aa3f`
- Source version: `1.1.1` (version code `14`)

This commit requests an immediate production build from the private source `main`. The hosted workflow must pass unit tests, release assembly, persistent signing-key validation, APK package/version/alignment/signature verification, asset upload, and post-publication checksum verification before updating `latest.json`.

## Imposed Racing private-source build bridge

Imposed Racing source remains private in `imposedentertainment-art/imposed-racing-game`. Its Android build runs from this public repository so it uses the public-repository GitHub Actions allowance rather than the exhausted allowance on the private game repository.

The workflow is `.github/workflows/build-imposed-racing.yml`. It downloads the private game source to an ephemeral runner, validates the Godot project, runs a headless startup smoke test, exports a debug APK, and uploads the APK and diagnostics as workflow artifacts. It does not copy game source into this public repository or publish game source archives.

Imposed Racing uses its **own dedicated source token**, following the same per-app setup as `APEXPULSE_SOURCE_TOKEN` and `STORE_SOURCE_TOKEN`. Do not expand or reuse `IMPOSED_SOURCE_TOKEN`; that token remains restricted to the Imposed Entertainment source repository.

Create a fine-grained personal access token with:
- Resource owner: `imposedentertainment-art`
- Repository access: only `imposed-racing-game`
- Repository permissions: **Contents: Read-only**
- No write, Actions, administration, or release permissions

Save it in this public release repository as the Actions secret:

`RACING_SOURCE_TOKEN`

The workflow downloads the private source archive to an ephemeral runner, then removes it when the job ends. The source is not committed to this public repository or included in its artifacts. Do not paste the token into ChatGPT or commit it.

Run manually from **Actions → Build Imposed Racing Android → Run workflow**, using source ref `main`. The resulting debug APK is available under the run's Artifacts section; it is not a production-signed release.
