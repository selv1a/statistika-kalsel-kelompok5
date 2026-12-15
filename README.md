# Analisis Statistik Kemiskinan, IPM, Pengangguran, dan Ekonomi 13 Kabupaten/Kota Kalimantan Selatan (2010–2026)

Proyek poster **Statistika dan Probabilitas (TIF1501)**, Prodi Teknik Informatika, FTI Uniska MAB Banjarmasin.
**Kelompok 5, Kelas 5E TI REG BJM**

| No | Nama | NPM |
|---|---|---|
| 1 | Maria Aulia | 2410010491 |
| 2 | Nor Indah Sari | 2410010427 |
| 3 | Selvia Maharani | 2410010480 |
| 4 | Rahimah | 2410010062 |
| 5 | Marchella Diva Gantari | 2410010642 |
| 6 | Kanya Jelita Karen | 2410010637 |

[![Buka di Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/selv1a/statistika-kalsel-kelompok5/blob/main/Analisis_Statistik_Kalsel_Kelompok5.ipynb)

## Pertanyaan
Bagaimana kemiskinan di 13 kabupaten/kota Kalimantan Selatan berubah selama 2010–2026, di mana kantong kemiskinannya, dan apakah IPM yang naik berarti kemiskinan turun?

## Isi repositori
```
├─ Analisis_Statistik_Kalsel_Kelompok5.ipynb   Notebook analisis (Bagian A, B, C)
├─ data/
│  ├─ panel_kalsel_kabkota_2010_2026.csv        Dataset panel (221 baris x 16 kolom)
│  ├─ kamus_data_panel_kalsel.md                Kamus data + catatan kualitas data
│  └─ sumber_mentah/                            Tabel mentah BPS (CSV) tempat angka dikompilasi
└─ poster/
   └─ insight1..3_*.png                         Tiga visual insight untuk poster
```

## Cara menjalankan
1. Klik tombol **Buka di Colab** di atas (repositori harus publik).
2. Pilih **Runtime > Run all**. Data dibaca otomatis dari `data/` di repositori ini, tidak perlu mengunggah apa pun.

Menjalankan di komputer sendiri: *clone* repositori ini, lalu jalankan notebook dari folder utamanya. Kebutuhan: Python 3 dengan `pandas`, `numpy`, `scipy`, dan `matplotlib`.

## Data
Panel 13 kabupaten/kota x 17 tahun (2010–2026) dengan variabel: persentase penduduk miskin, IPM, tingkat pengangguran terbuka (Agustus), dan PDRB per kapita, ditambah pengelompokan wilayah (jenis wilayah, subwilayah, periode pandemi). Arti dan satuan tiap kolom ada di [`data/kamus_data_panel_kalsel.md`](data/kamus_data_panel_kalsel.md).

Catatan kualitas data yang penting:
- Sel kosong berarti data tidak tersedia dan **tidak diisi atau diinterpolasi** (IPM 2010–2013, TPT 2016, PDRB 2010–2011 dan 2026).
- IPM berganti metode pada 2021 (umur harapan hidup hasil Long Form SP2020), sehingga tidak sebanding lintas 2020/2021.
- PDRB per kapita 2012–2015 dihitung sendiri (PDRB ADHB dibagi penduduk proyeksi SP2020); 2024–2025 masih sementara.
- Setiap kabupaten/kota muncul 17 kali, sehingga pengamatan tidak sepenuhnya independen. Karena itu selang kepercayaan regresi memakai bootstrap klaster.

## Metode
Statistik deskriptif lengkap (A1–A8); selang kepercayaan (rata-rata dan proporsi), uji satu sampel, Welch t-test / Mann-Whitney, chi-square + Cramér's V, regresi linear sederhana, Welch ANOVA + Games-Howell, uji berpasangan, dan bootstrap (B1–B6); lalu tiga insight untuk poster (Bagian C).

## Ringkasan tiga insight
1. **Kemiskinan turun di hampir semua daerah.** Rata-rata turun dari 4,80% (2019) ke 3,90% (2025), turun 0,9 poin (CI 95%: 0,44–1,36; uji t berpasangan, p = 0,001). Turun di 11 dari 13 daerah, dan pada 2025 seluruh daerah masih di bawah angka nasional 8,47%. Kota Banjarmasin naik 0,3 poin.
2. **Kantong kemiskinan ada di Hulu Sungai (Banua Enam).** Rata-rata 2010–2026: 5,53% vs Banjarbakula 4,18%, selisih 1,35 poin yang menyempit dari 1,89 (2010) ke 0,59 (2025). Pada tingkat daerah buktinya lebih lemah (CI 95%: 0,18–2,53), dan Tapin hanya 3,75%.
3. **IPM naik dan kemiskinan turun, tetapi belum tentu sebab-akibat.** Tiap kenaikan 1 poin IPM berkaitan dengan kemiskinan 0,10 poin lebih rendah (R² = 0,17); setelah tren waktu dihilangkan, hubungan antar-daerah tidak lagi terbukti.

## Keterbatasan
Data observasional (tidak menunjukkan sebab-akibat), hanya 13 daerah, rata-rata daerah tidak dibobot jumlah penduduk, dan angka 2026 perlu dicek ulang terhadap rilis resmi BPS.

## Sumber dan lisensi
- **Sumber:** Badan Pusat Statistik (BPS) Provinsi Kalimantan Selatan, <https://kalsel.bps.go.id>: tabel statistik/query builder dan buku *Provinsi Kalimantan Selatan Dalam Angka* edisi 2016, 2017, 2018, 2019, 2021, 2023, 2025, 2026. Nilai acuan nasional: BPS, [*Persentase Penduduk Miskin Maret 2025 turun menjadi 8,47 persen*](https://www.bps.go.id/id/pressrelease/2025/07/25/2518/persentase-penduduk-miskin-maret-2025) (25 Juli 2025).
- **Ketentuan penggunaan:** menurut [Ketentuan Penggunaan BPS](https://www.bps.go.id/id/term-of-use), materi di situs BPS, termasuk data statistik, publikasi, dan bagan, tunduk pada hak cipta yang dipegang Pemerintah Indonesia/BPS. Kami tidak menemukan lisensi Creative Commons yang eksplisit untuk tabel-tabel ini. Data dipakai hanya untuk tugas akademik non-komersial dengan mencantumkan BPS sebagai sumber, tanpa menyiratkan bahwa BPS mendukung analisis ini. Tabel gabungan (CSV) adalah kompilasi dan hitungan ulang kelompok kami, bukan produk resmi BPS.
- **Buku BPS (PDF) tidak diunggah** ke repositori ini karena ukurannya besar (sekitar 108 MB). Buku yang dipakai: *Province in Figures* 2016, 2021, 2023, 2025 dan *Provinsi Kalimantan Selatan Dalam Angka* 2017, 2018, 2019, 2026; semuanya dapat diunduh dari situs BPS Kalsel.
