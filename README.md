LINK FIGMA = https://www.figma.com/design/9z42fkWltZslgbi2SNfinf/TechCare-Servis---UI-Design?m=auto&t=Eqt6LuwLpLoo08Pk-6

## 🚀 Panduan Deployment (Agar Dapat Diakses Secara Online)

Website ini dibangun menggunakan **PHP (PDO)** dan **MySQL/MariaDB**, serta sudah mendukung konfigurasi melalui *Environment Variables* maupun konfigurasi manual di `config/database.php`.

### 📋 Prasyarat Server
- **PHP** versi 8.0 atau lebih baru (dengan ekstensi `pdo_mysql` dan `fileinfo` aktif)
- **MySQL / MariaDB**
- **Web Server Apache** (dengan `mod_rewrite` aktif untuk mendukung file `.htaccess`)

---

### Opsi 1: Deploy ke Shared Hosting / cPanel (Permanen)
Cocok untuk hosting gratis maupun berbayar seperti **InfinityFree**, **Hostinger**, **Niagahoster**, atau **Domainesia**.

1. **Buat Database MySQL**
   - Masuk ke **cPanel / Control Panel Hosting**, lalu buka menu **MySQL Databases**.
   - Buat database baru beserta user-nya, lalu catat **Host**, **Nama Database**, **Username**, dan **Password**.

2. **Import Database**
   - Buka **phpMyAdmin** di panel hosting dan pilih database yang baru dibuat.
   - Masuk ke tab **Import**, lalu unggah file `db_servis_laptop.sql`.
   > **Catatan:** Pada beberapa shared hosting, nama database sudah ditentukan oleh penyedia. Jika muncul error saat import, hapus baris `CREATE DATABASE ...` dan `USE db_servis_laptop;` di bagian atas file `db_servis_laptop.sql` sebelum di-import.

3. **Upload File Proyek**
   - Kompres seluruh file proyek ke dalam format `.zip` (atau clone langsung via Git di cPanel).
   - Buka **File Manager** → masuk ke folder `public_html` → **Upload** dan **Extract** file proyek.

4. **Konfigurasi Koneksi Database**
   - Buka file `config/database.php`, lalu sesuaikan kredensial database pada bagian berikut:
     ```php
     $host     = getenv('DB_HOST') ?: 'host_database_hosting';
     $port     = getenv('DB_PORT') ?: '3306';
     $dbname   = getenv('DB_NAME') ?: 'nama_database_hosting';
     $username = getenv('DB_USER') ?: 'user_database_hosting';
     $password = getenv('DB_PASS') !== false ? getenv('DB_PASS') : 'password_database_hosting';
     ```

5. **Atur Izin Folder (*Permissions*)**
   - Pastikan folder `foto_perangkat/` dan `backups/` memiliki izin akses **`755`** agar fitur unggah foto perangkat dan backup database berjalan normal.

6. **Akses Website**
   - Buka domain Anda melalui browser (disarankan mengaktifkan **SSL/HTTPS** gratis via Let's Encrypt di cPanel).

---

### Opsi 2: Deploy ke Cloud / VPS (Environment Variables)
Jika Anda menggunakan layanan cloud/PaaS (seperti **Railway**, **Render**, atau **VPS Ubuntu + Apache**), Anda tidak perlu mengubah kode `config/database.php`. Cukup atur *Environment Variables* berikut di dashboard hosting/server:

| Variable | Keterangan | Contoh Nilai |
| :--- | :--- | :--- |
| `DB_HOST` | Host server MySQL | `containers-us-west.railway.app` |
| `DB_PORT` | Port MySQL | `3306` |
| `DB_NAME` | Nama database | `db_servis_laptop` |
| `DB_USER` | Username database | `root` |
| `DB_PASS` | Password database | `rahasia123` |

Setelah itu, import `db_servis_laptop.sql` ke database cloud Anda dan arahkan *document root* server ke direktori utama proyek.

---

### Opsi 3: Demo Online Cepat dari XAMPP Lokal (Gratis dengan Ngrok)
Cocok untuk kebutuhan **demo presentasi** atau uji coba cepat agar orang lain bisa mengakses website dari HP/laptop mereka tanpa perlu menyewa hosting:

1. Jalankan **Apache** dan **MySQL** di **XAMPP**.
2. Pastikan proyek sudah berjalan normal di `http://localhost/Project%20RPL/`.
3. Instal dan jalankan [Ngrok](https://ngrok.com) melalui terminal:
   ```bash
   ngrok http 80
   ```
4. Salin URL publik HTTPS yang muncul di terminal (contoh: `https://xxxx-xxxx.ngrok-free.app`), lalu tambahkan nama folder proyek Anda:
   ```text
   https://xxxx-xxxx.ngrok-free.app/Project%20RPL/
   ```
5. Bagikan tautan tersebut agar orang lain dapat langsung mengakses website secara *real-time* selama XAMPP dan Ngrok tetap aktif.

---

### 🔒 Catatan Keamanan Setelah Deploy
- Pastikan file `.htaccess` ikut terunggah agar folder sensitif (`config/`, `backups/`) dan file `.sql` tidak dapat diakses langsung melalui browser.
- Segera ganti password akun Admin bawaan setelah website berhasil online.
- Aktifkan **HTTPS (SSL)** agar sesi login dan data pelanggan tetap terenkripsi.
