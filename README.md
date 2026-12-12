# MachineLearning

Classical machine-learning notebooks: XGBoost, logistic regression, and from-scratch k-NN and OLS, applied to Alzheimer's gene expression, housing values, retail sales and other tabular datasets. Neural-network work is in a separate repo, [NeuralNetworks](https://github.com/kevinmsong/NeuralNetworks).

**Status:** Learning archive (2023), not maintained. Most notebooks date from 2020; the Alzheimer's project was added in 2023.

## Projects

All results below are copied from the saved notebook outputs. The notebooks were not re-run for this README.

| Path | Year | What it does | Data | Key result (saved output) |
|------|------|--------------|------|---------------------------|
| `Alzheimers/` | 2023 | Classifies Alzheimer's disease (AD) vs non-AD postmortem human brain samples from GEO [GSE36980](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE36980) (Affymetrix GPL6244 microarray; 79 samples, 25,293 gene-annotated probes as features) with `LogisticRegressionCV` (5-fold CV chooses the regularization strength). `DataImport.R` parses a locally downloaded `GSE36980_family.soft` with GEOquery and writes the three CSVs. The SOFT file is not committed: download the family SOFT file from GEO first, or drop the `filename` argument from `getGEO` to let GEOquery fetch it | `data_ad.csv` and `data_non_ad.csv` committed; `data_platform.csv` is not committed but `DataImport.R` writes it (needs the SOFT file) | Macro F1 0.92, accuracy 0.93 on a 15-sample hold-out (11 non-AD, 4 AD) |
| `RealEstatePrediction/` | 2020 | XGBoost regression of 2021 full cash value (`fcv_21`) from parcel attributes and the 2016-2020 values (`fcv_16` to `fcv_20`). Hyperparameters come from `RandomizedSearchCV` (50 draws, 5-fold CV) on the training split | `data.txt` (101,661 rows x 26 columns) is not committed and its source is not documented; the tuned model `xgb_best.pkl` (21 MB) is committed | Test RMSE 8,568 (units of `fcv_21`) on a 30% hold-out; best 5-fold CV RMSE 12,930 on the training split |
| `AnthemMiniProject.ipynb` | 2020 | Exploratory analysis and an XGBoost classifier predicting whether a policyholder calls to renew (`Call_Flag`, 3.66% positive), with `scale_pos_weight` for class imbalance and early stopping on a validation split (60/20/20 split) | `Anthem_Mini_Project.csv` (130,086 rows) is not committed | Renewal-class F1 0.21 (precision 0.30, recall 0.17); macro F1 0.60 on the 26,018-row test split |
| `CostEffectiveMaintenance.ipynb` | 2020 | Two-stage XGBoost on the Scania APS failure data. Stage 1 classifies APS-related vs non-APS failures; stage 2 is trained on stage 1's test split to predict which trucks stage 1 misclassifies (the "cost-ineffective" maintenance cases) | `train.csv` and `test.csv` are not committed; the notebook concatenates and reshuffles them, then re-splits 38,000 / 7,600 / 30,400 | Stage 1: positive-class F1 0.80, macro F1 0.90 and cost 78,010 (10 x FP + 500 x FN) on the 30,400-row test split. Stage 2: positive-class F1 0.17 on its 12,160-row test split |
| `KNearestNeighbors.ipynb` | 2020 | From-scratch k-NN regression (mean of the k nearest targets) on 100 synthetic 2-D points | Synthetic (NumPy) | None reported (single example prediction) |
| `LinearRegression.ipynb` | 2020 | From-scratch simple OLS (closed-form slope and intercept, then wrapped in a small class); an `np.polyfit` line is computed but not used | Synthetic (1,000 points) | Training R^2 0.935 |
| `RetailDemandForecasting.ipynb` | 2020 | Loads Walmart weekly store/department sales tables from a MySQL database (SQLAlchemy + PyMySQL), adds 10-year bond yield and quarterly GDP features, aggregates to store-week level and fits an XGBoost regressor with early stopping | Database tables and the bond/GDP CSVs are not committed. After dropping rows with missing values, training weeks run 2011-11-11 to 2012-10-26 (unlabeled test weeks 2012-11-02 to 2013-04-26). The connection URL is read from the `RETAIL_DB_URL` environment variable | None reported (feature importances only) |
| `SongAnalytica.ipynb` | 2020 | Toy XGBoost classifier relating U.S. presidential approval features to serving two or more terms ([approval-rating context](https://en.wikipedia.org/wiki/United_States_presidential_approval_rating)). Trains on the 32nd-40th presidents, validates on the 41st-44th and scores the 45th | `PresidentialApproval.csv` is not committed | Predicted probability 0.587 for the 45th president (illustrative only; 14 rows in total) |

### Sources for the numbers

| Result | Source |
|--------|--------|
| Alzheimer's macro F1 0.92, accuracy 0.93 (n = 15) | [`Alzheimers/Alzheimers.ipynb`](Alzheimers/Alzheimers.ipynb), `classification_report` after `LogisticRegressionCV(cv=5, ...)` |
| Real-estate test RMSE 8568.38, CV RMSE 12930.18 | [`RealEstatePrediction/RealEstatePrediction.ipynb`](RealEstatePrediction/RealEstatePrediction.ipynb), "Prediction" cell and the `rs.best_score_` cell |
| Anthem renewal-class F1 0.21, macro F1 0.60 | [`AnthemMiniProject.ipynb`](AnthemMiniProject.ipynb), final `classification_report` |
| Scania stage 1 F1 0.80 / macro 0.90 / cost 78,010; stage 2 F1 0.17 | [`CostEffectiveMaintenance.ipynb`](CostEffectiveMaintenance.ipynb), Model 1 and Model 2 test reports |
| OLS R^2 0.935 | [`LinearRegression.ipynb`](LinearRegression.ipynb), `get_r_squared` cell |

## Setup

The notebooks were last run with Python 3.7.6 (3.9.7 for `Alzheimers/`) and 2020-era libraries: the CostEffectiveMaintenance training log shows XGBoost 0.90, and RealEstatePrediction was trained with XGBoost 1.0.0 (per its original training log).

```bash
python -m venv .venv
# Windows:      .venv\Scripts\activate
# macOS/Linux:  source .venv/bin/activate
pip install jupyter pandas numpy scipy scikit-learn xgboost matplotlib seaborn sqlalchemy sqlalchemy-utils pymysql
jupyter notebook
```

`Alzheimers/DataImport.R` needs R with the Bioconductor package `GEOquery` and `dplyr`, plus `GSE36980_family.soft` in the working directory (not committed; download the family SOFT file from the GEO GSE36980 page, or remove the `filename = "GSE36980_family.soft"` argument so `getGEO` downloads the series itself).

`RetailDemandForecasting.ipynb` needs a database connection URL in the `RETAIL_DB_URL` environment variable (for example `mysql://<user>:<password>@<host>/<database>`). The original database is not public.

## Known issues

- **Data.** Most input files are not in the repository (see the Data column), so apart from the synthetic-data notebooks (k-NN, OLS) only the Alzheimer's project can be re-run. Its notebook also reads `data_platform.csv`, which is not committed; to produce it, download `GSE36980_family.soft` from GEO (also not committed) and run `DataImport.R`, or remove the `filename` argument from its `getGEO` call so GEOquery downloads the series.
- **Library versions.** Several calls are deprecated or removed in current releases, for example `sklearn.externals.joblib` (RealEstatePrediction), `pd.datetime`, `Series.dt.weekofyear` and `select([table])` (RetailDemandForecasting), positional arguments to `str.split` (Alzheimers) and `fit(early_stopping_rounds=...)` (Anthem, RetailDemandForecasting, SongAnalytica). Expect to pin older versions or update the code.
- **`xgb_best.pkl`** was saved with `sklearn.externals.joblib` and an old XGBoost, so loading it needs a matching environment.
- **Alzheimers.** The first cells load `GSE164788_normalized_counts.csv`, which is not committed and is not used by the model; skip them. The hold-out is the first 15 rows after an unseeded `shuffle`, so the split (and the score) changes on each run, and samples are not grouped by donor or brain region. With 15 test samples the metrics are very noisy.
- **RealEstatePrediction.** The test RMSE (8,568) is lower than the cross-validated RMSE (12,930); the single 30% hold-out may be optimistic. Prior-year values (`fcv_16` to `fcv_20`) are features. The `verbosity=3` XGBoost training log printed by the `rs.fit(...)` cell (about 37.5 MB of the original 37.6 MB notebook) has been cleared from the saved output; the code and all result outputs are unchanged.
- **CostEffectiveMaintenance.** `XGBClassifier(n_classifiers=1000, ...)` is not a valid XGBoost argument; it is ignored and the model trains with the default `n_estimators=100`. Because the original train and test files are pooled and reshuffled, the results are not comparable to the dataset's official test split.
- **LinearRegression.** `random.seed(100)` seeds Python's `random`, not NumPy, so the synthetic data and R^2 change on each run.
- **Repository size.** The repo holds about 42 MB of binaries and data (`xgb_best.pkl`, the GSE36980 CSVs).

## Third-party material

The MIT License covers only the original code and notebook text in this repository. It does not cover:

- `Alzheimers/data_ad.csv` and `Alzheimers/data_non_ad.csv`, expression values exported from the public GEO series GSE36980 (platform GPL6244) by `DataImport.R`. Cite the original GEO submission when reusing them.
- The external datasets the notebooks read but that are not included: GEO GSE164788 counts, the Scania APS failure data, the Walmart sales tables, the Anthem policyholder dataset, the real-estate `data.txt`, the presidential approval CSV, and the bond-yield and GDP CSVs. These remain under their owners' terms.

## License

Released under the [MIT License](LICENSE).
