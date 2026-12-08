# Ayo Membaca (Android TV)

Media belajar membaca untuk anak ±5 tahun. Dioperasikan dengan remote TV (panah + OK + Back), suara memakai Text-to-Speech Bahasa Indonesia.

Isi: Huruf A–Z (dengan gambar & kata), Suku Kata (ba bi bu be bo untuk 18 huruf), Membaca Kata (39 kata, dieja per suku kata), Main Tebak (pilih tulisan yang cocok dengan gambar, kumpulkan bintang).

## Cara mendapatkan APK

**A. Lewat GitHub (tanpa install apa pun)**
1. Buat repo baru di GitHub, upload semua isi folder ini (termasuk folder `.github`).
2. Buka tab **Actions** → workflow "Build APK" jalan otomatis (±3–5 menit).
3. Klik run yang selesai → unduh **AyoMembaca-APK** (zip berisi `AyoMembaca.apk`).

**B. Lewat Android Studio**
Open folder ini → Build → Build APK(s). Hasil: `app/build/outputs/apk/debug/app-debug.apk`.

## Install ke Android TV
- **Flashdisk:** salin APK ke flashdisk → colok ke TV → buka dengan file manager (mis. "File Commander"/"X-plore") → izinkan "Install unknown apps".
- **Send Files to TV:** install app ini di HP & TV, kirim APK, lalu buka di TV.
- **ADB:** aktifkan Developer options + Network debugging di TV, lalu `adb connect IP_TV` dan `adb install AyoMembaca.apk`.

Aplikasi muncul di baris aplikasi TV dengan banner "Ayo Membaca!".

## Kalau tidak ada suara
Settings TV → Device Preferences → Text-to-speech output → pilih Google TTS → Language: Bahasa Indonesia (unduh data suaranya bila diminta).

## Mengubah isi
Semua materi ada di `app/src/main/assets/index.html` (array `LETTERS`, `WORDS`, `CONSONANTS`). File itu juga bisa langsung dibuka di browser untuk dicoba.
