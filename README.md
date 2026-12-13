# Klasifikasi Kesehatan Tanaman Berdasarkan Parameter Lingkungan

Klasifikasi status kesehatan tanaman untuk mendukung pertanian di Kota Kendari menggunakan Ridge Classifier, SGD Classifier, Forward Chaining, dan Certainty Factor.

## Kelas
- Healthy
- Moderate Stress
- High Stress

## Dataset
Data publik Plant Health Data (Kaggle, oleh Ziya), 1.200 baris dan 14 kolom.

Fitur utama:
- Soil_Moisture
- Ambient_Temperature
- Soil_Temperature
- Chlorophyll_Content

## Metode
1. Pemeriksaan data dan pra-pemrosesan
2. Pembagian data latih dan uji 80:20 (stratified, random_state=42)
3. Standardisasi fitur untuk model machine learning
4. Pelatihan Ridge Classifier dan SGD Classifier
5. Sistem pakar berbasis aturan dengan Forward Chaining dan Certainty Factor
6. Evaluasi: confusion matrix, accuracy, precision, recall, dan F1-score

## Hasil (4 fitur, 240 data uji)

| Metode | Akurasi | Macro F1 |
|---|---|---|
| Ridge Classifier | 65,42% | 0,61 |
| SGD Classifier | 61,25% | 0,62 |
| Forward Chaining | 61,25% | 0,59 |
| Certainty Factor | 61,25% | 0,59 |

## Cara Menjalankan
1. Buka `Klasifikasi_Status_Tanaman.ipynb` di Google Colab.
2. Unggah file dataset `Dataset.csv`.
3. Pilih **Runtime > Run all**.

Pustaka: pandas, Matplotlib, seaborn, scikit-learn.

## Keterbatasan
- Akurasi masih rendah, terutama pada kelas Moderate Stress.
- 17 data uji tidak teridentifikasi oleh aturan pakar.
- Nilai CF belum divalidasi pakar pertanian.
- Sistem belum diuji dengan data lapangan dari Kendari.

Proyek ini tidak menggantikan penilaian petani atau pakar pertanian.

## Penulis
Isma Ayu, Program Studi Informatika, Universitas Halu Oleo
