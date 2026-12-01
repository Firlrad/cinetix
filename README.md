# CineTix – Sistem Pembelian Tiket Bioskop Online Berbasis Web

**CineTix** adalah aplikasi web berbasis platform untuk memesan tiket bioskop secara online tanpa harus mengantre di loket. Pengguna dapat menelusuri daftar film yang sedang tayang (*Now Playing*) maupun yang akan datang (*Upcoming*), memilih jadwal dan tipe studio, menentukan posisi kursi secara *real-time*, melakukan pembayaran digital melalui **Midtrans Sandbox**, hingga menerima **E-Ticket berbasis QR Code** dan **Collectible Stub** setelah film selesai ditonton.

---

## Fitur Utama

### 1. Pengguna (User)
* **Registrasi & Autentikasi Akun:** Pendaftaran akun baru, login, pengelolaan profil pengguna (nama, email, nomor HP), serta akses riwayat transaksi.
* **Katalog Film (*Now Playing* & *Upcoming*):** Pengelompokan film yang sedang tayang dan film yang akan segera rilis.
* **Pencarian & Filter Jadwal:** Pencarian cepat berdasarkan judul film serta penyaringan jadwal berdasarkan lokasi cabang bioskop, tanggal penayangan, dan tipe studio (*Regular*, *Premiere/VIP*, *IMAX*).
* **Interactive Seat Map:** Denah tempat duduk studio visual secara *real-time* (status *tersedia*, *terisi*, dan *sedang dipilih*), mendukung pemilihan lebih dari satu kursi sekaligus, kalkulasi harga otomatis, serta mekanisme penguncian kursi (*row-level locking*) untuk mencegah *double booking*.
* **Checkout & Pembayaran Digital:** Ringkasan detail pesanan, integrasi pembayaran *E-Wallet* dan *Virtual Account* Transfer Bank via **Midtrans Sandbox**, serta *countdown timer* batas waktu pembayaran yang otomatis melepas kembali kursi apabila melewati tenggat waktu.
* **E-Ticket & Kode Booking:** Penerbitan kode *booking* unik dan QR Code otomatis setelah pembayaran berstatus lunas (*Paid*).
* **Riwayat Transaksi & Collectible Stub:** Daftar riwayat pesanan beserta status pembayarannya (*Berhasil*, *Pending*, atau *Dibatalkan*). Setelah jam tayang film berakhir, tiket yang sudah lunas otomatis berubah menjadi poster kenang-kenangan khusus bertuliskan **"Watched"** yang dapat diunduh dan dibagikan ke media sosial.

### 2. Pengelola Bioskop (Admin)
* **Autentikasi Khusus Admin:** Login langsung menggunakan kredensial pengelola dengan domain khusus (`@admin.com`).
* **Dashboard Operasional & CRUD:** Manajemen data film, kapasitas dan tipe studio, jadwal penayangan, pengaturan harga tiket (*Weekday* vs *Weekend*), serta rekapitulasi transaksi.

---

## Tech Stack & Arsitektur

Proyek ini menggunakan arsitektur **Monorepo** yang memisahkan REST API Backend dan Frontend statis:

| Komponen | Teknologi | Kegunaan |
| :--- | :--- | :--- |
| **Frontend** | HTML5, CSS3, Vanilla JS + Bootstrap 5 | Antarmuka pengguna & admin yang responsif dan interaktif |
| **Library Frontend (CDN)** | Fetch API, `qrcodejs`, `html2canvas`, Midtrans `snap.js` | Komunikasi API, generator QR Code, ekspor poster *Collectible Stub*, dan popup pembayaran |
| **Backend** | Laravel 11 (PHP 8.2+) + Laravel Sanctum | REST API, autentikasi berbasis token & role, validasi, dan *task scheduler* |
| **Database** | MySQL / MariaDB (InnoDB) | Penyimpanan data relasional dengan dukungan transaksi ACID untuk pencegahan *double booking* |
| **Payment Gateway** | Midtrans Sandbox (`midtrans/midtrans-php`) | Pemrosesan pembayaran *E-Wallet* / *Virtual Account* dan penerimaan *webhook* otomatis |

---

## Struktur Direktori

```text
cinetix/
├── backend/                        # REST API Laravel 11 (PHP + MySQL + Midtrans)
│   ├── app/
│   │   ├── Http/
│   │   │   ├── Controllers/Api/    # AuthController, MovieController, BookingController, MidtransWebhookController
│   │   │   └── Middleware/         # CheckRole (memisahkan akses @admin.com dan user)
│   │   └── Models/                 # User, Movie, Cinema, Studio, Seat, Schedule, Booking, BookingSeat
│   ├── config/
│   │   └── cors.php                # Konfigurasi CORS agar Live Server dapat mengakses API Laravel
│   ├── database/
│   │   ├── migrations/             # Struktur 8 tabel relasional CineTix
│   │   └── seeders/                # Seeder akun admin@admin.com, data bioskop, studio, kursi, dan film awal
│   ├── routes/
│   │   ├── api.php                 # Definisi endpoint REST API (/api/...)
│   │   └── console.php             # Scheduler pelepasan kursi saat countdown pembayaran habis
│   └── .env.example                # Template konfigurasi environment backend
│
├── frontend/                       # Aplikasi Web HTML, CSS, Vanilla JS + Bootstrap 5
│   ├── index.html                  # Halaman Utama (Katalog Now Playing, Upcoming & Search)
│   ├── login.html                  # Halaman Login (User & Admin)
│   ├── register.html               # Halaman Registrasi User
│   ├── movie-detail.html           # Detail Film + Filter Lokasi Bioskop, Tanggal & Tipe Studio
│   ├── seats.html                  # Interactive Seat Map (pilih kursi real-time & hitung total)
│   ├── checkout.html               # Ringkasan Pesanan, Countdown Timer & Popup Midtrans Snap
│   ├── my-tickets.html             # Riwayat Transaksi, E-Ticket QR Code & Collectible Stub (Watched)
│   ├── admin/
│   │   ├── dashboard.html          # Rekapitulasi transaksi & ringkasan operasional
│   │   ├── movies.html             # CRUD Data Film
│   │   └── schedules.html          # CRUD Studio, Jadwal Tayang & Harga (Weekday/Weekend)
│   └── assets/
│       ├── css/
│       │   └── style.css           # Custom styling (tema bioskop, layout kursi, desain Collectible Stub)
│       ├── js/
│       │   ├── api.js              # Konfigurasi BASE_URL & helper fetch() dengan Bearer Token
│       │   ├── auth.js             # Cek status login, redirect role admin/user, dan logout
│       │   ├── seats.js            # Logika klik kursi, kalkulasi harga, dan cegah double booking
│       │   ├── checkout.js         # Logika countdown timer dan pemicu window.snap.pay()
│       │   └── tickets.js          # Render QR Code (qrcodejs) & unduh poster Watched (html2canvas)
│       └── img/                    # Logo CineTix, banner promo, dan ornamen poster stub
│
├── docs/                           # Dokumentasi internal tim (ERD & Kontrak API)
├── .gitignore
└── README.md
```

---

## Prasyarat Sistem

Pastikan perangkat lokal telah terpasang komponen berikut sebelum menjalankan proyek:
* **PHP >= 8.2** & **Composer**
* **MySQL / MariaDB** (dapat menggunakan Laragon, XAMPP, atau MySQL Server)
* **VS Code** dengan ekstensi **Live Server** (untuk menjalankan folder `frontend/`)
* **Akun Midtrans Sandbox** (untuk mendapatkan *Merchant ID*, *Client Key*, dan *Server Key*)
* **Ngrok** (opsional, diperlukan saat menguji *webhook* notifikasi pembayaran Midtrans di `localhost`)

---

## Panduan Instalasi Lokal

### 1. Clone Repository
```bash
git clone [https://github.com/USERNAME_KAMU/cinetix.git](https://github.com/USERNAME_KAMU/cinetix.git)
cd cinetix
```

### 2. Setup Backend (Laravel API)
Buka terminal dan masuk ke direktori `backend`:
```bash
cd backend
composer install
cp .env.example .env
php artisan key:generate
```

Buat database baru di MySQL dengan nama `cinetix_db`, lalu sesuaikan konfigurasi database dan kredensial Midtrans Sandbox di dalam file `backend/.env`:
```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=cinetix_db
DB_USERNAME=root
DB_PASSWORD=

MIDTRANS_MERCHANT_ID=your_merchant_id
MIDTRANS_CLIENT_KEY=your_sandbox_client_key
MIDTRANS_SERVER_KEY=your_sandbox_server_key
MIDTRANS_IS_PRODUCTION=false
```

Jalankan migrasi tabel, *seeder* data awal, *storage link*, dan server lokal:
```bash
php artisan migrate --seed
php artisan storage:link
php artisan serve
```
*(Opsional)* Buka tab terminal terpisah di folder `backend` untuk menjalankan *scheduler* pelepasan kursi otomatis saat batas waktu pembayaran habis:
```bash
php artisan schedule:work
```
Backend API akan berjalan di `http://localhost:8000`.

### 3. Setup Frontend (HTML/CSS/JS + Live Server)
1. Buka file `frontend/assets/js/api.js` dan pastikan alamat API mengarah ke server Laravel lokal:
   ```javascript
   const API_BASE_URL = "http://localhost:8000/api";
   ```
2. Buka file `frontend/checkout.html` dan masukkan **Client Key** Midtrans Sandbox pada tag skrip Snap:
   ```html
   <script src="[https://app.sandbox.midtrans.com/snap/snap.js](https://app.sandbox.midtrans.com/snap/snap.js)" data-client-key="YOUR_SANDBOX_CLIENT_KEY"></script>
   ```
3. Klik kanan pada file `frontend/index.html` di VS Code, lalu pilih **Open with Live Server**. Aplikasi frontend akan terbuka di browser (umumnya di `http://127.0.0.1:5500/frontend/index.html`).

### 4. Konfigurasi Webhook Midtrans Sandbox (Pengujian Lokal)
Agar server Midtrans Sandbox dapat mengirimkan pembaruan status pembayaran otomatis ke backend lokal:
1. Jalankan tunnel HTTPS ke port Laravel:
   ```bash
   ngrok http 8000
   ```
2. Salin URL HTTPS yang dihasilkan oleh ngrok (contoh: `https://xxxx-xx-xx.ngrok-free.app`).
3. Masuk ke **Midtrans Sandbox Dashboard** $\rightarrow$ **Settings** $\rightarrow$ **Configuration**, lalu masukkan `https://xxxx-xx-xx.ngrok-free.app/api/midtrans/webhook` pada kolom **Payment Notification URL**.

---

## Kredensial Akun Pengujian (Default Seeder)

| Role | Email | Password | Keterangan |
| :--- | :--- | :--- | :--- |
| **Admin** | `admin@admin.com` | `admin123` | Mengakses Dashboard Admin dan operasional CRUD |
| **User** | `user@gmail.com` | `user123` | Akun contoh pengguna (atau daftar baru melalui `register.html`) |

---

## Pembagian Tugas & Alur Kerja Git (Tim 4 Orang)

Seluruh anggota tim wajib membuat *branch* fitur dari `dev` dan mengajukan **Pull Request (PR)** sebelum melakukan *merge* ke `dev` maupun `main`.

| Anggota | Branch Kerja | Fokus Modul |
| :--- | :--- | :--- |
| **Backend 1** | `feature/be-core` | Autentikasi Sanctum, migrasi & *seeder* database, serta API CRUD Film, Studio, dan Jadwal |
| **Backend 2** | `feature/be-payment` | Logika *seat locking*, *scheduler* pelepasan kursi, Midtrans Snap Token, dan Webhook Handler |
| **Frontend 1** | `feature/fe-catalog-seat` | Halaman `login.html`, `register.html`, `index.html`, `movie-detail.html`, dan `seats.html` (*Seat Map*) |
| **Frontend 2** | `feature/fe-checkout-admin` | Halaman `checkout.html` (Midtrans Snap), `my-tickets.html` (QR & *Collectible Stub*), dan halaman `admin/` |

### Perintah Git Harian
```bash
# 1. Pastikan branch dev selalu terbaru sebelum mulai mengerjakan fitur
git checkout dev
git pull origin dev

# 2. Pindah ke branch fitur masing-masing
git checkout -b feature/nama-modul

# 3. Simpan dan unggah perubahan ke GitHub
git add .
git commit -m "feat: deskripsi singkat fitur yang dikerjakan"
git push -u origin feature/nama-modul
```
