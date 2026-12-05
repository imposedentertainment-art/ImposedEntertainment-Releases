# Android release notes

## 2.2.3 — Launcher updater and release notes

- Keeps a single **Check updates** launcher shortcut; removes the separate Release notes shortcut.
- Shows release notes immediately when a newer production version is found.
- Adds expandable release notes for the installed version in both the launcher updater and signed-in Updates screen.
- Preserves the signed-in requirement for the in-app Updates page.
- Retains HTTPS source validation, APK SHA-256 verification, package identity checks and signing-certificate verification.
- Keeps the existing production package ID and signing identity.

## 2.0.6 — 5 December 2026

- Corrects the production Android version to 2.0.6 / version code 28.
- Retains the existing production package ID and signing identity.
- Restores the signed production release workflow and publishes the APK through the public release repository.
- Removes debug APK uploads from Android validation so preview artifacts are not mistaken for production updates.
- Keeps Imposed Entertainment strictly label-to-artist, with no guest/listener mode or public streaming.

This is a production maintenance release; it does not introduce new label-workspace functionality.

## 1.1.0 — 2 December 2026

- Opens verified Owner, Staff and Artist workspaces directly after sign-in.
- Prevents an unverified session from briefly falling back to the User experience.
- Adds native workspace bottom navigation and a fixed workspace header.
- Replaces oversized action cards with compact native list rows.
- Loads public catalogue sections concurrently for faster startup.
- Adds Imposed ID account search when adding artists to the label roster.
- Reuses an existing artist profile instead of creating a duplicate.
- Guides Owners to roster onboarding when no artist profiles are linked yet.

Built from the merged Imposed Entertainment main branch and signed with the existing production Android signing identity.