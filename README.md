# In-context learning with tabular foundation models for ICU mortality prediction

Analysis code for the article:

> F. Baesler, O. Cornejo, R. Carrasco, and E. Forcael, "In-Context Learning With Tabular Foundation Models for ICU Mortality Prediction: Multicenter and External Evaluation," submitted to *IEEE Access*, 2026.

The study compares two tabular foundation models (TFMs), TabPFN and TabICLv2, used without task-specific training or hyperparameter tuning, with tuned gradient boosting (XGBoost, LightGBM), logistic regression and the APACHE IVa score. The development data are 105,839 ICU stays from 206 hospitals of the eICU Collaborative Research Database (eICU-CRD), and the external validation uses 19,696 stays from MIMIC-IV.

**This repository contains code only. It contains no patient-level data, predictions or model weights.**

## Data access

Both databases are available through [PhysioNet](https://physionet.org/) to credentialed researchers who complete the required training and sign the data use agreement:

- **eICU-CRD v2.0**: the notebooks read five tables (`patient`, `hospital`, `apachePatientResult`, `apacheApsVar`, `apachePredVar`) as `.csv.gz` files from a folder (`RUTA_DATOS` / `CFG["DATA"]`).
- **MIMIC-IV v3.1**: extracted through PhysioNet's credentialed BigQuery access (`physionet-data.mimiciv_3_1_*`), using the derived tables of the MIMIC Code Repository. Set `PROYECTO` to your own Google Cloud project.

The PhysioNet data use agreement does not allow sending patient-level data to external services. All analyses ran in the authors' own Google Drive and Google Colab accounts, and only aggregated results left that environment. The notebooks write patient-level files to folders named `privado/`, `predicciones/`, `curvas/` and `ajuste/`, and aggregated results to folders named `compartir/`. Only the latter are meant to be shared.

## Environment

- Google Colab with an NVIDIA L4 GPU (24 GB); one fold was rerun on an NVIDIA A100 (40 GB) for Supplementary Table S1.
- Python packages: see `requirements.txt`. The versions used in the article are pinned there; the notebooks install them in their first cells.
- TabPFN downloads its weights after accepting its license. The notebooks read a Hugging Face token from Colab Secrets (`TABPFN_TOKEN`); never write a token in a notebook.

## How the notebooks work

Each notebook is self-contained: it repeats the shared code (cohort, predictors, models, metrics) so that it can run on its own, and adds the code for its own analyses. Notebooks save every result as soon as it is computed, so a run that is interrupted can be restarted and continues where it stopped. Most have a quick-test flag (`PILOT`, `PRUEBA_RAPIDA`) that runs a reduced version in a separate folder.

Notebooks 02 onward reuse predictions and partitions saved by earlier notebooks in the same results folder (`RUTA_RESULTADOS`), so they must be run in order.

**Language.** Code comments, notebook text and result labels are in Spanish, the working language of the authors. Variable names follow the eICU-CRD and APACHE conventions.

## Notebooks and what they produce

| Notebook | Content | Article |
|---|---|---|
| `01_eicu_tfm_fase1` | Cohort; Experiment 1 (random, leave-hospitals-out and temporal validation); learning curves up to 10,000 patients; heterogeneity across hospitals | Tables II–IV, Figs. 1–3 and 5 |
| `02_eicu_tfm_fase1b_v2` | Decision curves; subgroups; TabPFN with 30,000- and 50,000-patient contexts | Table V, Fig. 6, Supplementary Fig. S1 |
| `03_eicu_tfm_fase1c` | Context curve with all training data; learning curves at 20,000 and 50,000 patients | Tables IV–V, Figs. 3–4 |
| `04_eicu_tfm_fase1d` | TabICLv2 on the L4 GPU: main analysis, larger contexts and learning curve | Tables III–IV, Fig. 4 |
| `05_eicu_tfm_fase1e_A100` | Reference run of one fold on an NVIDIA A100 GPU | Supplementary Table S1 |
| `06_eicu_tfm_fase1g` | TabICLv2 with one context sample | Fig. 4 |
| `07_eicu_tfm_fase1h_latencia` | Latency for one patient per request, with and without context caching | Table X |
| `08_eicu_tfm_fase1i_cache` | Whole fold with context caching; comparison with uncached predictions | Table X |
| `09_eicu_tfm_fase1k_contexto30k` | Remaining measurements with a 30,000-patient context | Table X |
| `10_eicu_tfm_fase2_revision` | Hospital-level bootstrap; stays with an APACHE IVa prediction; one hospitalization per person; sex and recorded ethnicity; hospitals using only their own patients | Table VI, Supplementary Table S3 |
| `11_eicu_tfm_fase2b_criterio` | Final selection of hospitals for the single-hospital analysis (deaths required only in 2014) | Table VI |
| `12_mimic_iv_harmonization` | MIMIC-IV cohort and predictors harmonized with eICU-CRD; aggregated comparison of both cohorts | Supplementary Tables S5–S6 |
| `13_mimic_external_models` | MIMIC-IV: TFMs and XGBoost with local patients, models using eICU-CRD patients, SAPS II and OASIS | Tables VII–VIII |
| `14_predictor_sets_37` | eICU-CRD with the 37 harmonized predictors; reduced predictor sets in eICU-CRD and MIMIC-IV; logistic regression in MIMIC-IV | Tables VII and IX, Supplementary Table S7 |

Notes:

- Notebooks 13 and 14 were run from notebooks that also contained code for a separate, ongoing study. The versions here keep, unchanged, every function used for this article and remove only the code of that study. In notebook 13, `evaluar_mimic_p1` is the original evaluation function without the arms of that study, and `predictor` keeps only its branch for models without task-specific training.
- Notebook 13 trains the XGBoost model and draws the eICU-CRD contexts from 165 of the 206 eICU-CRD hospitals; the other 41 were reserved for the separate study.
- In MIMIC-IV, stays are assigned to periods through the three-year group of each patient's anchor year, and any patient with a stay in the test set (2017–2022) is excluded from the training samples.

## Citation

If you use this code, please cite the article (see `CITATION.cff`).

## License

MIT License (see `LICENSE`). The license covers this code only; eICU-CRD and MIMIC-IV are subject to their own PhysioNet licenses and data use agreements, and TabPFN and TabICL to their own licenses.
