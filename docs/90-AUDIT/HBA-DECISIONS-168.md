# HBA-DECISIONS-168 — Formulir pendaftaran pelanggan (nama, telepon, perusahaan)

Sumber: laporan HBA 2026-12-07 — saat hendak login masih belum ada keterangan untuk isi daftar nama, nomor telepon, dan alamat email.

## Temuan verifikasi

Benar ada yang hilang. Pelanggan yang masuk dengan Google otomatis terdaftar sebagai Pelanggan_umum tetapi tidak pernah diminta nama, telepon, dan perusahaan, sehingga antrean intake staf tidak pernah terisi dari jalur ini. Endpoint pencatatan intake publik sudah ada namun tidak ada satu pun layar yang memanggilnya dari sisi pelanggan; satu-satunya permukaan intake adalah antrean sisi staf. Pendaftaran manual tanpa Google tidak dibangun karena identitas eksternal terkunci hanya Google (IS-03) — email otomatis memakai akun Google sehingga tidak ada kolom email pada formulir, sesuai desain terkunci HBA-DECISIONS-16.

## Yang dibangun

Dua endpoint milik-sendiri yaitu GET dan POST /api/intake/mine yang wajib login dan boleh dipakai peran pelanggan. Subjek dan email di-resolve dari identitas Google pada sesi dan tidak pernah diambil dari input sehingga tidak ada yang bisa mengajukan atas nama orang lain. Pengajuan PENDING yang masih berjalan tidak diduplikasi. Layar masuk kini menjelaskan alurnya yaitu masuk dengan Google lalu lengkapi nama, telepon, dan perusahaan pada layar berikutnya. Portal pelanggan menampilkan panel pendaftaran tepat di atas portal unit bila belum mengajukan, dan status menunggu verifikasi atau sudah tertaut sesudahnya. Alur pindai QR tetap seperti semula dan tidak terhalang panel ini.

## Bukti verifikasi

Dua uji HTTP hijau meliputi alur ajukan lalu terpantul, validasi kolom wajib, penolakan duplikasi, anonim 401, dan staf tanpa subjek mendapat jawaban kosong. Uji pintu publik hijau dengan rute baru terdaftar. Typecheck dan build hijau, bundle tayang memuat panel pendaftaran, hash HTML yang disajikan sama dengan dist di disk, dan rute baru menjawab 401 tanpa sesi yang membuktikan ia dirutekan bukan disembunyikan. Layanan backend dan UI sudah di-restart. Pekerjaan tersimpan pada cabang `feat/spk-print-20261207` komit `9e67312` dan `12e23d7`, sudah ter-push dan terkonfirmasi di server.

## Yang tidak diubah

Kewenangan peran dan desain intake terkunci tidak berubah. Tidak ada pendaftaran manual tanpa Google. Balasan staf atas pengajuan (utas balasan intake) belum ditampilkan ke pelanggan — tercatat sebagai pekerjaan lanjutan bila Bapak menghendaki. Penggabungan ke main menunggu gerbang HBA.
