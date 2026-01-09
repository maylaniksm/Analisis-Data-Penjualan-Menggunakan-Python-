# 📊 Analisis Data Penjualan Menggunakan Python

<div align="center">

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=for-the-badge&logo=plotly&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

**Proyek Analisis Komprehensif untuk Memahami Pola Penjualan, Tren Pelanggan, dan Strategi Promosi**

[📚 Lihat Notebook](https://colab.research.google.com/drive/1huFTcvDGtSPbKCkwXVq-W4AhgEtaFZo_?usp=sharing) • [📊 Dataset](https://www.kaggle.com/datasets/beekiran/sales-data-analysis?resource=download) • [🎥 Video Presentasi](https://youtu.be/ecR8kIfzKg4)

</div>

---

## 📋 Daftar Isi

- [Tentang Proyek](#-tentang-proyek)
- [Dataset](#-dataset)
- [Teknologi yang Digunakan](#-teknologi-yang-digunakan)
- [Instalasi](#-instalasi)
- [Pembersihan Data](#-pembersihan-data)
- [Analisis dan Visualisasi](#-analisis-dan-visualisasi)
- [Simulasi Strategi Promosi](#-simulasi-strategi-promosi)
- [Insight Bisnis](#-insight-bisnis)
- [Pengembangan Lebih Lanjut](#-pengembangan-lebih-lanjut)
- [Penulis](#-penulis)
- [Referensi](#-referensi)

---

## 🎯 Tentang Proyek

Proyek ini merupakan analisis mendalam terhadap data penjualan menggunakan Python di Google Colab. Tujuan utama dari analisis ini adalah untuk:

- 🔍 **Memahami pola pembelian pelanggan** berdasarkan waktu, lokasi, dan produk
- 📈 **Mengidentifikasi produk terlaris** dan kontribusinya terhadap total penjualan
- 🌆 **Menganalisis performa penjualan** berdasarkan kota
- ⏰ **Menemukan waktu optimal** untuk melakukan promosi
- 💡 **Mensimulasikan berbagai strategi promosi** untuk optimasi penjualan

Pendekatan ini menggunakan visualisasi data yang komprehensif, mirip dengan Power BI, namun sepenuhnya menggunakan Python sehingga lebih fleksibel dan dapat diintegrasikan dengan pipeline data.

---

## 📦 Dataset

Dataset yang digunakan berisi informasi transaksi penjualan dengan atribut berikut:

| Kolom | Deskripsi | Tipe Data |
|-------|-----------|-----------|
| **Order Date** | Tanggal dan waktu pemesanan | DateTime |
| **City** | Kota tempat transaksi | String |
| **Product** | Nama produk yang dibeli | String |
| **Quantity Ordered** | Jumlah unit yang dipesan | Integer |
| **Price Each** | Harga per unit produk | Float |
| **Sales** | Total penjualan (Quantity × Price) | Float |

**Sumber Dataset:** [Kaggle - Sales Data Analysis](https://www.kaggle.com/datasets/beekiran/sales-data-analysis?resource=download)

---

## 🛠 Teknologi yang Digunakan

```python
# Data Processing
pandas
numpy

# Visualization
matplotlib
seaborn
plotly

# Environment
jupyter notebook / Google Colab
```

---

## 💻 Instalasi

### 1. Clone Repository

```bash
git clone https://github.com/username/sales-analysis-python.git
cd sales-analysis-python
```

### 2. Install Dependencies

```bash
pip install pandas numpy matplotlib seaborn plotly
```

### 3. Jalankan Notebook

```bash
jupyter notebook
```

Atau akses langsung melalui **[Google Colab](https://colab.research.google.com/drive/1huFTcvDGtSPbKCkwXVq-W4AhgEtaFZo_?usp=sharing)**

---

## 🧹 Pembersihan Data

Sebelum melakukan analisis, data melalui beberapa tahap preprocessing:

### Tahap 1: Menghapus Kolom Tidak Relevan
```python
# Menghapus kolom 'Unnamed: 0' yang tidak dibutuhkan
df = df.drop('Unnamed: 0', axis=1)
```

### Tahap 2: Konversi Format Tanggal
```python
# Mengubah kolom Order Date menjadi format datetime
df['Order Date'] = pd.to_datetime(df['Order Date'])
```

### Tahap 3: Feature Engineering
Membuat fitur-fitur turunan untuk analisis temporal yang lebih mendalam:

```python
# Ekstraksi komponen waktu
df['Year'] = df['Order Date'].dt.year
df['Month'] = df['Order Date'].dt.month
df['Day'] = df['Order Date'].dt.day
df['Weekday'] = df['Order Date'].dt.day_name()
df['Hour'] = df['Order Date'].dt.hour
```

### Tahap 4: Kalkulasi Sales
```python
# Membuat kolom Sales (Total Penjualan)
df['Sales'] = df['Quantity Ordered'] * df['Price Each']
```

---

## 📊 Analisis dan Visualisasi

### 1️⃣ Total Penjualan per Bulan

**Tujuan:** Mengidentifikasi tren penjualan sepanjang tahun

**Visualisasi:** Line plot atau bar chart menampilkan total penjualan bulanan

**Key Finding:**
- 📅 **Bulan Desember** mencatatkan penjualan tertinggi
- 🎄 Diduga dipengaruhi oleh liburan akhir tahun dan momen belanja hadiah
- 📉 Bulan-bulan awal tahun cenderung lebih rendah

---

### 2️⃣ Produk Terlaris (Top 10)

**Tujuan:** Mengidentifikasi produk dengan kontribusi penjualan terbesar

**Visualisasi:** Horizontal bar chart untuk kemudahan membaca nama produk

**Key Finding:**
- 🏆 10 produk teratas menyumbang porsi signifikan dari total penjualan
- 💼 Produk-produk ini harus diprioritaskan dalam strategi stok dan promosi
- 🎯 Focus inventory management pada produk high-performing

---

### 3️⃣ Penjualan Berdasarkan Kota

**Tujuan:** Memahami distribusi geografis penjualan

**Visualisasi:** Interactive chart menggunakan Plotly

**Key Finding:**
- 🌆 **San Francisco, Los Angeles, dan New York** menjadi kota dengan penjualan tertinggi
- 📍 Kota-kota besar memiliki volume transaksi yang signifikan
- 🚚 Optimasi logistik dapat difokuskan pada wilayah-wilayah ini

---

### 4️⃣ Penjualan per Jam

**Tujuan:** Mengidentifikasi waktu puncak transaksi dalam sehari

**Visualisasi:** Line plot menampilkan tren penjualan berdasarkan jam

**Key Finding:**
- 🕐 **Jam makan siang (12:00-13:00)** menunjukkan lonjakan penjualan
- 🕔 **Sore hari (17:00-19:00)** juga menjadi periode aktif
- ⏰ Waktu-waktu ini optimal untuk kampanye promosi dan flash sale

---

### 5️⃣ Heatmap Penjualan (Hari vs Jam)

**Tujuan:** Visualisasi pola penjualan berdasarkan kombinasi hari dan jam

**Visualisasi:** Heatmap dengan intensitas warna menunjukkan volume penjualan

**Key Finding:**
- 📅 **Hari kerja (Senin-Jumat)** memiliki intensitas penjualan lebih tinggi
- 🕒 **Jam produktif (09:00-18:00)** di hari kerja menunjukkan aktivitas tertinggi
- 📊 Pola ini membantu perencanaan staf dan inventory management

---

## 💰 Simulasi Strategi Promosi

Untuk memberikan rekomendasi berbasis data, dilakukan tiga simulasi strategi promosi:

### 🎯 Skenario 1: Diskon 60% Produk Terlaris di November

**Strategi:**
- Memberikan diskon besar (60%) pada produk top-performing
- Diterapkan di bulan November (sebelum peak season Desember)

**Hasil Simulasi:**
```
✅ Volume pembelian diperkirakan meningkat
⚠️ Total pendapatan per unit menurun
💡 Cocok untuk clearance sale dan menarik traffic
```

**Use Case:** Strategi agresif untuk menghabiskan stok lama dan membangun buzz sebelum liburan

---

### 🎁 Skenario 2: Bundling Produk Terlaris

**Strategi:**
- Diskon 15% untuk pembelian 2 produk terlaris dalam 1 transaksi
- Cross-selling strategy

**Hasil Simulasi:**
```
📈 Meningkatkan average transaction value
😊 Meningkatkan kepuasan pelanggan
💵 Pendapatan per unit sedikit turun, tapi total volume naik
```

**Use Case:** Meningkatkan basket size dan memperkenalkan produk complementary

---

### 🏙️ Skenario 3: Diskon 10% untuk Kota Tertentu

**Strategi:**
- Diskon khusus 10% untuk pelanggan di New York
- Location-based promotion

**Hasil Simulasi:**
```
🎯 Meningkatkan loyalitas di pasar utama
📍 Strategi dapat direplikasi ke kota lain
🔄 Cocok untuk regional marketing campaign
```

**Use Case:** Penetrasi pasar lokal dan kompetisi dengan retailer regional

---

### 📈 Perbandingan Hasil Simulasi

| Skenario | Dampak Pendapatan | Volume Penjualan | Kompleksitas | Rekomendasi |
|----------|-------------------|------------------|--------------|-------------|
| **Diskon 60%** | ⬇️⬇️ Turun | ⬆️⬆️ Naik Signifikan | Rendah | Seasonal sale |
| **Bundling** | ⬇️ Turun sedikit | ⬆️ Naik | Sedang | Long-term strategy |
| **Diskon Regional** | ⬇️ Turun minimal | ⬆️ Naik | Sedang | Targeted campaign |

---

## 💡 Insight Bisnis

Berdasarkan analisis yang telah dilakukan, berikut adalah insight bisnis yang dapat diimplementasikan:

### 📅 Perencanaan Inventory
- Stock up produk terlaris menjelang bulan November-Desember
- Persiapan inventory tambahan untuk kota-kota besar

### ⏰ Optimasi Promosi
- Jadwalkan flash sale pada jam 12:00-13:00 dan 17:00-19:00
- Fokus kampanye digital pada hari kerja

### 🎯 Strategi Marketing
- Bundling produk komplementer untuk meningkatkan AOV (Average Order Value)
- Regional promotion untuk meningkatkan market share di kota tertentu

### 📦 Logistik
- Optimasi warehouse di kota dengan penjualan tinggi
- Antisipasi demand spike di Q4 (Oktober-Desember)

---

## 🚀 Pengembangan Lebih Lanjut

Proyek ini dapat dikembangkan lebih lanjut dengan:

- [ ] **Real-time Dashboard** - Integrasi dengan database real-time untuk monitoring live
- [ ] **Machine Learning** - Predictive analytics untuk forecasting penjualan
- [ ] **Recommendation System** - Sistem rekomendasi produk berbasis purchase history
- [ ] **Customer Segmentation** - Analisis RFM (Recency, Frequency, Monetary)
- [ ] **A/B Testing Framework** - Testing berbagai strategi promosi secara sistematis
- [ ] **API Integration** - Integrasi dengan e-commerce platform
- [ ] **Automated Reporting** - Email otomatis untuk laporan bulanan

---

## 👤 Penulis

**Maylani Kusuma Wardhani**

- 🎓 NIM: 202210370311123
- 📚 Kelas: Pemodelan dan Simulasi Data C
- 💼 [LinkedIn](https://www.linkedin.com/in/maylani-kusuma-wardhani-0444851aa)
- 📧 [Email](mailto:maylaniwardhani@gmail.com)

---

## 📚 Referensi

- **Dataset:** [Kaggle - Sales Data Analysis](https://www.kaggle.com/datasets/beekiran/sales-data-analysis?resource=download)
- **Google Colab Notebook:** [Link Colab](https://colab.research.google.com/drive/1huFTcvDGtSPbKCkwXVq-W4AhgEtaFZo_?usp=sharing)
- **Video Presentasi:** [YouTube](https://youtu.be/ecR8kIfzKg4)
- **Sertifikat Course:** [MySkill Certificate](https://drive.google.com/drive/folders/1bdHo0LlT3Wsevm0rTjRZVaqaPZBAmoUa?usp=sharing)

---

## 📄 Lisensi

Proyek ini dibuat untuk keperluan akademik dan pembelajaran.

---

<div align="center">

**⭐ Jika proyek ini bermanfaat, jangan lupa berikan star!**

Made with ❤️ and ☕ by Maylani Kusuma Wardhani

</div>
