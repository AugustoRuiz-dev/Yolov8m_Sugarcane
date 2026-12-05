# YOLOv8m sugarcane disease detection — base vs. parameterized

Repository supporting the manuscript submitted to *Computers and Electronics in Agriculture* (Elsevier): comparison of a default YOLOv8m configuration vs. a 10-hyperparameter configuration for detecting 4 sugarcane conditions at early/advanced stage, plus a healthy class (9 classes total).

## Overview

- **Task:** object detection of sugarcane leaf phytosanitary conditions (bounding boxes).
- **Classes (9):** `AmarillamientoAvanzado`, `AmarillamientoInicial`, `CogolleroAvanzado`, `CogolleroInicial`, `PodredumbreRojaAvanzado`, `PodredumbreRojaInicial`, `RoyaAvanzado`, `RoyaInicial`, `Saludable`.
- **Dataset:** 2,464 images; 2,665 annotated instances (2,192 original + 272 Roboflow augmented copies).
- **Design:** paired 5-fold cross-validation (K=5, seed 42). Each fold: ~70% train, ~12.5% val, ~20% test. Test sets contain **only original images**; each original image is tested exactly once across the 5 folds. Augmented copies are grouped with their source image to prevent leakage.
- **Configurations:** Base (Ultralytics defaults, optimizer auto → AdamW) vs. Parameterized (SGD + cosine LR, modified box/cls loss weights, reduced color/scale/translate augmentation).
- **Main result:** base mAP@50 = 0.8152 ± 0.0183 vs. parameterized = 0.8021 ± 0.0324; early-stage mean = 0.7499 vs. 0.7348 (−0.0151; Wilcoxon W = 4, p = 0.4375). No evidence that parameterization outperforms the default configuration.

## Repository structure

```
yolov8m-sugarcane-paper/
├── README.md
├── 01_dataset_class_distribution.ipynb   # class/image/instance inventory (9 classes)
├── 02_create_paired_folds.ipynb          # creates the 5 paired folds (seed 42)
├── 03_train_yolov8m_baseline.ipynb       # trains BASE configuration (5 folds)
├── 04_train_yolov8m_parameterized.ipynb  # trains PARAMETERIZED configuration (5 folds)
├── kfold/                                # fold definitions
│   ├── config_folds.json                 # {"test_solo_originales": true, "K": 5, "seed": 42}
│   ├── data_fold{1..5}.yaml              # Ultralytics data YAML per fold (nc = 9)
│   ├── manifest.csv                      # source of truth for partitions
│   └── fold_{1..5}/train|val|test.txt    # image lists per split
├── base_TL/                              # BASE runs (optimizer auto → AdamW)
│   ├── resumen_map50_por_fold.csv
│   └── fold_{1..5}/args.yaml, metrics.json, results.csv, confusion_matrix*.{json,png}
└── tlft/                                 # PARAMETERIZED runs (SGD + cosine)
    ├── resumen_map50_por_fold.csv
    └── fold_{1..5}/args.yaml, best.pt, metrics.json, results.csv, confusion_matrix*.{json,png}
```

**Execution order:** `02_create_paired_folds` → `03_train_yolov8m_baseline` → `04_train_yolov8m_parameterized`.

## Environment (detected in code)

| Item | Value |
|---|---|
| Hardware | Google Colab, GPU NVIDIA L4 (22.03 GiB) |
| Python | 3.13.15 |
| PyTorch | 2.11.0+cu128 |
| Ultralytics | 8.4.162 (base) / 8.4.163 (parameterized) |
| SciPy | 1.15.3 |
| Epochs / ImgSz / Batch | 50 / 640×640 / 16 |
| Seeds | 42 (split), 0 (training) |

**Note:** all notebooks and `data_fold*.yaml` reference absolute Colab paths (`/content/drive/MyDrive/...`). Parameterize them before running elsewhere.

## Ten changed hyperparameters (from `args.yaml`)

| Hyperparameter | Base | Parameterized |
|---|---|---|
| Optimizer | auto (resolves to AdamW) | SGD |
| lr0 | 0.01 (ignored by `auto`; effective ≈ 0.000769) | 0.001 |
| cos_lr | False | True |
| box | 7.5 | 8.0 |
| cls | 0.5 | 0.75 |
| hsv_h | 0.015 | 0.01 |
| hsv_s | 0.7 | 0.3 |
| hsv_v | 0.4 | 0.2 |
| scale | 0.5 | 0.3 |
| translate | 0.1 | 0.15 |

All other hyperparameters are identical between arms.

## Notes & limitations

- `base_TL` has no `best.pt` files; `tlft` has one per fold (~52 MB each). Do not commit weights; use Git LFS if needed.
- `base_TL` per-class `"instances"` are `null` and its confusion matrices are empty/zeros (base did not re-evaluate at `conf = 0.25` with `plots=True`); `tlft` has populated instances and real matrices.
- `manifest_v1_sin_agrupar_por_nombre.csv` is superseded; `manifest.csv` is the source of truth.
- No ablation study: all 10 hyperparameters changed jointly, so single-hyperparameter effects cannot be isolated.
- n = 5 folds → Wilcoxon bilateral minimum p = 0.0625 (significance with α = 0.05 not attainable).
- Single locality (Santiago de Cao, Peru), two capture dates, one camera model.

## Dataset access

The annotated image dataset (2,464 images, 2,665 instances) and the per-fold metrics are **not included in this repository**. They are available upon reasonable request to the corresponding author: Fabricio Ruiz, fruizs5@upao.edu.pe, Universidad Privada Antenor Orrego, Trujillo, Perú. Raw field photographs remain subject to access agreements with the sampled farms in Santiago de Cao, Ascope, La Libertad.

## License

- **Code and configuration files:** MIT License.
- **Notebooks and documentation:** CC-BY 4.0.
- **Dataset images:** subject to the access terms above; not covered by the MIT license. Do not redistribute without permission from the corresponding author.