## 2.4 Hasil Pengembangan

Subbab ini menyajikan gambaran nyata dari **Sistem Informasi Pelayanan dan Reservasi Fasilitas Perpustakaan dan Galeri Kota Bogor Berbasis Web** yang telah berhasil dibangun pada tahap pengembangan. Mengingat aplikasi saat ini berjalan pada lingkungan pengembangan lokal dan **belum resmi dilakukan *deployment* ke peladen produksi**, seluruh tangkapan layar serta rincian fungsional yang ditampilkan pada bagian ini diposisikan sebagai **hasil pengembangan sementara** (*pre-deployment*), bukan sistem yang telah beroperasi secara resmi di lingkungan instansi terkait.

---

### 2.4.1 Hasil Implementasi Antarmuka

Antarmuka sistem dirancang dengan tata letak modern, responsif, dan konsisten antara halaman publik, portal pelanggan, serta panel pegawai. Hasil implementasi antarmuka utama meliputi empat bagian berikut.

#### 1. Halaman Utama

![Halaman Utama Sistem Reservasi Fasilitas](screenshots/gambar_2_5_halaman_utama.png)
*Gambar — Antarmuka Halaman Utama Sistem (`GET /beranda`).*

Halaman utama menjadi gerbang informasi awal bagi pengunjung (*Tamu*) maupun pelanggan yang telah login. Bagian atas memuat bilah navigasi (*Beranda*, *Fasilitas*, *Jadwal & Slot*, *Panduan*, riwayat, notifikasi, dan tombol *Booking* serta *Login*), diikuti *hero section* berisi profil singkat layanan Perpustakaan dan Galeri Kota Bogor beserta tombol aksi langsung (*Mulai Reservasi Sekarang*, *Cek Jam & Hari Kosong*, dan *Lihat Ruangan*). Di bawahnya terdapat ringkasan keunggulan layanan dan pintasan menuju katalog fasilitas.

#### 2. Halaman Informasi Fasilitas

![Halaman Informasi Fasilitas Pilihan Ruangan](screenshots/hasil_informasi_fasilitas.png)
*Gambar — Antarmuka Seksi Informasi & Katalog Fasilitas (`#fasilitas`).*

Pada bagian informasi fasilitas, sistem menampilkan daftar empat fasilitas aktif yang dapat dipinjam, yaitu **Auditorium** (`AUD-01`, kapasitas 72 orang), **Lobi Luar** (`LOB-01`, area outdoor kapasitas 50 orang), **Ruang Multimedia** (`RMM-01`, kapasitas 30 orang), dan **Ruang Rapat** (`RRP-01`, kapasitas 16 orang). Setiap kartu menampilkan foto ruangan dengan navigasi galeri, label kategori (*Ruangan Pertemuan* / *Area Outdoor / Event*), deskripsi ringkas, rincian kapasitas serta perlengkapan utama, dan tombol *Lihat Detail* untuk melihat spesifikasi serta galeri lengkap fasilitas.

#### 3. Halaman Login dan Registrasi

![Halaman Login Pelanggan](screenshots/hasil_login_pelanggan.png)
*Gambar — Antarmuka Halaman Login Pelanggan (`/pelanggan/login`).*

![Halaman Registrasi Pelanggan](screenshots/hasil_registrasi_pelanggan.png)
*Gambar — Antarmuka Halaman Registrasi Akun Pelanggan (`/pelanggan/daftar`).*

Sistem memisahkan akses pengguna publik (*Tamu*) dari pengguna terdaftar melalui mekanisme autentikasi wajib sebelum pengajuan reservasi. Halaman login pelanggan menyediakan autentikasi menggunakan alamat email dan kata sandi, tautan *Lupa Kata Sandi* berbasis OTP, serta tombol integrasi *Masuk dengan Google* (OAuth 2.0), dilengkapi tautan pemisah menuju *Panel Pegawai Dinas* (`/admin/login`). Sementara itu, halaman registrasi digunakan masyarakat/mahasiswa untuk membuat akun pelanggan berkode terstruktur (`USR-*`) dengan mengisikan nama lengkap, email aktif, NIM/NIP/No. KTP, nomor WhatsApp/HP, dan kata sandi.

#### 4. Formulir Reservasi

![Formulir Reservasi Fasilitas](screenshots/gambar_2_6_formulir_reservasi.png)
*Gambar — Antarmuka Modal Formulir Reservasi Fasilitas (diakses setelah login sebagai Pelanggan).*

Formulir reservasi ditampilkan dalam bentuk jendela modal interaktif yang hanya dapat digunakan setelah pengguna masuk sebagai pelanggan terdaftar. Identitas pemohon (nama, NIM/NIP/No. Identitas, email, dan nomor WhatsApp/HP) disinkronkan secara otomatis dari profil akun aktif. Pengguna cukup memilih fasilitas, tanggal peminjaman, estimasi peserta, mode durasi (*Pilih Jam Sendiri* atau *Satu Hari Penuh 08:00–15:00 WIB*) yang disertai panduan ketersediaan jam harian secara langsung, menuliskan keperluan kegiatan, serta mengunggah surat permohonan atau proposal (PDF/JPG/PNG maksimal 10 MB).

---

### 2.4.2 Hasil Implementasi Fitur Sistem

Selain tampilan antarmuka, seluruh logika bisnis dan alur transaksi inti telah diimplementasikan ke dalam modul backend Laravel dan basis data MySQL `booking_perpus`. Hasil implementasi fitur utama meliputi lima bagian berikut.

#### 1. Pengelolaan Jadwal dan Ketersediaan

![Fitur Pengelolaan Jadwal dan Ketersediaan Real-Time](screenshots/hasil_ketersediaan_jadwal.png)
*Gambar — Antarmuka Pemeriksaan Jadwal dan Ketersediaan Slot Fasilitas (`#ketersediaan` / API `/api/room-slots`).*

Fitur pemantauan jadwal bekerja secara *real-time* melalui endpoint `/api/room-slots` yang terhubung dengan layanan validasi terpusat `BookingScheduleService`. Pengguna dapat memilih tab fasilitas dan menavigasi kalender 7 hari maupun pemilih tanggal untuk melihat status setiap blok jam operasional (`08:00–15:00 WIB`). Sistem menampilkan indikator warna **Kosong** (hijau, siap dipesan), **Menunggu** (kuning, dalam verifikasi), **Penuh** (merah, telah disetujui beserta kode `BKG-*`), **Jeda Istirahat** (`12:00–13:00 WIB`), serta status **Libur** otomatis setiap hari Jumat dan akhir pekan (Sabtu–Minggu) khusus untuk Ruang Multimedia dan Ruang Rapat.

#### 2. Pengajuan dan Verifikasi Reservasi

![Halaman Kelola dan Verifikasi Reservasi Admin](screenshots/hasil_verifikasi_admin.png)
*Gambar — Antarmuka Kelola dan Verifikasi Permohonan Reservasi pada Panel Admin (`/admin/bookings`).*

Setiap pengajuan reservasi yang lolos validasi tersimpan sebagai entri transaksi baru berkode terstruktur (`BKG-YYYYMMDD-XXX`) dengan status awal `menunggu` dan otomatis merekam jejak awal pada tabel `booking_status_logs`. Pada sisi pegawai (`/admin/bookings`), petugas dapat menyaring data berdasarkan tab status (*Semua Data*, *Menunggu Verifikasi*, *Disetujui*, *Ditolak*, *Selesai*), pencarian kata kunci, fasilitas, dan rentang tanggal. Saat petugas menekan tombol **Setujui**, sistem terlebih dahulu memvalidasi ulang potensi bentrok jadwal terhadap reservasi `disetujui` lain sebelum mengesahkan status serta menyimpan identitas verifikator (`verified_by_user_id`), waktu verifikasi, dan log audit perubahan.

#### 3. Live Chat

![Halaman Live Chat Konsultasi Pelanggan](screenshots/hasil_live_chat.png)
*Gambar — Antarmuka Layanan Live Chat Konsultasi Pelanggan dan Admin (`/admin/chats`).*

Fitur **Live Chat** mendukung komunikasi dua arah antara pelanggan yang telah login dan administrator/petugas layanan. Pada sisi pelanggan, jendela chat mengapung di sudut layar memungkinkan pengiriman pertanyaan maupun konfirmasi kode reservasi (`MSG-*`). Pada sisi pegawai (`/admin/chats`), admin dapat memantau daftar percakapan, mencari pengguna, melihat indikator pesan belum dibaca (`is_read`), memulai percakapan proaktif melalui tombol *+ Chat Baru*, serta membalas pertanyaan pelanggan secara langsung dalam satu ruang kerja.

#### 4. Dashboard Admin dan Super Admin

![Dashboard Admin](screenshots/gambar_2_7_dashboard_admin.png)
*Gambar — Antarmuka Dashboard Administrator Operasional (`/admin/dashboard`).*

![Dashboard Super Admin](screenshots/gambar_2_8_dashboard_super_admin.png)
*Gambar — Antarmuka Dashboard Super Admin (`/admin/dashboard`).*

![Halaman Kelola Anggota Admin Khusus Super Admin](screenshots/gambar_2_8b_kelola_admin_super_admin.png)
*Gambar — Antarmuka Manajemen Anggota Admin & Peran Khusus Super Admin (`/admin/users`).*

Panel dashboard pegawai menyajikan ringkasan indikator kinerja utama (*KPI*), meliputi jumlah permohonan menunggu verifikasi, jadwal disetujui/aktif, total pengajuan, jumlah percakapan chat baru, daftar pengajuan butuh verifikasi cepat, jadwal penggunaan hari ini, dan pratinjau pesan pelanggan. Sistem menerapkan pembatasan hak akses berbasis peran (*Role-Based Access Control*): peran **Admin/Petugas** difokuskan pada operasional harian (verifikasi reservasi, chat, laporan, pemantauan ruangan), sedangkan **Super Admin** memiliki akses eksklusif ke menu **Kelola Admin** (`/admin/users`) untuk menambah staf baru, mengubah peran, memperbarui kata sandi, maupun menghapus akun staf (dengan proteksi agar tidak menghapus akun sendiri).

#### 5. Statistik dan Laporan

![Halaman Statistik dan Laporan Rekapitulasi](screenshots/hasil_statistik_laporan.png)
*Gambar — Antarmuka Statistik Penggunaan Fasilitas dan Laporan Rekapitulasi (`/admin/reports`).*

Modul pelaporan memungkinkan petugas menyusun rekapitulasi penggunaan fasilitas berdasarkan periode **Harian**, **Mingguan**, **Bulanan**, **Tahunan**, maupun **Rentang Khusus (*Custom*)** serta filter fasilitas dan status tertentu. Halaman menampilkan ringkasan statistik jumlah pengajuan, disetujui, selesai terlaksana, ditolak, akumulasi total peserta, tabel statistik penggunaan per fasilitas (*Auditorium*, *Lobi Luar*, *Ruang Multimedia*, *Ruang Rapat*), tabel rincian reservasi, serta tombol **Cetak Laporan Resmi (PDF)** (`/admin/reports/print`) yang menghasilkan dokumen siap cetak berkop dinas.

---

### 2.4.3 Status Pengembangan Sistem

#### 1. Kondisi Aplikasi Saat Ini

Secara teknis, seluruh modul inti aplikasi—mulai dari halaman katalog publik, autentikasi multi-peran dan Google OAuth, pengajuan reservasi dengan kunci primer terstruktur non-*auto-increment* (normalisasi 3NF pada skema MySQL `booking_perpus`), penegakan aturan jam operasional dan deteksi bentrok jadwal, verifikasi admin beserta log audit, live chat, hingga pelaporan dan cetak bukti resmi—telah selesai dibangun dan berjalan baik pada lingkungan pengembangan lokal (`PHP 8.3.11`, `Laravel 10.50.3`, dan `MySQL`).

Meskipun demikian, aplikasi **belum resmi di-*deployment* ke server produksi publik maupun digunakan secara operasional** oleh Perpustakaan dan Galeri Kota Bogor. Oleh karena itu, seluruh hasil yang dipaparkan pada dokumen ini berstatus sebagai **hasil pengembangan sementara** (*prototipe fungsional siap uji*).

#### 2. Hasil Pengujian

Untuk memastikan keandalan fungsi aplikasi selama tahap pengembangan, dilakukan pengujian otomatis menggunakan **PHPUnit** yang mencakup dua lapisan suite uji:
- **Unit Testing (`12 test`, `53 assertions`):** Memvalidasi logika aturan jadwal terisolasi pada `BookingScheduleService` (hari Jumat libur, pembatasan akhir pekan `RMM-01`/`RRP-01` vs `AUD-01`/`LOB-01`, batas jam operasional `08:00–15:00 WIB`, jeda istirahat `12:00–13:00 WIB`, dan fungsi deteksi tumpang-tindih jam) serta aturan validasi `Recaptcha`.
- **Feature Testing (`67 test`, `277 assertions`):** Menguji integrasi lengkap rute aplikasi, kontrol akses lintas peran (*Tamu*, *Pelanggan*, *Admin*, *Super Admin*), registrasi dan login (termasuk *mock* Google OAuth), pengajuan reservasi, API slot `/api/room-slots`, verifikasi penolakan bentrok, live chat, keakuratan angka statistik dashboard, serta cetak laporan dan surat bukti reservasi.

Total **79 skenario uji dengan 330 *assertions*** berhasil lulus pada eksekusi di lingkungan *testing*. Sebagai catatan metodologis, hasil pengujian otomatis tersebut membuktikan keberhasilan seluruh skenario yang didefinisikan pada kondisi simulasi (*mocking* Google OAuth via `Mockery`, verifikasi reCAPTCHA menggunakan `Http::fake()`, serta mailer driver `array` pada `phpunit.xml`), bukan klaim bahwa 100% seluruh kemungkinan kondisi produksi atau jalur interaksi peramban sisi klien telah tercakup.

#### Tabel — Ringkasan Status Capaian Pengembangan Sistem

| No | Aspek Pengembangan | Status Saat Ini | Keterangan Teknis |
|---:|---|---|---|
| 1 | Antarmuka Publik, Pelanggan, & Admin | Selesai (*Tahap Lokal*) | Halaman utama, katalog 4 fasilitas aktif, login/daftar, modal reservasi, & panel admin responsif telah berfungsi. |
| 2 | Basis Data & Logika Bisnis | Selesai (*Tahap Lokal*) | Skema MySQL `booking_perpus` (10 tabel 1NF–3NF, PK terstruktur) & aturan jadwal `BookingScheduleService` berjalan stabil. |
| 3 | Pengujian Otomatis (PHPUnit) | Lulus (79 Test / 330 Assertions) | Terdiri atas 12 Unit Test dan 67 Feature Test pada lingkungan testing terisolasi. |
| 4 | Deployment & Operasional Resmi | Belum Dilaksanakan | Website belum diunggah ke server produksi/domain resmi dan belum beroperasi resmi di instansi. |

#### 3. Rencana Penyempurnaan dan Penerapan

Agar aplikasi hasil pengembangan sementara ini dapat bertransformasi menjadi sistem yang siap beroperasi secara resmi, rencana tindak lanjut yang disiapkan meliputi:
1. **Deployment ke Lingkungan Produksi:** Menyiapkan peladen produksi (*VPS/cloud hosting* Laravel dan MySQL), konfigurasi domain resmi, serta sertifikat keamanan **HTTPS/SSL**.
2. **Konfigurasi Kredensial Layanan Eksternal Aktif:** Menghubungkan layanan **SMTP Gmail** produksi untuk pengiriman kode OTP lupa kata sandi, memperbarui *callback URL* **Google OAuth 2.0** ke domain produksi, serta mengaktifkan kunci produksi **Google reCAPTCHA**.
3. **Perluasan Pengujian Otomatis:** Menambahkan skenario *Feature Test* khusus untuk alur lupa kata sandi publik (`PasswordResetController`), melakukan pengukuran cakupan kode (*code coverage*), serta pengujian konkurensi pada pengajuan jadwal bersamaan.
4. **Uji Penerimaan Pengguna (*User Acceptance Testing / UAT*):** Melakukan uji coba langsung bersama pengelola dan petugas Perpustakaan dan Galeri Kota Bogor sebelum peluncuran dan pengoperasian sistem secara resmi.

