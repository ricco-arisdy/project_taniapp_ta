# Aplikasi Pencatatan Hasil Panen dan Pemeliharaan Kebun Kelapa Sawit**

TaniApp adalah aplikasi mobile Android untuk membantu pengelola kebun kelapa sawit mencatat data kebun, hasil panen, dan kegiatan pemeliharaan, serta membuat laporan yang dapat diekspor ke PDF. Proyek ini dikembangkan sebagai tugas akhir (skripsi) S1 Teknologi Informasi, Universitas Muhammadiyah Yogyakarta.

> **Backend:** repositori ini adalah sisi aplikasi (Flutter). REST API (PHP Native + MySQL) ada di repositori terpisah: [backend-ta](https://github.com/ricco-arisdy/backend-ta)

> **Status demo:** server demo (VPS) sudah dinonaktifkan sehingga aplikasi tidak dapat terhubung ke server publik.

## Fitur Utama

- **Autentikasi pengguna:** Registrasi, masuk, keluar, perubahan nama profil, serta validasi formulir.
- **Pemulihan kata sandi dengan OTP:** Permintaan kode OTP melalui email, verifikasi kode, dan pengaturan kata sandi baru. Pengiriman email menggunakan PHPMailer dan SMTP.
- **Dashboard dan ringkasan:** Ringkasan kebun, hasil panen, pemeliharaan, dan informasi pendapatan; riwayat aktivitas terbaru.
- **Pengelolaan kebun:** Tambah, lihat, ubah, hapus, dan pencarian data kebun.
- **Panen dan pemeliharaan:** Pencatatan, perubahan, penghapusan, pencarian, dan penyaringan data panen maupun kegiatan pemeliharaan.
- **Pelaporan dan visualisasi:** Ringkasan pendapatan, biaya pemeliharaan, dan selisih keuangan; filter berdasarkan kebun/periode serta penyajian data visual.
- **Ekspor laporan PDF:** Mengunduh data laporan yang dipilih dalam bentuk PDF.

## Tech Stack

| Bagian | Teknologi |
|---|---|
| Aplikasi | Flutter, Dart (Android) |
| Arsitektur | MVVM |
| Komunikasi | REST API (JSON) dengan autentikasi JWT |
| Backend | PHP Native, MySQL ([backend-ta](https://github.com/ricco-arisdy/backend-ta)) |
| Package utama |   provider: ^6.0.5, http: ^1.1.0, shared_preferences: ^2.2.2, shimmer: ^3.0.0, pdf: ^3.10.7, printing: ^5.11.1, intl: ^0.18.1, fl_chart: ^0.68.0, path_provider: ^2.1.0, permission_handler: ^11.0.0, flutter_dotenv: ^5.1.0 |

## Screenshot

<!-- ISI: simpan gambar di folder screenshots/ lalu sesuaikan nama file. Hapus kolom yang tidak ada gambarnya -->

| Login | Beranda | Data Kebun |
|---|---|---|
| ![Login](screenshots/login.png) | ![Beranda](screenshots/beranda.png) | ![Kebun](screenshots/kebun.png) |

| Panen | Pemeliharaan | Laporan PDF |
|---|---|---|
| ![Panen](screenshots/panen.png) | ![Pemeliharaan](screenshots/pemeliharaan.png) | ![Laporan](screenshots/laporan.png) |

## Perancangan Sistem

### Arsitektur Sistem

![Arsitektur TaniApp](docs/arsitektur.png)

### ERD

![ERD TaniApp](docs/erd.png)


