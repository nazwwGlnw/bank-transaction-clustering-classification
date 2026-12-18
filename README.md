# Bank Transaction Clustering & Classification

Proyek *machine learning* akhir untuk kelas *Belajar Machine Learning untuk Pemula* (Dicoding). Proyek ini menggabungkan pendekatan **unsupervised learning** (*clustering*) untuk membuat label pada dataset transaksi tanpa label, lalu melanjutkannya dengan **supervised learning** (klasifikasi) untuk memprediksi kelas dari transaksi baru.

## 📌 Alur Kerja Proyek
1. **Clustering (Unsupervised Learning):** Menganalisis dan mengelompokkan data transaksi untuk menghasilkan label/kelas.
2. **Penggabungan Data:** Menyatukan label hasil *clustering* ke dalam dataset asli.
3. **Klasifikasi (Supervised Learning):** Melatih model klasifikasi menggunakan dataset yang sudah berlabel untuk memprediksi kelas berdasarkan fitur yang ada.

## 📂 Dataset
Dataset yang digunakan adalah versi modifikasi dari *Bank Transaction Dataset for Fraud Detection* (Kaggle) yang disediakan khusus oleh Dicoding untuk submission ini.

## 📊 Ringkasan Analisis & Metode
*(Isi bagian ini sesuai dengan eksperimen yang kamu lakukan di notebook)*

### 1. Clustering
- **Metode yang digunakan:** *(misal: K-Means Clustering / dll)*
- **Alasan penggunaan:** *(jelaskan singkat kenapa pilih metode itu)*
- **Hasil yang didapat:** *(misal: jumlah cluster optimal yang terbentuk dan interpretasi singkat karakteristik tiap cluster)*

### 2. Klasifikasi
- **Metode yang digunakan:** *(misal: Random Forest / Decision Tree / dll)*
- **Alasan penggunaan:** *(jelaskan singkat alasan pemilihan algoritma)*
- **Hasil yang didapat:** *(cantumkan metrik evaluasi utama, misal: Akurasi, Precision, Recall, atau F1-Score)*

## 📁 Struktur Repositori
- `notebook_clustering.ipynb` — Notebook proses EDA, *preprocessing*, hingga pelabelan (*clustering*).
- `notebook_klasifikasi.ipynb` — Notebook proses pelatihan dan evaluasi model klasifikasi.
- `README.md` — Dokumentasi proyek.

## 🚀 Cara Menjalankan
1. *Clone* repositori ini:
   ```bash
   git clone [https://github.com/nazzwwGlnw/bank-transaction-clustering-classification.git](https://github.com/username-kamu/nama-repo-kamu.git)
