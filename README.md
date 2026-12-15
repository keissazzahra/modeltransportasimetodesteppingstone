# Optimasi Biaya Pengiriman Kelapa — Transportation Problem (NWC & Stepping Stone)

### Repositori ini disusun untuk memenuhi tugas Ujian Akhir Semester (UAS) mata kuliah Teknik Optimasi, berupa kajian dan implementasi pemodelan Transportation Problem untuk mengoptimalkan biaya distribusi buah kelapa grosir di wilayah Bandung Raya (3 gudang asal: Karapitan, Ciganitri, dan Cikoneng; 3 pasar tujuan: Pasar Cijerah, Pasar Buah Batu, dan Pasar Baleendah; total pasokan dan permintaan seimbang 6.000 butir) berdasarkan artikel Septiana dkk. (JRSI, 2020).

Anggota Kelompok
1. Ananda Keissa Az Zahra (24031554051)
2. Laili Nurrohmatul Fadhila Zulfa (24031554093)
3. Eka Putri Maharani (24031554121)

Ringkasan Hasil
- Biaya konvensional: Rp180.000
- Solusi awal (North West Corner): Rp167.500
- Solusi optimal (Stepping Stone & verifikasi LP): Rp147.500 (hemat Rp20.000 dari NWC atau Rp32.500 dari biaya konvensional)

Isi Repositori
- Laporan Kajian: Formulasi model matematis, alur penyelesaian NWC dan Stepping Stone, analisis hasil, serta review keterbatasan model (termasuk catatan degenerasi solusi optimal).
- Implementasi Python: Perhitungan solusi awal (north_west_corner()), evaluasi indeks perbaikan (improvement_indices()), serta verifikasi model Linear Programming menggunakan NumPy, pandas, PuLP, dan SciPy.
