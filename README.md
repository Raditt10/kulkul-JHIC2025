<div align="center">

<img src="./.github/banner.svg" alt="Kul-Kul banner" width="100%" />

**Platform digital untuk mengelola kegiatan ekstrakurikuler sekolah, dari pendaftaran hingga laporan.**

[![Laravel](https://img.shields.io/badge/Laravel-12-FF2D20?style=flat&logo=laravel&logoColor=white)](https://laravel.com)
[![PHP](https://img.shields.io/badge/PHP-8.2+-777BB4?style=flat&logo=php&logoColor=white)](https://www.php.net)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-38B2AC?style=flat&logo=tailwind-css&logoColor=white)](https://tailwindcss.com)
[![Vite](https://img.shields.io/badge/Vite-7-646CFF?style=flat&logo=vite&logoColor=white)](https://vite.dev)
[![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white)](https://www.mysql.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

Project kompetisi **JHIC 2025** oleh **Roundless Slayer Team**

[Laporkan Bug](https://github.com/Raditt10/kulkul-JHIC2025/issues) · [Ajukan Fitur](https://github.com/Raditt10/kulkul-JHIC2025/issues)

</div>

---

## Daftar Isi

- [Tentang Project](#tentang-project)
- [Preview](#preview)
- [Fitur](#fitur)
- [Tech Stack](#tech-stack)
- [Struktur Project](#struktur-project)
- [Memulai](#memulai)
- [Menjalankan Project](#menjalankan-project)
- [Kontribusi](#kontribusi)
- [Lisensi](#lisensi)

## Tentang Project

**Kul-Kul** adalah aplikasi web untuk memodernisasi pengelolaan ekstrakurikuler di sekolah. Pencatatan manual digantikan oleh satu platform terintegrasi yang menghubungkan dua peran:

- **Siswa** melihat katalog ekstrakurikuler, mendaftar secara online, mengecek jadwal, dan memantau aktivitasnya.
- **Admin / Pembina** mengelola data ekstrakurikuler dan pembina, memvalidasi pendaftaran, mengatur jadwal, mencatat prestasi, dan menyusun laporan.

## Preview

<div align="center">

<img src="./.github/preview.svg" alt="Preview: Beranda, Daftar Ekstrakurikuler, Masuk, dan Dashboard Admin" width="100%" />

</div>

## Fitur

### Halaman Siswa

| Fitur | Deskripsi |
|-------|-----------|
| **Landing Page** | Informasi visual tentang kegiatan ekstrakurikuler sekolah. |
| **Katalog Ekstrakurikuler** | Daftar ekskul lengkap dengan deskripsi. |
| **Pendaftaran Online** | Formulir pendaftaran anggota baru. |
| **Jadwal Kegiatan** | Kalender latihan rutin dan event. |
| **Profil & Teman** | Halaman profil, status keanggotaan, dan daftar teman. |
| **Pengaturan Akun** | Ganti password dan kelola sesi login yang aktif. |

### Dashboard Admin & Pembina

| Fitur | Deskripsi |
|-------|-----------|
| **Dashboard Statistik** | Ringkasan jumlah siswa, ekskul aktif, dan pendaftaran baru. |
| **Manajemen Ekstrakurikuler** | Tambah, ubah, dan hapus data ekstrakurikuler. |
| **Manajemen Pembina** | Kelola data pembina tiap ekskul. |
| **Validasi Pendaftaran** | Terima atau tolak calon anggota baru. |
| **Data Siswa** | Daftar siswa yang aktif di setiap ekskul. |
| **Jadwal & Prestasi** | Atur jadwal latihan dan catat kejuaraan yang diraih. |
| **Laporan** | Rekapitulasi data untuk administrasi sekolah. |

## Tech Stack

| Layer | Teknologi |
|-------|-----------|
| Backend | Laravel 12 (PHP 8.2+) |
| Template | Blade |
| Styling | Tailwind CSS 4, CSS kustom |
| Interaktivitas | JavaScript (vanilla) |
| Build Tool | Vite 7 |
| Database | MySQL (SQLite untuk pengembangan) |

## Struktur Project

```text
kulkul-JHIC2025/
├── app/
│   ├── Http/Controllers/   # Auth, Ekskul, Pembina, FormPendaftaran, UserSettings, dll.
│   └── Models/             # Ekskul, Member, Nilai, Pendaftaran, Prestasi, Pembina, User, dll.
├── database/
│   ├── migrations/         # Skema tabel
│   └── seeders/            # Data contoh
├── public/
│   ├── css/                # Stylesheet kustom
│   ├── images/             # Aset gambar
│   └── js/                 # Script interaktif
├── resources/views/
│   ├── admin/              # Halaman admin & pembina
│   └── user/               # Halaman siswa
├── routes/
│   ├── web.php             # Routing aplikasi
│   └── admin.php           # Routing admin
└── .env.example            # Template konfigurasi environment
```

## Memulai

### Prasyarat

- PHP 8.2 atau lebih baru
- Composer
- Node.js & npm
- MySQL (misalnya lewat XAMPP / Laragon)

### Instalasi

1. **Clone repository**

   ```bash
   git clone https://github.com/Raditt10/kulkul-JHIC2025.git
   cd kulkul-JHIC2025
   ```

2. **Install dependensi**

   ```bash
   composer install
   npm install
   ```

3. **Siapkan environment**

   ```bash
   cp .env.example .env
   php artisan key:generate
   ```

4. **Atur database** di `.env`. Bawaan `.env.example` memakai SQLite; untuk MySQL, buat database kosong lalu ubah:

   ```ini
   DB_CONNECTION=mysql
   DB_HOST=127.0.0.1
   DB_PORT=3306
   DB_DATABASE=kulkul
   DB_USERNAME=root
   DB_PASSWORD=
   ```

5. **Migrasi dan isi data contoh**

   ```bash
   php artisan migrate --seed
   ```

6. **Hubungkan storage** agar gambar yang diunggah bisa diakses publik:

   ```bash
   php artisan storage:link
   ```

## Menjalankan Project

Jalankan server Laravel, queue, log, dan Vite sekaligus:

```bash
composer run dev
```

Atau jalankan terpisah di dua terminal:

```bash
php artisan serve   # http://127.0.0.1:8000
npm run dev         # Vite untuk aset CSS/JS
```

### Environment Variable Penting

| Key | Deskripsi |
|-----|-----------|
| `APP_URL` | URL aplikasi, misalnya `http://localhost:8000`. |
| `FILESYSTEM_DISK` | Gunakan `public` agar upload gambar ekskul dapat diakses. |

## Kontribusi

1. Fork repository ini.
2. Buat branch fitur: `git checkout -b fitur-baru`
3. Commit perubahan: `git commit -m "feat: tambah fitur XYZ"`
4. Push ke branch: `git push origin fitur-baru`
5. Buka Pull Request.

## Lisensi

Didistribusikan di bawah lisensi MIT. Lihat [LICENSE](LICENSE) untuk detail.

<div align="center">
<sub>© 2025 Roundless Slayer Team</sub>
</div>
