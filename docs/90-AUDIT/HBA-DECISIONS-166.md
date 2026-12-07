# HBA-DECISIONS-166 — Halaman pengujian masuk cetak SPK

Sumber otorisasi: chat HBA 2026-12-07 "ok, setuju halaman 2 nya" atas rancangan pada HBA-DECISIONS-165.

## Yang dibangun

Lembar Pengujian Teknisi kini menyatu dalam hasil cetak SPK sebagai halaman 2 lanjutan nomor SPK yang sama, dibuka pratinjau yang sama dan dicetak dalam satu pekerjaan cetak dengan ganti halaman otomatis. Isi dipasang apa adanya dari rancangan yang disetujui yaitu pemeriksaan awal, data ukur awal, pengujian akhir, hasil dan catatan, serta tiga tanda tangan yaitu teknisi, pemeriksa, dan pelanggan. Lembar ini murni isi-manual tanpa ambang lolos atau tidak lolos dan tanpa aturan bisnis baru.

## Bukti verifikasi

Typecheck hijau dan build hijau. Keluaran cetak dari kode aslinya lolos sebelas asersi meliputi judul halaman, kesinambungan nomor, keempat bagian, hour meter awal dan akhir, ganti halaman, ketiadaan ambang, dan keutuhan halaman 1. Bundle tayang memuat judul halaman pengujian, hash HTML yang disajikan sama dengan dist di disk, dan layanan UI sudah di-restart. Pekerjaan tersimpan pada cabang `feat/spk-print-20261207` komit `533810f`, sudah ter-push dan terkonfirmasi di server.

## Yang tidak diubah

Backend, skema, migrasi, kanon, dan keputusan bisnis tidak diubah. Penggabungan ke main menunggu gerbang HBA.
