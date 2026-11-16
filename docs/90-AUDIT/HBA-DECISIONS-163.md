# HBA DECISION RECORD — Status penawaran Open/Closed & riwayat pelanggan (2026-11-16)

```text
Record ID:      HBA-DECISIONS-163
Date:           2026-11-16
Author:         Hermes (AI Manager / Lead Architect) — record author only
Authority:      Human Business Authority (anto) — decision owner
Status:         RECORDED — keputusan HBA via chat 2026-11-16, dikanonkan atas perintah HBA
Classification: Audit record. NOT a canonical specification document.
Implementation: Migrasi schema (v54), perubahan domain/HTTP, perubahan UI, tes.
```

> Rekaman ini menangkap keputusan HBA verbatim beserta konteks audit AI Manager.
> Keputusan HBA = otorisasi pengerjaan untuk lingkup di bawah. Kanon yang dirujuk:
> addendum CD-05, IS-01, IS-06, dan IS-08 bertanggal sama.

## Keputusan HBA (verbatim)

> CRM MITRASP,
> Di setiap penawaran buatkan statusnya. Status Open, dan Closed.
> Open jika sudah dibuat, Closed jika sudah ditutup.
> Flow nya pada saat penawaran dibuat, dan closed jika ditutup manual, atau jika sudah dipindah jadi pesanan,
> Lalu tampilkan penawaran yang open di halaman Penawaran. dan juga simpan setiap penawaran ataupun pesanan ke profil customer. yang bisa buka hanya internal.
> Saya tau belum ada kanonisnya. maka dari itu, saya perintahkan buat kanonisnya.

## RESULT

Status penawaran sekarang hanya dua: **Open** dan **Closed**. Penawaran lahir Open saat
dibuat, menjadi Closed saat ditutup manual atau saat dipindah menjadi pesanan. Halaman
Penawaran menampilkan daftar penawaran yang masih Open (dengan kendali untuk memunculkan
yang Closed), dan setiap penawaran maupun pesanan tersimpan pada profil pelanggan yang
hanya bisa dibuka staf internal. Aturannya sudah dikanonkan lewat empat addendum dan
catatan register.

## Yang sudah ada sebelum rekaman ini (bukan hasil kerja hari ini)

Pesanan dari penawaran sudah dibangun lebih dulu pada 2026-11-16 (commit CRM `51d50d3`,
`feat(orders): pesanan dari penawaran atau mandiri`): tabel `orders`/`order_items`,
`app/penawaran/orders.py`, route `/api/orders` dan `/api/quotations/<id>/close`, layar
Pesanan, serta panel "Catatan penawaran" dan "Histori pesanan" pada profil perusahaan.
Docstring modul menyebut sumbernya "HBA 2026-11-16", tetapi **tidak ada rekaman audit
yang memuatnya** sebelum rekaman ini — itu dicatat sebagai temuan, bukan diklaim.

## FINDINGS — keadaan sistem yang diverifikasi sebelum bekerja

- Kanon penawaran sebenarnya SUDAH ada: `docs/10-DECISIONS/CD-05` berstatus **LOCKED**,
  dengan model status `DRAFT → OPEN → PARTIALLY_CONVERTED → CLOSED`, penutupan otomatis
  hanya bila SEMUA item terkonversi, dan penutupan manual lewat persetujuan Manager/Admin
  beralasan wajib. Jadi perintah "belum ada kanonisnya" tidak sepenuhnya tepat; yang
  belum ada adalah kanon untuk perilaku yang berjalan di CRM sekarang.
- Kode yang berjalan menyimpang dari CD-05 dalam tiga hal: kosakata status memakai
  `TERBUKA`/`SELESAI` (mengikuti RFQ), tidak ada `DRAFT`/`PARTIALLY_CONVERTED`, dan
  penutupan manual tidak melewati persetujuan Manager/Admin.
- `quotations.status` dan `orders.status` sudah ada sejak migrasi v53; jadi pekerjaan
  status bukan penambahan kolom, melainkan penyelarasan nilai dan permukaan tampil.
- Sebelum perubahan: head skema live = 53, 4 penawaran semuanya `TERBUKA`, tabel
  `orders` kosong (0 baris), dan layar Penawaran belum punya daftar penawaran sama
  sekali — tombol "Jadikan pesanan"/"Tutup" hanya hidup pada penawaran yang baru saja
  disimpan di sesi itu.

## Yang dibangun

- **Migrasi v54 `crm_quotation_status_open_closed`** (`app/migrations/migrate.py`):
  menormalkan `quotations.status` dan `orders.status` menjadi `OPEN`/`CLOSED` (nilai
  `BATAL` pada pesanan dibiarkan karena itu pembatalan, bukan penutupan) plus indeks
  `idx_quotations_status`; `down` mengembalikan kosakata lama dan menghapus indeks.
- **Domain** (`app/penawaran/quotations.py`, `app/penawaran/orders.py`):
  `QUOTATION_STATUSES = ("OPEN","CLOSED")`; penawaran baru selalu ditulis `OPEN`
  (kolom lama punya DEFAULT `TERBUKA`, jadi nilainya di-set eksplisit); penutupan manual
  dan penutupan otomatis oleh pesanan menulis `CLOSED`; `list_quotations` menerima
  saringan `status` dan menolak nilai tak dikenal dengan `ValueError`.
- **HTTP** (`app/server.py`): `GET /api/quotations?status=OPEN` (juga menerima
  `company_id`), 400 untuk status tak dikenal. Jalur ini tetap staf-saja lewat
  `_require_auth`; tidak ada allowlist pintu yang dilonggarkan.
- **UI**: `ui/src/lib/status.ts` (label `Open`/`Closed`/`Batal` + warna badge, nilai lama
  tetap diterjemahkan); `api.quotations(companyId?, status?)`; panel baru
  **"Penawaran Open"** di `PenawaranScreen.tsx` berisi nomor, pelanggan, tanggal, total,
  status, tombol "Jadikan pesanan" dan "Tutup" per baris, plus kendali
  "Tampilkan yang Closed"/"Sembunyikan yang Closed" dan "Muat ulang"; tombol lama pada
  penawaran yang baru disimpan memakai jalur yang sama; `CompanyDetailScreen.tsx` dan
  `PesananScreen.tsx` menampilkan status sebagai badge Open/Closed.
- **Tes**: `tests/test_quotation_status.py` baru (migrasi v54 pulang-pergi, penawaran
  baru OPEN, penutupan manual CLOSED, pesanan menutup penawaran, saringan status, status
  tak dikenal, serta HTTP: tanpa sesi 401, staf hanya melihat Open, pelanggan 403 pada
  `/api/quotations` dan `/api/orders`); `tests/test_orders.py` disesuaikan ke kosakata
  baru.

## Bukti verifikasi

- `python3 -m unittest tests.test_migrations tests.test_orders tests.test_quotation_status`
  → **Ran 23 tests, OK**.
- `python3 -m unittest tests.test_penawaran_http tests.test_penawaran_lookup
  tests.test_doors tests.test_quotation_pdf tests.test_company_documents`
  → **Ran 60 tests, OK**.
- `npm run typecheck` bersih; `npm run build` berhasil (bundle `index-C65xDEYz.js`).
- Deploy: `journalctl --user -u crm.service` mencetak `applied migrations on startup: [54]`;
  DB live head = 54, `idx_quotations_status` ada, 4 penawaran lama kini `OPEN`.
- HTTP live lewat pintu publik 8092 dengan sesi staf: `?status=OPEN` → 4 baris `OPEN`,
  tanpa saringan → 4 baris, `?status=LUNAS` → 400, tanpa sesi → 401.
- Peramban sungguhan pada `http://127.0.0.1:8092/`: menu Penawaran menampilkan panel
  "Penawaran Open" berisi 4 penawaran dengan badge `Open` dan tombolnya; profil
  perusahaan Bunindo Mitra Abadi menampilkan "Catatan penawaran" dengan status `Open`
  dan "Histori pesanan" kosong.
- Sesi verifikasi dibersihkan: dua sesi yang dibuat saat verifikasi (id 421 dan 422)
  sudah dicabut, sehingga tidak ada login percobaan yang tertinggal.

## SCOPE CHECK

Yang disentuh hanya penawaran/pesanan dan permukaannya. Tidak ada perubahan pada RFQ,
harga, PPN, nomor dokumen, service request, work order, portal pelanggan, maupun peran.
`BATAL` pada pesanan tidak diubah. Tidak ada penambahan modul, peran, izin, atau integrasi.

## CANONICAL SAFETY

- CD-05 berstatus LOCKED dan isinya **tidak ditulis ulang**; revisi masuk sebagai addendum
  yang menyebut dirinya revisi Q4/Q5, dan konsekuensi atas Q1/R-16 dinyatakan sebagai
  konsekuensi langsung aturan HBA, bukan penafsiran.
- `PARTIALLY_CONVERTED`/`DRAFT` (CD-05 Q4) dan syarat persetujuan Manager/Admin untuk
  penutupan manual (CD-05 Q5) dicatat **TERTUNDA**: sistem tidak menjalankannya dan
  rekaman ini tidak menghapusnya dari kanon.
- IS-01, IS-06, IS-08 hanya menerima addendum dengan bump versi aditif; isi lama tidak
  berubah. `DECISION_REGISTER.md` menerima satu catatan amendment aditif di atas
  `## Current Decision Documents` tanpa mengubah satu baris tabel pun.

## Masih terbuka

- Apakah sisa baris penawaran yang tidak dipesan boleh dipesan pada penawaran berikutnya
  (kalau ya, `PARTIALLY_CONVERTED` harus dihidupkan lagi dan aturan penutupan otomatis
  direvisi)?
- Apakah penutupan manual perlu persetujuan Manager/Admin seperti CD-05 Q5, atau cukup
  staf mana pun seperti perilaku sekarang?
- Rekaman otorisasi untuk fitur pesanan yang sudah dibangun lebih dulu (commit `51d50d3`)
  belum ada; perlu satu baris konfirmasi HBA agar jejak auditnya utuh.
- Nama status di layar memakai kata Inggris `Open`/`Closed` sesuai perintah HBA;
  RFQ masih memakai `TERBUKA`/`SELESAI` — apakah perlu diseragamkan juga?

## Langkah berikut termurah

Satu baris jawaban HBA untuk tiga pertanyaan pertama di atas; masing-masing hanya
menyentuh satu aturan dan satu tempat di kode, tanpa migrasi baru kecuali bila sisa
baris penawaran harus bisa dipesan lagi.
