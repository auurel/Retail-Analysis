# Online Retail Analysis - Notebook Guide

Project ini berisi analisis data transaksi retail berbasis notebook `analysis.ipynb`.
README ini menjelaskan alur kode per bagian dan melampirkan output visual yang sudah dihasilkan.

## 1. Ringkasan Alur Analisis

Urutan analisis di notebook:

1. Import library dan konfigurasi plotting.
2. Data loading + type fixing.
3. Data cleaning (hapus cancel invoice, missing customer, nilai Quantity/UnitPrice tidak valid).
4. Feature engineering (`Revenue`, `YearMonth`, `Week`, `Hour`, `DayOfWeek`).
5. Exploratory visualization:
   - Distribution Data
   - Purchasing Patterns
   - Unit Price Analysis
   - Country Analysis
   - Repeat Customer Analysis
   - Item Trends

## 2. Penjelasan Kode Per Bagian

### A. Import Libraries
Bagian awal menyiapkan:
- `pandas`, `numpy` untuk manipulasi data.
- `matplotlib`, `seaborn` untuk visualisasi.
- formatter seperti `mticker`, `mdates` untuk format axis.
- fungsi `fmt_money()` untuk menampilkan angka pound (`K`, `M`).

### B. Data Exploration and Cleaning
Langkah utama:
- baca CSV dengan separator `;`.
- konversi kolom numerik dan datetime.
- filtering data:
  - invoice cancel (`InvoiceNo` diawali `C`) dihapus,
  - `CustomerID` null dihapus,
  - `Quantity > 0` dan `UnitPrice > 0`.
- buat kolom turunan untuk analisis waktu dan pendapatan.

Output yang diharapkan:
- ringkasan shape, date range, missing values,
- statistik deskriptif data bersih.

### C. Distribution Data
Isi analisis:
- histogram dan boxplot untuk `Quantity` dan `UnitPrice`.
- ringkasan outlier dengan metode IQR.

Tujuan:
- melihat skewness distribusi,
- mengidentifikasi outlier dominan.

### D. Purchasing Patterns
Isi analisis:
- tren monthly revenue.
- distribusi order per jam.
- distribusi order per hari.
- statistik basket (`Avg items/order`, `Avg order value`).

### E. Unit Price Analysis
Isi analisis:
- statistik Unit Price.
- bucket harga (`<1`, `1-2`, ..., `>100`).
- histogram Unit Price (dibatasi sampai p99).
- revenue per price bucket.
- top 15 produk dengan median harga tertinggi.

Catatan:
- kolom `Txns` pada hasil top_price = jumlah baris transaksi produk tersebut (bukan unique invoice).

### F. Country Analysis
Isi analisis:
- top negara berdasarkan revenue.
- top negara berdasarkan jumlah customer (exclude UK).
- negara dengan avg order value tertinggi (exclude UK, min customer 5).

Alasan exclude UK:
- UK sangat dominan sehingga dapat menutupi variasi negara lain pada visual.

### G. Repeat Customer Analysis
Isi analisis:
- segmentasi customer berdasarkan jumlah order.
- persentase repeat customer.
- visual segment share, avg revenue per segment, dan distribusi jumlah order per customer.

### H. Item Trends
Isi analisis:
- top 10 produk berdasarkan total unit terjual (`Quantity` dijumlahkan per produk).
- tren bulanan per produk top 10 (sudah dipisah per output).
- heatmap item vs month.
- tambahan analisis per periode (`M/W/Q`) untuk units sold.

## 3. Lampiran Gambar Output

Seluruh gambar di bawah diekstrak dari output notebook ke folder `docs/output-images`.

### Distribution Data

![Distribution 1](docs/output-images/cell09_img01.png)
![Distribution 2](docs/output-images/cell10_img01.png)
![Distribution 3](docs/output-images/cell11_img01.png)
![Distribution 4](docs/output-images/cell12_img01.png)

### Purchasing Patterns

![Purchasing 1](docs/output-images/cell16_img01.png)
![Purchasing 2](docs/output-images/cell17_img01.png)
![Purchasing 3](docs/output-images/cell18_img01.png)

### Unit Price Analysis

![Unit Price 1](docs/output-images/cell21_img01.png)
![Unit Price 2](docs/output-images/cell22_img01.png)
![Unit Price 3](docs/output-images/cell23_img01.png)

### Country Analysis

![Country 1](docs/output-images/cell27_img01.png)
![Country 2](docs/output-images/cell28_img01.png)
![Country 3](docs/output-images/cell29_img01.png)

### Repeat Customer Analysis

![Repeat 1](docs/output-images/cell32_img01.png)
![Repeat 2](docs/output-images/cell33_img01.png)
![Repeat 3](docs/output-images/cell34_img01.png)

### Item Trends (Split Outputs)

![Item Trend 1](docs/output-images/cell39_img01.png)
![Item Trend 2](docs/output-images/cell40_img01.png)
![Item Trend 3](docs/output-images/cell41_img01.png)
![Item Trend 4](docs/output-images/cell42_img01.png)
![Item Trend 5](docs/output-images/cell43_img01.png)
![Item Trend 6](docs/output-images/cell44_img01.png)
![Item Trend 7](docs/output-images/cell45_img01.png)
![Item Trend 8](docs/output-images/cell46_img01.png)
![Item Trend 9](docs/output-images/cell47_img01.png)
![Item Trend 10](docs/output-images/cell48_img01.png)
![Item Trend 11](docs/output-images/cell49_img01.png)

### Item Trends - Additional Period Analysis

![Item Period 1](docs/output-images/cell53_img01.png)
![Item Period 2](docs/output-images/cell54_img01.png)

## 4. Cara Menjalankan Ulang

1. Buka notebook `analysis.ipynb`.
2. Jalankan cell dari atas ke bawah.
3. Pastikan file `OnlineRetail.csv` ada di folder root project.

## 5. Struktur Folder Terkait

- `analysis.ipynb` : notebook utama analisis.
- `OnlineRetail.csv` : dataset.
- `docs/output-images/` : lampiran gambar output notebook untuk dokumentasi ini.
