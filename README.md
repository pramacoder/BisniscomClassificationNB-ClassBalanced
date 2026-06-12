# Bisnis.com News Classification & PDTW Analysis

Proyek ini dibuat untuk menganalisis dan mengklasifikasikan dataset berita **Bisnis.com 2018** menggunakan notebook Jupyter. Struktur folder telah diatur dengan rapi agar memisahkan antara dataset mentah, kode notebook, dan dokumentasi lainnya.

---

## 📂 Struktur Folder Proyek

```text
bisniscom-analysis/
├── data/
│   └── bisniscom_2018.csv       # File dataset utama (41.4 MB)
├── notebooks/
│   └── Final_Project_PDTW.ipynb # Jupyter Notebook analisis utama
├── README.md                    # Dokumentasi proyek
└── requirements.txt             # Dependensi Python yang dibutuhkan
```

---

## ⚙️ Penyesuaian Kode Notebook (`Final_Project_PDTW.ipynb`)

Notebook asli yang dirancang untuk Google Colab awalnya mewajibkan Anda untuk mengunggah file dataset setiap kali runtime dijalankan menggunakan `files.upload()`.

Kami telah memperbarui sel pemuatan dataset agar lebih fleksibel:
1. **Lokal (Offline)**: Notebook akan otomatis mendeteksi file `bisniscom_2018.csv` yang ada di folder `data/` tanpa memunculkan widget upload.
2. **Google Colab (Online)**: Jika notebook diunggah kembali ke Google Colab dan file lokal tidak ditemukan, ia akan secara otomatis memunculkan widget upload `files.upload()` seperti semula.

---

## 🚀 Cara Menjalankan Secara Lokal

### 1. Prasyarat
Pastikan Anda sudah menginstal Python di sistem Anda.

### 2. Instalasi Dependensi
Buka terminal/PowerShell di folder root proyek ini (`bisniscom-analysis`), lalu jalankan perintah berikut untuk menginstal pustaka yang dibutuhkan:

```bash
pip install -r requirements.txt
```

### 3. Menjalankan Jupyter Notebook
Jalankan server Jupyter Notebook dengan perintah:

```bash
jupyter notebook
```
Kemudian, buka folder `notebooks/` dan jalankan file `Final_Project_PDTW.ipynb`.
