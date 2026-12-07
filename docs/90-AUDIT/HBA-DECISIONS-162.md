# HBA-DECISIONS-162 — SPK Cetak: Kop, PIC, Nomor, Kelengkapan Unit

Sumber: chat HBA 2026-12-07 — arahan atas usulan desain SPK cetak.

## Keputusan HBA

Kop dan logo memakai PT PANCA ABADI GLOBALINDO. Field kontak memakai awalan sapaan sehingga tertulis Bpk/Ibu sebelum setiap nama. Nomor SPK memakai nomor yang sama dengan nomor WO tanpa penomoran tersendiri. Seluruh kelengkapan unit tetap ditampilkan walau datanya kosong.

## Pemetaan ke aksi

Kop PAG diterapkan pada desain SPK. Awalan Bpk/Ibu diterapkan pada baris kontak. Penomoran disamakan dengan wo_number. Blok unit menampilkan seluruh baris kelengkapan termasuk baris kosong.

## Status

Desain direvisi di scratch (`spk-design.html`) memakai contoh WO-2026-009. Belum dibangun di dalam aplikasi CRM — menunggu otorisasi pembangunan satu kalimat yang menyebut layar detail WO sebagai lokasi tombol cetak.

## Tambahan 2026-12-07 — Nomor SPK-1 dan Barcode Unit

HBA menambah dua arahan. Nomor SPK memakai nomor WO ditambah akhiran sehingga tertulis WO-2026-009/SPK-1 dengan tetap menampilkan acuan WO aslinya. Asumsi ini dipakai karena frasa SPK-1 belum menjelaskan apakah awalan atau akhiran, dan Bapak dapat mengoreksi bila yang dimaksud adalah SPK-1 di depan. Barcode yang dimaksud diwujudkan sebagai QR portal unit yang sama dengan yang sudah ada di layar unit, berisi kode 3PWS6Q573V untuk contoh MEBS-01 dengan tujuan pindai membuka profil beserta riwayat layanan customer-safe setelah login. Akses tanpa login tidak dibuka karena akan mengubah aturan visibilitas yang sudah terkunci, kecuali Bapak memutuskan sebaliknya secara eksplisit. Desain scratch sudah memuat blok pindai tersebut beserta kode dan tujuan pindainya.

## Revisi 2026-12-07 — Nomor tunggal dan QR kanan atas

Atas arahan lanjutan HBA, acuan WO ganda dihapus sehingga judul hanya menampilkan No WO-2026-009/SPK-1 beserta statusnya karena nomor SPK tersebut sudah menjelaskan nomor WO-nya. QR unit dipindah ke kanan atas dalam satu baris bersama logo dan kop perusahaan beserta keterangan pindai profil unit dan kodenya, sedangkan blok pindai di bagian bawah dihapus.

## Revisi 2026-12-07 — QR digabung baris SPK dan halaman dirapatkan

Atas arahan HBA karena barcode terasa menyisakan banyak ruang kosong, QR dipindah dari baris kop menjadi sebaris dengan judul SPK beserta nomor dan tanggalnya. Ukuran QR dikecilkan dan seluruh jarak tegak dirapatkan sehingga halaman lebih padat dan hemat kertas saat dicetak.

## Revisi 2026-12-07 — Baris logo dan SPK digabung agar QR lebih besar

Atas arahan HBA agar barcode tampil lebih besar, baris logo perusahaan dan baris judul SPK digabung menjadi satu kepala gabungan. QR kini berada di kanan dengan ukuran lebih besar setinggi gabungan logo dan judul tersebut sehingga tetap hemat ruang tegak dan mudah dipindai.

## Revisi 2026-12-07 — Logo PAG asli, keterangan pindai, dan sel kosong isi manual

Atas arahan HBA, logo teks diganti memakai logo asli milik PAG yang diambil dari profil perusahaan. Keterangan di bawah barcode diganti menjadi scan for unit profile. Sel unit yang kosong tetap ditampilkan dengan tulisan Data belum ada, Teknisi isi manual berwarna terang agar mudah ditimpa tulisan tangan saat cetak.

## Revisi 2026-12-07 — Status, sumber SR, dan kaki halaman dihapus

Atas arahan HBA, status dan sumber SR dihapus dari kepala SPK sehingga judul hanya menampilkan nomor beserta tanggal pembuatannya. Baris teknisi dan tanggal penugasan memakai tulisan terang yang sama agar bisa diisi manual. Kaki halaman berisi keterangan sistem dihapus seluruhnya sehingga tidak tercetak.

## Yang tidak diubah

Tidak ada perubahan skema, migrasi, atau data. Tidak ada aturan bisnis baru di luar empat arahan di atas.
