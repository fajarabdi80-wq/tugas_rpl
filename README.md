LINK FIGMA = https://www.figma.com/design/9z42fkWltZslgbi2SNfinf/TechCare-Servis---UI-Design?m=auto&t=Eqt6LuwLpLoo08Pk-6

## 🌐 Panduan Deployment Online (XAMPP + Ngrok)

Website ini dapat diakses secara online oleh orang lain (melalui HP maupun laptop dari jaringan berbeda) langsung dari server lokal **XAMPP** menggunakan **Ngrok**, tanpa perlu menyewa web hosting terlebih dahulu.

### 📋 Prasyarat
- **XAMPP** (PHP 8.0+ dan MySQL/MariaDB) sudah terpasang.
- Akun **Ngrok** gratis (daftar di [ngrok.com](https://ngrok.com)).
- Koneksi internet aktif pada perangkat server (laptop/PC).

---

### 🛠️ Langkah-Langkah Deployment

#### 1. Siapkan Proyek & Database di XAMPP
1. Clone atau salin folder proyek ini ke direktori `htdocs` XAMPP Anda (misalnya: `C:\xampp\htdocs\Project RPL`).
2. Buka **XAMPP Control Panel**, lalu klik **Start** pada modul **Apache** dan **MySQL**.
3. Buka browser dan akses `http://localhost/phpmyadmin`.
4. Buat database baru bernama `db_servis_laptop` (atau langsung import), lalu masuk ke tab **Import** dan unggah file `db_servis_laptop.sql`.
5. Pastikan website sudah berjalan normal secara lokal dengan membuka:
   ```text
   http://localhost/Project%20RPL/
   ```

#### 2. Instal & Konfigurasi Ngrok
1. Unduh Ngrok di [ngrok.com/download](https://ngrok.com/download) sesuai sistem operasi Anda, lalu ekstrak.
2. Masuk ke dashboard Ngrok, salin **Authtoken** Anda, lalu jalankan perintah berikut di terminal/CMD/PowerShell (cukup sekali saja):
   ```bash
   ngrok config add-authtoken <AUTHTOKEN_ANDA>
   ```

#### 3. Online-kan Website dengan Ngrok
1. Jalankan perintah berikut di terminal untuk mengekspos port Apache XAMPP (`80`):
   ```bash
   ngrok http 80
   ```
2. Terminal akan menampilkan URL publik HTTPS pada bagian **Forwarding**, contohnya:
   ```text
   Forwarding   https://xxxx-xxxx.ngrok-free.app -> http://localhost:80
   ```
3. Tambahkan nama folder proyek Anda di belakang URL tersebut:
   ```text
   https://xxxx-xxxx.ngrok-free.app/Project%20RPL/
   ```
4. Bagikan tautan tersebut kepada orang lain. Mereka dapat langsung membuka website secara *real-time* dari perangkat masing-masing.

---

### ⚠️ Catatan Penting
- **Tetap Aktif:** Website hanya dapat diakses selama **Apache**, **MySQL (XAMPP)**, dan **terminal Ngrok** tetap berjalan serta perangkat terhubung ke internet.
- **URL Berubah (Versi Gratis):** Pada akun Ngrok gratis, URL publik akan berubah setiap kali Ngrok dihentikan dan dijalankan ulang.
- **Halaman Peringatan Ngrok:** Pengunjung pertama kali mungkin akan melihat halaman konfirmasi dari Ngrok; cukup klik tombol **Visit Site** untuk melanjutkan ke website.
- **Keamanan:** File `.htaccess` pada proyek sudah membatasi akses langsung ke folder sensitif (`config/`, `backups/`) dan file `.sql`. Pastikan untuk tidak membagikan kredensial Admin bawaan saat demo publik.
