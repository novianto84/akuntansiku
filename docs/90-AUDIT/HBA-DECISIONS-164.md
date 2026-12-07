# HBA-DECISIONS-164 — Pembangunan Cetak SPK di CRM

Sumber otorisasi: chat HBA 2026-12-07 "ok. sip. eksekusi masukan ke CRM kita" atas desain SPK yang dimatangkan lewat HBA-DECISIONS-162 (kop PAG, sapaan Bpk/Ibu, nomor WO ditambah SPK-1, QR kanan atas gabungan baris logo dan SPK, sel kosong tulisan terang isi manual, tanpa status tanpa sumber SR tanpa kaki sistem).

## Yang dibangun

Komponen baru `crm/ui/src/components/SpkPrint.tsx` yang merakit lembar SPK murni dari data yang sudah tercatat (WO, pekerjaan, unit, perusahaan, kontak, penugasan, kode QR portal unit, profil PAG) plus jendela cetak mandiri dan pratinjau iframe. Layar rincian WO (`WoDetailScreen.tsx`) mendapat tombol Cetak SPK di kepala panel dan jendela pratinjau berisi tombol cetak. Tidak ada rute baru, tidak ada skema baru, tidak ada migrasi, tidak ada aturan bisnis baru.

## Bukti verifikasi

Typecheck hijau dan build hijau. Keluaran HTML dari fungsi aslinya diuji dengan data berbentuk WO-2026-009 berisi logo PAG asli dan kode QR 3PWS6Q573V: 15 asersi hijau meliputi nomor SPK, kop dan logo, sapaan kontak, caption pindai, QR terbaca, sel kosong isi manual, serta ketiadaan status, sumber SR, dan kaki sistem. Bundle tayang memuat label Cetak SPK dan SPK-1, hash HTML yang disajikan sama dengan dist di disk, dan backend menjawab 200. Layanan UI di-restart setelah build.

## Catatan versi dan cabang

Cabang `feat/spk-print-20261207` di repo CRM, komit `fe49712`, sudah push ke origin dan terkonfirmasi di server. Tidak merge ke main: penggabungan menunggu gerbang HBA.

## Yang belum atau tidak diubah

Uji browser masuk-log sebagai peran staf belum dilakukan karena kredensial peran tersebut milik HBA dan tidak ditebak. Pemeriksaan visual akhir diserahkan pada pembukaan layar rincian WO oleh HBA. Backend, skema, kanon, dan keputusan bisnis tidak diubah.
