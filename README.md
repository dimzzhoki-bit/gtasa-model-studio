# GTA SA Model Studio 2.7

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

Download `GTASA-Model-Studio-v2.7.0.apk` from GitHub Releases. This debug build is configured for landscape orientation.

## Local build

Requires Node.js 20 and JDK 17:

```sh
npm ci
npx cap add android
npx cap sync android
cd android
./gradlew assembleDebug --no-daemon
```

GitHub Actions builds the APK for each `v*` tag and attaches it to the GitHub Release.
