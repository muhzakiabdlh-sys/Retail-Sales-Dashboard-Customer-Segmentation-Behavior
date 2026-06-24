# Customer Analytics Dashboard using RFM Analysis & Customer Segmentation

## Project Overview

Dalam bisnis retail, tidak semua pelanggan memiliki nilai yang sama. Sebagian pelanggan berkontribusi besar terhadap pendapatan perusahaan, sementara sebagian lainnya hanya melakukan pembelian sesekali atau berisiko berhenti bertransaksi.

Proyek ini bertujuan untuk membantu memahami perilaku pelanggan melalui pendekatan **RFM Analysis (Recency, Frequency, Monetary)** dan **Customer Segmentation**. Hasil analisis kemudian divisualisasikan dalam bentuk dashboard interaktif menggunakan Tableau untuk mendukung pengambilan keputusan berbasis data.

## Business Objectives

* Memahami karakteristik pelanggan berdasarkan perilaku transaksi.
* Mengidentifikasi pelanggan yang paling bernilai bagi bisnis.
* Menemukan pelanggan yang berisiko churn.
* Membantu perusahaan menyusun strategi retensi dan pemasaran yang lebih efektif.
* Menyediakan dashboard interaktif untuk monitoring performa bisnis dan pelanggan.

---

## Dataset

Dataset yang digunakan berasal dari Kaggle yaitu **Retail Sales Dataset** yang mensimulasikan aktivitas transaksi pada bisnis retail modern.

### Dataset Summary

| Information        | Value                        |
| ------------------ | ---------------------------- |
| Transactions       | 120,000                      |
| Customers          | 24,784                       |
| Period             | Jan 2024 – Dec 2025          |
| Product Categories | 8                            |
| Regions            | 5                            |
| Sales Channels     | Online, Mobile App, In-Store |

Dataset mencakup informasi transaksi, pelanggan, produk, dan operasional bisnis sehingga memungkinkan analisis dari berbagai perspektif.

---

## Analytical Approach

Alih-alih menggunakan segmentasi bawaan dataset, proyek ini membangun segmentasi pelanggan baru berdasarkan perilaku transaksi menggunakan metode **RFM Analysis**.

### RFM Metrics

**Recency**

* Mengukur kapan terakhir pelanggan melakukan transaksi.

**Frequency**

* Mengukur seberapa sering pelanggan melakukan transaksi.

**Monetary**

* Mengukur total nilai pembelian pelanggan.

---

## Methodology

### 1. Data Preparation

* Data cleaning
* Date conversion
* Data quality checking

### 2. RFM Feature Engineering

Menghitung nilai:

* Recency
* Frequency
* Monetary

untuk setiap pelanggan.

### 3. Exploratory Data Analysis (EDA)

* Analisis distribusi data
* Identifikasi pola transaksi
* Deteksi outlier

### 4. Data Scaling

Menggunakan **StandardScaler** untuk menyeimbangkan skala antar variabel.

### 5. Customer Segmentation

Menggunakan **K-Means Clustering** untuk mengelompokkan pelanggan berdasarkan karakteristik RFM.

Penentuan jumlah cluster dilakukan menggunakan:

* Elbow Method
* Silhouette Score

### 6. Business Labeling

Hasil clustering diterjemahkan menjadi label bisnis yang lebih mudah dipahami:

| Segment   | Description                     |
| --------- | ------------------------------- |
| Gold      | High-value customers            |
| Potential | Customers with growth potential |
| At Risk   | Customers likely to churn       |

---

## Dashboard Design

Dashboard terdiri dari dua halaman utama.

### Executive Overview Dashboard

Menyediakan gambaran performa bisnis melalui KPI utama:

* Total Revenue
* Total Customers
* Total Transactions
* Average Order Value (AOV)
* Average Revenue per Customer

Visualisasi yang tersedia:

* Revenue Trend
* Revenue by Category
* Revenue by Region
* Revenue by Sales Channel

### Customer Segmentation & Behavior Dashboard

Berfokus pada analisis pelanggan berdasarkan hasil segmentasi.

Visualisasi yang tersedia:

* Customer Distribution by Segment
* Gender Distribution by Segment
* Age Group Distribution by Segment
* Average Monetary by Brand
* Payment Method by Segment
* RFM Profile Analysis

---

## Key Findings

### Revenue Business Relatively Stable

Revenue bulanan berada pada kisaran **$1.8M–$2.0M**, menunjukkan performa bisnis yang konsisten.

### Beauty Category Generates Highest Revenue

Kategori Beauty menjadi kontributor pendapatan terbesar dibanding kategori lainnya.

### Revenue Distribution is Balanced Across Regions

Tidak terdapat ketergantungan signifikan terhadap satu region tertentu.

### Potential Segment Dominates Customer Base

Mayoritas pelanggan berada pada segmen Potential sehingga membuka peluang peningkatan revenue melalui strategi konversi.

### Gold Customers Drive Business Performance

Pelanggan Gold memiliki:

* Highest Frequency
* Highest Monetary Value
* Best Recency

dan menjadi kontributor utama revenue perusahaan.

### High Churn Risk

Sekitar **54.79% pelanggan** memiliki karakteristik yang mengarah pada risiko churn.

---

## Business Recommendations

### Retention Campaign

Target pelanggan At Risk melalui:

* Voucher comeback
* Personalized promotion
* Reminder campaign

### Loyalty Program

Pertahankan pelanggan Gold dengan:

* Membership program
* Reward points
* Exclusive benefits

### Potential-to-Gold Strategy

Dorong pelanggan Potential menjadi Gold melalui:

* Upselling
* Cross-selling
* Personalized recommendations

---

## Future Improvements

Beberapa pengembangan yang dapat dilakukan:

* Churn Prediction Model
* Customer Lifetime Value (CLV) Prediction
* Product Recommendation System
* Revenue Forecasting

---

## Tools & Technologies

* Python
* Pandas
* NumPy
* Scikit-Learn
* K-Means Clustering
* RFM Analysis
* Tableau

---

## Tableau Dashboard

**Tableau Public:**
[https://bit.ly/RetailSalesDashboard_CustomerSegmentationBehavior]

## Notion article 
[(https://bit.ly/UnderstandingCustomerBehaviorThroughRFMAnalysisandCustomerSegmentation)]
---

## 👨‍💻 Author

**Muhammad Zaki**

Data Analytics | Business Intelligence | Customer Analytics
