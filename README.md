# Privacy-Preserving Machine Learning on COMPAS Dataset

Eksperimen dan analisis mengenai penerapan teknik privasi data pada *machine learning* menggunakan dataset **COMPAS Recidivism**[cite: 1]. Proyek ini mengevaluasi *trade-off* antara performa model (*utility*), keamanan privasi terhadap serangan, dan keadilan prediksi (*fairness*)[cite: 13, 17, 21].

## Tahapan Eksperimen
Eksperimen dibagi ke dalam 8 tahap pengujian[cite: 1, 4, 6, 8, 10, 12, 16, 20]:
1. **Baseline Model**: Klasifikasi menggunakan XGBoost standar sebagai pembanding awal (*benchmark*)[cite: 1, 3].
2. **Differential Privacy (DP)**: Penerapan *DP-Logistic Regression* menggunakan `diffprivlib` dengan variasi nilai *privacy budget* ($\epsilon$)[cite: 4].
3. **Federated Learning (FL)**: Simulasi pelatihan terdistribusi pada 5 institusi menggunakan algoritma *FedAvg*[cite: 6, 8].
4. **FL + Differential Privacy**: Penggabungan *Federated Learning* dengan penambahan *Gaussian noise* sebelum parameter dikirim ke server pusat[cite: 8].
5. **Privacy Attack Evaluation**: Pengujian kerentanan kebocoran data menggunakan *Membership Inference Attack* (MIA)[cite: 10, 12].
6. **Privacy-Utility Trade-off**: Analisis perbandingan akurasi dan skor kebocoran privasi dari seluruh metode[cite: 12, 13, 15].
7. **Fairness & Non-IID Simulation**: Evaluasi bias prediksi berdasarkan atribut sensitif pada kondisi distribusi data yang tidak merata (*Non-IID*)[cite: 16, 18, 20].
8. **Ablation Study**: Pengujian pengaruh parameter ($\epsilon$, jumlah *client*, *communication rounds*, dan *max depth*) terhadap kinerja dan efisiensi model[cite: 20, 21, 22].

## Ringkasan Hasil Utama
* **Baseline XGBoost** menghasilkan akurasi tertinggi (75.62%), namun memiliki risiko kebocoran privasi paling tinggi terhadap serangan MIA[cite: 4, 13].
* **Differential Privacy & Federated Learning** terbukti menekan skor *privacy leakage*, dengan konsekuensi sedikit penurunan pada akurasi model[cite: 12, 13].
* **Kombinasi FL + DP** memberikan perlindungan privasi terkuat, meskipun membutuhkan waktu konvergensi yang lebih fluktuatif[cite: 10, 13].

## Teknologi yang Digunakan
* **Bahasa**: Python
* **Library Utama**: `scikit-learn`, `xgboost`, `imbalanced-learn` (SMOTE), `diffprivlib`, `pandas`, `numpy`, `matplotlib`, `seaborn`[cite: 1, 4]
* **Environment**: Google Colab[cite: 1]

## Cara Menjalankan
1. Unduh file notebook (`.ipynb`) dari *repository* ini.
2. Buka menggunakan **Google Colab** atau **Jupyter Notebook**.
3. Pastikan *library* tambahan seperti `diffprivlib` sudah terpasang (`pip install diffprivlib`)[cite: 4].
4. Jalankan seluruh sel kode secara berurutan (dataset akan diunduh otomatis melalui URL repositori ProPublica)[cite: 1].
