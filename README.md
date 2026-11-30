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
| Package utama | [ISI: salin dari bagian `dependencies` di `pubspec.yaml`] |
