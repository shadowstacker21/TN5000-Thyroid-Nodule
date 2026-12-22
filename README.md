# TN5000 Thyroid Nodule Classification: Reproducibility Notebook (v1.0)

Code accompanying the manuscript **"Evaluation of Deep Learning Ensembles for Thyroid Nodule Ultrasound Classification on TN5000: Calibration and Detector-Based Assessment"** (International Journal of Intelligent Engineering and Systems).

Corresponding author: fayaz.cse@kyau.edu.bd

## Repository contents

| File | Description |
|---|---|
| `TN5000_thyroid_ensemble_v1.0.ipynb` | Full Kaggle notebook (186 cells) with the stored outputs of the original run |
| `README.md` | This file |

## Dataset

TN5000 (Zhang et al., *Scientific Data*, 2025): <https://doi.org/10.6084/m9.figshare.28455641>

- Release/download date: `[fill in]`
- SHA-256 of the archive used: `[fill in]`
- The images are **not** redistributed here. Download them from the DOI above.
- Official image-level split: 3,500 training / 500 validation / 1,000 test images. Patient identifiers are not distributed, so patient-level separation cannot be verified.

In the notebook, the dataset path is `/kaggle/input/datasets/<user>/thyroid-cancer-ultrasound-image/TN5000`. Change it to wherever you stored TN5000.

## Data roles used in the notebook

| Role | Images | Source partition |
|---|---|---|
| fit | 3,150 | official training |
| early-stop | 350 | official training |
| selection | 250 | official validation |
| calibration | 250 | official validation |
| locked test | 1,000 | official test |

## Final protocol (as reported in the paper)

- Ensemble: unweighted average of six members, each averaged over the original and horizontally flipped input: concatenation hybrid (ResNet50 + Xception + DenseNet121), Stage-2 hybrid (EfficientNetB0 + ResNet50), AFF (ResNet50 + Xception + DenseNet121), ResNet50, Xception, DenseNet121.
- ViT-B/16 is evaluated separately as a comparator and is not an ensemble member.
- Temperature T = 0.6552 and threshold 0.3120 (sensitivity >= 0.95 on the calibration subset).
- Detector condition: class-agnostic Faster R-CNN (ResNet-50 FPN), top-1 box with 10% margin; temperature and threshold re-fitted on the detector-crop calibration subset (T = 0.6407, threshold 0.2979).
- Protocol seeds: 42, 2026, 3407.

## Notebook map

| Cells | Content |
|---|---|
| 17 | Split manifest and near-duplicate audit (245 exact duplicate files, 183 near-duplicate pairs, 113 cross-role, 67 test-development) |
| 94, 155 | ViT-B/16 selection and test results |
| 101 | Candidate ensembles, selection on the 250-image selection subset |
| 102 | Temperature scaling, threshold, protocol lock (`protocol.json`) |
| 103 | Test predictions (`stage3_test_predictions_locked.csv`) |
| 106, 108 | Statistics helpers (DeLong, bootstrap, ECE, Brier) and test metrics |
| 110 | Figure 3: ROC and precision-recall curves |
| 112 | Figure 4: calibration |
| 114, 176, 180 | Paired DeLong tests, Holm adjustment, oracle-ROI vs detector-ROI, unified Tables 2-3 |
| 125, 129, 131 | AFF metrics, outcome-selected cases, Grad-CAM, SHAP, LIME (Figures 5-8) |
| 165 | ROI vs full-image ablation (three seeds) |
| 172 | Faster R-CNN detector training and evaluation (Table 4) |
| 182 | Protocol-lock and file-timestamp audit |

## How to run

1. Create a Kaggle notebook, attach TN5000 as input and enable a GPU accelerator.
2. Upload the `.ipynb` and update the dataset path (see above).
3. Run all cells in order (**Save & Run All**). The full run takes many GPU hours; training can be split over sessions if the session limit is reached.
4. Software: Python `[fill in]`, TensorFlow/Keras `[fill in]`, PyTorch/torchvision `[fill in]`, KerasHub `[fill in]`, scikit-learn `[fill in]`, SciPy `[fill in]`. The versions used are printed in the first cells of the notebook.

Re-running retrains all models from random seeds, so numbers may differ slightly from those reported.

## What is and is not included

Included: all code, hyperparameters, seeds, candidate lists, selection and calibration logs, the saved temperature and threshold values, and the code that produces every reported table and figure.

Not included in this release:

- Model checkpoints (SHA-256 hashes are printed in the protocol cell; checkpoints are available on request).
- Per-image prediction files and the original `protocol.json` from the original run.
- The full list of the 113 cross-role near-duplicate pairs (only the first rows are printed in cell 17).

Cell outputs stored in the notebook are those of the original Kaggle run.

## Citation

If you use this code, please cite the manuscript above `[add DOI when available]` and the TN5000 dataset paper.

## License

Code: MIT License. The TN5000 dataset keeps its original license.
