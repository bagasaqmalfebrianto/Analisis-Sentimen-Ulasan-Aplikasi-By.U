# 📊 Sentiment Analysis Aplikasi By.U

## 📌 Latar Belakang
Dalam era digital, ulasan pengguna pada platform seperti Google Play Store menjadi salah satu sumber informasi penting bagi perusahaan untuk memahami kepuasan, keluhan, dan harapan pelanggan. Aplikasi **By.U**, sebagai salah satu layanan digital telekomunikasi, memiliki banyak ulasan yang dapat dieksplorasi untuk mengetahui persepsi pengguna terhadap layanan yang diberikan.  
Melalui analisis sentimen, proyek ini bertujuan untuk menggali insight dari ulasan pengguna sehingga dapat membantu perusahaan dalam pengambilan keputusan dan peningkatan kualitas layanan.

---

## 🎯 Tujuan Proyek
1. Melakukan **web scraping** review aplikasi **By.U** dari Google Play Store.  
2. Melakukan **preprocessing teks** untuk membersihkan data ulasan.  
3. Melakukan **analisis sentimen** untuk mengklasifikasikan ulasan ke dalam kategori *positif*, *negatif*, atau *netral*.  
4. Melatih dan membandingkan performa **algoritma Machine Learning klasik** dan **Deep Learning (LSTM, CNN, GRU)**.  
5. Menyajikan hasil analisis dalam bentuk visualisasi dan metrik evaluasi model.  
6. Memberikan insight dari hasil analisis yang dapat digunakan untuk strategi perbaikan produk dan layanan.

---

## 📂 Dataset
- **Sumber Data**: Hasil scraping ulasan pengguna aplikasi **By.U** dari Google Play Store.  
- **Jumlah Data**: Ribuan ulasan yang terdiri dari teks ulasan, rating bintang, nama pengguna, dan tanggal ulasan.  
- **Fitur Utama**:
  - `user_name` : Nama pengguna yang memberikan ulasan.  
  - `review_text` : Isi ulasan pengguna.  
  - `rating` : Rating bintang (1–5).  
  - `date` : Tanggal ulasan dibuat.  

---

## 📖 Deskripsi Dataset
Dataset hasil scraping terdiri dari teks ulasan yang bervariasi, mulai dari singkat (1–2 kata) hingga panjang (lebih dari 3 kalimat).  
Distribusi rating juga bervariasi:
- **Rating 1–2** umumnya merepresentasikan sentimen negatif.  
- **Rating 3** cenderung netral.  
- **Rating 4–5** biasanya menggambarkan sentimen positif.  

---

## ⚙️ Algoritma yang Digunakan

### 🔹 Deep Learning
- **LSTM (Long Short-Term Memory)**  
  - Cocok untuk data sekuensial seperti teks ulasan.  
- **CNN (Convolutional Neural Network)**  
  - Digunakan untuk menangkap pola spasial kata pada ulasan.  
- **GRU (Gated Recurrent Unit)**  
  - Alternatif LSTM dengan struktur yang lebih ringan.  

---

## 🛠️ Teknik yang Digunakan
1. **Web Scraping**: Mengambil data ulasan dari Google Play Store.  
2. **Text Preprocessing**:  
   - Case folding (mengubah teks ke huruf kecil).  
   - Tokenization (memecah teks menjadi kata-kata).  
   - Stopword removal (menghapus kata-kata tidak penting).  
   - Stemming (mengubah kata ke bentuk dasarnya).  
3. **Feature Extraction**:  
   - TF-IDF (untuk algoritma klasik).  
   - Embedding Layer (Word2Vec / GloVe / Keras Embedding untuk deep learning).  
4. **Model Training & Evaluation**:  
   - Membagi dataset menjadi train dan test set.  
   - Melatih model ML klasik & DL (LSTM, CNN, GRU).  
   - Menggunakan metrik evaluasi seperti *accuracy*, *precision*, *recall*, dan *f1-score*.  
5. **Visualization**:  
   - Wordcloud untuk kata yang sering muncul.  
   - Grafik distribusi sentimen berdasarkan rating.  
   - Confusion Matrix untuk evaluasi model.  

---

## 📊 Hasil Eksperimen Model Deep Learning

| Model | Train Accuracy | Test Accuracy |
|-------|---------------|---------------|
| **CNN**  | 0.9567 | 0.9192 |
| **LSTM** | 0.9502 | 0.9155 |
| **GRU**  | 0.9429 | **0.9244** |

📌 **Insight**:  
- CNN mencapai akurasi training tertinggi (**95.67%**) dan juga stabil di test set (**91.92%**).  
- LSTM memberikan performa seimbang dengan **91.55%** test accuracy, cocok untuk data sekuensial.  
- GRU memiliki **test accuracy tertinggi (92.44%)**, menunjukkan bahwa model ini lebih efisien menangani dataset ulasan By.U dibanding LSTM.  

---

## 📌 Kesimpulan
Proyek ini menunjukkan bagaimana data ulasan dari Play Store dapat dimanfaatkan untuk menggali insight terkait kepuasan pengguna terhadap aplikasi **By.U**.  
Hasil perbandingan antara algoritma **Machine Learning klasik** dan **Deep Learning (LSTM, CNN, GRU)** memberikan gambaran model mana yang lebih efektif dalam memahami konteks bahasa alami pada ulasan pengguna.  
Secara umum, **GRU** menghasilkan performa terbaik pada data uji, sedangkan **CNN** unggul dalam training accuracy.
