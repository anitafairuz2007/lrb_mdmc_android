# LRB-MDMC Kota Pekalongan · Android App Project

Proyek Android Studio berbasis WebView yang sudah berisi:
- Frontend terbaru (`app/src/main/assets/index.html`) termasuk perubahan sapaan **Selamat berkunjung, Tamu**.
- Koneksi API langsung ke Google Apps Script `kode.gs` yang sudah terpasang.
- Dukungan izin **GPS** (untuk tombol ambil koordinat laporan), **Kamera & Galeri** (untuk upload foto dokumentasi), dan pembukaan tautan eksternal (**WhatsApp**, **Google Maps**, **Berita**).

## Cara Build Menjadi File `.apk`

1. Ekstrak file ZIP ini ke folder komputer Anda.
2. Buka **Android Studio** -> pilih **Open** -> arahkan ke folder `LRB_MDMC_Android`.
3. Tunggu hingga proses **Gradle Sync** selesai (butuh koneksi internet pertama kali).
4. (Opsional) Ganti ikon aplikasi: klik kanan folder `app/src/main/res` -> **New** -> **Image Asset**, lalu pilih logo LRB-MDMC.
5. Untuk menghasilkan APK uji coba / pasang langsung di HP:
   - Klik menu **Build** -> **Build Bundle(s) / APK(s)** -> **Build APK(s)**.
   - Setelah selesai, file APK berada di `app/build/outputs/apk/debug/app-debug.apk`.

## Catatan Backend (`kode.gs`)
- Pastikan Web App Apps Script sudah di-deploy sebagai **Execute as: Me** dan **Who has access: Anyone**.
- Periksa kembali nilai `FOLDER_FOTO_ID` di `kode.gs` (`'G1wp1HLVDNqYh3fYvYlNKBZPd5EzNDtKOd'`) jika fitur upload foto menampilkan error ID folder tidak ditemukan (ID folder Google Drive biasanya diawali angka `1`).

## Cara Build APK Otomatis via GitHub Actions (Tanpa Android Studio)

1. Buat repositori baru di **GitHub** (misalnya `lrb-mdmc-android`).
2. Unggah seluruh isi folder `LRB_MDMC_Android` (termasuk folder `.github/workflows/build.yml`) ke repositori tersebut.
3. Buka tab **Actions** di repositori GitHub Anda.
4. Workflow **Build Android APK** akan berjalan otomatis (atau klik **Build Android APK** -> **Run workflow**).
5. Setelah centang hijau selesai (±2–4 menit), buka hasil run tersebut lalu unduh **LRB-MDMC-Pekalongan-APK** di bagian **Artifacts** untuk mendapatkan file `app-debug.apk`.
