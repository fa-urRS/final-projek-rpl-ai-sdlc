# Intent: Sistem Booking Lapangan Futsal

- **Penulis:** Kelompok 8 - Kelas IF3A (Muhammad Wildan Fauzi, Muhammad Syifaur Rohman, Ahmad Faizin Rofi)
- **Status:** draf
- **Disetujui oleh:** (nama product owner dan tanggal)

## Masalah

Pengelolaan pemesanan lapangan futsal secara manual menyulitkan pelanggan untuk mengecek ketersediaan jadwal secara langsung dan memproses pembayaran tanpa harus datang ke lokasi. Di sisi pengelola, pencatatan manual berisiko menimbulkan jadwal ganda (*double booking*), memperlambat proses verifikasi pembayaran serta pengajuan pembatalan/refund, dan menyulitkan pemilik dalam merekap pendapatan maupun tingkat okupansi lapangan.

## Hasil yang diinginkan

Pelanggan dapat melihat ketersediaan slot per jam, memesan lapangan dengan kode promo, membayar secara penuh melalui QRIS atau Virtual Account, melihat riwayat pemesanan, serta mengajukan pembatalan secara mandiri. Admin dapat memverifikasi pembayaran, memproses persetujuan pembatalan dan refund, serta mengelola data lapangan, jadwal/tarif, dan kode promo. Pemilik dapat memantau laporan pendapatan bulanan/mingguan dan okupansi per lapangan serta mengekspornya ke PDF atau Excel. Keberhasilan diukur dari tidak adanya bentrok jadwal, alur transaksi hingga verifikasi berjalan runtut, dan laporan tersedia secara otomatis.

## Pengguna dan sistem yang terdampak

- **Pelanggan:** Mengakses halaman registrasi, login, pemesanan lapangan, pembayaran, serta riwayat dan pengajuan pembatalan.
- **Admin:** Mengakses login satu pintu dan dashboard pengelolaan (verifikasi pembayaran, pembatalan dan refund, lapangan dan jadwal, serta kode promo).
- **Pemilik:** Mengakses login satu pintu dan halaman laporan pendapatan serta okupansi.
- **Payment Gateway (Midtrans Sandbox):** Menerima permintaan pembuatan tagihan, memproses pembayaran dan refund, serta mengirim notifikasi status ke sistem.
- **Layanan Notifikasi (Email SMTP / Mailtrap):** Mengirim pemberitahuan status booking dan refund.

## Batasan

- Sistem berbentuk aplikasi web responsif yang dapat diakses dari komputer dan telepon seluler.
- Pembayaran menggunakan mode *sandbox* sehingga tidak melibatkan uang sungguhan.
- Pembayaran dilakukan secara penuh tanpa uang muka (DP); pembayaran sebagian dan pelunasan di luar cakupan versi ini.
- Pembatalan memerlukan persetujuan Admin dan hanya dapat diproses jika diajukan minimal 24 jam sebelum jadwal main dengan refund 100% dari nominal yang sudah dibayar.
- Jika suatu metode pembayaran tidak mendukung refund otomatis melalui Payment Gateway, Admin memprosesnya secara manual dan mencatat hasilnya di sistem.

## Pertanyaan terbuka

1. Apakah kebijakan batas waktu pembatalan minimal 24 jam sebelum jadwal main akan bersifat tetap atau dapat diubah melalui pengaturan Admin di kemudian hari?
2. Untuk halaman menu sidebar Admin, apakah menu "Pembatalan" dan "Refund" akan dipisahkan menjadi dua halaman tersendiri atau digabung menjadi satu halaman "Pembatalan dan Refund"?
3. Bagaimana alur tindak lanjut yang diharapkan apabila status pembayaran ditandai "Tidak sesuai" (*Bermasalah*) oleh Admin atau saat refund berstatus "Tertunda"?
