# HBA-DECISIONS-169 — Masuk hanya dengan Google

Sumber otorisasi: chat HBA 2026-12-07 "hilangkan juga login manualnya. hanya bisa menggunakan google", disusul penjelasan bahwa akun teknisi lama dibiarkan tanpa email karena memang tidak aktif dan dibutuhkan untuk riwayat pekerjaan sebelumnya.

## Keputusan yang direkam

Formulir nama pengguna dan kata sandi dihapus dari layar masuk sehingga satu-satunya jalan masuk adalah tombol Masuk dengan Google. Akun teknisi lama tidak disentuh sama sekali dan riwayat pekerjaan mereka tetap utuh sebagai data. Tidak ada pendaftaran manual tanpa Google.

## Verifikasi sebelum eksekusi

Pemahaman HBA bahwa cukup mendaftarkan email agar masuk sesuai peran adalah tepat dengan presisi bahwa yang didaftarkan adalah nama pengguna yang berupa email Google (mekanisme klaim otomatis HBA 2026-10-23). Tiga akun pimpinan sudah tertaut manual, staf yang nama penggunanya berupa email Google asli otomatis masuk sesuai perannya, dan hanya akun tanpa email Google yang jatuh sebagai pelanggan biasa.

## Yang dibangun

Layar masuk kini Google-only beserta petunjuk alurnya. Endpoint kata sandi di backend tetap hidup untuk uji otomatis dan pemanggilan API langsung tetapi tidak bisa dipakai dari layar mana pun — layar yang mengeksposnya sudah tidak ada. Bila HBA menghendaki endpoint ikut dimatikan total, itu pekerjaan lanjutan dengan biaya perombakan seluruh uji HTTP yang semuanya masuk lewat kata sandi.

## Bukti verifikasi

Typecheck dan build hijau, bundle tayang memuat tombol baru dan nol kemunculan frasa kata sandi, hash HTML yang disajikan sama dengan dist di disk, layanan UI sudah di-restart, dan peramban headless pada deployment live lolos lima asersi yaitu tombol Google ada, kata sandi dan nama pengguna dan kredensial dev tidak ada, dan petunjuk pendaftaran ada. Pekerjaan tersimpan pada cabang `feat/spk-print-20261207` komit `6e612e4`, sudah ter-push dan terkonfirmasi di server.

## Revisi 2026-12-07 — Keterangan masuk ditulis ulang ramah pelanggan

Atas arahan HBA, seluruh teks keterangan lama dihapus dan diganti dua blok singkat yaitu Untuk pelanggan berisi langkah masuk dengan Google lalu lengkapi tiga isian lalu verifikasi lalu portal terbuka plus pindai QR sambil menunggu, serta Untuk staf berisi satu kalimat akun Google yang seragam. Perubahan presentasi saja, komit `c204aa0`, sudah tayang dan lolos empat asersi peramban.

## Yang tidak diubah

Akun, peran, data riwayat, kanon, dan keputusan bisnis tidak diubah. Penggabungan ke main menunggu gerbang HBA.
