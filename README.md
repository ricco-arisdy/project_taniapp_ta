# TaniApp

**Aplikasi Pencatatan Hasil Panen dan Pemeliharaan Kebun Kelapa Sawit**

TaniApp adalah aplikasi mobile Android untuk membantu pengelola kebun kelapa sawit mencatat data kebun, hasil panen, dan kegiatan pemeliharaan, serta membuat laporan yang dapat diekspor ke PDF. Proyek ini dikembangkan sebagai tugas akhir (skripsi) S1 Teknologi Informasi, Universitas Muhammadiyah Yogyakarta.

> **Backend:** repositori ini adalah sisi aplikasi (Flutter). REST API (PHP Native + MySQL) ada di repositori terpisah: [backend-ta](https://github.com/ricco-arisdy/backend-ta)

> **Status demo:** server demo (VPS) sudah dinonaktifkan sehingga aplikasi tidak dapat terhubung ke server publik.

## Fitur Utama

- **Autentikasi:** registrasi, login, lupa password, dan verifikasi kode OTP yang dikirim melalui email
- **Pencatatan kebun:** tambah, ubah, dan hapus data kebun
- **Pencatatan panen:** catat hasil panen per kebun
- **Pencatatan pemeliharaan:** catat kegiatan perawatan kebun
- **Laporan:** rekap data panen dan pemeliharaan, dengan **ekspor ke PDF**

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


