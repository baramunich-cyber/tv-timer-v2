TV Sleep Timer Remote Ready Build

Cara upload ke GitHub:
1. Ekstrak ZIP ini.
2. Upload SEMUA ISI folder ke repository GitHub, bukan folder ZIP-nya.
3. Pastikan file codemagic.yaml ada di halaman utama repository.
4. Buka Codemagic > pilih repo > klik Check for configuration files.
5. Pilih workflow: Build TV Sleep Timer Remote APKs.
6. Klik Start new build.
7. Setelah selesai, download artifact APK:
   - phoneApp-debug.apk untuk HP
   - tvApp-debug.apk untuk Android TV

Cara pakai aplikasi:
1. Install tvApp-debug.apk di Android TV.
2. Install phoneApp-debug.apk di HP.
3. Pastikan HP dan TV satu WiFi.
4. Buka aplikasi di TV, catat IP dan PIN 4 digit.
5. Buka aplikasi HP, masukkan IP TV dan PIN.
6. Tekan Pair, lalu pilih timer atau jadwal harian.
7. Saat timer selesai, TV menampilkan peringatan lalu kembali ke Home.

Catatan:
- Aplikasi biasa Android TV tidak bisa mematikan listrik TV langsung tanpa izin sistem/root.
- Aksi yang dipakai adalah kembali ke Home Android TV.
