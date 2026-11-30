# TaniApp Backend (REST API)

REST API untuk aplikasi **TaniApp**, yaitu aplikasi pencatatan hasil panen dan pemeliharaan kebun kelapa sawit. Dibangun dengan **PHP Native** dan **MySQL**, dengan autentikasi **JWT** dan pengiriman OTP lewat email menggunakan **PHPMailer**. Dikembangkan sebagai bagian dari tugas akhir (skripsi) S1 Teknologi Informasi, Universitas Muhammadiyah Yogyakarta.

> **Aplikasi mobile (Flutter):** [project_taniapp_ta](https://github.com/ricco-arisdy/project_taniapp_ta)

> **Status demo:** server demo (VPS) sudah dinonaktifkan.

---

## Fitur

- **Autentikasi:** registrasi, login, lupa password, dan kode OTP melalui email (SMTP)
- **Keamanan akses:** token JWT untuk mengakses data pengguna
- **Kebun:** kelola data kebun milik pengguna
- **Panen:** kelola data hasil panen per kebun
- **Pemeliharaan:** kelola data kegiatan pemeliharaan per kebun
- **Laporan:** menyediakan data rekap untuk laporan dan ekspor PDF di aplikasi

## Tech Stack

| Bagian | Teknologi |
|---|---|
| Bahasa | PHP (Native) |
| Database | MySQL |
| Gaya API | REST, respons JSON |
| Autentikasi | JWT |
| Email | SMTP lewat PHPMailer |
| Dependency manager | Composer |

## Struktur Proyek

```
backend-ta/
├── auth.php                  # registrasi, login, dan verifikasi OTP
├── reset_password_mailer.php # pengiriman email OTP untuk reset password
├── jwt_helper.php            # pembuatan dan validasi token JWT
├── kebun.php                 # endpoint data kebun
├── panen.php                 # endpoint data panen
├── pemeliharaan.php          # endpoint data pemeliharaan
├── laporan_data.php          # endpoint data laporan
├── get_all_user.php          # [ISI: jelaskan fungsinya, atau hapus jika tidak dipakai]
├── database.php              # [ISI: koneksi database]
├── config.php                # [ISI: konfigurasi aplikasi]
├── composer.json             # dependensi (PHPMailer)
└── .gitignore
```

## Perancangan Sistem

### ERD

![ERD TaniApp](docs/erd.png)

Ringkasan relasi:
- Satu **User** dapat memiliki banyak **Data_Kebun** (1 : M).
- Setiap **Data_Kebun** memiliki catatan **Data_Panen** dan **Data_Pemeliharaan**.

| Entitas | Atribut utama |
|---|---|
| User | id, nama, email, password_hash, tanggal_dibuat |
| Data_Kebun | id, nama, lokasi, luas, titik_tanam, waktu_beli, status_kebun, status_kepemilikan |
| Data_Panen | id, tanggal, jumlah, harga, catatan |
| Data_Pemeliharaan | id, tanggal, kegiatan, jumlah, satuan, biaya, catatan |

## Endpoint

| File | Fungsi |
|---|---|
| `auth.php` | Register, login, verifikasi OTP |
| `reset_password_mailer.php` | Kirim OTP lupa password |
| `kebun.php` | Tambah, lihat, ubah, hapus kebun |
| `panen.php` | Tambah, lihat, ubah, hapus panen |
| `pemeliharaan.php` | Tambah, lihat, ubah, hapus pemeliharaan |
| `laporan_data.php` | Data rekap laporan |

## Keamanan

- Password disimpan dalam bentuk hash (kolom `password_hash`).
- Akses data memakai token JWT.
- Kredensial (database, SMTP, secret JWT) tidak disertakan di repositori. Gunakan `config.example.php` sebagai acuan.
