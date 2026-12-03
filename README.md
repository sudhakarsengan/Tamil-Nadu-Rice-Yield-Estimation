# District-Level Rice Yield Estimation in Tamil Nadu Using Ensemble Learning

Irrigation Structure, Temporal Signal and Spatially Independent Validation.

Research implementation for manuscript AGRBIO-26100158. The study targets a district-year panel for 1990–2019 (598 observations, 29 districts).

## Run in Google Colab
1. Upload or open `rice_yield_TN_full_implementation.ipynb` in Colab.
2. Keep `DEMO = False` for real data. Set `PROFILE = 'full'` for the manuscript's nested validation; the default `quick` profile is for exploratory runs.
3. Select Runtime > Run all. Internet access is required to download source data. Outputs are written to `/content/outputs`.

## Run locally
Install dependencies with `python -m pip install -r requirements.txt`, then run `jupyter notebook`. Change `DATA_DIR` and `OUT_DIR` in Part 1 to writable local paths (e.g. `./data` and `./outputs`). Keep `MOUNT_DRIVE = False`.

## Analyses
- Data acquisition, harmonisation and feature engineering
- Ridge, random forest, Extra Trees, XGBoost and stacked hybrid
- Nested leave-one-district-out, random CV and forward temporal validation
- Predictor ablation, SHAP, statistical tests and sensitivity analyses
- Reviewer analyses: VIF, year-specific and mixed-effects benchmarks, lineage-grouped validation, Moran's I, irrigation sensitivity, persistence and missing-data diagnostics

## Data and reproducibility
The notebook attempts to download ICRISAT–TCI District Level Database tables (DOI: https://doi.org/10.21421/D2/XFB1BZ), with a fallback mirror for unapportioned data, and DataMeet district boundaries. Raw data and generated results are not bundled. `DEMO = True` generates synthetic data for testing only, not scientific reporting. External downloads and numerical reproduction have not been verified in preparing this archive. Dependency versions are not locked; record the versions printed by the notebook when reproducing results.

## Citation and licensing
Please cite the associated manuscript and original data sources when using this work. No software license has been assigned in this package; the repository owner should select one before authorizing reuse. The manuscript is not included to avoid unintended publication of review material.
