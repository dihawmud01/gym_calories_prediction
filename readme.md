# Prediksi Langganan Deposito Berjangka Bank

Model klasifikasi untuk membantu tim pemasaran memprioritaskan nasabah dalam kampanye telemarketing deposito berjangka.

**Fokus proyek:** analisis perilaku kampanye, perbandingan enam algoritma klasifikasi, dan evaluasi model berdasarkan hasil pada data uji.

## Ringkasan Eksekutif

Kampanye telemarketing bank perlu mengalokasikan waktu agen secara efektif: hanya sebagian nasabah yang akhirnya berlangganan deposito. Proyek ini menggunakan data kampanye pemasaran bank untuk memprediksi apakah seorang nasabah akan berlangganan (`yes`/`no`), sehingga skor model dapat menjadi salah satu masukan untuk menyusun prioritas tindak lanjut.

Enam model dibandingkan pada holdout test set. **Random Forest** menghasilkan ROC-AUC tertinggi (**0,924**) dan precision tertinggi (**0,789**), tetapi recall-nya hanya **0,231**. Karena itu, model ini lebih sesuai sebagai baseline pemeringkatan prospek berpresisi tinggi daripada sebagai penyaring yang menangkap semua calon pelanggan. Hasil ini belum merupakan bukti dampak bisnis; threshold dan kebijakan kontak perlu diuji melalui pilot terkontrol.

## Dataset

Dataset berisi **45.211 observasi dan 17 kolom**. Target awal tidak seimbang: **39.922 nasabah tidak berlangganan (88,3%)** dan **5.289 berlangganan (11,7%)**. Setelah notebook menghapus outlier, data yang digunakan untuk pemodelan berjumlah **34.719 baris**; proporsi target pada data tersebut berubah menjadi **91,64% `no`** dan **8,36% `yes`**.

| Kolom       | Deskripsi                                                                                         |
| ----------- | ------------------------------------------------------------------------------------------------- |
| `age`       | Usia nasabah dalam tahun.                                                                         |
| `job`       | Jenis pekerjaan nasabah.                                                                          |
| `marital`   | Status perkawinan (`divorced` pada sumber mencakup cerai atau janda/duda).                        |
| `education` | Tingkat pendidikan.                                                                               |
| `default`   | Apakah nasabah memiliki kredit dalam status gagal bayar.                                          |
| `balance`   | Saldo rata-rata tahunan dalam euro.                                                               |
| `housing`   | Apakah nasabah memiliki pinjaman perumahan.                                                       |
| `loan`      | Apakah nasabah memiliki pinjaman pribadi.                                                         |
| `contact`   | Jenis komunikasi kontak terakhir pada kampanye saat ini.                                          |
| `day`       | Hari dalam bulan saat kontak terakhir dilakukan.                                                  |
| `month`     | Bulan saat kontak terakhir dilakukan.                                                             |
| `duration`  | Durasi kontak terakhir dalam detik.                                                               |
| `campaign`  | Jumlah kontak pada kampanye saat ini untuk nasabah tersebut, termasuk kontak terakhir.            |
| `pdays`     | Jarak hari sejak kontak dari kampanye sebelumnya; `-1` berarti belum pernah dihubungi sebelumnya. |
| `previous`  | Jumlah kontak sebelum kampanye saat ini.                                                          |
| `poutcome`  | Hasil kampanye pemasaran sebelumnya.                                                              |
| `y`         | Target: apakah nasabah berlangganan deposito berjangka (`yes`/`no`).                              |

Pemeriksaan notebook menunjukkan tidak ada nilai kosong. Dataset sumber berada di [`Dataset/`](./Dataset/), dan CSV dibaca menggunakan pemisah titik koma.

## Metodologi

1. **Pemeriksaan data dan EDA** — memeriksa tipe data, statistik deskriptif, nilai kosong, duplikasi, distribusi kategori dan target, serta distribusi fitur numerik.
2. **Pembersihan** — menghapus baris yang berada di luar batas IQR pada `age`, `balance`, `campaign`, atau `duration`. Proses ini mengurangi data dari 45.211 menjadi 34.719 baris.
3. **Pembagian data** — memisahkan fitur dan target, lalu membagi data secara acak menjadi 80% train dan 20% test (`random_state=42`).
4. **Preprocessing** — menerapkan `MinMaxScaler` pada fitur numerik (fit pada train saja), one-hot encoding pada kategori, lalu menyelaraskan kolom train dan test. Hasil akhirnya 42 fitur.
5. **Pemodelan dan tuning** — melatih Logistic Regression, Decision Tree, Random Forest, SVM, KNN, dan Naive Bayes. KNN dituning dengan RandomizedSearchCV 30 kandidat, 5-fold CV, dan scoring macro-F1. Random Forest dituning dengan 40 kandidat, 5-fold CV, dan scoring precision untuk kelas `yes`.
6. **Evaluasi** — membandingkan Accuracy, Precision, Recall, F1-Score, ROC-AUC, confusion matrix, dan kurva ROC pada test set.

Notebook **tidak menerapkan oversampling, undersampling, atau metode resampling lain** untuk mengatasi ketidakseimbangan target. Pembagian train-test juga tidak menggunakan stratifikasi.

## Perbandingan Model

Semua metrik di bawah dihitung pada test set; precision, recall, dan F1-Score menganggap `yes` sebagai kelas positif.

| Model                       |  Accuracy | Precision |    Recall |  F1-Score |   ROC-AUC |
| --------------------------- | --------: | --------: | --------: | --------: | --------: |
| Logistic Regression         |     0,929 |     0,674 |     0,305 |     0,420 |     0,900 |
| Decision Tree               |     0,903 |     0,426 |     0,426 |     0,426 |     0,687 |
| **Random Forest (tuned)**   | **0,930** | **0,789** |     0,231 |     0,358 | **0,924** |
| Support Vector Machine      |     0,928 |     0,694 |     0,257 |     0,375 |     0,892 |
| K-Nearest Neighbors (tuned) |     0,923 |     0,594 |     0,283 |     0,383 |     0,817 |
| Naive Bayes                 |     0,880 |     0,355 | **0,526** | **0,423** |     0,832 |

Random Forest dipilih sebagai model terbaik dalam notebook karena memiliki **ROC-AUC dan precision tertinggi** pada test set. Tuning memilih 300 pohon, `max_depth=20`, `min_samples_leaf=8`, `max_features=log2`, dan `class_weight=None`; precision rata-rata 5-fold CV adalah **0,768**. Pilihan ini bukan yang terbaik untuk semua tujuan: Naive Bayes mencatat recall dan F1-Score tertinggi. Recall Random Forest yang rendah berarti sebagian besar pelanggan yang benar-benar berlangganan tidak terdeteksi pada threshold default.

## Insight dan Rekomendasi Bisnis

- **Durasi kontak adalah fitur terpenting pada Random Forest**, disusul saldo, usia, hari kontak, hasil kampanye sebelumnya yang sukses, `pdays`, dan jumlah kontak pada kampanye saat ini. Feature importance menunjukkan kontribusi prediktif, bukan hubungan sebab-akibat.
- **Hasil sukses dari kampanye sebelumnya** termasuk sinyal penting. Pertimbangkan riwayat respons sebagai salah satu masukan untuk prioritas tindak lanjut, sambil menguji dampaknya pada kampanye baru.
- **Durasi kontak baru diketahui setelah percakapan berlangsung.** Karena itu, model saat ini tidak tepat digunakan apa adanya untuk memilih prospek sebelum panggilan. Buat dan evaluasi versi pre-call tanpa `duration` untuk pemeringkatan prospek; gunakan durasi hanya untuk analisis atau keputusan setelah kontak.
- **Jangan mengandalkan accuracy saja.** Target tidak seimbang, dan Random Forest melewatkan banyak pelanggan yang berlangganan pada threshold default. Uji threshold berdasarkan kapasitas agen, biaya kontak, dan trade-off precision-recall; bandingkan hasil dengan baseline.
- Jalankan pilot terkontrol dan pantau tingkat konversi inkremental, jumlah prospek yang terjangkau, biaya per langganan, serta performa antarsegmen. Tinjau penggunaan atribut demografis dan penerapan model sesuai kebijakan privasi dan fairness bank.
- Penghapusan outlier menghilangkan **10.492 baris** dan mengubah prevalensi target. Validasi ulang kebijakan ini—terutama batas usia IQR—agar nasabah valid tidak terbuang dan hasil evaluasi tetap mencerminkan populasi operasional.

## Struktur Repositori

```text
.
├── Dataset/
│   └── Banking Dataset - Marketing Target.csv
├── Banking Dataset - Marketing Target Deposito.ipynb
└── README.md
```

## Menjalankan Notebook

1. Clone repositori dan masuk ke direktori proyek.
2. Siapkan Python dan pasang dependensi notebook:

   ```bash
   python -m pip install pandas numpy matplotlib seaborn scikit-learn jupyter
   ```

3. Jalankan Jupyter dari direktori root agar path CSV relatif dapat ditemukan:

   ```bash
   jupyter notebook
   ```

4. Buka [notebook analisis](./Banking%20Dataset%20-%20Marketing%20Target%20Deposito.ipynb) dan jalankan sel secara berurutan.

Notebook memuat data dari `Dataset/Banking Dataset - Marketing Target.csv` dengan delimiter `;`.
