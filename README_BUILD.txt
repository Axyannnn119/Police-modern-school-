POLICE MODERN SCHOOL — ANDROID STUDIO PROJECT

This project wraps the supplied Police Modern School mobile UI in a basic Android
WebView app. It includes the school logo, home screen, student login screen and
placeholder sections for Academics, Notice Board, Gallery and Contact.

BUILD APK:
1. Install Android Studio on a computer.
2. Open this folder (the folder containing settings.gradle) in Android Studio.
3. Allow Android Studio to sync/download the Android Gradle Plugin and SDK.
4. Select Build > Build Bundle(s) / APK(s) > Build APK(s).
5. Android Studio will show the generated APK location, usually:
   app/build/outputs/apk/debug/app-debug.apk

IMPORTANT:
- This is an Android project source, not a prebuilt APK.
- This environment does not have Android SDK/Gradle installed, so it cannot compile
  or sign the APK here.
- Student login is a front-end demonstration only. It does not authenticate users.
- Real attendance, results, fee status, student accounts and notices need a secure
  school-approved backend and authorized school data.
- The app currently needs internet for Google Fonts; local layout and logo are bundled.
