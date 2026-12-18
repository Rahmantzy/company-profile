# Panduan Menjalankan Company Profile

Project ini menggunakan Laravel 12, PHP 8.2+, MySQL, Vite, dan Tailwind CSS.

## 1. Persiapan
Pastikan sudah terpasang:
- Laragon (Apache, PHP, MySQL)
- Composer
- Node.js dan npm

Ekstrak folder `company-profile` ke `C:\laragon\www\company-profile`.

## 2. Pasang dependency Laravel
Buka terminal pada folder project, lalu jalankan:

```bash
composer install
```

## 3. Siapkan file konfigurasi
Salin `.env.example` menjadi `.env`:

```bash
copy .env.example .env
```

Buka `.env`, lalu sesuaikan bagian database:

```env
APP_NAME="Company Profile"
APP_ENV=local
APP_DEBUG=true
APP_URL=http://company-profile.test

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=company_profile
DB_USERNAME=root
DB_PASSWORD=
```

Jika MySQL kamu memakai password, isi `DB_PASSWORD` dengan password MySQL tersebut.

Buat application key:

```bash
php artisan key:generate
```

Jalankan perintah ini satu kali untuk membuat key. Jangan menghapus atau mengganti `APP_KEY` pada project yang sudah berjalan dan memiliki data/sesi terenkripsi.

## 4. Buat database dan import data
1. Jalankan MySQL dari Laragon.
2. Buka `http://localhost/phpmyadmin`.
3. Buat database bernama `company_profile` dengan collation `utf8mb4_unicode_ci`.
4. Pilih database tersebut, klik tab **Import**.
5. Pilih file `company_profile.sql` dari folder project, lalu klik **Import/Go**.

File SQL sudah disertakan. Jika kamu memilih membuat database kosong tanpa mengimpor SQL, jalankan migrasi dengan `php artisan migrate`. Jangan jalankan migrasi kosong setelah mengimpor dump SQL kecuali memang diperlukan.

## 5. Pasang dependency tampilan
Di terminal folder project:

```bash
npm install
npm run build
```

Langkah build diperlukan agar perubahan CSS tema baru masuk ke file yang disajikan Laravel.

## 6. Siapkan penyimpanan gambar dan cache
```bash
php artisan storage:link
php artisan optimize:clear
```

Jika `storage:link` menyatakan link sudah ada, itu tidak masalah.

## 7. Jalankan website
Cara paling sederhana untuk pengembangan:

```bash
php artisan serve
```

Buka alamat yang tampil di terminal, biasanya `http://127.0.0.1:8000`.

Atau gunakan Apache Laragon dengan virtual host yang document root-nya diarahkan ke folder `company-profile/public` (bukan folder project utama). Pastikan konfigurasi `APP_URL` sesuai alamat virtual host.

## 8. Akun admin
Project ini menonaktifkan pendaftaran publik. Gunakan akun admin yang sudah tersedia pada database SQL, atau buat akun admin melalui mekanisme seeder/administrasi yang disediakan project. Jangan mengaktifkan registrasi publik pada server produksi tanpa pengamanan.

## 9. Perubahan desain
Tema baru menggunakan palet hijau hutan, krem, dan aksen lime. Perubahan utama berada di:
- `resources/css/app.css` — warna, tombol, kartu, form, navbar, dan footer.
- `resources/views/frontend/posts/show.blade.php` — nama file detail artikel diperbaiki agar sesuai dengan pemanggilan view Laravel.

Setelah mengubah CSS, jalankan kembali `npm run build`.

## Catatan error sebelumnya
- Perintah `breeze:intall` pada log adalah salah ketik. Ejaan perintah yang benar `breeze:install`. Breeze sudah tercantum di dependency project, jadi tidak perlu memasang ulang jika instalasi saat ini sudah lengkap.
- Error `No application encryption key has been specified` terjadi jika `APP_KEY` kosong/tidak terbaca. Pastikan file `.env` ada di folder utama project dan jalankan `php artisan key:generate` jika key memang kosong.
- Jika muncul error 500, periksa `storage/logs/laravel.log` setelah menjalankan `php artisan optimize:clear`.
