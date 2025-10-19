# Capstone_Hacktiv8

# 📊 Capstone Project — AI Data Analytics: Amazon Fine Food Reviews

## 🪧 Title Project
**Analisis Ulasan Amazon Fine Food Menggunakan AI (IBM Granite LLM)**  
*Menggali Insight dari Review Pelanggan untuk Rekomendasi Strategis*

---

## 📝 Project Overview
Proyek ini bertujuan untuk:
- Menganalisis ribuan ulasan pelanggan pada produk makanan Amazon.  
- Menggunakan AI (IBM Granite LLM) untuk **klasifikasi topik** dan **summarization insight**.  
- Mengidentifikasi kategori masalah dominan dan titik kritis yang memengaruhi kepuasan pelanggan.  
- Menyusun **rekomendasi actionable** untuk perbaikan kualitas produk & layanan.

📌 Tahapan analisis:
1. **Data cleaning & preprocessing**
2. **Exploratory Data Analysis (EDA)**  
3. **Klasifikasi topik menggunakan IBM Granite** (Taste/Flavor, Price/Value, Packaging/Shipping, Health/Diet)
4. **Summarization insight** dari topik dominan
5. **Sentiment & score analysis**
6. **Actionable recommendation**

---

## 📂 Raw Dataset Link
Dataset publik yang digunakan:
👉 [Amazon Fine Food Reviews Dataset](https://www.kaggle.com/datasets/snap/amazon-fine-food-reviews)

- Format: `.csv`  
- Jumlah data mentah: ± 568.000 baris  
- Sampel yang dianalisis: 5.000 baris  
- Fitur utama:
  - `Text` — Isi ulasan pelanggan  
  - `Summary` — Ringkasan ulasan  
  - `Score` — Rating (1–5)  
  - `UserId`, `Id` — Metadata pengguna dan review

---

## 💡 Insight & Findings

1. 🧪 **Topik Dominan:**  
   - Kategori *“Taste/Flavor”* paling sering muncul → menunjukkan rasa produk adalah faktor reputasi terbesar.  
   - Namun rata-rata skornya hanya sekitar **3.85**, artinya banyak pelanggan memberikan umpan balik campuran (positif dan negatif).

2. 📦 **Topik Skor Terendah:**  
   - *“Packaging/Shipping”* memiliki skor terendah (**± 3.80**) → indikator kuat masalah operasional/logistik.

3. 🩺 **Ulasan Terpanjang:**  
   - Topik *“Health/Diet”* memiliki rata-rata panjang ulasan tertinggi (**± 527 karakter**) → pelanggan pada topik ini memberikan justifikasi mendalam, mengindikasikan opini yang sangat kuat.

4. 🤖 **Summarization Insight dari IBM Granite:**  
   - Model LLM meringkas 10 ulasan dominan “Taste/Flavor” menjadi poin kunci terkait keluhan dan pujian utama.  
   - Insight ini mendukung identifikasi akar masalah produk.

5. 📊 **Sentiment & Skor:**  
   - Skor rata-rata tertinggi berada di topik *Price/Value*.  
   - Namun topik dengan frekuensi tertinggi (Taste/Flavor) justru masih memiliki risiko reputasi besar.

---

## 🤖 AI Support Explanation

**Model:** `ibm-granite/granite-3.3-8b-instruct`  
**Platform:** Google Colab + Replicate API  

📌 **Fungsi AI dalam proyek ini:**
- **Classification:**  
  - Mengelompokkan review ke dalam topik:  
    `Taste/Flavor`, `Price/Value`, `Packaging/Shipping`, `Health/Diet`.  
- **Summarization:**  
  - Menyusun ringkasan insight dari 10 ulasan topik dominan.
- **Analysis Enhancement:**  
  - Membantu menemukan pola yang sulit terdeteksi dengan analisis manual saja.

💡 AI mempercepat analisis, menjaga konsistensi klasifikasi, dan menghasilkan insight yang siap pakai untuk pengambilan keputusan strategis.

---

## 🧰 Tech Stack
- 🐍 Python — Pandas, NumPy, Matplotlib, Seaborn, NLTK, scikit-learn  
- 🤖 IBM Granite LLM — via Replicate API  
- 📝 Google Colab Notebook  
- 📊 Exploratory Data Analysis (EDA) & AI Insight Generation

---

## 🏁 Conclusion & Recommendation

### ✅ Kesimpulan
- Topik **“Packaging/Shipping”** adalah risiko **paling akut** karena skor terendah.  
- Topik **“Taste/Flavor”** adalah risiko **frekuensi tertinggi** karena paling sering disebut.  
- Insight dari LLM memperkaya analisis dengan data kualitatif.

### 🎯 Rekomendasi Strategis
1. **Packaging & Shipping:**  
   - Audit proses pengemasan & pengiriman → target kurangi komplain 50% dalam 1 bulan.
2. **Product Development:**  
   - R&D perlu meninjau ulang formulasi rasa produk → banyak ulasan soal “terlalu manis / terlalu asin”.
3. **Customer Service Automation:**  
   - Gunakan model klasifikasi LLM sebagai sistem early warning → review bertopik “Packaging” otomatis masuk prioritas tinggi.

---

📌 *Notebook `.ipynb` ini berisi pipeline lengkap mulai dari data cleaning, NLP preprocessing, visualisasi EDA, AI classification & summarization hingga rekomendasi actionable.*
