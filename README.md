# Zboard

Arabic keyboard (Gboard-style layout) + English, with a liquid-glass UI.
Two themes: **Mono Glass** (black/gray) and **Neon Glass** (deep purple + warm orange).
Tap the palette icon in the keyboard toolbar to switch.

## Build the APK

### Option A - GitHub (no PC needed)
1. Create a free GitHub repo and upload everything in this folder (keep the `.github` folder).
2. Open the **Actions** tab -> *Build Zboard APK* -> **Run workflow**.
3. When it finishes, download **Zboard-APK** from the run page, unzip it, install `app-debug.apk`.

### Option B - Android Studio
Open this folder, let Gradle sync, then Build > Build APK(s).

## Install
Open Zboard -> 1. Enable Zboard -> 2. Select Zboard.

## Edit things
- Key layouts: `app/src/main/java/com/zboard/keyboard/Layouts.kt`
- Colors / themes: `Themes.kt`
- Key drawing, animations: `KeyboardView.kt`
- Toolbar icons: `Icons.kt`
