# Habibi POS Professional Two — V8 Android test

This is a **complete Android Gradle project** for GitHub Actions, built from the **Habibi POS V8 updated browser UI** and the working Android WebView build layout.

## Upload to new GitHub repository

1. Download and **extract** this ZIP on your computer.
2. In the **new** repository `HabibiPOS-Professional-Two`, upload **the contents of the extracted folder**, preserving paths such as `app/src/main/assets/index.html` and `.github/workflows/android-apk.yml`. Do not upload the ZIP file as a single file.
3. Commit to branch `main` (the workflow watches `main`).
4. Open the repository's Actions tab > **Build Habibi POS V8 Android APK** > latest run; on success download the `HabibiPOS-V8-Android-Test-APK` artifact ZIP and extract `app-debug.apk`.

If the repository already contains files, prefer replacing matching paths rather than keeping duplicates in different folders.

## Important testing notes

- This is **test-only**. Default admin/cashier passwords in the V8 sample are insecure and must be changed before any real use.
- Images uploaded on computer browser do **not** appear automatically on Android. Upload from the Android app, or restore a compatible backup.
- V8 uses IndexedDB / localStorage and file-origin WebView. Verify persistence by restarting app before recording real sales.
- PayNow QR generation currently uses an external HTTPS image service; internet is needed. A QR shown is **not** proof of payment. Verify receipt in bank app.
- This project uses a **different Android applicationId** from the older repo to avoid silently overwriting older app data. It installs as a separate app.
- Only the two approved visual changes (croissant large selectors and Order History styling) were evaluated in browser. Other V8 areas such as purchases, reporting and backup must be tested before live use.
- The app uses `targetSdk 28` to match the legacy successful test build setup. This is **not** a Play Store production configuration and needs modernization and security review before release.
