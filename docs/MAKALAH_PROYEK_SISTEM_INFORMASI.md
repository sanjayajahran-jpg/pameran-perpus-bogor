# MAKALAH PROYEK SISTEM INFORMASI

**SISTEM INFORMASI PELAYANAN DAN RESERVASI FASILITAS GEDUNG PERPUSTAKAAN DAN GALERI KOTA BOGOR BERBASIS WEB**

Diajukan untuk memenuhi tugas akhir (*Capstone Project*)  
Mata Kuliah **Proyek Sistem Informasi** (Kode MK: **0691**)  
Semester 5  

**Disusun oleh: Kelompok [NAMA KELOMPOK]**

| No | Nama Anggota | NIM | Peran dalam Tim |
|---:|---|---|---|
| 1 | Adam Bayu Saputra | 19232307 | [Peran Anggota 1] |
| 2 | Azriel Fikri Saputra | 19230873 | [Peran Anggota 2] |
| 3 | Muhammad Alif Riswandi | 19240451 | [Peran Anggota 3] |
| 4 | Muhammad Nabil Indrawan | 19240440 | [Peran Anggota 4] |
| 5 | Muhammad Zahran Sanjaya | 19240482 | [Peran Anggota 5] |

**Dosen Pembimbing:** Fuad Nur Hasan  
**Kelas:** [KELAS]  

**PROGRAM STUDI SISTEM INFORMASI (D3) KAMPUS KOTA BOGOR**  
**FAKULTAS TEKNIK DAN INFORMATIKA**  
**UNIVERSITAS BINA SARANA INFORMATIKA**  
**BOGOR**  
**2026**

---

## KATA PENGANTAR

Puji syukur penulis panjatkan ke hadirat Tuhan Yang Maha Esa karena atas rahmat dan karunia-Nya, makalah *Capstone Project* mata kuliah Proyek Sistem Informasi (kode mata kuliah 0691) dengan judul **"Sistem Informasi Pelayanan dan Reservasi Fasilitas Gedung Perpustakaan dan Galeri Kota Bogor Berbasis Web"** dapat diselesaikan.

Makalah ini disusun sesuai sistematika penulisan proyek akhir Program Studi Sistem Informasi, Fakultas Teknik dan Informatika, Universitas Bina Sarana Informatika, yang mencakup *Project Charter* (Bab I), *Project Report* beserta pendekatan *Software Testing Life Cycle* (Bab II), dan Penutup (Bab III). Penyusunan laporan ini juga dilengkapi artefak pendukung berupa *Manual Book*, materi presentasi *Hybrid Academic-Professional*, serta media publikasi poster dan flyer.

Penulis menyampaikan terima kasih kepada:
1. Bapak Fuad Nur Hasan, selaku dosen pembimbing mata kuliah Proyek Sistem Informasi yang telah memberikan arahan metodologis dan teknis selama proses bimbingan.
2. Pihak pengelola Perpustakaan dan Galeri Kota Bogor, Dinas Kearsipan dan Perpustakaan Kota Bogor, atas informasi layanan dan kebijakan fasilitas publik yang menjadi studi kasus proyek ini.
3. Rekan-rekan anggota tim yang telah berkontribusi dalam analisis, perancangan, pengembangan aplikasi, pengujian, dan penyusunan dokumentasi.

Penulis menyadari aplikasi yang dihasilkan saat ini masih berada pada tahap pengembangan lokal (*pre-deployment*) dan memiliki ruang perbaikan sebelum diterapkan secara resmi. Oleh karena itu, kritik dan saran yang membangun sangat diharapkan untuk penyempurnaan sistem di masa mendatang.

Bogor, [TANGGAL PENYUSUNAN]  

Tim Penyusun

---

## DAFTAR ISI

- HALAMAN JUDUL
- KATA PENGANTAR
- DAFTAR ISI
- DAFTAR TABEL
- DAFTAR GAMBAR
- **BAB I PROJECT CHARTER**
  - 1.1 Latar Belakang
  - 1.2 Permasalahan
  - 1.3 Tujuan dan Manfaat Aplikasi
  - 1.4 Deskripsi Produk
  - 1.5 Keuntungan yang Diharapkan
  - 1.6 Perencanaan Aktivitas Secara Umum
- **BAB II PROJECT REPORT**
  - 2.1 Metode Pengembangan Perangkat Lunak
  - 2.2 Tahap Pengembangan Perangkat Lunak
    - 2.2.1 Analisis Kebutuhan
    - 2.2.2 Desain Sistem
    - 2.2.3 Implementasi
    - 2.2.4 Pengujian (*Testing*) dengan Pendekatan STLC
    - 2.2.5 Evaluasi dan Revisi
    - 2.2.6 Dokumentasi
- **BAB III PENUTUP**
  - 3.1 Kesimpulan
  - 3.2 Saran
- DAFTAR PUSTAKA
- **LAMPIRAN**
  - Lampiran A: Template Lembar Bimbingan Proyek Sistem Informasi
  - Lampiran B: Template Lembar Penilaian Kelompok (Form Pengukuran CPL)
  - Lampiran C: Bukti Visual Eksekusi Pengujian Otomatis PHPUnit

---

## DAFTAR TABEL

- Tabel 1.1 Rencana Aktivitas Proyek Selama 15 Minggu
- Tabel 1.2 Pembagian Peran Anggota Kelompok
- Tabel 2.1 Kebutuhan Fungsional Sistem
- Tabel 2.2 Kebutuhan Non-Fungsional Sistem
- Tabel 2.3 Spesifikasi Teknologi dan *Tools* Pengembangan
- Tabel 2.4 Standar Kode *Primary Key* Terstruktur (`booking_perpus`)
- Tabel 2.5 Struktur 10 Tabel Inti Basis Data `booking_perpus` (1NF hingga 3NF/BCNF)
- Tabel 2.6 Perbandingan Skema `booking_perpus` (Acuan Dokumentasi) dan Snapshot Repositori `db_booking_ruangan_perpus`
- Tabel 2.7 Kebijakan Hari dan Jam Operasional per Fasilitas
- Tabel 2.8 Matriks Hak Akses Pengguna (*Role-Based Access Control*)
- Tabel 2.9 Rencana Pengujian Sistem (*Test Plan* STLC)
- Tabel 2.10 Hasil *Unit Testing* PHPUnit (`booking_perpus`)
- Tabel 2.11 Hasil *Feature Testing* PHPUnit (`booking_perpus`)
- Tabel 2.12 Rekapitulasi Eksekusi Pengujian Otomatis PHPUnit
- Tabel 2.13 Status Capaian Pengembangan Sistem (*Pre-Deployment*)
- Tabel 2.14 Daftar Evaluasi dan Tindak Lanjut Revisi Sistem
- Tabel 2.15 Artefak Dokumentasi Proyek Sistem Informasi

## DAFTAR GAMBAR

- Gambar 2.1 *Flowchart* Alur Reservasi Fasilitas
- Gambar 2.2 *Activity Diagram* Proses Reservasi Fasilitas
- Gambar 2.3 *Use Case Diagram* Sistem Informasi Reservasi Fasilitas
- Gambar 2.4 *Entity Relationship Diagram* (ERD) Notasi Chen Basis Data `booking_perpus`
- Gambar 2.5 Antarmuka Halaman Utama (`/beranda`)
- Gambar 2.6 Antarmuka Katalog dan Informasi Fasilitas (`#fasilitas`)
- Gambar 2.7 Antarmuka Login dan Registrasi Pelanggan
- Gambar 2.8 Antarmuka Formulir Modal Reservasi Fasilitas
- Gambar 2.9 Antarmuka Pemeriksaan Jadwal dan Slot *Real-Time*
- Gambar 2.10 Antarmuka Kelola dan Verifikasi Reservasi Admin (`/admin/bookings`)
- Gambar 2.11 Antarmuka Layanan *Live Chat* Konsultasi (`/admin/chats`)
- Gambar 2.12 Antarmuka *Dashboard* Admin (`/admin/dashboard`)
- Gambar 2.13 Antarmuka *Dashboard* Super Admin dan Kelola Anggota (`/admin/users`)
- Gambar 2.14 Antarmuka Statistik dan Laporan Rekapitulasi (`/admin/reports`)
- Gambar L.1 Ringkasan Eksekusi PHPUnit Suite `booking_perpus` (79 Test, 330 Assertions)
- Gambar L.2 Rincian Kasus Uji PHPUnit Suite `booking_perpus`

---

# BAB I PROJECT CHARTER

## 1.1 Latar Belakang

Gedung Perpustakaan dan Galeri Kota Bogor yang beralamat di Jl. Kapten Muslihat No. 21, Kelurahan Pabaton, Kecamatan Bogor Tengah, Kota Bogor, berada di bawah pengelolaan Dinas Arsip dan Perpustakaan Kota Bogor serta diresmikan pada 17 Desember 2022 (Pemerintah Kota Bogor, 2022). Digitalisasi layanan fasilitas publik ini sejalan dengan kebijakan Sistem Pemerintahan Berbasis Elektronik (SPBE) pada Peraturan Presiden Nomor 95 Tahun 2018 (Pemerintah Republik Indonesia, 2018). Selain menyediakan layanan koleksi baca dan ruang pameran galeri, gedung ini memiliki empat fasilitas ruangan dan area kegiatan yang dapat dimanfaatkan oleh masyarakat, komunitas literasi, lembaga pendidikan, serta instansi pemerintah untuk kegiatan non-komersial.

Perpustakaan dan Galeri Kota Bogor sebelumnya telah memiliki layanan reservasi berbasis web bernama SIANCEU; penelitian Putri dan Irfaniah (2025) terhadap 54 responden menggunakan metode *End User Computing Satisfaction* (EUCS) mencatat skor rata-rata 3,28. Namun berdasarkan informasi awal yang diperoleh anggota tim yang melaksanakan magang di lokasi, sebagian pengajuan penggunaan fasilitas masih berlangsung melalui WhatsApp atau tatap muka lalu dicatat secara manual pada Microsoft Excel. Kondisi tersebut sejalan dengan temuan Pangestu et al. (2024) bahwa pencatatan ruangan secara manual menurunkan efisiensi dan akurasi informasi jadwal.

Kebutuhan peminjaman fasilitas menuntut pencatatan jadwal yang tertib, terbuka, dan mudah diakses. Masyarakat yang hendak menyelenggarakan seminar, bedah buku, pelatihan komputer, rapat koordinasi, maupun pameran literasi perlu mengetahui kapasitas ruangan, perlengkapan yang tersedia, hari libur layanan, dan slot jam kosong sebelum mengajukan permohonan. Sementara itu, petugas pengelola membutuhkan satu tempat terpusat untuk memverifikasi permohonan, mencegah bentrok jadwal (Kurnia & Maslihah, 2025), melayani pertanyaan pemohon, serta menyusun laporan pemanfaatan fasilitas secara berkala.

Dalam kerangka mata kuliah Proyek Sistem Informasi (kode 0691) sebagai *Capstone Project* Semester 5 di Program Studi Sistem Informasi, Fakultas Teknik dan Informatika, Universitas Bina Sarana Informatika, tim mengangkat studi kasus ini untuk merancang dan membangun sistem informasi berbasis web. Sesuai karakteristik proyek sistem informasi menurut PMBOK Guide (Project Management Institute, 2021), proyek ini merupakan upaya sementara yang memiliki tujuan, ruang lingkup, pembagian peran tim, batasan waktu satu semester, serta keluaran berupa perangkat lunak fungsional dan dokumentasi ilmiah yang dapat dipertanggungjawabkan.

## 1.2 Permasalahan

Berdasarkan kajian proses peminjaman ruangan konvensional pada layanan fasilitas publik, permasalahan utama yang dihadapi pengelola dan pemohon meliputi:

1. **Pengajuan belum terstruktur:** Permohonan yang disampaikan melalui tatap muka langsung atau pesan instan tidak memiliki format data seragam, sehingga kelengkapan identitas pemohon, estimasi peserta, waktu kegiatan, dan berkas pendukung rawan tercecer.
2. **Keterbatasan akses informasi jadwal:** Pemohon tidak dapat memeriksa ketersediaan ruangan dan slot jam secara mandiri di luar jam kerja karena pencatatan masih tersimpan pada agenda atau berkas internal petugas.
3. **Risiko bentrok jadwal (*double booking*):** Pengecekan manual pada ruangan, tanggal, dan jam yang beririsan rentan menimbulkan persetujuan ganda apabila pengajuan masuk dalam waktu berdekatan.
4. **Minimnya transparansi status dan jejak audit:** Pemohon kesulitan melacak apakah pengajuan masih menunggu, disetujui, atau ditolak, sementara catatan petugas yang memverifikasi perubahan status belum terdokumentasi secara sistematis.
5. **Rekapitulasi laporan memakan waktu:** Pembuatan laporan harian, mingguan, bulanan, dan tahunan memerlukan penggabungan ulang arsip pengajuan serta perhitungan manual jumlah kegiatan dan peserta.

Apabila permasalahan tersebut tidak segera ditangani, layanan peminjaman ruangan berisiko menimbulkan ketidakpastian jadwal bagi masyarakat, meningkatkan beban kerja administratif petugas, mengurangi akuntabilitas riwayat persetujuan, dan menyulitkan penyusunan laporan kinerja pemanfaatan fasilitas gedung.

## 1.3 Tujuan dan Manfaat Aplikasi

### 1.3.1 Tujuan Proyek

1. Membangun aplikasi web reservasi fasilitas Perpustakaan dan Galeri Kota Bogor berbasis Laravel dan MySQL yang menampilkan katalog empat ruangan aktif beserta ketersediaan slot jam secara *real-time*.
2. Menerapkan validasi terpusat terhadap hari libur layanan (Jumat), pembatasan akhir pekan per ruangan, jam operasional (08:00 sampai 15:00 WIB), jeda istirahat (12:00 sampai 13:00 WIB), dan pencegahan bentrok jadwal otomatis.
3. Menyediakan autentikasi multi-peran (*Role-Based Access Control*) untuk Tamu, Pelanggan, Admin/Petugas, dan Super Admin, termasuk login Google OAuth 2.0, proteksi Google reCAPTCHA, dan verifikasi OTP email 6 digit.
4. Menyediakan fitur operasional pendukung berupa verifikasi persetujuan/penolakan dengan catatan admin, *Live Chat* dua arah, laporan rekapitulasi siap cetak PDF, dan cetak Surat Bukti Reservasi bernomor registrasi unik.
5. Menerapkan pendekatan *Software Testing Life Cycle* (STLC) menggunakan pengujian otomatis PHPUnit serta menyusun dokumentasi lengkap sesuai standar mata kuliah Proyek Sistem Informasi.

### 1.3.2 Manfaat Aplikasi

- **Bagi Masyarakat dan Pemohon:** Memudahkan pengecekan jadwal kosong secara mandiri kapan saja, memperjelas tata cara pengajuan tanpa biaya, menyediakan saluran konsultasi langsung melalui *Live Chat*, dan mempermudah pelacakan status serta pencetakan bukti reservasi.
- **Bagi Petugas dan Pengelola Instansi:** Memusatkan antrean verifikasi permohonan, meminimalkan kesalahan bentrok jadwal, merekam identitas verifikator pada log audit status, dan menyederhanakan penyusunan laporan rekapitulasi periodik.
- **Bagi Mahasiswa (Tim Proyek):** Mengintegrasikan kompetensi analisis kebutuhan, perancangan basis data relasional, pemrograman web MVC, pengujian perangkat lunak (*Software Quality Assurance*), manajemen proyek TI, dan komunikasi presentasi dalam satu *Capstone Project*.

## 1.4 Deskripsi Produk

Produk yang dikembangkan adalah **Sistem Informasi Pelayanan dan Reservasi Fasilitas Gedung Perpustakaan dan Galeri Kota Bogor Berbasis Web** menggunakan kerangka kerja **Laravel 10** (PHP 8.3 pada lingkungan lokal), basis data relasional **MySQL**, dan antarmuka HTML5, CSS3, Laravel Blade, serta JavaScript ES6+.

### 1.4.1 Ruang Lingkup Fasilitas

Aplikasi mengelola empat fasilitas aktif yang dapat dipinjam secara gratis (Rp 0) untuk kegiatan literasi, edukasi, komunitas, dan kedinasan non-komersial:

1. **Auditorium (`AUD-01`):** Lantai 2, kapasitas 72 orang, kategori Ruangan Pertemuan.
2. **Ruang Multimedia (`RMM-01`):** Lantai 2, kapasitas 30 orang, kategori Ruangan Pertemuan.
3. **Ruang Rapat (`RRP-01`):** Lantai 1, kapasitas 16 orang, kategori Ruangan Pertemuan.
4. **Lobi Luar (`LOB-01`):** Lantai 1, kapasitas 50 orang, kategori Area Terbuka / *Event*.

Fasilitas non-ruangan seperti layar iklan digital (videotron luar gedung) tidak dimasukkan ke dalam ruang lingkup layanan reservasi pada antarmuka publik ini.

### 1.4.2 Fitur Utama

1. Halaman utama, katalog empat fasilitas beserta galeri foto, dan modal detail spesifikasi perlengkapan.
2. Pemeriksaan ketersediaan jadwal dan blok slot jam *real-time* melalui endpoint `/api/room-slots`.
3. Registrasi mandiri pelanggan, login email/kata sandi, integrasi login Google OAuth 2.0, serta lupa dan ubah kata sandi menggunakan verifikasi OTP 6 digit via email.
4. Formulir modal pengajuan reservasi dengan pilihan durasi *Pilih Jam Sendiri* atau *Satu Hari Penuh*, unggah lampiran opsional (PDF, JPG, PNG maksimal 10 MB), dan penerbitan kode reservasi unik (`BKG-YYYYMMDD-XXX`).
5. Cek status reservasi, halaman riwayat tersinkronisasi `localStorage`, jendela notifikasi pembaruan status, dan cetak Surat Bukti Reservasi Resmi (`/booking/cetak/{code}`).
6. Layanan *Live Chat* dua arah antara pelanggan terdaftar dan petugas perpustakaan.
7. Panel Pegawai (Admin/Petugas) yang mencakup *dashboard* KPI, antrean verifikasi anti-bentrok, inbox chat (termasuk fitur memulai chat baru), pemantauan okupansi ruangan, serta laporan rekapitulasi harian/mingguan/bulanan/tahunan/kustom siap cetak PDF.
8. Modul manajemen anggota admin dan pengaturan peran (*RBAC*) eksklusif untuk **Super Admin** (`/admin/users`).

### 1.4.3 Target Pengguna

Sistem memisahkan hak akses ke dalam empat kelompok pengguna:

- **Tamu / Publik:** Pengunjung tanpa akun yang melihat katalog, mengecek slot jadwal, melacak kode reservasi, atau mencetak bukti.
- **Pelanggan Terdaftar:** Masyarakat, mahasiswa, perwakilan komunitas, atau instansi yang masuk ke portal pelanggan untuk mengajukan reservasi, mengelola profil dengan OTP, melihat riwayat pribadi, dan mengirim pesan *Live Chat*.
- **Admin / Petugas:** Pegawai pengelola yang memverifikasi permohonan, membalas *Live Chat*, memantau status ruangan, dan mencetak laporan rekapitulasi.
- **Super Admin:** Administrator tertinggi yang memiliki seluruh akses operasional Admin ditambah kendali penuh atas penambahan, pembaruan peran, reset kata sandi, dan penghapusan akun pengguna staf.

## 1.5 Keuntungan yang Diharapkan

Penerapan sistem ini setelah tahap *deployment* dan uji penerimaan pengguna (*User Acceptance Testing* / UAT) diharapkan menghasilkan beberapa keuntungan kualitatif berikut (besaran persentase efisiensi waktu belum ditetapkan karena aplikasi belum diukur di lingkungan operasional resmi):

1. **Peningkatan keterbukaan informasi:** Informasi fasilitas, kapasitas, jam layanan, dan slot yang sudah terisi dapat dilihat publik tanpa harus menghubungi petugas secara manual terlebih dahulu.
2. **Penurunan risiko kesalahan penjadwalan:** Validasi terpusat pada sisi *server* menolak pengajuan di hari Jumat, akhir pekan untuk ruangan tertentu, jam istirahat kustom, dan jadwal yang beririsan.
3. **Kerapian administrasi dan jejak audit:** Seluruh berkas lampiran, catatan penolakan/persetujuan, dan identitas verifikator (pada skema `booking_perpus`) tersimpan terstruktur dalam satu basis data relasional.
4. **Kemudahan pelaporan manajerial:** Filter laporan per periode, ruangan, dan status menghasilkan dokumen cetak resmi tanpa proses rekapitulasi ulang dari arsip kertas.
5. **Pengurangan ketergantungan pada komunikasi tidak terstruktur:** Pertanyaan calon peminjam terhubung langsung dengan identitas akun pelanggan di inbox *Live Chat* panel admin.

## 1.6 Perencanaan Aktivitas Secara Umum

Perencanaan proyek disusun mengikuti kalender akademik 15 minggu mata kuliah Proyek Sistem Informasi (berdasarkan materi pertemuan `0691-P01` sampai `0691-P12-15`):

*Tabel 1.1 Rencana Aktivitas Proyek Selama 15 Minggu*

| Minggu | Fase / Agenda Perkuliahan | Aktivitas Utama Tim | Luaran (*Deliverable*) |
|---:|---|---|---|
| 1 | Pengantar PSI & Pembentukan Tim | Memahami konsep proyek, SDLC, manajemen proyek TI, dan membentuk tim serta peran. | Daftar tim dan topik proyek |
| 2 | Pembahasan *Capstone Project* | Menelaah pedoman *Capstone*, sistematika makalah, rubrik penilaian, dan studi kasus Perpustakaan Kota Bogor. | Kerangka judul & studi kasus |
| 3 | Bimbingan Proposal (Bab I) | Menyusun *Project Charter*: latar belakang, permasalahan, tujuan, deskripsi produk, keuntungan, dan jadwal. | Draf Bab I *Project Charter* |
| 4 | Review dan Presentasi Tahap 1 | Mempresentasikan konsep awal Bab I di hadapan dosen pembimbing dan mencatat revisi. | Revisi Bab I *Project Charter* |
| 5 | Bimbingan Tahap 2 (Bab II) | Menentukan metode *Waterfall*, analisis kebutuhan, dan perancangan arsitektur serta basis data. | Draf awal Bab II (2.1 & Desain) |
| 6 | Bimbingan Tahap 3 (Bab II) | Melanjutkan perancangan alur (*Flowchart*, *Activity*, *Use Case*), implementasi modul inti web. | Diagram perancangan & modul inti |
| 7 | Bimbingan Tahap 4 (Bab II) | Menyelesaikan integrasi fitur autentikasi, reservasi, panel admin, *Live Chat*, dan laporan. | Aplikasi fungsional tahap lokal |
| 8 | Belajar Mandiri | Evaluasi kelengkapan Bab I dan Bab II, penyesuaian sistematika, serta pengumpulan progres melalui tautan tugas. | Laporan progres Bab I dan II |
| 9 | Bimbingan Tahap 5 (STLC) | Perencanaan pengujian (*Test Planning*) dan penyusunan skenario serta kasus uji Unit/Feature. | Dokumen rencana & skenario uji |
| 10 | Bimbingan Tahap 6 (STLC) | Eksekusi pengujian otomatis PHPUnit dan pencatatan hasil uji beserta batasan cakupan. | Log hasil uji PHPUnit |
| 11 | Bimbingan Pra Presentasi | Menyusun materi presentasi berkonsep COVID (*Content, Visual, Delivery*) dan media poster/flyer. | Slide presentasi, poster, flyer |
| 12-15 | Presentasi Akhir *Capstone* | Presentasi model *Hybrid Academic-Professional*, demonstrasi sistem langsung, tanya jawab, dan penyerahan laporan akhir. | Makalah final, Manual Book, demo |

*Tabel 1.2 Pembagian Peran Anggota Kelompok*

| No | Nama Anggota | NIM | Peran *(isi sesuai kesepakatan tim)* |
|---:|---|---|---|
| 1 | Adam Bayu Saputra | 19232307 | [System Analyst / Programmer / UI/UX / QA] |
| 2 | Azriel Fikri Saputra | 19230873 | [System Analyst / Programmer / UI/UX / QA] |
| 3 | Muhammad Alif Riswandi | 19240451 | [System Analyst / Programmer / UI/UX / QA] |
| 4 | Muhammad Nabil Indrawan | 19240440 | [System Analyst / Programmer / UI/UX / QA] |
| 5 | Muhammad Zahran Sanjaya | 19240482 | [System Analyst / Programmer / UI/UX / QA] |

---

# BAB II PROJECT REPORT

## 2.1 Metode Pengembangan Perangkat Lunak

Pengembangan aplikasi ini menggunakan **Model *Waterfall*** (*Classic Life Cycle*) dalam kerangka *System Development Life Cycle* (SDLC). Model *Waterfall* dipilih karena seluruh kebutuhan fungsional inti, entitas ruangan (empat fasilitas resmi), peran pengguna (Tamu, Pelanggan, Admin/Petugas, Super Admin), serta aturan jam operasional gedung telah terdefinisi dengan jelas sejak tahap awal perancangan.

Pendekatan sekuensial *Waterfall* memberikan beberapa keunggulan praktis untuk proyek berdurasi satu semester:
1. Setiap tahap menghasilkan keluaran tertulis dan artefak terukur (spesifikasi kebutuhan, diagram perancangan, kode program, hasil pengujian STLC, dan dokumentasi pengguna) sebelum berlanjut ke tahap berikutnya.
2. Urutan kerja yang terstruktur memudahkan pemantauan progres mingguan pada sesi bimbingan dosen pembimbing (minggu ke-3 sampai minggu ke-11).
3. Kesalahan desain basis data maupun aturan validasi jadwal dapat dicegah lebih awal pada tahap analisis dan perancangan sebelum diimplementasikan menjadi kode.

## 2.2 Tahap Pengembangan Perangkat Lunak

Tahap kerja proyek dilaksanakan mengikuti enam fase berikut: (1) Analisis Kebutuhan, (2) Desain Sistem, (3) Implementasi, (4) Pengujian dengan pendekatan STLC, (5) Evaluasi dan Revisi, serta (6) Dokumentasi.

### 2.2.1 Analisis Kebutuhan

Pengumpulan kebutuhan dilakukan melalui observasi alur layanan peminjaman ruangan publik pada Perpustakaan dan Galeri Kota Bogor serta penelaahan kebijakan jam layanan gedung. Pemangku kepentingan (*stakeholder*) utama terdiri atas masyarakat/komunitas peminjam, petugas pengelola fasilitas (Admin/Petugas), pimpinan/administrator utama (Super Admin), dan dosen pembimbing selaku penjamin kualitas metodologis proyek.

*Tabel 2.1 Kebutuhan Fungsional Sistem*

| Kode | Kebutuhan Fungsional | Aktor Utama |
|---|---|---|
| KF-01 | Menampilkan katalog 4 fasilitas aktif lengkap dengan foto, lantai, kapasitas, dan daftar perlengkapan. | Tamu, Pelanggan |
| KF-02 | Menampilkan status ketersediaan slot jam *real-time* (`08:00-15:00 WIB`) per tanggal dan ruangan. | Tamu, Pelanggan |
| KF-03 | Menyediakan registrasi pelanggan, login email/sandi, Google OAuth 2.0, serta reset/ubah sandi OTP 6 digit. | Pelanggan, Admin |
| KF-04 | Memproses pengajuan reservasi dengan validasi hari Jumat libur, akhir pekan ruangan tertentu, jeda istirahat, anti-bentrok, dan unggah lampiran opsional (PDF/JPG/PNG maks. 10 MB). | Pelanggan |
| KF-05 | Menyediakan cek status via kode reservasi, riwayat pemesanan, notifikasi status, dan cetak Surat Bukti Reservasi Resmi. | Tamu, Pelanggan |
| KF-06 | Menyediakan fitur *Live Chat* konsultasi dua arah beserta status baca (`is_read`) dan fitur mulai chat baru oleh admin. | Pelanggan, Admin |
| KF-07 | Menyediakan *dashboard* KPI, verifikasi persetujuan/penolakan anti-bentrok, penandaan selesai/batal, dan catatan admin. | Admin, Super Admin |
| KF-08 | Menyediakan pemantauan okupansi ruangan dan laporan rekapitulasi periodik (harian, mingguan, bulanan, tahunan, kustom) siap cetak PDF. | Admin, Super Admin |
| KF-09 | Menyediakan manajemen akun pengguna staf dan pengaturan peran RBAC dengan proteksi anti-hapus diri sendiri serta Super Admin terakhir. | Super Admin |

*Tabel 2.2 Kebutuhan Non-Fungsional Sistem*

| Kode | Aspek | Spesifikasi Kebutuhan |
|---|---|---|
| KNF-01 | Keamanan | Hash kata sandi *Bcrypt*, proteksi CSRF bawaan Laravel, middleware RBAC (`auth` dan `EnsureAdmin`), Google reCAPTCHA pada formulir login, serta OTP 6 digit berlaku 10 menit. |
| KNF-02 | Integritas Data | Relasi *Foreign Key* antar tabel pada MySQL mode *strict* (`utf8mb4_unicode_ci`) dan pencegahan *SQL injection* melalui Eloquent ORM. |
| KNF-03 | Kemudahan Pakai | Antarmuka responsif untuk layar desktop dan ponsel, dukungan tema terang/gelap, serta umpan balik validasi yang spesifik. |
| KNF-04 | Keterpeliharaan | Arsitektur MVC dengan pemisahan layanan bisnis, pengelolaan versi kode menggunakan Git dan GitHub (`Rykina/booking-perpus`), serta pengujian otomatis PHPUnit. |

### 2.2.2 Desain Sistem

#### a. Teknologi, *Tools*, dan Arsitektur Sistem

Aplikasi menerapkan pola arsitektur **MVC (*Model-View-Controller*)** dengan tambahan lapisan layanan pada Laravel 10. Lapisan presentasi (*client*) dirender menggunakan Laravel Blade, CSS3 (`public/css/style.css`), dan JavaScript ES6+ (`public/js/app.js`) yang memanggil API JSON melalui Fetch API. Lapisan logika (*backend*) mengelola *routing*, middleware otorisasi, *controller*, aturan jadwal, dan autentikasi. Lapisan data menggunakan MySQL melalui Eloquent ORM dan penyimpanan berkas lampiran di direktori `storage/app/public/attachments`.

*Tabel 2.3 Spesifikasi Teknologi dan Tools Pengembangan*

| No | Kategori | Teknologi dan Spesifikasi | Fungsi Utama |
|---:|---|---|---|
| 1 | *Frontend* (UI) | HTML5, CSS3 (`style.css`), Laravel Blade, Plus Jakarta Sans | Struktur semantik, formulir reservasi, tata letak responsif, dan mode terang/gelap. |
| 2 | *Frontend* (Interaktif) | JavaScript ES6+ (`app.js`), Fetch API, `localStorage` | Validasi awal formulir, modal dinamis, cek slot `/api/room-slots`, dan sinkronisasi riwayat. |
| 3 | *Backend* | PHP 8.3.11 (lingkungan lokal aktif), Laravel 10.50.3 | Arsitektur MVC, routing, autentikasi, RBAC, API JSON, dan Eloquent ORM. |
| 4 | Keamanan & Integrasi | `laravel/socialite`, `guzzlehttp/guzzle` (`^7.2`), reCAPTCHA, OTP 6 digit | Login Google OAuth 2.0, anti-bot form login, dan verifikasi OTP via email. |
| 5 | DBMS | MySQL 8.0 (`pdo_mysql`, `utf8mb4_unicode_ci`, *strict mode*) | Penyimpanan data relasional terstruktur. |
| 6 | *Code Editor* | Antigravity | Pengkodean, navigasi proyek, serta terminal Artisan/Git/PHPUnit. |
| 7 | *Version Control* | Git dan GitHub (`Rykina/booking-perpus`) | Pencatatan riwayat perubahan (*commit*/*branch*) dan kolaborasi tim. |
| 8 | Desain UI | *Code-First UI Design* | Perancangan antarmuka langsung pada kode Blade, CSS3, dan JS tanpa prototipe Figma terpisah. |

#### b. Perancangan Alur Sistem

Tiga diagram berikut memodelkan alur proses reservasi, interaksi aktor, dan tanggung jawab fungsional sistem berdasarkan dokumentasi acuan `booking_perpus`.

![Gambar 2.1 Flowchart Alur Reservasi Fasilitas](diagrams/gambar_2_1_flowchart_reservasi.png)

*Gambar 2.1 Flowchart Alur Reservasi Fasilitas Perpustakaan dan Galeri Kota Bogor.*

Alur pada Gambar 2.1 dimulai ketika pengunjung membuka `/beranda`, memilih salah satu dari empat fasilitas, dan memantau ketersediaan slot melalui `/api/room-slots`. Sebelum mengisi formulir pengajuan, sistem memeriksa status login pelanggan terdaftar (sesuai desain acuan terautentikasi). Pengajuan yang masuk divalidasi terhadap hari Jumat libur, aturan akhir pekan `RMM-01`/`RRP-01`, rentang jam `08:00-15:00 WIB`, jeda istirahat `12:00-13:00 WIB` untuk mode jam kustom, dan deteksi bentrok jadwal terhadap booking berstatus `menunggu` atau `disetujui`. Booking yang lolos disimpan dengan status `menunggu` untuk diverifikasi Admin/Petugas menjadi `disetujui` (dengan pengecekan bentrok final) atau `ditolak`, lalu pemohon dapat mencetak Surat Bukti Reservasi Resmi (`/booking/cetak/{code}`).

![Gambar 2.2 Activity Diagram Proses Reservasi Fasilitas](diagrams/gambar_2_2_activity_diagram.png)

*Gambar 2.2 Activity Diagram Proses Reservasi Fasilitas.*

Gambar 2.2 membagi tanggung jawab aktivitas ke dalam tiga *swimlane*: **Pemohon / Pelanggan**, **Sistem (Aplikasi Web Laravel)**, dan **Admin / Petugas**. Pemisahan ini memperlihatkan kapan validasi otomatis berjalan di sisi sistem dan kapan keputusan verifikasi akhir dilakukan oleh petugas.

![Gambar 2.3 Use Case Diagram Sistem Informasi Reservasi Fasilitas](diagrams/gambar_2_3_use_case_diagram.png)

*Gambar 2.3 Use Case Diagram Sistem Informasi Reservasi Fasilitas.*

Gambar 2.3 memetakan empat aktor sistem (Tamu/Pengunjung Publik, Pelanggan Terdaftar sebagai pewarisan dari Tamu, Admin/Petugas, dan Super Admin sebagai pewarisan dari Admin/Petugas) beserta relasi `<<include>>` pada validasi jadwal dan pembuatan kode booking serta `<<extend>>` pada pencetakan surat bukti dan reset kata sandi OTP email.

#### c. Perancangan Basis Data

Basis data acuan dokumentasi (`booking_perpus`, tersedia pada peladen MySQL 8.0 lokal) dirancang dengan normalisasi penuh **1NF, 2NF, 3NF hingga BCNF** menggunakan **10 tabel inti** dan kode *Primary Key* terstruktur non-*auto-increment*. Pemisahan atribut multi-nilai perlengkapan ruangan ke tabel `facilities` dan tabel relasi M:N `room_facilities` menghilangkan redundansi dan memenuhi *First Normal Form* (1NF), sedangkan pencatatan jejak perubahan status ke tabel `booking_status_logs` memisahkan histori transaksi dari entitas utama `bookings`.

![Gambar 2.4 ERD Notasi Chen Basis Data booking_perpus](diagrams/gambar_2_4_erd.png)

*Gambar 2.4 Entity Relationship Diagram (ERD) Notasi Chen Basis Data `booking_perpus`.*

*Tabel 2.4 Standar Kode Primary Key Terstruktur (`booking_perpus`)*

| Tabel | Kolom PK | Tipe Data | Format Kode | Contoh Nilai |
|---|---|---|---|---|
| `users` | `user_id` | `varchar(16)` | `SAD-XXXX` / `ADM-XXXX` / `USR-XXXX` | `SAD-0001`, `ADM-0001`, `USR-0001` |
| `facility_categories` | `category_code` | `varchar(15)` | `KAT-XXX` | `KAT-RNG`, `KAT-OUT` |
| `rooms` | `room_code` | `varchar(15)` | Kode fasilitas | `AUD-01`, `RMM-01`, `RRP-01`, `LOB-01` |
| `facilities` | `facility_code` | `varchar(15)` | `FSL-XXX` | `FSL-001`, `FSL-002` |
| `room_facilities` | `room_facility_id` | `varchar(20)` | `RFS-XXXX` | `RFS-0001`, `RFS-0002` |
| `bookings` | `booking_code` | `varchar(25)` | `BKG-YYYYMMDD-XXX` | `BKG-20261110-001` |
| `booking_status_logs` | `status_log_id` | `varchar(20)` | `LOG-YYYYMMDD-XXXX` | `LOG-20261110-0001` |
| `chat_conversations` | `conversation_id` | `varchar(16)` | `CHT-XXXX` | `CHT-0001` |
| `chat_messages` | `message_id` | `varchar(20)` | `MSG-XXXXX` | `MSG-00001` |
| `password_reset_tokens` | `email` | `varchar(120)` | Email terdaftar (FK ke `users.email`) | `budi.pratama@gmail.com` |

*Tabel 2.5 Struktur 10 Tabel Inti Basis Data `booking_perpus` (1NF hingga 3NF/BCNF)*

| No | Tabel | Primary Key | Foreign Keys | Kolom Inti Lainnya |
|---:|---|---|---|---|
| 1 | `users` | `user_id` | - | `name`, `email`, `google_id`, `identity_number`, `phone_number`, `avatar`, `role`, `email_verified_at`, `password`, `remember_token`, timestamps |
| 2 | `facility_categories` | `category_code` | - | `slug`, `name`, `description`, timestamps |
| 3 | `rooms` | `room_code` | `category_code` | `name`, `floor`, `capacity`, `description`, `image`, `status`, timestamps |
| 4 | `facilities` | `facility_code` | - | `facility_name` (Unique), timestamps |
| 5 | `room_facilities` | `room_facility_id` | `room_code`, `facility_code` | timestamps (kombinasi `room_code` + `facility_code` unik) |
| 6 | `bookings` | `booking_code` | `user_id`, `room_code`, `verified_by_user_id` | `booking_date`, `end_date`, `start_time`, `end_time`, `participant_count`, `purpose`, `attachment`, `status`, `admin_notes`, `verified_at`, timestamps |
| 7 | `booking_status_logs` | `status_log_id` | `booking_code`, `actor_user_id` | `previous_status`, `new_status`, `notes`, `created_at` |
| 8 | `chat_conversations` | `conversation_id` | `user_id` | `status`, `last_message_at`, timestamps |
| 9 | `chat_messages` | `message_id` | `conversation_id`, `sender_user_id` | `message`, `is_read`, timestamps |
| 10 | `password_reset_tokens` | `email` | `email` (`users.email`) | `token`, `created_at` |

*(Catatan: Selain 10 tabel inti tersebut, Laravel menyimpan 3 tabel utilitas bawaan yaitu `migrations`, `failed_jobs`, dan `personal_access_tokens`. Spesifikasi rinci panjang byte per kolom tersedia pada dokumen `docs/DOKUMENTASI_BAB_2_MAKALAH.md`.)*

> **Catatan Keselarasan Basis Kode dan Lingkungan Lokal:** Pada komputer pengembangan lokal saat penyusunan makalah ini, terdapat dua basis data MySQL yang berdampingan. Basis data **`booking_perpus`** (10 tabel inti ternormalisasi 1NF hingga 3NF/BCNF, berisi 5 akun sampel, 2 kategori, 4 ruangan, 23 item perlengkapan, dan 24 relasi `room_facilities`) menjadi acuan seluruh diagram dan dokumentasi pada makalah ini. Sementara itu, salinan repositori kerja aktif **`Booking Ruangan Perpus (2)`** menggunakan konfigurasi `.env` menuju basis data **`db_booking_ruangan_perpus`** (telah dimigrasi dan di-*seed* dengan 8 berkas migrasi, 5 akun sampel, dan 4 ruangan ber-PK UUID `char(36)`). Perbedaan kedua snapshot dirangkum secara terbuka pada Tabel 2.6.

*Tabel 2.6 Perbandingan Skema `booking_perpus` dan Snapshot Repositori `db_booking_ruangan_perpus`*

| Aspek | Basis Data Acuan `booking_perpus` | Snapshot Workspace `db_booking_ruangan_perpus` |
|---|---|---|
| Jumlah Tabel Inti | 10 tabel inti (1NF hingga 3NF/BCNF) + 3 utilitas Laravel | 6 tabel domain/auth (`users`, `rooms`, `bookings`, `chat_conversations`, `chat_messages`, `password_reset_tokens`) + 3 utilitas Laravel (total 9 tabel hasil migrasi termasuk `migrations`) |
| Format Primary Key | Kode terstruktur (`SAD-0001`, `AUD-01`, `BKG-YYYYMMDD-001`) | UUID `char(36)` + kolom unik `booking_code` (`BKG-YYYYMMDD-XXXXX`) |
| Perlengkapan Ruangan | Dipisah ke `facilities` & `room_facilities` | Disimpan sebagai kolom teks `rooms.facilities` |
| Audit Log Status | Tabel terpisah `booking_status_logs` & `verified_by_user_id` | Tidak ada tabel log terpisah; catatan disimpan di `bookings.admin_notes` |
| Middleware `POST /booking` | Wajib login (`auth`) sesuai diagram alur | Belum memakai middleware `auth` pada `routes/web.php` (mendukung *fallback* `User::firstOrCreate`) |
| Hasil PHPUnit Terverifikasi | 79 test, 330 assertions (`docs/diagrams/phpunit_summary.png`) | 64 test, 211 assertions (eksekusi langsung pada PHP 8.3.11) |

*Tabel 2.7 Kebijakan Hari dan Jam Operasional per Fasilitas*

| Kode | Fasilitas | Kapasitas | Senin sampai Kamis | Jumat | Sabtu sampai Minggu | Jeda Istirahat (Mode Kustom) |
|---|---|---:|---|---|---|---|
| `AUD-01` | Auditorium | 72 orang | 08:00-15:00 WIB | Libur | 08:00-15:00 WIB | 12:00-13:00 WIB |
| `LOB-01` | Lobi Luar | 50 orang | 08:00-15:00 WIB | Libur | 08:00-15:00 WIB | 12:00-13:00 WIB |
| `RMM-01` | Ruang Multimedia | 30 orang | 08:00-15:00 WIB | Libur | Tutup Akhir Pekan | 12:00-13:00 WIB |
| `RRP-01` | Ruang Rapat | 16 orang | 08:00-15:00 WIB | Libur | Tutup Akhir Pekan | 12:00-13:00 WIB |

#### d. Matriks Hak Akses Pengguna (*Role-Based Access Control*)

*Tabel 2.8 Matriks Hak Akses Pengguna Sistem*

| No | Modul / Endpoint Utama | Tamu | Pelanggan (`customer`/`user`) | Admin / Petugas | Super Admin |
|---:|---|---|---|---|---|
| 1 | Beranda & katalog fasilitas (`GET /beranda`) | Ya | Ya | Ya | Ya |
| 2 | Cek slot jadwal *real-time* (`GET /api/room-slots`) | Ya | Ya | Ya | Ya |
| 3 | Pengajuan reservasi (`POST /booking`) | Tidak* | Ya | Ya | Ya |
| 4 | Cek status, riwayat & cetak bukti (`/cek-booking`, `/riwayat`, `/booking/cetak/{code}`) | Ya | Ya | Ya | Ya |
| 5 | Jendela notifikasi (`/api/customer-notifications`) | Terbatas** | Ya | Tidak | Tidak |
| 6 | Registrasi, login pelanggan & Google OAuth | Ya | Ya | Dialihkan | Dialihkan |
| 7 | Lupa & reset kata sandi OTP email (`/lupa-password`, `/verifikasi-otp`) | Ya | Ya | Ya | Ya |
| 8 | Portal pelanggan, edit profil OTP & *Live Chat* (`/pelanggan`, `/chat/*`) | Tidak | Ya | Dialihkan / via inbox | Dialihkan / via inbox |
| 9 | Login panel pegawai (`/admin/login` + reCAPTCHA) | Tidak | Ditolak | Ya | Ya |
| 10 | Dashboard KPI, verifikasi booking, inbox chat, ruangan, laporan PDF (`/admin/*`) | Tidak | Tidak | Ya | Ya |
| 11 | Kelola anggota admin & peran RBAC (`/admin/users`) | Tidak | Tidak | Tidak | **Ya (Eksklusif)** |

*\*Sesuai rancangan acuan `booking_perpus`, pengajuan mewajibkan login pelanggan. Pada snapshot repositori `Booking Ruangan Perpus (2)`, rute `POST /booking` belum diberi middleware `auth` sehingga menjadi salah satu poin penyelarasan pada Subbab 2.2.5. \*\*Tamu hanya melihat kode reservasi yang tersimpan di `localStorage` peramban.*

### 2.2.3 Implementasi

Seluruh modul inti telah dibangun dan dijalankan pada lingkungan pengembangan lokal (`pre-deployment`). Berikut ringkasan implementasi antarmuka dan fitur utama beserta tangkapan layar aktual dari folder `docs/screenshots/`.

1. **Halaman Utama (`GET /beranda`):** Memuat navigasi utama, *hero section* profil layanan Perpustakaan dan Galeri Kota Bogor, tombol pintasan reservasi dan pengecekan slot, serta ringkasan keunggulan layanan.

![Gambar 2.5 Halaman Utama](screenshots/gambar_2_5_halaman_utama.png)

*Gambar 2.5 Antarmuka Halaman Utama Sistem (`/beranda`).*

2. **Katalog dan Informasi Fasilitas (`#fasilitas`):** Menampilkan empat kartu fasilitas aktif (`AUD-01`, `LOB-01`, `RMM-01`, `RRP-01`) lengkap dengan galeri foto, kategori layanan, kapasitas, perlengkapan utama, dan tombol detail ruangan.

![Gambar 2.6 Informasi Fasilitas](screenshots/hasil_informasi_fasilitas.png)

*Gambar 2.6 Antarmuka Katalog dan Informasi Fasilitas (`#fasilitas`).*

3. **Autentikasi Pelanggan (`/pelanggan/login` dan `/pelanggan/daftar`):** Memisahkan halaman login publik (email/kata sandi, Google OAuth 2.0, reCAPTCHA, dan lupa kata sandi OTP) dari halaman login pegawai (`/admin/login`).

![Gambar 2.7 Login Pelanggan](screenshots/hasil_login_pelanggan.png)

*Gambar 2.7 Antarmuka Login Pelanggan (`/pelanggan/login`).*

![Gambar 2.7b Registrasi Pelanggan](screenshots/hasil_registrasi_pelanggan.png)

*Gambar 2.7b Antarmuka Registrasi Pelanggan (`/pelanggan/daftar`).*

4. **Formulir Modal Reservasi:** Menyinkronkan data profil akun pemohon, menyediakan pilihan fasilitas, tanggal mulai hari ini atau mendatang, mode durasi (*Pilih Jam Sendiri* atau *Satu Hari Penuh*), jumlah peserta, keperluan, dan unggah lampiran opsional (JPG/PNG/PDF maks. 10 MB).

![Gambar 2.8 Formulir Reservasi](screenshots/gambar_2_6_formulir_reservasi.png)

*Gambar 2.8 Antarmuka Formulir Modal Reservasi Fasilitas.*

5. **Pemeriksaan Jadwal dan Slot *Real-Time*:** Memanggil `/api/room-slots` untuk menampilkan kalender tujuh hari dan status blok jam operasional (`Kosong`, `Menunggu`, `Penuh`, `Istirahat`, dan `Libur`).

![Gambar 2.9 Ketersediaan Jadwal](screenshots/hasil_ketersediaan_jadwal.png)

*Gambar 2.9 Antarmuka Pemeriksaan Jadwal dan Ketersediaan Slot.*

6. **Verifikasi Pengajuan Admin (`/admin/bookings`):** Memungkinkan penyaringan status, pencarian kata kunci, peninjauan lampiran, persetujuan anti-bentrok, penolakan dengan catatan, serta penyelesaian kegiatan.

![Gambar 2.10 Verifikasi Admin](screenshots/hasil_verifikasi_admin.png)

*Gambar 2.10 Antarmuka Kelola dan Verifikasi Reservasi Admin (`/admin/bookings`).*

7. **Layanan *Live Chat* (`/admin/chats`):** Mendukung komunikasi dua arah antara pelanggan dan petugas, indikator pesan belum dibaca (`is_read`), pencarian pengguna, dan pembuatan percakapan baru secara proaktif.

![Gambar 2.11 Live Chat](screenshots/hasil_live_chat.png)

*Gambar 2.11 Antarmuka Layanan Live Chat Admin (`/admin/chats`).*

8. **Dashboard Admin dan Super Admin (`/admin/dashboard` dan `/admin/users`):** Menampilkan KPI pengajuan, jadwal hari ini, antrean verifikasi cepat, dan pratinjau chat. Super Admin memiliki menu tambahan **Kelola Admin** untuk CRUD pengguna staf dan peran RBAC.

![Gambar 2.12 Dashboard Admin](screenshots/gambar_2_7_dashboard_admin.png)

*Gambar 2.12 Antarmuka Dashboard Admin (`/admin/dashboard`).*

![Gambar 2.13 Dashboard Super Admin](screenshots/gambar_2_8_dashboard_super_admin.png)

*Gambar 2.13 Antarmuka Dashboard Super Admin (`/admin/dashboard`).*

![Gambar 2.13b Kelola Admin](screenshots/gambar_2_8b_kelola_admin_super_admin.png)

*Gambar 2.13b Antarmuka Manajemen Anggota Admin Khusus Super Admin (`/admin/users`).*

9. **Statistik dan Laporan Rekapitulasi (`/admin/reports`):** Menyajikan filter periode harian, mingguan, bulanan, tahunan, dan kustom beserta statistik peserta per ruangan dan tampilan cetak resmi PDF (`/admin/reports/print`).

![Gambar 2.14 Statistik dan Laporan](screenshots/hasil_statistik_laporan.png)

*Gambar 2.14 Antarmuka Statistik dan Laporan Rekapitulasi (`/admin/reports`).*

### 2.2.4 Pengujian (*Testing*) dengan Pendekatan STLC

Sesuai arahan materi minggu ke-9 dan ke-10 (`0691-P09.pdf` dan `0691-P10.pdf`), pengujian dilaksanakan mengikuti empat tahapan ***Software Testing Life Cycle* (STLC)** yang selaras dengan mata kuliah *Software Quality Assurance*:

1. **Perencanaan Pengujian (*Test Planning*):** Menetapkan cakupan pengujian otomatis berbasis **PHPUnit 10** dalam dua lapisan: *Unit Testing* (logika aturan bisnis terisolasi) dan *Feature Testing* (integrasi rute HTTP, middleware RBAC, validasi input, API JSON, database, dan tampilan cetak).
2. **Desain Skenario dan Kasus Uji (*Test Case Design*):** Menyusun kasus uji positif dan negatif untuk seluruh modul inti sistem sebagaimana dirangkum pada Tabel 2.9, 2.10, dan 2.11.
3. **Pelaksanaan Pengujian (*Test Execution*):** Menjalankan perintah `php artisan test --testsuite=Unit --compact`, `php artisan test --testsuite=Feature --compact`, dan `php artisan test --compact`.
4. **Pencatatan Hasil Uji (*Test Reporting*):** Mendokumentasikan jumlah *test*, *assertion*, durasi, status kelulusan, dan batasan cakupan pengujian secara transparan.

*Tabel 2.9 Rencana Pengujian Sistem (Test Plan STLC)*

| No | Area Pengujian | Lapisan Uji | Tujuan Pengujian |
|---:|---|---|---|
| 1 | Aturan jadwal & *overlap* | Unit | Memastikan hari Jumat libur, aturan akhir pekan `RMM-01`/`RRP-01`, batas `08:00-15:00`, jeda `12:00-13:00`, dan deteksi irisan jam bekerja tepat. |
| 2 | Validasi reCAPTCHA | Unit | Memastikan rule `Recaptcha` menerima token valid, menolak token gagal (via `Http::fake()`), dan widget tampil pada form login. |
| 3 | Autentikasi, Google OAuth & OTP Profil | Feature | Memastikan registrasi, login, callback OAuth baru/lama, dan ganti kata sandi OTP profil berjalan sesuai aturan keamanan. |
| 4 | Reservasi, slot API & verifikasi admin | Feature | Memastikan penyimpanan booking, penolakan bentrok, persetujuan anti-bentrok final, dan pembaruan status tercatat di database. |
| 5 | RBAC lintas peran, *Live Chat*, dashboard & laporan | Feature | Memastikan pembatasan akses 4 peran, pengiriman/pembacaan pesan, akurasi angka KPI, serta cetak laporan dan surat bukti valid. |

*Tabel 2.10 Hasil Unit Testing PHPUnit (Acuan `booking_perpus`)*

| No | Fungsi / Aturan | Skenario yang Diuji | Hasil yang Diharapkan | Status |
|---:|---|---|---|---|
| 1 | Libur layanan Jumat | Validasi hari Jumat tutup pada seluruh fasilitas | `is_open = false` dan error pada `booking_date` | Lulus |
| 2 | Tutup akhir pekan | Validasi Sabtu/Minggu untuk Multimedia/Rapat vs Auditorium/Lobi | `RMM-01`/`RRP-01` ditolak; `AUD-01`/`LOB-01` lolos | Lulus |
| 3 | Batas jam layanan | Validasi jam `< 08:00`, `> 15:00`, serta jam selesai `<=` mulai | Validasi ditolak pada `end_time` / `start_time` | Lulus |
| 4 | Jeda istirahat | Validasi jam kustom `11:00-13:00` vs sesi terpisah & *Full Day* | Kustom bentrok ditolak; sesi terpisah & *Full Day* valid | Lulus |
| 5 | Deteksi bentrok jam | `hasTimeOverlap()` pada jam beririsan vs bersebelahan | Beririsan = `true`; bersebelahan = `false` | Lulus |
| 6 | Validasi reCAPTCHA | Rule `Recaptcha` via `Http::fake()` & tampilan form login | Token valid lolos; invalid ditolak; widget tampil | Lulus |

*Tabel 2.11 Hasil Feature Testing PHPUnit (Acuan `booking_perpus`)*

| No | Modul / Fitur | Skenario yang Diuji | Hasil yang Diharapkan | Status |
|---:|---|---|---|---|
| 1 | Registrasi dan Login | Daftar pelanggan, login email/sandi, dan ubah sandi OTP profil | Akun terdaftar & login berhasil; kredensial salah ditolak | Lulus |
| 2 | Google OAuth | Redirect dan callback akun baru maupun akun lama | Redirect berhasil; akun baru dibuat tanpa duplikasi | Lulus |
| 3 | Reservasi | Pengajuan valid, data tidak lengkap, dan akses tanpa login | Data valid terbit `BKG-*`; data invalid & Tamu ditolak | Lulus |
| 4 | Ketersediaan Jadwal | Cek slot `/api/room-slots` & tolak jadwal bentrok | Status akurat; jadwal bentrok ditolak (422) | Lulus |
| 5 | Jam Operasional | Validasi Jumat, akhir pekan `RMM`/`RRP`, jam layanan, istirahat | Pelanggaran ditolak; jadwal sesuai aturan diterima | Lulus |
| 6 | Verifikasi | Persetujuan/penolakan admin & cegah setujui bentrok | Status & log audit tercatat; bentrok final ditolak | Lulus |
| 7 | Hak Akses (RBAC) | Pembatasan akses Tamu, Pelanggan, Admin, Super Admin | Setiap peran hanya mengakses rute yang diizinkan | Lulus |
| 8 | *Live Chat* | Kirim pesan, balasan admin, status terbaca, tolak pesan kosong | Pesan tersimpan, `is_read` terbarui, kosong ditolak | Lulus |
| 9 | Dashboard | Ketepatan angka KPI pengajuan, jadwal hari ini, pesan baru | Angka dashboard cocok dengan isi database | Lulus |
| 10 | Laporan & Bukti | Filter laporan, cetak laporan dinas, cek status, cetak bukti | Laporan periode, `/booking/cetak`, dan lampiran valid | Lulus |

*Tabel 2.12 Rekapitulasi Eksekusi Pengujian Otomatis PHPUnit*

| Lingkungan / Suite Pengujian | Unit Test | Feature Test | Total Gabungan | Status |
|---|---|---|---|---|
| Acuan Dokumentasi `booking_perpus` (PHP 8.1.10, bukti `phpunit_summary.png`) | 12 test (53 assertions, 0,72 dtk) | 67 test (277 assertions, 6,67 dtk) | **79 test (330 assertions, 6,25 dtk)** | Lulus |
| Snapshot Workspace `Booking Ruangan Perpus (2)` / `db_booking_ruangan_perpus` (PHP 8.3.11, verifikasi langsung) | 6 test (11 assertions, 0,77 dtk) | 58 test (200 assertions) | **64 test (211 assertions, 40,74 dtk)** | Lulus |

**Batasan Cakupan Pengujian:** Kelulusan seluruh skenario PHPUnit tidak berarti 100% seluruh kondisi produksi telah diuji. Batasan pengujian meliputi: (1) simulasi Google OAuth via `Mockery`, verifikasi reCAPTCHA dengan `Http::fake()` serta melewati jaringan di lingkungan `testing`, dan pengiriman email menggunakan driver `MAIL_MAILER=array`; (2) belum dilakukannya pengukuran *code coverage* (Xdebug/PCOV); (3) rute lupa kata sandi OTP publik (`PasswordResetController`) belum memiliki berkas *feature test* khusus; (4) interaksi JavaScript sisi klien pada peramban tetap memerlukan uji manual/browser; dan (5) pengujian konkurensi (*race condition*) pengajuan identik secara bersamaan belum disimulasikan.

### 2.2.5 Evaluasi dan Revisi

*Tabel 2.13 Status Capaian Pengembangan Sistem (Pre-Deployment)*

| No | Aspek Pengembangan | Status Saat Ini | Keterangan |
|---:|---|---|---|
| 1 | Antarmuka Publik, Pelanggan, & Admin | Selesai (Tahap Lokal) | Halaman utama, katalog 4 fasilitas, autentikasi, modal booking, *Live Chat*, dan panel admin telah berjalan. |
| 2 | Basis Data & Logika Bisnis | Selesai (Tahap Lokal) | `booking_perpus` (10 tabel 1NF-3NF/BCNF) tersedia di MySQL lokal; `db_booking_ruangan_perpus` (8 migrasi UUID) telah dimigrasi dan di-*seed* pada workspace ini. |
| 3 | Pengujian Otomatis (PHPUnit) | Lulus | 79 test / 330 assertions (acuan `booking_perpus`) dan 64 test / 211 assertions (verifikasi langsung workspace ini). |
| 4 | *Deployment* & Operasional Resmi | Belum Dilaksanakan | Belum dipasang pada peladen produksi, domain resmi, maupun digunakan secara resmi oleh instansi. |

Selama proses audit dokumen dan kode sumber untuk penyelarasan mata kuliah Proyek Sistem Informasi, tim menemukan beberapa ketidaksinkronan dan temuan teknis yang perlu ditindaklanjuti:

*Tabel 2.14 Daftar Evaluasi dan Tindak Lanjut Revisi Sistem*

| No | Temuan Evaluasi | Dampak | Rencana / Tindak Lanjut Revisi |
|---:|---|---|---|
| 1 | Materi promosi lama (flyer, poster, deskripsi konten) mencantumkan aturan "Wajib H-7", "PDF maks. 2 MB", "tiket ber-barcode", dan URL `perpus-galeri.kotabogor.go.id`, sedangkan implementasi kode menerima tanggal `>= today`, lampiran opsional `PDF/JPG/PNG` maks. 10 MB, surat bukti bernomor registrasi `BKG-*` tanpa gambar barcode, dan alamat web `perpus.kotabogor.go.id`. | Informasi pengguna tidak akurat dibandingkan perilaku aplikasi. | **Sudah diselaraskan** pada pembaruan `FLYER.html`, `POSTER.html`, `DESKRIPSI_KONTEN_FLYER.md`, `MANUAL_BOOK`, dan materi presentasi. |
| 2 | Folder `docs/` sebelumnya memakai penamaan mata kuliah "Proyek Perancangan Sistem Informasi (PSI)" dan struktur Bab 2 lepas, bukan sistematika resmi `0691-P02.pdf`. | Dokumen belum seragam dengan rubrik mata kuliah Proyek Sistem Informasi (0691). | **Sudah diselaraskan** melalui makalah ini, *Manual Book* versi 4.0, dan slide presentasi berkonsep COVID + *Hybrid Academic-Professional*. |
| 3 | Pada snapshot repositori `Booking Ruangan Perpus (2)`, `AdminController.php` baris filter ruangan masih memakai pengecekan `is_numeric($roomId)` (baris 122, 258, 353, 363) dan `usersUpdate`/`usersDestroy` meng-*cast* `Auth::id()` ke `(int)` padahal PK bertipe UUID string. | Filter ruangan di panel admin dan proteksi *self-delete* berbasis ID pada snapshot UUID tidak bekerja akurat. | Direkomendasikan menyatukan repositori ke cabang terbaru `booking_perpus` atau menghapus pengecekan `is_numeric()`/`(int)` pada perbaikan kode berikutnya. |
| 4 | Pada snapshot repositori ini, `phpunit.xml` mengomentari konfigurasi SQLite `:memory:` sehingga pengujian menyentuh MySQL lokal dan meninggalkan data uji `CustomerProfileOtpTest` bila tidak dibersihkan. | Risiko tercampurnya data uji ke basis data pengembangan lokal. | Basis data `db_booking_ruangan_perpus` telah di-*reset* ulang ke kondisi *seed* bersih (5 akun, 4 ruangan); disarankan mengaktifkan basis data pengujian terpisah. |
| 5 | Rute lupa kata sandi OTP publik (`PasswordResetController`), *code coverage*, pengujian konkurensi, dan UAT langsung bersama pihak dinas belum dijalankan. | Kesiapan operasional produksi belum terverifikasi penuh. | Menjadi prioritas utama sebelum *deployment* resmi ke server produksi ber-HTTPS. |

### 2.2.6 Dokumentasi

Artefak dokumentasi yang dihasilkan dan diselaraskan untuk mata kuliah Proyek Sistem Informasi (0691) tercantum pada Tabel 2.15.

*Tabel 2.15 Artefak Dokumentasi Proyek Sistem Informasi*

| No | Artefak | Lokasi Berkas | Keterangan |
|---:|---|---|---|
| 1 | Makalah *Capstone Project* | `docs/MAKALAH_PROYEK_SISTEM_INFORMASI.md` dan `.html` | Format resmi `0691-P02.pdf` (Bab I *Project Charter*, Bab II *Project Report* + STLC, Bab III Penutup, Lampiran). |
| 2 | Buku Panduan (*Manual Book*) | `docs/MANUAL_BOOK.md` dan `.html` | Versi 4.0 selaras dengan makalah PSI untuk pengguna Tamu, Pelanggan, Admin, dan Super Admin. |
| 3 | Materi Presentasi | `presentation/PRESENTASI_HARVEST_MOON.html` & `docs/PRESENTASI_PSI.html` | Presentasi interaktif *Harvest Moon* (12 warga) dan slide formal 16:9 berkonsep COVID (*Content, Visual, Delivery*) dan gaya *Hybrid Academic-Professional*. |
| 4 | Poster & Flyer Publikasi | `docs/POSTER.html`, `docs/FLYER.html`, `docs/POSTER_DAN_FLYER.html`, `docs/DESKRIPSI_KONTEN_FLYER.md` | Media publikasi sesuai aspek penilaian `0691-P02.pdf` (bobot 10%), telah diselaraskan dengan perilaku aktual sistem. |
| 5 | Diagram & Tangkapan Layar | `docs/diagrams/*.png`, `docs/screenshots/*.png` | Flowchart, Activity, Use Case, ERD Chen, bukti PHPUnit, dan tangkapan layar aplikasi. |

---

# BAB III PENUTUP

## 3.1 Kesimpulan

Berdasarkan pelaksanaan analisis, perancangan, implementasi, pengujian, dan dokumentasi *Capstone Project* Proyek Sistem Informasi (0691), dapat disimpulkan hal-hal berikut:

1. Sistem Informasi Pelayanan dan Reservasi Fasilitas Gedung Perpustakaan dan Galeri Kota Bogor berbasis web berhasil dibangun pada lingkungan lokal menggunakan Laravel 10, MySQL, Blade, CSS3, dan JavaScript untuk mengelola empat fasilitas resmi (`AUD-01`, `RMM-01`, `RRP-01`, dan `LOB-01`).
2. Sistem menyediakan alur peminjaman terstruktur mulai dari pengecekan ketersediaan slot jam *real-time*, pengajuan reservasi dengan validasi hari libur Jumat, pembatasan akhir pekan per ruangan, jam operasional `08:00-15:00 WIB`, jeda istirahat `12:00-13:00 WIB`, serta pencegahan bentrok jadwal otomatis.
3. Pembagian hak akses berbasis peran (*RBAC*) memisahkan Tamu, Pelanggan, Admin/Petugas, dan Super Admin, didukung login Google OAuth 2.0, reCAPTCHA, OTP email 6 digit, *Live Chat* dua arah, laporan rekapitulasi siap cetak PDF, dan cetak Surat Bukti Reservasi bernomor registrasi unik.
4. Pengujian otomatis PHPUnit dengan pendekatan STLC berhasil lulus pada seluruh kasus uji yang didefinisikan: 79 test (330 assertions) pada basis data acuan ternormalisasi `booking_perpus` dan 64 test (211 assertions) pada verifikasi langsung snapshot workspace `db_booking_ruangan_perpus`.
5. Aplikasi saat ini masih berstatus prototipe fungsional tahap lokal (*pre-deployment*) dan seluruh klaim pada *Manual Book*, materi presentasi, poster, serta flyer telah diselaraskan dengan fakta implementasi dan sistematika resmi Proyek Sistem Informasi UBSI.

## 3.2 Saran

Untuk pengembangan lebih lanjut menuju kesiapan operasional resmi, disarankan beberapa langkah berikut:

1. **Penyatuan repositori dan perbaikan bug kecil:** Memastikan cabang utama proyek yang dipakai untuk *deployment* mengacu pada skema ternormalisasi 10 tabel `booking_perpus` (atau memperbaiki pengecekan `is_numeric()`/`(int)` dan penambahan middleware `auth` pada `POST /booking` bila tetap memakai cabang UUID).
2. **Konfigurasi produksi yang aman:** Menyiapkan peladen produksi (*VPS/cloud hosting*), domain resmi, sertifikat HTTPS/SSL, kredensial SMTP produksi, *callback URL* Google OAuth produksi, dan kunci produksi Google reCAPTCHA.
3. **Perluasan pengujian dan keamanan data uji:** Mengisolasi konfigurasi `phpunit.xml` ke basis data pengujian terpisah, menambahkan *feature test* untuk `PasswordResetController`, mengukur *code coverage* (Xdebug/PCOV), serta menguji skenario konkurensi pengajuan jadwal bersamaan.
4. **Uji penerimaan pengguna (UAT) dan pengembangan fitur lanjutan:** Melaksanakan UAT bersama petugas Perpustakaan dan Galeri Kota Bogor sebelum peluncuran resmi, serta mempertimbangkan penambahan kode QR verifikasi nyata pada Surat Bukti Reservasi, notifikasi email/WhatsApp otomatis saat status berubah, dan pembatasan tenggat pengajuan (misalnya H-7) apabila memang ditetapkan sebagai kebijakan resmi instansi.

---

# DAFTAR PUSTAKA

- Kurnia, A., & Maslihah, M. (2025). Website-Based Room Reservation System in UNESA Library. *Melek IT Information Technology Journal*, 11(2), 169-178. https://doi.org/10.30742/melekitjournal.v11i2.442
- Laravel. (2024). *Laravel 10.x Documentation*. https://laravel.com/docs/10.x
- MySQL. (2024). *MySQL 8.0 Reference Manual*. Oracle Corporation. https://dev.mysql.com/doc/refman/8.0/en/
- Pangestu, F. A., Athallah, F., Sofwan, A., & Christyono, Y. (2024). Pengembangan Aplikasi Sistem Informasi Reservasi Ruangan Berbasis Website. *Transient: Jurnal Ilmiah Teknik Elektro*, 13(3), 115-124. https://doi.org/10.14710/transient.v13i3.115-124
- Pemerintah Kota Bogor. (2022). *Peresmian Gedung Perpustakaan dan Galeri Kota Bogor*. Pemerintah Kota Bogor. [Lengkapi judul berita dan URL resmi yang dirujuk]
- Pemerintah Republik Indonesia. (2018). *Peraturan Presiden Republik Indonesia Nomor 95 Tahun 2018 tentang Sistem Pemerintahan Berbasis Elektronik*. Jakarta: Sekretariat Negara.
- PHPUnit. (2024). *PHPUnit 10.x Manual*. https://docs.phpunit.de/en/10.5/
- PHP Documentation Group. (2024). *PHP Manual (Version 8.3)*. https://www.php.net/manual/en/
- Pratiwi, A., Mubarak, M. R., Nugroho, R. F., Sriyadi, & Walim. (2023). Integrasi sistem inventory melalui pendekatan metode waterfall. *Jurnal Inovasi dan Sistem Informasi*, 2(1), 1257. https://jurnal.bsi.ac.id/index.php/jinsan/article/view/2012/1257
- Project Management Institute. (2021). *A Guide to the Project Management Body of Knowledge (PMBOK Guide)* (7th ed.). Project Management Institute.
- Putri, D., & Irfaniah, H. (2025). User Satisfaction with the Web-Based Room Reservation System (SIANCEU) at Library and Gallery of Bogor. *Tibanndaru: Jurnal Ilmu Perpustakaan dan Informasi*, 9(1), 27-36. https://doi.org/10.30742/tb.v9i1.4256
- Susila, M. N., Ruzki, K. S., Praba, A. D., Sriyadi, Mulyadi, & Fridayanthie, E. W. (2022). E-Absensi berbasis QR-Code dengan Extreme Programming. *Jurnal Sistem Informasi*, 3(2), 494. https://ejournal.antarbangsa.ac.id/jsi/article/view/494
- Universitas Bina Sarana Informatika. (2026). *Materi Perkuliahan Proyek Sistem Informasi (Kode MK: 0691), Pertemuan 1 sampai 15*. Fakultas Teknik dan Informatika, Program Studi Sistem Informasi.

---

# LAMPIRAN

## Lampiran A: Template Lembar Bimbingan Proyek Sistem Informasi

*(Disesuaikan dari format resmi `0691-P02.pdf` halaman 8)*

- **Nama Kelompok:** [NAMA KELOMPOK]
- **Judul Proyek Sistem Informasi:** Sistem Informasi Pelayanan dan Reservasi Fasilitas Gedung Perpustakaan dan Galeri Kota Bogor Berbasis Web
- **Dosen Pembimbing:** Fuad Nur Hasan

**TIM Proyek Sistem Informasi:**

| No | NIM | Nama |
|---:|---|---|
| 1 | 19232307 | Adam Bayu Saputra |
| 2 | 19230873 | Azriel Fikri Saputra |
| 3 | 19240451 | Muhammad Alif Riswandi |
| 4 | 19240440 | Muhammad Nabil Indrawan |
| 5 | 19240482 | Muhammad Zahran Sanjaya |

**Catatan Bimbingan:**

| No | Tanggal Bimbingan | Minggu Ke | Pokok Bahasan | Paraf Pembimbing |
|---:|---|---:|---|---|
| 1 | [TANGGAL] | 3 | Bab I *Project Charter* | |
| 2 | [TANGGAL] | 4 | Review dan Presentasi Tahap 1 | |
| 3 | [TANGGAL] | 5 | Bab II *Project Report* (Metode & Desain) | |
| 4 | [TANGGAL] | 6 | Bab II (Diagram Alur & Implementasi) | |
| 5 | [TANGGAL] | 7 | Bab II (Integrasi Fitur Utama) | |
| 6 | [TANGGAL] | 9 | Pengujian Aplikasi (STLC Tahap 1-2) | |
| 7 | [TANGGAL] | 10 | Pengujian Aplikasi (STLC Tahap 3-4) | |
| 8 | [TANGGAL] | 11 | Bimbingan Pra Presentasi (Konsep COVID) | |

- Dimulai pada tanggal: [TANGGAL MULAI]
- Diakhiri pada tanggal: [TANGGAL SELESAI]
- Jumlah pertemuan bimbingan: [JUMLAH]

---

## Lampiran B: Template Lembar Penilaian Kelompok (Form Pengukuran CPL)

*(Disesuaikan dari format resmi `0691-P02.pdf` halaman 9)*

- **Nama TIM:** [NAMA KELOMPOK]
- **NIM Ketua:** [NIM KETUA]
- **Nama Ketua:** [NAMA KETUA]
- **Mata Kuliah:** Proyek Sistem Informasi (0691)
- **Keterangan:** (1) Penilaian dilaksanakan oleh Ketua TIM terhadap anggota tim; (2) Ketua tim dinilai dosen.

| No | NIM | Nama | Tanggung Jawab (0-100) | Kerjasama (0-100) |
|---:|---|---|---:|---:|
| 1 | 19232307 | Adam Bayu Saputra | [NILAI] | [NILAI] |
| 2 | 19230873 | Azriel Fikri Saputra | [NILAI] | [NILAI] |
| 3 | 19240451 | Muhammad Alif Riswandi | [NILAI] | [NILAI] |
| 4 | 19240440 | Muhammad Nabil Indrawan | [NILAI] | [NILAI] |
| 5 | 19240482 | Muhammad Zahran Sanjaya | [NILAI] | [NILAI] |

Bogor, [TANGGAL]  
Ketua TIM  
([NAMA KETUA])

---

## Lampiran C: Bukti Visual Eksekusi Pengujian Otomatis PHPUnit

![Gambar L.1 Ringkasan Eksekusi PHPUnit](diagrams/phpunit_summary.png)

*Gambar L.1 Ringkasan Eksekusi PHPUnit Suite `booking_perpus` (12 Unit Test / 53 Assertions, 67 Feature Test / 277 Assertions, Total 79 Test / 330 Assertions).*

![Gambar L.2 Rincian Kasus Uji PHPUnit](diagrams/phpunit_detailed.png)

*Gambar L.2 Rincian Kasus Uji PHPUnit Suite `booking_perpus`.*
