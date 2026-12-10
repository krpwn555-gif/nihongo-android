# Build your Nihongo Course APK on GitHub

1. Create a NEW GitHub repository (e.g. `nihongo-android`).
2. Extract this ZIP. Upload **the contents** (not the enclosing folder) to the root of the repository. Make sure `.github/workflows/build-apk.yml`, `package.json`, `capacitor.config.json`, and `www/index.html` are present. GitHub web upload can hide dotfolders; use **Add file → Create new file** with filename `.github/workflows/build-apk.yml` and paste the workflow from this package if necessary.
3. Open the repository **Actions** tab. If prompted, enable workflows. Select **Build Android APK**, then **Run workflow → Run workflow**. A push to `main` also starts a build.
4. Wait for a green checkmark, open the run, scroll to **Artifacts**, and download `nihongo-course-debug-apk`.
5. Unzip the downloaded artifact to obtain `app-debug.apk`. Transfer it to your Android phone and install it, allowing installs from your file manager/browser when prompted.

**Important:** This is a debug-signed APK for personal testing, not a Play Store release. It is not an iPhone app. The app bundles the course HTML, but Google Fonts, cloud features, and some voice/speech functions may still need network access or WebView support. The app's progress is stored on-device unless you configure cloud sync. Avoid uploading secrets or signing keys to a public repository.

If the GitHub workflow fails, open the failed step and share the error log.
