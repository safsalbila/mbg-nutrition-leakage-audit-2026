# Audit Kualitas Data & Analisis *Nutritional Leakage*
### Dataset MBG 2026

Repositori ini berisi alur kerja audit kualitas data, deteksi *data leakage*, serta analisis deskriptif dan sensitivitas *nutritional leakage* pada dataset `indonesia_mbg_nationwide_enriched_2026.csv`, yang terdiri atas **13.000 baris dan 26 kolom**.

> **Catatan penting**
>
> Seluruh temuan dalam repositori ini hanya berlaku sebagai ringkasan karakteristik internal dataset dan validasi alur kerja (*workflow validation*). Terdapat indikasi bahwa data bersifat sintetis atau telah mengalami pengayaan secara algoritmik. Oleh karena itu, hasil analisis tidak dapat langsung dianggap sebagai representasi kondisi aktual program Makan Bergizi Gratis (MBG) secara nasional.

---

## Ringkasan Temuan Utama

### 1. Kualitas dan Struktur Data

- **Kelengkapan teknis:** Dataset tidak memiliki nilai hilang (*missing values* = 0) maupun baris duplikat. Seluruh 13.000 ID distribusi bersifat unik dan mencakup 38 provinsi.
- **Rentang nilai:** Seluruh variabel numerik berada dalam rentang yang teramati secara logis. Nilai biaya dan indikator gizi bernilai positif.
- **Catatan konseptual:** Variabel `student_attendance_rate_pct` terisi penuh pada kelompok penerima non-siswa, seperti *Balita & Ibu Hamil Posyandu* (rata-rata 93,46%) dan *Santri Pondok Pesantren* (93,43%). Secara konseptual, variabel ini lebih tepat ditafsirkan sebagai tingkat partisipasi penerima manfaat daripada tingkat kehadiran siswa.
- **Outlier dan skewness:** Berdasarkan metode Interquartile Range (IQR), proporsi observasi yang teridentifikasi sebagai outlier tertinggi ditemukan pada:
  - `spoilage_risk_index`: 11,22%.
  - `transit_time_minutes`: 7,50%.
  - `food_arrival_temperature_celsius`: 7,13%.

### 2. Audit Variabel Turunan dan Potensi *Data Leakage*

Audit dilakukan untuk mengidentifikasi variabel yang memiliki hubungan deterministik atau keterkaitan sangat kuat dengan variabel lainnya.

**a. Variabel dengan rumus deterministik**

Tiga variabel berikut menunjukkan kecocokan 100% terhadap hasil perhitungan ulang menggunakan variabel lain:

- `cost_to_nutrition_ratio`
- `waste_adjusted_effective_cost_idr`
- `transit_cooling_rate_c_per_min`

**b. Variabel dengan nilai R² sangat tinggi**

Hasil regresi menunjukkan bahwa:

- Variasi `estimated_protein_grams` dapat dijelaskan sebesar **99,3%** oleh kategori penerima dan jenis protein.
- Variasi `estimated_calories_kcal` dapat dijelaskan sebesar **98,2%** oleh kategori penerima dan jenis protein.
- Variasi `local_economic_multiplier_score` dapat dijelaskan sebesar **96,5%** oleh `local_farmer_sourcing_pct`.
- Variasi `transit_time_minutes` dapat dijelaskan sebesar **86,1%** oleh `delivery_distance_km`.

**c. Identifikasi teks naratif berbasis template**

Seluruh baris pada `cot_nutrition_logistics_rationale` mengulang nilai `plate_waste_percentage` secara langsung. Kolom tersebut hanya memiliki **14 pola kalimat unik**.

Berdasarkan hasil audit, empat variabel berikut tidak digunakan sebagai prediktor utama:

- `bgn_program_compliance_tier`
- `primary_food_waste_driver`
- `cot_nutrition_logistics_rationale`
- `confidence_score`

Pembatasan ini dilakukan untuk mengurangi risiko *data leakage* dan menghindari penggunaan informasi yang berpotensi merupakan hasil turunan dari variabel lain.

### 3. Indikator *Nutritional Leakage*

Estimasi dilakukan menggunakan asumsi bahwa proporsi gizi yang terbuang sebanding dengan persentase sisa makanan.

**a. Rata-rata sisa makanan**

- Rata-rata `plate_waste_percentage`: **13,34%**.
- Interval kepercayaan bootstrap 95%: **13,24%–13,43%**.

**b. Estimasi kebocoran gizi per porsi**

| Indikator | Estimasi | Bootstrap CI 95% |
|---|---:|---:|
| Kalori terbuang | 88,34 kkal | 87,73–88,98 kkal |
| Protein terbuang | 2,97 g | 2,95–3,00 g |

**c. Estimasi kebocoran finansial per porsi**

- Berdasarkan total biaya makan: **Rp1.806** (CI: Rp1.793–Rp1.820).
- Berdasarkan biaya bahan baku: **Rp1.513**.

**d. Biaya efektif protein**

Rata-rata biaya efektif meningkat dari:

- Protein yang disediakan: **Rp615/g**.
- Protein yang tersisa setelah memperhitungkan sisa makanan: **Rp716/g**.

Dengan metode *ratio-of-totals*, biaya efektif meningkat dari Rp595/g menjadi Rp685/g.

### 4. Analisis Sensitivitas Komposisi Protein

Analisis sensitivitas dilakukan untuk menguji kondisi ketika proporsi protein yang terbuang berbeda dari persentase sisa makanan secara keseluruhan.

Pengujian menggunakan parameter pengali \(r\) dengan rentang 0,50 hingga 1,50.

| Skenario | Pengali (r) | Protein Terbuang per Porsi | Biaya Efektif per Gram Protein Tersisa |
|---|---:|---:|---:|
| Terendah, protein lebih banyak dikonsumsi | 0,50 | 1,49 g | Rp661 |
| Dasar, asumsi proporsional | 1,00 | 2,97 g | Rp716 |
| Tertinggi, protein lebih banyak tersisa | 1,50 | 4,46 g | Rp783 |

Hasil menunjukkan bahwa estimasi biaya efektif protein tersisa meningkat ketika proporsi protein yang terbuang semakin besar.

Analisis ini merupakan simulasi sensitivitas berdasarkan asumsi komposisi protein, bukan pengukuran langsung terhadap kandungan protein pada makanan yang tersisa.

### 5. Perbandingan Kelompok Penerima dan Jenis Protein

**a. Berdasarkan kelompok penerima**

| Kelompok Penerima | Sisa Makanan | Biaya Efektif Protein Tersisa |
|---|---:|---:|
| Siswa SD / Madrasah Ibtidaiyah | 16,25% | Rp821/g |
| Santri Pondok Pesantren | 7,32% | Rp584/g |
| Siswa SMA/SMK/MA | 11,99% | Rp595/g |

Temuan utama:

- Siswa SD / Madrasah Ibtidaiyah memiliki persentase sisa makanan dan biaya efektif protein tersisa tertinggi.
- Santri Pondok Pesantren memiliki persentase sisa makanan dan biaya efektif protein tersisa terendah.
- Siswa SMA/SMK/MA menunjukkan biaya efektif protein tersisa yang relatif rendah.

**b. Berdasarkan jenis protein**

- Persentase sisa makanan relatif seragam antarjenis protein dalam kelompok penerima yang sama. Pada kelompok Siswa SD, misalnya, persentasenya berkisar antara 15,99% hingga 16,50%.
- **Susu Pasteurisasi Segar** memiliki biaya efektif protein tersisa tertinggi. Nilainya mencapai Rp1.103/g pada kelompok Siswa SD.
- **Telur Ayam Broiler** menempati posisi berikutnya, dengan biaya efektif mencapai Rp952/g pada kelompok Siswa SD.
- **Daging Sapi / Kerbau** menunjukkan biaya efektif protein tersisa terendah pada seluruh kelompok yang dianalisis. Nilainya mencapai Rp495/g pada kelompok Santri dan Rp504/g pada kelompok Siswa SMA/SMK/MA.

Perbedaan tersebut berkaitan dengan variasi biaya dan kandungan protein pada masing-masing jenis bahan pangan dalam dataset.

---

## Teknologi dan Library

**Bahasa pemrograman**
- Python 3

**Library utama**
- `pandas` untuk manipulasi dan pengolahan data.
- `numpy` untuk komputasi numerik.
- `statsmodels` untuk pemodelan regresi OLS.
- `matplotlib` untuk visualisasi data.
- `seaborn` untuk visualisasi statistik.

---

## Cara Menjalankan

### 1. Clone repositori

```bash
git clone https://github.com/safsalbila/mbg-nutrition-leakage-audit-2026.git
```

### 2. Siapkan dataset

Pastikan file berikut tersedia pada direktori kerja notebook:

```text
indonesia_mbg_nationwide_enriched_2026.csv
```

### 3. Jalankan notebook

Buka notebook menggunakan Jupyter Notebook atau Google Colab.

Jalankan seluruh sel secara berurutan dari awal hingga akhir untuk mereproduksi proses audit dan analisis.

---

## Batasan Analisis

Beberapa batasan yang perlu diperhatikan:

1. Analisis menggunakan dataset yang tersedia dan tidak melakukan verifikasi langsung terhadap seluruh catatan distribusi di lapangan.
2. Asal-usul dan proses pembentukan data perlu merujuk pada dokumentasi sumber dataset.
3. Estimasi *nutritional leakage* menggunakan asumsi proporsional, bukan pengukuran langsung terhadap kandungan gizi makanan tersisa.
4. Analisis sensitivitas protein menggunakan skenario simulasi dengan parameter pengali tertentu.
5. Hasil analisis bersifat deskriptif dan tidak dapat digunakan untuk menyimpulkan hubungan sebab-akibat.
6. Generalisasi hasil ke seluruh pelaksanaan program MBG memerlukan validasi menggunakan data lapangan yang independen.

## Tujuan Repositori

Repositori ini dikembangkan sebagai dokumentasi penerapan metode statistik dan audit kualitas data untuk mengevaluasi struktur dataset, mengidentifikasi potensi *data leakage*, serta mengestimasi indikator *nutritional leakage* melalui pendekatan deskriptif, bootstrap, dan analisis sensitivitas.

Seluruh hasil ditujukan untuk mendukung evaluasi metodologis terhadap dataset yang dianalisis, dengan tetap mempertimbangkan keterbatasan sumber dan karakteristik data.
