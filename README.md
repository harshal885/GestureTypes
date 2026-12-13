# GestureType (APK from your phone, no PC)
1. In the GitHub app/website (desktop-site mode): New repository -> name `GestureType`.
2. Add file -> Upload files -> upload everything in this folder, KEEPING the `.github/workflows/apk.yml` path (create it with "Create new file" and the name `.github/workflows/apk.yml` if upload skips hidden folders).
3. Tab **Actions** -> "Build APK" -> Run workflow (wait ~6-10 min).
4. Open the finished run -> Artifacts -> **GestureType-APK** -> download, unzip, install `app-debug.apk` (allow unknown sources).
Online: PWA works from GitHub Pages too (Settings -> Pages -> /www not needed; copy www to root). Offline: the APK bundles MediaPipe locally.
Honest limit: demo rule-based classifier (see About). Replace `classify()` with a trained TF.js/TFLite model for real sign language.
