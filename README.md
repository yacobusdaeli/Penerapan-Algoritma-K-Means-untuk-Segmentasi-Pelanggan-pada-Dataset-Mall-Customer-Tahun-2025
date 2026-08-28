# Penerapan Metode Clustering Menggunakan Algoritma K-Means untuk Segmentasi Pelanggan pada Dataset Mall Customer Tahun 2025


<img width="1600" height="1146" alt="clustering" src="https://github.com/user-attachments/assets/8be7b71d-a845-4032-a675-f5648f596994" />

1. Data understanding
Dataset : customers.csv
Kolom penting :
= Gender
- Age
- Annual Income (k$)
- Spending Score (1-100)

Tujuannya untuk memahami karakteristik pelanggan menjadi hal penting untuk meningkatkan efektivitas strategi pemasaran dan loyalitas pelanggan. Dengan banyaknya variasi perilaku belanja, perusahaan membutuhkan cara untuk mengelompokkan pelanggan berdasarkan kesamaan karakteristik mereka agar promosi dan layanan yang diberikan lebih tepat sasaran.


2. Data Collection
Data yang didapatkan berasal dari Kaggle.

3. Data Cleaning and Preparation
yang kita lakukan adalah :
- Hapus kolom data yang tidak relevan / tidak dibutuhkan.
- Encoode kolom data

4. Modelling
kita pilih untuk X yaitu kolom Annual Income (Pengeluaran) dan kolom Spending Score (Skor untuk pengeluaran customer).
Kita gunakan elbow method untuk menentukan k yang akan nantinya kita akan pakai dalam K-means.

<img width="909" height="590" alt="image" src="https://github.com/user-attachments/assets/99f0415b-b643-48c4-8852-2a7ae3994e70" />

Pada gambar diatas menunjukkan, stagnansi pada titik 5.

Kita akan menggunakan K-means dengan K = 5.

5. Visualisasi

<img width="1066" height="789" alt="image" src="https://github.com/user-attachments/assets/981877f0-886c-484a-bd01-dbc1b504c524" />


Maka didapatkan kesimpulan bahwa : 
# 📌 Makna Tiap Cluster
**1. Cluster 1 (Merah) 🔴**

Pendapatan sedang, pengeluaran sedang

Pelanggan tipe “average spender” — stabil dalam pengeluaran, tidak terlalu hemat dan tidak boros.

**2. Cluster 2 (Biru) 🔵**

Pendapatan tinggi, pengeluaran tinggi

Segmen pelanggan premium — loyal dan sering berbelanja.

Cocok untuk diberikan program loyalitas atau produk eksklusif.

**3. Cluster 3 (Hijau) 🟢**

Pendapatan rendah, pengeluaran tinggi

Pelanggan yang impulsif, suka berbelanja meskipun pendapatan terbatas.

Perlu pendekatan promo diskon atau cashback agar tetap loyal.

**4. Cluster 4 (Oranye) 🟠**

Pendapatan tinggi, pengeluaran rendah

Kelompok hemat — punya daya beli besar tapi jarang berbelanja.

Potensi untuk ditingkatkan melalui strategi promosi personalisasi.

**5. Cluster 5 (Ungu) 🟣**

Pendapatan rendah, pengeluaran rendah

Pelanggan hemat dan sensitif terhadap harga.


## 📑 Kesimpulan
Bahwa metode clustering ini digunakan untuk menyesuaikan strategi pemasaran berdasarkan tipe spending pelanggan.


Link Google Collab 📎: 
- https://colab.research.google.com/drive/1zezE7d0r0J0Ljy6hvOJqpH41OGJalxsL?usp=sharing
