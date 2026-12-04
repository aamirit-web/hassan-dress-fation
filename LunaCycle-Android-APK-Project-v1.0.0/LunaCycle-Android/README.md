# LunaCycle — Android APK Project

Offline-ready Android WebView wrapper for **LunaCycle** (English / اردو RTL).

- **Package ID:** `com.lunacycle.app`
- **Version:** `1.0.0` (`1`)
- **Compatibility:** Universal APK for Android 7.0+ (API 24) through Android 15 (API 35)
- **Privacy:** Zero internet permission required. All cycle logs stay stored locally on the device via `WebViewAssetLoader`.

---

## Option A — Build APK in the Cloud for Free (No Software Required)

1. Unzip this folder.
2. Create a new repository on [GitHub](https://github.com/new) and upload the contents of this folder (make sure the `.github/workflows/build-apk.yml` file is included).
3. Open the **Actions** tab in your GitHub repository.
4. Wait ~2 minutes for **Build Android APK** to finish (green checkmark).
5. Click the completed run and download **`LunaCycle-v1.0.0-android-apk`**.
6. Unzip it and transfer `app-debug.apk` to any Android phone, tap it, and allow "Install unknown apps" when prompted.

---

## Option B — Build APK with Android Studio

1. Open [Android Studio](https://developer.android.com/studio).
2. Click **Open** and select this unzipped folder (`LunaCycle-Android`).
3. Wait for Gradle Sync to finish.
4. Choose **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
5. Your installable APK will be saved at:
   `app/build/outputs/apk/debug/app-debug.apk`

---

## Option C — Build APK from Terminal (Gradle 8.9 + JDK 17 + Android SDK)

```bash
gradle assembleDebug
```

Output: `app/build/outputs/apk/debug/app-debug.apk`

For a Google Play signed release bundle:
```bash
gradle bundleRelease
```
