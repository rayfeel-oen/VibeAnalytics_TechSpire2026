# Kopi Kawi — Studi Kasus Rapat Rencana 2027 (Persona Operasional)

> **Vibe Analytics · BNCC TechSpire 2026**  
> Analisis data penjualan jaringan kedai kopi fiktif **Kopi Kawi** (Malang, 1 Jan – 30 Nov 2026) untuk menyusun jadwal rapat rencana 2027 dan *team bonding* berbasis angka.

## Ringkasan Proyek

- **Persona dipilih:** **Operasional** — fokus pada jam & hari tersibuk serta perbandingan beban cabang secara adil per bulan aktif.
- **Dashboard utama:** [`dashboard/dashboard-operasional.html`](dashboard/dashboard-operasional.html)  
  Buka langsung dengan *double-click* di browser (**100% offline**, tanpa server).
- **Usulan keputusan:** Menyelenggarakan **Rapat Rencana 2027 & Bonding Tim** di **Kopi Kawi Kayutangan** pada hari **Selasa pukul 10:00–14:00** (slot paling lengang sebelum *rush* sore).

## Isi Dashboard

Memenuhi brief **3 KPI card, 2 grafik, 1 tabel, 1 filter** dengan tema *editorial ledger* kafe Malang, animasi pembuka pintu kayu kafe, dan latar cahaya pagi:

- **1 Filter Cabang:** strip tab horizontal (`Semua (5)`, `Dinoyo`, `Soekarno Hatta`, `Kayutangan`, `Sawojajar`, `Araya`) — baris tabel juga bisa diklik untuk memfilter.
- **3 KPI Utama:** Total Transaksi Unik (+ `tx/bln aktif` & `tx/bln/kursi`), Jam Tersibuk, dan Hari Tersibuk (+ hari paling sepi).
- **2 Grafik (Chart.js offline):**
  1. **Distribusi Transaksi per Jam (07:00–22:00)** dengan label angka di atas batang dan penanda garis `Rapat 10:00`.
  2. **Distribusi Transaksi per Hari (Senin–Minggu)** dengan *highlight* hari tersibuk dan hari paling sepi (`Selasa`).
- **1 Tabel:** Perbandingan operasional 5 cabang dengan **micro-bar** pada kolom **Tx / Bln Aktif** agar perbandingan adil terhadap cabang baru (**Araya** buka 6 Jun 2026).

## Validasi KPI Resmi

Angka dihitung dari `checkpoints/clean_data.csv` (4.154 baris item · 2.295 transaksi unik) dan dicocokkan dengan [`checkpoints/metrics.md`](checkpoints/metrics.md) sesuai definisi skill `kpi-validator`.

| KPI | Nilai Resmi (Jan–Nov 2026) |
|---|---:|
| Pendapatan | Rp 100.825.000 |
| Transaksi unik | 2.295 (4.154 baris item) |
| AOV | Rp 43.932 (2,12 item/tx) |
| Laba kotor / Margin | Rp 66.871.000 (66,3%) |
| Jam tersibuk (agregat) | 19:00 (241), 20:00 (224), 17:00 (178) |
| Hari tersibuk (agregat) | Sabtu (354), Senin (348), Minggu (346) |
| Hari tersepi (agregat) | Selasa (276) · Jam 22:00 hanya 7 tx |

### Perbandingan Cabang (Adil per Bulan Aktif)

| Cabang | Tipe (Kursi) | Bln Aktif | Total Tx | Tx / Bln Aktif | Tx / Bln / Kursi | Jam Tersibuk | Hari Tersibuk | Hari Tersepi |
|---|---|---:|---:|---:|---:|---|---|---|
| **Dinoyo** | Kampus (40) | 11 | 677 | **61,5** | 1,54 | 19:00 (71) | Senin (106) | Selasa (86) |
| **Soekarno Hatta** | Kampus (36) | 11 | 568 | **51,6** | 1,43 | 20:00 (78) | Senin (102) | Selasa (64) |
| **Kayutangan** | Wisata (30) | 11 | 467 | 42,5 | 1,42 | 19:00 (49) | Minggu (109) | **Selasa (37)** |
| **Araya** | Perumahan (28) | **6** | 254 | **42,3** | 1,51 | 10:00 (23) | Kamis (48) | — |
| **Sawojajar** | Perumahan (24) | 11 | 329 | 29,9 | 1,25 | 08:00 (44) | Minggu (64) | Selasa (35) |

## Usulan Keputusan (What → So What → Now What)

| Bagian | Isi |
|---|---|
| **What** | Di **Kayutangan**, hari **Selasa** paling sepi selama Jan–Nov 2026 (**37 tx**, hampir 3× lebih rendah dari Minggu **109 tx** dan Sabtu **93 tx**). Slot **09:00–12:00 hari Selasa** hanya **8 transaksi** (~0,7 tx/bln), dan jam **14:00** hanya **15 transaksi**. |
| **So What** | Secara agregat di 5 cabang, **Selasa juga hari tersepi (276 tx)** sementara puncak kunjungan ada di sore–malam (**19:00 = 241 tx**, **20:00 = 224 tx**, **17:00 = 178 tx**). Menggelar rapat pagi–siang di Selasa menjaga layanan *peak hour* tetap optimal. |
| **Now What** | Tetapkan **Rapat Rencana 2027 & Bonding Tim** di **Kopi Kawi Kayutangan** pada hari **Selasa pukul 10:00–12:00**, dilanjutkan **makan siang & bonding pukul 12:00–14:00**. Barista piket tetap melayani pelanggan, dan seluruh tim selesai sebelum *rush* sore **15:00**. |

### Slip Agenda Rapat 2027

- **09:45 – 10:00** · Persiapan ruang & kopi pembuka
- **10:00 – 12:00** · **Rapat Rencana 2027** — evaluasi 5 cabang & target
- **12:00 – 14:00** · **Makan Siang & Bonding Tim** — jam 14:00 hanya 15 tx
- **15:00 +** · Operasional penuh menghadapi shift sore–malam

## Catatan Cakupan & Keterbatasan Data

- Data mencakup **1 Januari – 30 November 2026** (**data Desember 2026 belum tersedia**).
- Data berupa **sampel kecil** untuk membaca pola antar jam, hari, dan cabang — bukan untuk menghitung jumlah staf absolut.
- Terdapat **25 transaksi tanpa catatan `jam`** (**8 di Kayutangan**) sehingga tidak masuk grafik per jam.
- **Hal di luar data yang perlu dikonfirmasi sebelum hari H:** kenyamanan ruang 30 kursi Kayutangan untuk seluruh tim dan pola kunjungan bulan Desember.
- Validasi angka dilakukan via PowerShell langsung pada `checkpoints/clean_data.csv` dan dicocokkan dengan `checkpoints/metrics.md` (Python tidak tersedia di PATH lokal saat pengerjaan).

## Struktur Folder Utama

| Path | Keterangan |
|---|---|
| `dashboard/dashboard-operasional.html` | Dashboard final persona **Operasional** (siap dibuka offline) |
| `checkpoints/clean_data.csv` | Data penjualan bersih Jan–Nov 2026 |
| `checkpoints/clean_data.js` | Versi JS dari `clean_data.csv` agar dashboard bebas CORS |
| `checkpoints/metrics.md` | Referensi KPI resmi Kopi Kawi |
| `studi-kasus.pdf` | Dokumen soal studi kasus *Rapat Rencana 2027 Kopi Kawi* |
| `vendor/chart.umd.min.js` | Chart.js 4.4.7 lokal (offline) |
| `.agents/skills/` | Skill `kpi-validator` & `dashboard-builder` |
