# SANZAR Android Releases

Official public distribution channel for signed **SANZAR** Android APKs (`com.sanzar.karayel`).

## Latest Release — `v2.2.0` (versionCode `7`)

- **APK:** `sanzar-v2.2.0.apk`
- **SHA-256:** `aa9278ca2d09f0a7d96e3e235a252a02356baaeee4530301014078334656f1a3`
- **Highlights:**
  - **WorkManager Background Sync** — Queues offline learner operations and syncs automatically to `/api/learner/sync` when connected.
  - **Native Offline Resource Downloader** — Downloads PDFs, docs, and audio to app-private storage for reliable offline access.
  - **Daily Study Reminder Notifications** — Configurable daily study goal and streak reminders via `SanzarNativeBridge`.

## Details

- **Source repository:** [sayimarafat-git/sanzar-v2](https://github.com/sayimarafat-git/sanzar-v2)
- **Web app:** [https://sanzar.pro](https://sanzar.pro)
- **Asset format:** `sanzar-v<VERSION>.apk` + `sanzar-v<VERSION>.apk.sha256` + `latest.json`
- **In-App Verification:** The SANZAR Android app verifies file size, SHA-256 digest, package ID (`com.sanzar.karayel`), anti-downgrade `versionCode`, and signing certificate match before installing any update.

## Installation

1. Download the latest `sanzar-v<VERSION>.apk` from [Releases](https://github.com/sayimarafat-git/SANZAR-Release/releases/latest).
2. *(Optional)* Verify the checksum against `sanzar-v<VERSION>.apk.sha256`.
3. Install the APK on Android 8.0+ (API 26+). Future updates can be installed directly from **Settings → App Updates** inside SANZAR.
