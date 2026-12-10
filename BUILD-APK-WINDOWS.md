# Build Nihongo Course Android APK (Windows)

This project includes your original Japanese Course HTML app under `www/`. It is a Capacitor starter project, **not a prebuilt APK**.

## Prerequisites
1. Install Node.js LTS from https://nodejs.org/
2. Install Android Studio from https://developer.android.com/studio
3. Open Android Studio once and install Android SDK/platform/build tools via its setup wizard.

## Build
1. Extract the entire ZIP into a normal folder, e.g. `C:\Projects\nihongo-android-apk-project`.
2. Open that folder in Windows Terminal / PowerShell.
3. Run these commands, one at a time:

```powershell
npm install
npx cap add android
npx cap sync android
npx cap open android
```

4. Android Studio opens the `android` project. Wait for Gradle sync to complete and install any SDK components requested.
5. Select **Build > Build Bundle(s) / APK(s) > Build APK(s)** (menu wording may vary by Android Studio version).
6. When it finishes, choose **locate** or find the debug APK under `android/app/build/outputs/apk/debug/app-debug.apk`.
7. Transfer `app-debug.apk` to your Android phone. Open it and allow installation from that source when Android asks.

## Important
- A debug APK is for your own testing. For distribution, generate and safely retain a **signed release APK** using Android Studio's **Build > Generate Signed Bundle / APK**.
- Your app's course data is bundled. Google Fonts, Firebase (not configured), browser speech recognition and device voices can still require network or browser-specific support.
- Capacitor's Android WebView may not implement browser SpeechRecognition. Test the microphone and speech coaching on a physical Android device. Native speech recognition may require an additional Capacitor plugin and app changes.
- Local learning progress stays on the device; uninstalling the app may erase it. This is not synchronized with the GitHub Pages version.
- This package builds for Android only, not iPhone.
- If Gradle build fails, send the exact error and Android Studio screenshot.
