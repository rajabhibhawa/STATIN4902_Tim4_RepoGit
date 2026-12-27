# Analisis Hubungan Tingkat Pendidikan Terhadap Kategori Pendapatan Per Tahun

Proyek **Tugas Besar Mata Kuliah Statistika Industri (BBK2GAB3)** — Program Studi S1 Sistem Informasi, Fakultas Rekayasa Industri, Universitas Telkom (2026).

Repositori ini berisi analisis statistika deskriptif dan inferensial terhadap dataset **Adult Census Income** untuk mengkaji hubungan tingkat pendidikan, jam kerja, dan usia terhadap kategori pendapatan tahunan individu.

---

## Anggota Kelompok (Kelompok 4 — SI4902)

| No | Nama | NIM | Kelas |
| :-: | :--- | :--- | :-: |
| 1 | Raja Abhibhawa Putra | 102022500251 | SI4902 |
| 2 | Nirwan Trenggana | 102022500096 | SI4902 |
| 3 | Mas Wildan Athallah | 102022500301 | SI4902 |
| 4 | Naufal Fadhil Hafiyyan | 102022500118 | SI4902 |

---

## Dataset

- **Nama:** Adult Census Income (U.S. Census 1994, Becker & Kohavi, 1996)
- **Sumber Asli:** [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/2/adult) (`DOI: 10.24432/C5XW20`)
- **Sumber Unduhan:** [Kaggle — Adult Census Income](https://www.kaggle.com/datasets/uciml/adult-census-income/data)
- **Data Bersih:** 32.537 observasi × 14 variabel (setelah imputasi modus nilai `'?'`, standardisasi label, hapus 24 duplikat, dan hapus kolom `fnlwgt`)
- **Data Sampel:** 396 responden (Rumus Slovin $e = 5\%$, *Proportionate Stratified Random Sampling* berdasarkan `income`, `random_state = 42`)

---

## Ringkasan Metode & Hasil Utama ($\alpha = 0{,}05$, $n = 396$)

| Pengujian | Variabel | Hasil Utama | Kesimpulan |
| :--- | :--- | :--- | :--- |
| **Uji Normalitas** (Shapiro-Wilk & D'Agostino-Pearson) | 5 variabel numerik | Seluruh $p < 0{,}05$ | Tidak normal; dilanjutkan dengan justifikasi CLT ($n = 396$) |
| **Uji-$t$ Satu Sampel** | `education.num` vs $\mu_0 = 9$ | $\bar{x} = 10{,}29$, $p < 0{,}001$ | **Tolak $H_0$** — rata-rata skor pendidikan di atas setara SMA |
| **Uji-$Z$ Satu Proporsi** | Pekerja penuh waktu ($\ge 40$ jam) vs $p_0 = 0{,}50$ | $\hat{p} = 79{,}55\%$, $Z = 11{,}76$, CI 95%: $[75{,}57\%;\; 83{,}52\%]$, $p < 0{,}001$ | **Tolak $H_0$** — proporsi pekerja penuh waktu di atas 50% |
| **Uji *Chi-Square* Independensi** | `edu_level` vs `income` | $\chi^2 = 56{,}77$, $p < 0{,}001$, *Cramér's V* $= 0{,}379$ | **Tolak $H_0$** — asosiasi signifikan berkekuatan sedang |
| ***One-Way ANOVA*** (+ Levene & Tukey HSD) | `hours.per.week` antar `edu_level` | $F = 5{,}153$, $p = 0{,}0062$, $\eta^2 = 2{,}6\%$ | **Tolak $H_0$** — rata-rata jam kerja berbeda signifikan (efek kecil) |
| **Regresi Linear Sederhana 1 & Korelasi** | `education.num` $\rightarrow$ `hours.per.week` | $\hat{y} = 34{,}49 + 0{,}65x$, $r = 0{,}131$, $R^2 = 0{,}017$, $p = 0{,}0092$ | **Tolak $H_0$** — positif signifikan, sangat lemah |
| **Regresi Linear Sederhana 2 & Korelasi** | `age` $\rightarrow$ `hours.per.week` | $\hat{y} = 35{,}29 + 0{,}16x$, $r = 0{,}157$, $R^2 = 0{,}025$, $p = 0{,}0017$ | **Tolak $H_0$** — positif signifikan, sangat lemah |

---

## Struktur Berkas

```text
├── STATIN4902_Tim4_Laporan.pdf        # Makalah laporan akhir
├── STATIN4902_Tim4_Syntax.ipynb       # Notebook kode analisis (Python)
├── STATIN4902_Tim4_DatasetClean.csv   # Dataset bersih (32.537 baris × 14 kolom)
├── STATIN4902_Tim4_DatasetSampel.csv  # Data sampel Slovin (396 baris × 14 kolom)
└── README.md
```

---

## Cara Menjalankan

1. Buka `STATIN4902_Tim4_Syntax.ipynb` menggunakan **Google Colab** atau **Jupyter Notebook**.
2. Pastikan file dataset mentah `adult.csv` berada pada direktori yang sama dengan notebook.
3. Instal pustaka yang dibutuhkan jika menjalankan secara lokal:
   ```bash
   pip install pandas numpy scipy scikit-learn matplotlib seaborn
   ```
4. Jalankan seluruh sel secara berurutan (**Restart & Run All**).
