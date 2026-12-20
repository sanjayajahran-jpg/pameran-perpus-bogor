# BUKU PANDUAN PENGOPERASIAN & DOKUMENTASI SISTEM (MANUAL BOOK)
## Sistem Informasi Pelayanan dan Reservasi Fasilitas Gedung Berbasis Web
### Perpustakaan dan Galeri Kota Bogor — Dinas Kearsipan dan Perpustakaan Kota Bogor
**Mata Kuliah:** Proyek Sistem Informasi (Kode MK: 0691), Semester 5  
**Program Studi Sistem Informasi, Fakultas Teknik dan Informatika, Universitas Bina Sarana Informatika (UBSI)**

---

### Identitas Dokumen & Proyek
* **Judul Proyek:** Sistem Informasi Pelayanan & Reservasi Fasilitas Gedung Perpustakaan dan Galeri Kota Bogor Berbasis Web
* **Jenis Dokumen:** Buku Panduan Pengoperasian (*User Manual*) Selaras Makalah *Capstone Project* (`MAKALAH_PROYEK_SISTEM_INFORMASI.md`)
* **Versi Dokumen:** 4.0 (Edisi Proyek Sistem Informasi 0691)
* **Dosen Pembimbing:** Fuad Nur Hasan
* **Tim Penyusun:** Adam Bayu Saputra (19232307), Azriel Fikri Saputra (19230873), Muhammad Alif Riswandi (19240451), Muhammad Nabil Indrawan (19240440), Muhammad Zahran Sanjaya (19240482)
* **Tanggal Pemutakhiran:** Desember 2026
* **Mitra Studi Kasus:** Dinas Kearsipan dan Perpustakaan Kota Bogor
* **Alamat Fasilitas:** Jl. Kapten Muslihat No. 21, Kel. Pabaton, Kec. Bogor Tengah, Kota Bogor, Jawa Barat 16121
* **Teknologi Utama:** PHP 8.3.11 (lokal), Framework Laravel 10.x, Basis Data MySQL 8.0 (acuan `booking_perpus`, 10 Tabel 1NF-3NF/BCNF; snapshot workspace `db_booking_ruangan_perpus`, 8 migrasi UUID), CSS3, Google OAuth 2.0 (Socialite), Google reCAPTCHA, PHPUnit (`79 Tests / 330 Assertions` acuan; `64 Tests / 211 Assertions` workspace)

---

## DAFTAR ISI

1. **[BAGIAN I: LANDASAN PENGEMBANGAN SISTEM (PENDAHULUAN)](#bagian-i-landasan-pengembangan-sistem-pendahuluan)**
   * 1.1 Latar Belakang Masalah
   * 1.2 Identifikasi & Rumusan Masalah
   * 1.3 Maksud dan Tujuan Pengembangan
   * 1.4 Batasan Masalah, Kebijakan Layanan & Lingkup Web
   * 1.5 Metodologi Pengembangan (*Waterfall Model*) & Analisis Kebutuhan
2. **[BAGIAN II: ARSITEKTUR & SKEMA BASIS DATA TERNORMALISASI (1NF–3NF/BCNF)](#bagian-ii-arsitektur--skema-basis-data-ternormalisasi-1nf3nfbcnf)**
   * 2.1 Arsitektur Aplikasi Web Laravel (MVC + Service Layer)
   * 2.2 Struktur Data & 10 Tabel Inti Basis Data (`booking_perpus`) dengan ID Eksplisit
   * 2.3 Matriks Hak Akses Pengguna (*Role-Based Access Control / RBAC*)
   * 2.4 Kebijakan Hari & Jam Operasional per Ruangan (`BookingScheduleService`)
3. **[BAGIAN III: PANDUAN PENGOPERASIAN PENGGUNA (TAMU & PELANGGAN)](#bagian-iii-panduan-pengoperasian-pengguna-tamu--pelanggan)**
   * 3.1 Menjelajahi Beranda (`/beranda`) & Katalog 4 Fasilitas
   * 3.2 Memantau Ketersediaan Jadwal & Slot Jam Real-Time (`#jadwal` / `/api/room-slots`)
   * 3.3 Registrasi Akun (`/pelanggan/daftar`), Login Email & Google OAuth (`/pelanggan/login`), serta Lupa Sandi OTP (`/lupa-password`)
   * 3.4 Langkah Pengajuan Reservasi via Formulir Modal (`POST /booking`)
   * 3.5 Portal Pelanggan (`/pelanggan`), Edit Profil + OTP Ganti Sandi, & Live Chat Pelanggan
   * 3.6 Cek Status (`/cek-booking`), Riwayat Pemesanan (`/riwayat`), Notifikasi, & Cetak Surat Bukti Resmi (`/booking/cetak/{code}`)
4. **[BAGIAN IV: PANDUAN PENGOPERASIAN PEGAWAI (ADMIN, PETUGAS & SUPER ADMIN)](#bagian-iv-panduan-pengoperasian-pegawai-admin-petugas--super-admin)**
   * 4.1 Login Panel Pegawai (`/admin/login`) & Dashboard KPI Operasional (`/admin/dashboard`)
   * 4.2 Kelola & Verifikasi Permohonan Reservasi (`/admin/bookings`)
   * 4.3 Layanan Live Chat Pelanggan & Memulai Percakapan Baru (`/admin/chats`)
   * 4.4 Pemantauan Katalog & Okupansi Fasilitas (`/admin/rooms`) serta Laporan Rekapitulasi & Cetak PDF (`/admin/reports`)
   * 4.5 Manajemen Anggota Admin & Pengaturan Hak Akses RBAC — Khusus Super Admin (`/admin/users`)
5. **[BAGIAN V: VERIFIKASI PENGUJIAN, TROUBLESHOOTING & FAQ](#bagian-v-verifikasi-pengujian-troubleshooting--faq)**
   * 5.1 Hasil Pengujian Otomatis PHPUnit (`79 Tests / 330 Assertions Lulus`)
   * 5.2 Panduan Penanganan Kendala Teknis (*Troubleshooting SOP*)
   * 5.3 Pertanyaan yang Sering Diajukan (*FAQ*)
   * 5.4 Kontak Pengelola & Layanan Helpdesk

---

## BAGIAN I: LANDASAN PENGEMBANGAN SISTEM (PENDAHULUAN)

### 1.1 Latar Belakang Masalah
Gedung Perpustakaan dan Galeri Kota Bogor yang beralamat di Jl. Kapten Muslihat No. 21 merupakan pusat literasi dan layanan fasilitas publik di bawah naungan Dinas Kearsipan dan Perpustakaan Kota Bogor. Selain layanan koleksi baca dan galeri, gedung ini memiliki 4 fasilitas ruang dan selasar kegiatan yang dapat dimanfaatkan oleh masyarakat, komunitas literasi, lembaga pendidikan, dan instansi.

Sebelum adanya sistem informasi berbasis web, prosedur peminjaman menghadapi kendala utama:
1. **Proses Pengajuan Manual & Berkas Fisik:** Pemohon harus datang langsung ke kantor dinas atau mengirim pesan WhatsApp tidak terstruktur tanpa format data seragam.
2. **Pengecekan Jadwal Konvensional:** Petugas mengecek buku agenda/spreadsheet internal secara manual sehingga masyarakat tidak dapat memantau jam kosong secara mandiri.
3. **Risiko Jadwal Bentrok (*Double Booking*):** Tanpa validasi terpusat antara pengajuan baru dan jadwal yang sudah disetujui, jadwal pada ruangan dan jam yang sama rawan bertabrakan.
4. **Minimnya Transparansi Status & Jejak Audit:** Pemohon sulit melacak apakah pengajuan masih `menunggu`, sudah `disetujui`, atau `ditolak`, serta riwayat verifikator belum terekam otomatis.
5. **Rekapitulasi Laporan Memakan Waktu:** Penyusunan laporan bulanan dan tahunan harus merekap arsip secara manual.

### 1.2 Identifikasi & Rumusan Masalah
1. Bagaimana menyajikan informasi 4 fasilitas dan ketersediaan slot jam secara *real-time* sekaligus mencegah jadwal bentrok otomatis sesuai aturan hari/jam operasional?
2. Bagaimana menyediakan proses pendaftaran, login aman (Email/Password, Google OAuth 2.0, reCAPTCHA, OTP Reset Password), pengajuan reservasi, dan pelacakan status berbasis web?
3. Bagaimana menerapkan pembagian hak akses berbasis peran (*RBAC*: Tamu, Pelanggan, Admin/Petugas, dan Super Admin) beserta pencatatan log status verifikasi dan Live Chat dua arah?
4. Bagaimana merancang skema basis data MySQL yang ternormalisasi penuh (1NF–3NF/BCNF) dengan penamaan ID yang eksplisit dan teruji otomatis melalui PHPUnit?

### 1.3 Maksud dan Tujuan Pengembangan
* **Maksud:** Menghadirkan aplikasi web pelayanan peminjaman ruangan Gedung Perpustakaan dan Galeri Kota Bogor yang terintegrasi dari hulu ke hilir.
* **Tujuan:**
  1. Memberikan akses informasi katalog fasilitas dan slot ketersediaan secara terbuka 24/7.
  2. Mewajibkan autentikasi pemohon sebelum pengajuan agar identitas peminjam dan komunikasi konsultasi tervalidasi.
  3. Menegakkan aturan jadwal perpustakaan secara terpusat melalui `BookingScheduleService`.
  4. Menyediakan panel kerja Admin untuk verifikasi anti-bentrok, layanan Live Chat, pemantauan ruangan, dan cetak laporan PDF dinas.
  5. Memberikan hak kendali eksklusif kepada Super Admin untuk pengelolaan akun staf dan peran RBAC.

### 1.4 Batasan Masalah, Kebijakan Layanan & Lingkup Web
Ketentuan operasional yang diterapkan di dalam aplikasi web meliputi:
1. **Empat Fasilitas Resmi:**
   * **Auditorium (`AUD-01`)** — Lantai 2, kategori Ruangan Pertemuan (`KAT-RNG`), kapasitas `72` orang.
   * **Ruang Multimedia (`RMM-01`)** — Lantai 2, kategori Ruangan Pertemuan (`KAT-RNG`), kapasitas `30` orang.
   * **Ruang Rapat (`RRP-01`)** — Lantai 1, kategori Ruangan Pertemuan (`KAT-RNG`), kapasitas `16` orang.
   * **Lobi Luar (`LOB-01`)** — Lantai 1, kategori Area Terbuka / Event (`KAT-OUT`), kapasitas `50` orang.
   *(Catatan: Fasilitas non-ruangan seperti videotron luar gedung tidak dimasukkan ke dalam ruang lingkup modul reservasi web).*
2. **Aturan Hari Layanan & Jam Operasional:**
   * **Jam Layanan:** `08:00 – 15:00 WIB`.
   * **Jeda Istirahat:** `12:00 – 13:00 WIB` (mode *Pilih Jam Sendiri* dilarang melintasi jam istirahat; mode *Satu Hari Penuh* otomatis mencakup `08:00 – 15:00 WIB`).
   * **Hari Jumat:** Libur layanan (ditutup untuk seluruh 4 fasilitas).
   * **Sabtu & Minggu:** `RMM-01` (Ruang Multimedia) dan `RRP-01` (Ruang Rapat) **tutup**; sedangkan `AUD-01` (Auditorium) dan `LOB-01` (Lobi Luar) tetap **buka** hingga pukul `15:00 WIB`.
3. **Rentang Tanggal & Lampiran Berkas:**
   * Tanggal pengajuan mulai **hari ini atau tanggal mendatang** (`after_or_equal:today`).
   * Unggah surat pengantar/proposal bersifat **opsional** (`nullable`), mendukung format **JPG, PNG, atau PDF** dengan ukuran maksimal **10 MB**.
4. **Biaya Layanan:** Seluruh fasilitas dipinjamkan **gratis (Rp 0)** untuk kegiatan literasi, pendidikan, sosial masyarakat, dan instansi.

### 1.5 Metodologi Pengembangan (*Waterfall Model*) & Analisis Kebutuhan
Selaras dengan **Bab II Makalah Proyek Sistem Informasi (Subbab 2.1 dan 2.2)**, aplikasi dikembangkan menggunakan model **Waterfall** melalui enam tahap: **Analisis Kebutuhan**, **Desain Sistem & Basis Data (1NF-3NF/BCNF)**, **Implementasi Laravel 10 & MySQL**, **Pengujian Otomatis PHPUnit dengan pendekatan 4 tahap STLC (`0691-P09` & `P10`)**, **Evaluasi dan Revisi**, serta **Dokumentasi**.

> **Catatan Keselarasan Lingkungan Lokal:** Seluruh diagram dan skema 10 tabel pada dokumen ini mengacu pada basis data `booking_perpus` (`SAD-0001`, `ADM-0001`, `USR-0001`, `BKG-YYYYMMDD-001`, 79 test / 330 assertions). Pada workspace kerja `Booking Ruangan Perpus (2)`, file `.env` terhubung ke `db_booking_ruangan_perpus` (telah dimigrasi dan di-*seed* dengan 8 migrasi UUID, 5 akun, 4 ruangan, dan lulus 64 test / 211 assertions PHPUnit). Status aplikasi secara keseluruhan masih tahap pengembangan lokal (*pre-deployment*).

* **Kebutuhan Fungsional Utama:** Katalog & modal detail ruangan, API slot jadwal real-time (`/api/room-slots`), autentikasi terpisah Pelanggan vs Pegawai, Google OAuth 2.0, OTP Email 6-digit (lupa sandi & ubah sandi profil), formulir modal reservasi anti-bentrok, cek status & riwayat (+ `localStorage`), jendela notifikasi persetujuan, cetak Surat Bukti Resmi (`/booking/cetak/{code}`), Live Chat dua arah, dashboard KPI, laporan PDF periodik, dan CRUD anggota khusus Super Admin.
* **Kebutuhan Non-Fungsional:** Hash password *Bcrypt*, proteksi CSRF, Google reCAPTCHA v2, middleware autentikasi & peran (`EnsureAdmin`), primary key terstruktur non-auto-increment, dan antarmuka responsif di desktop maupun ponsel.

---

## BAGIAN II: ARSITEKTUR & SKEMA BASIS DATA TERNORMALISASI (1NF–3NF/BCNF)

### 2.1 Arsitektur Aplikasi Web Laravel (MVC + Service Layer)
Aplikasi menggunakan arsitektur **Model-View-Controller (MVC)** dengan tambahan lapisan *Service* dan *Support*:
* **Routes & Middleware (`routes/web.php`):** Mengarahkan permintaan publik, autentikasi pelanggan (`auth`), dan panel pegawai (`auth` + `admin` / `EnsureAdmin`).
* **Controllers (`app/Http/Controllers/`):** `BookingController`, `AdminController`, `CustomerController`, `ChatController`, `Auth\GoogleController`, `Auth\PasswordResetController`.
* **Services & Support:** `BookingScheduleService` (pusat aturan jam, Jumat libur, akhir pekan, dan deteksi tumpang tindih), `StructuredCodeGenerator` + trait `HasStructuredCode` (penerbit kode PK unik otomatis), serta rule `Recaptcha`.
* **Models (`app/Models/`):** `User`, `FacilityCategory`, `Room`, `Facility`, `RoomFacility`, `Booking`, `BookingStatusLog`, `ChatConversation`, `ChatMessage`.
* **Views (`resources/views/`):** Blade templates dengan CSS teroptimasi untuk portal publik, portal pelanggan, panel admin, dan dokumen siap cetak (`print-proof`, `reports/print`).

### 2.2 Struktur Data & 10 Tabel Inti Basis Data (`booking_perpus`) dengan ID Eksplisit
Seluruh **10 tabel inti** di MySQL `booking_perpus` telah memenuhi **Normalisasi 1NF, 2NF, 3NF, dan BCNF** (atribut multi-nilai perlengkapan ruangan dipisah ke `facilities` & `room_facilities`, riwayat log dipisah ke `booking_status_logs`, dan seluruh Primary Key serta Foreign Key memakai penamaan eksplisit tanpa kolom `id` generik):

![Gambar 2.4 ERD Notasi Chen Basis Data booking_perpus](diagrams/gambar_2_4_erd.png)

| No | Tabel | Primary Key & Format Kode | Foreign Keys | Deskripsi & Status Normalisasi |
|---:|---|---|---|---|
| 1 | `users` | `user_id` (`SAD-*`, `ADM-*`, `USR-*`) | — | Data pemohon & staf (`role`, `google_id`, `identity_number`, `phone_number`, `avatar`) |
| 2 | `facility_categories` | `category_code` (`KAT-RNG`, `KAT-OUT`) | — | Master kategori fasilitas (`slug`, `name`, `description`) — 3NF |
| 3 | `rooms` | `room_code` (`AUD-01`, `RMM-01`, `RRP-01`, `LOB-01`) | `category_code` → `facility_categories.category_code` | Master 4 ruangan & kapasitas (atribut atomik 1NF–3NF) |
| 4 | `facilities` | `facility_code` (`FSL-001`, ...) | — | Master item perlengkapan ruangan (`facility_name` unique) — 1NF/3NF |
| 5 | `room_facilities` | `room_facility_id` (`RFS-0001`, ...) | `room_code`, `facility_code` | Tabel relasi M:N antara `rooms` dan `facilities` (`UNIQUE(room_code, facility_code)`) |
| 6 | `bookings` | `booking_code` (`BKG-YYYYMMDD-XXX`) | `user_id`, `room_code`, **`verified_by_user_id`** → `users.user_id` | Transaksi reservasi (`status`: `menunggu`, `disetujui`, `ditolak`, `selesai`, `dibatalkan`) |
| 7 | `booking_status_logs` | **`status_log_id`** (`LOG-YYYYMMDD-XXXX`) | `booking_code`, **`actor_user_id`** → `users.user_id` | Jejak audit perubahan status & pelaku aksi — 3NF |
| 8 | `chat_conversations` | `conversation_id` (`CHT-0001`, ...) | `user_id` → `users.user_id` | Sesi Live Chat pelanggan (`status`, `last_message_at`) |
| 9 | `chat_messages` | `message_id` (`MSG-00001`, ...) | `conversation_id`, **`sender_user_id`** → `users.user_id` | Isi pesan obrolan & penanda `is_read` |
| 10 | `password_reset_tokens` | `email` | `email` → `users.email` (CASCADE) | Hash kode OTP 6-digit reset password (berlaku 10 menit) |

*(Catatan: Selain 10 tabel inti di atas, terdapat 3 tabel utilitas bawaan Laravel yaitu `migrations`, `failed_jobs`, dan `personal_access_tokens`.)*

### 2.3 Matriks Hak Akses Pengguna (*Role-Based Access Control / RBAC*)
| Fitur / Endpoint | Tamu | Pelanggan (`customer`/`user`) | Admin / Petugas (`admin`/`petugas`) | Super Admin (`super_admin`) |
|---|---|---|---|---|
| Beranda, Katalog & Cek Slot (`/beranda`, `/api/room-slots`) | Ya | Ya | Ya | Ya |
| Cek Status, Riwayat & Cetak Bukti (`/cek-booking`, `/riwayat`, `/booking/cetak/{code}`) | Ya | Ya | Ya | Ya |
| Registrasi, Login Pelanggan, Google OAuth & Reset OTP | Ya | Ya | Dialihkan | Dialihkan |
| Ajukan Reservasi (`POST /booking`), Portal Profil & Live Chat | Tidak (Wajib Login) | Ya | Dialihkan / Via Inbox | Dialihkan / Via Inbox |
| Panel Admin: Dashboard, Verifikasi Booking, Chat, Laporan & Ruangan | Tidak | Ditolak | Ya | Ya |
| Kelola Anggota Admin & Pengaturan Role (`/admin/users`) | Tidak | Tidak | Tidak | **Ya (Eksklusif)** |

### 2.4 Kebijakan Hari & Jam Operasional per Ruangan (`BookingScheduleService`)
| Kode | Ruangan | Senin – Kamis | Jumat | Sabtu – Minggu | Jeda Istirahat (Custom) |
|---|---|---|---|---|---|
| `AUD-01` | Auditorium (72 org) | 08:00 – 15:00 WIB | Libur | 08:00 – 15:00 WIB | 12:00 – 13:00 WIB |
| `LOB-01` | Lobi Luar (50 org) | 08:00 – 15:00 WIB | Libur | 08:00 – 15:00 WIB | 12:00 – 13:00 WIB |
| `RMM-01` | Ruang Multimedia (30 org) | 08:00 – 15:00 WIB | Libur | Tutup Akhir Pekan | 12:00 – 13:00 WIB |
| `RRP-01` | Ruang Rapat (16 org) | 08:00 – 15:00 WIB | Libur | Tutup Akhir Pekan | 12:00 – 13:00 WIB |

---

## BAGIAN III: PANDUAN PENGOPERASIAN PENGGUNA (TAMU & PELANGGAN)

### 3.1 Menjelajahi Beranda (`/beranda`) & Katalog 4 Fasilitas
1. Akses halaman utama web (`/beranda` atau `/`).
2. Bilah navigasi atas menyediakan menu **Beranda**, **Fasilitas**, **Jadwal & Slot**, **Panduan**, serta tombol utilitas **Riwayat**, **Notifikasi**, **Cek Status**, **Ajukan Booking**, dan **Masuk / Login**.
3. Pada bagian katalog **Pilihan Ruangan Kami**, tersedia 4 kartu fasilitas (`AUD-01`, `RMM-01`, `RRP-01`, `LOB-01`) lengkap dengan galeri foto, lantai, kapasitas, dan ringkasan perlengkapan.
4. Klik **Lihat Detail** pada kartu ruangan untuk membuka modal spesifikasi perlengkapan lengkap dan ketentuan peminjaman.

### 3.2 Memantau Ketersediaan Jadwal & Slot Jam Real-Time (`#jadwal` / `/api/room-slots`)
1. Klik menu **Jadwal & Slot** atau tombol **Cek Jam & Hari Kosong**.
2. Pilih tab ruangan (`AUD-01`, `RMM-01`, `RRP-01`, atau `LOB-01`) dan pilih tanggal pada ringkasan 7 hari atau pemilih tanggal.
3. Sistem memuat status setiap blok jam (`08:00–15:00 WIB`) secara *real-time*:
   * **Hijau (`Kosong`):** Slot jam tersedia untuk dipesan.
   * **Kuning (`Menunggu`):** Terdapat pengajuan yang masih dalam tahap verifikasi petugas.
   * **Merah (`Penuh / Disetujui`):** Slot jam telah disetujui untuk kegiatan lain (ditandai kode `BKG-*`).
   * **Abu-abu (`Istirahat / Libur`):** Jam istirahat `12:00–13:00 WIB`, hari Jumat libur, atau akhir pekan untuk `RMM-01`/`RRP-01`.

### 3.3 Registrasi Akun, Login Google OAuth & Lupa Kata Sandi OTP
Pengajuan reservasi dan Live Chat mewajibkan akun terdaftar agar identitas penanggung jawab acara sah dan terhubung:
* **Registrasi Mandiri (`/pelanggan/daftar`):** Isi Nama Lengkap, Email aktif, NIM/NIP/No. Identitas (opsional saat daftar, wajib saat ajukan reservasi), No. WhatsApp/HP, dan Kata Sandi (minimal 6 karakter + konfirmasi). Sistem menerbitkan akun pelanggan berkode `USR-XXXX`.
* **Login Pelanggan (`/pelanggan/login`):**
  * **Login Email & Kata Sandi:** Masukkan email, sandi, dan centang verifikasi **Google reCAPTCHA** bila aktif, lalu klik **Masuk**.
  * **Masuk dengan Google (OAuth 2.0):** Klik tombol Google untuk autentikasi otomatis melalui Socialite.
* **Lupa & Reset Kata Sandi via OTP (`/lupa-password`):**
  1. Masukkan email terdaftar (dan opsional NIK/NIM), lalu sistem mengirim **6 digit kode OTP** ke email (masa berlaku **10 menit**).
  2. Masukkan kode OTP pada `/verifikasi-otp` (tersedia tombol *Kirim Ulang OTP* pada `/kirim-ulang-otp`), lalu tetapkan kata sandi baru pada `/reset-password/{token}`.

### 3.4 Langkah Pengajuan Reservasi via Formulir Modal (`POST /booking`)
1. Pastikan Anda sudah login sebagai **Pelanggan**, lalu klik **Ajukan Booking** (di header, hero, atau kartu ruangan).
2. Data identitas pemohon (**Nama Lengkap**, **Email**, **NIM/NIP**, dan **Nomor WhatsApp/HP**) otomatis disinkronkan dari profil akun aktif.
3. Pilih **Fasilitas**, **Tanggal Peminjaman** (`today` atau setelahnya), dan mode durasi:
   * **Pilih Jam Sendiri (*Custom*):** Tentukan Jam Mulai dan Jam Selesai (`08:00–15:00 WIB`, tidak boleh melewati `12:00–13:00 WIB`).
   * **Satu Hari Penuh (*Full Day*):** Sistem otomatis mengunci jam `08:00 – 15:00 WIB` bila seluruh slot tanggal tersebut masih kosong.
4. Isi **Estimasi Jumlah Peserta**, **Keperluan / Deskripsi Kegiatan**, dan unggah **Berkas Lampiran / Surat Pengantar** jika ada (**opsional**, format `JPG`, `PNG`, atau `PDF`, maksimal **10 MB**).
5. Klik kirim pengajuan. Sistem memvalidasi bentrok jadwal di database, menerbitkan **Kode Booking (`BKG-YYYYMMDD-XXX`)** berstatus `menunggu`, serta merekam log awal pada `booking_status_logs`.

### 3.5 Portal Pelanggan (`/pelanggan`), Edit Profil OTP & Live Chat
* **Dashboard Pelanggan (`/pelanggan`):** Menampilkan statistik ringkas pengajuan pribadi (`Total`, `Menunggu`, `Disetujui`, `Ditolak`, `Selesai`) serta tabel riwayat booking milik pengguna.
* **Edit Profil & Ganti Sandi Aman (`/pelanggan/profil`):** Klik **Edit Profil** untuk memperbarui nama, NIM/NIP, HP, email (untuk akun non-Google), atau unggah foto profil (JPG/PNG/WEBP/GIF maks. **10 MB**). Jika ingin mengganti kata sandi, klik **Kirim OTP Verifikasi** (`/pelanggan/profil/kirim-otp`) lalu masukkan 6 digit OTP sebelum menyimpan.
* **Live Chat Pelanggan:** Klik ikon gelembung chat biru di sudut kanan bawah layar untuk membuka jendela obrolan dengan petugas perpustakaan (`/chat/conversation` & `/chat/send`). Status pesan terbaca diperbarui otomatis.

### 3.6 Cek Status (`/cek-booking`), Riwayat (`/riwayat`), Notifikasi & Cetak Surat Bukti Resmi
* **Cek Status (`#` modal header / `/cek-booking?code=BKG-...`):** Masukkan Kode Booking (`BKG-YYYYMMDD-XXX`) untuk melihat status verifikasi, catatan admin, dan jadwal acara.
* **Halaman Riwayat (`/riwayat`):** Cari pengajuan berdasarkan Kode Booking, Email, Nomor HP, NIM/NIP, atau Nama; halaman ini juga menyinkronkan kode booking tersimpan pada `localStorage` browser.
* **Jendela Notifikasi Persetujuan:** Klik tombol **Notifikasi** di header untuk memantau pembaruan status (`menunggu`, `disetujui`, `ditolak`, `selesai`).
* **Cetak Surat Bukti Resmi (`/booking/cetak/{code}`):** Klik **Cetak Bukti** untuk membuka dokumen surat bukti reservasi resmi Perpustakaan dan Galeri Kota Bogor siap cetak / Simpan ke PDF dari browser.

---

## BAGIAN IV: PANDUAN PENGOPERASIAN PEGAWAI (ADMIN, PETUGAS & SUPER ADMIN)

### 4.1 Login Panel Pegawai (`/admin/login`) & Dashboard KPI (`/admin/dashboard`)
1. Pegawai (`admin`, `petugas`, atau `super_admin`) masuk melalui rute terpisah **`/admin/login`** (pelanggan biasa ditolak di halaman ini).
2. Masukkan email kedinasan/staf, kata sandi, dan verifikasi **Google reCAPTCHA**, lalu klik masuk.
3. **Dashboard Pegawai (`/admin/dashboard`)** menyajikan:
   * Kartu **KPI Utama:** Total Reservasi, Menunggu Verifikasi, Disetujui, Selesai, serta jumlah pesan Live Chat pelanggan yang belum dibaca.
   * **Antrean Verifikasi Cepat:** Daftar 5 permohonan `menunggu` terbaru lengkap dengan tombol cepat aksi.
   * **Jadwal Hari Ini & Pratinjau Chat Terbaru:** Agenda ruangan yang aktif hari ini dan percakapan masuk terbaru.

### 4.2 Kelola & Verifikasi Permohonan Reservasi (`/admin/bookings`)
1. Buka tab **Reservasi** di navigasi atas panel admin.
2. Gunakan filter **Tab Status** (*Semua Data*, *Menunggu Verifikasi*, *Disetujui*, *Ditolak*, *Selesai*), kolom pencarian kata kunci, dropdown **Fasilitas (`AUD-01`, `RMM-01`, `RRP-01`, `LOB-01`)**, atau rentang tanggal.
3. **Tinjau Detail & Lampiran:** Periksa keperluan acara, jumlah peserta, serta tautan berkas lampiran proposal bila diunggah.
4. **Aksi Verifikasi (`POST /admin/bookings/{booking_code}/status`):**
   * **Setujui:** Sistem mengecek ulang bentrok terhadap jadwal berstatus `disetujui` lain pada ruangan dan tanggal yang sama. Jika aman, status menjadi `disetujui` dan menyimpan `verified_by_user_id`, `verified_at`, serta mencatat log ke `booking_status_logs`. Jika bentrok, sistem menolak persetujuan dan menampilkan peringatan error.
   * **Tolak:** Isi alasan penolakan pada modal `admin_notes` agar terbaca oleh pemohon di Cek Status & Notifikasi.
   * **Tandai Selesai / Batalkan:** Perbarui status menjadi `selesai` setelah kegiatan terlaksana atau `dibatalkan` bila dibatalkan; setiap transisi terekam di `booking_status_logs`.

### 4.3 Layanan Live Chat Pelanggan (`/admin/chats`)
1. Buka menu **Live Chat** (menampilkan lencana angka pesan masuk yang belum dibaca).
2. Panel kiri menampilkan daftar percakapan (`CHT-*`) dan fitur pencarian pelanggan (berdasarkan nama, email, HP, atau NIM/NIP).
3. Klik **`+ Chat Baru`** untuk mencari akun terdaftar (`/admin/chats/search-users`) dan memulai percakapan proaktif (`/admin/chats/start`).
4. Pilih percakapan untuk otomatis menandai pesan pelanggan sebagai terbaca (`is_read = true`), lalu kirim balasan pada panel kanan (`/admin/chats/{conversation_id}/reply`).

### 4.4 Katalog Fasilitas (`/admin/rooms`) & Laporan Rekapitulasi PDF (`/admin/reports`)
* **Katalog & Pemantauan Ruangan (`/admin/rooms`):** Menampilkan kartu ke-4 fasilitas, status okupansi hari ini (`Ada Jadwal Hari Ini` / `Tersedia`), daftar chip perlengkapan dari tabel ternormalisasi `facilities`, serta hitungan Total, Menunggu, dan Disetujui per ruangan dengan pintasan langsung ke filter booking ruangan tersebut.
* **Laporan & Rekapitulasi (`/admin/reports`):**
  1. Pilih filter periode: **Harian**, **Mingguan**, **Bulanan**, **Tahunan**, atau **Rentang Khusus (*Custom*)**, lalu kombinasikan dengan filter fasilitas dan status.
  2. Tinjau ringkasan statistik dan tabel agregasi per ruangan serta total penerima manfaat (peserta).
  3. Klik **Cetak Laporan Resmi (`/admin/reports/print`)** untuk menghasilkan halaman cetak standar berkop **Dinas Kearsipan dan Perpustakaan Kota Bogor** yang dapat dicetak atau disimpan menjadi PDF (`Ctrl+P` → *Save as PDF*).

### 4.5 Manajemen Anggota Admin & RBAC — Khusus Super Admin (`/admin/users`)
Menu **Kelola Admin** (`/admin/users`) dilindungi pengecekan `checkSuperAdmin()` dan hanya muncul/dapat diakses oleh peran **`super_admin`**:
1. **Cari & Filter Pengguna:** Saring akun berdasarkan nama, email, NIM/NIP, atau filter peran (`Super Admin`, `Admin`, `Pelanggan`).
2. **Tambah Anggota (`/admin/users`):** Daftarkan akun baru dengan kode PK otomatis (`SAD-*` untuk Super Admin, `ADM-*` untuk Admin, `USR-*` untuk Pelanggan).
3. **Edit Data, Peran & Kata Sandi (`/admin/users/{user_id}`):** Perbarui nama, email, NIM/NIP, HP, ubah peran, atau tetapkan kata sandi baru (opsional).
4. **Hapus Akun & Proteksi Keamanan:** Sistem secara otomatis melarang Super Admin menghapus akunnya sendiri atau menurunkan peran/menghapus **Super Admin terakhir** yang aktif di database.

---

## BAGIAN V: VERIFIKASI PENGUJIAN, TROUBLESHOOTING & FAQ

### 5.1 Hasil Pengujian Otomatis PHPUnit (Pendekatan STLC)
Selaras dengan **Bab II Subbab 2.2.4 Makalah Proyek Sistem Informasi**, pengujian mengikuti empat tahap ***Software Testing Life Cycle* (STLC)** sesuai materi `0691-P09.pdf` dan `0691-P10.pdf`: (1) perencanaan pengujian, (2) desain skenario dan kasus uji, (3) pelaksanaan pengujian PHPUnit 10, serta (4) pencatatan hasil uji dan batasan cakupannya.

* **Acuan Dokumentasi `booking_perpus` (PHP 8.1.10, bukti `diagrams/phpunit_summary.png`):**
  * **Unit Testing (`--testsuite=Unit --compact`):** **12 passed (53 assertions)** dalam `0.72s`, menguji `BookingScheduleServiceTest`, `RecaptchaRuleTest`, dan `Unit/ExampleTest`.
  * **Feature Testing (`--testsuite=Feature --compact`):** **67 passed (277 assertions)** dalam `6.67s`, menguji `AdminPanelTest`, `GoogleAuthAndChatTest`, `NewScheduleRulesAndUuidTest`, `CustomerProfileOtpTest`, dan `ExampleTest`.
  * **Total Gabungan (`php artisan test --compact`):** **79 passed (330 assertions)** (`0` gagal, `0` dilewati).
* **Verifikasi Langsung Workspace `Booking Ruangan Perpus (2)` / `db_booking_ruangan_perpus` (PHP 8.3.11):**
  * **Unit Testing:** **6 passed (11 assertions)** dalam `0.77s`.
  * **Feature Testing:** **58 passed (200 assertions)**.
  * **Total Gabungan:** **64 passed (211 assertions)** dalam `40.74s` (basis data telah di-*reset* ulang ke *seed* bersih sesudah pengujian).

*(Batasan cakupan: Google OAuth disimulasikan dengan `Mockery`, reCAPTCHA memakai `Http::fake()`, email memakai driver `array`; belum mengukur *code coverage*, alur lupa kata sandi OTP publik `PasswordResetController`, serta uji konkurensi.)*

![Bukti Eksekusi PHPUnit 79 Test Lulus](diagrams/phpunit_summary.png)

### 5.2 Panduan Penanganan Kendala Teknis (*Troubleshooting SOP*)
| Gejala Kendala | Kemungkinan Penyebab | Tindakan Solusi yang Disarankan |
| :--- | :--- | :--- |
| **Hari Jumat tidak bisa dipilih / slot libur** | Seluruh fasilitas Perpustakaan & Galeri Kota Bogor libur layanan pada hari Jumat. | Pilih hari Senin–Kamis, atau Sabtu–Minggu (khusus Auditorium `AUD-01` & Lobi Luar `LOB-01`). |
| **Sabtu/Minggu ditolak pada Ruang Multimedia atau Ruang Rapat** | `RMM-01` dan `RRP-01` hanya beroperasi Senin–Kamis sesuai aturan `BookingScheduleService`. | Pindahkan jadwal ke Senin–Kamis, atau gunakan Auditorium (`AUD-01`) / Lobi Luar (`LOB-01`). |
| **Error validasi jam antara `12:00 – 13:00 WIB`** | Mode *Pilih Jam Sendiri* tidak boleh melintasi jam istirahat siang. | Pilih sesi sebelum `12:00` atau mulai `13:00`, atau aktifkan opsi **Satu Hari Penuh (`08:00–15:00 WIB`)**. |
| **Gagal menyetujui atau mengajukan (`422` bentrok)** | Sudah ada pengajuan berstatus `menunggu` (saat submit) atau `disetujui` (saat verifikasi admin) di jam yang beririsan. | Periksa panel **Jadwal & Slot** untuk memilih jam kosong lain pada tanggal tersebut. |
| **Gagal mengunggah lampiran atau avatar** | Format file tidak didukung atau ukuran melebihi batas **10 MB**. | Pastikan berkas berupa `PDF`, `JPG`, atau `PNG` (lampiran) / gambar valid (avatar) berukuran maksimal `10 MB`. |
| **Pelanggan ditolak saat login di `/admin/login`** | Halaman `/admin/login` khusus untuk peran staf (`super_admin`, `admin`, `petugas`). | Gunakan halaman login pelanggan di **`/pelanggan/login`** atau tombol **Masuk dengan Google**. |
| **Kode OTP Lupa Password tidak valid / kedaluwarsa** | Masa berlaku OTP 6-digit telah lewat **10 menit** atau salah input digit. | Klik **Kirim Ulang OTP** pada halaman verifikasi untuk menerbitkan OTP baru. |

### 5.3 Pertanyaan yang Sering Diajukan (*FAQ*)
* **Q: Apakah peminjaman ruangan dikenakan biaya?**  
  *A:* Tidak. Seluruh fasilitas (`AUD-01`, `RMM-01`, `RRP-01`, `LOB-01`) dipinjamkan **100% Gratis (Bebas Biaya)** untuk kegiatan literasi, edukasi, komunitas, dan kedinasan non-komersial.
* **Q: Apakah wajib mengunggah file PDF saat mengajukan booking?**  
  *A:* Di sistem web, kolom lampiran bersifat opsional dan menerima format `PDF`, `JPG`, atau `PNG` hingga ukuran `10 MB`. Namun untuk kelancaran verifikasi kedinasan, disarankan melampirkan surat permohonan atau proposal kegiatan.
* **Q: Di mana saya bisa mencetak bukti peminjaman yang sudah disetujui?**  
  *A:* Anda dapat membuka **Portal Pelanggan (`/pelanggan`)**, **Halaman Riwayat (`/riwayat`)**, atau **Cek Status (`/cek-booking`)** menggunakan kode `BKG-YYYYMMDD-XXX`, lalu menekan tombol **Cetak Bukti** (`/booking/cetak/{code}`).

### 5.4 Kontak Pengelola & Saluran Bantuan Helpdesk
* **Alamat Instansi:** Dinas Kearsipan dan Perpustakaan Kota Bogor • Gedung Perpustakaan & Galeri Kota Bogor, Jl. Kapten Muslihat No. 21, Kel. Pabaton, Kec. Bogor Tengah, Kota Bogor, Jawa Barat 16121
* **Telepon Resmi:** `(0251) 8321075`
* **Email Resmi:** `perpustakaan@kotabogor.go.id`
* **Portal Layanan Web:** `/beranda` (Live Chat tersedia bagi pelanggan yang telah login melalui sudut kanan bawah halaman)
