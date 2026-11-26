# Musubi Mood Android APK project

This wraps the existing Musubi Mood Business Manager HTML app in Capacitor for Android.

## Build an APK using GitHub Actions (no Android Studio required on your computer)
1. Create/sign in to GitHub and create a new repository (private is fine).
2. Upload all files and folders from this project to that repository (including `.github/workflows`).
3. Open the repository's **Actions** tab and run/allow the workflow `Build Musubi Mood APK`.
4. When the workflow finishes successfully, open its run and download the `MusubiMood-debug-apk` artifact.
5. Extract the artifact and install the APK on your Android phone. Android may ask you to allow installation from that source.

## Local build (optional)
Install Node.js and Android Studio, then:
```
npm install
npx cap add android
npx cap sync android
npx cap open android
```
Build the APK in Android Studio.

## Important
The app stores records locally in the device/browser storage. Installing on another device does **not** automatically sync records. Use the app's backup/restore feature. Cloud sync would require a separate database and account setup.
