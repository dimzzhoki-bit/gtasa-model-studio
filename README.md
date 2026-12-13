# GTA SA Model Studio

Aplikasi Android untuk bekerja dengan model kendaraan dan tekstur GTA: San Andreas. Antarmuka dibuat untuk layar sentuh dengan seluruh alat yang tersedia pada proyek sumber.

## Fitur

- Impor OBJ/DFF, MTL, dan gambar tekstur.
- Pratinjau model, pengaturan skala/orientasi, dan pengaturan material.
- Perbaikan UV, pembuatan template UV, serta ekspor OBJ/PNG.
- Ekspor DFF/TXD dan paket ZIP hasil konversi.
- Pengaturan serta pratinjau pintu Lambo, kap mesin, dan bagasi.
- Ekstraksi RPF terbuka ke YFT/YTD dan konversi YTD ke TXD.
- Penyimpanan hasil ke folder Download Android.

## Mengunduh APK

Buka tab **Releases**, unduh `GTASA-Model-Studio-v*.apk`, lalu izinkan pemasangan aplikasi dari sumber ini pada perangkat Android. APK di GitHub Release dibangun sebagai debug APK yang dapat dipasang.

## Build

Proyek membutuhkan JDK 17 dan Gradle 8.7. Jalankan `gradle assembleDebug` dari direktori ini. GitHub Actions juga membangun APK; push tag berawalan `v` akan menerbitkan APK sebagai GitHub Release.
