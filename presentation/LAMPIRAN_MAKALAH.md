# LAMPIRAN MAKALAH PROYEK SISTEM INFORMASI (0691)
**Perancangan Sistem Informasi Reservasi Ruangan dan Fasilitas Berbasis Web Pada Dinas Arsip dan Perpustakaan Kota Bogor**

---

## LAMPIRAN 1 — Struktur Lengkap 10 Tabel Basis Data MySQL (`booking_perpus`)

Seluruh tabel inti pada basis data `booking_perpus` (`utf8mb4_unicode_ci`, SQL strict) telah ternormalisasi penuh (1NF–3NF/BCNF) menggunakan **Primary Key & Foreign Key terstruktur non-auto-increment** (`App\Support\StructuredCodeGenerator`) yang eksplisit dan jelas identitas entitasnya.

| Nama Tabel | Kolom PK | Tipe Data | Format Kode | Contoh Nilai |
|---|---|---|---|---|
| `users` | `user_id` | `varchar(16)` | `SAD-XXXX` / `ADM-XXXX` / `USR-XXXX` | `SAD-0001`, `ADM-0001`, `USR-0001` |
| `facility_categories` | `category_code` | `varchar(15)` | `KAT-XXX` | `KAT-RNG`, `KAT-OUT` |
| `rooms` | `room_code` | `varchar(15)` | Kode fasilitas (`AUD-01`, `FAC-XXX`) | `AUD-01`, `RMM-01`, `RRP-01`, `LOB-01` |
| `facilities` | `facility_code` | `varchar(15)` | `FSL-XXX` | `FSL-001`, `FSL-002` |
| `room_facilities` | `room_facility_id` | `varchar(20)` | `RFS-XXXX` | `RFS-0001`, `RFS-0002` |
| `bookings` | `booking_code` | `varchar(25)` | `BKG-YYYYMMDD-XXX` | `BKG-20261110-001` |
| `booking_status_logs` | `status_log_id` | `varchar(20)` | `LOG-YYYYMMDD-XXXX` | `LOG-20261110-0001` |
| `chat_conversations` | `conversation_id` | `varchar(16)` | `CHT-XXXX` | `CHT-0001` |
| `chat_messages` | `message_id` | `varchar(20)` | `MSG-XXXXX` | `MSG-00001` |
| `password_reset_tokens` | `email` | `varchar(120)` | Alamat email terdaftar (FK -> `users.email`) | `budi.pratama@gmail.com` |

### 1. Tabel `users`
- **Spesifikasi File:** `users.MYD` | File Master | Random | 805 bytes | Field Key: `user_id` | MySQL

| No | Elemen Data | Akronim | Tipe Data | Panjang | Keterangan |
|---:|---|---|---|---:|---|
| 1 | ID Pengguna | `user_id` | Varchar | 16 | Primary Key |
| 2 | Nama Lengkap | `name` | Varchar | 100 | |
| 3 | Email | `email` | Varchar | 120 | Unique |
| 4 | Google ID | `google_id` | Varchar | 64 | Nullable (OAuth 2.0) |
| 5 | Nomor Identitas | `identity_number` | Varchar | 30 | NIM / NIP / No. KTP |
| 6 | Nomor HP | `phone_number` | Varchar | 20 | WhatsApp / Telepon |
| 7 | Foto Profil | `avatar` | Varchar | 255 | Path foto / URL Google |
| 8 | Peran Akun | `role` | Enum | - | `super_admin`, `admin`, `petugas`, `customer`, `user` |
| 9 | Verifikasi Email | `email_verified_at` | Timestamp | - | Nullable |
| 10 | Password | `password` | Varchar | 100 | Hash Bcrypt |
| 11 | Remember Token | `remember_token` | Varchar | 100 | Token Remember Me |
| 12 | Tanggal Dibuat | `created_at` | Timestamp | - | |
| 13 | Tanggal Diperbarui | `updated_at` | Timestamp | - | |

### 2. Tabel `facility_categories`
- **Spesifikasi File:** `facility_categories.MYD` | File Master | Random | 105 bytes | Field Key: `category_code` | MySQL

| No | Elemen Data | Akronim | Tipe Data | Panjang | Keterangan |
|---:|---|---|---|---:|---|
| 1 | Kode Kategori | `category_code` | Varchar | 15 | Primary Key |
| 2 | Slug Kategori | `slug` | Varchar | 30 | Unique |
| 3 | Nama Kategori | `name` | Varchar | 60 | |
| 4 | Deskripsi | `description` | Text | - | Nullable |
| 5 | Tanggal Dibuat | `created_at` | Timestamp | - | |
| 6 | Tanggal Diperbarui | `updated_at` | Timestamp | - | |

### 3. Tabel `rooms`
- **Spesifikasi File:** `rooms.MYD` | File Master | Random | 400 bytes | Field Key: `room_code` | MySQL

| No | Elemen Data | Akronim | Tipe Data | Panjang | Keterangan |
|---:|---|---|---|---:|---|
| 1 | Kode Ruangan | `room_code` | Varchar | 15 | Primary Key |
| 2 | Kode Kategori | `category_code` | Varchar | 15 | Foreign Key -> `facility_categories.category_code` |
| 3 | Nama Ruangan | `name` | Varchar | 80 | |
| 4 | Lokasi Lantai | `floor` | Varchar | 30 | |
| 5 | Kapasitas | `capacity` | Smallint | 5 | |
| 6 | Deskripsi | `description` | Text | - | |
| 7 | Foto Utama | `image` | Varchar | 255 | |
| 8 | Status Fasilitas | `status` | Enum | - | |
| 9 | Tanggal Dibuat | `created_at` | Timestamp | - | |
| 10 | Tanggal Diperbarui | `updated_at` | Timestamp | - | |

### 4. Tabel `facilities` *(Normalisasi 1NF/3NF)*
- **Spesifikasi File:** `facilities.MYD` | File Master | Random | 115 bytes | Field Key: `facility_code` | MySQL

| No | Elemen Data | Akronim | Tipe Data | Panjang | Keterangan |
|---:|---|---|---|---:|---|
| 1 | Kode Perlengkapan | `facility_code` | Varchar | 15 | Primary Key (`FSL-*`) |
| 2 | Nama Perlengkapan | `facility_name` | Varchar | 100 | Unique |
| 3 | Tanggal Dibuat | `created_at` | Timestamp | - | |
| 4 | Tanggal Diperbarui | `updated_at` | Timestamp | - | |

### 5. Tabel `room_facilities` *(Relasi M:N Ruangan–Perlengkapan)*
- **Spesifikasi File:** `room_facilities.MYD` | File Relasi / Pivot | Random | 50 bytes | Field Key: `room_facility_id` | MySQL

| No | Elemen Data | Akronim | Tipe Data | Panjang | Keterangan |
|---:|---|---|---|---:|---|
| 1 | ID Relasi Perlengkapan | `room_facility_id` | Varchar | 20 | Primary Key (`RFS-*`) |
| 2 | Kode Ruangan | `room_code` | Varchar | 15 | Foreign Key -> `rooms.room_code` |
| 3 | Kode Perlengkapan | `facility_code` | Varchar | 15 | Foreign Key -> `facilities.facility_code` |
| 4 | Tanggal Dibuat | `created_at` | Timestamp | - | |
| 5 | Tanggal Diperbarui | `updated_at` | Timestamp | - | |

### 6. Tabel `bookings`
- **Spesifikasi File:** `bookings.MYD` | File Transaksi | Random | 227 bytes | Field Key: `booking_code` | MySQL

| No | Elemen Data | Akronim | Tipe Data | Panjang | Keterangan |
|---:|---|---|---|---:|---|
| 1 | Kode Booking | `booking_code` | Varchar | 25 | Primary Key (`BKG-YYYYMMDD-XXX`) |
| 2 | ID Pemohon | `user_id` | Varchar | 16 | Foreign Key -> `users.user_id` |
| 3 | Kode Ruangan | `room_code` | Varchar | 15 | Foreign Key -> `rooms.room_code` |
| 4 | Tanggal Peminjaman | `booking_date` | Date | - | |
| 5 | Tanggal Selesai | `end_date` | Date | - | Nullable |
| 6 | Jam Mulai | `start_time` | Time | - | |
| 7 | Jam Selesai | `end_time` | Time | - | |
| 8 | Jumlah Peserta | `participant_count` | Smallint | 5 | |
| 9 | Keperluan Acara | `purpose` | Text | - | |
| 10 | Lampiran Surat | `attachment` | Varchar | 150 | Nullable (PDF/JPG/PNG maks. 10 MB) |
| 11 | Status Reservasi | `status` | Enum | - | `menunggu`, `disetujui`, `ditolak`, `selesai`, `dibatalkan` |
| 12 | Catatan Admin | `admin_notes` | Text | - | Nullable |
| 13 | ID User Verifikator | `verified_by_user_id` | Varchar | 16 | Foreign Key -> `users.user_id` |
| 14 | Waktu Verifikasi | `verified_at` | Timestamp | - | Nullable |
| 15 | Tanggal Dibuat | `created_at` | Timestamp | - | |
| 16 | Tanggal Diperbarui | `updated_at` | Timestamp | - | |

### 7. Tabel `booking_status_logs`
- **Spesifikasi File:** `booking_status_logs.MYD` | File Log / Transaksi | Random | 561 bytes | Field Key: `status_log_id` | MySQL

| No | Elemen Data | Akronim | Tipe Data | Panjang | Keterangan |
|---:|---|---|---|---:|---|
| 1 | ID Log Status | `status_log_id` | Varchar | 20 | Primary Key |
| 2 | Kode Booking | `booking_code` | Varchar | 25 | Foreign Key -> `bookings.booking_code` |
| 3 | ID User Pelaku Aksi | `actor_user_id` | Varchar | 16 | Foreign Key -> `users.user_id` |
| 4 | Status Sebelumnya | `previous_status` | Enum | - | Nullable |
| 5 | Status Terbaru | `new_status` | Enum | - | |
| 6 | Catatan Perubahan | `notes` | Varchar | 500 | Nullable |
| 7 | Tanggal Dibuat | `created_at` | Timestamp | - | |

### 8. Tabel `chat_conversations`
- **Spesifikasi File:** `chat_conversations.MYD` | File Transaksi | Random | 32 bytes | Field Key: `conversation_id` | MySQL

| No | Elemen Data | Akronim | Tipe Data | Panjang | Keterangan |
|---:|---|---|---|---:|---|
| 1 | ID Percakapan | `conversation_id` | Varchar | 16 | Primary Key (`CHT-*`) |
| 2 | ID Pelanggan | `user_id` | Varchar | 16 | Foreign Key -> `users.user_id` |
| 3 | Status Sesi | `status` | Enum | - | |
| 4 | Waktu Pesan Terakhir | `last_message_at` | Timestamp | - | Nullable |
| 5 | Tanggal Dibuat | `created_at` | Timestamp | - | |
| 6 | Tanggal Diperbarui | `updated_at` | Timestamp | - | |

### 9. Tabel `chat_messages`
- **Spesifikasi File:** `chat_messages.MYD` | File Transaksi | Random | 53 bytes | Field Key: `message_id` | MySQL

| No | Elemen Data | Akronim | Tipe Data | Panjang | Keterangan |
|---:|---|---|---|---:|---|
| 1 | ID Pesan | `message_id` | Varchar | 20 | Primary Key (`MSG-*`) |
| 2 | ID Percakapan | `conversation_id` | Varchar | 16 | Foreign Key -> `chat_conversations.conversation_id` |
| 3 | ID User Pengirim | `sender_user_id` | Varchar | 16 | Foreign Key -> `users.user_id` |
| 4 | Isi Pesan | `message` | Text | - | |
| 5 | Status Dibaca | `is_read` | Tinyint | 1 | `0` / `1` |
| 6 | Tanggal Dibuat | `created_at` | Timestamp | - | |
| 7 | Tanggal Diperbarui | `updated_at` | Timestamp | - | |

### 10. Tabel `password_reset_tokens`
- **Spesifikasi File:** `password_reset_tokens.MYD` | File Keamanan / Token | Random | 220 bytes | Field Key: `email` | MySQL

| No | Elemen Data | Akronim | Tipe Data | Panjang | Keterangan |
|---:|---|---|---|---:|---|
| 1 | Email Akun | `email` | Varchar | 120 | Primary Key & Foreign Key -> `users.email` |
| 2 | Hash Token / OTP | `token` | Varchar | 100 | Hash kode OTP 6 digit |
| 3 | Tanggal Dibuat | `created_at` | Timestamp | - | Masa berlaku 10 menit |

---

## LAMPIRAN 2 — Matriks Pembagian Hak Akses Pengguna (*Role-Based Access Control* / RBAC)

| No | Modul / Fitur & Endpoint | Tamu | Pelanggan | Admin / Petugas | Super Admin | Keterangan Kontrol Akses |
|---:|---|---|---|---|---|---|
| 1 | Halaman Utama & Katalog Fasilitas (`GET /beranda`) | Ya | Ya | Ya | Ya | Terbuka untuk publik |
| 2 | Cek Slot Jadwal & Ketersediaan Real-Time (`GET /api/room-slots`) | Ya | Ya | Ya | Ya | Terbuka untuk publik |
| 3 | Pengajuan Reservasi Fasilitas (`POST /booking`) | Tidak | Ya | Ya | Ya | Wajib login (`auth`); Tamu diarahkan ke `/pelanggan/login`; terbit `BKG-YYYYMMDD-XXX` |
| 4 | Cek Status, Riwayat & Cetak Bukti Resmi (`/cek-booking`, `/riwayat`, `/booking/cetak/{code}`) | Ya | Ya | Ya | Ya | Pencarian via kode booking, email, HP, atau NIM/NIP |
| 5 | Jendela Notifikasi Persetujuan (`/api/customer-notifications`) | Terbatas* | Ya | Tidak | Tidak | *Tamu via kode pada `localStorage` |
| 6 | Registrasi, Login Pelanggan & Google OAuth (`/pelanggan/daftar`, `/pelanggan/login`, `/auth/google`) | Ya | Ya | Dialihkan | Dialihkan | Staf dialihkan ke `/admin/dashboard` |
| 7 | Lupa & Reset Kata Sandi via OTP Email (`/lupa-password`, `/verifikasi-otp`) | Ya | Ya | Ya | Ya | OTP 6 digit berlaku 10 menit |
| 8 | Portal Pelanggan & Edit Profil + OTP Sandi (`/pelanggan`, `/pelanggan/profil`) | Tidak | Ya | Dialihkan | Dialihkan | Dilindungi middleware `auth` |
| 9 | Live Chat Pelanggan (`/chat/conversation`, `/chat/send`) | Tidak | Ya | Tidak* | Tidak* | *Admin membalas melalui inbox panel admin |
| 10 | Login Panel Pegawai (`/admin/login`, `POST /login/email`) | Tidak | Ditolak | Ya | Ya | Validasi `User::isAdmin()` & Google reCAPTCHA |
| 11 | Dashboard Pegawai & KPI Operasional (`GET /admin/dashboard`) | Tidak | Tidak | Ya | Ya | Middleware `auth` & `admin` (`EnsureAdmin`) |
| 12 | Kelola & Verifikasi Reservasi (`/admin/bookings`, Setujui/Tolak/Selesai) | Tidak | Tidak | Ya | Ya | Mencatat `verified_by_user_id`, `verified_at` & `booking_status_logs` |
| 13 | Inbox, Mulai Chat & Balas Chat Pelanggan (`/admin/chats`) | Tidak | Tidak | Ya | Ya | Middleware `auth` & `admin` |
| 14 | Laporan Rekapitulasi & Cetak PDF (`/admin/reports`, `/admin/reports/print`) | Tidak | Tidak | Ya | Ya | Filter harian, mingguan, bulanan, tahunan, & kustom |
| 15 | Pemantauan Katalog & Okupansi Fasilitas (`/admin/rooms`) | Tidak | Tidak | Ya | Ya | Middleware `auth` & `admin` |
| 16 | Kelola Anggota Admin & Role RBAC (`/admin/users`) | Tidak | Tidak | Tidak | **Ya** | Eksklusif Super Admin (`checkSuperAdmin()`) |

---

## LAMPIRAN 3 — Rincian Skenario & Hasil Pengujian PHPUnit

### A. Rekapitulasi Eksekusi PHPUnit

| Jenis Pengujian | Jumlah Test | Jumlah Assertion | Durasi Eksekusi | Status |
|---|---:|---:|---:|---|
| Unit Testing (`--testsuite=Unit`) | 12 test | 53 assertions | 0,72 detik | Lulus |
| Feature Testing (`--testsuite=Feature`) | 67 test | 277 assertions | 6,67 detik | Lulus |
| **Total Gabungan (`php artisan test --compact`)** | **79 test** | **330 assertions** | **6,25 detik** | **Lulus** |

### B. Rincian Unit Testing (12 Test: `BookingScheduleServiceTest` [6], `RecaptchaRuleTest` [5], `Unit/ExampleTest` [1])

| No | Fungsi / Aturan | Skenario yang Diuji | Hasil yang Diharapkan | Status |
|---:|---|---|---|---|
| 1 | Libur Layanan Jumat | Validasi hari Jumat tutup pada seluruh fasilitas | `is_open = false` dan error pada `booking_date` | Lulus |
| 2 | Tutup Akhir Pekan | Validasi Sabtu/Minggu untuk Multimedia/Rapat vs Auditorium/Lobi | RMM/RRP ditolak; AUD-01 & LOB-01 lolos aturan jadwal service | Lulus |
| 3 | Batas Jam Layanan | Validasi jam < 08:00, > 15:00, serta jam selesai <= mulai | Validasi ditolak pada field `end_time` / `start_time` | Lulus |
| 4 | Jeda Istirahat | Validasi jam kustom 11:00–13:00 vs sesi pagi/siang & Full Day | Kustom bentrok ditolak; sesi split & Full Day valid | Lulus |
| 5 | Deteksi Bentrok Jam | Fungsi `hasTimeOverlap()` pada jam beririsan vs bersebelahan | Beririsan = `true`; bersebelahan = `false` | Lulus |
| 6 | Validasi reCAPTCHA | Rule `Recaptcha` via `Http::fake()` & widget form login | Token valid lolos & invalid ditolak; widget tampil | Lulus |

### C. Rincian Feature Testing (67 Test: `AdminPanelTest` [24], `GoogleAuthAndChatTest` [19], `NewScheduleRulesAndUuidTest` [12], `CustomerProfileOtpTest` [8], `Feature/ExampleTest` [4])

| No | Fitur | Skenario yang Diuji | Hasil yang Diharapkan | Status |
|---:|---|---|---|---|
| 1 | Registrasi dan Login | Validasi daftar akun pelanggan, login email/sandi, dan ubah sandi OTP | Akun `USR-*` terdaftar & login berhasil; input/sandi salah ditolak | Lulus |
| 2 | Google OAuth | Pengalihan login Google serta callback akun baru maupun akun lama | Redirect Google berhasil; akun baru dibuat tanpa duplikasi data | Lulus |
| 3 | Reservasi | Pengajuan data valid (pelanggan login), data tidak lengkap, & akses Tamu | Data valid terbit `BKG-*`; data invalid & Tamu tanpa login ditolak | Lulus |
| 4 | Ketersediaan Jadwal | Cek slot kosong/terisi via `/api/room-slots` & tolak pengajuan jam bentrok | Status tersedia/menunggu/terisi akurat; jadwal bentrok ditolak (422) | Lulus |
| 5 | Jam Operasional | Validasi Jumat libur, akhir pekan RMM/RRP, jam 08:00–15:00, & istirahat | Pelanggaran hari/jam operasional ditolak; jadwal sesuai aturan diterima | Lulus |
| 6 | Verifikasi | Persetujuan/penolakan reservasi admin & pencegahan setujui jadwal bentrok | Status & log audit tercatat; persetujuan bentrok final ditolak | Lulus |
| 7 | Hak Akses | Pembatasan akses lintas peran Tamu, Pelanggan, Admin, dan Super Admin | Setiap peran hanya dapat mengakses rute/fitur sesuai hak akses RBAC | Lulus |
| 8 | Live Chat | Kirim pesan pelanggan, balasan admin, status terbaca, & tolak pesan kosong | Pesan `MSG-*` tersimpan & `is_read` diperbarui; pesan kosong ditolak | Lulus |
| 9 | Dashboard | Ketepatan angka statistik KPI pengajuan, jadwal hari ini, & pesan baru | Jumlah menunggu, disetujui, total, & chat belum dibaca cocok dengan DB | Lulus |
| 10 | Laporan | Filter laporan rekapitulasi, cetak laporan dinas, cek status, & cetak bukti | Laporan periode, surat bukti `/booking/cetak`, & lampiran tampil valid | Lulus |

### D. Bukti Tangkapan Layar PHPUnit
- Ringkasan Eksekusi: `screenshots/laporan_semifinal/Hasil_PHPUnit_Ringkas.png`
- Rincian 79 Kasus Uji: `screenshots/laporan_semifinal/Hasil_PHPUnit_Detail_79_Test.png`
