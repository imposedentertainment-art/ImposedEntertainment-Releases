# Hosted Android build setup

This public release repository builds the Android app from the private source repository. It follows the same release-runner architecture as ApexPulse: GitHub Actions runs from this public repository, so the exhausted Actions allowance on the private source repository is not used.

The workflow checks private source `main` every five minutes. It only builds and publishes when both `versionName` and `versionCode` are newer than the public `latest.json` manifest. Feature branches can be built manually as non-production preview APKs.

## One-time repository secrets

Open **Settings → Secrets and variables → Actions → New repository secret** in this public repository.

### 1. Private source checkout token

Create a fine-grained personal access token:
- Resource owner: `imposedentertainment-art`
- Repository access: only `imposed-entertainment`
- Repository permissions: **Contents: Read-only**
- No write, Actions, administration, or release permissions.

Add it as:

`IMPOSED_SOURCE_TOKEN`

This token lets the public release workflow read the private app source. It is not included in the APK or written to Git.

### 2. Production signing key

Use the existing Imposed Entertainment keystore created for this app. Do not generate a replacement key and do not upload the keystore to either repository.

Add these four secrets, using the same values already configured in the private source repository:

| Secret | Value |
|---|---|
| `IMPOSED_SIGNING_KEYSTORE_B64` | Base64 contents of `imposed-entertainment-release.base64` |
| `IMPOSED_SIGNING_STORE_PASSWORD` | Keystore password |
| `IMPOSED_SIGNING_KEY_ALIAS` | `imposed-entertainment` |
| `IMPOSED_SIGNING_KEY_PASSWORD` | Key password |

Do not paste any secret into ChatGPT, issues, commits, workflow files, or public repository files. The signing key is only restored on the hosted runner for a trusted production build.

## Build a feature branch for testing

1. Open **Actions** in this public repository.
2. Select **Build and publish Imposed Entertainment**.
3. Select **Run workflow**.
4. Enter the private source branch, initially `feat/android-app-foundation`.
5. Leave **Publish this verified production APK** disabled.
6. Run the workflow and download the APK from its workflow artifact.

A feature-branch build uses the Android debug signing identity and is a preview only. It cannot update or replace a production installation.

## Production releases and in-app updates

After the app is reviewed and promoted to private source `main`, increase both `versionCode` and `versionName` in `android/app/build.gradle.kts`. The scheduled public workflow will detect the newer version, run unit tests, build the signed release APK, verify package identity, version, APK alignment and signature, publish the APK as a GitHub Release asset, download that asset again, verify its SHA-256, and only then update `latest.json`.

The app's update screen reads the public manifest, downloads the release asset, checks the SHA-256, package name, version and installed signing certificate, then opens Android's installer for user confirmation.

**Important:** Do not install a preview APK over a production installation. Do not change the production keystore after the first public release; Android will reject updates signed by a different key.
