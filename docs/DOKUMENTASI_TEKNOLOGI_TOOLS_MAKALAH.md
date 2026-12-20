## 2.2 Teknologi/Tools yang Digunakan

Dalam proses pengembangan **Sistem Informasi Reservasi Ruangan Perpustakaan dan Galeri Kota Bogor Berbasis Web**, tim menggunakan sejumlah teknologi dan perangkat pendukung yang disesuaikan dengan kebutuhan pengembangan aplikasi web—mulai dari antarmuka pengguna (*frontend*), logika sisi peladen (*backend*), basis data relasional, lingkungan pengkodean, hingga pengelolaan versi kode.

Ringkasan spesifikasi dan fungsi teknis masing-masing perangkat disajikan pada tabel berikut.

#### Tabel — Spesifikasi Teknologi dan Tools Pengembangan Sistem

| No | Kategori | Teknologi & Spesifikasi | Fungsi Utama |
|---:|---|---|---|
| 1 | Frontend (UI) | HTML5, CSS3 (`style.css`), Laravel Blade, Plus Jakarta Sans | Struktur halaman, formulir reservasi, tata letak responsif, & tema terang/gelap. |
| 2 | Frontend (Interaktif) | JavaScript ES6+ (`app.js`), Fetch API, `localStorage` | Validasi input, modal dinamis, & cek jadwal real-time `/api/room-slots`. |
| 3 | Backend | PHP `8.3.11`, Laravel `10.50.3` (MVC, Eloquent ORM) | Routing, autentikasi, RBAC, `BookingScheduleService`, & API JSON. |
| 4 | Keamanan & Integrasi | `Laravel Socialite`, Guzzle `^7.2`, reCAPTCHA, OTP 6-digit | Login Google OAuth 2.0, anti-bot form admin, & verifikasi OTP sandi. |
| 5 | Basis Data (DBMS) | MySQL (`pdo_mysql`, `utf8mb4_unicode_ci`, mode *strict*) | Penyimpanan data relasional terintegrasi pada skema `booking_perpus`. |
| 6 | Code Editor | Antigravity | Menulis/menyunting kode Laravel, navigasi proyek, & terminal Artisan/Git. |
| 7 | Version Control | Git `2.53.0` & GitHub (`booking-perpus`) | Pencatatan riwayat perubahan kode (*commit/branch*) & kolaborasi tim daring. |
| 8 | Desain Antarmuka | Code-First UI (Tanpa Figma) | Merancang sekaligus membangun UI langsung pada kode Blade, CSS3, & JS. |

---

### 2.2.1 Teknologi Frontend

Pengembangan antarmuka pengguna (*frontend*) dibangun menggunakan kombinasi **HTML5**, **CSS3**, **JavaScript**, serta mesin templat **Laravel Blade** agar tampilan halaman dinamis terhubung langsung dengan data dari peladen (*server*).

**HTML5** digunakan untuk membangun kerangka semantik setiap halaman web, mencakup elemen navigasi, katalog fasilitas, tabel pemantauan, hingga formulir pengajuan reservasi. Penataan gaya visual diatur menggunakan **CSS3** secara *native/vanilla* (`public/css/style.css`) bersama tipografi *Plus Jakarta Sans* untuk mengatur tata letak responsif lintas ukuran layar serta dukungan pergantian tema terang dan gelap (*light/dark mode*).

Sementara itu, **JavaScript (ES6+)** (`public/js/app.js` dan skrip interaksi halaman) berperan memberikan responsivitas interaktif di sisi browser, meliputi validasi awal formulir, pengelolaan jendela modal pemesanan, pemanggilan asinkron melalui **Fetch API** ke endpoint `/api/room-slots` guna mengecek jadwal bentrok sebelum pengajuan, serta sinkronisasi riwayat menggunakan `localStorage`.

---

### 2.2.2 Teknologi Backend

Pada sisi peladen (*backend*), aplikasi dikembangkan menggunakan bahasa pemrograman **PHP (v8.3.11)** dengan kerangka kerja **Laravel (v10.50.3)** yang menerapkan pola arsitektur **MVC (*Model–View–Controller*)**. Pemilihan Laravel memungkinkan pemisahan yang jelas antara logika *routing*, pengendali (*controller*), layanan bisnis, model data, dan tampilan.

Secara teknis, Laravel menangani manajemen sesi autentikasi, pembatasan hak akses berbasis peran (*Role-Based Access Control*) melalui *middleware* `auth` dan `admin` untuk peran Tamu, Pelanggan, Admin/Petugas, dan Super Admin, serta pemusatan aturan jadwal pada kelas layanan khusus (`BookingScheduleService`). Dukungan paket **Laravel Socialite** dan **Guzzle HTTP** juga dimanfaatkan untuk mengintegrasikan login Google OAuth 2.0, verifikasi Google reCAPTCHA, serta pengiriman OTP 6-digit pada alur keamanan akun.

---

### 2.2.3 Database Management System

Penyimpanan seluruh data operasional dikelola menggunakan **MySQL** sebagai *Relational Database Management System* (RDBMS) pada basis data `booking_perpus`. Pengonfigurasian pada Laravel menggunakan driver `pdo_mysql` dengan penyandian karakter `utf8mb4_unicode_ci` dan mode SQL *strict* untuk menjaga integritas tipe data.

Seluruh entitas sistem—mulai dari akun pengguna (`users`), kategori fasilitas (`facility_categories`), daftar ruangan (`rooms`), transaksi reservasi (`bookings`), riwayat status (`booking_status_logs`), hingga pesan percakapan (`chat_messages`)—dirancang secara relasional dengan *Primary Key* terstruktur non-*auto-increment* dan *Foreign Key* antar tabel. Akses baca-tulis dari aplikasi ke MySQL dijalankan secara terstandarisasi menggunakan **Eloquent ORM** dan *Query Builder* Laravel sehingga meminimalkan risiko *SQL injection*.

Untuk memperjelas hubungan antar teknologi dari sisi antarmuka hingga basis data, alur pemetaan teknis per lapisan sistem dirangkum pada tabel berikut.

#### Tabel — Pemetaan Komponen Teknis per Lapisan Sistem

| No | Lapisan | Komponen Utama | Fungsi Teknis |
|---:|---|---|---|
| 1 | Presentasi (*Client*) | View Blade, `style.css`, `app.js` | Render HTML, styling tema, serta cek jadwal & notifikasi via Fetch API. |
| 2 | Logika (*Backend*) | `routes/web.php`, Controller, `BookingScheduleService` | Validasi middleware RBAC, proses booking, verifikasi admin, chat, & cetak laporan. |
| 3 | Data (*Database*) | MySQL `booking_perpus`, Model Eloquent, `storage/` | Operasi CRUD relasional (PK terstruktur) & penyimpanan berkas lampiran proposal. |

---

### 2.2.4 Code Editor

Selama tahap penulisan, penyuntingan, dan pemeliharaan kode program, tim menggunakan **Antigravity** sebagai *code editor* utama. Perangkat lunak ini digunakan secara terpusat untuk mengelola kode **HTML/Blade**, **CSS**, **JavaScript**, serta **PHP** dalam proyek Laravel.

Pemilihan Antigravity mendukung pengelolaan struktur direktori proyek secara terorganisasi, penyuntingan kode *frontend* dan *backend* dalam satu lingkungan kerja, eksekusi perintah terminal terintegrasi (`php artisan`, `git`, dan pengujian **PHPUnit**), serta bantuan asisten AI untuk mempercepat penulisan, pengecekan konsistensi kode, dan penyelesaian masalah teknis selama pengembangan.

---

### 2.2.5 Version Control

Pengelolaan riwayat perubahan kode sumber dan kolaborasi antarpengembang dilakukan menggunakan **Git (v2.53.0)** sebagai sistem *version control* terdistribusi bersama **GitHub** sebagai layanan *hosting* repositori daring (`booking-perpus`).

Git digunakan di lingkungan lokal masing-masing pengembang untuk mencatat setiap penambahan fitur maupun perbaikan *bug* melalui tahapan `commit` dan pengelolaan cabang (`branch`), sehingga perubahan kode dapat ditelusuri kembali kapan saja apabila diperlukan pemulihan versi. Sementara itu, GitHub berfungsi sebagai pusat sinkronisasi (*remote repository*) tempat anggota tim menggabungkan hasil pekerjaan secara terkoordinasi tanpa saling menimpa kode.

---

### 2.2.6 Perancangan Antarmuka Pengguna

Perancangan antarmuka pengguna (*User Interface / UI*) pada proyek ini menerapkan pendekatan **Code-First UI Design**, yaitu perancangan tata letak yang dilakukan secara langsung dalam proses pengkodean tanpa melalui pembuatan prototipe terpisah pada perangkat lunak desain seperti Figma.

Dengan pendekatan ini, penyusunan komposisi halaman katalog fasilitas, modal formulir reservasi, panel riwayat pelanggan, hingga *dashboard* administrator langsung diimplementasikan ke dalam **HTML/Blade**, **CSS3**, dan **JavaScript**, kemudian dievaluasi secara langsung di peramban (*browser*). Metode ini mempercepat iterasi penyesuaian desain ketika terdapat perubahan aturan reservasi, validasi jadwal, maupun tata letak responsif antara tampilan desktop dan seluler.
