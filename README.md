# 📊 Perbandingan Model IndoBERT dan Bi-LSTM untuk Analisis Sentimen Ulasan Pilkada DKI 2017

## 📌 Deskripsi Proyek

Proyek ini bertujuan untuk membandingkan kinerja dua pendekatan pemodelan teks, yaitu:
- **Bi-LSTM (Bidirectional Long Short-Term Memory)**: Model RNN klasik yang populer untuk tugas NLP.
- **IndoBERT (Bahasa Indonesia BERT)**: Model transformator pra-latih yang dioptimalkan untuk Bahasa Indonesia.

Kedua model digunakan untuk melakukan **analisis sentimen terhadap data ulasan publik pada Pilkada DKI Jakarta tahun 2017**, yang diklasifikasikan ke dalam sentimen **positif** dan **negatif**.

## 📁 Struktur File

- `IndoBERT_vs_Bi_LSTM.ipynb` – Notebook utama berisi preprocessing data, pemodelan, pelatihan, evaluasi, dan perbandingan hasil.

## 🧰 Teknologi yang Digunakan

- Python
- TensorFlow / Keras
- HuggingFace Transformers
- Scikit-learn
- Pandas, NumPy, Matplotlib
- IndoBERT (`indobenchmark/indobert-base-p1`)

## 🧪 Langkah-Langkah dalam Notebook

1. **Load dan eksplorasi dataset**
2. **Preprocessing**:
   - Pembersihan teks (hapus simbol, URL, emoji, dll.)
   - Tokenisasi dan padding
3. **Modeling**:
   - Arsitektur Bi-LSTM dengan embedding
   - Fine-tuning IndoBERT
4. **Pelatihan dan Evaluasi**:
   - Split data (train/test)
   - Confusion matrix, akurasi, F1-score
5. **Perbandingan Kinerja**

## 📊 Hasil Evaluasi

| Model      | Akurasi | Precision | Recall | F1-Score |
|------------|---------|-----------|--------|----------|
| Bi-LSTM    | ~xx.xx% |     -     |   -    |    -     |
| IndoBERT   | ~xx.xx% |     -     |   -    |    -     |

> *Catatan: Silakan buka notebook untuk melihat hasil akurasi dan metrik evaluasi sebenarnya.*

## ▶️ Cara Menjalankan

1. **Clone repository atau unggah notebook ke Google Colab**.
2. Pastikan Anda telah menginstal dependensi berikut:
   ```bash
   pip install transformers tensorflow scikit-learn pandas matplotlib
