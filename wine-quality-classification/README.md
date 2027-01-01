# Wine Quality Classification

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

Classify integer wine-quality scores using wine type and 11 physicochemical measurements. The notebook includes deduplication, clipping, scaling, KNN evaluation, and Joblib exports.

## Problem statement and objectives

- Explore red and white wine measurements and prepare a numerical feature table.
- Evaluate a multiclass KNN baseline and record the accompanying model/scaler artifacts.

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
| Joblib | Serialization | Writes model/scaler artifacts |
| pickle | Python standard library | Imported but not called; export uses Joblib |

## Dataset description

`winequalityN.csv` contains 6,497 records and 13 columns: 12 inputs including wine type, plus `quality`. There are 1,168 exact duplicates; 5,329 rows remain after removal. Seven measurement columns contain 38 missing cells. Observed raw quality labels span 3 through 9, with counts 30, 216, 2,138, 2,836, 1,079, 193, and 5 respectively. Original source, measurement units, and license are not recorded.

Counts below were calculated read-only from bundled CSVs before preprocessing. Types describe stored non-missing values, not a guaranteed pandas dtype; integer-valued columns with blanks may load as floats. Blank/common NA tokens count as missing; zero does not. Units/code meanings are given only where supported.

#### winequalityN.csv

[winequalityN.csv](winequalityN.csv) is a CSV with **6,497 records**, **13 columns**, and **1,168 exact duplicate rows** beyond their first occurrences.

| Field | CSV value type | Missing cells | Description / use |
| --- | --- | --- | --- |
| `type` | text | 0 | Wine type; red=0, white=1 |
| `fixed acidity` | decimal | 10 | Fixed-acidity measurement; input |
| `volatile acidity` | decimal | 8 | Volatile-acidity measurement; input |
| `citric acid` | decimal | 3 | Citric-acid measurement; input |
| `residual sugar` | decimal | 2 | Residual-sugar measurement; input |
| `chlorides` | decimal | 2 | Chloride measurement; input |
| `free sulfur dioxide` | decimal | 0 | Free sulfur-dioxide measurement; input |
| `total sulfur dioxide` | decimal | 0 | Total sulfur-dioxide measurement; input |
| `density` | decimal | 0 | Density measurement; input |
| `pH` | decimal | 9 | pH measurement; input |
| `sulphates` | decimal | 4 | Sulphate measurement; input |
| `alcohol` | decimal | 0 | Alcohol-content measurement; input |
| `quality` | integer-valued | 0 | Integer quality label; target |

## File and folder structure

```text
wine-quality-classification/
├── knn_wine.pkl  # Wine KNN classifier artifact; exported by notebook
├── README.md  # Project documentation, dataset schema, results, setup, and limitations
├── scaler_wine.pkl  # Wine StandardScaler artifact; exported by notebook
├── wine_quality_prediction.ipynb  # Main analysis with embedded tables, plots, and saved outputs
└── winequalityN.csv  # Local tabular dataset used by the notebook
```

## File descriptions

| File or folder | File type | Description |
| --- | --- | --- |
| [knn_wine.pkl](knn_wine.pkl) | Joblib model | Wine KNN classifier artifact; exported by notebook |
| [README.md](README.md) | Markdown | Project documentation, dataset schema, results, setup, and limitations |
| [scaler_wine.pkl](scaler_wine.pkl) | Joblib preprocessing | Wine StandardScaler artifact; exported by notebook |
| [wine_quality_prediction.ipynb](wine_quality_prediction.ipynb) | Jupyter notebook | Main analysis with embedded tables, plots, and saved outputs |
| [winequalityN.csv](winequalityN.csv) | CSV dataset | Local tabular dataset used by the notebook |

## Project workflow

1. Map red=0 and white=1; remove duplicate records and inspect summaries and missingness.
2. Fill seven columns using `df[col].fillna(df[i].mean())`. Under sequential execution, the preceding loop leaves `i` equal to `quality`, so the same target mean fills every selected column.
3. Plot correlations and per-column box plots. Clip fixed acidity separately for red (3.95–12.35) and white (4.80–8.80) wine; apply IQR clipping to citric acid and separately by type to residual sugar.
4. Set inputs to all fields except `quality`, split the data, fit training-only `StandardScaler`, and train KNN.
5. Record accuracy and a confusion matrix, then export the model and scaler through Joblib.

## Exploratory analysis and visualization

Unique values, frequency tables, descriptive statistics, missingness summaries, a correlation heatmap, and a box plot for every listed column are implemented.

## Preprocessing and feature engineering

Input order: `type`, `fixed acidity`, `volatile acidity`, `citric acid`, `residual sugar`, `chlorides`, `free sulfur dioxide`, `total sulfur dioxide`, `density`, `pH`, `sulphates`, `alcohol`. All are standardized after the split. Clipping and erroneous target-mean filling occur before splitting.

## Model training and testing

**Learning type:** Supervised multiclass classification. **Algorithm:** K-nearest neighbors (k=5).

`KNeighborsClassifier(n_neighbors=5)` uses other defaults. A 70/30 split with `random_state=42` gives 3,730 training and 1,599 test rows. There is no stratification, tuning, or cross-validation. Quality is treated as seven categorical labels rather than as a continuous regression target.

## Model evaluation and results

Results come from the saved outputs of [wine_quality_prediction.ipynb](wine_quality_prediction.ipynb), cell 44 (one-based numbering, including blank cells). They were not recomputed or independently reproduced. Data, preprocessing, or package changes can change them.

| Metric / model | Recorded result |
| --- | --- |
| Accuracy | 51.28% |

### Confusion matrix (class order: 3, 4, 5, 6, 7, 8, 9)

Saved output, cell 42:

```text
array([[  0,   0,  12,   1,   0,   0,   0],
       [  0,   7,  36,  21,   2,   0,   0],
       [  0,   6, 325, 186,   9,   0,   0],
       [  0,   7, 199, 400,  92,   1,   0],
       [  0,   1,  25, 142,  88,   0,   0],
       [  0,   0,   4,  18,  15,   0,   0],
       [  0,   0,   0,   2,   0,   0,   0]])
```

Matrix rows are actual classes and columns are predicted classes, in the stated class order.

## Saved models and artifacts

`knn_wine.pkl` and `scaler_wine.pkl` are present and are written by `joblib.dump` in the notebook. Static metadata identifies KNeighborsClassifier and StandardScaler; raw arrays in the Joblib format limit full inspection without deserialization. The notebook uses k=5, but artifact-to-run identity and inference compatibility were not executed or independently validated. For later inference, reproduce the documented preprocessing, preserve feature order, apply the saved scaler, and then call the saved classifier. Do not silently substitute corrected preprocessing into these existing artifacts.

## Installation and dependencies

Use Python 3 and a dedicated virtual environment as described in the [repository setup](../README.md#installation). From the repository root:

```bash
cd "wine-quality-classification"
python -m pip install numpy pandas matplotlib seaborn scikit-learn joblib jupyter
jupyter notebook
```

This folder has no requirements file. The command lists packages needed by its imports and the notebook interface; no dependency file was created.

Exact Python and complete package versions for the saved execution are not recorded. These are setup instructions, not a verified environment lock.

## How to run

Open [wine_quality_prediction.ipynb](wine_quality_prediction.ipynb) to inspect saved outputs without executing cells. To reproduce the analysis later, use a separate working copy and run cells from top to bottom after resolving these prerequisites. Modelling cells fit estimators; export cells can write artifacts. No notebook was executed for this documentation.

The saved loading cells use Google Colab paths beginning with `/content/`. In Colab, upload the relevant CSVs. For local Jupyter, set the paths in a separate working copy to files beside the notebook:

```python
df = pd.read_csv("winequalityN.csv")
```

For notebook prediction, prepare inputs in the documented order and use the fitted estimator. Apply any fitted scaler/encoder to new inputs without refitting it on those inputs.

## Key findings

The saved matrix shows most correct predictions in classes 5 and 6 and no correct predictions for classes 3, 8, or 9. `classification_report` is imported but never called; per-class precision/recall/F1 are not stored.

## Limitations

- The missing-value cell uses the target's mean rather than each feature's mean. It also includes test-target information because filling happens before the split; the recorded score inherits this defect.
- Clipping thresholds are derived before the split, creating additional validation leakage.
- The target is imbalanced, and rare classes have very few observations.
- The scaler alone does not reproduce earlier mapping, imputation, or clipping. No end-to-end inference pipeline is serialized.

## Future enhancements

These are proposals, not implemented functionality.

- Correct imputation in a future code revision and fit every learned preprocessing step only on training data.
- Use stratified validation, per-class metrics, and cross-validated neighbor tuning.
- Save a complete preprocessing/model pipeline with a documented input schema.
