# Dashboard Produksi Asuransi – Power BI

Dashboard interaktif untuk memantau produksi polis, cancellation, dan endorsement per bulan, per marketing officer (MO), dan per cabang.

![Dashboard](dashboard.png)

## Tools
- Power BI Desktop
- Power Query (data cleaning)
- DAX (measure)

## Data
Data transaksi polis periode Juli–Desember 2026. Nama MO dan cabang sudah disamarkan (MO 01–MO 12, Cabang A–K).

Kolom utama: tanggal transaksi, nomor polis, kode dan nama MO, cabang, status polis, tipe transaksi (NEW / CANCELLATION / ENDORSEMENT), produksi, GWP, discount, deferred, regional.

## Proses
1. **Data cleaning (Power Query)**
   - Mengatur tipe data dengan locale Indonesia (desimal koma, tanggal dd/mm/yyyy)
   - Menghapus spasi berlebih pada nama cabang
   - Mengganti nilai kosong dengan 0
   - Menyamarkan nama MO dan cabang
2. **Data modeling**
   - Membuat tabel Kalender dan menghubungkannya ke tabel transaksi (relasi one-to-many)
3. **DAX measures**
   - `Produksi New`, `Produksi Cancel`, `Produksi Endorsement`, `Net Produksi`
   - `Cancellation Rate = DIVIDE([Produksi Cancel], [Produksi New])`
4. **Visualisasi**
   - KPI card untuk angka utama
   - Grafik tren bulanan produksi new vs cancel
   - Tabel per MO dengan conditional formatting pada cancellation rate
   - Slicer untuk filter cabang dan bulan

## Insight utama
- Cancellation rate keseluruhan mencapai sekitar 87%, dengan lonjakan cancel terbesar di
