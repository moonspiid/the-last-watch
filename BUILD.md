# Building The Last Watch apps

The web game is the folder root (`index.html`). The desktop and Android apps
wrap the same files.

## Desktop (Electron)

Requirements: Node.js 18+ and npm.

1. `cd pc && npm install`
2. Copy the game files to a `webapp` folder (or use the repository root if you
   only copy `index.html`, `manifest.json`, `sw.js`, `favicon.svg`, `icon-192.png`
   and `icon-512.png` into it).
3. Build:

```bash
npx electron-packager . "The Last Watch" --platform=linux --arch=x64 \
  --extra-resource=/path/to/webapp --icon=icon.png --app-version=1.0.0
npx electron-packager . "The Last Watch" --platform=win32 --arch=x64 \
  --extra-resource=/path/to/webapp --icon=icon.ico --app-version=1.0.0
```

The app serves `resources/webapp` over loopback so the game keeps a real origin
for `localStorage` and works offline.

## Android

Requirements: JDK 17+, Android SDK platform 34, build-tools 34.0.0 and Gradle 8.7.

1. Create `android/local.properties` with `sdk.dir=/path/to/android-sdk`.
2. `cd android && gradle :app:assembleRelease`
3. Sign `android/app/build/outputs/apk/release/app-release-unsigned.apk` with
   your own release key:

```bash
apksigner sign --ks release.jks --ks-key-alias thelastwatch \
  --out The-Last-Watch-Android-v1.0.apk \
  android/app/build/outputs/apk/release/app-release-unsigned.apk
```

The Android app is a fullscreen WebView (`dev.thelastwatch.game.MainActivity`)
that serves `android/app/src/main/assets` from `https://appassets.androidplatform.net`.
The assets are copies of the web game files; copy them again before a new build.
