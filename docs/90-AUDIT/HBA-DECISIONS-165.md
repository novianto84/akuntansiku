# HBA-DECISIONS-165 — SPK: QR besar, centang PIC ringan, rancangan halaman pengujian

Sumber: chat HBA 2026-12-07 — QR hasil cetak terlalu kecil, kontak PIC terlalu banyak sehingga perlu opsi centang, lalu ambil opsi ringan, plus minta rancangan formulir halaman pengujian.

## Keputusan HBA

Ukuran QR cetak diperbesar. Opsi centang PIC memakai opsi ringan yaitu dipilih sesaat saat cetak tanpa disimpan ke database. Rancangan halaman kedua berisi data pengujian diminta untuk didesainkan sebagai usulan.

## Yang dibangun

Ukuran tampil QR pada lembar cetak dipaksa 180px karena SVG QR berukuran intrinsik kecil sehingga sebelumnya tampil mungil. Jendela pratinjau SPK kini menampilkan centang per PIC bila kontak lebih dari satu dengan semua tercentang sebagai bawaan, dan hasil centang dipakai pada pratinjau maupun cetak. Tanpa rute baru, tanpa skema baru, tanpa migrasi.

## Rancangan halaman pengujian (usulan, bukan keputusan)

Berkas `spk-page2-design.html` di scratch berisi rancangan Lembar Pengujian Teknisi sebagai halaman 2 lanjutan nomor SPK yang sama. Isinya empat bagian yaitu pemeriksaan awal sebelum pekerjaan, data ukur awal, pengujian akhir setelah pekerjaan, serta hasil dan catatan, ditutup tiga tanda tangan yaitu teknisi, pemeriksa, dan pelanggan. Seluruh butir berstatus usulan berdasarkan praktik servis genset umum: tanpa ambang lolos atau tidak lolos, tanpa aturan bisnis baru, dan siap dicoret atau ditambah oleh HBA. Halaman ini belum dibangun di CRM dan menunggu persetujuan isi dari HBA.

## Bukti verifikasi

Typecheck hijau dan build hijau. Bundle tayang memuat label centang PIC, hash HTML yang disajikan sama dengan dist di disk, dan layanan UI sudah di-restart. Pekerjaan tersimpan pada cabang `feat/spk-print-20261207` komit `b36796d` plus komit QR `fe2acf1`, sudah ter-push dan terkonfirmasi di server.

## Yang tidak diubah

Backend, skema, migrasi, kanon, dan keputusan bisnis tidak diubah. Pilihan centang PIC tidak disimpan sehingga setiap buka jendela kembali ke semua tercentang. Penggabungan ke main menunggu gerbang HBA.
