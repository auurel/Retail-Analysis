## Output yang diharapkan:
- ringkasan shape, date range, missing values,
- statistik deskriptif data bersih.

## Distribution Data
- melihat skewness distribusi,
- mengidentifikasi outlier dominan.

#### Distribusi Quantity
![Distribution 1](docs/output-images/cell09_img01.png)
#### Sebaran Outlier
![Distribution 2](docs/output-images/cell10_img01.png)
#### Distribusi Unit Price
![Distribution 3](docs/output-images/cell11_img01.png)
#### Sebaran Outlier
![Distribution 4](docs/output-images/cell12_img01.png)

## Purchasing Patterns
#### Tren Monthly Revenue.
![Purchasing 1](docs/output-images/cell16_img01.png)
#### Distribusi Order Per-Jam.
![Purchasing 2](docs/output-images/cell17_img01.png)
#### Distribusi Order Per-Hari.
![Purchasing 3](docs/output-images/cell18_img01.png)

## Unit Price Analysis
Isi Analisis
- statistik Unit Price.
- bucket harga (`<1`, `1-2`, ..., `>100`).
- histogram Unit Price (dibatasi sampai p99).
- revenue per price bucket.
- top 15 produk dengan median harga tertinggi.

Catatan:
- kolom `Txns` pada hasil top_price = jumlah baris transaksi produk tersebut (bukan unique invoice).

![Unit Price 1](docs/output-images/cell21_img01.png)
![Unit Price 2](docs/output-images/cell22_img01.png)
![Unit Price 3](docs/output-images/cell23_img01.png)

## Country Analysis
#### Top Negara Berdasarkan Revenue.
![Country 1](docs/output-images/cell27_img01.png)
#### Top Negara Berdasarkan Jumlah Customer (exclude UK).
![Country 2](docs/output-images/cell28_img01.png)
#### Negara Dengan Avg Order Value Tertinggi (exclude UK, min customer 5).
![Country 3](docs/output-images/cell29_img01.png)

Alasan exclude UK:
- UK sangat dominan sehingga dapat menutupi variasi negara lain pada visual.

## Repeat Customer Analysis
#### Segmentasi Customer Berdasarkan Jumlah Order.
![Repeat 1](docs/output-images/cell32_img01.png)
#### Persentase Repeat Customer.
![Repeat 2](docs/output-images/cell33_img01.png)
#### Visual Segment Share, Avg Revenue Per-Segment, dan Distribusi Jumlah Order Per-Customer.
![Repeat 3](docs/output-images/cell34_img01.png)

## Item Trends
Isi analisis:
- Top 10 produk berdasarkan total unit terjual (`Quantity` dijumlahkan per produk).
- Tren bulanan per produk top 10 (sudah dipisah per output).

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
