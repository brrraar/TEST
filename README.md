## Penjelasan Umum
Kane Dimsum Stock Management System merupakan aplikasi berbasis web yang dikembangkan untuk membantu proses pencatatan dan pemantauan stok bahan baku pada UMKM Kane Dimsum.

Sebelumnya, pencatatan stok bahan baku masih dilakukan secara manual sehingga berisiko menimbulkan kesalahan pencatatan, ketidaksesuaian jumlah stok, serta keterlambatan mengetahui bahan baku yang mulai menipis. Kondisi tersebut dapat mengganggu kelancaran proses produksi.

Melalui aplikasi ini, proses pengelolaan stok bahan baku dilakukan secara digital. Aplikasi juga dilengkapi dengan fitur Generative AI dan Data Science untuk membantu pengguna memperoleh informasi usaha, menganalisis data penjualan, serta menghasilkan prediksi penjualan dan rekomendasi kebutuhan stok.

## Dataset
Proyek ini menggunakan dataset penjualan Kane Dimsum yang diperoleh secara langsung dari pihak UMKM melalui hasil ekspor (export) sistem kasir atau Point of Sale (POS) yang digunakan dalam kegiatan operasional sehari-hari.

Dataset yang digunakan merupakan data transaksi penjualan asli Kane Dimsum Cabang Renon, Denpasar, Bali, dengan periode Januari hingga Oktober 2026. Data mencakup informasi transaksi dan detail barang yang terjual, seperti nama produk, jumlah pembelian, harga, diskon, subtotal, serta waktu transaksi.

Dataset tersebut digunakan sebagai sumber data utama dalam proses pengolahan dan analisis data, termasuk untuk memahami pola penjualan, mengidentifikasi produk yang diminati, serta mengembangkan model forecasting penjualan.

Dataset terdiri dari beberapa file Excel berdasarkan periode bulanan. Setiap file memiliki dua *sheet* utama:
- **Transaksi:** Berisi informasi umum setiap transaksi, seperti tanggal transaksi, waktu transaksi, informasi pembeli, biaya tambahan, diskon, pajak, dan total pembayaran.
- **Detail Transaksi:** Berisi rincian barang yang terjual dalam setiap transaksi, seperti nama barang, kuantitas, satuan, harga, diskon, dan subtotal.

**Informasi Dataset:**
| Keterangan | Deskripsi |
|---|---|
| Nama Dataset | Dataset Penjualan Kane Dimsum |
| Sumber Data | Sistem POS Kane Dimsum |
| Cabang | Renon, Denpasar, Bali |
| Periode | Januari–Oktober 2026 |
| Format | Excel (.xlsx) |
| Jumlah File | 10 file (Januari–Oktober 2026) |
| Status Data | Data asli UMKM |
| Kondisi Awal | Data mentah (*raw data*) |

Data yang diperoleh masih berupa data mentah (*raw data*) sehingga perlu melalui tahapan *data wrangling* sebelum digunakan. Tahapan tersebut meliputi pemeriksaan kualitas data, pembersihan data (*data cleaning*), penanganan nilai kosong, penyesuaian format atribut, dan transformasi data sesuai kebutuhan.

Hasil pengolahan dataset digunakan untuk beberapa kebutuhan dalam proyek, antara lain:
- **Data Science:** Analisis performa dan pola penjualan, visualisasi indikator bisnis, serta pengembangan model *forecasting* penjualan per produk menggunakan Random Forest.
- **Generative AI:** Pengembangan model *forecasting* penjualan menggunakan SARIMA serta pemanfaatan informasi penjualan untuk mendukung fitur AI sesuai kebutuhan sistem.

Dataset merupakan data internal milik Kane Dimsum yang diperoleh untuk keperluan proyek ASAH 2026. Data digunakan dalam lingkup pengembangan dan analisis proyek serta tidak diperuntukkan untuk didistribusikan atau digunakan di luar kepentingan tersebut tanpa izin dari pihak Kane Dimsum.

Link Drive Dataset: https://drive.google.com/drive/folders/1LhRJtECOqQUg1cuJSmK-3jVAH92jEQOW?hl=ID

## Fitur Utama
### Fullstack

- **Login dan Logout:** Mengelola autentikasi pengguna untuk mengakses aplikasi.
- **Dashboard Bahan Baku:** Menampilkan ringkasan kondisi persediaan bahan baku.
- **Manajemen Data Bahan Baku:** Mengelola informasi bahan baku, seperti nama, kategori, satuan, dan batas minimum stok.
- **Pencatatan Stok Masuk dan Keluar:** Mencatat setiap penambahan dan pengeluaran bahan baku untuk memperbarui jumlah persediaan.
- **Stok Opname:** Membandingkan jumlah stok berdasarkan sistem dengan jumlah stok fisik dan mencatat selisihnya.
- **Riwayat Pergerakan Stok:** Menampilkan riwayat transaksi stok masuk, stok keluar, dan penyesuaian.
- **Notifikasi Stok Menipis:** Memberikan informasi ketika jumlah persediaan bahan baku mencapai atau berada di bawah batas minimum.
- **Laporan Stok:** Menyediakan informasi dan rekapitulasi persediaan bahan baku.

### Generative AI

- **Chatbot AI:** Membantu pengguna memperoleh informasi seputar Kane Dimsum melalui interaksi menggunakan bahasa alami.
- **Retrieval-Augmented Generation (RAG):** Mengambil informasi dari sumber data Kane Dimsum sebagai konteks untuk menghasilkan jawaban yang relevan.
- **Klasifikasi Intent:** Mengidentifikasi maksud pertanyaan pengguna dan mengarahkannya ke alur penanganan yang sesuai.
- **Forecasting Penjualan (SARIMA):** Menghasilkan prediksi jumlah penjualan untuk 14 hari ke depan menggunakan model SARIMA.

### Data Science

- **Dashboard Analisis Penjualan:** Menampilkan visualisasi dan indikator bisnis untuk membantu memahami kondisi penjualan Kane Dimsum.
- **Analisis Data Penjualan:** Mengolah data transaksi untuk mengidentifikasi pola penjualan, performa produk, dan informasi yang relevan bagi bisnis.
- **Forecasting Penjualan (Random Forest):** Memprediksi jumlah penjualan setiap produk untuk periode November 2026 hingga Januari 2027 menggunakan Random Forest Regressor.
- **Analisis dan Rekomendasi Kebutuhan Stok:** Menghasilkan informasi dan rekomendasi kebutuhan bahan baku berdasarkan hasil analisis data penjualan.
- 
## Technology yang Digunakan
### 1. Fullstack

<table width="100%">
  <thead>
    <tr>
      <th width="20%">Komponen</th>
      <th width="25%">Teknologi</th>
      <th width="55%">Kegunaan</th>
    </tr>
  </thead>
  <tbody>
    <tr><td>Frontend</td><td>React.js</td><td>Membangun antarmuka aplikasi web.</td></tr>
    <tr><td>Frontend</td><td>Vite</td><td>Menjalankan development server dan proses build.</td></tr>
    <tr><td>Frontend</td><td>Tailwind CSS</td><td>Mengatur styling dan tata letak antarmuka.</td></tr>
    <tr><td>Backend</td><td>Node.js</td><td>Menjalankan lingkungan backend JavaScript.</td></tr>
    <tr><td>Backend</td><td>Express.js</td><td>Membangun REST API untuk komunikasi frontend dan backend.</td></tr>
    <tr><td>Backend</td><td>Axios</td><td>Menghubungkan frontend dengan backend melalui HTTP request.</td></tr>
    <tr><td>Database</td><td>MySQL</td><td>Menyimpan data pengguna, bahan baku, dan riwayat pergerakan stok.</td></tr>
    <tr><td>Version Control</td><td>Git & GitHub</td><td>Mengelola versi kode dan kolaborasi pengembangan.</td></tr>
  </tbody>
</table>

### 2. Generative AI
| Tim | Komponen | Teknologi | Kegunaan |
|---|---|---|---|
| Fullstack | Frontend | React.js | Membangun antarmuka aplikasi web. |
| Fullstack | Frontend | Vite | Menjalankan development server dan proses build. |
| Fullstack | Frontend | Tailwind CSS | Mengatur styling dan tata letak antarmuka. |
| Fullstack | Backend | Node.js | Menjalankan lingkungan backend JavaScript. |
| Fullstack | Backend | Express.js | Membangun REST API untuk komunikasi frontend dan backend. |
| Fullstack | Backend | Axios | Menghubungkan frontend dengan backend melalui HTTP request. |
| Fullstack | Database | MySQL | Menyimpan data pengguna, bahan baku, dan riwayat pergerakan stok. |
| Fullstack | Version Control | Git & GitHub | Mengelola versi kode dan kolaborasi pengembangan. |
| Generative AI | Programming | Python | Mengembangkan layanan dan model AI. |
| Generative AI | Framework | FastAPI | Menyediakan REST API untuk layanan AI. |
| Generative AI | Forecasting | SARIMA | Memprediksi penjualan berdasarkan data historis. |
| Generative AI | Embedding | Embedding Model | Mengubah teks menjadi representasi vektor. |
| Generative AI | Vector Storage | Vector Database | Menyimpan embedding untuk pencarian informasi. |
| Generative AI | Language Model | Large Language Model (LLM) | Menghasilkan jawaban chatbot berdasarkan konteks. |
| Generative AI | Architecture | Retrieval-Augmented Generation (RAG) | Mengambil informasi sebagai konteks jawaban chatbot. |
| Data Science | Programming | Python | Bahasa pemrograman untuk pengolahan dan analisis data. |
| Data Science | Data Wrangling | Pandas | Membersihkan, mengolah, dan memanipulasi dataset. |
| Data Science | Data Processing | NumPy | Mendukung operasi numerik dan perhitungan data. |
| Data Science | Data Visualization | Matplotlib & Seaborn | Membuat visualisasi untuk analisis eksploratif. |
| Data Science | Exploratory Data Analysis | Pandas | Mengeksplorasi karakteristik dan pola dalam dataset. |
| Data Science | Feature Engineering | Pandas & NumPy | Membuat dan mentransformasikan fitur untuk kebutuhan model. |
| Data Science | Machine Learning | Scikit-learn | Membangun dan mengevaluasi model Random Forest Regressor. |
| Data Science | Model Serialization | Joblib | Menyimpan dan memuat model Machine Learning. |
| Data Science | Dashboard | React.js, Express.js, dan Axios | Menampilkan visualisasi, indikator bisnis, dan hasil forecasting melalui aplikasi web. |
| Data Science | Development Environment | Google Colab | Menjalankan notebook pengolahan data, analisis, dan pengembangan model. |

## Model Machine Learning

**Forecasting Jumlah Penjualan Produk 14 Hari Kedepan (SARIMA)**
- Download: https://drive.google.com/file/d/1XrVTnVoNjRQAuqKzlKTuDkxXu6d6fKRn/view?usp=sharing

**Forecasting Penjualan per Produk, November 2026 - Januari 2027 (Random Forest)**
- Download: https://drive.google.com/file/d/1FHqgZAshGBvc5hXU_rKjI3gVXyxwSOcY/view?usp=sharing

### Persiapan

    python -m venv .venv
    .venv\Scripts\activate          # Windows
    source .venv/bin/activate       # Mac/Linux
    pip install -r requirements.txt

### Load Model

#### 1. Forecasting Jumlah Penjualan Produk 14 Hari Kedepan (SARIMA)

```python
import gdown
import joblib

FILE = "GenAI_forecast_model_SARIMA.pkl"

gdown.download(id="1XrVTnVoNjRQAuqKzlKTuDkxXu6d6fKRn", output=FILE, quiet=False)

model = joblib.load(FILE)
print("Model berhasil di-load!")
print(model.forecast(14).round())   # prediksi 14 hari ke depan
```

#### 2. Forecasting Penjualan per Produk 3 Bulan Kedepan Periode November 2026 - Januari 2027 (Random Forest)

`RandomForestRegressor(n_estimators=50, random_state=42)`. Fitur inputnya:

| Fitur | Arti |
|-------|------|
| `Lag_1` | Penjualan 1 hari sebelumnya |
| `Lag_2` | Penjualan 2 hari sebelumnya |
| `Lag_3` | Penjualan 3 hari sebelumnya |
| `MA_3` | Rata-rata penjualan 3 hari terakhir |

```python
import gdown
import joblib

FILE = "DS_forecast_model_random_forest.pkl"

gdown.download(id="1FHqgZAshGBvc5hXU_rKjI3gVXyxwSOcY", output=FILE, quiet=False)

model = joblib.load(FILE)
print(model)   # RandomForestRegressor(n_estimators=50, random_state=42)

# urutan input: Lag_1, Lag_2, Lag_3, MA_3
hasil = model.predict([[10, 12, 8, 10]])
print("Hasil Prediksi:", hasil[0])   
```
