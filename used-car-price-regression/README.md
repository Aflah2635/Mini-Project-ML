# Used Car Price Prediction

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

Explore vehicle specifications and ownership details, engineer numerical and categorical features, and estimate used-car prices with linear regression.

## Problem statement and objectives

- Convert mixed text/numeric vehicle attributes into model inputs.
- Compare held-out price predictions with the labelled training data and inspect a separate unlabelled dataset.

## Technologies used

| Technology | Category | Purpose in this project |
| --- | --- | --- |
| Python 3 | Language | Notebook code and data-processing workflow |
| pandas | Data analysis | DataFrames, inspection, and tabular transformations |
| NumPy | Numerical computing | Uses np.nan when parsing vehicle fields |
| Matplotlib | Visualization | Plot creation and display; see the visualization section |
| Seaborn | Visualization | Statistical charts and exploratory visualization |
| Jupyter Notebook / Google Colab | Development environment | Python kernel and Colab metadata are recorded |
| scikit-learn | Machine learning | Feature preparation, fitting, prediction, and implemented metrics |

## Dataset description

`train-data.csv` contains 6,019 rows and 14 columns; `test-data (1).csv` contains 1,234 rows and 13 columns, without `Price`. The blank CSV header becomes `Unnamed: 0` in pandas. There are 12 raw candidate predictors after excluding that index and the training target. Price currency/unit, original source, and license are not recorded. `Mileage` contains both kmpl and km/kg strings; `Engine` and `Power` contain CC and bhp suffixes.

Counts below were calculated read-only from bundled CSVs before preprocessing. Types describe stored non-missing values, not a guaranteed pandas dtype; integer-valued columns with blanks may load as floats. Blank/common NA tokens count as missing; zero does not. Units/code meanings are given only where supported.

#### test-data (1).csv

[test-data (1).csv](test-data%20%281%29.csv) is a CSV with **1,234 records**, **13 columns**, and **0 exact duplicate rows** beyond their first occurrences.

| Field | CSV value type | Missing cells | Description / use |
| --- | --- | --- | --- |
| `(blank header)` | integer-valued | 0 | Exported row index; pandas names it Unnamed: 0; dropped |
| `Name` | text | 0 | Vehicle name; first word supplies Brand, original text dropped |
| `Location` | text | 0 | Vehicle location; one-hot encoded |
| `Year` | integer-valued | 0 | Vehicle year; numerical input |
| `Kilometers_Driven` | integer-valued | 0 | Recorded distance in kilometers; input |
| `Fuel_Type` | text | 0 | Fuel category; one-hot encoded |
| `Transmission` | text | 0 | Transmission category; one-hot encoded |
| `Owner_Type` | text | 0 | Ownership category; one-hot encoded |
| `Mileage` | text | 0 | Mileage text with kmpl or km/kg suffix; parsed numerically |
| `Engine` | text | 10 | Engine capacity text with CC suffix; parsed numerically |
| `Power` | text | 10 | Power text with bhp suffix and null tokens; parsed numerically |
| `Seats` | integer-valued | 11 | Seat count; missing values imputed |
| `New_Price` | text | 1052 | New-price text; dropped |

#### train-data.csv

[train-data.csv](train-data.csv) is a CSV with **6,019 records**, **14 columns**, and **0 exact duplicate rows** beyond their first occurrences.

| Field | CSV value type | Missing cells | Description / use |
| --- | --- | --- | --- |
| `(blank header)` | integer-valued | 0 | Exported row index; pandas names it Unnamed: 0; dropped |
| `Name` | text | 0 | Vehicle name; first word supplies Brand, original text dropped |
| `Location` | text | 0 | Vehicle location; one-hot encoded |
| `Year` | integer-valued | 0 | Vehicle year; numerical input |
| `Kilometers_Driven` | integer-valued | 0 | Recorded distance in kilometers; input |
| `Fuel_Type` | text | 0 | Fuel category; one-hot encoded |
| `Transmission` | text | 0 | Transmission category; one-hot encoded |
| `Owner_Type` | text | 0 | Ownership category; one-hot encoded |
| `Mileage` | text | 2 | Mileage text with kmpl or km/kg suffix; parsed numerically |
| `Engine` | text | 36 | Engine capacity text with CC suffix; parsed numerically |
| `Power` | text | 36 | Power text with bhp suffix and null tokens; parsed numerically |
| `Seats` | integer-valued | 42 | Seat count; missing values imputed |
| `New_Price` | text | 5195 | New-price text; dropped |
| `Price` | decimal | 0 | Used-car price; regression target, unit unspecified |

## File and folder structure

```text
used-car-price-regression/
├── Car_price_prediction.ipynb  # Main analysis with embedded tables, plots, and saved outputs
├── README.md  # Project documentation, dataset schema, results, setup, and limitations
├── requirements.txt  # Existing pip dependency list; not a locked environment
├── test-data (1).csv  # Separate unlabelled vehicle data; preprocessed but not scored
└── train-data.csv  # Labelled vehicle data used for the internal training/validation split
```

## File descriptions

| File or folder | File type | Description |
| --- | --- | --- |
| [Car_price_prediction.ipynb](Car_price_prediction.ipynb) | Jupyter notebook | Main analysis with embedded tables, plots, and saved outputs |
| [README.md](README.md) | Markdown | Project documentation, dataset schema, results, setup, and limitations |
| [requirements.txt](requirements.txt) | Dependency manifest | Existing pip dependency list; not a locked environment |
| [test-data (1).csv](test-data%20%281%29.csv) | CSV dataset | Separate unlabelled vehicle data; preprocessed but not scored |
| [train-data.csv](train-data.csv) | CSV dataset | Labelled vehicle data used for the internal training/validation split |

## Project workflow

1. Inspect missingness, duplicate counts, data types, and categorical frequencies in both CSVs.
2. Derive `Brand` from the first word of `Name`. One-hot encode `Location`, `Fuel_Type`, `Transmission`, `Owner_Type`, and `Brand` using `drop_first=True, dtype=int`.
3. Drop the index, original categorical/text fields, and `New_Price`; strip units from `Mileage`, `Engine`, and `Power`, convert to floats, replace the literal `null` power token with missing values, and fill numerical gaps with each column's mode.
4. Prepare the separate unlabelled table independently. Remove test-only dummy columns and five training dummy columns to align the feature sets.
5. Split the labelled data into a holdout, fit linear regression, predict that holdout, and calculate the saved error metrics.

## Exploratory analysis and visualization

Location and brand horizontal bar plots and category frequency tables cover location, fuel, transmission, owner type, and brand. The brand chart uses row indices and brand strings rather than the previously computed aggregate counts.

## Preprocessing and feature engineering

The labelled table has 48 dummy columns before manual alignment. The six numerical inputs are `Year`, `Kilometers_Driven`, `Mileage`, `Engine`, `Power`, and `Seats`; removing five dummies leaves 49 model inputs. No scaler is fitted. Training `Power` missingness rises from 36 to 143 after parsing `null`; test `Power` missingness rises from 10 to 32. A later zero-seat replacement modifies `dfn` after `x_train` was created, so it does not update the fitted feature table.

## Model training and testing

**Learning type:** Supervised regression. **Algorithm:** Multiple linear regression.

`LinearRegression()` uses library defaults. An 80/20 split of the 6,019 labelled rows uses `random_state=42`: 4,815 training and 1,204 validation rows. The separate 1,234-row CSV is preprocessed, but no prediction or export for it is implemented.

## Model evaluation and results

Results come from the saved outputs of [Car_price_prediction.ipynb](Car_price_prediction.ipynb), cell 122 (one-based numbering, including blank cells). They were not recomputed or independently reproduced. Data, preprocessing, or package changes can change them.

| Metric / model | Recorded result |
| --- | --- |
| MAE | 3.1540307087237927 |
| MSE | 53.315980347269274 |
| RMSE | 7.301779259007305 |
| R² | 0.5667462986640094 |

## Saved models and artifacts

No serialized model, scaler, or prediction file is present; the trained estimator and holdout predictions exist only in notebook execution state and saved outputs.

## Installation and dependencies

Use Python 3 and a dedicated virtual environment as described in the [repository setup](../README.md#installation). From the repository root:

```bash
cd "used-car-price-regression"
python -m pip install -r requirements.txt
jupyter notebook
```

The existing [requirements.txt](requirements.txt) lists:

```text
pandas
numpy
matplotlib
seaborn
scikit-learn
jupyter
```

Exact Python and complete package versions for the saved execution are not recorded. These are setup instructions, not a verified environment lock.

## How to run

Open [Car_price_prediction.ipynb](Car_price_prediction.ipynb) to inspect saved outputs without executing cells. To reproduce the analysis later, use a separate working copy and run cells from top to bottom after resolving these prerequisites. Modelling cells fit estimators; export cells can write artifacts. No notebook was executed for this documentation.

The saved loading cells use Google Colab paths beginning with `/content/`. In Colab, upload the relevant CSVs. For local Jupyter, set the paths in a separate working copy to files beside the notebook:

```python
dt = pd.read_csv("test-data (1).csv")
df = pd.read_csv("train-data.csv")
```

For a clean run of a working copy, supply `from sklearn.metrics import mean_absolute_error, mean_squared_error, r2_score` before the evaluation cell. The original notebook remains unchanged.

For notebook prediction, prepare inputs in the documented order and use the fitted estimator. Apply any fitted scaler/encoder to new inputs without refitting it on those inputs.

## Key findings

The saved holdout R² is about 0.567. These scores describe the internal labelled-data holdout, not the separate unlabelled CSV. MAE/RMSE use the unspecified price unit; MSE uses its square.

## Limitations

- The evaluation cell calls `mean_absolute_error`, `mean_squared_error`, and `r2_score`, but none is imported in the saved source. A clean execution reaches a NameError at evaluation unless these imports are supplied in a separate working copy or kernel.
- Encoding and mode imputation occur before the labelled holdout split; the validation data therefore influences preprocessing.
- Train and unlabelled data use separate dummy encodings and imputation modes. Categories can have inconsistent reference levels, and manual alignment discards information.
- Mileage units are stripped without converting km/kg and kmpl to a common measurement. Brand extraction splits multiword brands and preserves inconsistent spelling/case.
- Two duplicate processed records are detected but are not removed.

## Future enhancements

These are proposals, not implemented functionality.

- Fit a shared preprocessing pipeline only on training data, with robust categorical handling and consistent measurement units.
- Add the missing metric imports in a future code revision and validate a clean restart.
- Use cross-validation, inspect outliers, and implement inference/export for the unlabelled dataset.
