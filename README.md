# Sudoki ♡

Game sudoku klasik bertema **Blush Pink** untuk Android.

- 4 level: Mudah, Sedang, Sulit, Ahli (setiap puzzle punya satu solusi)
- 3 nyawa berbentuk hati, timer, undo, hapus, catatan (pensil), dan 3 hint
- Progres tersimpan otomatis

## Download APK

Buka tab **Releases** di repo ini, lalu unduh `Sudoki.apk` dari rilis terbaru.
Di HP Android, izinkan "Instal aplikasi dari sumber tidak dikenal" saat diminta.

APK dibuat otomatis oleh GitHub Actions (`.github/workflows/build-apk.yml`) setiap ada push.

## Struktur

- `app/src/main/assets/index.html`: seluruh game (HTML/CSS/JS)
- `app/src/main/java/com/sudoki/app/MainActivity.java`: WebView yang menampilkan game
- `keystore/sudoki.keystore`: kunci tanda tangan APK (sengaja publik, password `android`) supaya update bisa dipasang di atas versi lama

Font: Playfair Display, Quicksand, Dancing Script (SIL Open Font License).
