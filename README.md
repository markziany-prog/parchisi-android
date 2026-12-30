# Ludo Classic Android

Android WebView wrapper for the supplied Ludo Classic HTML game.

## Build with GitHub Actions
1. Create a new empty GitHub repository named `parchisi-android` (do not add a README or license).
2. Upload/push the contents of this project to the repository's `main` branch.
3. Open the repository's **Actions** tab and select **Build Android test APK**.
4. When the workflow completes, open the run and download the `Ludo-Classic-test-apk` artifact ZIP.
5. Extract it; install `app-debug.apk` on your Android device. You may need to allow installation from your browser/files app.

The workflow also runs automatically on every push to `main`.

## Local build
Requires JDK 17 and Android SDK:
```bash
./gradlew assembleDebug
```
APK output: `app/build/outputs/apk/debug/app-debug.apk`.

This is a debug/test APK, not a Play Store release build.
