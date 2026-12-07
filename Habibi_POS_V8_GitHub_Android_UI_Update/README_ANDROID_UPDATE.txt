# Habibi POS V8 — Android UI update (test only)

This ZIP is a **partial update** to the existing HabibiPOS-Professional repository. It does NOT contain a full standalone Android project. The existing Gradle build, MainActivity, Android icon, and GitHub Actions workflow must remain in the repository.

## Apply with GitHub Desktop
1. Back up your existing repository folder before replacing anything.
2. Extract this ZIP. Copy only `app/src/main/assets/index.html` into the same path inside your repository and replace that file.
3. Do not delete `.git`, `app/src/main/java`, icons, workflows, or `app/src/main/assets/app.js`; the old app.js remains on disk but V8's inline JavaScript in index.html is used by the new UI.
4. Commit the single-file replacement and Push origin.
5. In GitHub Actions, open the latest Android APK build, verify Success, download the artifact and install it only as a TEST app.

## Notes / risks
- This V8 browser source retains its login, shift, ordering, category, and history features, with the approved touch-friendly Dubai Croissant flavor selector and visual Order History changes.
- This package was checked for JavaScript syntax. No Android APK build or live device test has been performed on this patch. Do not use it for real sales.
- Browser-stored products/photos and sales will NOT automatically migrate to Android; the WebView has separate storage. Keep the original browser and its data. A safe export/import and migration process must be verified before production use.
- V8 uses hardcoded demonstration passwords. They are insecure for real operations.
- PayNow in this UI should be treated as test-only until QR, network permissions, payment confirmation, and security have been reviewed.
- There may be differences from the earlier Android prototype's purchasing, reporting, Excel export, and backup functions. Do not assume those old features are present after this UI replacement.
