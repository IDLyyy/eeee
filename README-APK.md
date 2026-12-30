# Cara Membuat File `.apk` untuk D'VILLA PMS

**Instal instan (PWA):** buka <https://idlyyy.github.io/eeee/> di Chrome HP → menu `⋮` → **Tambahkan ke layar utama / Install app**. Ikon D'VILLA muncul dan aplikasi berjalan 100% offline (service worker sudah meng-cache seluruh aplikasi).

**Unduh APK terbaru (v1.1.0):** <https://github.com/IDLyyy/eeee/releases/download/v1.1.0-apk/DVILLA-PMS-debug.apk>

**APK hasil build otomatis:** <https://github.com/IDLyyy/eeee/actions> → run terakhir → **Artifacts** → `dvilla-pms-apk`.

Di laptop ini belum terpasang **Android SDK / Gradle / Android Studio**, sehingga file `.apk` biner belum bisa di-compile langsung secara lokal. Folder ini sudah disiapkan lengkap agar Anda bisa menghasilkan file `app-debug.apk` dalam hitungan menit.

## Cara 1 — Otomatis lewat GitHub Actions (Tanpa Install Android Studio)
1. Upload seluruh isi folder `dvilla-apk/` ini ke sebuah repository GitHub baru.
2. Buka tab **Actions** → pilih workflow **Build D'VILLA Android APK** → klik **Run workflow**.
3. Setelah selesai (±3–5 menit), download file **`dvilla-pms-apk`** (`app-debug.apk`) dari bagian **Artifacts**.
4. Kirim ke HP Android dan install (izinkan "Sumber tidak dikenal" jika diminta).

## Cara 2 — Build Lokal lewat Android Studio
1. Install **Android Studio** (otomatis membawa JDK 21 & Android SDK).
2. Buka terminal di folder `dvilla-apk/` lalu jalankan:
   ```bash
   npm install
   npx cap add android
   npx cap sync android
   npx cap open android
   ```
3. Di Android Studio, pilih menu **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
4. File APK akan muncul di `android/app/build/outputs/apk/debug/app-debug.apk`.

## Cara 3 — Pakai Langsung Tanpa Compile APK
Buka PWA <https://idlyyy.github.io/eeee/> di **Google Chrome** HP lalu **Tambahkan ke layar utama**. Semua fitur (IndexedDB, siteplan zoom/pan/pinch, upload gambar, laporan, backup/restore, password direksi `1234`) berjalan **100% offline** setelah kunjungan pertama (cukup sekali online untuk install, setelah itu tanpa internet).
