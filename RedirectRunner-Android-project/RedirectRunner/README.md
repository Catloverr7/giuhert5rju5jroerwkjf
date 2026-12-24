# Redirect Runner

A minimal Android WebView app that runs the supplied Base64-decoded JavaScript when opened. It redirects the WebView to Google using `window.location.replace()`.

## Build the APK

1. Open this folder in Android Studio (a current version with Android SDK 35 installed).
2. Let Gradle sync and install any requested Android SDK components.
3. Choose **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
4. Android Studio will show the generated APK location, usually `app/build/outputs/apk/debug/app-debug.apk`.

The app needs Internet permission to load Google. The JavaScript is bundled locally and runs on launch.
