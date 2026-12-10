NIHONGO SPEECH FIX — GITHUB UPLOAD PACKAGE

IMPORTANT: This ZIP contains ONLY the files to add/replace in the EXISTING
krpwn555-gif/nihongo-android repo. It deliberately does not contain www/index.html,
so it cannot overwrite your existing Firebase credentials or course progress data.

1. Extract ZIP.
2. In your existing GitHub repo, replace root package.json with package.json here.
3. Replace .github/workflows/main.yml with the file here.
4. Create new folder scripts and upload scripts/patch_speech.py.
5. Commit to main. Github Actions > Build Android APK runs automatically.
6. The workflow patches the checked-out HTML during the build only (GitHub www/index.html stays unchanged).
7. Download the artifact app-debug.apk and install as update (do not uninstall old app).
8. Test speaker audio, then tap microphone and grant Android permission.

No Firebase values are modified by this package. You must still configure your real
Firebase apiKey, appId, authDomain and projectId in your existing www/index.html.
This is a prepared source-code patch, not a device-tested APK. Android must have a
Japanese TTS engine/voice and speech recognition service installed and enabled.
The separate record-and-compare voice recorder remains browser-based; the patch
focuses on native Japanese speech recognition and native Japanese audio playback.

Capacitor 7 plugin versions are pinned to their 7.x majors to avoid conflicts.
