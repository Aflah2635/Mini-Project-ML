# Startup Profit Prediction

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-F7931E?logo=scikitlearn&logoColor=white)

[Back to project index](../README.md#project-index)

## Contents

- [Project overview](#project-overview)
- [Problem statement and objectives](#problem-statement-and-objectives)
- [Technologies used](#technologies-used)
- [Dataset description](#dataset-description)
- [File and folder structure](#file-and-folder-structure)
- [File descriptions](#file-descriptions)
- [Project workflow](#project-workflow)
- [Exploratory analysis and visualization](#exploratory-analysis-and-visualization)
- [Preprocessing and feature engineering](#preprocessing-and-feature-engineering)
- [Model training and testing](#model-training-and-testing)
- [Model evaluation and results](#model-evaluation-and-results)
- [Saved models and artifacts](#saved-models-and-artifacts)
- [Installation and dependencies](#installation-and-dependencies)
- [How to run](#how-to-run)
- [Key findings](#key-findings)
- [Limitations](#limitations)
- [Future enhancements](#future-enhancements)
- [Attribution](#attribution)

## Project overview

Estimate startup profit from research and development spending, administration spending, marketing spending, and state. The notebook demonstrates categorical encoding alongside a multiple linear regression model.

## Problem statement and objectives

- Explore relationships between business spending and profit.
- Encode state and evaluate a regression baseline.

## Technologies used

| Technology | Category | Purpose in this project |
| --- | --- | --- |
| Python 3 | Language | Notebook code and data-processing workflow |
| pandas | Data analysis | DataFrames, inspection, and tabular transformations |
| NumPy | Numerical computing | Imported; no direct NumPy API calls in the saved notebook code |
| Matplotlib | Visualization | Plot creation and display; see the visualization section |
| Seaborn | Visualization | Statistical charts and exploratory visualization |
| Jupyter Notebook / Google Colab | Development environment | Python kernel and Colab metadata are recorded |
| scikit-learn | Machine learning | Feature preparation, fitting, prediction, and implemented metrics |

## Dataset description

The notebook reads `50_Startups.csv` directly from `https://raw.githubusercontent.com/arib168/data/main/50_Startups.csv`; no local CSV is included. The saved outputs show 50 rows, five columns, three state categories, no missing values, and no duplicates. There are four raw predictors and one target, `Profit`. These are historical notebook observations; the remote file was not downloaded or rechecked during documentation. The upstream publisher, currency units, and license are not established by the mirror URL.

| Field | Type / role | Description |
| --- | --- | --- |
| R&D Spend | Numerical input | Research and development spending |
| Administration | Numerical input | Administration spending |
| Marketing Spend | Numerical input | Marketing spending |
| State | Categorical input | Three state categories in saved outputs |
| Profit | Numerical target | Recorded profit value |

## File and folder structure

```text
startup-profit-regression/
├── profit_calculation.ipynb  # Main analysis with embedded tables, plots, and saved outputs
└── README.md  # Project documentation, dataset schema, results, setup, and limitations
```

## File descriptions

| File or folder | File type | Description |
| --- | --- | --- |
| [profit_calculation.ipynb](profit_calculation.ipynb) | Jupyter notebook | Main analysis with embedded tables, plots, and saved outputs |
| [README.md](README.md) | Markdown | Project documentation, dataset schema, results, setup, and limitations |

## Project workflow

1. Load the remote CSV and inspect descriptive statistics, shape, missingness, and duplicates.
2. Visualize spending/profit associations and state distributions.
3. Apply `make_column_transformer` with `OneHotEncoder(handle_unknown='ignore')` to `State`, passing numerical fields through; the transformed matrix has six columns.
4. Split the encoded matrix, fit `LinearRegression()`, predict held-out profits, and compute R².

## Exploratory analysis and visualization

An annotated correlation heatmap, pair plot, R&D/profit and marketing/profit scatter plots, state/profit box plot, profit histogram, and state count bar/pie charts are implemented.

## Preprocessing and feature engineering

Three state indicator columns plus `R&D Spend`, `Administration`, and `Marketing Spend` yield six features. Encoding is fitted on the whole dataset before splitting. No scaling or automated feature selection is used.

## Model training and testing

**Learning type:** Supervised regression. **Algorithm:** Multiple linear regression.

`LinearRegression()` uses default parameters. The 80/20 split with `random_state=42` produces 40 training rows and 10 test rows. No cross-validation or tuning is implemented.

## Model evaluation and results

Results come from the saved outputs of [profit_calculation.ipynb](profit_calculation.ipynb), cell 22 (one-based numbering, including blank cells). They were not recomputed or independently reproduced. Data, preprocessing, or package changes can change them.

| Metric / model | Recorded result |
| --- | --- |
| R² | 0.8987266414319133 |

## Saved models and artifacts

No CSV, model, fitted encoder, or prediction file is saved locally; plots and results are embedded in the notebook.

## Installation and dependencies

Use Python 3 and a dedicated virtual environment as described in the [repository setup](../README.md#installation). From the repository root:

```bash
cd "startup-profit-regression"
python -m pip install numpy pandas matplotlib seaborn "scikit-learn>=1.4" jupyter
jupyter notebook
```

This folder has no requirements file. The command lists packages needed by its imports and the notebook interface; no dependency file was created.

The imported `root_mean_squared_error` API requires scikit-learn 1.4 or later. It is imported but not called in this notebook.

Exact Python and complete package versions for the saved execution are not recorded. These are setup instructions, not a verified environment lock.

## How to run

Open [profit_calculation.ipynb](profit_calculation.ipynb) to inspect saved outputs without executing cells. To reproduce the analysis later, use a separate working copy and run cells from top to bottom after resolving these prerequisites. Modelling cells fit estimators; export cells can write artifacts. No notebook was executed for this documentation.

The dataset loads from a remote source. Network access is needed unless the data is already available locally; no dataset file is bundled.

For notebook prediction, prepare inputs in the documented order and use the fitted estimator. Apply any fitted scaler/encoder to new inputs without refitting it on those inputs.

## Key findings

The saved holdout R² is about 0.899. MAE, MAPE, and RMSE are imported but not calculated or recorded; R² is not classification accuracy.

## Limitations

- Only 10 observations are used for testing.
- The data is loaded from an unpinned remote URL, so availability and content may change.
- Encoding precedes splitting, and no independent validation is recorded.

## Future enhancements

These are proposals, not implemented functionality.

- Fit the encoder on training rows within a pipeline.
- Record MAE/RMSE and validate across multiple splits.
- Document a versioned dataset source and its units/license.

## Attribution

Earlier project documentation credits **Ajith**. This project-level attribution is preserved; repository-wide authorship is not independently established.
