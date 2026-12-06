# DS4021Final

Final project for DS 4021 (Machine Learning), University of Virginia. Group 8: Ali Powell, Olivia Teng, William Sutton.

GitHub repository: [alibpowell/DS4021Final](https://github.com/alibpowell/DS4021Final). The repository was previously named `DS3022Final`, and GitHub redirects the old name.

## Project overview

**Research question:** To what extent can drought conditions in California help predict almond market prices?

**Target:** the monthly shelled almond export unit value (USD/kg), forecast one month ahead.

Each group member tuned their own models on the development data. The group notebook then compared all optimized models and a persistence baseline (predict last month's price) on one standardized time-series cross-validation protocol. It selected a final model and evaluated it once on a reserved reporting set (January 2023 to December 2025).

**Headline result:** a small PyTorch neural network that uses only last month's price change beat persistence on the reporting set (RMSE 0.1459 vs. 0.1711 USD/kg, a 14.7% reduction). Adding California drought features did not improve one-month-ahead forecasts for any model family.

## Group members and responsibilities

| Member | Role | Models | Notebook |
| --- | --- | --- | --- |
| Ali Powell | Student 1 | Penalized linear model (Ridge regression) and support vector machine (SVR) | [`NOTEBOOKS/DS4021Final_Student1.ipynb`](NOTEBOOKS/DS4021Final_Student1.ipynb) |
| Olivia Teng | Student 2 | Bagging ensemble (Random Forest) and boosting ensemble (Gradient Boosting) | [`NOTEBOOKS/DS4021Final_Student2.ipynb`](NOTEBOOKS/DS4021Final_Student2.ipynb) |
| William Sutton | Student 3 | Feedforward neural network implemented and trained in PyTorch | [`NOTEBOOKS/DS4021Final_Student3.ipynb`](NOTEBOOKS/DS4021Final_Student3.ipynb) |
| All members | Group component | Standardized comparison, final model selection, and reporting-set evaluation | [`NOTEBOOKS/Final_Reporting_Set.ipynb`](NOTEBOOKS/Final_Reporting_Set.ipynb) |

The descriptive analysis is in [`NOTEBOOKS/Descriptive_Analysis.ipynb`](<NOTEBOOKS/Descriptive_Analysis.ipynb>).

The three individual notebooks are the versions submitted to Canvas. They are kept byte-for-byte unchanged, and all group-level adjustments are made in `Final_Reporting_Set.ipynb`.

## Repository structure

```text
DS4021Final/
├── Data/
│   ├── development/                  # Use for all exploration, training, and tuning
│   │   ├── almond_monthly_2011_2025.csv
│   │   └── GetDSCI.csv
│   ├── reporting/                    # Reserved holdout; used only in the final evaluation
│   │   ├── almond_monthly_2011_2025.csv
│   │   └── GetDSCI.csv
│   └── split_manifest.json           # Cutoff, row counts, and SHA-256 hashes
├── fullsets/                         # Original full source files (provenance only; do not analyze)
│   ├── almond_monthly_2011_2025.csv
│   └── GetDSCI.csv
├── NOTEBOOKS/
│   ├── Descriptive_Analysis.ipynb
│   ├── DS4021Final_Student1.ipynb    # Ridge and SVR
│   ├── DS4021Final_Student2.ipynb    # Random Forest and Gradient Boosting
│   ├── DS4021Final_Student3.ipynb    # PyTorch neural network
│   └── Final_Reporting_Set.ipynb     # Group comparison and final evaluation
├── OUTPUT/                           # Tables and figures exported by Final_Reporting_Set.ipynb
├── scripts/
│   └── create_data_split.py          # One-time script that created the split
├── .gitattributes                    # Keeps dataset bytes (CRLF) exactly as committed
├── .gitignore
├── final_report.pdf                  # Two-page final report
├── README.md
└── requirements.txt
```

## Data

| File | Contents | Frequency | Rows (full) |
| --- | --- | --- | ---: |
| `almond_monthly_2011_2025.csv` | Almond export unit values (USD/kg) and quantities (metric tons), shelled and in-shell, January 2011 to December 2025 | Monthly | 180 |
| `GetDSCI.csv` | California Drought Severity and Coverage Index (DSCI) from the U.S. Drought Monitor, December 2010 to December 2025 | Weekly | 784 |

The DSCI ranges from 0 (no drought) to 500 (the whole state in exceptional drought). The notebooks aggregate weekly DSCI to a monthly mean and maximum before merging it with the monthly almond data.

**Data sources** (both last accessed November 16, 2026):

- Almond exports: USDA Foreign Agricultural Service, Global Agricultural Trade System (GATS), <https://apps.fas.usda.gov/gats/ExpressQuery1.aspx>
- California DSCI: U.S. Drought Monitor data services API, <https://usdmdataservices.unl.edu/api/StateStatistics/GetDSCI?aoi=06&startdate=1/1/2011&enddate=12/31/2025&statisticsType=1>

### Chronological split and reporting-set restrictions

Both datasets are time series, so the latest 20% is reserved chronologically. January 1, 2023 is the shared cutoff, which keeps the same dates out of development for both datasets. Rows dated before the cutoff belong to development and rows on or after it belong to reporting. No rows are shuffled or discarded.

| Dataset | Total rows | Development | Reporting |
| --- | ---: | ---: | ---: |
| Almond monthly data | 180 | 144 | 36 (20%) |
| California weekly DSCI | 784 | 627 | 157 (20.03%) |

The DSCI reporting count is 20% rounded to the nearest whole row. The source includes one observation in December 2010, which stays in development.

Rules followed in this project:

- All exploration, feature engineering, training, validation, and hyperparameter tuning use only [`Data/development/`](Data/development/).
- [`Data/reporting/`](Data/reporting/) is used only once, in Phase 2 of `Final_Reporting_Set.ipynb`, after the final model was frozen. The notebook verifies the reporting files against the manifest hashes before using them.
- The full source files in [`fullsets/`](fullsets/) are kept only for provenance. **Do not load them for analysis**, because they include the reporting observations.
- Imputation, scaling, and other learned transformations are fit on training data only.

[`Data/split_manifest.json`](Data/split_manifest.json) records the cutoff, row counts, and SHA-256 hashes of the source, development, and reporting files. [`scripts/create_data_split.py`](scripts/create_data_split.py) created the split from the files in `fullsets/` using only Python's standard library. The split is fixed: do not rerun the script. It exits without writing anything if any split file already exists.

The script marked the reporting CSVs read-only when it created them, but Git does not preserve that permission. In this checkout they are writable, so the holdout rule depends on the group following it. [`.gitattributes`](.gitattributes) stops Git from converting line endings in the datasets, so every checkout keeps the exact bytes that the manifest hashes describe.

## Software and platform

Tested on macOS 15 (Apple silicon) with **Python 3.14.7**.

| Package | Version | Used by |
| --- | --- | --- |
| numpy | 2.5.5 | all notebooks |
| pandas | 3.1.2 | all notebooks |
| matplotlib | 3.11.2 | all notebooks |
| scikit-learn | 1.9.1 | Student 1, Student 2, group notebook |
| torch (PyTorch) | 2.15.0 | Student 3, group notebook |
| seaborn | 0.13.2 | descriptive analysis |
| ipykernel / jupyterlab / nbconvert | 7.4.0 / 4.6.7 / 7.17.2 | running notebooks |

These exact versions are pinned in [`requirements.txt`](requirements.txt). The individual notebooks were originally run in each student's own environment, for example Ali's with Python 3.13, pandas 2.3.2, and scikit-learn 1.7.2. Their saved outputs come from those runs, so re-running them with newer versions may give slightly different numbers.

## Setup and running the notebooks

From the repository root:

```bash
python3.14 -m venv .venv-ds4021
source .venv-ds4021/bin/activate
python -m pip install -r requirements.txt
jupyter lab
```

With [uv](https://docs.astral.sh/uv/), use `uv venv .venv-ds4021 --python 3.14` and then `uv pip install -r requirements.txt` with the environment activated. In VS Code, select `.venv-ds4021/bin/python` as the notebook kernel.

Create the environment inside the repository folder and do not move or rename the folder afterwards. Virtual environments store absolute paths, so moving one breaks its `jupyter`, `pip`, and `activate` scripts. If that happens, delete the environment and create it again.

Open the notebooks in `NOTEBOOKS/` and run all cells from top to bottom. They find the data whether the kernel starts in the repository root or in `NOTEBOOKS/`.

| Notebook | Approximate runtime | Notes |
| --- | --- | --- |
| `Final_Reporting_Set.ipynb` | about 1 minute | Uses local data only. Writes tables and figures to `OUTPUT/`. |
| `DS4021Final_Student1.ipynb` | about 1 minute | Local development data. |
| `DS4021Final_Student2.ipynb` | under 1 minute | Reads development CSVs from GitHub (needs internet) and writes `student2_cv_results.csv` to the working directory. |
| `DS4021Final_Student3.ipynb` | under 1 minute | Local development data. |
| `Descriptive_Analysis.ipynb` | under 1 minute | Reads development CSVs from GitHub (needs internet). |

Runtimes were measured on an Apple silicon Mac; slower machines and Google Colab take longer.

To re-run the group notebook headlessly and save its outputs:

```bash
jupyter nbconvert --to notebook --execute --inplace NOTEBOOKS/Final_Reporting_Set.ipynb
```

**Do not save re-executed copies of the individual notebooks over the originals.** They must stay identical to the submitted versions. To re-run one, write the result elsewhere, for example `jupyter nbconvert --to notebook --execute --output-dir /tmp/rerun NOTEBOOKS/DS4021Final_Student1.ipynb`.

## Group methodology: standardized cross-validation

The individual notebooks used different validation designs: Ali used 12-month windows, while Olivia and William used 22-month windows. Their scores are therefore not directly comparable. The group notebook re-evaluates everything under one protocol:

- **Same data:** the same 132 development months (2012-01 to 2022-12) for every model, after dropping the first 12 months needed for lagged features.
- **Folds:** five expanding-window time-series folds with 12-month validation windows (validation years 2018 through 2022, training on 72 to 120 months).
- **Metrics:** mean fold RMSE is the primary selection metric. MAE, R², fold standard deviations, and pooled out-of-fold R² are supporting metrics.
- **No re-tuning:** every model reuses the hyperparameters its author selected.
- **Leakage control:** all learned preprocessing (imputation, scaling, and the network's input and target standardization) is fit on each fold's training months only. The neural network predicts the monthly price change, which is converted back to a price level before scoring.
- **Forecast-safe features:** same-month drought (`dsci_mean`, `dsci_max`) is not known when forecasting month *t*, so it is excluded from the primary comparison. The original 11-feature models that include it appear only in a separately labeled sensitivity analysis.
- **Ablations:** a drought ablation compares each model with and without lagged drought features. A controlled ablation holds hyperparameters fixed for the two pairs whose original settings differed (Ridge and the neural network).
- **Baseline:** persistence (forecast = last month's price) is evaluated on the same folds.

Seeds are fixed (42) and all forecasts are rolling one-month-ahead predictions that assume last month's observed price is available.

## Results

### Standardized development CV (primary comparison, mean of 5 folds)

| Model | Features | RMSE | MAE | RMSE vs. persistence |
| --- | --- | ---: | ---: | ---: |
| **PyTorch NN** | momentum only (`price_change1`) | **0.1317** | **0.1053** | **−11.1%** |
| Persistence | last month's price | 0.1482 | 0.1175 | — |
| PyTorch NN | price trends | 0.1490 | 0.1197 | +0.6% |
| PyTorch NN | price trends + lagged drought | 0.1501 | 0.1205 | +1.3% |
| SVR | price + season | 0.1633 | 0.1300 | +10.2% |
| Ridge | price + season | 0.1656 | 0.1372 | +11.8% |
| SVR | price + season + lagged drought | 0.1925 | 0.1615 | +29.9% |
| Gradient Boosting | price + season | 0.2091 | 0.1831 | +41.1% |
| Random Forest | price + season | 0.2248 | 0.1960 | +51.7% |
| Ridge | price + season + lagged drought | 0.2435 | 0.2100 | +64.4% |
| Gradient Boosting | price + season + lagged drought | 0.3106 | 0.2710 | +109.6% |
| Random Forest | price + season + lagged drought | 0.3493 | 0.2921 | +135.8% |

RMSE and MAE are in USD/kg. Only the momentum-only network beat persistence. Adding lagged drought features increased RMSE for every model family (Ridge +47%, SVR +18%, Random Forest +55%, Gradient Boosting +49%, neural network +0.8%), and this held when hyperparameters were controlled.

### Final reporting set (36 months, January 2023 to December 2025)

| Model | RMSE | MAE | R² | RMSE vs. persistence |
| --- | ---: | ---: | ---: | ---: |
| **PyTorch NN (momentum only)** | **0.1459** | **0.1091** | 0.973 | **−14.7%** |
| Persistence | 0.1711 | 0.1346 | 0.962 | — |

The selected network was frozen before the reporting data were loaded. It has one ReLU hidden layer with 8 units, and was trained with learning rate 0.01, weight decay 0.1, and 200 epochs. It was refit once on all 132 development months, and its weights and scaling were held fixed for all 36 reporting months.

Within these data and models, California drought conditions did not add measurable one-month-ahead predictive value beyond recent price history. This is a predictive conclusion, not a causal one. See the findings and limitations sections of `Final_Reporting_Set.ipynb` for details.

### Exported outputs (`OUTPUT/`)

| File | Contents |
| --- | --- |
| `model_configurations.csv` | Every evaluated configuration, its hyperparameters, and their origin |
| `standardized_cv_summary.csv` | Consolidated standardized CV metrics (primary, baseline, sensitivity) |
| `standardized_cv_fold_results.csv` | RMSE, MAE, and R² for every configuration and fold |
| `drought_ablation.csv` | With- vs. without-drought comparison and same-month sensitivity |
| `controlled_drought_ablation.csv` | Ablation with hyperparameters held fixed |
| `final_reporting_metrics.csv` | Final reporting-set RMSE, MAE, R², and change vs. persistence |
| `final_reporting_by_year.csv` | Reporting-set RMSE by calendar year |
| `final_reporting_predictions.csv` | Monthly actual prices, forecasts, and residuals for 2023 to 2025 |
| `evaluation_stages.csv` | Individual CV vs. standardized CV vs. final reporting results |
| `fig_standardized_cv_rmse.png` | Standardized CV RMSE by configuration |
| `fig_drought_ablation.png` | Drought ablation by model family |
| `fig_final_reporting_forecasts.png` | Actual vs. predicted prices on the reporting set |
| `fig_final_reporting_residuals.png` | Reporting-set residuals over time |

All files are regenerated when `Final_Reporting_Set.ipynb` runs.

## Known issues and limitations

- **Reporting files are not read-only in Git checkouts.** The split script set them to read-only, but Git does not keep file permissions. The development, reporting, and `fullsets/` files all match the hashes in `Data/split_manifest.json`, and the group notebook re-checks the hashes before using the reporting set.
- **Remote data in two notebooks.** `Descriptive_Analysis.ipynb` loads data from `raw.githubusercontent.com/alibpowell/DS4021Final/main/...`. `DS4021Final_Student2.ipynb` uses the repository's old name, `.../alibpowell/DS3022Final/main/...`, which works only through GitHub's redirect after the rename. Both need internet access and read whatever is on the `main` branch at run time. The submitted notebooks are kept unchanged, so these URLs are not edited.
- **Individual notebook outputs come from older environments.** Re-running them with the pinned versions completes without errors, but results may differ slightly from their saved outputs.
- **Forecasting assumption.** All forecasts assume last month's export price is available when forecasting. Real publication delays would reduce accuracy for every model, including persistence.

## References

- Almond Board of California. “Why California Almonds Lead the World in Quality, Innovation, & Sustainability.” Almonds.org. Accessed 10 Nov. 2026.
- Swegal, Hayden. “The Rise and Fall of Almond Prices: Asia, Drought, and Consumer Preference.” *Beyond the Numbers*, vol. 6, no. 12, U.S. Bureau of Labor Statistics, 12 Oct. 2017.
- United States Department of Agriculture, Foreign Agricultural Service. “Standard Query.” *Global Agricultural Trade System*, <https://apps.fas.usda.gov/gats/ExpressQuery1.aspx>. Accessed 16 Nov. 2026.
- “Drought Severity and Coverage Index.” *U.S. Drought Monitor*, National Drought Mitigation Center, University of Nebraska–Lincoln, <https://droughtmonitor.unl.edu/DmData/DataDownload/DSCI.aspx>. Accessed 16 Nov. 2026.

