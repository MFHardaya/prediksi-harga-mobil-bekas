# 🚗 Prediksi Harga Mobil Bekas Toyota (Random Forest Regression)

Proyek penelitian tugas akhir (Skripsi) untuk memprediksi estimasi harga pasar mobil bekas merek **Toyota** di pasar Inggris (mata uang Poundsterling / £) menggunakan algoritma **Random Forest Regression** dan optimasi *hyperparameter* dengan **RandomizedSearchCV**.

## 📊 Dataset & Feature Engineering
- **Sumber Dataset**: [Toyota Used Car Listing (Kaggle)](https://www.kaggle.com/datasets/mysarahmadbhat/toyota-used-car-listing) — terdiri dari **6.738 baris data** listing penjualan mobil bekas Toyota.
- **Fitur Utama yang Digunakan**:
  - `model`: Varian/model mobil Toyota (contoh: GT86, Yaris, Corolla, RAV4, dll.)
  - `Years Old`: Usia kendaraan hasil *feature engineering* dari kolom tahun produksi (`year`)
  - `transmission`: Jenis transmisi (Manual, Automatic, Semi-Auto)
  - `mileage`: Jarak tempuh kendaraan (odometer)
  - `fuelType`: Jenis bahan bakar (Petrol, Hybrid, Diesel, dll.)
- **Target Prediksi**: `price` (Harga jual mobil bekas dalam satuan £).

## 🛠️ Metodologi & Tahapan Pemodelan
1. **Exploratory Data Analysis (EDA) & Data Cleaning**: Inspeksi distribusi harga, korelasi antar-fitur, penanganan duplikasi, serta seleksi fitur paling berpengaruh.
2. **Feature Engineering & Encoding**: Transformasi variabel tahun menjadi usia mobil (`Years Old`) serta encoding fitur kategorikal (`model`, `transmission`, `fuelType`).
3. **Model Training (`Scikit-Learn`)**: Pelatihan model baseline menggunakan **Random Forest Regressor**.
4. **Hyperparameter Tuning (`RandomizedSearchCV`)**: Pencarian kombinasi parameter optimal (*n_estimators*, *max_depth*, *min_samples_split*, dll.) untuk memaksimalkan generalisasi model.

## 📈 Hasil Evaluasi Model

| Tahap Pemodelan | R² Score | Tingkat Kesesuaian Prediksi |
| :--- | :---: | :---: |
| **Baseline Random Forest Regressor** | `0.9390` | **93,90%** |
| **Tuned Random Forest (`RandomizedSearchCV`)** | **`0.9391`** | **93,91%** |

Optimasi menggunakan `RandomizedSearchCV` berhasil meningkatkan performa model hingga mencapai akurasi kesesuaian harga prediksi sebesar **93,91%** terhadap harga pasar aktual.

## 📂 Struktur File
- `prediksi_harga_mobil_bekas_toyota_MFHardaya.ipynb`: Jupyter Notebook lengkap berisi alur pembersihan data, *feature engineering*, pelatihan model, *hyperparameter tuning*, hingga pengujian prediksi.

---
© 2026 — MFHardaya. All Rights Reserved.
