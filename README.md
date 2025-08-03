# Prediksi Customer Churn Pelanggan Telekomunikasi

## 📝 Ringkasan Proyek
Proyek ini merupakan studi kasus *machine learning* untuk memprediksi *customer churn* (pelanggan yang berhenti berlangganan) pada sebuah perusahaan telekomunikasi. Mengingat biaya akuisisi pelanggan baru jauh lebih mahal daripada mempertahankan pelanggan yang ada, model ini bertujuan untuk secara proaktif mengidentifikasi pelanggan yang berisiko tinggi untuk *churn*, sehingga perusahaan dapat menargetkan mereka dengan program retensi yang efektif.

## 🔑 Temuan Utama dari Analisis Data
Analisis data eksplorasi (EDA) mengungkapkan beberapa faktor kunci yang sangat berpengaruh terhadap *churn*:
* **Jenis Kontrak:** Pelanggan dengan kontrak bulanan (`Month-to-month`) memiliki risiko *churn* **~15 kali lebih tinggi** dibandingkan pelanggan dengan kontrak dua tahun.
* **Masa Berlangganan (Tenure):** Pelanggan baru (tenure rendah) adalah kelompok yang paling rentan. Sebagian besar pelanggan yang *churn* melakukannya **sebelum 30 bulan** masa berlangganan.
* **Layanan Internet:** Pelanggan dengan layanan **Fiber Optic** menunjukkan tingkat *churn* yang lebih tinggi, kemungkinan besar karena kombinasi harga premium dan persaingan pasar yang ketat.

## 🛠️ Alur Kerja Proyek
Proyek ini dibangun mengikuti alur kerja *machine learning* yang sistematis:
1.  **Analisis Data Eksplorasi (EDA):** Memahami data dan menemukan *insight* awal.
2.  **Pra-pemrosesan Data:** Membersihkan data, melakukan *encoding* pada fitur kategorikal, dan membagi data menjadi set latih & uji secara proporsional (*stratified split*).
3.  **Pemodelan & Evaluasi:** Melatih dan membandingkan 6 model klasifikasi yang berbeda untuk mendapatkan *baseline* performa dan mengidentifikasi *overfitting*.
4.  **Hyperparameter Tuning:** Mengoptimalkan 3 model terbaik yang paling stabil menggunakan `RandomizedSearchCV` untuk menemukan performa puncaknya.
5.  **Kesimpulan:** Memilih model final dan memberikan rekomendasi bisnis berdasarkan hasil analisis.

## 📈 Hasil Akhir
Setelah melalui tahap optimasi, model **Gradient Boosting** terpilih sebagai model terbaik karena memberikan keseimbangan performa yang unggul secara keseluruhan.

### 🏆 Model Terbaik: Gradient Boosting
> * **Accuracy (Test Set):** 79.8%
> * **F1-Score (Test Set):** 0.7891
> * **ROC AUC Score:** 0.7048

### 🎯 Alternatif Strategis: Logistic Regression
> Model ini menjadi pilihan jika prioritas bisnis adalah menangkap sebanyak mungkin pelanggan yang akan *churn*, karena memiliki **Recall tertinggi (51.6%)**.

## 💻 Teknologi yang Digunakan
* **Python**
* **Pandas** (untuk manipulasi data)
* **Matplotlib** & **Seaborn** (untuk visualisasi data)
* **Scikit-learn** (untuk pemodelan dan evaluasi)
* **Jupyter Notebook** (sebagai lingkungan kerja)