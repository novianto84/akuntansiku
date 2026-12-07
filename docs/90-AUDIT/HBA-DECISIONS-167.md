# HBA-DECISIONS-167 — Step rencana material dan surat jalan

Sumber otorisasi: chat HBA 2026-12-07 — step rencana yang terlewat diminta dibuatkan, dengan keputusan boleh diedit, peran Sales Manager Coordinator Admin, jumlah konfirmasi boleh berbeda, dan rencana tercetak di SPK atau halaman 3 sebagai surat jalan barang.

## Keputusan HBA yang direkam

Rencana material boleh diubah selama masih terbuka dan belum dikonfirmasi dipakai. Pencatat rencana adalah Sales, Manager, Coordinator, dan Admin. Jumlah saat konfirmasi boleh berbeda dari rencana karena justru itulah fungsi pasangannya. Rencana tercetak sebagai halaman 3 Surat Jalan Material.

## Yang dibangun

Tabel baru `wo_material_plans` lewat migrasi v55 berisi barang, jumlah, satuan, catatan, tautan konfirmasi, dan penanda aktif, quantity-only tanpa valuasi. Domain baru mencatat rencana tanpa jejak inventaris karena barang belum bergerak, dan konfirmasi lewat mark_used yang mencatat pemakaian resmi sehingga jejak inventaris lahir di titik itu. Rencana yang sudah dikonfirmasi terkunci menjadi riwayat, penonaktifan memakai flag lunak. Layar rincian WO mendapat panel Rencana Material di atas panel pemakaian berisi tambah dengan lookup produk, ubah, nonaktifkan, dan Catat dipakai dengan jumlah dan tanggal yang bisa beda. Tulis dibatasi pada empat peran tersebut dan peran lain hanya membaca bekalnya. Cetak SPK bertambah halaman 3 Surat Jalan Material berisi rencana dan kolom Dipakai plus tanda tangan pihak bawa dan terima, dan kepala halaman pengujian disesuaikan menjadi halaman 2 dari 3.

## Bukti verifikasi

Sembilan uji domain hijau meliputi tanpa jejak saat rencana, peran yang diizinkan dan ditolak, ubah sebelum pakai, kunci setelah pakai, nonaktif lunak, jumlah boleh beda, cakupan workspace, dan ketiadaan field valuasi. Dua uji HTTP hijau meliputi alur penuh dan gerbang peran serta sesi. Uji pintu publik hijau dengan kedua rute baru terdaftar. Typecheck dan build hijau, keluaran cetak halaman 3 lolos sebelas asersi, bundle tayang memuat labelnya. Migrasi v55 sudah teraplikasi di database live lewat restart layanan, tabel dan kolom terverifikasi ada, dan rute baru menjawab 401 tanpa sesi yang membuktikan ia dirutekan bukan disembunyikan. Satu catatan bawaan: helper uji bersama make_wo_in_progress masih memanggil start eksplisit yang kini ditolak karena penugasan PRIMARY otomatis menggerakkan WO ke IN_PROGRESS — kerusakan bawaan di HEAD bersih yang juga menimpa uji pemakaian lama, bukan milik perubahan ini, sehingga uji rencana memakai WO OPEN langsung.

## Revisi 2026-12-07 — Surat jalan tanpa kolom Satuan

Atas arahan HBA, kolom Satuan dihapus dari halaman Surat Jalan Material karena satuan sudah menyatu pada kolom Rencana. Sel Dipakai yang masih kosong memakai tulisan terang isi dengan jumlah yang digunakan agar jelas diisi tangan. Perubahan presentasi saja, komit `c8ef3cc`, sudah tayang.

## Yang tidak diubah

Kewenangan backend tidak berubah selain penambahan peran rencana di satu modul baru. Kanon dan keputusan bisnis tidak diubah selain yang HBA putuskan di atas. Penggabungan ke main menunggu gerbang HBA.
