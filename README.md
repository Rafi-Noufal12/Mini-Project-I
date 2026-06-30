Proyek ini merupakan bagian dari **Mini Project I Pelatihan Data Science di PPKD Jakarta Barat** yang bertujuan untuk menganalisis sifat fisikokimia senyawa kimia dan membangun model berbasis *Machine Learning* untuk memprediksi tingkat kelarutan suatu zat di dalam air (LogS).

## 👤 Identitas Pemilik
* **Nama:** Rafi Noufal Dwi Sutrisno
* **Peran:** Data Scientist / Machine Learning Engineer

---

## 📌 Penjelasan Dataset & Parameter
Dataset yang digunakan berisi informasi fisikokimia dari berbagai senyawa molekul yang ditujukan untuk memprediksi nilai **LogS** (logaritma kelarutan air dalam mol/L). Berikut adalah penjelasan fitur (deskriptor) yang digunakan:

1. **MolLogP (Octanol-Water Partition Coefficient):** Mengukur kecenderungan senyawa untuk berikatan dengan minyak/lemak (hidrofobik) dibandingkan dengan air (hidrofilik).
2. **MolWt (Molecular Weight):** Berat molekul dari senyawa kimia.
3. **NumRotatableBonds:** Jumlah ikatan tunggal di dalam molekul yang dapat berputar secara bebas.
4. **AromaticProportion:** Proporsi bagian molekul yang memiliki struktur cincin aromatik.
5. **LogS (Target):** Nilai logaritma kelarutan zat di dalam air. Semakin kecil nilainya, senyawa tersebut semakin sulit larut.

*Sumber data:* [Delaney Solubility Dataset](https://raw.githubusercontent.com/dataprofessor/data/refs/heads/master/delaney_solubility_with_descriptors.csv)

---

## 🛠️ Alur Proyek (Project Workflow)

### 1. Data Cleaning & Exploratory Data Analysis (EDA)
* Melakukan pengecekan *missing values* (tidak ditemukan data kosong pada dataset).
* Mengidentifikasi dan menghapus data duplikat.
* Analisis statistik deskriptif awal untuk memahami distribusi komponen data fisikokimia.

### 2. Modeling & Hyperparameter Tuning
* Membangun arsitektur pemodelan regresi menggunakan algoritma 
**Linear Regression**
* Menggunakan multiple linear regresi sederhana
**Random Forest Regressor**.
* Melakukan optimasi parameter menggunakan **RandomizedSearchCV** untuk menemukan kombinasi parameter terbaik demi meminimalkan *error* prediksi.

### 3. Evaluasi Model
Model dievaluasi menggunakan matriks performa regresi standar:
* **R-squared ($R^2$ Score):** Mengukur seberapa baik variasi target dapat dijelaskan oleh fitur.
* **Mean Absolute Error (MAE):** Rata-rata kesalahan absolut dari hasil prediksi.
* **Mean Squared Error (MSE):** Rata-rata kuadrat kesalahan untuk mengukur penalti dari *error* yang besar.
* **Root Mean Squared Error (MSE):** Nilai rata-rata kesalahan untuk mengukur penalti dari *error* yang besar.
---

## 💻 Tech Stack yang Digunakan
* **Bahasa Pemrograman:** Python
* **Library Analisis Data:** `pandas`, `numpy`, `scipy`
* **Library Visualisasi:** `matplotlib`, `seaborn`
* **Library Machine Learning:** `scikit-learn` (,RandomForestRegressor, RandomizedSearchCV, Metrics)