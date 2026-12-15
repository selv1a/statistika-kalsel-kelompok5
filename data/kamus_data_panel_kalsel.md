# Kamus Data: Panel 13 Kabupaten/Kota Kalimantan Selatan, 2010–2026

File data: `panel_kalsel_kabkota_2010_2026.csv` (UTF-8 dengan BOM, pemisah koma, sel kosong = data tidak tersedia). Bila dibaca di Python dan nama kolom pertama tampak aneh, pakai `pd.read_csv(..., encoding="utf-8-sig")`.

- Unit pengamatan: satu kabupaten/kota pada satu tahun
- Jumlah baris: 221 (13 kab/kota × 17 tahun)
- Sumber utama: Badan Pusat Statistik (BPS) Provinsi Kalimantan Selatan, https://kalsel.bps.go.id (tabel statistik/query builder dan buku *Provinsi Kalimantan Selatan Dalam Angka* edisi 2016, 2017, 2018, 2019, 2021, 2023, 2025, 2026)

## Variabel

| Kolom | Arti | Satuan | Tipe | Kosong |
|---|---|---|---|---|
| kabupaten_kota | Nama kabupaten/kota (13 wilayah) | – | Nominal | 0 |
| tahun | Tahun data | tahun | Interval | 0 |
| jenis_wilayah | Kabupaten (11 daerah) atau Kota (2 daerah: Kota Banjarmasin, Kota Banjarbaru). Catatan: Kotabaru adalah kabupaten | – | Nominal | 0 |
| subwilayah | Pengelompokan peneliti: Banjarbakula (Tanah Laut, Banjar, Barito Kuala, Banjarmasin, Banjarbaru), Hulu Sungai/Banua Enam (Tapin, HSS, HST, HSU, Balangan, Tabalong), Pesisir Tenggara (Tanah Bumbu, Kotabaru) | – | Nominal | 0 |
| periode | Pra-pandemi (2010–2019), Pandemi (2020–2021), Pasca-pandemi (2022–2026) | – | Ordinal | 0 |
| persen_miskin | Persentase penduduk miskin (P0), Susenas Maret | persen | Rasio | 0 |
| ipm | Indeks Pembangunan Manusia (metode baru) | indeks 0–100 | Interval | 52 (2010–2013) |
| kategori_ipm | Kategori BPS: Rendah <60, Sedang 60–<70, Tinggi 70–<80, Sangat tinggi ≥80. Pada data ini hanya muncul Sedang (70), Tinggi (90), dan Sangat tinggi (9) | – | Ordinal | 52 |
| metode_ipm | UHH SP2010 (2014–2020) atau UHH LF SP2020 (2021–2026) | – | Nominal | 52 |
| tpt_agustus | Tingkat Pengangguran Terbuka, Sakernas Agustus | persen | Rasio | 13 (2016) |
| pdrb_per_kapita_ribu_rp | PDRB per kapita atas dasar harga berlaku | ribu rupiah | Rasio | 39 (2010–2011, 2026) |
| status_pdrb | BPS / dihitung sendiri (2012–2015) / sementara (2024–2025) | – | Nominal | 39 |
| sumber_miskin, sumber_ipm, sumber_tpt, sumber_pdrb | Asal tiap angka (file query builder atau edisi buku) | – | Nominal | sesuai kolom nilainya |

## Kolom turunan (dibuat di notebook, tidak ada di CSV)

| Kolom | Rumus | Kegunaan |
|---|---|---|
| pdrb_per_kapita_juta_rp | pdrb_per_kapita_ribu_rp ÷ 1000 | Satuan lebih mudah dibaca di grafik |
| kategori_ipm_2 | "Tinggi ke atas" bila ipm ≥ 70, selain itu "Sedang" | Menggabungkan "Tinggi" dan "Sangat tinggi" agar syarat chi-square (frekuensi harapan ≥ 5) terpenuhi di B4 |

## Catatan kualitas data (bahan bagian A2)

1. **Data kosong.** IPM 2010–2013 tidak tersedia dalam metode baru. TPT kab/kota 2016 tidak diestimasi BPS (hanya level provinsi). PDRB per kapita 2010–2011 tidak ditemukan, dan 2026 belum terbit. Sel kosong tidak diisi atau diinterpolasi.
2. **Perubahan metode IPM.** Mulai 2021 BPS memakai Umur Harapan Hidup hasil Long Form SP2020. Pada 2021, nilai metode baru lebih tinggi 1,15–3,51 poin dibanding metode lama (contoh Tanah Laut: 71,86 dibanding 69,87). Jangan membandingkan IPM lintas 2020/2021 tanpa mengendalikan kolom `metode_ipm`.
3. **PDRB per kapita 2012–2015 dihitung sendiri**: PDRB ADHB kab/kota (juta rupiah) ÷ jumlah penduduk proyeksi SP2020 (ribu jiwa). Rumus yang sama mereproduksi angka resmi BPS 2016 dengan selisih maksimum 0,002%. Catatan: buku 2016 dan 2019 menulis satuan "miliar rupiah", padahal nilainya juta rupiah.
4. **Revisi PDRB antar edisi.** Angka tahun yang sama bisa berbeda antar edisi (sampai sekitar 3%). Untuk tahun yang tumpang tindih dipakai edisi terbaru: 2021–2025 dari buku 2026, 2020 dari buku 2025, 2018–2019 dari buku 2023, 2016–2017 dari buku 2021.
5. **PDRB 2024 dan 2025 bersifat sementara** (ditandai di `status_pdrb`).
6. **TPT hanya Agustus**, sebab kolom Februari/Mei/November kab/kota hampir seluruhnya kosong. TPT kab/kota 2010–2015 sangat fluktuatif (contoh Tapin 5,24 → 1,79 → 5,14 pada 2013–2015), kemungkinan akibat ukuran sampel Sakernas yang kecil. Cocok dibahas di bagian outlier.
7. **Loncatan PDRB per kapita 2021 → 2022** di Tabalong, Tanah Bumbu, dan Balangan (naik 37–58%) bersumber dari data resmi BPS, bukan kesalahan input (kemungkinan terkait lonjakan nilai tambah pertambangan). Perlu dijelaskan sebagai outlier, bukan dibuang.
8. **Independensi.** Setiap kab/kota muncul 17 kali sehingga pengamatan tidak sepenuhnya independen. Tuliskan sebagai keterbatasan di bagian B.

## Jumlah pengamatan per pasangan variabel

| Pasangan | n |
|---|---|
| persen_miskin ~ tpt_agustus | 208 |
| persen_miskin ~ pdrb_per_kapita | 182 |
| persen_miskin ~ ipm | 169 |
| ipm ~ pdrb_per_kapita (2014–2025) | 156 |

## Daftar file sumber yang dipakai

- Persentase miskin: Query Builder 13.09.56 (2010–2018), Query Builder 13.09.10 (2025–2026), buku Dalam Angka 2021 (2019–2020), 2023 (2021–2022), 2025 (2023–2024)
- IPM: Query Builder 12.58.31 (2025–2026), buku 2016 (2014), buku 2021 (2015–2020), buku 2025 (2021–2024)
- TPT Agustus: Query Builder 13.11.30 (2010–2015, 2017, 2025, 2026), buku 2021 (2018–2020), 2023 (2021–2022), 2025 (2023–2024)
- PDRB per kapita: buku 2021, 2023, 2025, 2026 (angka resmi); buku 2016, 2017, 2018, 2019 (PDRB total 2012–2015)
- Jumlah penduduk 2012–2015: Proyeksi SP2020 Jumlah Penduduk Menurut Kelompok Umur dan Kabupaten/Kota (baris Total)

## Sitasi dan ketentuan penggunaan

- Sitasi yang disarankan: Badan Pusat Statistik Provinsi Kalimantan Selatan. *Persentase Penduduk Miskin, IPM, Tingkat Pengangguran Terbuka, dan PDRB per Kapita Menurut Kabupaten/Kota, 2010–2026* (kompilasi penulis dari tabel statistik dan buku *Provinsi Kalimantan Selatan Dalam Angka*). https://kalsel.bps.go.id.
- Dataset ini adalah **kompilasi dan penghitungan ulang oleh penyusun** dari data BPS (misalnya PDRB per kapita 2012–2015), bukan salinan satu tabel resmi. Cantumkan BPS sebagai sumber data dan periksa ketentuan penggunaan data di situs BPS sebelum dipublikasikan.
- Angka pembanding nasional di B2 (kemiskinan Maret 2025 = 8,47%) bersumber dari BPS, *Persentase Penduduk Miskin Maret 2025* (rilis 25 Juli 2025), https://www.bps.go.id/id/pressrelease/2025/07/25/2518/persentase-penduduk-miskin-maret-2025-turun-menjadi-8-47-persen-.html.
