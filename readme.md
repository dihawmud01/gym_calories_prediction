# Prediksi Kalori yang Terbakar Saat Berolahraga

Model regresi untuk memperkirakan jumlah kalori yang terbakar selama sesi latihan gym berdasarkan karakteristik anggota dan aktivitas olahraga.

**Fokus proyek:** exploratory data analysis, penerapan Multiple Linear Regression, interpretasi koefisien, evaluasi multikolinearitas menggunakan Variance Inflation Factor (VIF), dan pengukuran performa model pada data uji.

## Ringkasan Eksekutif

Memperkirakan pengeluaran kalori selama aktivitas olahraga dapat membantu memahami hubungan antara karakteristik individu, intensitas latihan, dan energi yang digunakan. Proyek ini menggunakan Gym Members Exercise Dataset untuk membangun model regresi yang memprediksi jumlah kalori terbakar (`Calories_Burned`) berdasarkan karakteristik anggota gym dan aktivitas latihan.

Analisis dimulai dengan pemeriksaan data dan Exploratory Data Analysis (EDA), kemudian dilanjutkan dengan pembangunan model Multiple Linear Regression. Salah satu perhatian utama dalam pemodelan adalah multikolinearitas, yaitu kondisi ketika variabel independen memiliki hubungan linear yang kuat satu sama lain. Pemeriksaan VIF digunakan untuk mengevaluasi kondisi tersebut sebelum menentukan fitur akhir.

Pada evaluasi menggunakan test set, model menghasilkan **R² sebesar 0,9718**, MAE sebesar **35,35 kcal**, dan RMSE sebesar **45,38 kcal**. Hasil ini menunjukkan bahwa model mampu menjelaskan sebagian besar variasi kalori terbakar pada data uji. Namun, performa tersebut tetap perlu dipahami dalam konteks karakteristik dataset dan asumsi regresi linear.

## Dataset

Dataset yang digunakan adalah **Gym Members Exercise Dataset**, yang diperoleh dari Kaggle.

Dataset awal terdiri dari **973 observasi dan 15 kolom**. Setiap baris merepresentasikan data anggota gym beserta karakteristik fisik dan aktivitas latihan mereka.

Target pemodelan adalah `Calories_Burned`, yaitu jumlah kalori yang terbakar selama sesi latihan.

| Kolom | Deskripsi |
|---|---|
| `Age` | Usia anggota gym dalam tahun. |
| `Gender` | Jenis kelamin anggota. |
| `Weight (kg)` | Berat badan dalam kilogram. |
| `Height (m)` | Tinggi badan dalam meter. |
| `Max_BPM` | Detak jantung maksimum selama aktivitas. |
| `Avg_BPM` | Rata-rata detak jantung selama aktivitas. |
| `Resting_BPM` | Detak jantung saat istirahat. |
| `Session_Duration (hours)` | Durasi sesi latihan dalam jam. |
| `Calories_Burned` | Jumlah kalori yang terbakar; variabel target. |
| `Workout_Type` | Jenis latihan yang dilakukan. |
| `Fat_Percentage` | Persentase lemak tubuh. |
| `Water_Intake (liters)` | Konsumsi air dalam liter. |
| `Workout_Frequency (days/week)` | Frekuensi latihan dalam satu minggu. |
| `Experience_Level` | Tingkat pengalaman anggota gym. |
| `BMI` | Body Mass Index atau indeks massa tubuh. |

## Metodologi

1. **Pemeriksaan data dan EDA** — memeriksa struktur dataset, tipe data, statistik deskriptif, distribusi variabel, serta hubungan antara fitur dan target `Calories_Burned`. Analisis visual digunakan untuk memahami pola data dan karakteristik aktivitas latihan.

2. **Persiapan data** — menentukan variabel target dan fitur kandidat, serta memeriksa kesesuaian tipe data dan karakteristik setiap variabel sebelum pemodelan.

3. **Analisis multikolinearitas** — menggunakan Variance Inflation Factor (VIF) untuk mengidentifikasi fitur yang memiliki hubungan linear kuat dengan fitur lainnya. Hasil pemeriksaan menunjukkan bahwa `BMI` memiliki VIF sebesar **63,92**, sedangkan `Experience_Level` memiliki VIF sebesar **5,20** dan korelasi sebesar **0,84** dengan `Workout_Frequency`.

4. **Feature selection** — menghapus `BMI` karena multikolinearitas yang sangat tinggi akibat keterkaitannya secara matematis dengan berat dan tinggi badan. `Experience_Level` juga dihapus karena memiliki hubungan kuat dengan `Workout_Frequency`. Model akhir menggunakan **10 prediktor numerik**.

5. **Pembagian data** — membagi dataset menjadi training set sebesar 80% dan testing set sebesar 20%, dengan `random_state=42`.

6. **Pemodelan** — membangun model Multiple Linear Regression untuk mempelajari hubungan linear antara fitur independen dan jumlah kalori yang terbakar.

7. **Evaluasi model** — mengukur performa menggunakan R², MAE, MSE, RMSE, dan MAPE. Selain itu, koefisien regresi dianalisis untuk memahami arah dan besarnya perubahan prediksi ketika suatu variabel independen berubah.

## Evaluasi Model

Model dievaluasi menggunakan data uji yang tidak digunakan selama proses pelatihan.

| Metrik | Hasil |
|---|---:|
| R² Score | **0,9718** |
| MAE | **35,35 kcal** |
| MSE | **2.059,27** |
| RMSE | **45,38 kcal** |
| MAPE | **4,11%** |

**Interpretasi:**

- **R² sebesar 0,9718** menunjukkan bahwa model dapat menjelaskan sekitar 97,18% variasi target pada data uji.
- **MAE sebesar 35,35 kcal** berarti rata-rata selisih absolut antara hasil prediksi dan nilai aktual sekitar 35,35 kcal.
- **RMSE sebesar 45,38 kcal** menunjukkan besarnya kesalahan prediksi dengan penalti lebih besar terhadap kesalahan yang tinggi.
- **MAPE sebesar 4,11%** menggambarkan rata-rata kesalahan persentase absolut prediksi terhadap nilai aktual.

Secara keseluruhan, hasil evaluasi menunjukkan performa prediksi yang baik pada testing set. Meskipun demikian, hasil ini belum membuktikan bahwa model akan memiliki performa serupa pada populasi anggota gym atau kondisi latihan yang berbeda.

## Interpretasi Koefisien dan Hubungan Variabel

Model Multiple Linear Regression menghasilkan koefisien yang menggambarkan perubahan nilai prediksi `Calories_Burned` ketika suatu fitur meningkat satu satuan, dengan fitur lainnya dianggap tetap.

Beberapa koefisien model:

| Variabel | Koefisien | Interpretasi |
|---|---:|---|
| `Session_Duration` | +686,95 | Penambahan durasi latihan satu jam berkaitan dengan kenaikan prediksi kalori sebesar sekitar 686,95 kcal, dengan fitur lain tetap. |
| `Height` | +95,87 | Kenaikan tinggi badan satu meter berkaitan dengan kenaikan prediksi kalori sebesar sekitar 95,87 kcal, dengan fitur lain tetap. |

Koefisien regresi menunjukkan hubungan prediktif dalam model, bukan hubungan sebab-akibat. Besarnya koefisien juga dipengaruhi oleh satuan pengukuran masing-masing fitur sehingga tidak dapat dibandingkan secara langsung tanpa mempertimbangkan skalanya.

## Contoh Prediksi

Model digunakan untuk memperkirakan jumlah kalori yang terbakar berdasarkan profil latihan tertentu.

Salah satu contoh input yang digunakan:

| Variabel | Nilai |
|---|---:|
| Age | 25 |
| Gender | Female |
| Weight | 70 kg |
| Workout Type | Strength |
| Session Duration | 1,5 jam |

Hasil prediksi yang ditampilkan dalam proyek:

**Estimasi kalori terbakar: 1.117,42 kcal**

Nilai tersebut merupakan contoh hasil prediksi untuk profil latihan yang diberikan, bukan jaminan jumlah kalori aktual yang akan terbakar oleh setiap individu dengan karakteristik serupa.

## Insight dan Kesimpulan

- **Durasi latihan merupakan salah satu faktor penting dalam model.** Koefisien `Session_Duration` menunjukkan hubungan positif dengan jumlah kalori yang diprediksi.
- **Multikolinearitas perlu diperhatikan sebelum membangun model regresi.** Fitur `BMI` dihapus karena VIF yang sangat tinggi, sedangkan `Experience_Level` dihapus karena memiliki korelasi kuat dengan frekuensi latihan.
- **Pemilihan fitur membantu menyederhanakan model.** Model akhir menggunakan 10 prediktor numerik setelah evaluasi multikolinearitas.
- **Model menghasilkan performa yang baik pada data uji.** R² sebesar 0,9718 menunjukkan kemampuan model dalam menjelaskan variasi target pada data yang dievaluasi.
- **Hasil prediksi bukan hubungan kausal.** Model menunjukkan pola hubungan dalam dataset dan tidak membuktikan bahwa perubahan satu variabel secara langsung menyebabkan perubahan jumlah kalori terbakar.

## Teknologi yang Digunakan

| Teknologi | Penggunaan |
|---|---|
| Python | Bahasa pemrograman utama. |
| Pandas | Manipulasi dan analisis data. |
| NumPy | Operasi numerik. |
| Matplotlib | Visualisasi data. |
| Seaborn | Visualisasi statistik. |
| Scikit-learn | Pembangunan dan evaluasi model regresi. |

## Struktur Repositori

```text
.
├── dataset/
│   └── gym_members_exercise_tracking.csv
├── notebooks/
│   └── linear_regression.ipynb
└── README.md
```

## Menjalankan Notebook

1. Clone repositori dan masuk ke direktori proyek.

2. Siapkan Python dan instal dependensi:

```bash
python -m pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

3. Jalankan Jupyter Notebook dari direktori root:

```bash
jupyter notebook
```

4. Buka notebook analisis:

[`linear_regression.ipynb`](./notebooks/linear_regression.ipynb)

5. Jalankan seluruh sel notebook secara berurutan untuk mengikuti proses analisis data, pemeriksaan multikolinearitas, pembangunan model, hingga evaluasi dan prediksi.

---

**Project Type:** Supervised Machine Learning — Regression  
**Algorithm:** Multiple Linear Regression  
**Target Variable:** `Calories_Burned`  
**Dataset:** Gym Members Exercise Dataset