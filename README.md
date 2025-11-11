# Web Security Labs — Demo Aplikasi (Rentan & Aman)

Ini adalah paket latihan sederhana untuk mempelajari empat kategori kerentanan web umum.
Setiap modul memiliki dua versi: versi *rentan* (vuln) untuk demonstrasi eksploitasi, dan versi *aman* (safe)
yang menunjukkan mitigasi dasar.

⚠️ Jalankan hanya di lingkungan lokal terisolasi (mis. Laragon, XAMPP) — beberapa halaman mengandung contoh eksploit yang berbahaya.

## Modul yang tersedia

1) Login (SQL Injection)
   - Rentan: `modules/sql_Injection/login_vul.php`
   - Aman  : `modules/sql_Injection/login_safe.php`
   - Perbedaan: versi rentan membuat query dengan concatenation langsung dari input user (plaintext password). Versi aman menggunakan PDO prepared statements dan password hashing.

2) Form Komentar (Stored XSS)
   - Rentan: `modules/xss/post_vul.php`
   - Aman  : `modules/xss/post_safe.php`
   - Perbedaan: versi rentan menampilkan komentar secara raw (eksekusi HTML/JS), versi aman melakukan escaping dan/or nl2br sehingga input tidak dieksekusi.

3) Upload File (Upload Injection / RCE melalui upload)
   - Rentan: `modules/kerentanan_upload/artikel_vul.php`
   - Aman  : `modules/kerentanan_upload/artikel_safe.php`
   - Perbedaan: versi rentan menerima semua tipe file tanpa validasi. Versi aman memeriksa ekstensi, MIME type, ukuran, mengganti nama file, dan membatasi tipe file (gambar/pdf).

4) Halaman Profil / Broken Access Control (IDOR)
   - Rentan area: `modules/broken_access_control/vuln/` (lihat `list.php`, `create.php`, dll)
   - Aman area : `modules/broken_access_control/safe/` (menggunakan UUID/token + ownership check)
   - Perbedaan: versi rentan seringkali tidak memeriksa kepemilikan resource (contoh: menghapus/mengedit item yang bukan milik user). Versi aman menggunakan checks dan identifier yang tidak mudah ditebak.


## Struktur singkat

Root file penting:
- `dashboard.php` — halaman dashboard utama yang menautkan modul.
- `login.php`, `logout.php`, `register.php` — utility auth (digunakan oleh modul).

Database: file SQL contoh tersedia di `database/` (import ke MySQL lokal):
- `database/lab_guestbook.sql`, `modules/sql_Injection/database.sql`, dll.


## Cara cepat menjalankan (Laragon / XAMPP pada Windows)

1. Salin folder ini ke `www`/`htdocs` dari server lokal Anda (sepertinya sudah di `c:\laragon\www\...`).
2. Jalankan MySQL dan Web server (Apache/Nginx) di Laragon/XAMPP.
3. Import SQL yang diperlukan ke database MySQL (misal `lab_guestbook`):

```bash
# contoh (gunakan MySQL client atau phpMyAdmin):
# mysql -u root -p < database/lab_guestbook.sql
```

4. Sesuaikan konfigurasi database (`config.php` atau file koneksi di modul) jika diperlukan.
5. Buka `http://localhost/<folder>/dashboard.php` atau `http://localhost/` sesuai setup Laragon.


## Catatan keamanan & etika
- Konten rentan sengaja dibuat untuk pembelajaran. Jangan pernah menjalankan versi rentan pada server publik atau terhubung ke internet.
- Jangan gunakan teknik ini untuk melakukan tindakan ilegal. Gunakan hanya untuk eksperimen di lingkungan yang Anda miliki.


## Tautan cepat ke file vuln/safe

- SQLi: `modules/sql_Injection/login_vul.php` / `modules/sql_Injection/login_safe.php`
- XSS: `modules/xss/post_vul.php` / `modules/xss/post_safe.php`
- Upload: `modules/kerentanan_upload/artikel_vul.php` / `modules/kerentanan_upload/artikel_safe.php`
- Broken Access Control: `modules/broken_access_control/vuln/` / `modules/broken_access_control/safe/`


## Pengembangan lebih lanjut (opsional)
- Tambahkan tests kecil untuk memverifikasi perbedaan perilaku.
- Tambahkan instruksi lab (soal/flag) di setiap modul.
- Log aktivitas dan rate limiting untuk versi safe.

---
Terakhir diperbarui: otomatis oleh skrip bantuan.
