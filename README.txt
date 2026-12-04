ASCEND PWA — V10 HEADER FIXED

CONTENTS
- index.html: the ASCEND V10 app
- manifest.webmanifest: installable app metadata
- sw.js: app-shell offline caching
- icons/: Android/PWA launcher icons

INSTALL ON ANDROID
1. Upload the contents of this folder to a static web host that serves HTTPS.
2. Open the HTTPS address in Chrome on Android.
3. Open Chrome's menu and choose "Install app" or "Add to Home screen".
4. Launch ASCEND from the new home-screen icon.

IMPORTANT
- HTTPS hosting is required for service workers and reliable PWA installation.
- Athlete data is currently saved in browser local storage on that device/browser. It is not synced to an account or cloud and can be lost if browser data is cleared.
- Some external features (such as embedded third-party pages and live listings) require an internet connection.
- This is a PWA prototype, not yet a signed Play Store APK/AAB.
