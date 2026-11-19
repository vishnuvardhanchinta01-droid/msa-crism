# MSA–CRISM: Masked Spectral Pretraining for CRISM Mineral Classification

Cross-scene evaluation of masked spectral pretraining for per-pixel mineral classification of Mars CRISM hyperspectral data, and its performance when labels are scarce.

**Authors:** Chinta Vishnu Vardhan, Butha Hima Anudeep

![Framework overview](figures/paper/fig2_2_framework_overview.png)

## Overview

Classifying CRISM spectra is hard because labels are limited and spectra vary strongly between scenes. This project tests whether a **wavelength-aware transformer pretrained by masked spectral reconstruction** (a masked autoencoder, MAE) improves classification of spectra from **scenes not used for training**.

- **Data:** the public CRISM ML dataset (Plebani et al., 2022): 592,391 labeled spectra in 38 categories and 337,617 unlabeled "bland" spectra from 77 scenes, 350 channels (1.02–3.48 µm).
- **Evaluation:** 74 development scenes in 5 scene-grouped folds (no scene is split between training and evaluation), plus 3 held-out scenes used by HM4 (Platt et al., 2026), 18,531 spectra in 10 categories.
- **Models:**
  - MLP and randomly initialized transformer (supervised controls).
  - MAE: 25 spectral tokens, 15 masked (60%), Huber reconstruction loss; frozen-probe and fine-tuned.
  - MSA: the pretrained MAE fine-tuned with a frozen supervised teacher (knowledge distillation, T = 2) and masked-reconstruction replay.

### Questions tested

| | Hypothesis | Outcome |
|---|---|---|
| H1 | Pretrained frozen features separate minerals better than random weights and the raw spectrum | Partly: better than random (≥ 4/5 folds), worse than the raw spectrum (5/5) |
| H2 | Pretraining improves classification, especially with few labels | Only at 1% labels: +0.016 over MLP, +0.022 over random transformer (4/5 folds) |
| H3 | Adding bland spectra improves pretraining | Not supported: bland-only ≈ labeled-only ≈ combined |
| H4 | Teacher guidance beats the supervised baselines | Within the pretrained branch only (0.619 → 0.634); matches but does not beat the baselines |

## Key results

**Frozen linear probe (development macro-F1, mean of 5 folds)**

| Encoder | Macro-F1 |
|---|---|
| Raw spectrum | 0.543 |
| Random encoder | 0.433 |
| MAE, labeled + bland | 0.466 |
| MAE, labeled only | 0.466 |
| MAE, bland only | 0.471 |

**Label efficiency (development macro-F1)**

| Labels | MLP | Random transformer | MAE, fine-tuned |
|---|---|---|---|
| 1% (≈ 4,000) | 0.570 | 0.564 | **0.586** |
| 5% | 0.610 | 0.601 | 0.602 |
| 20% | 0.627 | 0.613 | 0.602 |
| 100% | 0.633 | 0.635 | 0.627 |

**Held-out HM4 scenes**

| System | Accuracy | Macro-F1 | Weighted F1 | Accuracy (32-class) |
|---|---|---|---|---|
| MLP | 0.852 | 0.759 | 0.865 | 0.934 |
| Random transformer | 0.844 | 0.760 | 0.856 | 0.941 |
| MAE, fine-tuned | 0.852 | 0.746 | 0.861 | 0.935 |
| MSA | 0.849 | 0.741 | 0.858 | 0.936 |

**What the encoder reconstructs** (validation scenes, compared with straight-line interpolation): it keeps 78–87% of the mean depth of the 1.40, 1.93 and 2.29 µm absorptions but captures little of the variation in band depth between spectra (R² = 0.10–0.43) and only about 30% of the narrow 2.21 µm Al-OH band; for bland spectra it is no better than interpolation.

**Main findings**
1. Masked pretraining helps only when labels are scarce.
2. Pretraining can use unlabeled bland spectra, but the objective keeps the average absorption shape rather than fine band-depth differences.
3. The main limits are scene coverage and spectral ambiguity: fewer labeled scenes hurt far more than fewer pixels, and most held-out errors involve near-identical minerals (Illite/Muscovite ↔ Margarite, Ca/Fe carbonate → Clinochlore) in one scene.

## Repository structure

```
msa-crism/
├── notebooks/
│   ├── 00_data/        download, preprocessing, dataset-structure figure
│   ├── 01_main/        experiments behind the results (run in order)
│   └── 02_screens/     screened variants and diagnostics (Appendix A4, A5, A7)
├── results/
│   ├── development/    fold results, probe summaries, MSA and guarded-transfer runs
│   ├── extension/      label budgets, frozen-probe encoders, bootstrap, per-run units
│   ├── hm4_holdout/    final held-out predictions, probabilities, metrics, error analysis
│   ├── reconstruction/ wavelength-wise reconstruction error and band-depth recovery
│   └── exploratory/    tokenizer, fusion, blend and class-aware screens
├── figures/paper/      architecture diagrams and result figures
└── docs/               run guide and notebook-to-result index
```

See [docs/NOTEBOOKS.md](docs/NOTEBOOKS.md) for what each notebook does and which result it produces.

## How to run

All experiments were run on **Kaggle** (GPU T4). See [docs/RUN_GUIDE.md](docs/RUN_GUIDE.md).

1. `notebooks/00_data/01_data_fetch.ipynb`: download the two `.mat` files from Zenodo (record 13338091) and verify MD5 checksums.
2. `notebooks/00_data/02_data_preprocessing.ipynb`: despike labeled spectra, ratio bland spectra and save the arrays (uses the [`crism_ml`](https://github.com/Banus/crism_ml) toolkit).
3. `notebooks/01_main/01` → `08` in order. Each notebook reads the outputs of the previous stages as Kaggle datasets.

```bash
pip install -r requirements.txt
```

Raw data, processed arrays and model checkpoints are **not** included (size and licence). The data are available from Zenodo: https://doi.org/10.5281/zenodo.13338091

## Data and references

- Plebani, E., et al. (2022). A machine learning toolkit for CRISM image analysis. *Icarus*, 376, 114849.
- Plebani, E., et al. (2022). CRISM ML dataset (v1.0.0). Zenodo. https://doi.org/10.5281/zenodo.13338091
- Platt, R., Arcucci, R., and John, C. M. (2026). Mineralogical classification of CRISM hyperspectral data under uncertainty with hybrid neural networks. *JGR: Planets*, 131(3).
- He, K., et al. (2022). Masked autoencoders are scalable vision learners. *CVPR*.
- Hinton, G., Vinyals, O., and Dean, J. (2015). Distilling the knowledge in a neural network.

A paper describing this work is under review.

## License

Code is released under the MIT License (see [LICENSE](LICENSE)). The CRISM data remain under their original licence.
