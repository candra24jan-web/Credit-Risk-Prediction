# 🏦 Credit Risk Prediction: Mitigating Non-Performing Loans (NPL) using Machine Learning

![Python Version](https://img.shields.io/badge/Python-3.8%2B-blue)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-Scikit--Learn-orange)
![Data Handling](https://img.shields.io/badge/Imbalanced%20Data-SMOTE-success)
![Status](https://img.shields.io/badge/Status-Active%20Learning%20%2F%20WIP-yellow)

> **🚧 Status Proyek: Work In Progress (Active Learning)**
> *Repositori ini adalah bagian dari portofolio perjalanan belajar saya menuju peran Data Science Intern. Saya menggabungkan fondasi pemrograman dan analisis statistik yang saya pelajari di bangku kuliah untuk memecahkan masalah bisnis nyata. Kode, eksplorasi fitur, dan metodologi di dalamnya akan terus saya perbarui dan optimalkan.*

---

## 📌 Latar Belakang Bisnis (Business Context)
Dalam industri perbankan, salah satu risiko finansial terbesar adalah **Kredit Macet / Non-Performing Loan (NPL)**. Menyetujui pinjaman kepada nasabah berisiko tinggi dapat mengakibatkan kerugian miliaran rupiah. Di sisi lain, menolak terlalu banyak nasabah yang sebenarnya memiliki profil kredit baik akan menghilangkan potensi pendapatan dari bunga pinjaman dan merusak pengalaman nasabah (*Customer Experience*).

## 🎯 Tujuan Proyek (Objective)
Proyek ini bertujuan untuk membangun model Machine Learning (Sistem *Credit Scoring*) yang mampu memprediksi apakah seorang nasabah berpotensi gagal bayar (`Bad_Tag = 1`) atau lancar (`Bad_Tag = 0`). 
Fokus utama dari evaluasi model ini bukan pada *Accuracy* semata, melainkan mengoptimalkan **Recall (menangkap sebanyak mungkin nasabah berisiko)** dengan menjaga keseimbangan **Precision (meminimalisir penolakan nasabah baik)**.

## 🛠️ Alur Kerja (Workflow & Methodology)
1. **Data Preprocessing & Cleansing:**
   - Menangani *Missing Values* (Imputasi data kosong pada kolom demografi dan finansial).
   - *Label Encoding / One-Hot Encoding* untuk mengubah data kategorik menjadi numerik.
   - *Feature Scaling* menggunakan `StandardScaler` agar algoritma tidak bias terhadap variabel dengan rentang angka besar.
2. **Penanganan Imbalanced Dataset:**
   - Karena proporsi target sangat timpang (97% Nasabah Baik vs 3% Nasabah Buruk), model awal mengalami bias ke kelas mayoritas.
   - Diimplementasikan teknik **SMOTE (Synthetic Minority Over-sampling Technique)** pada data *training* untuk menyeimbangkan kelas dan menajamkan sensitivitas model terhadap nasabah berisiko.
3. **Pemodelan (Modeling):**
   - *Baseline Model*: Logistic Regression.
   - *Main Model*: Random Forest Classifier (Dipilih untuk menangkap pola non-linear).

## 📊 Hasil Evaluasi & Keputusan Bisnis (Business Decision)
Model dievaluasi menggunakan data *testing* asli (tidak di-SMOTE) untuk merepresentasikan performa di dunia nyata.

* **Kecerdasan Umum Model (ROC-AUC): `0.77`** Model secara meyakinkan mampu membedakan pola nasabah baik dan buruk, jauh melampaui tebakan acak.

* **Eksperimen Trade-off Bisnis (Threshold Tuning):**
  Secara *default* (Threshold 50%), Random Forest sangat konservatif. Model hanya menangkap **21%** kredit macet. Untuk melindungi aset bank secara lebih agresif, dilakukan penyesuaian *Decision Threshold*:
  
  > Dengan menurunkan **Threshold menjadi 30%**, model berhasil melipatgandakan penangkapan nasabah berisiko hingga **Recall 49%**. Secara perhitungan nilai bisnis perbankan, menyelamatkan aset pokok dari tambahan kerugian kredit macet jauh lebih bernilai dibandingkan potensi kehilangan bunga dari *False Positives* (sedikit penurunan *Precision* menjadi 9%).

## 🚀 Langkah
