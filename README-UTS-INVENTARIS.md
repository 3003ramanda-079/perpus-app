# Aplikasi UTS Inventaris Barang Kantor

Project ini merupakan adaptasi dari project perpustakaan menjadi Sistem Informasi Inventaris Barang Kantor sesuai panduan UTS.

## Fitur
- Autentikasi Laravel Breeze (login/register)
- CRUD inventaris barang
- Pencarian berdasarkan kode, nama barang, dan kategori
- Pagination dan flash message
- Validasi input

## Menjalankan di Laragon
1. Buat database MySQL bernama `uts_inventaris` melalui phpMyAdmin.
2. Pada `.env`, atur `DB_CONNECTION=mysql`, `DB_DATABASE=uts_inventaris`, `DB_USERNAME=root`, dan `DB_PASSWORD=` sesuai konfigurasi lokal.
3. Jalankan:
   ```bash
   composer install
   npm install
   php artisan key:generate
   php artisan migrate
   npm run dev
   ```
4. Di terminal lain jalankan `php artisan serve`, lalu buka URL lokal yang ditampilkan.
5. Register akun, login, lalu buka menu **Data Barang**.

> Catatan: folder `vendor`, `node_modules`, dan `.git` tidak disertakan dalam ZIP supaya ukuran file lebih kecil. Instal ulang dependensi dengan perintah di atas.
