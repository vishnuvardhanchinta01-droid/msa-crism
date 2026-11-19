# Run guide

All notebooks were developed and run on **Kaggle** with a **GPU T4** accelerator. Paths in the notebooks point to Kaggle input datasets (`/kaggle/input/...`); change them if you run elsewhere.

## 1. Data

1. Run `notebooks/00_data/01_data_fetch.ipynb` with Internet enabled. It downloads `CRISM_labeled_pixels_ratioed.mat` and `CRISM_bland_unratioed.mat` from Zenodo (record 13338091) and checks their MD5 hashes. Save the output as a Kaggle dataset.
2. Attach it to `notebooks/00_data/02_data_preprocessing.ipynb` and run. This installs the `crism_ml` toolkit (`pip install git+https://github.com/Banus/crism_ml.git`) and writes the cleaned arrays (`labeled_spectra_cleaned.npy`, `pretrain_spectra_ratioed.npy`, wavelengths, labels, scene IDs). Save the output as a dataset (named `crism-fetch` in the notebooks).

## 2. Main experiments

Run `notebooks/01_main/01` → `08` in order. Save each notebook's output as a Kaggle dataset and attach it to the later notebooks that need it:

| Kaggle dataset used in the notebooks | Produced by | Contains |
|---|---|---|
| `crism-fetch` | `00_data/02` | processed spectra, labels, scene IDs, wavelengths |
| `2-mlp-trans` | `01_main/01` | frozen five-fold splits (`frozen_splits_v1.npz`), control results |
| `msa-week3` | `01_main/02` | per-fold MAE checkpoints (`fold_*/mae_best.pt`), cached derivative features |
| `2crism-week4` | `01_main/03` | development out-of-fold predictions and fold results |

`07_extension_experiments.ipynb` supports a quick synthetic smoke test: set `SESSION = "synthetic"` and run all. For the real runs set `SESSION = 1` (Parts 0, A, B; about 6–9 h), then attach the committed output and run `SESSION = 2` until the summary prints "All requested units are complete".

`08_reconstruction_by_wavelength.ipynb` uses the same four inputs, needs no training and runs in a few minutes.

## 3. Rules followed

- Folds group whole scenes: no scene is split between training and evaluation.
- MAE pretraining uses only each fold's training scenes; validation scenes are used for early stopping only.
- The three HM4 scenes are never used for training, early stopping or model selection.
- Seeds are fixed in each notebook (main seed `20260921`).
