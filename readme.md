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
