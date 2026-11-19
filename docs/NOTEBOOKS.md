# Notebooks and the results they produce

All notebooks were run on Kaggle (GPU T4). Each stage saves its outputs, which later stages attach as Kaggle input datasets.

## 00_data: data preparation

| Notebook | What it does | Output |
|---|---|---|
| `01_data_fetch.ipynb` | Downloads the two CRISM `.mat` files from Zenodo record 13338091 and verifies MD5 checksums | raw `.mat` files |
| `02_data_preprocessing.ipynb` | Despikes labeled spectra (11/7/3-channel median filters, 5σ), ratios bland spectra by the mean bland spectrum, builds wavelength and scene arrays (uses `crism_ml`) | arrays used by all experiments (`crism-fetch` dataset) |
| `03_dataset_structure_figure.ipynb` | Scenes per category, example labeled and bland spectra | `figures/paper/fig2_1_dataset_structure.png` |

## 01_main: experiments behind the results (run in order)

| # | Notebook | What it does | Results |
|---|---|---|---|
| 01 | `01_audit_and_supervised_controls.ipynb` | Data audit; five scene-grouped folds (stratified group partitioning); MLP and randomly initialized transformer controls | `results/development/` (fold results, frozen splits) |
| 02 | `02_leakage_safe_mae_pretraining.ipynb` | Fold-local masked autoencoder pretraining (25 tokens, 60% masked, Huber loss); frozen linear probes for raw input, random and pretrained encoders | Table 3.1 (E0–E2), `results/development/fold_probe_summary.csv` |
| 03 | `03_supervised_transfer.ipynb` | Full-label fine-tuning of the pretrained MAE against the supervised controls | Table 3.2 (100% row), development out-of-fold predictions |
| 04 | `04_guarded_fine_tuning.ipynb` | Conservative fine-tuning (layer-wise rates, L2-SP and feature-anchor penalties) | Appendix Table A4, `results/development/guarded_paired_development_results.csv` |
| 05 | `05_teacher_guided_msa.ipynb` | MSA: distillation from a frozen supervised teacher (T = 2) with masked-reconstruction replay; matched no-teacher and random-start branches, 3 seeds × 5 folds | Appendix Table A3, `results/development/teacher_msa_paired_development_results.csv` |
| 06 | `06_final_hm4_holdout_evaluation.ipynb` | Trains final models on all 74 development scenes and evaluates the three HM4 scenes | Tables 3.3, 3.4, A8, `results/hm4_holdout/` |
| 07 | `07_extension_experiments.ipynb` | Pretraining-corpus ablation (labeled only, bland only, size-matched, repeat), pixel and scene label budgets, scene-bootstrap intervals, 248 vs 350 channels, HM4 error analysis from saved predictions | Tables 3.1 (E3–E5), 3.2, A6, A7; Figs 3.1, 3.2, A1–A3; `results/extension/`, `results/hm4_holdout/analysis/` |
| 08 | `08_reconstruction_by_wavelength.ipynb` | Channel-wise masked reconstruction error against straight-line interpolation, and band-depth recovery, using the saved MAE checkpoints | Fig. A4, `results/reconstruction/` |

## 02_screens: screened variants and diagnostics

Development-only experiments that were not taken forward (Appendix Table A5) or that diagnose specific issues.

| Notebook | Purpose |
|---|---|
| `MSA_CRISM_Week_4B_MAE_Preservation.ipynb`, `MSA_CRISM_Week_4B_Confirm_3e-4.ipynb` | Keeping MAE representations during fine-tuning |
| `MSA_CRISM_Week_5B_Guarded_Distillation_Recovery.ipynb` | Guarded variant of teacher guidance |
| `MSA_CRISM_Week_6A_Tokenizer_Selection.ipynb` | 40 fixed and overlapping tokens against 25 tokens |
| `MSA_CRISM_Week_6B_Frozen_Residual_Fusion.ipynb` | Residual fusion of MLP and transformer outputs |
| `MSA_CRISM_Week_6C_Frozen_Control_Blend.ipynb` | Blending the two supervised controls |
| `MSA_CRISM_Week_7A_Evaluation_Audit.ipynb` | Audit of existing development results |
| `MSA_CRISM_Week_7B_Class_Aware_Masked_Transfer.ipynb` | Class-aware cross-scene MSA |
| `MSA_CRISM_Week_7C_Stability_and_Source_Preserving_Dual.ipynb` | Stability and dual-representation checks |
| `MSA_CRISM_248Band_Matched_Ablation.ipynb` | 248 channels (as in HM4) against 350 |
| `MSA_CRISM_Cross_Scene_Contrastive_Extension.ipynb` | Cross-scene contrastive extension |
