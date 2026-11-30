# ABRG KP SOFTWARE - Android project (WebView wrapper)
Build APK: open this folder in Android Studio (Koala or newer), wait for Gradle sync, then
Build > Build Bundle(s)/APK(s) > Build APK(s). Output: app/build/outputs/apk/debug/app-debug.apk
Release: Build > Generate Signed Bundle / APK (create your own keystore and keep it safe).
Logo: the swastika is app/src/main/res/drawable/ic_foreground.xml.
Ganesh ji: use Android Studio > New > Image Asset with your own artwork as a foreground layer.
Developer photo/name: needs Google Sign-In (Credential Manager) with YOUR Google Cloud OAuth client ID; not included.
The web app is app/src/main/assets/kp_app.html (works offline; charts are saved on the phone).
