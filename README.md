# PEMETAAN RISIKO MALARIA MENGGUNAKAN RAW RATE DAN EMPIRICAL BAYES SMOOTHING DI PROVINSI JAWA BARAT TAHUN 2025

## 1. Deskripsi Proyek

Proyek ini merupakan bagian dari tugas mata kuliah Epidemiologi Spasial yang membahas pemetaan risiko malaria di Provinsi Jawa Barat menggunakan metode Raw Rate dan Empirical Bayes Smoothing.

Penelitian berfokus pada analisis angka kejadian malaria di 27 kabupaten/kota di Provinsi Jawa Barat tahun 2025. Analisis dilakukan dengan membandingkan hasil Raw Rate, Empirical Bayes Global, dan Empirical Bayes Lokal untuk memperoleh estimasi angka kejadian malaria yang lebih stabil.

Selain itu, dilakukan analisis autokorelasi spasial menggunakan Moran's I Global dan Local Indicators of Spatial Association (LISA) untuk mengidentifikasi pola hubungan spasial antarwilayah.

Analisis tambahan untuk periode 2021–2025 juga dilakukan untuk melihat perkembangan dan perbandingan angka kejadian malaria antarperiode.

## 2. Identitas Kelompok

**Kelompok 8**

1. Salsabila Najwa Effianti (140610240032)
2. Reza Monika (140610240039)

## 3. Tujuan Penelitian

Tujuan dari proyek ini adalah:

1. Menghitung angka kejadian malaria menggunakan Raw Rate per 100.000 penduduk.
2. Mengestimasi angka kejadian malaria menggunakan Empirical Bayes Global dan Empirical Bayes Lokal.
3. Membandingkan hasil estimasi Raw Rate, EB Global, dan EB Lokal berdasarkan nilai estimasi, korelasi, serta perubahan peringkat wilayah.
4. Mengidentifikasi sepuluh kabupaten/kota dengan estimasi EB Lokal tertinggi.
5. Menganalisis autokorelasi spasial menggunakan Moran's I Global dan LISA.
6. Melakukan analisis sensitivitas parameter prior untuk mengevaluasi kestabilan hasil estimasi Empirical Bayes.

## 4. Data Penelitian

Penelitian menggunakan data sekunder yang terdiri atas:

- Jumlah kasus malaria berdasarkan kabupaten/kota.
- Jumlah penduduk berdasarkan kabupaten/kota.
- Batas administrasi wilayah kabupaten/kota di Provinsi Jawa Barat dalam format shapefile.

**Sumber data:**

- Dinas Kesehatan Provinsi Jawa Barat melalui Open Data Jabar.
- Badan Pusat Statistik (BPS).
- Data batas administrasi wilayah dalam format shapefile.

Unit analisis penelitian utama terdiri atas 27 kabupaten/kota di Provinsi Jawa Barat tahun 2025.

## 5. Metode Analisis

Metode analisis yang digunakan meliputi:

**1. Raw Rate**

Menghitung angka kejadian malaria berdasarkan jumlah kasus dibandingkan dengan jumlah penduduk, kemudian dikalikan 100.000.

**2. Empirical Bayes Global**

Melakukan estimasi dengan memanfaatkan informasi dari keseluruhan wilayah untuk mengurangi variasi angka kejadian yang ekstrem.

**3. Empirical Bayes Lokal**

Melakukan estimasi dengan memanfaatkan informasi wilayah itu sendiri dan wilayah tetangga berdasarkan Queen Contiguity.

**4. Queen Contiguity**

Membentuk matriks ketetanggaan spasial berdasarkan persinggungan sisi maupun titik antarwilayah.

**5. Moran's I Global**

Mengidentifikasi ada atau tidaknya autokorelasi spasial secara keseluruhan.

**6. LISA**

Mengidentifikasi pola hubungan spasial pada masing-masing kabupaten/kota.

**7. Sensitivity Analysis**

Mengevaluasi kestabilan hasil estimasi terhadap perubahan kombinasi parameter prior.

## 6. Ringkasan Hasil Penelitian

Berdasarkan hasil analisis tahun 2025, diperoleh beberapa temuan utama:

- Jumlah kasus malaria tercatat sebanyak 786 kasus.
- Jumlah penduduk mencapai 50.759.000 jiwa.
- Raw Rate agregat Provinsi Jawa Barat sebesar 1,5485 kasus per 100.000 penduduk.
- Median shrinkage EB Global sebesar 1,77%.
- Median shrinkage EB Lokal sebesar 4,43%.
- Kota Cimahi memiliki estimasi EB Lokal tertinggi sebesar 13,5284 kasus per 100.000 penduduk.
- Hasil Moran's I Global dan LISA menunjukkan tidak terdapat autokorelasi spasial yang signifikan pada taraf signifikansi 5%.

Hasil penelitian menunjukkan bahwa Empirical Bayes Smoothing dapat digunakan untuk menyesuaikan estimasi angka kejadian malaria dengan mempertimbangkan informasi keseluruhan wilayah maupun informasi wilayah sekitar.

## 7. Struktur Repository

Repository ini memuat beberapa file utama sebagai berikut:

| File | Keterangan |
|---|---|
| Paper final PDF | Laporan akhir penelitian |
| PPTX | Presentasi hasil penelitian |
| Dataset Excel | Data malaria Jawa Barat 2021–2025 |
| Data Dictionary.xlsx | Penjelasan variabel dalam dataset |
| JABAR SHP.zip | Data batas administrasi wilayah |
| Syntax Lengkap_Kelompok8.R | Syntax analisis R periode 2021–2025 |
| Rmd_Epidemiologi Spasial_Kelompok8.Rmd | File sumber laporan R Markdown |
| Rmd_Epidemiologi Spasial_Kelompok8.html | Hasil render laporan R Markdown |
| Dashboard HTML | Dashboard interaktif hasil analisis |
 
## 8. Software dan Packages

Analisis dilakukan menggunakan bahasa pemrograman R dengan bantuan beberapa package, yaitu:

- sf
- spdep
- readxl
- dplyr
- ggplot2
- patchwork
- writexl
- tidyr
- stringr

Package tersebut digunakan untuk pengolahan data, analisis statistik spasial, perhitungan Empirical Bayes, dan visualisasi hasil penelitian.

## 9. Cara Menjalankan Analisis

Untuk menjalankan analisis secara mandiri, langkah-langkah yang dapat dilakukan adalah:

1. Menginstal R dan RStudio.
2. Mengunduh repository ini ke komputer.
3. Menyiapkan dataset Excel dan shapefile yang tersedia dalam repository.
4. Membuka file syntax R menggunakan RStudio.
5. Memastikan seluruh package yang dibutuhkan telah terinstal.
6. Menjalankan syntax secara berurutan.
7. Memeriksa hasil perhitungan, tabel, grafik, dan peta yang dihasilkan.

File syntax utama yang digunakan adalah `Syntax Lengkap_Kelompok8.R`, yang mencakup analisis periode 2021–2025.

## 10. Output Penelitian

Output dari proyek ini meliputi:

- Paper atau laporan akhir penelitian.
- Dataset analitik dan data dictionary.
- Syntax analisis menggunakan R.
- Laporan analisis dalam format R Markdown.
- Dashboard interaktif berbasis HTML.
- Presentasi hasil penelitian dalam format PowerPoint.

## 11. Penutup

Repository ini disusun sebagai dokumentasi proyek Epidemiologi Spasial Kelompok 8 mengenai pemetaan risiko malaria di Provinsi Jawa Barat.

Seluruh file yang tersedia diharapkan dapat mendukung proses pemeriksaan, penelusuran, serta reproduksi analisis yang telah dilakukan.

**Kelompok 8 – Epidemiologi Spasial**
