# 🏢 Corporate Redundancy Detector

> **Sistem AI Cerdas untuk Mendeteksi dan Mencegah Redundansi Proyek Antar Departemen dalam Perusahaan**

Sistem AI Cerdas untuk Mendeteksi dan Mencegah Redundansi Proyek Antar Departemen dalam Perusahaan

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![License](https://img.shields.io/badge/License-MIT-green.svg)
![AI](https://img.shields.io/badge/AI-Sentence--Transformers-orange.svg)

## 📋 Daftar Isi

- [Gambaran Umum](#gambaran-umum)
- [Fitur Utama](#fitur-utama)
- [Arsitektur Sistem](#arsitektur-sistem)
- [Instalasi](#instalasi)
- [Cara Penggunaan](#cara-penggunaan)
- [Hasil Analisis](#hasil-analisis)
- [Teknologi yang Digunakan](#teknologi-yang-digunakan)
- [Kontribusi](#kontribusi)

## 🎯 Gambaran Umum

**Corporate Redundancy Detector** adalah sistem berbasis AI yang dirancang untuk membantu perusahaan mengidentifikasi dan mencegah redundansi proyek antar departemen. Sistem ini menggunakan teknologi *Natural Language Processing* dan *Machine Learning* untuk menganalisis deskripsi proyek dan mendeteksi kesamaan konten secara otomatis.

> ⚠️ **Catatan Implementasi**: Sistem ini menggunakan dataset Banking77 dari Hugging Face sebagai **contoh implementasi**. Dataset dan kategori dapat disesuaikan dengan industri dan kebutuhan spesifik perusahaan Anda.

### 🎨 Visualisasi Dashboard
![Heatmap Tabrakan Proyek](reports/heatmap_tabrakan.png)

### 📊 Cluster Analysis
![Cluster Plot Proyek](reports/cluster_plot.png)

## ✨ Fitur Utama

### 🔍 **Deteksi Redundansi Otomatis**
- Analisis semantik deskripsi proyek menggunakan *sentence transformers*
- Skor kesamaan proyek (0-1) untuk mengidentifikasi redundansi
- Threshold konfigurabel untuk sensitivitas deteksi (default: 0.75)

### 🏷️ **Klasifikasi Kategori Proyek**
- 77 kategori proyek banking yang telah dilatih
- Model AI yang terlatih menggunakan Banking77 dataset dari Hugging Face
- Format nama kategori yang mudah dibaca
- **🗃️ Dataset dapat disesuaikan** dengan industri perusahaan Anda
- Contoh kategori: activate_my_card, age_limit, apple_pay_or_google_pay, dll.

### 📈 **Visualisasi Interaktif**
- **Heatmap Tabrakan**: Memvisualisasikan konflik proyek antar departemen
- **Cluster Plot**: Menampilkan sebaran kedekatan proyek dalam ruang 2D
- Analisis PCA untuk reduksi dimensi visualisasi

### 🏢 **Manajemen Multi-Departemen**
- Sistem basis data internal untuk menyimpan informasi proyek
- Tracking departemen, judul proyek, dan kategori
- Konfirmasi pengguna untuk proyek redundan

## 🏗️ Arsitektur Sistem

```
┌─────────────────────────────────────────────────────────┐
│                    INPUT LAYER                         │
│  ┌─────────────────┐  ┌─────────────────────────────┐  │
│  │  Deskripsi      │  │     Informasi               │  │
│  │  Proyek         │  │     Departemen              │  │
│  └─────────────────┘  └─────────────────────────────┘  │
└─────────────────────────────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────┐
│               AI PROCESSING LAYER                       │
│  ┌─────────────────┐  ┌─────────────────────────────┐  │
│  │  Sentence       │  │     Semantic                │  │
│  │  Transformer    │  │     Similarity               │  │
│  │  (all-MiniLM)   │  │     Analysis                 │  │
│  └─────────────────┘  └─────────────────────────────┘  │
└─────────────────────────────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────┐
│                CLASSIFICATION LAYER                     │
│  ┌─────────────────┐  ┌─────────────────────────────┐  │
│  │  Banking77      │  │     Redundancy              │  │
│  │  Categories     │  │     Detection               │  │
│  │  (77 labels)    │  │     (Threshold > 0.75)      │  │
│  └─────────────────┘  └─────────────────────────────┘  │
└─────────────────────────────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────┐
│                OUTPUT & VISUALIZATION                   │
│  ┌─────────────────┐  ┌─────────────────────────────┐  │
│  │  Kategori       │  │     Visualisasi              │  │
│  │  Proyek         │  │     Heatmap & Cluster        │  │
│  └─────────────────┘  └─────────────────────────────┘  │
└─────────────────────────────────────────────────────────┘
```

## 🚀 Instalasi

### Prerequisites
- Python 3.8 atau lebih baru
- pip package manager

### Langkah Instalasi

1. **Clone repository ini**
```bash
git clone <repository-url>
cd corporate-redundancy-detector
```

2. **Buat virtual environment**
```bash
python -m venv venv

# Windows
venv\Scripts\activate

# Linux/Mac
source venv/bin/activate
```

3. **Install dependencies**
```bash
pip install -r requirements.txt
```

4. **Jalankan Jupyter Notebook**
```bash
jupyter notebook
```

5. **Buka file analisis**
Buka `notebooks/redundancy_analysis.ipynb` di browser Anda

## 📖 Cara Penggunaan

### 1. **Menjalankan Analisis**

```python
# Jalankan cell-cell di Jupyter Notebook secara berurutan
# Sistem akan memuat model AI dan dataset Banking77
```

### 2. **Input Proyek Baru**

```python
# Sistem akan meminta input:
# - Nama Departemen
# - Deskripsi Proyek
```

### 3. **Hasil Analisis**

Sistem akan menampilkan:
- **Kategori Proyek** yang terdeteksi dari Banking77
- **Skor Redundansi** dengan proyek existing
- **Konfirmasi** untuk proyek redundan
- **Visualisasi** (jika minimal 2 proyek tersimpan)

### 4. **Contoh Output**

```
🔍 Analisis AI: Proyek ini masuk kategori: 'activate_my_card'

⚠️ PERINGATAN REDUNDANSI! (Skor: 0.82)
Proyek serupa sudah ada: 'Sistem Aktivasi Kartu Digital'
Oleh Departemen: IT

Tetap simpan? (y/n): n
❌ Proyek dibatalkan.
```

### 5. **Konfigurasi Dataset dan Kategori**

**Dataset Banking77 (Contoh):**
- Sistem saat ini menggunakan dataset Banking77 dari Hugging Face
- 77 kategori proyek banking yang telah terlatih
- Dataset ini sebagai **contoh implementasi** saja

**Menyesuaikan dengan Industri Anda:**

1. **Ganti File Kategori**
   ```python
   # Edit file: data/banking77_labels.py
   # Ganti array BANKING_LABELS dengan kategori perusahaan Anda
   COMPANY_LABELS = [
       "pengembangan_website",
       "aplikasi_mobile", 
       "analisis_data",
       "sistem_keamanan",
       # ... kategori lainnya
   ]
   ```

2. **Latih Model Sendiri** (Optional)
   ```python
   # Untuk hasil optimal, latih model dengan data perusahaan Anda
   from sentence_transformers import SentenceTransformer, losses
   from transformers import TrainingArguments, Trainer
   ```

3. **Dataset Custom**
   ```python
   # Ganti dataset Hugging Face dengan data internal
   dataset = load_dataset("your_company_dataset")
   ```

## 📊 Hasil Analisis

### 📈 Heatmap Tabrakan Proyek
![Heatmap](reports/heatmap_tabrakan.png)

**Penjelasan:**
- Memvisualisasikan tingkat kesamaan proyek antar departemen
- Warna merah menunjukkan tingkat kesamaan tinggi (potensi redundansi)
- Membantu mengidentifikasi departemen dengan proyek yang bertabrakan

### 🎯 Cluster Plot Proyek
![Cluster Plot](reports/cluster_plot.png)

**Penjelasan:**
- Proyeksi 2D dari embedding proyek menggunakan PCA
- Proyek yang berdekatan memiliki konten serupa
- Membantu melihat pola dan kelompok proyek dalam organisasi

## 🛠️ Teknologi yang Digunakan

| Teknologi | Versi | Deskripsi |
|-----------|-------|-----------|
| **Python** | 3.8+ | Bahasa pemrograman utama |
| **sentence-transformers** | Latest | Model AI untuk semantic similarity |
| **pandas** | Latest | Manipulasi dan analisis data |
| **scikit-learn** | Latest | Machine learning dan PCA |
| **matplotlib** | Latest | Visualisasi data |
| **seaborn** | Latest | Visualisasi statistik |
| **torch** | Latest | Framework deep learning |
| **datasets** | Latest | Library untuk dataset Banking77 dari Hugging Face |

## 📁 Struktur Proyek

```
corporate-redundancy-detector/
├── .gitignore                 # Git ignore rules
├── requirements.txt           # Python dependencies
├── README.md                  # Dokumentasi proyek
├── data/
│   └── banking77_labels.py   # Label kategori Banking77
├── notebooks/
│   └── redundancy_analysis.ipynb  # Analisis utama
└── reports/
    ├── heatmap_tabrakan.png   # Laporan heatmap
    └── cluster_plot.png       # Laporan cluster plot
```

## 🎯 Roadmap Pengembangan

- [ ] **Dashboard Web Interface** - Interface web yang lebih user-friendly
- [ ] **Database Integration** - Integrasi dengan database perusahaan
- [ ] **API Development** - REST API untuk integrasi sistem lain
- [ ] **Custom Categories** - Kategori khusus untuk industri tertentu
- [ ] **Real-time Monitoring** - Monitoring redundansi secara real-time
- [ ] **Advanced Analytics** - Analisis lebih mendalam dengan insights

## 🏆 Keunggulan Sistem

1. **AI-Powered**: Menggunakan state-of-the-art transformer models
2. **User-Friendly**: Interface yang mudah digunakan
3. **Visual**: Memberikan insight melalui visualisasi yang informatif
4. **Configurable**: Threshold dan parameter dapat disesuaikan
5. **Comprehensive**: Analisis mendalam dengan multiple metrics

## 🤝 Kontribusi

Kontribusi sangat diterima! Silakan:

1. Fork repository ini
2. Buat branch untuk feature baru (`git checkout -b feature/AmazingFeature`)
3. Commit perubahan (`git commit -m 'Add some AmazingFeature'`)
4. Push ke branch (`git push origin feature/AmazingFeature`)
5. Buka Pull Request

## 📄 Lisensi

Proyek ini dilisensikan di bawah MIT License - lihat file [LICENSE](LICENSE) untuk detail.

## 📞 Dukungan

Jika Anda memiliki pertanyaan atau butuh bantuan, silakan:

- Buat issue di repository
- Hubungi tim pengembangan
- Baca dokumentasi tambahan

---

**Dibuat dengan ❤️ untuk efisiensi perusahaan yang lebih baik**

*Corporate Redundancy Detector - Mengoptimalkan Inovasi, Mencegah Duplikasi*