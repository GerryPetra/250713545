# LaundryKita - aplikasi manajemen laundry (PHP murni)

## Cara menjalankan
1. Salin folder ke htdocs (XAMPP, PHP 8+), lalu jalankan Apache dan MySQL.
2. Import `database.sql` lewat phpMyAdmin (membuat database `laundrykita`).
3. Sesuaikan DB_USER / DB_PASS di `config.php` bila perlu.
4. Buka `http://localhost/NAMA_FOLDER/`.
5. Pastikan folder `images/profil/` dapat ditulis web server.

## Akun
- Admin dibuat langsung di `config.php` (ADMIN_EMAIL / ADMIN_PASS). Login lewat tab "Admin".
- Pelanggan wajib registrasi dulu (`register.xhtml`), lalu login lewat tab "Pelanggan".

## Struktur
- XHTML: index (beranda: layanan, harga, cara kerja, kontak), login, register, cek_status, antar_jemput, profil, admin.
- PHP: pemroses form (login_proses, register_proses, profil_simpan, antar_jemput_simpan, logout),
  endpoint JSON (me, public_data, status_data, profil_data, check_user, admin_api), config.
- css/style.css, js/ (app, landing, login, cek_status, antar_jemput, profil, admin), images/profil/.
