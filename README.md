# Perpustakaan
# Praktikum CRUD Basisdata: PHP, Python (Flask), dan JavaScript (Node.js + Express)

Proyek aplikasi manajemen perpustakaan sederhana berbasis database **MySQL** (`db_perpustakaan`) yang diimplementasikan ke dalam tiga teknologi:
- **PHP** (`perpus-php`)
- **Python / Flask** (`perpus-flask`)
- **JavaScript / Node.js + Express** (`perpus-js`)

## Fitur Utama
- **Manajemen Data Buku (CRUD)**: tambah, lihat, cari, ubah, dan hapus data buku beserta validasi input dan pengecekan duplikasi/relasi data.
- **Manajemen Peminjaman**: pencatatan peminjaman dengan pengurangan stok otomatis, pengembalian buku dengan penambahan stok kembali, serta filter status transaksi.

## Cara Menjalankan
1. Nyalakan **Apache** dan **MySQL** pada XAMPP, lalu siapkan database `db_perpustakaan` beserta tabel yang dibutuhkan (`buku`, `anggota`, `peminjaman`).
2. Sesuaikan pengaturan koneksi database (host, port, user, password, dan nama database) pada tiap proyek.
3. Jalankan masing-masing aplikasi:
   - **PHP (`perpus-php`)**: akses melalui browser di `http://localhost/perpus-php/` (atau sesuai path di `htdocs`).
   - **Python / Flask (`perpus-flask`)**: jalankan aplikasi Flask di terminal lalu buka alamat lokal yang tampil.
   - **JavaScript (`perpus-js`)**: masuk ke folder `perpus-js`, jalankan `npm install` lalu `npm run dev`, kemudian buka `http://localhost:3000`.

## Tangkapan Layar Aplikasi

### Versi JavaScript (Node.js + Express)
![Data Buku JS](buku js.png)
![Data Peminjaman](peminjaman js.png)

### Versi PHP
![Data Peminjaman PHP](peminjaman php.png)
![Data Buku PHP](buku php.png)

### Versi Python (Flask)
![Tampilan Flask](buku python.png)
![Data Peminjaman Flask](peminjaman pyton.png)
