# Toko_Rocky_Apk

Repo rilis **GitHub Releases** untuk distribusi file installer `.apk` aplikasi Toko Rocky Hijab.

## Cara Update APK Kasir Staff (Otomatis ke HP Staff)

1. Build APK versi terbaru dari Android Studio (`RockyStaffAndroid_trx_V3`, pastikan `versionCode` dinaikkan & signing keystore tetap sama).
2. Jangan pernah `git commit` file `.apk` ke branch `main`.
3. Buka tab **Releases** di repo GitHub ini → klik **Draft a new release** (atau edit release tag baru misal `v1.15`), lalu upload file `.apk` (misal `RockyStaff-v1.15.apk`) di bagian **Attach binaries**.
4. Buka aplikasi **Admin Only** → **Setting IP Digiflazz (PPOB)** → panel **UPDATE APK KASIR STAFF (GITHUB)** → klik **Ambil GitHub**, pilih file APK yang baru di-upload, pastikan **Version Code** sesuai `build.gradle`, lalu klik **Simpan & Kirim Info Update APK ke Staff**.
5. HP Staff akan otomatis memunculkan banner & popup download saat aplikasi Kasir dibuka.
