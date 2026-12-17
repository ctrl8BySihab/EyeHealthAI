<div align="center">

# 👁️ EyeHealthAI

### Multi-Class Retinal Disease Classification from OCT Images
**A CNN & Transformer benchmark with a novel Hybrid 3D-CNN + ViT architecture and Explainable AI**

[![Paper](https://img.shields.io/badge/Paper-IEEE%20Xplore-00629B?logo=ieee&logoColor=white)](https://ieeexplore.ieee.org/document/11504285)
[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![PyTorch](https://img.shields.io/badge/PyTorch-2.x-EE4C2C?logo=pytorch&logoColor=white)](https://pytorch.org/)
[![Flet](https://img.shields.io/badge/App-Flet-02569B?logo=flutter&logoColor=white)](https://flet.dev/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

**📄 Published on IEEE Xplore: [ieeexplore.ieee.org/document/11504285](https://ieeexplore.ieee.org/document/11504285)**

<img width="900" alt="EyeHealthAI desktop app" src="https://github.com/user-attachments/assets/40ad4cc7-b9c5-4242-aa23-a361c718fa85" />

</div>

---

## ✨ Highlights

- **8 retinal conditions:** AMD, CNV, CSR, DME, DR, Drusen, Macular Hole and Normal, trained on 24,000 OCT B-scans.
- **7 architectures benchmarked:** InceptionV3, EfficientNet-B0, ResNet18, VGG16, ViT-B/16, Swin Transformer and our hybrid model.
- **Novel Hybrid 3D-CNN + ViT:** combines ViT's global context with 3D-CNN features from a pseudo-volume, reaching **91.68% test accuracy**.
- **Explainable AI:** EigenCAM heatmaps show which retinal regions drive each prediction.
- **Augmentation study:** every baseline is trained with and without data augmentation.
- **Desktop app:** a Flet GUI for clinician-style use, with patient records, prediction, heatmap and CSV history.

---

## 🏅 Results (test set, 2,800 images)

| Rank | Model | Basic Acc. | Augmented Acc. | Size (MB) |
| :--: | :--- | :--: | :--: | :--: |
| 🥇 | **Hybrid 3D-CNN + ViT (ours)** | **91.68%** | n/a | 328.38 |
| 🥈 | Vision Transformer (ViT-B/16) | 87.89% | 85.96% | 328.43 |
| 🥉 | ResNet18 | 83.04% | 72.93% | 42.65 |
| 4 | Swin Transformer | 82.29% | 79.79% | 105.00 |
| 5 | EfficientNet-B0 | 82.18% | 77.46% | 15.33 |
| 6 | VGG16 | 80.86% | 76.43% | 512.29 |
| 7 | InceptionV3 | 75.07% | 70.07% | 92.95 |

> **Insight:** augmentation helped none of the six baselines here. It cost the strong models the most (ResNet18 lost 10 points, ViT 2). This suggests the base dataset is already clean and varied, so augmentation needs careful tuning.

<p align="center">
  <img src="assets/hybrid_confusion_matrix.png" width="620" alt="Confusion matrix of the Hybrid 3D-CNN + ViT model" />
</p>

---

## 🧠 Method: Hybrid 3D-CNN + ViT

```mermaid
flowchart LR
    A[OCT B-scan] --> B[ViT-B/16<br/>ImageNet-pretrained, frozen]
    A --> C[Pseudo-3D volume<br/>original · flip · rotate · contrast]
    C --> D[Lightweight 3D-CNN]
    B -- 768-d global features --> E[Concat]
    D -- 64-d local / depth features --> E
    E --> F[MLP head<br/>256 → 8 classes]
```

1. **ViT branch:** a frozen ViT-B/16 uses self-attention to capture global context in the 2D scan.
2. **3D-CNN branch:** the scan becomes a 4-slice pseudo-volume (original, horizontal flip, 10° rotation and contrast boost). A small 3D-CNN learns local structural and depth cues from it.
3. **Fusion:** the two feature sets are concatenated and passed to an MLP classifier. This lifts accuracy from **87.89% (ViT alone)** to **91.68%**.

### Explainability (EigenCAM)

<p align="center">
  <img src="assets/eigencam_example.png" width="620" alt="EigenCAM heatmap on a Macular Hole OCT scan" />
</p>

---

## 📂 Repository Structure

```
EyeHealthAI/
├── app.py                              # Flet desktop app: predict + EigenCAM + patient history
├── notebooks/
│   └── retinal_oct_benchmark.ipynb     # training & evaluation of all 7 models, XAI
├── docs/
│   └── DATASET.md                      # dataset details, splits, citation
├── assets/                             # figures used in this README
├── requirements.txt
└── LICENSE
```

---

## 🚀 Quick Start

### 1. Install

```bash
git clone https://github.com/ctrl8BySihab/EyeHealthAI.git
cd EyeHealthAI
python -m venv .venv
# Windows: .venv\Scripts\activate   |   macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
```

> For GPU training, install the CUDA build of PyTorch from [pytorch.org](https://pytorch.org/get-started/locally/) first.

### 2. Get the dataset

Download **[Retinal OCT Image Classification – C8](https://doi.org/10.34740/KAGGLE/DSV/2736749)** from Kaggle and extract it to `dataset/` at the repo root, with `train/`, `val/` and `test/` subfolders. See [docs/DATASET.md](docs/DATASET.md).

### 3. Train & evaluate

```bash
jupyter notebook notebooks/retinal_oct_benchmark.ipynb
```

Each model has its own section. Run the **Novelty** section to train the hybrid model; it saves `hybrid_3dcnn_vit_model.pth`. The **Prediction + Explainable AI** section runs inference with EigenCAM.

### 4. Run the desktop app

Copy `hybrid_3dcnn_vit_model.pth` to the repo root, then:

```bash
python app.py
```

Demo login: **Operator ID** `RTK`, **Passkey** `hyperparameters123`. You can override them with the `EYEHEALTH_OPERATOR_ID` and `EYEHEALTH_PASSKEY` environment variables.

> Predictions are logged to `prediction_history.csv`, which contains patient details. It is git-ignored; handle it as sensitive data.

---

## 📊 Dataset

| Class | Condition | Train | Val | Test |
| :--- | :--- | :--: | :--: | :--: |
| AMD | Age-related Macular Degeneration | 2,300 | 350 | 350 |
| CNV | Choroidal Neovascularization | 2,300 | 350 | 350 |
| CSR | Central Serous Retinopathy | 2,300 | 350 | 350 |
| DME | Diabetic Macular Edema | 2,300 | 350 | 350 |
| DR | Diabetic Retinopathy | 2,300 | 350 | 350 |
| DRUSEN | Drusen deposits | 2,300 | 350 | 350 |
| MH | Macular Hole | 2,300 | 350 | 350 |
| NORMAL | Healthy retina | 2,300 | 350 | 350 |

<p align="center">
  <img src="assets/sample_oct_images.png" width="620" alt="Sample OCT images from the dataset" />
</p>

---

## 👥 Team

| Contributor | Contribution |
| :--- | :--- |
| **Soleman Hossain** | InceptionV3, ViT, **Hybrid 3D-CNN + ViT (novelty)**, XAI integration |
| **Sihab Mahmud** | ResNet18, Swin Transformer, **Hybrid 3D-CNN + ViT (novelty)** |
| **S. T. A. Mahmud Tonmoy** | EfficientNet-B0 |
| **M Shamimul Haque Mondal Shimul** | VGG16 |

---

## 📑 Citation

If you use this work, please cite our paper:

> **Paper:** [IEEE Xplore, document 11504285](https://ieeexplore.ieee.org/document/11504285)

You can get the exact BibTeX from the paper page: **Cite This → BibTeX**.

Please also cite the dataset:

> Obuli Sai Naren. (2021). *Retinal OCT Image Classification – C8* [Data set]. Kaggle. https://doi.org/10.34740/KAGGLE/DSV/2736749

---

## ⚠️ Disclaimer

EyeHealthAI is a research prototype. It is **not** a medical device and must not be used for clinical diagnosis. Always consult a qualified ophthalmologist.

## 📜 License

Released under the [MIT License](LICENSE).
