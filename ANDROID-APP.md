# ToolNova Android app

ToolNova is packaged for Android with Capacitor.

## Build an installable APK

1. Open the repository's **Actions** tab.
2. Select **Build ToolNova Android APK**.
3. Select **Run workflow** on the main branch.
4. Wait for the workflow to finish successfully.
5. Open the completed run and download the **ToolNova-Android-APK** artifact.
6. Extract the ZIP and install `app-debug.apk` on an Android phone. Android may ask you to allow installation from that download source.

The APK is a debug-signed personal-install build. A Play Store release requires a separately signed Android App Bundle (AAB), store listing, and Google Play developer registration.

## App identity

- Display name: ToolNova
- Android application ID: com.toolnova.daily

## Current data behavior

The existing app stores tasks in browser-style local storage inside the app. Data stays on that device and is not yet synchronized to an account or other devices.
