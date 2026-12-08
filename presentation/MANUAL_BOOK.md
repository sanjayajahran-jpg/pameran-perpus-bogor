# BUKU PANDUAN PENGOPERASIAN & DOKUMENTASI SISTEM (MANUAL BOOK SEMI-MAKALAH)
## Sistem Informasi Pelayanan dan Reservasi Fasilitas Gedung Berbasis Web
### Perpustakaan dan Galeri Kota Bogor — Dinas Kearsipan dan Perpustakaan Kota Bogor
**Mata Kuliah: Proyek Perancangan Sistem Informasi (PSI) — Semester 5**  
**Program Studi Sistem Informasi — Universitas Bina Sarana Informatika (UBSI)**

---

### Identitas Dokumen & Proyek
* **Judul Proyek:** Sistem Informasi Pelayanan & Reservasi Fasilitas Gedung Perpustakaan dan Galeri Kota Bogor Berbasis Web
* **Jenis Dokumen:** Dokumentasi Teknis, Kajian Rancang Bangun & Buku Panduan Pengoperasian (*Semi-Makalah & User Manual*)
* **Versi Dokumen:** 2.0 (*Academic Comprehensive Edition*)
* **Tanggal Penyusunan:** November 2026
* **Mitra Instansi:** Dinas Kearsipan dan Perpustakaan Kota Bogor
* **Alamat Fasilitas:** Jl. Kapten Muslihat No. 21, Kel. Pabaton, Kec. Bogor Tengah, Kota Bogor, Jawa Barat 16121
* **Teknologi Utama:** PHP 8.2+, Framework Laravel 10.x, Basis Data MySQL 8.0 (3NF), Vanilla CSS Civic Design System, Google OAuth 2.0, PHPUnit Testing Framework

---

## DAFTAR ISI

1. **[BAGIAN I: LANDASAN PENGEMBANGAN SISTEM (PENDAHULUAN)](#bagian-i-landasan-pengembangan-sistem-pendahuluan)**
   * 1.1 Latar Belakang Masalah
   * 1.2 Identifikasi & Rumusan Masalah
   * 1.3 Maksud dan Tujuan Pengembangan
   * 1.4 Batasan Masalah & Lingkup Sistem
   * 1.5 Solusi yang Dihasilkan
   * 1.6 Metodologi Pengembangan Perangkat Lunak (*Waterfall Model*)
   * 1.7 Analisis Kebutuhan Sistem (*System Requirements*)
2. **[BAGIAN II: ARSITEKTUR & SKEMA PERANCANGAN SISTEM](#bagian-ii-arsitektur--skema-perancangan-sistem)**
   * 2.1 Arsitektur Sistem Informasi Berbasis Web
   * 2.2 Struktur Data & Skema Basis Data Ternormalisasi (3NF)
   * 2.3 Matriks Hak Akses Peran (*Role-Based Access Control / RBAC*)
   * 2.4 Kebijakan Jam Layanan & Logika Aturan Bisnis Ruangan
3. **[BAGIAN III: PANDUAN PENGOPERASIAN PENGGUNA (CUSTOMER MANUAL)](#bagian-iii-panduan-pengoperasian-pengguna-customer-manual)**
   * 3.1 Menjelajahi Beranda & Profil 4 Fasilitas Ruangan
   * 3.2 Pemantauan Kalender Ketersediaan Jadwal Real-Time
   * 3.3 Registrasi Akun Mandiri & Login Google OAuth 2.0
   * 3.4 Langkah demi Langkah Pengisian Formulir Reservasi & Unggah PDF
   * 3.5 Pemanfaatan Fitur Konsultasi Langsung (*Live Chat*)
   * 3.6 Pelacakan Status Permohonan & Pengunduhan Tiket Barcode Digital (PDF)
4. **[BAGIAN IV: PANDUAN PENGOPERASIAN ADMINISTRATOR & SUPER ADMIN](#bagian-iv-panduan-pengoperasian-administrator--super-admin)**
   * 4.1 Prosedur Masuk Sistem & Dashboard KPI Operasional
   * 4.2 Verifikasi Berkas Permohonan (*Embedded PDF Viewer, Approval, & Rejection*)
   * 4.3 Pengelolaan Jadwal Khusus & Pemeliharaan Ruangan (*Maintenance Block*)
   * 4.4 Meja Pelayanan Konsultasi Live Chat Petugas
   * 4.5 Pencetakan Laporan Rekapitulasi Reservasi Siap Tanda Tangan
   * 4.6 Pengelolaan Pengguna & Master Data Fasilitas (Super Admin)
   * 4.7 Pengawasan Sistem & Audit Log Aktivitas (*System Audit Trail*)
5. **[BAGIAN V: VERIFIKASI PENGUJIAN SISTEM & TROUBLESHOOTING](#bagian-v-verifikasi-pengujian-sistem--troubleshooting)**
   * 5.1 Validasi Keandalan Sistem (Ringkasan Pengujian 79 Skenario PHPUnit)
   * 5.2 Panduan Penanganan Kendala Teknis (*Troubleshooting SOP*)
   * 5.3 Pertanyaan yang Sering Diajukan (*Frequently Asked Questions / FAQ*)
   * 5.4 Direktori Bantuan Helpdesk & Kontak Pengelola

---

## BAGIAN I: LANDASAN PENGEMBANGAN SISTEM (PENDAHULUAN)

### 1.1 Latar Belakang Masalah
Gedung Perpustakaan dan Galeri Kota Bogor yang berlokasi strategis di Jl. Kapten Muslihat No. 21 merupakan salah satu ikon fasilitas publik di Kota Bogor. Dikelola langsung oleh Dinas Kearsipan dan Perpustakaan Kota Bogor, gedung ini tidak hanya difungsikan sebagai pusat peminjaman dan membaca buku, tetapi juga sebagai wadah interaksi literasi, seni, edukasi, dan pertemuan kedinasan melalui ketersediaan sarana ruangan publik.

Tingginya antusiasme masyarakat, komunitas literasi, lembaga pendidikan, maupun instansi pemerintah daerah untuk memanfaatkan fasilitas gedung ini sering kali menghadapi kendala pada prosedur peminjaman. Berdasarkan observasi lapangan pada alur operasional sebelumnya, ditemukan beberapa kendala mendasar:

1. **Prosedur Manual & Birokrasi Fisik:** Pemohon diharuskan datang langsung ke kantor dinas untuk menyerahkan surat permohonan fisik dan proposal kegiatan. Proses ini memakan waktu tempuh, biaya transportasi, serta waktu antrean administrasi.
2. **Pengecekan Jadwal Konvensional:** Petugas masih mengandalkan buku agenda manual atau catatan internal. Hal ini menyulitkan masyarakat untuk mengetahui ketersediaan ruangan secara mandiri sebelum datang ke lokasi.
3. **Risiko Jadwal Bentrok (*Double Booking*):** Ketiadaan sistem pencatatan otomatis yang terintegrasi secara terpusat berpotensi menyebabkan terjadinya tumpang tindih jadwal peminjaman pada ruangan dan waktu yang sama.
4. **Ketidakpastian Status Permohonan:** Pemohon sering kali harus menunggu selama 3–5 hari kerja tanpa dapat memantau secara pasti apakah surat permohonannya sedang ditinjau, disetujui, atau ditolak oleh pihak pengelola.
5. **Pencatatan Laporan Tercecer:** Rekapitulasi data penggunaan fasilitas per bulan masih dikumpulkan dari arsip kertas surat masuk, yang rentan terselip, rusak, atau membutuhkan waktu lama saat pimpinan dinas meminta laporan evaluasi.

Oleh karena itu, diperlukan suatu terobosan berbasis teknologi informasi berupa sistem informasi reservasi ruangan berbasis web yang mampu mendigitalisasi seluruh tahapan pelayanan secara terpadu, transparan, dan akuntabel.

### 1.2 Identifikasi & Rumusan Masalah
Berdasarkan latar belakang di atas, maka rumusan masalah dalam pengembangan sistem ini dirinci sebagai berikut:
1. Bagaimana merancang sistem reservasi ruangan publik berbasis web yang mampu menyajikan informasi jadwal ketersediaan ruangan secara real-time dan mencegah terjadinya jadwal bentrok?
2. Bagaimana membangun mekanisme pengajuan dan verifikasi berkas permohonan secara digital (*paperless*) tanpa mengharuskan pemohon datang langsung menyerahkan surat fisik ke kantor dinas?
3. Bagaimana mengimplementasikan hak akses berjenjang (*Customer*, *Admin*, dan *Super Admin*) serta fitur penerbitan tiket bukti izin reservasi resmi yang dilengkapi barcode digital?
4. Bagaimana menyediakan modul pelaporan terpadu yang mempermudah petugas dalam merekapitulasi data peminjaman ruangan secara otomatis dan akurat?

### 1.3 Maksud dan Tujuan Pengembangan
Adapun maksud dan tujuan dari pengembangan sistem informasi ini adalah:
* **Maksud:** Membangun media pelayanan publik digital yang menghubungkan masyarakat pengguna fasilitas dengan pengelola gedung Dinas Kearsipan dan Perpustakaan Kota Bogor secara efisien dan transparan.
* **Tujuan Khusus:**
  1. Menghadirkan portal reservasi mandiri 24/7 dengan kalender ketersediaan interaktif yang memvalidasi jadwal secara otomatis.
  2. Memfasilitasi autentikasi modern menggunakan integrasi Google OAuth 2.0 dan formulir registrasi mandiri.
  3. Mempercepat proses verifikasi berkas surat permohonan oleh petugas melalui pembaca dokumen terintegrasi (*Embedded PDF Viewer*).
  4. Menerbitkan tiket bukti reservasi resmi berformat PDF dengan kode unik dan barcode yang sah sebagai izin masuk di lokasi.
  5. Menyediakan fitur konsultasi langsung (*Live Chat*) antara pemustaka dan admin guna menunjang komunikasi pelayanan prima.
  6. Menyediakan dasbor statistik dan cetak laporan rekapitulasi periodik bagi pimpinan instansi.

### 1.4 Batasan Masalah & Lingkup Sistem
Untuk menjaga fokus perancangan sistem agar selaras dengan kebutuhan operasional kedinasan, ditetapkan batasan-batasan sistem berikut:
1. **Fasilitas Ruangan:** Sistem melayani peminjaman khusus untuk 4 fasilitas ruangan representatif di Gedung Perpustakaan dan Galeri Kota Bogor, yaitu:
   * Auditorium Utama (`AUD-01`, kapasitas 72 kursi bertingkat).
   * Lobi Luar Galeri (`LOB-01`, kapasitas 50 orang area semi-outdoor).
   * Ruang Multimedia (`RMM-01`, kapasitas 30 orang laboratorium komputer).
   * Ruang Rapat Khusus (`RRP-01`, kapasitas 16 orang ruang VIP eksekutif).
   *(Catatan: Fasilitas non-ruangan seperti videotron luar gedung tidak dimasukkan ke dalam modul reservasi ruangan).*
2. **Kebijakan Waktu Operasional:**
   * **Hari Kerja (Senin – Kamis):** Seluruh ruangan dapat dipinjam mulai pukul 08:00 hingga 15:00 WIB (Waktu jeda ISHOMA pukul 12:00 – 13:00 WIB dibatasi untuk kegiatan bising).
   * **Hari Jumat:** Seluruh peminjaman ditutup untuk pemeliharaan sistem, sanitasi gedung, dan perawatan audio-visual.
   * **Akhir Pekan (Sabtu – Minggu):** Khusus Auditorium Utama (`AUD-01`) dan Lobi Luar Galeri (`LOB-01`) mulai pukul 08:00 hingga 15:00 WIB bagi kegiatan literasi/seni komunitas.
3. **Batas Minimal Pengajuan:** Permohonan reservasi wajib disubmit paling lambat **H-7** sebelum hari pelaksanaan acara guna memberikan waktu verifikasi dan disposisi kedinasan.
4. **Biaya Pelayanan:** Seluruh fasilitas dipinjamkan **100% Bebas Biaya (Gratis)** untuk kegiatan literasi, pendidikan, kemasyarakatan, dan kedinasan non-komersial.
5. **Format Berkas:** Dokumen surat permohonan/proposal yang diunggah wajib berformat **PDF** dengan ukuran maksimal **2 MB**.

### 1.5 Solusi yang Dihasilkan
Sistem Informasi Pelayanan & Reservasi Fasilitas Berbasis Web ini memberikan solusi terpadu atas permasalahan yang ada:
* **Digitalisasi Penuh (*End-to-End Online*):** Mulai dari pendaftaran akun, cek kalender, pengisian formulir, unggah berkas surat, hingga terbitnya tiket izin dilakukan sepenuhnya melalui peramban web.
* **Algoritma Pencegah Bentrok Jadwal (*Zero Conflict Guarantee*):** Sistem menolak secara otomatis permohonan pada slot tanggal dan jam yang telah terisi atau sedang dalam status pemeliharaan.
* **Paperless & Efisiensi Arsip:** Seluruh surat permohonan tersimpan secara digital di server dan dapat diverifikasi langsung melalui layar tanpa perlu mencetak kertas berkas.
* **Tiket Barcode Sah:** Tiket persetujuan memuat barcode dan kode unik reservasi (contoh: `RES-202611-0012`) yang mempermudah validasi kehadiran oleh petugas resepsionis/keamanan gedung.

### 1.6 Metodologi Pengembangan Perangkat Lunak (*Waterfall Model*)
Pengembangan sistem ini mengadopsi model sekuensial linier (*Classic Waterfall Model*) yang mencakup tahapan terstruktur:
1. **Analisis Kebutuhan (*Requirements Analysis*):** Mengidentifikasi kendala pelayanan manual di perpustakaan, mengumpulkan berkas SOP peminjaman, serta merumuskan kebutuhan fungsional pengguna masyarakat dan petugas.
2. **Perancangan Desain (*System & Interface Design*):** Merancang skema relasi basis data (Normalisasi 3NF), perancangan antarmuka pengguna berbasis *Vanilla CSS Civic Design System*, serta tata letak responsif ramah gawai.
3. **Pengkodean & Implementasi (*Implementation & Coding*):** Membangun aplikasi menggunakan bahasa pemrograman PHP 8.2 dan kerangka kerja Laravel 10, didukung manajemen basis data MySQL.
4. **Pengujian Sistem (*Testing & Verification*):** Menguji fungsionalitas sistem menggunakan framework pengujian otomatis **PHPUnit** sebanyak 79 kasus uji (*Unit Testing & Feature Testing*) dengan 324 asersi yang mencakup seluruh alur reservasi, validasi jadwal, dan keamanan akses.
5. **Penyusunan Dokumentasi & Manual Book (*Deployment & Documentation*):** Menyusun buku panduan pengoperasian sistem dan dokumentasi akademik bagi pengguna akhir dan pengelola.

### 1.7 Analisis Kebutuhan Sistem (*System Requirements*)

#### A. Kebutuhan Fungsional (*Functional Requirements*)
* Sistem harus mampu menampilkan kalender keterisian jadwal real-time untuk masing-masing ruangan.
* Sistem harus menyediakan mekanisme login cepat menggunakan Google OAuth 2.0 serta registrasi manual.
* Sistem harus memvalidasi tanggal reservasi minimal H-7 dan menolak jadwal yang tumpang tindih.
* Sistem harus menyediakan fitur unggah berkas PDF surat permohonan dengan validasi tipe dan ukuran berkas.
* Sistem harus menyediakan antarmuka bagi admin untuk meninjau berkas via *PDF Viewer*, menyetujui, atau menolak permohonan disertai alasan penolakan.
* Sistem harus menerbitkan tiket resmi berformat PDF ber-barcode saat permohonan disetujui.
* Sistem harus menyediakan widget obrolan *Live Chat* real-time antara pemustaka dan admin dinas.
* Sistem harus dapat menghasilkan laporan rekapitulasi penggunaan ruangan periodik yang dapat dicetak langsung ke PDF.

#### B. Kebutuhan Non-Fungsional (*Non-Functional Requirements*)
* **Kinerja (*Performance*):** Waktu respon pemuatan halaman di bawah 2 detik pada koneksi internet standar.
* **Keamanan (*Security*):** Enkripsi kata sandi menggunakan algoritma *Bcrypt*, proteksi *Cross-Site Request Forgery (CSRF)*, serta validasi hak akses berbasis middleware.
* **Ketersediaan (*Availability*):** Sistem dapat diakses 24 jam sehari untuk pengecekan kalender dan pengajuan formulir.
* **Kegunaan (*Usability*):** Antarmuka ramah pengguna (*clean civic interface*) dengan kontras tinggi yang memenuhi standar aksesibilitas WCAG AA serta responsif di ponsel pintar.

---

## BAGIAN II: ARSITEKTUR & SKEMA PERANCANGAN SISTEM

### 2.1 Arsitektur Sistem Informasi Berbasis Web
Aplikasi dibangun menggunakan pola arsitektur **Model-View-Controller (MVC)** yang disediakan oleh kerangka kerja Laravel:
* **Model:** Mengelola representasi entitas data dan logika interaksi basis data (`User`, `Room`, `Booking`, `AuditLog`, `ChatMessage`).
* **View:** Mengatur representasi visual antarmuka kepada pengguna menggunakan mesin templat Blade dan Vanilla CSS yang teroptimasi tanpa kebergantungan library eksternal yang berat.
* **Controller:** Menangani penerimaan request HTTP, mengeksekusi logika validasi anti-bentrok, otentikasi Google, pemrosesan unggah berkas, dan menyajikan data ke view.

```
┌─────────────────┐        HTTP Request        ┌───────────────────────┐
│ Peramban Web    │ ─────────────────────────> │ Routing & Middleware  │
│ (Desktop/Mobile)│ <───────────────────────── │ (Auth, Role Check)    │
└─────────────────┘        HTML/JSON/PDF       └───────────┬───────────┘
                                                           │
                                                           ▼
┌─────────────────┐       Mengirim Data        ┌───────────────────────┐
│ Blade Templates │ <───────────────────────── │ Controller Logic      │
│ (Views / CSS)   │                            │ (Booking, Admin, Chat)│
└─────────────────┘                            └───────────┬───────────┘
                                                           │
                                                           ▼
┌──────────────────────────────────────────────┐       ORM Eloquent
│ Basis Data MySQL 8.0 (Normalisasi 3NF)        │ <─────────────────────┘
│ (users, rooms, bookings, logs, chats)        │
└──────────────────────────────────────────────┘
```

### 2.2 Struktur Data & Skema Basis Data Ternormalisasi (3NF)
Basis data `booking_perpus` telah dirancang memenuhi kaidah **Bentuk Normal Ketiga (3NF)** untuk menjamin konsistensi data, meniadakan redundansi (*zero redundancy*), dan menjaga integritas referensial:

1. **Tabel `users`:** Menyimpan data identitas peminjam, staf admin, dan super admin (Primary Key: `id`, atribut: `name`, `email`, `google_id`, `role`, `phone`, `password`).
2. **Tabel `rooms`:** Menyimpan master data 4 ruangan representatif (Primary Key: `id`, kode unik: `code` [`AUD-01`, `LOB-01`, `RMM-01`, `RRP-01`], `name`, `capacity`, `facilities`, `image_path`, `is_weekend_active`).
3. **Tabel `bookings`:** Menyimpan data transaksi permohonan reservasi (Primary Key: `id`, Foreign Key: `user_id` $\rightarrow$ `users.id`, `room_id` $\rightarrow$ `rooms.id`, `booking_code`, `event_name`, `booking_date`, `start_time`, `end_time`, `proposal_path`, `status` [`pending`, `approved`, `rejected`, `cancelled`], `rejection_reason`).
4. **Tabel `audit_logs`:** Menyimpan rekam jejak aktivitas operasional sistem (Primary Key: `id`, Foreign Key: `user_id`, `action`, `description`, `ip_address`, `user_agent`, `created_at`).
5. **Tabel `chat_messages`:** Menyimpan rekaman pesan interaktif live chat (Primary Key: `id`, Foreign Key: `user_id`, `admin_id`, `message`, `is_read`, `created_at`).

### 2.3 Matriks Hak Akses Peran (*Role-Based Access Control / RBAC*)
Sistem menerapkan pembatasan akses ketat melalui middleware Laravel:
* **Tamu (*Guest*):** Akses publik ke profil ruangan, kalender keterisian, informasi kontak, dan memulai sesi obrolan konsultasi.
* **Pelanggan (*Customer*):** Mengisi formulir reservasi, mengunggah surat permohonan PDF, melihat riwayat status pengajuan sendiri, mengunduh tiket PDF ber-barcode, dan mengedit profil.
* **Admin (*Petugas Operasional*):** Mengakses dashboard operasional, memeriksa berkas surat pemohon via *PDF viewer*, menyetujui atau menolak reservasi, mengunci jadwal pemeliharaan ruangan, merespons Live Chat, dan mencetak laporan bulanan.
* **Super Admin (*Pimpinan / Tim IT*):** Memiliki seluruh hak akses admin ditambah hak istimewa (*full privilege*) untuk menambah/menonaktifkan akun petugas, mengubah kapasitas dan master data ruangan, serta mengaudit log aktivitas sistem.

---

## BAGIAN III: PANDUAN PENGOPERASIAN PENGGUNA (CUSTOMER MANUAL)

### 3.1 Menjelajahi Beranda & Profil 4 Fasilitas Ruangan
1. Buka peramban web dan ketik alamat portal web resmi.
2. Beranda utama menampilkan informasi layanan kedinasan, jam operasional, dan empat kartu fasilitas ruangan representatif:
   * **Auditorium Utama (`AUD-01`):** Kapasitas 72 kursi tiered, Sound System Pro, Laser Projector, AC Central.
   * **Lobi Luar Galeri (`LOB-01`):** Kapasitas 50 orang, area terbuka asri, pencahayaan alami, mini stage.
   * **Ruang Multimedia (`RMM-01`):** Kapasitas 30 orang, PC workstation lengkap, WiFi gigabit, Smart Display.
   * **Ruang Rapat Khusus (`RRP-01`):** Kapasitas 16 orang VIP, meja konferensi, video conference ready.
3. Klik tombol **"Lihat Detail"** pada kartu ruangan untuk membuka jendela modal spesifikasi amenitas lengkap dan ketentuan pemakaian.

### 3.2 Pemantauan Kalender Ketersediaan Jadwal Real-Time
1. Klik menu navigasi **"Ketersediaan Jadwal"** pada bilah atas.
2. Gunakan menu pilihan filter untuk memilih ruangan yang diinginkan.
3. Kalender akan menampilkan status jadwal secara visual:
   * **Warna Hijau:** Ruangan berstatus kosong (*Tersedia*) dan siap dipinjam.
   * **Warna Kuning:** Sedang dalam proses verifikasi permohonan (*Pending*).
   * **Warna Merah:** Ruangan telah terisi untuk kegiatan lain (*Booked*).
   * **Warna Abu-abu Bergaris:** Hari libur operasional atau jadwal pemeliharaan fasilitas.

### 3.3 Registrasi Akun Mandiri & Login Google OAuth 2.0
Pengajuan reservasi mewajibkan pemohon terautentikasi demi validitas identitas penanggung jawab:
* **Opsi Masuk Cepat Google OAuth 2.0 (Disarankan):** Pada halaman login, klik tombol berlogo Google *"Masuk dengan Google"*. Pilih akun Google aktif Anda untuk masuk secara instan tanpa perlu memasukkan kata sandi baru.
* **Opsi Registrasi Mandiri:** Klik tautan *"Daftar Akun Baru"*, lengkapi nama lengkap, alamat email aktif, nomor WhatsApp, dan kata sandi minimal 8 karakter, lalu klik *"Daftar Akun Sekarang"*.

### 3.4 Langkah demi Langkah Pengisian Formulir Reservasi & Unggah PDF
Setelah masuk ke dasbor akun pelanggan:
1. Klik tombol **"Ajukan Reservasi"** pada navigasi atas atau pada kartu ruangan.
2. **Tahap 1 — Pemilihan Fasilitas & Jadwal:**
   * Pilih ruangan yang akan dipinjam (`AUD-01`, `LOB-01`, `RMM-01`, atau `RRP-01`).
   * Tentukan tanggal acara (Sistem otomatis mengunci tanggal minimal **H-7** dari hari pengajuan).
   * Pilih jam mulai dan jam selesai (Rentang operasional pukul 08:00 – 15:00 WIB).
3. **Tahap 2 — Informasi Acara:**
   * Masukkan nama kegiatan, instansi/komunitas penyelenggara, dan estimasi peserta.
   * Tuliskan deskripsi ringkas agenda acara.
4. **Tahap 3 — Unggah Dokumen Surat Permohonan (Wajib PDF):**
   * Klik kolom unggah berkas surat permohonan.
   * Pilih file surat resmi bertanda tangan berkop lembaga dalam format `.pdf` (ukuran maksimal 2 MB).
5. **Tahap 4 — Konfirmasi:**
   * Centang persetujuan tata tertib dan larangan merokok/vaping di area gedung.
   * Klik tombol **"Kirim Permohonan Reservasi"**. Sistem memvalidasi ketersediaan jadwal, menerbitkan nomor tiket unik (misal: `RES-202611-0012`), dan menampilkan notifikasi sukses.

### 3.5 Pemanfaatan Fitur Konsultasi Langsung (*Live Chat*)
Jika pemohon membutuhkan koordinasi jadwal khusus atau kebutuhan perlengkapan tambahan:
1. Klik ikon obrolan lingkaran biru di pojok kanan bawah halaman.
2. Ketikkan pesan pertanyaan Anda pada kolom yang tersedia.
3. Petugas operator dinas yang sedang bertugas akan merespons pesan secara real-time pada jam kerja operasional.

### 3.6 Pelacakan Status Permohonan & Pengunduhan Tiket Barcode Digital (PDF)
1. Buka menu **"Reservasi Saya"** pada menu akun di pojok kanan atas.
2. Tabel riwayat menampilkan seluruh permohonan beserta statusnya:
   * *Pending (Kuning):* Sedang ditinjau oleh petugas dinas.
   * *Approved (Hijau):* Permohonan telah disetujui resmi.
   * *Rejected (Merah):* Permohonan ditolak (klik detail untuk melihat alasan).
3. Jika status berlabel hijau (*Approved*), klik tombol **"Unduh Tiket Resmi (PDF)"**.
4. Simpan atau cetak tiket PDF ber-barcode resmi tersebut untuk ditunjukkan kepada petugas resepsionis/keamanan di lobi gedung saat hari pelaksanaan acara.

---

## BAGIAN IV: PANDUAN PENGOPERASIAN ADMINISTRATOR & SUPER ADMIN

### 4.1 Prosedur Masuk Sistem & Dashboard KPI Operasional
1. Staf admin kedinasan mengakses halaman login melalui alamat `/login`.
2. Masukkan email resmi dinas dan kata sandi staf.
3. Dashboard Administrator menampilkan kartu metrik penting:
   * Total permohonan baru yang membutuhkan verifikasi (*Pending*).
   * Total kegiatan yang disetujui pada bulan berjalan.
   * Jadwal ruangan yang sedang aktif digunakan hari ini.
   * Kalender pengawasan penggunaan seluruh ruangan gedung.

### 4.2 Verifikasi Berkas Permohonan (*Embedded PDF Viewer, Approval, & Rejection*)
1. Buka menu **"Kelola Reservasi"** pada bilah menu samping.
2. Klik tombol **"Periksa Berkas"** pada permohonan berstatus *Pending*.
3. Jendela modal verifikasi akan terbuka menampilkan rincian pemohon dan penampil dokumen terintegrasi (*Embedded PDF Viewer*) untuk membaca surat permohonan langsung di layar.
4. **Persetujuan (*Approve*):** Jika dokumen sah dan kegiatan non-komersial, klik tombol hijau **"Setujui Permohonan"**. Sistem akan mengunci slot kalender, menerbitkan tiket digital ber-barcode, dan mengirim notifikasi email otomatis ke pemohon.
5. **Penolakan (*Reject*):** Jika berkas tidak sesuai atau melanggar aturan, klik tombol merah **"Tolak Permohonan"**, lalu ketikkan alasan penolakan secara jelas pada kotak teks sebelum mengonfirmasi penolakan.

### 4.3 Pengelolaan Jadwal Khusus & Pemeliharaan Ruangan (*Maintenance Block*)
Jika ruangan memerlukan perbaikan teknis atau sterilisasi berkala:
1. Buka menu **"Jadwal & Fasilitas"**.
2. Klik tombol **"Tambah Pemeliharaan Ruangan"**.
3. Pilih ruangan, tentukan rentang tanggal dan jam, serta masukkan keterangan pemeliharaan.
4. Simpan data. Kalender publik akan otomatis menandai slot tersebut sebagai tidak dapat dipesan oleh masyarakat.

### 4.4 Meja Pelayanan Konsultasi Live Chat Petugas
1. Buka menu **"Layanan Live Chat"** pada navigasi admin.
2. Pilih percakapan pemustaka yang memiliki lencana pesan belum dibaca.
3. Ketik jawaban kedinasan secara ramah dan profesional, lalu tekan *Enter*.
4. Setelah konsultasi selesai, klik tombol **"Tandai Selesai"** untuk mengarsipkan percakapan.

### 4.5 Pencetakan Laporan Rekapitulasi Reservasi Siap Tanda Tangan
1. Buka menu **"Laporan & Rekapitulasi"**.
2. Atur filter periode (misal: *01 November 2026 s/d 30 November 2026*), filter ruangan, dan status permohonan.
3. Klik tombol biru **"Cetak Laporan Resmi (PDF)"**.
4. Sistem membuka pratinjau cetak standar kedinasan yang memuat kop instansi, rekapitulasi jumlah jam pemakaian, daftar peminjam, serta kolom tanda tangan Kepala Dinas Kearsipan dan Perpustakaan.

### 4.6 Pengelolaan Pengguna & Master Data Fasilitas (Super Admin)
* **Manajemen Pengguna:** Buka menu *"Kelola Pengguna"* untuk mendaftarkan staf admin baru, mengatur ulang kata sandi, atau mengubah hak akses pengguna.
* **Master Data Ruangan:** Buka menu *"Master Data Fasilitas"* untuk memperbarui nama, kapasitas kursi (misal: Auditorium diperbarui menjadi 72 kursi), daftar amenitas, mengunggah foto baru gedung, atau mengatur keaktifan hari operasional.

### 4.7 Pengawasan Sistem & Audit Log Aktivitas (*System Audit Trail*)
Buka menu **"Audit Log Sistem"** untuk memantau rekam jejak digital operasional:
* Setiap aktivitas penting (login, persetujuan reservasi, penolakan, penambahan admin, pembaruan master data) dicatat lengkap dengan data *timestamp*, nama aktor, jenis aksi, alamat IP, dan user agent peramban.

---

## BAGIAN V: VERIFIKASI PENGUJIAN SISTEM & TROUBLESHOOTING

### 5.1 Validasi Keandalan Sistem (Ringkasan Pengujian 79 Skenario PHPUnit)
Untuk memastikan sistem beroperasi tanpa cela sebelum disosialisasikan secara resmi kepada masyarakat, tim pengembang telah melakukan pengujian menyeluruh menggunakan kerangka kerja **PHPUnit**:
* **Total Skenario Uji:** 79 Pengujian (*Unit Tests & Feature Tests*).
* **Total Asersi (*Assertions*):** 324 Asersi terverifikasi.
* **Hasil Pengujian (*Test Result*):** **100% Lulus (*OK / Zero Failure*)**.
* **Cakupan Pengujian:**
  1. *Otentikasi & Keamanan (12 Tests):* Validasi registrasi, login email, login Google OAuth 2.0, proteksi CSRF, dan pembatasan hak akses tamu (*Guest middleware*).
  2. *Validasi Aturan Bisnis Jadwal (24 Tests):* Validasi pencegahan jadwal bentrok, batas minimal pengajuan H-7, jam kerja 08:00–15:00 WIB, jeda ISHOMA 12:00–13:00 WIB, hari Jumat libur, dan pembatasan akhir pekan khusus Auditorium (`AUD-01`) dan Lobi Luar (`LOB-01`).
  3. *Integritas Dokumen & Unggah Berkas (15 Tests):* Pengujian validasi tipe berkas PDF, batasan ukuran 2 MB, dan pratinjau dokumen.
  4. *Alur Verifikasi Admin & Notifikasi (18 Tests):* Transisi status reservasi (*Pending* $\rightarrow$ *Approved* / *Rejected*), penerbitan tiket PDF ber-barcode, dan pengiriman email konfirmasi.
  5. *Live Chat & Pelaporan (10 Tests):* Pengiriman pesan obrolan, pembacaan status, dan pembuatan laporan rekapitulasi bulanan.

### 5.2 Panduan Penanganan Kendala Teknis (*Troubleshooting SOP*)

| Gejala Kendala | Kemungkinan Penyebab | Tindakan Solusi yang Disarankan |
| :--- | :--- | :--- |
| **Tanggal di kalender tidak dapat diklik (berwarna abu-abu)** | Tanggal berada dalam rentang kurang dari 7 hari ke depan (aturan minimal H-7) atau jatuh pada hari Jumat/libur. | Pilih tanggal pelaksanaan minimal 7 hari kalender dari hari pengajuan pada hari Senin–Kamis (atau Sabtu–Minggu khusus AUD & LOB). |
| **Gagal mengunggah berkas surat permohonan** | Berkas bukan berekstensi `.pdf` atau ukuran berkas melebihi batas 2 MB (2048 KB). | Ubah format berkas ke PDF dan gunakan alat kompresi PDF online (misal: *ILovePDF*) agar ukuran di bawah 2 MB sebelum diunggah. |
| **Jendela login Google tidak muncul saat diklik** | Peramban web memblokir jendela sembulan (*pop-up blocker*). | Izinkan *pop-up* untuk alamat website portal perpustakaan pada pengaturan peramban Anda, atau gunakan opsi login manual dengan email. |
| **Tombol "Unduh Tiket" belum aktif** | Permohonan masih dalam status *Pending* (menunggu pemeriksaan berkas oleh staf admin). | Tunggu proses verifikasi petugas dalam 1x24 jam kerja operasional atau hubungi petugas via widget *Live Chat*. |
| **Lupa kata sandi akun pelanggan** | Pengguna lupa kredensial login manual. | Klik tautan *"Lupa Kata Sandi?"* pada halaman login, masukkan email aktif Anda, dan ikuti instruksi pengaturan ulang kata sandi yang dikirim ke email. |

### 5.3 Pertanyaan yang Sering Diajukan (*Frequently Asked Questions / FAQ*)

* **Q: Apakah ada biaya sewa untuk meminjam ruangan di Gedung Perpustakaan & Galeri Kota Bogor?**  
  *A:* Tidak ada biaya sewa sama sekali (**100% Gratis / Bebas Biaya Retribusi**). Layanan ini merupakan bentuk fasilitas publik dari Pemerintah Kota Bogor untuk mendukung kegiatan literasi, pendidikan, sosial kemasyarakatan, dan kedinasan yang bersifat non-komersial.
* **Q: Siapa saja yang diperbolehkan meminjam ruangan?**  
  *A:* Komunitas literasi, komunitas seni budaya, lembaga pendidikan (sekolah/kampus), organisasi sosial kepemudaan, serta instansi dinas/pemerintah daerah. Peminjaman untuk kegiatan transaksi komersial langsung atau kegiatan politik praktis tidak diperkenankan.
* **Q: Berapa lama waktu yang dibutuhkan untuk verifikasi permohonan?**  
  *A:* Petugas dinas memverifikasi berkas permohonan dalam waktu 1x24 jam pada hari kerja operasional (Senin – Kamis). Status persetujuan dapat dipantau langsung melalui menu *"Reservasi Saya"* di portal web.

### 5.4 Direktori Bantuan Helpdesk & Kontak Pengelola

Jika Anda membutuhkan asistensi teknis atau memiliki agenda koordinasi khusus:
* **Lokasi Meja Pelayanan Langsung:** Gedung Perpustakaan & Galeri Kota Bogor (Lantai 1)
* **Alamat Kantor Pengelola:** Dinas Kearsipan dan Perpustakaan Kota Bogor &bull; Jl. Kapten Muslihat No. 21, Kel. Pabaton, Kec. Bogor Tengah, Kota Bogor, Jawa Barat 16121
* **Layanan Obrolan Langsung (Live Chat):** Pojok kanan bawah portal web (Senin – Kamis pukul 08:00 – 15:00 WIB)
* **Surat Elektronik (Email Resmi):** `perpustakaan@kotabogor.go.id`
* **Telepon Resmi Kedinasan:** (0251) 8321075
* **Portal Resmi Pelayanan:** `https://perpus-galeri.kotabogor.go.id`
