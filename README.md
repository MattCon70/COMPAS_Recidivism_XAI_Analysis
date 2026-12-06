# Code and output files for "Where the False-Positive Gap Sits: A Race-Blind Audit of Error-Rate Disparity in the COMPAS Data"

Authors: Aziz Ozmen (corresponding author), Ahmet Eker, Mustafa Donmez.

## Files

- `COMPAS_recidivism_analysis_v19.ipynb`: executed notebook (outputs included). It reproduces every number, table and figure of the camera-ready manuscript. Run top to bottom with `compas-scores-two-years.csv` (ProPublica two-year file) in the same folder; it takes about 11 minutes on two CPU cores. Seeds are fixed; two complete runs gave identical results (up to the last floating-point digit of a few thresholds).
- `outputs/`: `results.json` (main analyses), `revision_analyses.json`, `round2_analyses.json`, `round3_analyses.json`, `additional_checks.json`, `repeated_splits_summary.json`, the 50-split CSVs (`repeated_splits_50.csv`, `eo_repeated_splits_50.csv`, `reweight_capacity_splits_50.csv`, `race_aware_matched_splits_50.csv`), `oob_retrain_300.csv`, `camera_ready_evidence.json` and `camera_ready_evidence_table.csv` (Table A15), and `run_metadata.json` (versions, seeds, data hash).
- `figures/`: PNG files written by the notebook (see the figure map below).

## Where each manuscript item is produced

| Manuscript item | Notebook section | Main output file |
|---|---|---|
| Table 1 | none (literature) | |
| Table 2 (test-set performance) | 4 | `results.json` (`perf`, `auc_diffs`) |
| Table 3 (cross-validated AUC) | 4.1 | `results.json` (`cv`, `cv_pair`, `pooled_auc`) |
| Table 4 (50 repeated splits) | 11b.8 | `repeated_splits_50.csv`, `repeated_splits_summary.json` |
| Table 5 (SHAP importance, odds ratios) | 5 | `results.json` (`shap`, `lr_or`) |
| Tables 6 and 7 (error rates by race, test set) | 6 | `results.json` (`audit`) |
| Table 8 (pooled out-of-fold, matched flag rate) | 10, 11b.1 | `results.json` (`oof_audit`), `revision_analyses.json` |
| Table 9 (Hispanic defendants) | 11b.4 | `revision_analyses.json` |
| Tables 10 and 11 (prior-charge bins, reweighting) | 7, 11b.3 | `results.json` (`mech_tables`, `mech_cf`), `revision_analyses.json` (`decomp`) |
| Table 12 (calibration intercept and slope) | 11b.2 | `revision_analyses.json` |
| Table 13 (threshold sweep) | 9, 11b.5 | `results.json` (`sweep`, `sweep_oof`) |
| Tables 14 to 16 (race-aware comparison, fixed-input test) | 11, 11b.6 | `results.json` (`race_aware`), `revision_analyses.json` |
| Table 17 (equalized odds, FPR-parity thresholds) | 11b.7 | `revision_analyses.json` |
| Tables A1, A2, A10 (sample flow, exclusions, confusion matrices) | 14.1 | `round2_analyses.json` |
| Table A3 (reweighting diagnostics) | 14.2 | `round2_analyses.json` |
| Table A4 (alternative cut-offs, emulator) | 14.3 | `round2_analyses.json` |
| Table A5 (equalized odds, equivalence, 50 splits) | 14.4 | `round2_analyses.json`, `eo_repeated_splits_50.csv` |
| Table A6 (simultaneous and out-of-bag intervals) | 14.5 | `round2_analyses.json`, `oob_retrain_300.csv` |
| Tables A7 and A11 (decisions, costs, monitoring precision) | 14.6 | `round2_analyses.json` |
| Table A8 (race-aware at matched operating points) | 14.7 | `round2_analyses.json`, `race_aware_matched_splits_50.csv` |
| Table A9 (training-only recalibration) | 14.8 | `round2_analyses.json` |
| Table A12 (tipping points) | 14.9 | `round2_analyses.json` |
| Tables A13 and A14 (50-split reweighting and capacity) | 14.10 | `round3_analyses.json`, `reweight_capacity_splits_50.csv` |
| Table A15 (evidence by source, remaining gap in points) | 14.12 | `camera_ready_evidence.json`, `camera_ready_evidence_table.csv` |
| Table A16 (monitoring specification), Note A1 (Fairlearn) | A16 is illustrative; Note A1 repeats the equalized-odds analysis of 11b.7 with Fairlearn | `additional_checks.json` |

| Manuscript figure | File in `figures/` |
|---|---|
| Figure 1 (a), (b) | `fig1a_recid_by_race.png`, `fig1b_priors_by_race.png` |
| Figure 2 (ROC) | `fig2_roc.png` |
| Figure 3 (SHAP summary) | `fig3_shap_summary.png` |
| Figure 4 (error rates by race) | `fig5_error_rates.png` |
| Figure 5 (overall calibration) | `fig6_calibration_overall.png` |
| Figure 6 (calibration by race) | `fig7_calibration_by_race.png` |
| Figure 7 (threshold sweep) | `fig8_threshold.png` |
| Figure A1 (sample flow) | `figA1_sample_flow.png` |
| Figure A2 (50-split reweighting, capacity) | `figA2_splits_reweight_capacity.png` |
| not in the manuscript | `fig4_shap_dependence.png`, `figS1_cv_auc.png`, `figS2_performance_vs_threshold.png` |

## Environment of the reported run

Python 3.13.18, numpy 2.5.3, pandas 3.0.5, scikit-learn 1.8.0, xgboost 3.4.1, shap 0.54.1, statsmodels 0.15.0, scipy 1.18.1, fairlearn 0.15.0.

## Data

Unmodified ProPublica file `compas-scores-two-years.csv` (7,214 rows; analytic sample N = 6,172 after ProPublica's criteria): SHA-256 `4260210718767c7d040cc6ecd268179ff5d898b2039946cf0cb7dc051dc6da94`. If the notebook downloads the file and re-saves it with pandas, the hash is `6b6535ba5e5771017e82729639313b11b4f4e17958d66e5beec4817fb9a8e499`; the content is identical.
