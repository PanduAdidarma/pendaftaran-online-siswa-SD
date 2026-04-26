# Sistem Pendaftaran Siswa SD

## Tentang Proyek

Website ini adalah **aplikasi pendaftaran siswa SD berbasis web** yang dibuat menggunakan Laravel.

Proyek ini disusun sebagai **tugas kuliah** dengan studi kasus:
**Sistem Pendaftaran Siswa Sekolah Dasar (SD)**.

Tujuan aplikasi:

- Membantu proses pendaftaran siswa baru agar lebih rapi dan terdokumentasi.
- Memudahkan pengisian data calon siswa secara online.
- Memudahkan admin/sekolah dalam melihat, memverifikasi, dan mengelola data pendaftar.

## Alur Sistem

### 1. Alur Calon Siswa / Orang Tua

1. Pengguna membuka halaman utama website.
2. Pengguna melakukan registrasi akun atau login.
3. Pengguna mengisi formulir pendaftaran siswa (data diri dan data wilayah).
4. Data disimpan ke sistem dan masuk ke daftar pendaftar.
5. Pengguna dapat melihat status pendaftaran dari akun yang digunakan.

### 2. Alur Admin

1. Admin login ke sistem.
2. Admin melihat daftar calon siswa yang mendaftar.
3. Admin melakukan pengecekan kelengkapan data.
4. Admin memperbarui status pendaftaran (misalnya: diproses, diterima, atau ditolak).
5. Hasil status dapat dilihat kembali oleh pengguna.

## Fitur Utama

- Autentikasi pengguna (register/login).
- Form pendaftaran siswa.
- Manajemen data wilayah (provinsi, kota, kecamatan, kelurahan, kode pos).
- Manajemen status pendaftaran siswa.

## Teknologi

- PHP (Laravel)
- MySQL
- Blade Template
- Vite (asset bundler)

## Cara Setup Proyek

Ikuti langkah berikut sampai aplikasi berhasil dijalankan.

### 1. Clone repository

```bash
git clone <url-repository>
cd Web-PendaftaranOnline-main
```

### 2. Install dependency PHP

```bash
composer install
```

### 3. Install dependency frontend

```bash
npm install
```

### 4. Siapkan file environment

Copy file `.env.example` menjadi `.env`.

Pada terminal (opsional):

```bash
copy .env.example .env
```

### 5. Konfigurasi database di file `.env`

Ubah bagian database menjadi MySQL:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=nama_database
DB_USERNAME=root
DB_PASSWORD=
```

Pastikan database `nama_database` sudah dibuat di MySQL.

### 6. Generate application key

```bash
php artisan key:generate
```

### 7. Jalankan migrate

```bash
php artisan migrate
```

### 8. Jalankan seeder

```bash
php artisan db:seed
```

### 9. Build asset frontend (Vite)

```bash
npm run build
```

Jika ingin mode development:

```bash
npm run dev
```

### 10. Jalankan server Laravel

```bash
php artisan serve
```

Aplikasi dapat diakses di:
`http://127.0.0.1:8000`

## Catatan

- Pastikan PHP, Composer, Node.js, npm, dan MySQL sudah terpasang.
- Jika terjadi error cache/config, jalankan:

```bash
php artisan optimize:clear
```
