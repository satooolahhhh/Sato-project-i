SATOO MEDIA - proyek APK (pembungkus WebView)

Isi: seluruh halaman web Anda ada di app/src/main/assets/index.html.
Aplikasi memuatnya lewat WebView, dan tombol Simpan menyimpan ke Galeri atau Unduhan (folder Satoo).

CARA 1 - Android Studio (di komputer)
1. Buka folder ini di Android Studio, tunggu Sync selesai.
2. Colok HP (mode pengembang + USB debugging), tekan Run.
   Atau menu Build > Build APK(s), lalu pasang file app-debug.apk.

CARA 2 - GitHub Actions (cukup dari HP, tanpa komputer)
1. Buat akun GitHub, buat repositori baru, unggah SEMUA isi folder ini (termasuk .github).
2. Buka tab Actions > Build APK > Run workflow.
3. Setelah selesai, unduh artifact "satoo-media-apk", ekstrak, lalu pasang file .apk.
   (Izinkan "pasang dari sumber tidak dikenal" saat diminta.)

Catatan:
- APK ini versi debug (cocok untuk mencoba). Belum diuji kompilasi dari sini.
- Perlu internet untuk font Google Fonts (gaya teks Elegan, Campur, Minimal).
- Memperbarui halaman: ganti isi assets/index.html lalu bangun ulang. Jembatan penyimpanan di bagian atas file sudah terpasang.
