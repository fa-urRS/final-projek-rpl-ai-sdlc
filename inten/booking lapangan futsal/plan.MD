# Plan: Sistem Booking Lapangan Futsal

- **Dibuat dari:** `intent.md`, `spec.md`, dan `Dokumen_Arsitektur_Sistem_Booking_Lapangan_Futsal_Koreksi.docx`
- **Kelompok:** Kelompok 8 - IF3A (Universitas Nahdlatul Ulama Al Ghazali Cilacap)
- **Status:** Siap implementasi (Tech Stack: Laravel, MySQL, Blade, Tailwind CSS, Midtrans Sandbox)
- **Prasyarat:** Setup project Laravel, konfigurasi `.env` (database, Midtrans sandbox, Mailtrap), serta migration & seeder 10 tabel utama (`users`, `lapangan`, `jadwal_tarif`, `booking`, `booking_slot`, `pembayaran`, `promo`, `pembatalan`, `refund`, `notifikasi`).

## File yang berubah

| File | Baru atau diubah | Isinya |
|---|---|---|
| `database/migrations/*` & `seeders/*` | baru | Skema 10 tabel termasuk `UNIQUE(lapangan_id, tanggal, jam)` pada `booking_slot` |
| `app/Http/Middleware/CekRole.php` | baru | Middleware RBAC untuk membatasi akses `pelanggan`, `admin`, dan `pemilik` |
| `app/Http/Controllers/Auth/*` | baru | Registrasi (UC-01) & Login satu pintu dengan rate limit & kunci akun 15 menit setelah 5x gagal (UC-02) |
| `app/Http/Controllers/Admin/LapanganController.php` & `JadwalTarifController.php` | baru | CRUD lapangan, jam operasional, tarif reguler/prime, dan penutupan slot (UC-12) |
| `app/Services/BookingService.php` & `app/Http/Controllers/Booking/BookingController.php` | baru | Cek ketersediaan, validasi kode promo, kunci `booking_slot` dalam transaksi DB, `batas_bayar` +60 menit, dan riwayat (UC-03–UC-06) |
| `app/Services/PaymentService.php` & `app/Http/Controllers/Webhook/MidtransWebhookController.php` | baru | Tagihan penuh QRIS/VA ke Midtrans, verifikasi signature webhook, dan update status bayar (UC-07) |
| `app/Console/Kernel.php` | diubah | Scheduler tiap menit untuk auto-batal booking melewati `batas_bayar` & hapus `booking_slot` |
| `app/Http/Controllers/Admin/VerifikasiController.php` | baru | Verifikasi pembayaran oleh Admin (`Sesuai` -> `Terkonfirmasi`, `Tidak sesuai` -> `Bermasalah`) (UC-09) |
| `app/Services/PembatalanService.php`, `RefundService.php`, & Controller terkait | baru | Validasi H-24, persetujuan/penolakan Admin, pelepasan slot, dan proses refund 100% (UC-08, UC-10, UC-11) |
| `app/Http/Controllers/Admin/PromoController.php` | baru | CRUD kode promo & validasi kuota/masa berlaku (UC-05, UC-13) |
| `app/Services/LaporanService.php` & `app/Http/Controllers/Owner/LaporanController.php` | baru | Rekap pendapatan bulanan/mingguan, okupansi per lapangan, dan ekspor PDF/Excel (UC-14) |
| `resources/views/{pelanggan,admin,pemilik}/*` | baru | Antarmuka Blade + Tailwind CSS sesuai mockup |
| `app/Notifications/{BookingTerkonfirmasi,RefundDiproses}.php` | baru | Notifikasi email SMTP via Laravel Queue (driver database) |
| `tests/Feature/*` & `tests/Unit/*` | baru | PHPUnit/Pest test untuk auth, bentrok slot, promo, webhook, H-24, refund, dan laporan |

## Urutan kerja (Mengacu Rencana 5 Minggu)

1. **Minggu 1 (Anggota 1–3):** Setup repositori Laravel, migration 10 tabel, seeder, autentikasi & RBAC (`CekRole.php`), dan login satu pintu (UC-01, UC-02).
2. **Minggu 2 (Anggota 1 & 2):** Modul Lapangan, Jadwal & Tarif (UC-12), tampilan ketersediaan, serta `BookingService` dengan pencegahan *double booking* (UC-03, UC-04, UC-06).
3. **Minggu 3 (Anggota 2):** Integrasi Midtrans sandbox, endpoint webhook di `routes/api.php`, scheduler auto-batal 60 menit, dan verifikasi Admin (UC-07, UC-09).
4. **Minggu 4 (Anggota 3):** Modul Pembatalan & Refund dengan validasi ≥ 24 jam (UC-08, UC-10, UC-11), Kode Promo (UC-05, UC-13), serta Laporan Pemilik & ekspor PDF/Excel (UC-14).
5. **Minggu 5 (Semua):** Pengujian otomatis & Postman (webhook), perbaikan *bug*, deploy (VPS/cPanel/Railway/Render dengan Nginx, HTTPS, cron, queue worker), dan dokumentasi demo.

## Risiko

| Risiko | Cara mengatasinya |
|---|---|
| *Double booking* saat dua pelanggan memesan jam & lapangan yang sama | Validasi ketersediaan di dalam transaksi database + `UNIQUE (lapangan_id, tanggal, jam)` pada tabel `booking_slot` |
| Harga lapangan atau nilai promo berubah sehingga laporan lama ikut berubah | Simpan *snapshot* `total` dan `diskon` langsung pada tabel `booking` saat transaksi dibuat |
| Webhook Midtrans palsu atau tidak sinkron | Verifikasi *signature key* Midtrans serta cocokkan `nominal` dan `order_id_gateway` sebelum mengubah status |
| Pembatalan diajukan kurang dari 24 jam sebelum jadwal | Validasi selisih waktu jadwal main vs waktu sekarang di `PembatalanService` sebelum menyimpan ke tabel `pembatalan` |
| Metode pembayaran tertentu tidak mendukung refund otomatis di gateway | Sediakan pencatatan hasil refund manual oleh Admin pada tabel `refund` |

## Bukti

| Kriteria | Bukti |
|---|---|
| UC-01, UC-02 (Auth, RBAC, Kunci Akun 5x Gagal) | Feature Test PHPUnit/Pest & screenshot `Login` |
| UC-03–UC-06 (Booking, Promo, Anti Double Booking) | Feature Test bentrok slot & screenshot `Pesan Lapangan` |
| UC-07, UC-09 (Midtrans Webhook, Auto-Batal, Verifikasi) | Uji webhook via Postman & screenshot `Pembayaran` serta `Verifikasi Pembayaran` |
| UC-08, UC-10, UC-11 (Batal H-24 & Refund 100%) | Feature Test aturan H-24 & screenshot `Riwayat dan Pembatalan` serta `Pembatalan dan Refund` |
| UC-14 (Laporan Pendapatan & Okupansi) | Screenshot `Laporan Pemilik` & file hasil ekspor PDF/Excel |
