# AppMaster — GitHub Pages

## Isi repositori

Simpan `index.html` langsung di folder utama (root) repositori GitHub AppMaster.

## Publikasi melalui GitHub Pages

1. Buka repositori AppMaster di GitHub.
2. Unggah/ganti file `index.html` pada folder utama repositori.
3. Buka **Settings → Pages**.
4. Pada **Build and deployment**, pilih **Deploy from a branch**.
5. Pilih branch `main` dan folder `/(root)`, lalu klik **Save**.
6. Buka URL GitHub Pages yang ditampilkan GitHub. Gunakan alamat HTTPS agar izin GPS berfungsi.

## Pengaturan kegiatan

AppMaster tetap menggunakan Google Apps Script dan Google Drive sebagai backend/penyimpanan. Kedua aplikasi memakai URL `/exec` Apps Script yang sama.

Saat membuat kegiatan, admin dapat mengatur:
- Absensi Datang, Absensi Pulang, atau keduanya.
- Jam mulai dan selesai Datang secara terpisah.
- Jam mulai dan selesai Pulang secara terpisah.
- Kunci lokasi opsional, titik koordinat, serta radius dalam meter.
- Pada **Daftar Kegiatan Terdaftar**, gunakan **Edit Jadwal & Lokasi** untuk mengubah rentang jam Datang/Pulang, koordinat titik, atau radius kegiatan yang sudah disimpan. Pengeditan memperbarui kegiatan dengan ID yang sama; tidak membuat folder/kegiatan baru dan tidak mengubah status, tanggal, tautan, maupun riwayat.
- Perubahan pengaturan pada kegiatan aktif langsung berlaku pada backend. AppAbsensi memuat ulang pengaturan paling lambat sekitar 20 detik dan selalu memeriksa konfigurasi terbaru sebelum peserta mengirim absensi.

Contoh nilai awal pada formulir: Datang **17.00–19.00** dan Pulang **21.00–22.00**. Nilai ini dapat diubah sesuai kebutuhan. Batas awal dan akhir termasuk dalam rentang waktu yang diterima. Rentang yang melewati tengah malam juga didukung. Jadwal Datang dan Pulang tidak boleh bertumpuk karena AppAbsensi menentukan jenis secara otomatis dari waktu.

Jam mengikuti zona waktu perangkat admin ketika kegiatan dibuat. Zona waktu tersebut disimpan bersama konfigurasi kegiatan dan dipakai oleh AppAbsensi serta backend.

Ketika kunci lokasi aktif, latitude, longitude, dan radius harus valid. Pengaturan waktu serta lokasi baru berlaku pada kegiatan yang dibuat setelah backend dan kedua aplikasi diperbarui.


## Perbaikan Edit Jadwal & Lokasi

AppMaster paket ini memerlukan backend `Code.gs` dengan API version `2026-11-30-edit-settings-v2`. Jika muncul pesan backend lama atau `Aksi tidak dikenal`, perbarui Code.gs dan deploy ulang sebagai New version sesuai `PANDUAN-GITHUB-PAGES.md`. Jika URL deployment berubah, samakan `WEB_APP_URL` pada AppMaster dan AppAbsensi.


Versi backend yang diperlukan: `2026-11-30-schedule-read-v3`. Zona waktu kegiatan dipilih sebagai WIB/WITA/WIT.
