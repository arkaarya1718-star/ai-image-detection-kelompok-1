Proyek penelitian oleh **Kelompok 1** (Departemen Informatika, Universitas Multimedia Nusantara):
- Damar Al Fadillah
- Jayyid Jiddan
- Ilham Satrio
- Marceillo Arkana Satya H
- Satrio Dzaky Santoso


Studi ini membandingkan empat arsitektur deep learning untuk klasifikasi biner gambar **AI-generated** vs. **Real** pada dataset seimbang berisi **2.997 gambar** (1.499 AI, 1.498 Real):
- **EfficientNet-B0** (Frozen & Partial Fine-Tuning)
- **ViT-B/16** (Frozen & Partial Fine-Tuning)
- **VGG16** (Frozen)
- **Custom CNN** (4-block, trained from scratch)


| Model | Val Acc | Test Acc | Macro F1 |
| :--- | :---: | :---: | :---: |
| EfficientNet-B0 (Frozen) | 90.83% | 87.33% | 0.87 |
| VGG16 (Frozen) | 89.26% | 87.33% | 0.87 |
| ViT-B/16 (Frozen) | 90.38% | 86.00% | 0.86 |
| Custom CNN | 88.59% | 82.22% | 0.82 |
| **EfficientNet-B0 (Fine-Tuned)** | **96.64%** | **93.33%** | **0.93** |
| ViT-B/16 (Fine-Tuned) | 91.95% | — | — |


- `Kelompok_1_Final.ipynb` — Notebook lengkap (EDA, duplicate check, shortcut learning check, preprocessing, training, fine-tuning, dan evaluasi).
