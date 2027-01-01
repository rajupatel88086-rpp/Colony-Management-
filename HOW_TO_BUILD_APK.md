# Colony Room Manager — Android APK Build Guide

Is folder me tumhara poora Android project (Android 8.0 / API 26+) ready hai.

## Option 1: Bina Android Studio ke FREE APK banao (GitHub Actions — Sabse Aasan)
1. GitHub par ek naya repository banao (e.g. `colony-room-manager-apk`).
2. Is ZIP ko unzip karke saari files (including `.github/workflows/build-apk.yml`) us repo me upload / push kar do.
3. Repo ke **Actions** tab me jao -> **"Build Android APK"** workflow par click karo -> **"Run workflow"** dabao (ya push par apne aap chal jayega).
4. 2-3 minute me build complete hone par niche **Artifacts** section me **`ColonyRoomManager-APK`** download karo — uske andar tumhara installable **`app-debug.apk`** mil jayega!

## Option 2: Android Studio me APK banao
1. Android Studio me **Open** par click karo aur is `colony-room-manager-android` folder ko select karo.
2. Gradle sync hone do.
3. Upar menu se **Build -> Build Bundle(s) / APK(s) -> Build APK(s)** dabao.
4. APK yaha banega: `app/build/outputs/apk/debug/app-debug.apk`

## Release Signed APK (Production ke liye)
- Android Studio me **Build -> Generate Signed Bundle / APK -> APK** select karke apna keystore banao aur signed release APK nikalo.
