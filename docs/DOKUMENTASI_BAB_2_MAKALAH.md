# Dokumentasi Perancangan Sistem — Bab II Makalah
## Sistem Informasi Pelayanan & Reservasi Fasilitas Perpustakaan dan Galeri Kota Bogor

Dokumen ini disusun sesuai implementasi aktual pada basis kode Laravel dan skema basis data MySQL (`booking_perpus`) yang telah dinormalisasi hingga **1NF–3NF/BCNF (10 tabel inti)** menggunakan **Primary Key dan Foreign Key terstruktur non-auto-increment** yang eksplisit serta panjang tipe data yang proporsional.

---

## Ringkasan Daftar Dokumentasi

| Nomor | Dokumentasi | Penempatan | Lokasi Berkas |
|---|---|---|---|
| **Gambar 2.1** | Flowchart reservasi | Perancangan alur | [`docs/diagrams/gambar_2_1_flowchart_reservasi.png`](diagrams/gambar_2_1_flowchart_reservasi.png) |
| **Gambar 2.2** | Activity Diagram | Perancangan alur | [`docs/diagrams/gambar_2_2_activity_diagram.png`](diagrams/gambar_2_2_activity_diagram.png) |
| **Gambar 2.3** | Use Case Diagram | Perancangan alur | [`docs/diagrams/gambar_2_3_use_case_diagram.png`](diagrams/gambar_2_3_use_case_diagram.png) |
| **Gambar 2.4** | ERD | Perancangan database | [`docs/diagrams/gambar_2_4_erd.png`](diagrams/gambar_2_4_erd.png) |
| **Tabel 2.1** | Struktur tabel database | Perancangan database | Bagian 2 dokumen ini (10 tabel ternormalisasi 1NF–3NF) |
| **Tabel 2.2** | Matriks hak akses | Hak akses pengguna | Bagian 3 dokumen ini |
| **Gambar 2.5** | Halaman utama | Antarmuka | [`docs/screenshots/gambar_2_5_halaman_utama.png`](screenshots/gambar_2_5_halaman_utama.png) |
| **Gambar 2.6** | Formulir reservasi | Antarmuka | [`docs/screenshots/gambar_2_6_formulir_reservasi.png`](screenshots/gambar_2_6_formulir_reservasi.png) |
| **Gambar 2.7** | Dashboard Admin | Antarmuka | [`docs/screenshots/gambar_2_7_dashboard_admin.png`](screenshots/gambar_2_7_dashboard_admin.png) |
| **Gambar 2.8** | Dashboard Super Admin | Antarmuka | [`docs/screenshots/gambar_2_8_dashboard_super_admin.png`](screenshots/gambar_2_8_dashboard_super_admin.png) *(+ halaman khusus kelola admin: [`gambar_2_8b_kelola_admin_super_admin.png`](screenshots/gambar_2_8b_kelola_admin_super_admin.png))* |

---

## 1. Perancangan Alur

### 1.1 Gambar 2.1 — Flowchart Reservasi

![Gambar 2.1 Flowchart Reservasi](diagrams/gambar_2_1_flowchart_reservasi.png)

*Gambar 2.1 Flowchart Alur Reservasi Fasilitas Perpustakaan dan Galeri Kota Bogor.*

**Penjelasan Alur (berdasarkan `BookingController::store()`, `getRoomSlots()`, `checkStatus()`, `printProof()`, dan `AdminController::updateBookingStatus()`):**
1. Pengunjung (role *Tamu*) membuka halaman utama (`/beranda`), memilih fasilitas (misalnya `AUD-01` Auditorium, `RMM-01` Ruang Multimedia, `RRP-01` Ruang Rapat, atau `LOB-01` Lobi Luar), lalu memeriksa slot ketersediaan secara *real-time* melalui `/api/room-slots`.
2. Sistem memeriksa status autentikasi sebelum membuka formulir pengajuan (`BookingController::store()` dilindungi *middleware* `auth`). Pengunjung yang belum login diarahkan untuk **Login / Daftar Pelanggan** terlebih dahulu (`/pelanggan/login` atau `/pelanggan/daftar`); apabila sudah login sebagai **Pelanggan Terdaftar** (`USR-*`), data profil akun tersinkronisasi otomatis ke modal formulir.
3. Pelanggan melengkapi formulir reservasi (tanggal, tipe durasi *Pilih Jam Sendiri* atau *Satu Hari Penuh*, estimasi peserta, keperluan, serta berkas lampiran PDF/JPG/PNG maksimal 10 MB).
4. Sistem memvalidasi aturan jadwal pada seluruh kategori aktif (`KAT-RNG` / `ruangan` dan `KAT-OUT` / `area_outdoor`):
   - **Libur Layanan:** Hari Jumat ditolak karena perpustakaan tutup layanan.
   - **Tutup Akhir Pekan:** Hari Sabtu dan Minggu ditolak khusus untuk `Ruang Multimedia` (`RMM-01`) dan `Ruang Rapat` (`RRP-01`), sedangkan `Auditorium` (`AUD-01`) dan `Lobi Luar` (`LOB-01`) tetap buka hingga pukul 15:00 WIB.
   - **Jam Operasional & Istirahat:** Waktu harus berada dalam rentang `08:00–15:00 WIB` (`jam_selesai > jam_mulai`) serta tidak melintasi jam istirahat `12:00–13:00 WIB` untuk mode pilihan jam kustom.
   - **Pencegahan Bentrok:** Sistem memeriksa tabel `bookings` pada `room_code` dan `booking_date` yang sama untuk status `menunggu` atau `disetujui`.
5. Jika seluruh validasi terpenuhi, sistem menyimpan transaksi reservasi atas akun pelanggan aktif (`USR-*`) dengan Primary Key terstruktur `BKG-YYYYMMDD-001` (`status = menunggu`), dan mencatat log awal pada tabel `booking_status_logs` (`status_log_id`: `LOG-YYYYMMDD-0001`).
6. Admin/Petugas memeriksa pengajuan di Panel Admin (`/admin/bookings`):
   - Jika **Ditolak**, status diubah menjadi `ditolak`, diisi `verified_by_user_id`, `verified_at`, `admin_notes`, serta dicatat ke `booking_status_logs` (`actor_user_id`).
   - Jika **Disetujui**, sistem memeriksa bentrok final terhadap jadwal berstatus `disetujui` lain sebelum mengesahkan status `disetujui`, menyimpan identitas verifikator (`verified_by_user_id`), waktu verifikasi (`verified_at`), dan mencatat riwayat perubahan pada `booking_status_logs`.
7. Pemohon memantau status melalui Cek Status (`/cek-booking`), Riwayat (`/riwayat`), Portal Pelanggan (`/pelanggan`), atau Jendela Notifikasi, lalu mencetak Surat Bukti Reservasi Resmi (`/booking/cetak/{code}`). Setelah kegiatan selesai dilaksanakan, Admin mengubah status menjadi `selesai`.

---

### 1.2 Gambar 2.2 — Activity Diagram

![Gambar 2.2 Activity Diagram](diagrams/gambar_2_2_activity_diagram.png)

*Gambar 2.2 Activity Diagram Proses Reservasi Fasilitas.*

---

### 1.3 Gambar 2.3 — Use Case Diagram

![Gambar 2.3 Use Case Diagram](diagrams/gambar_2_3_use_case_diagram.png)

*Gambar 2.3 Use Case Diagram Sistem Informasi Reservasi Fasilitas.*

---

## 2. Perancangan Database

### 2.1 Standar Kode Primary Key Terstruktur (Non-Auto-Increment)

Seluruh tabel domain pada skema `booking_perpus` tidak menggunakan `auto_increment` integer maupun UUID 36 karakter yang terlalu panjang, melainkan kode unik terstruktur yang dibuat otomatis oleh `App\Support\StructuredCodeGenerator` dan trait `App\Models\Concerns\HasStructuredCode`:

| Tabel | Kolom PK | Tipe Data | Format Kode | Contoh Nilai |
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

---

### 2.2 Gambar 2.4 — Entity Relationship Diagram (ERD Notasi Chen)

Diagram menggunakan **Notasi Chen** (**Persegi Panjang** = Entitas, **Belah Ketupat** = Relasi + Kardinalitas, **Oval Bergaris Bawah** = Primary Key, **Oval Biru Putus** = Foreign Key, **Oval Ungu** = Unique Key, **Oval Putih** = Atribut Biasa):

![Gambar 2.4 ERD](diagrams/gambar_2_4_erd.png)

*Gambar 2.4 Entity Relationship Diagram (ERD) Notasi Chen Basis Data `booking_perpus` Terstruktur & Ternormalisasi.*

---

### 2.3 Tabel 2.1 — Spesifikasi File & Struktur Tabel Database

Berikut spesifikasi file dan struktur lengkap **10 tabel inti** basis data MySQL (`booking_perpus`) hasil perombakan dan normalisasi penuh (1NF–3NF/BCNF, termasuk pemisahan atribut multi-nilai perlengkapan ruangan ke `facilities` & `room_facilities` serta penamaan ID/Foreign Key yang eksplisit):

#### 1. Spesifikasi File Users

**a. Struktur File Users:**
```text
Nama File      : Users
Akronim        : users.MYD
Tipe File      : File Master
Akses File     : Random
Panjang Record : 805 bytes
Field Key      : user_id
Software       : MySQL
```

**b. Struktur Tabel Users:**

*Tabel 2.1a Struktur Tabel Users*

| Nomor | Elemen Data | Akronim | Tipe Data | Panjang | Keterangan |
|---:|---|---|---|---:|---|
| 1 | ID Pengguna | `user_id` | Varchar | 16 | Primary Key |
| 2 | Nama Lengkap | `name` | Varchar | 100 |  |
| 3 | Email | `email` | Varchar | 120 |  |
| 4 | Google ID | `google_id` | Varchar | 64 |  |
| 5 | Nomor Identitas | `identity_number` | Varchar | 30 |  |
| 6 | Nomor HP | `phone_number` | Varchar | 20 |  |
| 7 | Foto Profil | `avatar` | Varchar | 255 |  |
| 8 | Peran Akun | `role` | Enum | - |  |
| 9 | Verifikasi Email | `email_verified_at` | Timestamp | - |  |
| 10 | Password | `password` | Varchar | 100 |  |
| 11 | Remember Token | `remember_token` | Varchar | 100 |  |
| 12 | Tanggal Dibuat | `created_at` | Timestamp | - |  |
| 13 | Tanggal Diperbarui | `updated_at` | Timestamp | - |  |

#### 2. Spesifikasi File Kategori Fasilitas

**a. Struktur File Kategori Fasilitas:**
```text
Nama File      : Kategori Fasilitas
Akronim        : facility_categories.MYD
Tipe File      : File Master
Akses File     : Random
Panjang Record : 105 bytes
Field Key      : category_code
Software       : MySQL
```

**b. Struktur Tabel Kategori Fasilitas:**

*Tabel 2.1b Struktur Tabel Kategori Fasilitas*

| Nomor | Elemen Data | Akronim | Tipe Data | Panjang | Keterangan |
|---:|---|---|---|---:|---|
| 1 | Kode Kategori | `category_code` | Varchar | 15 | Primary Key |
| 2 | Slug Kategori | `slug` | Varchar | 30 |  |
| 3 | Nama Kategori | `name` | Varchar | 60 |  |
| 4 | Deskripsi | `description` | Text | - |  |
| 5 | Tanggal Dibuat | `created_at` | Timestamp | - |  |
| 6 | Tanggal Diperbarui | `updated_at` | Timestamp | - |  |

#### 3. Spesifikasi File Fasilitas Ruangan

**a. Struktur File Fasilitas Ruangan:**
```text
Nama File      : Fasilitas Ruangan
Akronim        : rooms.MYD
Tipe File      : File Master
Akses File     : Random
Panjang Record : 400 bytes
Field Key      : room_code
Software       : MySQL
```

**b. Struktur Tabel Fasilitas Ruangan:**

*Tabel 2.1c Struktur Tabel Fasilitas Ruangan*

| Nomor | Elemen Data | Akronim | Tipe Data | Panjang | Keterangan |
|---:|---|---|---|---:|---|
| 1 | Kode Ruangan | `room_code` | Varchar | 15 | Primary Key |
| 2 | Kode Kategori | `category_code` | Varchar | 15 | Foreign Key |
| 3 | Nama Ruangan | `name` | Varchar | 80 |  |
| 4 | Lokasi Lantai | `floor` | Varchar | 30 |  |
| 5 | Kapasitas | `capacity` | Smallint | 5 |  |
| 6 | Deskripsi | `description` | Text | - |  |
| 7 | Foto Utama | `image` | Varchar | 255 |  |
| 8 | Status Fasilitas | `status` | Enum | - |  |
| 9 | Tanggal Dibuat | `created_at` | Timestamp | - |  |
| 10 | Tanggal Diperbarui | `updated_at` | Timestamp | - |  |

#### 4. Spesifikasi File Master Perlengkapan (Facilities)

**a. Struktur File Master Perlengkapan:**
```text
Nama File      : Master Perlengkapan
Akronim        : facilities.MYD
Tipe File      : File Master (Normalisasi 1NF/3NF)
Akses File     : Random
Panjang Record : 115 bytes
Field Key      : facility_code
Software       : MySQL
```

**b. Struktur Tabel Master Perlengkapan:**

*Tabel 2.1d Struktur Tabel Master Perlengkapan*

| Nomor | Elemen Data | Akronim | Tipe Data | Panjang | Keterangan |
|---:|---|---|---|---:|---|
| 1 | Kode Perlengkapan | `facility_code` | Varchar | 15 | Primary Key |
| 2 | Nama Perlengkapan | `facility_name` | Varchar | 100 | Unique |
| 3 | Tanggal Dibuat | `created_at` | Timestamp | - |  |
| 4 | Tanggal Diperbarui | `updated_at` | Timestamp | - |  |

#### 5. Spesifikasi File Relasi Perlengkapan Ruangan (Room Facilities)

**a. Struktur File Relasi Perlengkapan Ruangan:**
```text
Nama File      : Relasi Perlengkapan Ruangan
Akronim        : room_facilities.MYD
Tipe File      : File Transaksi / Relasi M:N (Normalisasi 1NF/3NF)
Akses File     : Random
Panjang Record : 50 bytes
Field Key      : room_facility_id
Software       : MySQL
```

**b. Struktur Tabel Relasi Perlengkapan Ruangan:**

*Tabel 2.1e Struktur Tabel Relasi Perlengkapan Ruangan*

| Nomor | Elemen Data | Akronim | Tipe Data | Panjang | Keterangan |
|---:|---|---|---|---:|---|
| 1 | ID Relasi Perlengkapan | `room_facility_id` | Varchar | 20 | Primary Key |
| 2 | Kode Ruangan | `room_code` | Varchar | 15 | Foreign Key |
| 3 | Kode Perlengkapan | `facility_code` | Varchar | 15 | Foreign Key |
| 4 | Tanggal Dibuat | `created_at` | Timestamp | - |  |
| 5 | Tanggal Diperbarui | `updated_at` | Timestamp | - |  |

#### 6. Spesifikasi File Reservasi (Bookings)

**a. Struktur File Reservasi (Bookings):**
```text
Nama File      : Bookings
Akronim        : bookings.MYD
Tipe File      : File Transaksi
Akses File     : Random
Panjang Record : 227 bytes
Field Key      : booking_code
Software       : MySQL
```

**b. Struktur Tabel Reservasi (Bookings):**

*Tabel 2.1f Struktur Tabel Reservasi (Bookings)*

| Nomor | Elemen Data | Akronim | Tipe Data | Panjang | Keterangan |
|---:|---|---|---|---:|---|
| 1 | Kode Booking | `booking_code` | Varchar | 25 | Primary Key |
| 2 | ID Pemohon | `user_id` | Varchar | 16 | Foreign Key |
| 3 | Kode Ruangan | `room_code` | Varchar | 15 | Foreign Key |
| 4 | Tanggal Peminjaman | `booking_date` | Date | - |  |
| 5 | Tanggal Selesai | `end_date` | Date | - |  |
| 6 | Jam Mulai | `start_time` | Time | - |  |
| 7 | Jam Selesai | `end_time` | Time | - |  |
| 8 | Jumlah Peserta | `participant_count` | Smallint | 5 |  |
| 9 | Keperluan Acara | `purpose` | Text | - |  |
| 10 | Lampiran Surat | `attachment` | Varchar | 150 |  |
| 11 | Status Reservasi | `status` | Enum | - |  |
| 12 | Catatan Admin | `admin_notes` | Text | - |  |
| 13 | ID User Verifikator | `verified_by_user_id` | Varchar | 16 | Foreign Key |
| 14 | Waktu Verifikasi | `verified_at` | Timestamp | - |  |
| 15 | Tanggal Dibuat | `created_at` | Timestamp | - |  |
| 16 | Tanggal Diperbarui | `updated_at` | Timestamp | - |  |

#### 7. Spesifikasi File Log Status Reservasi

**a. Struktur File Log Status Reservasi:**
```text
Nama File      : Log Status Reservasi
Akronim        : booking_status_logs.MYD
Tipe File      : File Log / Transaksi
Akses File     : Random
Panjang Record : 561 bytes
Field Key      : status_log_id
Software       : MySQL
```

**b. Struktur Tabel Log Status Reservasi:**

*Tabel 2.1g Struktur Tabel Log Status Reservasi*

| Nomor | Elemen Data | Akronim | Tipe Data | Panjang | Keterangan |
|---:|---|---|---|---:|---|
| 1 | ID Log Status | `status_log_id` | Varchar | 20 | Primary Key |
| 2 | Kode Booking | `booking_code` | Varchar | 25 | Foreign Key |
| 3 | ID User Pelaku Aksi | `actor_user_id` | Varchar | 16 | Foreign Key |
| 4 | Status Sebelumnya | `previous_status` | Enum | - |  |
| 5 | Status Terbaru | `new_status` | Enum | - |  |
| 6 | Catatan Perubahan | `notes` | Varchar | 500 |  |
| 7 | Tanggal Dibuat | `created_at` | Timestamp | - |  |

#### 8. Spesifikasi File Percakapan Chat

**a. Struktur File Percakapan Chat:**
```text
Nama File      : Chat Conversations
Akronim        : chat_conversations.MYD
Tipe File      : File Transaksi
Akses File     : Random
Panjang Record : 32 bytes
Field Key      : conversation_id
Software       : MySQL
```

**b. Struktur Tabel Percakapan Chat:**

*Tabel 2.1h Struktur Tabel Percakapan Chat*

| Nomor | Elemen Data | Akronim | Tipe Data | Panjang | Keterangan |
|---:|---|---|---|---:|---|
| 1 | ID Percakapan | `conversation_id` | Varchar | 16 | Primary Key |
| 2 | ID Pelanggan | `user_id` | Varchar | 16 | Foreign Key |
| 3 | Status Sesi | `status` | Enum | - |  |
| 4 | Waktu Pesan Terakhir | `last_message_at` | Timestamp | - |  |
| 5 | Tanggal Dibuat | `created_at` | Timestamp | - |  |
| 6 | Tanggal Diperbarui | `updated_at` | Timestamp | - |  |

#### 9. Spesifikasi File Pesan Chat

**a. Struktur File Pesan Chat:**
```text
Nama File      : Chat Messages
Akronim        : chat_messages.MYD
Tipe File      : File Transaksi
Akses File     : Random
Panjang Record : 53 bytes
Field Key      : message_id
Software       : MySQL
```

**b. Struktur Tabel Pesan Chat:**

*Tabel 2.1i Struktur Tabel Pesan Chat*

| Nomor | Elemen Data | Akronim | Tipe Data | Panjang | Keterangan |
|---:|---|---|---|---:|---|
| 1 | ID Pesan | `message_id` | Varchar | 20 | Primary Key |
| 2 | ID Percakapan | `conversation_id` | Varchar | 16 | Foreign Key |
| 3 | ID User Pengirim | `sender_user_id` | Varchar | 16 | Foreign Key |
| 4 | Isi Pesan | `message` | Text | - |  |
| 5 | Status Dibaca | `is_read` | Tinyint | 1 |  |
| 6 | Tanggal Dibuat | `created_at` | Timestamp | - |  |
| 7 | Tanggal Diperbarui | `updated_at` | Timestamp | - |  |

#### 10. Spesifikasi File Token Reset Password

**a. Struktur File Token Reset Password:**
```text
Nama File      : Password Reset Tokens
Akronim        : password_reset_tokens.MYD
Tipe File      : File Keamanan / Token
Akses File     : Random
Panjang Record : 220 bytes
Field Key      : email
Software       : MySQL
```

**b. Struktur Tabel Token Reset Password:**

*Tabel 2.1j Struktur Tabel Token Reset Password*

| Nomor | Elemen Data | Akronim | Tipe Data | Panjang | Keterangan |
|---:|---|---|---|---:|---|
| 1 | Email Akun | `email` | Varchar | 120 | Primary Key & Foreign Key |
| 2 | Hash Token / OTP | `token` | Varchar | 100 |  |
| 3 | Tanggal Dibuat | `created_at` | Timestamp | - |  |

*(Catatan: Selain 10 tabel inti di atas, sistem juga menyimpan 3 tabel utilitas bawaan Laravel yaitu `personal_access_tokens`, `failed_jobs`, dan `migrations`.)*

---

## 3. Hak Akses Pengguna

### 3.1 Tabel 2.2 — Matriks Hak Akses Pengguna (*Role-Based Access Control*)

Pengaturan otorisasi sistem diimplementasikan menggunakan middleware `auth`, middleware `admin` (`App\Http\Middleware\EnsureAdmin`), metode `User::isAdmin()`, `User::isSuperAdmin()`, `User::isCustomer()`, serta pengecekan `AdminController::checkSuperAdmin()`.

| No | Modul / Fitur & Endpoint | Tamu / Publik | Pelanggan (`customer` / `user`) | Admin / Petugas (`admin` / `petugas`) | Super Admin (`super_admin`) | Keterangan Kontrol Akses |
|---|---|---|---|---|---|---|
| 1 | Halaman Utama & Katalog Fasilitas (`GET /beranda`) | Ya | Ya | Ya | Ya | Terbuka untuk publik |
| 2 | Cek Slot Jadwal & Ketersediaan Real-Time (`GET /api/room-slots`) | Ya | Ya | Ya | Ya | Terbuka untuk publik |
| 3 | Pengajuan Reservasi Fasilitas (`POST /booking`) | Tidak | Ya | Ya | Ya | Wajib login (middleware `auth`); Tamu diarahkan ke `/pelanggan/login`; otomatis menerbitkan `BKG-YYYYMMDD-XXX` & log awal |
| 4 | Cek Status, Riwayat & Cetak Bukti Resmi (`/cek-booking`, `/riwayat`, `/booking/cetak/{code}`) | Ya | Ya | Ya | Ya | Pelacakan berbasis kode booking, email, HP, atau NIM/NIP |
| 5 | Jendela Notifikasi Persetujuan (`/api/customer-notifications`) | Terbatas* | Ya | Tidak | Tidak | *Tamu via kode pada `localStorage`; pelanggan via akun login |
| 6 | Registrasi, Login Pelanggan & Google OAuth (`/pelanggan/daftar`, `/pelanggan/login`, `/auth/google`) | Ya | Ya | Dialihkan | Dialihkan | Akun staf diarahkan ke `/admin/dashboard` |
| 7 | Lupa & Reset Kata Sandi via OTP Email (`/lupa-password`, `/verifikasi-otp`) | Ya | Ya | Ya | Ya | Verifikasi OTP 6-digit (berlaku 10 menit) |
| 8 | Portal Pelanggan & Edit Profil + OTP Ganti Sandi (`/pelanggan`, `/pelanggan/profil`) | Tidak | Ya | Dialihkan | Dialihkan | Dilindungi `auth`; Admin dialihkan ke panel admin |
| 9 | Live Chat Pelanggan (`/chat/conversation`, `/chat/send`) | Tidak | Ya | Tidak* | Tidak* | Dilindungi `auth`; *Admin membalas melalui inbox panel admin |
| 10 | Login Panel Pegawai (`/admin/login`, `POST /login/email`) | Tidak | Ditolak | Ya | Ya | Wajib akun berstatus `isAdmin()` & verifikasi Google reCAPTCHA |
| 11 | Dashboard Pegawai & KPI Operasional (`GET /admin/dashboard`) | Tidak | Tidak | Ya | Ya | Dilindungi middleware `auth` & `admin` (`EnsureAdmin`) |
| 12 | Kelola & Verifikasi Reservasi: Setujui, Tolak, Selesai, Batal (`/admin/bookings`, `POST /admin/bookings/{booking_code}/status`) | Tidak | Tidak | Ya | Ya | Mencatat `verified_by_user_id`, `verified_at`, & `booking_status_logs` |
| 13 | Inbox, Mulai Chat & Balas Chat Pelanggan (`/admin/chats`, `POST /admin/chats/{id}/reply`) | Tidak | Tidak | Ya | Ya | Dilindungi middleware `auth` & `admin` |
| 14 | Laporan Rekapitulasi & Cetak PDF (`/admin/reports`, `/admin/reports/print`) | Tidak | Tidak | Ya | Ya | Filter harian, mingguan, bulanan, tahunan, dan kustom |
| 15 | Pemantauan Katalog & Okupansi Fasilitas (`/admin/rooms`) | Tidak | Tidak | Ya | Ya | Dilindungi middleware `auth` & `admin` |
| 16 | Kelola Anggota Admin & Hak Akses RBAC (`/admin/users` — Lihat, Tambah, Edit Role/Sandi, Hapus) | Tidak | Tidak | Tidak | Ya | **Eksklusif Super Admin** (`checkSuperAdmin()`); proteksi anti-hapus diri sendiri & Super Admin terakhir |

---

## 4. Antarmuka (*User Interface*)

### 4.1 Gambar 2.5 — Halaman Utama

![Gambar 2.5 Halaman Utama](screenshots/gambar_2_5_halaman_utama.png)

*Gambar 2.5 Antarmuka Halaman Utama Sistem Informasi Reservasi Fasilitas (`/beranda`).*

### 4.2 Gambar 2.6 — Formulir Reservasi

![Gambar 2.6 Formulir Reservasi](screenshots/gambar_2_6_formulir_reservasi.png)

*Gambar 2.6 Antarmuka Modal Formulir Reservasi Fasilitas (diakses setelah login sebagai Pelanggan Terdaftar).*

### 4.3 Gambar 2.7 — Dashboard Admin

![Gambar 2.7 Dashboard Admin](screenshots/gambar_2_7_dashboard_admin.png)

*Gambar 2.7 Antarmuka Dashboard Admin (`ADM-0001`).*

### 4.4 Gambar 2.8 — Dashboard Super Admin

![Gambar 2.8 Dashboard Super Admin](screenshots/gambar_2_8_dashboard_super_admin.png)

*Gambar 2.8 Antarmuka Dashboard Super Admin (`SAD-0001`).*

![Gambar 2.8b Halaman Kelola Anggota Admin Khusus Super Admin](screenshots/gambar_2_8b_kelola_admin_super_admin.png)

*Gambar 2.8b Antarmuka Halaman Manajemen Anggota Admin & Peran Khusus Super Admin (`/admin/users`).*
