# XLM-RoBERTa untuk NER Dokumen Medis

Project ini mengimplementasikan model **Named Entity Recognition (NER)** menggunakan XLM-RoBERTa untuk ekstraksi entitas dari dokumen medis berbahasa Indonesia.

## Fitur

Sistem ini mampu mengenali dan mengklasifikasi 5 jenis entitas medis:
- **ADDR** - Alamat pasien
- **DATE** - Tanggal (pemeriksaan, diagnosis, dll)
- **ID** - Nomor identitas (medical records, patient ID, dll)
- **NAME** - Nama pasien/dokter
- **PII** - Personally Identifiable Information

## Performa Model

Model terbaik mencapai:
- **F1-Score**: 0.826
- **Precision**: 0.87
- **Recall**: 0.85
- **Hyperparameter optimal**:
  - Learning Rate: 2e-05
  - Batch Size: 8
  - Epochs: 10

## Struktur Project

```
├── baseline tanpa finetuning.ipynb    # Evaluasi baseline model
├── training basemodel.ipynb           # Training model dasar
├── training gridsearch fix.ipynb      # Hyperparameter tuning
└── Dokumentasi/
    ├── tuning_summary.csv             # Hasil grid search
    ├── classification_report_best_model.txt
    ├── confusion_matrix_best_model.png
    └── parallel_coordinates_plot.html
```

## Performa per Entitas

| Entitas | Precision | Recall | F1-Score |
|---------|-----------|--------|----------|
| DATE    | 0.95      | 0.94   | 0.94     |
| ID      | 0.71      | 0.98   | 0.83     |
| NAME    | 0.81      | 0.56   | 0.66     |
| PII     | 0.57      | 0.88   | 0.69     |
| ADDR    | 0.45      | 0.88   | 0.60     |

## Penggunaan

Lihat notebook-notebook untuk:
1. **baseline tanpa finetuning.ipynb** - Menjalankan model tanpa fine-tuning
2. **training basemodel.ipynb** - Training model dasar
3. **training gridsearch fix.ipynb** - Melakukan hyperparameter tuning

## Dependencies

- transformers
- torch
- scikit-learn
- pandas
- numpy

---
*Last updated: 2024*
