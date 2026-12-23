# CineScope — Box Office 2026

Dashboard interaktif film rilisan 2026 dengan pendapatan bioskop global terbesar.

## Menjalankan

Buka `index.html` langsung di browser modern, atau jalankan server lokal:

```bash
python3 -m http.server 8000
```

Buka http://localhost:8000/. Tidak membutuhkan Node.js, API key, database, atau dependensi eksternal.

Untuk Vercel, import repository ini sebagai proyek **Other**, dengan root directory repository dan tanpa build command. File `index.html` adalah halaman utama.

## Fitur

- Statistik dinamis untuk Top 10, Top 20, atau Top 30.
- Perbandingan pendapatan 10 film terbesar dan kontribusi 3 film terbesar.
- Tabel dengan pencarian, filter pendapatan, pengurutan, dan pagination.
- Detail film dan ekspor CSV dari hasil filter (seluruh halaman).
- Tata letak responsif, dukungan keyboard, dan reduced motion.

## Sumber data

[The Numbers — 2026 Top-Grossing Movies Worldwide](https://www.the-numbers.com/box-office-records/worldwide/all-movies/cumulative/released-in-2026), snapshot diakses 23 Desember 2026.

Dataset statis mencakup 30 film teratas. Pendapatan adalah box office global kumulatif film yang dirilis tahun 2026 dalam USD nominal; bukan jumlah tiket, laba bersih, atau seluruh pendapatan pasar film selama tahun kalender. Nilainya sementara dan perlu diperbarui manual saat laporan baru tersedia. Ringkasan dan persentase dihitung terhadap cakupan yang dipilih.

Untuk memperbarui data, edit array `MOVIES` di `index.html` dalam urutan pendapatan terbesar ke terkecil, kemudian perbarui tanggal snapshot di tampilan dan ekspor CSV.
