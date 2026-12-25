# GTA SA Model Studio 2.8

Android app built with Capacitor. The complete model editor and its UI are in `www/index.html`.

## Features

- Import OBJ/DFF, MTL, and image textures with a 3D preview.
- Model/material controls, orbit, pan, and zoom.
- UV repair and template generation.
- Door, bonnet, and boot editing and previews.
- Export DFF/TXD/OBJ/PNG/ZIP; convert YTD/RPF assets.
- Password-protect and unlock DFF files.
- Share or save exports with Android's share sheet.

## Download

Download `GTASA-Model-Studio-v2.8.0.apk` from GitHub Releases. The app is compatible with Android 17 and is configured for landscape orientation. It is built with Android SDK API 36 because API 37 is not currently available from the SDK repository.

## Local build

Requires Node.js 24, JDK 21, and Android SDK platform 36:

```sh
npm ci
npx cap add android
npx cap sync android
cd android
./gradlew assembleDebug --no-daemon
```

The WebGL viewport caps its device-pixel ratio and coalesces redraws to the display refresh rate to reduce GPU load and stutter. GitHub Actions builds the APK for each `v*` tag and attaches it to the GitHub Release.
