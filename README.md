# Segmentasi Pelanggan Grosir dengan Clustering

## Anggota Kelompok

| Nama | NIM | Peran | Tugas |
|---|---|---|---|
| Muhammad Syifaai Ulin Nuha | 25523214 | Ketua | Perumusan masalah, preprocessing |
| Bima Gusti Ramadhan | 25523261 | Anggota | EDA |
| Muchamad Adi Prasetyo | 25523259 | Anggota | Pemodelan dan evaluasi |
| Almer Dafa Maulana | 25523206 | Anggota | Pemodelan dan evaluasi |
| Ilham Aji Kusuma | 25523172 | Anggota | Profil cluster dan kesimpulan |

## Dataset

[Wholesale Customers, UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/292/wholesale+customers): 440 baris, 6 fitur numerik digunakan.

## Tujuan

Mengelompokkan pelanggan grosir berdasarkan pola belanja tahunan untuk membantu promosi, pengelolaan stok, dan pengiriman.

## Metode

- K-Means
- Hierarchical Clustering (Ward)
- Evaluasi: Silhouette Score dan Davies-Bouldin Index

## Hasil

K-Means dengan 2 cluster menjadi model terbaik:

1. Pembeli Produk Segar & Beku
2. Pembeli Kebutuhan Pokok & Deterjen

## Cara Menjalankan

Buka `Segmentasi_Pelanggan_Clustering.ipynb` di Google Colab, lalu pilih **Runtime → Run all**.
