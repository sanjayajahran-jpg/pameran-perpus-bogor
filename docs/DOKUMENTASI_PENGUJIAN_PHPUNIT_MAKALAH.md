# Pengujian Aplikasi Menggunakan PHPUnit
## Sistem Informasi Pelayanan & Reservasi Fasilitas Perpustakaan dan Galeri Kota Bogor

### 3.1 Strategi Pengujian (Feature Testing & Unit Testing)

Pengujian otomatis menggunakan **PHPUnit** dibagi menjadi dua lapisan utama:
1. **Feature Testing (Fokus Utama — 67 test, 277 assertions):** Menguji integrasi lengkap lintas *routing*, *middleware* peran (RBAC), validasi input, transaksi database, *mock* Google OAuth, API slot jadwal, dashboard admin, serta cetak bukti dan laporan.
2. **Unit Testing (Fungsi Terisolasi — 12 test, 53 assertions):** Menguji logika bisnis murni secara terpisah tanpa siklus HTTP, mencakup aturan jadwal pada `BookingScheduleService` dan aturan validasi `Recaptcha`.

#### Tabel 3.1 Rekapitulasi Eksekusi Pengujian PHPUnit

| Jenis Pengujian | Jumlah Test | Jumlah Assertion | Durasi | Status |
|---|---:|---:|---:|---|
| Unit Testing | 12 test | 53 assertions | 0,72 detik | Lulus |
| Feature Testing | 67 test | 277 assertions | 6,67 detik | Lulus |
| Total Gabungan | 79 test | 330 assertions | 6,25 detik | Lulus |

*(Dieksekusi langsung melalui `php artisan test --testsuite=Unit --compact`, `php artisan test --testsuite=Feature --compact`, dan `php artisan test --compact`; seluruh 79 kasus uji lulus tanpa skipped atau incomplete test.)*

---

### 3.2 Tabel 3.2 — Hasil Pengujian Unit Testing (PHPUnit)

| No | Fungsi / Aturan | Skenario yang Diuji | Hasil yang Diharapkan | Status |
|---:|---|---|---|---|
| 1 | Libur Layanan Jumat | Validasi hari Jumat tutup pada seluruh fasilitas | is_open = false dan error pada booking_date | Lulus |
| 2 | Tutup Akhir Pekan | Validasi Sabtu/Minggu untuk Multimedia/Rapat vs Auditorium/Lobi | RMM/RRP ditolak; AUD-01 & LOB-01 lolos aturan jadwal service | Lulus |
| 3 | Batas Jam Layanan | Validasi jam < 08:00, > 15:00, serta jam selesai <= mulai | Validasi ditolak pada field end_time / start_time | Lulus |
| 4 | Jeda Istirahat | Validasi jam kustom 11:00–13:00 vs sesi pagi/siang & Full Day | Kustom bentrok ditolak; sesi split & Full Day valid | Lulus |
| 5 | Deteksi Bentrok Jam | Fungsi hasTimeOverlap() pada jam beririsan vs bersebelahan | Beririsan = true; bersebelahan = false | Lulus |
| 6 | Validasi reCAPTCHA | Rule Recaptcha via Http::fake() & widget form login | Token valid lolos; token invalid ditolak; widget tampil | Lulus |

*(Catatan pemetaan: 6 baris di atas merangkum 12 unit test aktual pada `tests/Unit/BookingScheduleServiceTest.php` [6], `tests/Unit/RecaptchaRuleTest.php` [5], dan `tests/Unit/ExampleTest.php` [1]. Status "lolos aturan jadwal service" pada baris ke-2 hanya menilai logika tanggal/jam `BookingScheduleService` tanpa lapisan autentikasi; penolakan Tamu tanpa login dan penerbitan kode `BKG-*` diuji pada lapisan Feature Testing.)*

---

### 3.3 Tabel 3.3 — Hasil Pengujian Feature Testing (PHPUnit)

| No | Fitur | Skenario yang Diuji | Hasil yang Diharapkan | Status |
|---:|---|---|---|---|
| 1 | Registrasi dan Login | Validasi daftar akun pelanggan, login email/sandi, dan ubah sandi OTP | Akun USR-* terdaftar & login berhasil; input/sandi salah ditolak | Lulus |
| 2 | Google OAuth | Pengalihan login Google serta callback akun baru maupun akun lama | Redirect Google berhasil; akun baru dibuat tanpa duplikasi data | Lulus |
| 3 | Reservasi | Pengajuan data valid (pelanggan login), data tidak lengkap, & akses Tamu | Data valid terbit BKG-*; data invalid & Tamu tanpa login ditolak | Lulus |
| 4 | Ketersediaan Jadwal | Cek slot kosong/terisi via /api/room-slots & tolak pengajuan jam bentrok | Status tersedia/menunggu/terisi akurat; jadwal bentrok ditolak (422) | Lulus |
| 5 | Jam Operasional | Validasi Jumat libur, akhir pekan RMM/RRP, jam 08:00–15:00, & istirahat | Pelanggaran hari/jam operasional ditolak; jadwal sesuai aturan diterima | Lulus |
| 6 | Verifikasi | Persetujuan/penolakan reservasi admin & pencegahan setujui jadwal bentrok | Status & log audit tercatat; persetujuan bentrok final ditolak | Lulus |
| 7 | Hak Akses | Pembatasan akses lintas peran Tamu, Pelanggan, Admin, dan Super Admin | Setiap peran hanya dapat mengakses rute/fitur sesuai hak akses RBAC | Lulus |
| 8 | Live Chat | Kirim pesan pelanggan, balasan admin, status terbaca, & tolak pesan kosong | Pesan MSG-* tersimpan & is_read diperbarui; pesan kosong ditolak | Lulus |
| 9 | Dashboard | Ketepatan angka statistik KPI pengajuan, jadwal hari ini, & pesan baru | Jumlah menunggu, disetujui, total, & chat belum dibaca cocok dengan DB | Lulus |
| 10 | Laporan | Filter laporan rekapitulasi, cetak laporan dinas, cek status, & cetak bukti | Laporan periode, surat bukti /booking/cetak, & lampiran tampil valid | Lulus |

*(Catatan pemetaan: 10 baris fitur di atas merangkum 67 feature test aktual pada `tests/Feature/AdminPanelTest.php` [24], `tests/Feature/GoogleAuthAndChatTest.php` [19], `tests/Feature/NewScheduleRulesAndUuidTest.php` [12], `tests/Feature/CustomerProfileOtpTest.php` [8], dan `tests/Feature/ExampleTest.php` [4].)*

---

### 3.4 Batasan Cakupan Pengujian

Capaian **79 test dan 330 assertions** menunjukkan bahwa seluruh skenario uji otomatis yang didefinisikan pada suite PHPUnit lulus pada eksekusi tersebut, **bukan bukti bahwa seluruh kemungkinan kondisi atau jalur eksekusi aplikasi telah teruji secara menyeluruh (*exhaustive testing*)**. Batasan pengujian otomatis pada proyek ini meliputi:

1. **Simulasi layanan eksternal (*mocking*):** Alur Google OAuth disimulasikan dengan `Mockery` (`Socialite`), rule `Recaptcha` menggunakan `Http::fake()` serta melewati verifikasi jaringan saat `APP_ENV=testing` (`phpunit.xml`), dan pengiriman email menggunakan driver `MAIL_MAILER=array` (tidak menembak server SMTP eksternal).
2. **Belum mengukur persentase *code coverage*:** Eksekusi PHPUnit tidak menyertakan metrik persentase cakupan baris kode atau percabangan melalui Xdebug/PCOV.
3. **Alur lupa kata sandi OTP publik:** Rute `PasswordResetController` (`/lupa-password`, `/verifikasi-otp`, `/kirim-ulang-otp`, `/reset-password/{token}`) belum tercakup oleh berkas feature test khusus (pengujian OTP yang tersedia berfokus pada perubahan kata sandi di halaman profil pelanggan pada `CustomerProfileOtpTest`).
4. **Interaksi browser & JavaScript sisi klien:** PHPUnit memverifikasi respons HTTP, JSON, struktur HTML dari server, dan kondisi database; perilaku JavaScript interaktif browser (modal dinamis, sinkronisasi `localStorage` pada `/riwayat`, dan tampilan responsif) tetap membutuhkan verifikasi manual/browser.
5. **Konkurensi (*race condition*):** Pengujian belum mensimulasikan dua permintaan pengajuan jadwal identik yang masuk bersamaan dalam satu waktu.

### 3.5 Bukti Ringkas Eksekusi PHPUnit

```text
> php artisan test --testsuite=Unit --compact
Tests:    12 passed (53 assertions)
Duration: 0.72s

> php artisan test --testsuite=Feature --compact
Tests:    67 passed (277 assertions)
Duration: 6.67s

> php artisan test --compact
Tests:    79 passed (330 assertions)
Duration: 6.25s
```
