# Advertising Sales Prediction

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

## Project overview

Estimate product sales from TV, radio, and newspaper advertising budgets. The notebook combines exploratory plots with an ordinary least-squares regression baseline.

## Problem statement and objectives

- Inspect the relationship between each advertising channel and sales.
- Fit a three-feature regression model and compare held-out predictions with observed sales.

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

The local CSV contains 200 records, three numerical predictors, and the `Sales` target. Budget and sales units, original publisher, and dataset license are not recorded.

Counts below were calculated read-only from bundled CSVs before preprocessing. Types describe stored non-missing values, not a guaranteed pandas dtype; integer-valued columns with blanks may load as floats. Blank/common NA tokens count as missing; zero does not. Units/code meanings are given only where supported.

#### a5334f6b-a236-474f-ad88-3974a2627ecc.csv

[a5334f6b-a236-474f-ad88-3974a2627ecc.csv](a5334f6b-a236-474f-ad88-3974a2627ecc.csv) is a CSV with **200 records**, **4 columns**, and **0 exact duplicate rows** beyond their first occurrences.

| Field | CSV value type | Missing cells | Description / use |
| --- | --- | --- | --- |
| `TV` | decimal | 0 | TV advertising budget; input |
| `Radio` | decimal | 0 | Radio advertising budget; input |
| `Newspaper` | decimal | 0 | Newspaper advertising budget; input |
| `Sales` | decimal | 0 | Sales value; target |

## File and folder structure

```text
advertising-sales-regression/
├── a5334f6b-a236-474f-ad88-3974a2627ecc.csv  # Local tabular dataset used by the notebook
├── advertising.ipynb  # Main analysis with embedded tables, plots, and saved outputs
├── README.md  # Project documentation, dataset schema, results, setup, and limitations
└── requirements.txt  # Existing pip dependency list; not a locked environment
```

## File descriptions

| File or folder | File type | Description |
| --- | --- | --- |
| [a5334f6b-a236-474f-ad88-3974a2627ecc.csv](a5334f6b-a236-474f-ad88-3974a2627ecc.csv) | CSV dataset | Local tabular dataset used by the notebook |
| [advertising.ipynb](advertising.ipynb) | Jupyter notebook | Main analysis with embedded tables, plots, and saved outputs |
| [README.md](README.md) | Markdown | Project documentation, dataset schema, results, setup, and limitations |
| [requirements.txt](requirements.txt) | Dependency manifest | Existing pip dependency list; not a locked environment |

## Project workflow

1. Load the CSV and check duplicates, missing values, and inferred data types; no missing-value imputation or duplicate removal is needed in the recorded run.
2. Explore advertising budgets against sales, then set `X = [TV, Radio, Newspaper]` and `y = Sales`.
3. Split the records, fit `LinearRegression()`, predict on the held-out subset, and create an actual/predicted/absolute-error table.

## Exploratory analysis and visualization

Scatter pair plots of each advertising channel against sales, three regression plots, an annotated correlation heatmap, a full pair plot, and feature histograms are implemented.

## Preprocessing and feature engineering

All three budget columns are used directly. There is no feature scaling, encoding, engineered feature, or automated feature selection.

## Model training and testing

**Learning type:** Supervised regression. **Algorithm:** Multiple linear regression.

`LinearRegression()` uses its library defaults. The split is 80% training / 20% testing (`random_state=42`): 160 training rows and 40 test rows. No cross-validation or hyperparameter search is implemented.

## Model evaluation and results

Results come from the saved outputs of [advertising.ipynb](advertising.ipynb), cell 22 (one-based numbering, including blank cells). They were not recomputed or independently reproduced. Data, preprocessing, or package changes can change them.

| Metric / model | Recorded result |
| --- | --- |
| MAE | 1.2748262109549338 |
| MAPE (fraction) | 0.10880888971170635 |
| MSE | 2.9077569102710896 |
| RMSE | 1.7052146229349223 |
| R² | 0.9059011844150826 |

## Saved models and artifacts

No model, scaler, prediction CSV, or export code is present; predictions and plots are stored inside the notebook.

## Installation and dependencies

Use Python 3 and a dedicated virtual environment as described in the [repository setup](../README.md#installation). From the repository root:

```bash
cd "advertising-sales-regression"
python -m pip install -r requirements.txt
jupyter notebook
```

The existing [requirements.txt](requirements.txt) lists:

```text
numpy
pandas
matplotlib
seaborn
scikit-learn>=1.4
jupyter
```

The imported `root_mean_squared_error` API requires scikit-learn 1.4 or later. This matches the existing manifest.

Exact Python and complete package versions for the saved execution are not recorded. These are setup instructions, not a verified environment lock.

## How to run

Open [advertising.ipynb](advertising.ipynb) to inspect saved outputs without executing cells. To reproduce the analysis later, use a separate working copy and run cells from top to bottom after resolving these prerequisites. Modelling cells fit estimators; export cells can write artifacts. No notebook was executed for this documentation.

The saved loading cells use Google Colab paths beginning with `/content/`. In Colab, upload the relevant CSVs. For local Jupyter, set the paths in a separate working copy to files beside the notebook:

```python
df = pd.read_csv("a5334f6b-a236-474f-ad88-3974a2627ecc.csv")
```

For notebook prediction, prepare inputs in the documented order and use the fitted estimator. Apply any fitted scaler/encoder to new inputs without refitting it on those inputs.

## Key findings

The recorded holdout R² is about 0.906. MAPE is approximately 10.88%; the stored value is a fraction, not a percentage. MAE and RMSE use the target's unspecified sales unit, while MSE uses its square.

## Limitations

- Only one random holdout is evaluated; no independent temporal or external validation is recorded.
- Associations between budgets and sales do not establish the causal effect of advertising.

## Future enhancements

These are proposals, not implemented functionality.

- Check residuals and regression assumptions.
- Use cross-validation and document the budget/sales units and original data source.
