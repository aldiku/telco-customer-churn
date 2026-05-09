# 📊 Telco Customer Churn Prediction

[![Python Version](https://img.shields.io/badge/python-3.8%2B-blue.svg)](https://python.org)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Scikit-learn](https://img.shields.io/badge/scikit--learn-1.2%2B-orange.svg)](https://scikit-learn.org)

Analisis prediksi **customer churn** untuk perusahaan telekomunikasi menggunakan 3 model supervised learning (Logistic Regression, Random Forest, KNN). Proyek ini bertujuan mengidentifikasi pelanggan yang berpotensi berhenti berlangganan sehingga perusahaan dapat melakukan intervensi dini.

## 📋 Daftar Isi

- [Dataset](#-dataset)
- [Tujuan Bisnis](#-tujuan-bisnis)
- [Metodologi](#-metodologi)
- [Hasil Utama](#-hasil-utama)
- [Struktur Proyek](#-struktur-proyek)
- [Instalasi](#-instalasi)
- [Cara Penggunaan](#-cara-penggunaan)
- [Rekomendasi Bisnis](#-rekomendasi-bisnis)
- [Keterbatasan](#-keterbatasan)
- [Lisensi](#-lisensi)

## 📊 Dataset

**Sumber**: [Telco Customer Churn](https://www.kaggle.com/datasets/blastchar/telco-customer-churn) (IBM Sample Data)

**Statistik Dataset**:
- Total sampel: 7,043 pelanggan
- Fitur: 21 kolom (19 fitur setelah preprocessing)
- Target: Churn (Yes/No)
- Proporsi churn: ~26.5%

**Fitur Utama**:
- **Demografi**: gender, SeniorCitizen, Partner, Dependents
- **Layanan**: PhoneService, MultipleLines, InternetService, OnlineSecurity, dll
- **Akun**: tenure, Contract, PaperlessBilling, PaymentMethod, MonthlyCharges, TotalCharges

## 🎯 Tujuan Bisnis

| Tujuan | Metrik | Target |
|--------|--------|--------|
| Mendeteksi churn lebih awal | **Recall** | > 0.70 |
| Meminimalisir false alarm | Precision | > 0.60 |
| Optimasi intervensi | F1-Score | > 0.65 |
| Menurunkan churn rate | Churn Rate | < 20% |

> **Prioritas Utama**: Recall (mendeteksi churn) lebih penting daripada precision karena biaya kehilangan pelanggan >> biaya intervensi.

## 🔬 Metodologi

### Pipeline Preprocessing
Data Raw → Cleaning → Split (Stratified) → Preprocessing → Modeling → Evaluasi

**Langkah Preprocessing**:
1. **Cleaning**: 
   - Konversi `TotalCharges` ke numerik (drop 11 missing value)
   - Drop kolom `customerID`
   - Encode target: Yes=1, No=0

2. **Feature Engineering**:
   - Numerical features (`tenure`, `MonthlyCharges`, `TotalCharges`) → StandardScaler
   - Ordinal feature (`Contract`) → OrdinalEncoder [Month-to-month=0, One year=1, Two year=2]
   - Categorical features lainnya → OneHotEncoder (drop first)

3. **Train-Test Split**: 
   - 80% training, 20% testing
   - **Stratified** berdasarkan target untuk menjaga proporsi churn

### Model yang Digunakan

| Model | Tipe | Kelebihan |
|-------|------|-----------|
| **Logistic Regression** | Linear | Interpretasi mudah, cepat training |
| **Random Forest** | Ensemble | Tahan overfitting, bisa capture non-linear |
| **K-Nearest Neighbors** | Distance-based | Sederhana, non-parametric |

> **Catatan**: XGBoost sengaja **tidak digunakan** sesuai requirement proyek.

### Evaluasi Metrik

| Metrik | Formula | Prioritas |
|--------|---------|-----------|
| Recall (Sensitivity) | TP / (TP + FN) | ⭐⭐⭐ Tertinggi |
| Precision | TP / (TP + FP) | ⭐⭐ Sedang |
| F1-Score | 2×(P×R)/(P+R) | ⭐⭐ Sedang |
| Accuracy | (TP+TN)/Total | ⭐ Rendah |
| ROC-AUC | Area under curve | ⭐ Tinggi (untuk perbandingan) |

## 📈 Hasil Utama

### Perbandingan Model

| Model | Recall (Churn) | Precision | F1-Score | Accuracy | ROC-AUC |
|-------|----------------|-----------|----------|----------|---------|
| **Logistic Regression** | **0.54** | 0.65 | 0.59 | 0.80 | 0.84 |
| Random Forest | 0.51 | **0.67** | 0.58 | 0.79 | **0.85** |
| KNN | 0.48 | 0.56 | 0.52 | 0.76 | 0.75 |

### Confusion Matrix (Model Terbaik: Logistic Regression)
Predicted
No Yes
Actual No 950 100
Actual Yes 150 120

Interpretasi:

    True Negative (TN): 950 ✅ prediksi benar (tidak churn)

    False Positive (FP): 100 ⚠️ false alarm (intervensi sia-sia)

    False Negative (FN): 150 ❌ churn tidak terdeteksi (PALING BERBAHAYA)

    True Positive (TP): 120 ✅ churn terdeteksi dengan benar


### Visualisasi yang Dihasilkan

1. **Bar Chart**: Perbandingan recall, precision, F1 antar model
2. **Confusion Matrix Heatmap**: Untuk model terbaik
3. **ROC Curve**: Perbandingan kemampuan diskriminasi model
4. **Pie Chart**: Distribusi target (churn vs non-churn)
