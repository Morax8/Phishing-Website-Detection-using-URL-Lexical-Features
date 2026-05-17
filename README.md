# Phishing Website Detection using URL Lexical Features

## Team Members

| Nama | NIM |
|------|-----|
| Aditya Zianur Rahman Setiadi | 00000128409 |
| Keisha Aria Lai | 00000128606 |
| Shalomita Amanda Christy Lasamahu | 00000125861 |
| Widya Ayu Safitri | 00000127376 |
| Zahra Ariestya Sennova | 00000126847 |

## Project Overview

Proyek ini membangun sistem deteksi phishing berbasis URL menggunakan **lexical feature extraction** tanpa melihat konten halaman web. URL dianalisis secara karakter dan struktural untuk mengklasifikasikan apakah sebuah link berbahaya atau aman.

Selain model machine learning klasik, proyek ini juga mengimplementasikan dua model **deep learning character-level** (1D CNN dan Bidirectional GRU) yang memproses URL langsung sebagai urutan karakter tanpa feature engineering manual.

## Dataset

- **Source**: `dataset/malicious_phish.csv`
- **Jumlah data**: 651.191 URL
- **Kolom awal**: `url`, `type` (benign / phishing / defacement / malware)
- **Target**: Binary — `0` = benign, `1` = malicious (phishing + defacement + malware)
- **Balancing**: Undersampling kelas benign agar seimbang → **446.176 sampel final**
- **Split**: 80% train / 20% test (stratified)

## Feature Engineering

25 fitur leksikal diekstrak dari setiap URL, dibagi 3 kelompok:

**Fitur Dasar**
- `url_length`, `num_dots`, `num_hyphens`, `num_slashes`
- `has_at_symbol`, `has_ip_address`, `domain_length`

**Fitur Lanjutan**
- `entropy`, `digit_ratio`, `vowel_ratio`, `keyword_count`
- `num_equals`, `num_ampersand`, `num_question`
- `num_subdomains`, `suspicious_tld`, `path_length`
- `hex_ratio`, `double_slash`

**Fitur Tambahan**
- `is_https`, `num_special_chars`, `brand_in_path`, `brand_spoof`
- `max_consecutive_digits`, `tld_length`

## Models

### Classical Machine Learning

| Model | Preprocessing |
|-------|--------------|
| Logistic Regression | StandardScaler |
| Decision Tree | Raw features |
| Naive Bayes | StandardScaler |
| Random Forest | Raw features |
| XGBoost (GPU) | Raw features |

### Deep Learning (Character-level)

URL diencode sebagai urutan integer ASCII (max length 200) lalu diproses langsung oleh model tanpa feature engineering.

| Model | Arsitektur |
|-------|-----------|
| **1D CNN** | Embedding → 3× Conv1D+MaxPool → GlobalMaxPool → Dense+Dropout → Sigmoid |
| **Bidirectional GRU** | Embedding → BiGRU(64) → BiGRU(32) → Dense+Dropout → Sigmoid |

Kedua model dilatih dengan `EarlyStopping` dan `ReduceLROnPlateau`.

## Project Workflow

```
1. Data Understanding     → shape, null check, distribusi kelas
2. EDA                    → countplot, boxplot url_length, heatmap korelasi
3. Feature Engineering    → ekstraksi 25 fitur leksikal per URL
4. Data Preparation       → balancing, train/test split, StandardScaler
5. Modeling (Classical)   → LR, DT, NB, RF, XGBoost
6. Modeling (Deep Learning) → 1D CNN, Bidirectional GRU (character-level)
7. Evaluasi Classical     → Train vs Test, Gap chart, ROC Curve (RF & XGBoost)
8. Evaluasi Deep Learning → Train vs Test, Training curves, Gap chart, ROC Curve
```

## Evaluation Methodology

Setiap model dievaluasi dengan:

- **Classification Report** — precision, recall, F1-score per kelas
- **Confusion Matrix** — visualisasi heatmap
- **Train vs Test Accuracy** — tabel perbandingan + bar chart grouped
- **Overfitting Check** — Gap (Train − Test); merah jika > 5%
- **Training Curves** *(deep learning)* — accuracy & loss per epoch untuk train vs validation
- **ROC Curve + AUC** — kurva ROC dengan nilai AUC

## Files Structure

```
FinalProjectML/
├── README.md
├── phising_link_detector.ipynb        # Notebook utama
└── dataset/
    └── malicious_phish.csv
```

## Requirements

```
pandas
numpy
scikit-learn
xgboost
matplotlib
seaborn
keras
torch          # backend Keras (CUDA)
```

### Installation

```bash
pip install pandas numpy scikit-learn xgboost matplotlib seaborn keras torch
```

> Model deep learning menggunakan backend PyTorch via Keras. Untuk training dengan GPU, pastikan CUDA-compatible PyTorch sudah terinstall.

## How to Run

1. Install dependencies di atas
2. Letakkan `malicious_phish.csv` di folder `dataset/`
3. Buka `phising_link_detector.ipynb` di Jupyter Notebook / JupyterLab / VS Code
4. Jalankan cell dari atas ke bawah secara berurutan

> **Catatan**: Feature extraction untuk 651K URL membutuhkan beberapa menit. Training deep learning disarankan menggunakan GPU.

## Course Information

- **Mata Kuliah**: Machine Learning — Semester 4
- **Tipe**: Final Project

---

**Last Updated**: May 2026
