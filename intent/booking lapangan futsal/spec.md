# Spec: Sistem Booking Lapangan Futsal

- **Intent:** [intent.md](intent.md)
- **Status:** draf
- **Disetujui oleh:** (nama product owner dan tanggal)

## Rujukan rancangan

| Jenis | Gambar | Bagian yang dipakai |
|---|---|---|
| Use case | [use-case.jpg](../../design/use-case/use-case.jpg) | 14 use case (`UC-01` s.d. `UC-14`), 4 aktor: Pelanggan, Admin, Pemilik, Payment Gateway |
| Architecture | [architecture.png](../../design/architecture/architecture.png) | Arsitektur monolitik berlapis (Laravel MVC), Midtrans sandbox, Scheduler, Queue Worker |
| ERD | [erd.png](../../design/erd/erd.png) | `users`, `lapangan`, `jadwal_tarif`, `booking`, `booking_slot`, `pembayaran`, `promo`, `pembatalan`, `refund`, `notifikasi` |
| Sequence | `../../design/sequence/*` | Registrasi, Login, Booking Lapangan, Pembayaran, serta Pembatalan dan Refund |
| Mockup | `../../design/mockup/Login (UC-02).png` | Halaman masuk satu pintu |
| Mockup | `../../design/mockup/Pesan Lapangan (UC-03, UC-04, UC-05).png` | Pemilihan lapangan, tanggal, jam, kode promo, ringkasan tarif |
| Mockup | `../../design/mockup/Pembayaran (UC-07).png` | Rincian kode booking, timer 60 menit, pilihan QRIS/VA, cek status |
| Mockup | `../../design/mockup/Riwayat dan Pembatalan (UC-06, UC-08).png` | Daftar riwayat booking dan modal konfirmasi ajukan pembatalan |
| Mockup | `../../design/mockup/Dashboard Admin Verifikasi Pembayaran (UC-09).png` | Ringkasan angka dan tabel verifikasi pembayaran |
| Mockup | `../../design/mockup/Dashboard Admin Pembatalan dan Refund (UC-10, UC-11)@2x.png` | Tabel permohonan pembatalan dan tabel proses refund |
| Mockup | `../../design/mockup/Laporan Pemilik (UC-14)@2x.png` | Ringkasan bulanan, pendapatan per minggu, okupansi per lapangan, tombol ekspor PDF/Excel |

## Alur utama

1. **Registrasi dan Login (UC-01, UC-02):** Pelanggan mendaftar akun baru lalu diarahkan ke halaman login. Semua peran masuk melalui satu halaman login dan diarahkan ke dashboard sesuai perannya (Pelanggan, Admin, atau Pemilik).
2. **Pesan Lapangan (UC-03, UC-04, UC-05):** Pelanggan memilih lapangan, tanggal, jam, dan durasi. Sistem memeriksa ketersediaan jadwal, menampilkan jam yang sudah dipesan secara tercoret, dan mengizinkan input kode promo opsional. Setelah pelanggan menekan "Konfirmasi dan Bayar", sistem mengunci slot sementara, membuat booking berstatus `Menunggu Pembayaran` dengan batas bayar 60 menit, lalu membuka halaman pembayaran.
3. **Pembayaran dan Verifikasi (UC-07, UC-09):** Pelanggan memilih QRIS atau Virtual Account dan membayar dalam batas waktu 60 menit. Setelah Payment Gateway mengirim notifikasi berhasil, status booking berubah menjadi `Menunggu Verifikasi`. Admin memeriksa data pembayaran; jika menekan "Sesuai", status berubah menjadi `Terkonfirmasi` dan bukti booking dikirim ke pelanggan.
4. **Pembatalan dan Refund (UC-08, UC-10, UC-11):** Pelanggan membuka riwayat booking, memilih booking, lalu mengajukan pembatalan. Sistem memvalidasi bahwa selisih waktu ke jadwal main minimal 24 jam, lalu mencatat permohonan berstatus `diajukan` untuk diperiksa Admin. Jika Admin menekan "Setujui", status booking berubah menjadi `Dibatalkan` dan slot dilepas. Jika booking sudah dibayar, dibuat catatan refund 100% agar Admin memproses pengembalian dana hingga selesai.
5. **Laporan Pemilik (UC-14):** Pemilik membuka halaman laporan, memilih bulan pada filter, melihat ringkasan pendapatan, jumlah booking terkonfirmasi, okupansi rata-rata, tabel pendapatan per minggu, dan okupansi per lapangan, serta dapat mengekspor laporan ke PDF atau Excel.

## Alur gagal

- **Registrasi atau isian kosong/tidak valid:** Sistem menampilkan pesan kesalahan pada isian yang bermasalah dan tidak menyimpan akun atau data.
- **Salah password saat login:** Sistem menampilkan pesan kesalahan dan tetap di halaman login; setelah 5 kali gagal berturut-turut, akun dikunci selama 15 menit.
- **Akses tanpa hak akses:** Pengguna yang mencoba membuka halaman milik peran lain ditolak dan tidak dapat melihat atau mengubah data tersebut.
- **Jadwal sudah diambil (bentrok):** Jika dua pelanggan memesan lapangan, tanggal, dan jam yang sama bersamaan, permintaan kedua ditolak dengan pesan bahwa slot sudah terisi.
- **Kode promo tidak valid/kedaluwarsa/kuota habis:** Sistem menampilkan alasan penolakan kode dan booking tetap dapat dilanjutkan tanpa potongan harga.
- **Pembayaran gagal atau melewati 60 menit:** Status pembayaran dicatat gagal atau dibatalkan otomatis oleh sistem, status booking berubah menjadi `Dibatalkan`, dan slot kembali tersedia.
- **Verifikasi pembayaran ditolak ("Tidak sesuai"):** Status booking berubah menjadi `Bermasalah`, Admin mengisi catatan verifikasi, dan pelanggan menerima pemberitahuan untuk tindak lanjut.
- **Pembatalan kurang dari 24 jam sebelum jadwal:** Sistem menampilkan alasan bahwa permohonan tidak dapat diproses dan status booking tidak berubah.
- **Pembatalan ditolak Admin atau refund tertunda:** Penolakan dicatat beserta alasannya dan dinotifikasikan ke pelanggan; jika refund berstatus `tertunda`, Admin diberi pemberitahuan untuk menindaklanjuti secara manual.

## Data

| Isian di layar | Tabel dan kolom | Aturan |
|---|---|---|
| Email, Password (Login) | `users.email`, `users.password`, `users.role`, `users.gagal_login`, `users.terkunci_sampai` | Password ter-hash; kunci akun 15 menit setelah 5 kali gagal |
| Lapangan (dropdown) | `lapangan.id`, `lapangan.nama`, `lapangan.jenis_lantai` | Hanya menampilkan lapangan berstatus aktif |
| Tanggal &amp; Pilih jam | `booking.tanggal`, `booking.jam_mulai`, `booking.durasi`, `booking_slot (lapangan_id, tanggal, jam)` | Kombinasi `(lapangan_id, tanggal, jam)` harus unik |
| Kode promo (opsional) | `promo.kode`, `promo.potongan`, `promo.tipe`, `promo.berlaku_sampai`, `promo.kuota`, `promo.aktif` | Kode unik, aktif, belum kedaluwarsa, dan kuota masih tersedia |
| Ringkasan tarif, potongan, total | `booking.total`, `booking.diskon`, `booking.promo_id`, `jadwal_tarif.tarif` | Simpan nilai hasil perhitungan di `booking` saat transaksi dibuat |
| Kode booking &amp; timer bayar | `booking.kode_booking`, `booking.status`, `booking.batas_bayar` | `batas_bayar = waktu sekarang + 60 menit` |
| Metode pembayaran &amp; QRIS/VA | `pembayaran.nominal`, `pembayaran.metode`, `pembayaran.status`, `pembayaran.order_id_gateway`, `pembayaran.dibayar_pada` | Verifikasi tanda tangan, nominal, dan `order_id_gateway` sebelum ubah status |
| Verifikasi pembayaran (Admin) | `booking.status`, `booking.catatan_verifikasi` | `Sesuai` → `Terkonfirmasi`; `Tidak sesuai` → `Bermasalah` |
| Permohonan pembatalan | `pembatalan.booking_id`, `pembatalan.alasan`, `pembatalan.status`, `pembatalan.catatan_admin`, `pembatalan.diajukan_pada`, `pembatalan.diproses_oleh` | Selisih jadwal main ≥ 24 jam |
| Refund | `refund.booking_id`, `refund.pembatalan_id`, `refund.nominal`, `refund.status`, `refund.catatan`, `refund.diproses_oleh` | Nominal 100% dari yang sudah dibayar |
| Laporan pendapatan &amp; okupansi | Agregasi `booking`, `pembayaran`, `lapangan`, `jadwal_tarif` | Filter per bulan (contoh: Desember 2026) |

## Kriteria penerimaan

| Kode | Kondisi atau aksi | Hasil yang diharapkan |
|---|---|---|
| AC-1 | Login dengan email dan password valid | Pengguna diarahkan ke dashboard sesuai perannya (Pelanggan, Admin, atau Pemilik) |
| AC-2 | Login gagal 5 kali berturut-turut | Akun dikunci selama 15 menit dan tidak bisa masuk meski password benar selama masa kunci |
| AC-3 | Pengguna membuka halaman milik peran lain | Akses ditolak |
| AC-4 | Dua pelanggan memesan lapangan, tanggal, dan jam yang sama bersamaan | Hanya satu booking yang tersimpan; permintaan kedua ditolak dengan pesan slot sudah terisi |
| AC-5 | Pelanggan memasukkan kode promo valid | Potongan harga dihitung dan tampil di ringkasan sebelum konfirmasi bayar |
| AC-6 | Pelanggan memasukkan kode promo tidak valid/habis | Muncul alasan penolakan kode dan booking tetap bisa lanjut tanpa diskon |
| AC-7 | Booking berstatus `Menunggu Pembayaran` melewati 60 menit | Status berubah otomatis menjadi `Dibatalkan` dan jam yang sebelumnya tercoret kembali tersedia |
| AC-8 | Notifikasi webhook pembayaran dengan tanda tangan tidak valid atau nominal tidak cocok | Status pembayaran dan booking tidak berubah |
| AC-9 | Admin menekan "Sesuai" pada verifikasi pembayaran | Status booking menjadi `Terkonfirmasi` dan notifikasi/bukti booking dikirim ke pelanggan |
| AC-10 | Admin menekan "Tidak sesuai" pada verifikasi pembayaran | Status booking menjadi `Bermasalah`, catatan tersimpan, dan pelanggan menerima pemberitahuan |
| AC-11 | Pelanggan mengajukan pembatalan kurang dari 24 jam sebelum jadwal | Permohonan ditolak dengan pesan alasan yang jelas dan status booking tidak berubah |
| AC-12 | Admin menyetujui pembatalan pada booking yang sudah dibayar | Status booking menjadi `Dibatalkan`, slot dilepas, dan tercatat refund 100% berstatus `diajukan` |
| AC-13 | Pemilik memilih bulan dan menekan "Ekspor PDF" atau "Ekspor Excel" | Data pendapatan &amp; okupansi sesuai bulan yang dipilih dan file laporan berhasil diunduh |

## Perlu perhatian

| Masalah | Keputusan | Diputuskan oleh |
|---|---|---|
| Menu sidebar Admin berbeda antara mockup `Verifikasi Pembayaran` (Pembatalan &amp; Refund terpisah) dan mockup `Pembatalan dan Refund` (digabung) | Digabung menjadi satu menu **Pembatalan dan Refund** sesuai mockup `Dashboard Admin Pembatalan dan Refund (UC-10, UC-11)@2x.png` | Tim Pengembang |
| Perubahan tarif lapangan atau kode promo di masa depan dapat mengubah nominal riwayat booking jika dihitung ulang | Wajib menyimpan *snapshot* `total` dan `diskon` di tabel `booking` saat transaksi dibuat | Dokumen Arsitektur |
| Metode pembayaran tertentu di Payment Gateway mungkin tidak mendukung refund otomatis | Sediakan opsi pencatatan refund manual oleh Admin dengan status `tertunda` / `selesai` | Dokumen Arsitektur |
| Validasi keamanan webhook pembayaran | Wajib memverifikasi signature, nominal, dan `order_id_gateway` sebelum mengubah status | Dokumen Arsitektur |

## Jawaban untuk pertanyaan terbuka di intent

1. **Batas waktu pembatalan 24 jam:** Untuk versi tugas akhir ini ditetapkan **tetap 24 jam** sebelum jadwal main. Nilai batas waktu disimpan pada konstanta atau konfigurasi terpusat agar mudah disesuaikan di kemudian hari tanpa harus membuat halaman pengaturan khusus Admin.
2. **Menu sidebar Admin ("Pembatalan" &amp; "Refund"):** Menu tersebut **digabung menjadi satu halaman/menu "Pembatalan dan Refund"** sesuai mockup `Dashboard Admin Pembatalan dan Refund (UC-10, UC-11)@2x.png` dan pengelompokan modul di Dokumen Arsitektur.
3. **Tindak lanjut pembayaran "Tidak sesuai" (*Bermasalah*) &amp; refund "Tertunda":**
   - Untuk pembayaran **Bermasalah**: Admin mengisi `catatan_verifikasi` (misalnya nominal kurang atau tidak cocok), sistem mengirim notifikasi kepada pelanggan, dan Admin menindaklanjuti penyelesaiannya secara langsung.
   - Untuk refund **Tertunda**: sistem memberi notifikasi kepada Admin. Jika metode pembayaran tidak mendukung refund otomatis melalui Midtrans, Admin memproses transfer manual dan memperbarui status refund menjadi `selesai` beserta catatan melalui tombol **Tindak Lanjuti**.
