# 🫀 Prediksi Risiko Hipertensi Menggunakan LightGBM dengan Class Weight Balancing dan RandomizedSearchCV

## 📌 Abstrak

Hipertensi merupakan penyakit kronis dengan prevalensi yang terus meningkat dan menjadi faktor risiko utama penyakit kardiovaskular seperti penyakit jantung dan stroke. Tantangan utama dalam pengembangan model prediksi adalah adanya ketidakseimbangan data serta potensi data leakage yang dapat menurunkan reliabilitas model.

Penelitian ini mengusulkan penggunaan algoritma **Light Gradient Boosting Machine (LightGBM)** untuk membangun model prediksi risiko hipertensi yang akurat, stabil, dan bebas bias. Pendekatan yang digunakan meliputi **preprocessing yang tepat (setelah train-test split)**, **class weight balancing**, serta **optimasi hyperparameter menggunakan RandomizedSearchCV dengan 10-fold cross-validation**.

Hasil eksperimen menunjukkan bahwa model LightGBM mencapai performa terbaik dengan **accuracy 99,69%**, **precision 99,88%**, **recall 99,64%**, **F1-score 99,76%**, dan **ROC-AUC 0,99989**. Selain itu, interpretabilitas model dianalisis menggunakan **SHAP**, yang menunjukkan bahwa faktor utama risiko hipertensi adalah massa tubuh, aktivitas fisik, dan tekanan darah.

---

## 🎯 Kata Kunci

Class Weight Balancing, Hipertensi, LightGBM, RandomizedSearchCV, Preprocessing, SHAP

---

## 🧠 Tujuan Penelitian

* Membangun model prediksi risiko hipertensi yang akurat dan stabil
* Mengatasi masalah **class imbalance** tanpa data sintetis
* Mencegah **data leakage** dalam proses machine learning
* Meningkatkan interpretabilitas model menggunakan SHAP

---

## 📊 Dataset

Dataset yang digunakan adalah:

**Hipertension Arterial Mexico Dataset**
📌 Sumber: Kaggle
🔗 [https://www.kaggle.com/datasets/frederickfelix/hipertensin-arterial-mxico](https://www.kaggle.com/datasets/frederickfelix/hipertensin-arterial-mxico)

**Karakteristik dataset:**

* Total data: 4363
* Jumlah fitur: 36
* Tidak ada missing value
* Tidak ada duplikasi data
* Terdapat ketidakseimbangan kelas (class imbalance)

---

## ⚙️ Metodologi

Penelitian ini menggunakan kerangka kerja **CRISP-DM**, yaitu:

1. Business Understanding
2. Data Understanding
3. Data Preparation
4. Modeling
5. Evaluation

---

## 🧪 Algoritma yang Digunakan

* Logistic Regression (baseline linear model)
* Random Forest (ensemble bagging)
* LightGBM (ensemble boosting - model utama)

---

## ⚖️ Penanganan Imbalance Data

Menggunakan:

```python
class_weight = "balanced"
```

✔ Tidak menggunakan SMOTE / ADASYN
✔ Tidak membuat data sintetis
✔ Menjaga distribusi data asli

---

## 🔧 Hyperparameter Tuning

Menggunakan:

* RandomizedSearchCV
* 10-Fold Stratified Cross Validation
* n_iter = 50

Contoh parameter LightGBM:

* n_estimators
* learning_rate
* max_depth
* num_leaves
* subsample
* colsample_bytree

---

## 📈 Hasil Evaluasi Model

| Model               | Accuracy | Precision | Recall | F1-Score |
| ------------------- | -------- | --------- | ------ | -------- |
| LightGBM            | 0.9969   | 0.9988    | 0.9964 | 0.9976   |
| Random Forest       | 0.9954   | 0.9976    | 0.9953 | 0.9964   |
| Logistic Regression | 0.8686   | 0.8963    | 0.9006 | 0.8985   |

✔ LightGBM menjadi model terbaik

---

## 📊 Interpretasi Model (SHAP)

Fitur paling berpengaruh:

* massa_corporal (BMI)
* actividad_total (aktivitas fisik)
* tension_arterial (tekanan darah)
* colesterol_total
* trigliserida

---

## 📁 Struktur Repository

```
├── notebook.ipynb
├── dataset.csv
├── README.md
```

---

## 🚀 Cara Menjalankan Project

```bash
git clone https://github.com/username/repo-name.git
cd repo-name
pip install -r requirements.txt
jupyter notebook
```

---

## 📌 Kesimpulan

Model **LightGBM + Class Weight Balancing + RandomizedSearchCV** berhasil menghasilkan performa tinggi dengan ROC-AUC mendekati 1. Model juga menunjukkan kemampuan generalisasi yang baik serta interpretabilitas yang jelas melalui SHAP.

---

## 👨‍💻 Penulis

Moch. Andri Setiawan
Sistem Informasi – Universitas Nusantara PGRI Kediri

---

## 📌 Catatan

Penelitian ini berfokus pada:

* Pencegahan data leakage
* Class imbalance handling tanpa oversampling
* Model interpretability (Explainable AI)

---
