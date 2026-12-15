# GTA SA Model Studio 2.5

APK Android berbasis Capacitor. Antarmuka dan alat aplikasi berada di `www/index.html`.

## Fitur

- Impor model OBJ/DFF, MTL, dan gambar tekstur dengan pratinjau 3D.
- Pengaturan model/material, orbit, pan, dan zoom.
- Perbaikan UV dan pembuatan template.
- Pengaturan serta pratinjau pintu Lambo, kap mesin, dan bagasi.
- Ekspor DFF/TXD/OBJ/PNG dan paket ZIP, termasuk YTD/TXD dan RPF/YFT.
- Penyimpanan hasil melalui menu Share Android.

## Mengunduh APK

Buka **Releases** dan unduh `GTASA-Model-Studio-v2.5.0.apk`. APK dibangun sebagai debug build dan berjalan dalam orientasi landscape.

## Build lokal

Gunakan Node.js 20 dan JDK 17:

```sh
npm install
npx cap add android
npx cap sync android
cd android
./gradlew assembleDebug --no-daemon
```

GitHub Actions membangun APK untuk setiap tag `v*` dan melampirkannya pada GitHub Release.
