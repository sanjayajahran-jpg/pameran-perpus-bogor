# DESKRIPSI DAN RINCIAN ISI KONTEN FLYER PROMOSI (BROSUR 2 SISI)
**Sistem Informasi Pelayanan & Reservasi Fasilitas Gedung Berbasis Web**  
**Perpustakaan dan Galeri Kota Bogor, Dinas Kearsipan dan Perpustakaan Kota Bogor**  
*Mata Kuliah: Proyek Sistem Informasi (Kode MK: 0691), Semester 5 UBSI*

---

## 1. Profil & Deskripsi Umum Media Flyer

| Parameter | Spesifikasi Teknis / Keterangan |
| :--- | :--- |
| **Nama Media** | Flyer / Brosur Informasi dan Promosi Reservasi Ruangan Publik 2 Sisi |
| **Format Cetak** | Kertas A4 (210 x 297 mm), Orientasi Potret (*Portrait*), Cetak Bolak-Balik (*Duplex Ready*) |
| **Sasaran Audiens** | Komunitas literasi/seni, instansi pendidikan, mahasiswa, organisasi sosial/kedinasan, serta masyarakat umum Kota Bogor |
| **Tujuan Media** | 1. Mensosialisasikan kemudahan peminjaman 4 ruangan publik secara mandiri berbasis web.<br>2. Mengedukasi alur SOP reservasi yang transparan, bebas biaya (gratis), dan bebas jadwal bentrok.<br>3. Mendorong adopsi digital pelayanan publik Pemerintah Kota Bogor. |
| **Konsep Desain** | *Modern Civic Tech Editorial Design* (Gaya majalah modern dengan Bento Grid fasilitas, roadmap infografis, dan elemen grafis teknologi). |
| **Tipografi** | *Plus Jakarta Sans* (Keterbacaan tinggi kedinasan modern) & *Space Grotesk* (Aksen teknis kode ruangan/status). |
| **Palet Warna** | • **Deep Midnight Navy (`#060d1a` / `#0a172e`):** Wibawa kedinasan resmi & kesan stabil.<br>• **Electric Sapphire (`#2563eb`):** Identitas teknologi & interaktivitas portal web.<br>• **Radiant Cyan (`#06b6d4`):** Aksen keterbukaan dan modernitas digital.<br>• **Sunset Amber Gold (`#f59e0b`):** Aksen prestise lambang daerah Kota Bogor & penanda stiker gratis. |

---

## 2. Struktur & Rincian Isi Konten Sisi Depan (Halaman 1 / Front Side)

Sisi depan dirancang sebagai **daya tarik visual utama (*Visual Hook & Katalog Fasilitas*)** untuk menarik minat audiens dan memberikan gambaran menyeluruh tentang fasilitas yang dapat dipinjam.

```
┌─────────────────────────────────────────────────────────────────┐
│ KOP KEDINASAN: Lambang Resmi Pemkot + Status "Portal Aktif"     │
├─────────────────────────────────────────────────────────────────┤
│ HEADLINE: "Reservasi Ruangan Gedung Kini Cepat, Transparan,     │
│           & 100% Mandiri"                                       │
├─────────────────────────────────────────────────────────────────┤
│ 4 VALUE PILLARS: Jadwal Real-Time | Anti-Bentrok | Login Google │
│                  | Bukti Reservasi Resmi PDF                    │
├─────────────────────────────────────────────────────────────────┤
│ KATALOG BENTO GRID (4 RUANGAN):                                 │
│ [AUD-01 Auditorium Utama 72] [LOB-01 Lobi Luar Galeri 50]       │
│ [RMM-01 Ruang Multimedia 30] [RRP-01 Ruang Rapat Khusus 16]     │
├─────────────────────────────────────────────────────────────────┤
│ BANNER AJAKAN AKSI (CTA) + KODE QR VEKTOR + ALAMAT RESMI       │
└─────────────────────────────────────────────────────────────────┘
```

### Rincian Konten Tekstual Halaman 1:

#### A. Header / Kop Kedinasan
* **Lambang & Instansi:** Lambang resmi Pemerintah Kota Bogor dan Dinas Kearsipan dan Perpustakaan Kota Bogor.
* **Teks Kop:** *"Perpustakaan & Galeri Kota Bogor — Portal Pelayanan Publik & Reservasi Fasilitas Gedung Berbasis Web"*.
* **Status Badge:** Indikator titik hijau berdenyut (*pulsing dot*) bertuliskan *"Portal Pelayanan Aktif"*.
* **Stiker Grafis 3D:** Stiker miring beraksen emas bertuliskan *"100% BEBAS BIAYA / GRATIS"*.

#### B. Judul Editorial & Pengantar
* **Kicker:** *"Transformasi Layanan Publik Digital"*.
* **Headline Utama:** *"Reservasi Ruangan Gedung Kini Lebih Cepat, Transparan & 100% Mandiri"*.
* **Paragraf Pengantar:** Menjelaskan bahwa Pemkot Bogor memfasilitasi peminjaman ruang resmi secara non-komersial bagi kegiatan komunitas, literasi, edukasi, dan kedinasan tanpa birokrasi manual yang berbelit.

#### C. 4 Pilar Keunggulan Sistem (Value Propositions)
1. **Jadwal Real-Time:** Kalender ketersediaan ruangan dapat diakses secara transparan selama 24 jam nonstop.
2. **Anti-Jadwal Bentrok:** Algoritma validasi sistem secara otomatis menolak pengajuan pada rentang tanggal/jam yang telah terisi.
3. **Login Praktis Google OAuth:** Masuk instan dengan satu kali klik menggunakan akun Google tanpa perlu mengingat kata sandi.
4. **Surat Bukti Reservasi Resmi PDF:** Bukti pengajuan dan persetujuan bernomor registrasi unik (`BKG-YYYYMMDD-XXX`) yang siap dicetak atau disimpan sebagai PDF untuk ditunjukkan kepada petugas saat hari pelaksanaan.

#### D. Katalog Fasilitas Representatif (Bento Grid 4 Ruangan)
Menampilkan 4 entitas ruangan aktif sesuai skema basis data 3NF aplikasi:
1. **Auditorium Utama (`AUD-01`):**
   * *Kapasitas:* 72 Kursi bertingkat (*Tiered Seating*).
   * *Lokasi:* Lantai 2 Gedung Perpustakaan & Galeri.
   * *Amenitas:* Sound System Profesional, Proyektor Laser HD, Podium, AC Central.
   * *Peruntukan:* Seminar nasional, bedah buku, kuliah umum, workshop, dan pemutaran film edukasi.
2. **Lobi Luar Galeri (`LOB-01`):**
   * *Kapasitas:* 50 Orang.
   * *Lokasi:* Area semi-outdoor terbuka lantai dasar yang asri dan representatif.
   * *Amenitas:* Area sirkulasi luas, pencahayaan alami, mini stage portabel.
   * *Peruntukan:* Pameran karya seni lukis/fotografi, bazar literasi, temu komunitas kreatif, gelar wicara mini.
3. **Ruang Multimedia (`RMM-01`):**
   * *Kapasitas:* 30 Peserta.
   * *Lokasi:* Lantai 1 Gedung.
   * *Amenitas:* Komputer PC Workstation siap pakai, akses internet WiFi berkecepatan tinggi, Smart TV interaktif.
   * *Peruntukan:* Pelatihan IT, kelas koding, workshop desain grafis, webinar interaktif, dan simulasi komputer.
4. **Ruang Rapat Khusus (`RRP-01`):**
   * *Kapasitas:* 16 Orang VIP.
   * *Lokasi:* Sayap kedinasan yang tenang dan kedap suara.
   * *Amenitas:* Meja konferensi oval, Smart Board display, kamera & audio *Video Conference ready*.
   * *Peruntukan:* Rapat koordinasi pimpinan dinas, Focus Group Discussion (FGD), sidang komisi, dan audiensi.

#### E. Call-to-Action (CTA) & Kode QR
* **Pesan Ajakan:** *"Rencanakan Acara Anda Bersama Kami — Pindai kode QR untuk membuka kalender jadwal real-time atau akses langsung melalui peramban web gawai Anda"*.
* **Vektor Kode QR:** Mengarahkan langsung ke halaman beranda dan kalender peminjaman web.

---

## 3. Struktur & Rincian Isi Konten Sisi Belakang (Halaman 2 / Back Side)

Sisi belakang dirancang sebagai **Panduan Prosedural & Ketentuan Operasional (*Standard Operating Procedure / SOP*)** yang menjadi pegangan teknis peminjam saat mengajukan permohonan.

```
┌─────────────────────────────────────────────────────────────────┐
│ KOP SOP: Standard Operating Procedure & Ketentuan Operasional   │
├─────────────────────────────────────────────────────────────────┤
│ INFOGRAFIS ROADMAP ALUR PENGAJUAN (4 TAHAP):                    │
│ [1. Login Akun] → [2. Pilih Jadwal] → [3. Unggah PDF] → [4. Tiket]│
├─────────────────────────────────────────────────────────────────┤
│ DUA KOLOM INFORMASI:                                            │
│ [Papan Matriks Jam Layanan]   | [Checklist Tata Tertib]         │
│ • Senin–Kamis: 08:00–15:00    | • Bebas Biaya Retribusi         │
│ • ISHOMA: 12:00–13:00         | • Lampiran Opsional (maks 10MB) │
│ • Jumat: Tutup Pemeliharaan   | • Surat/Proposal Disarankan     │
│ • Sabtu–Minggu: Khusus AUD/LOB| • Dilarang Merokok/Vaping       │
├─────────────────────────────────────────────────────────────────┤
│ FITUR BANTUAN INTERAKTIF: LIVE CHAT KONSULTASI DENGAN PETUGAS   │
├─────────────────────────────────────────────────────────────────┤
│ KONTAK RESMI DINAS, ALAMAT, SITASI AKADEMIK PSI SEMESTER 5 UBSI │
└─────────────────────────────────────────────────────────────────┘
```

### Rincian Konten Tekstual Halaman 2:

#### A. Header SOP
* **Judul Utama:** *"Panduan Alur Pelayanan & Tata Tertib Operasional"*.
* **Sub-judul:** *"Ketentuan resmi peminjaman fasilitas ruangan untuk kelancaran, ketertiban, dan kenyamanan seluruh pengguna"*.

#### B. Infografis Subway Roadmap Alur Pengajuan (4 Langkah Mudah)
1. **Tahap 1 — Login Akun:** Masuk ke portal menggunakan akun Google (*1-klik Google OAuth 2.0*) atau lakukan pendaftaran akun baru menggunakan alamat email aktif.
2. **Tahap 2 — Pilih Ruang & Cek Jadwal:** Buka menu kalender ketersediaan interaktif untuk memastikan tanggal dan rentang jam penggunaan berstatus kosong (*tersedia*).
3. **Tahap 3 (Isi Formulir & Unggah Lampiran):** Lengkapi form permohonan (tanggal mulai hari ini atau mendatang, durasi, estimasi peserta, keperluan) serta unggah surat permohonan atau proposal jika ada (**opsional**, format PDF/JPG/PNG maksimal **10 MB**).
4. **Tahap 4 (Verifikasi Petugas & Bukti Resmi):** Petugas admin memverifikasi kelayakan dan ketersediaan jadwal. Setelah disetujui, pemohon dapat mencetak **Surat Bukti Reservasi Resmi** bernomor registrasi unik (`BKG-YYYYMMDD-XXX`).

#### C. Matriks Jadwal Jam Operasional & Layanan Ruangan
* **Senin – Kamis (08:00 – 15:00 WIB):** Seluruh ruangan (`AUD-01`, `LOB-01`, `RMM-01`, `RRP-01`) dibuka penuh untuk peminjaman.
* **Jeda Layanan (12:00 – 13:00 WIB):** Istirahat, Sholat, dan Makan Siang (ISHOMA).
* **Jumat (TUTUP LAYANAN):** Hari pemeliharaan sistem berkala, sterilisasi sanitasi ruangan, dan perawatan perangkat audio-visual.
* **Sabtu – Minggu (08:00 – 15:00 WIB):** Khusus Auditorium Utama (`AUD-01`) dan Lobi Luar Galeri (`LOB-01`) untuk kegiatan pameran atau seminar komunitas literasi akhir pekan.
* *Catatan:* Ruang Multimedia dan Ruang Rapat hanya beroperasi pada hari kerja kedinasan (Senin–Kamis).

#### D. Checklist Tata Tertib & Ketentuan Peminjaman
* **Bebas Biaya (Gratis):** Seluruh fasilitas gedung dipinjamkan tanpa pungutan retribusi uang sewa bagi kepentingan publik dan non-komersial.
* **Waktu Pengajuan:** Pemohon dapat memilih tanggal mulai hari ini atau tanggal mendatang sesuai slot yang masih kosong (disarankan mengajukan lebih awal agar proses verifikasi petugas berjalan lancar).
* **Dokumen Pendukung:** Unggah surat permohonan atau proposal bersifat **opsional** di sistem (format `PDF`, `JPG`, atau `PNG` maksimal **10 MB**), namun sangat disarankan untuk mempercepat verifikasi kedinasan.
* **Ketertiban & Kawasan Tanpa Rokok (KTR):** Dilarang keras merokok atau menghisap rokok elektrik (*vaping*) di seluruh area gedung, dilarang membawa makanan berbau tajam ke dalam ruang multimedia/auditorium, serta wajib menjaga kebersihan dan keutuhan sarana prasarana.

#### E. Fitur Bantuan Langsung: Live Chat Real-Time
* **Deskripsi:** Peminjam yang membutuhkan informasi jadwal khusus, konsultasi kapasitas, atau kendala berkas dapat langsung menghubungi petugas pengelola melalui widget **Live Chat interaktif** yang terletak di pojok kanan bawah portal web pada jam kerja operasional.

#### F. Direktori Kontak & Identitas Lembaga
* **Nama Kantor:** Dinas Kearsipan dan Perpustakaan Kota Bogor.
* **Alamat Fisik:** Jl. Kapten Muslihat No. 21, Kel. Pabaton, Kec. Bogor Tengah, Kota Bogor, Jawa Barat 16121.
* **Portal Resmi Instansi:** `perpus.kotabogor.go.id` *(aplikasi reservasi saat ini masih dalam tahap pengembangan lokal / pre-deployment)*
* **Email:** `perpustakaan@kotabogor.go.id`
* **Telepon:** `(0251) 8321075`
* **Sitasi Akademik:** Makalah Proyek Sistem Informasi (Kode MK: 0691) Semester 5, Program Studi Sistem Informasi, Fakultas Teknik dan Informatika, Universitas Bina Sarana Informatika (UBSI).

---

## 4. Keterkaitan Materi Flyer dengan Bab-Bab Makalah Proyek Sistem Informasi

| Bab / Subbab Makalah | Elemen Flyer yang Merepresentasikan |
| :--- | :--- |
| **Bab I (1.4 Deskripsi Produk)** | Profil layanan empat fasilitas resmi (`AUD-01`, `LOB-01`, `RMM-01`, `RRP-01`), layanan bebas biaya (Rp 0), dan eliminasi videotron dari lingkup reservasi. |
| **Bab II (2.2.2 Desain Sistem)** | Login Google OAuth 2.0, kode registrasi unik `BKG-YYYYMMDD-XXX`, normalisasi basis data `booking_perpus`, dan kebijakan hari/jam operasional. |
| **Bab II (2.2.3 Implementasi)** | Formulir pengajuan dengan lampiran opsional maks. 10 MB, kalender slot real-time, Live Chat dua arah, dan cetak Surat Bukti Resmi. |
| **Bab II (2.2.4 Pengujian STLC)** | Validasi anti-bentrok jadwal, libur hari Jumat, aturan akhir pekan `RMM-01`/`RRP-01`, dan pembatasan akses RBAC (79 test/330 assertions acuan; 64 test/211 assertions workspace). |
