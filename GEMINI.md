# Project Context: Sistem Booking Lapangan Futsal

## Identitas Proyek
- **Nama:** Sistem Booking Lapangan Futsal (Final Project RPL)
- **Tim:** Kelompok 8 - Kelas IF3A, Universitas Nahdlatul Ulama Al Ghazali Cilacap
- **Anggota & Pembagian Modul:**
  - Anggota 1: Akun & Auth, Lapangan, Jadwal & Tarif
  - Anggota 2: Booking, Pembayaran & Webhook, Scheduler Auto-Batal
  - Anggota 3: Pembatalan & Refund, Promo, Laporan, Pengujian & Dokumentasi

## Arsitektur & Tech Stack
- **Gaya Arsitektur:** Monolitik berlapis (MVC + Service Layer)
- **Backend:** PHP & Laravel (Eloquent ORM, Middleware RBAC, Scheduler, Queue driver database)
- **Frontend:** Blade & Tailwind CSS (responsif, palet hijau tua & putih tulang sesuai mockup)
- **Database:** MySQL (InnoDB) — 10 tabel: `users`, `lapangan`, `jadwal_tarif`, `booking`, `booking_slot`, `pembayaran`, `promo`, `pembatalan`, `refund`, `notifikasi`
- **Eksternal:** Midtrans Sandbox (QRIS & Virtual Account), Email SMTP (Mailtrap di dev)
- **Testing:** PHPUnit/Pest & Postman (untuk uji webhook)

## Aturan Bisnis & Keamanan Wajib
1. **Satu Halaman Login (UC-02):** Redirect sesuai `role` (`pelanggan`, `admin`, `pemilik`). Terapkan rate limit dan kunci akun 15 menit setelah 5 kali gagal login.
2. **Pencegahan Double Booking:** Selalu bungkus pembuatan booking dalam transaksi database dan simpan ke `booking_slot` dengan constraint `UNIQUE (lapangan_id, tanggal, jam)`.
3. **Pembayaran Penuh & Auto-Batal:** Tidak ada DP. `batas_bayar = now() + 60 menit`. Scheduler berjalan tiap menit untuk membatalkan booking `Menunggu Pembayaran` yang kedaluwarsa dan menghapus `booking_slot`.
4. **Snapshot Harga:** Simpan `total` dan `diskon` di tabel `booking` saat transaksi dibuat agar tidak berubah jika tarif atau promo diedit.
5. **Webhook Aman:** Wajib verifikasi signature Midtrans, cocokkan `order_id_gateway` dan `nominal` di `routes/api.php`.
6. **Pembatalan & Refund:** Hanya dapat diproses jika diajukan ≥ 24 jam sebelum jadwal main dan wajib disetujui Admin. Booking yang sudah dibayar mendapat refund 100%. Jika gateway gagal/tidak mendukung refund otomatis, status menjadi `tertunda` dan Admin menindaklanjuti manual.
7. **Status Booking:** `Menunggu Pembayaran`, `Menunggu Verifikasi`, `Terkonfirmasi`, `Bermasalah`, `Dibatalkan`, `Selesai`.
8. **Kerahasiaan:** Semua API key dan kredensial database wajib disimpan di `.env` (jangan pernah di-commit).
