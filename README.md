# SMOTE dan LightGBM

Repositori ini berisi notebook eksperimen untuk klasifikasi data dengan LightGBM dan penanganan ketidakseimbangan kelas menggunakan SMOTE. Isi notebook berkembang di beberapa branch: mulai dari pemuatan dan pembersihan data, eksplorasi data, pemilihan fitur dan target, pelatihan model, tuning parameter, hingga evaluasi. Sejumlah branch juga menyimpan model, encoder label, daftar fitur, atau dataset hasil pengolahan.

## Isi repositori

- `SMOTELightBGM_V1.ipynb` adalah notebook utama yang tersedia pada branch `main`.
- Notebook dengan nama seperti `smotelightbgm_v2.ipynb` atau `SMOTELightBGM_V2.ipynb` berisi iterasi eksperimen lanjutan pada branch tertentu.
- Berkas `.pkl` yang ada pada sebagian branch merupakan artefak eksperimen, misalnya model LightGBM, label encoder, dan fitur terpilih.
- Beberapa branch menyertakan berkas CSV yang digunakan atau dihasilkan dalam eksperimen. Dataset tidak tersedia pada semua branch; sesuaikan lokasi dan nama berkas input di notebook sebelum menjalankannya.

Notebook dapat memuat tahap pembersihan data, analisis eksploratif, pembagian data latih dan uji, SMOTE, pelatihan LightGBM, tuning parameter termasuk Optuna, serta evaluasi seperti akurasi, F1-score, classification report, dan confusion matrix. Tahap dan jumlah fitur berbeda antarversi.

## Ringkasan branch

| Branch | Isi dan fokus |
| --- | --- |
| `main` | Notebook utama `SMOTELightBGM_V1.ipynb`. Branch ini tidak menyertakan artefak model tersimpan. |
| `hasil-1` | Eksperimen hyperparameter tuning LightGBM. Menyertakan `model_lgbm_v1.pkl`, `label_encoder.pkl`, dan `selected_features.pkl`. |
| `hasil-2` | Eksperimen model temporal dengan 8 fitur. Menyertakan `model_lgbm_temporal_8_final.pkl`, `selected_features_8.pkl`, dan `label_encoder.pkl`. |
| `hasil-3` | Versi awal notebook untuk alur eksperimen klasifikasi, termasuk pemuatan, pembersihan, dan eksplorasi data. |
| `hasil-4` | Notebook `SMOTELightBGM_V2.ipynb`, berisi eksperimen LightGBM V2 hingga tahap penentuan fitur dan target. |
| `hasil-5` | Dua variasi notebook V1: `SMOTELightBGM_V1.ipynb` dan `smotelightbgm_v1.ipynb`. |
| `hasil-6` | Iterasi notebook dengan pemilihan 18 fitur. |
| `hasil-7` | Iterasi notebook dengan pemilihan 16 fitur. |
| `hasil-8` | Iterasi notebook dengan pemilihan 15 fitur. |
| `hasil-9` | Eksperimen Optuna hingga 50 percobaan; catatan branch menyebut model tersimpan menggunakan hasil tuning 30 percobaan. Menyertakan `model_lgbm_v2.pkl`, `label_encoder.pkl`, dan `selected_features.pkl`. |
| `hasil-10` | Iterasi tuning yang mencakup versi 19 fitur, kemudian diperbarui ke versi 9 fitur. Menyertakan notebook V1 dan V2. |
| `hasil-11` | Eksperimen 14 fitur. Menyertakan `smotelightbgm_v2.ipynb`, `model_lgbm_v2_14.pkl`, `label_encoder.pkl`, dan `selected_features.pkl`. |
| `hasil-12` | Mengubah eksperimen 19 fitur menjadi 17 fitur setelah dua fitur kosong dikeluarkan. Menyertakan notebook 17 fitur serta artefak model yang bernama `model_lgbm_v2_14.pkl`; periksa kecocokan artefak dengan notebook sebelum digunakan. |
| `hasil-13-(Retrained)` | Pelatihan ulang versi 17 fitur dan pengujian tambahan pada data Hydra saja serta data benign saja. Menyertakan `lightgbm_model_v3.pkl`, `label_encoder_v3.pkl`, dan `selected_features_v3.pkl`. |
| `hasil-14-(retrained-sementara)` | Eksperimen sementara untuk pembersihan data benign. Catatan branch menyebut dataset benign saat itu masih keliru, sehingga hasilnya perlu diverifikasi sebelum dipakai. |
| `hasil-15-(Retrained)` | Pelatihan ulang model 14 fitur dengan Optuna hingga 50 percobaan. Menyertakan model, encoder, fitur terpilih versi tuned, notebook, serta `benign_dataset_14_features.csv` dan `ssh_bruteforce_real14.csv`. |
| `hasil-16-(Retrained-lagi)` | Iterasi pelatihan ulang model 14 fitur. Snapshot branch berisi notebook `smotelightbgm_v2.ipynb`. |
| `hasil-17-(Retrained-gabungan)` | Eksperimen 14 fitur dengan data benign real yang digabungkan dengan dataset CIC, dan data SSH real saja. Snapshot branch berisi notebook V1 dan V2. |

## Catatan penggunaan

Setiap branch merupakan snapshot eksperimen yang berbeda, bukan jaminan bahwa seluruh notebook dan artefak dapat dipertukarkan. Gunakan notebook dan artefak dari branch yang sama, periksa nama serta urutan fitur yang diharapkan model, dan pastikan dataset input tersedia. Angka evaluasi yang tercetak di notebook berlaku untuk proses dan pembagian data pada eksperimen tersebut, bukan jaminan performa pada data lain.
