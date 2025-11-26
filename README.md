# Estimasi Interval Kepercayaan Waktu Tunggu Lift GKU 1 ITERA Menggunakan Metode Bootstrap

[![R](https://img.shields.io/badge/R-276DC3?style=flat&logo=r&logoColor=white)](https://www.r-project.org/)
[![RMarkdown](https://img.shields.io/badge/RMarkdown-75AADB?style=flat&logo=markdown&logoColor=white)](https://rmarkdown.rstudio.com/)

**Quick Access:** 📹 [Video Presentasi](https://drive.google.com/file/d/1kyf1IXeOCkpdk5U8mBev7XJycWZO6VaV/view?usp=sharing) • 📄 [Laporan PDF](Laporan_7_RA.pdf) • 🎨 [Poster](Poster_7_RA.pdf)

Tugas Besar Komputasi Statistik - Program Studi Sains Data, Institut Teknologi Sumatera

---

## Anggota Kelompok 7

| NIM       | Nama                        |
|-----------|----------------------------|
| 123450044 | Fairuz Ary Syifa           |
| 123450063 | Arya Muda Siregar          |
| 123450093 | Syahrialdi Rachim Akbar    |

---

## Struktur Repository

```
Komstat/
│
├── Code_7_RA.Rmd              # Kode utama implementasi Bootstrap (R Markdown)
├── Laporan_7_RA.pdf           # Laporan lengkap format akademik (5 BAB)
├── Link_Video_7_RA.txt        # Link Google Drive video presentasi
├── PPT_7_RA.pdf               # Presentasi poster proyek
├── Poster_7_RA.pdf            # Poster presentasi (PDF)
├── gambar/
│   ├── Dist_Bootstrap.png     # Visualisasi distribusi sampling Bootstrap
│   └── Poster_7_RA.png        # Poster presentasi (PNG)
└── README.md                  # Dokumentasi proyek 
```

---

## Metodologi

### 1. Pembangkitan Data Simulasi
Data waktu tunggu lift dibangkitkan menggunakan **distribusi Gamma** dengan parameter:
- **Shape (α)**: 2.5
- **Scale (β)**: 1.2
- **Ukuran Sampel (n)**: 40 observasi
- **Rata-rata Teoritis**: ~3 menit

Distribusi Gamma dipilih karena sesuai dengan karakteristik waktu tunggu yang tidak dapat bernilai negatif (t ≥ 0) dan memiliki kemencengan positif (right-skewed).

### 2. Metode Bootstrap
Bootstrap adalah teknik resampling non-parametrik yang diperkenalkan oleh Bradley Efron (1979). Prinsip kerja:
- Melakukan pengambilan sampel ulang dengan pengembalian (with replacement)
- Mengulang proses sebanyak **B = 10.000 iterasi**
- Menghitung statistik (rata-rata) pada setiap sampel bootstrap
- Membangun distribusi sampling empiris tanpa asumsi normalitas

### 3. Estimasi Interval Kepercayaan
Interval Kepercayaan 95% dihitung menggunakan **Metode Persentil**:
- Batas Bawah: Persentil ke-2.5%
- Batas Atas: Persentil ke-97.5%

---

## Cara Menjalankan Kode

### Prerequisites
Pastikan R dan package berikut telah terinstal:

```r
install.packages("ggplot2")
install.packages("knitr")
install.packages("rmarkdown")
```

### Eksekusi
1. Buka file `Code_7_RA.Rmd` di RStudio
2. Jalankan semua chunk kode secara berurutan, atau gunakan:
   ```r
   rmarkdown::render("Code_7_RA.Rmd")
   ```
3. Output berupa HTML dan plot PNG akan tersimpan otomatis

---

## Hasil Utama

### Estimasi Statistik

| Metrik                          | Nilai          |
|---------------------------------|----------------|
| Rata-rata Waktu Tunggu Estimasi | 2.95 menit     |
| Confidence Interval 95%         | [2.38 - 3.53]  |
| Jumlah Iterasi Bootstrap (B)    | 10.000         |
| Standard Error                  | Kecil (presisi tinggi) |

### Visualisasi Distribusi Sampling

![Distribusi Bootstrap](gambar/Dist_Bootstrap.png)

**Interpretasi:**
- Histogram biru menunjukkan distribusi 10.000 rata-rata sampel bootstrap
- Garis merah putus-putus menandai batas Confidence Interval 95%
- Garis hitam solid menunjukkan rata-rata estimasi (2.95 menit)
- Distribusi membentuk kurva bell-shaped sesuai Central Limit Theorem

### Poster Presentasi

![Poster Proyek](gambar/Poster_7_RA.png)

---

## Kesimpulan

1. **Keberhasilan Implementasi**: Metode Bootstrap berhasil diimplementasikan menggunakan algoritma iteratif dalam R untuk data yang mengikuti distribusi Gamma tanpa asumsi normalitas.

2. **Estimasi Kuantitatif**: Rata-rata waktu tunggu lift pada jam sibuk diestimasi berada pada rentang 2.38 hingga 3.53 menit dengan tingkat kepercayaan 95%.

3. **Evaluasi Efisiensi**: Waktu tunggu tersebut melampaui standar Level of Service (LOS) ideal untuk lift gedung perkuliahan (< 1 menit), mengindikasikan ketidakefisienan sistem saat ini.

---

## Rekomendasi Optimasi

### 1. Kebijakan Zonasi Prioritas
Lift diprioritaskan untuk lantai 3 ke atas pada jam sibuk. Mahasiswa menuju lantai 1-2 diwajibkan menggunakan tangga untuk mengurangi inefficient stops.

### 2. Manajemen Jadwal Perkuliahan
Tidak menempatkan kelas besar (>50 mahasiswa) di lantai tertinggi pada jam pagi (07.00-08.00) untuk mencegah bottleneck.

### 3. Dorongan Perilaku
Memasang visualisasi perbandingan waktu ("Menunggu Lift = 3 menit, Naik Tangga Lt.3 = 1.5 menit") untuk mendorong pemecahan antrean secara sukarela.

---

## Saran Pengembangan

### Akademis
- Membandingkan performa Bootstrap dengan metode resampling lain (Jackknife, Bayesian)
- Menggunakan data real-time dari sensor IoT atau CCTV
- Menambahkan analisis multivariat (lantai tujuan, jumlah orang dalam antrean)

### Praktis
- Implementasi sistem prioritas lantai secara operasional
- Evaluasi dampak kebijakan menggunakan data post-implementation

---

## Referensi

1. Efron, B., & Tibshirani, R. J. (1993). *An Introduction to the Bootstrap*. Chapman & Hall.
2. Montgomery, D. C., & Runger, G. C. (2014). *Applied Statistics and Probability for Engineers* (6th ed.). Wiley.
3. Wickham, H. (2016). *ggplot2: Elegant Graphics for Data Analysis*. Springer-Verlag.
4. Gross, D., Shortle, J. F., Thompson, J. M., & Harris, C. M. (2008). *Fundamentals of Queueing Theory* (4th ed.). Wiley.
5. Rizzo, M. L. (2019). *Statistical Computing with R* (2nd ed.). CRC Press.

