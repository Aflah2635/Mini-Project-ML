# Heart Dataset Classification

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

Compare several classifiers for the dataset's binary heart-related target using 13 numerical or coded input attributes. KNN, Random Forest, and AdaBoost are fitted; Gradient Boosting and XGBoost are only instantiated.

## Problem statement and objectives

- Inspect and impute incomplete clinical-feature records.
- Compare the classifiers actually evaluated in the notebook and examine the KNN error distribution.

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
| XGBoost | ML library | Imported and instantiated only; no fitted result |

## Dataset description

`heart_missining.csv` has 1,025 rows, 13 input fields, and the binary `target` (499 zeros and 526 ones). Read-only CSV analysis finds 717 exact duplicate rows beyond their first occurrences. Six columns contain seven missing cells in total. The source, clinical coding dictionary, measurement units, and license are not supplied; target 0/1 semantics are not explicitly defined in the code.

Counts below were calculated read-only from bundled CSVs before preprocessing. Types describe stored non-missing values, not a guaranteed pandas dtype; integer-valued columns with blanks may load as floats. Blank/common NA tokens count as missing; zero does not. Units/code meanings are given only where supported.

#### heart_missining.csv

[heart_missining.csv](heart_missining.csv) is a CSV with **1,025 records**, **14 columns**, and **717 exact duplicate rows** beyond their first occurrences.

| Field | CSV value type | Missing cells | Description / use |
| --- | --- | --- | --- |
| `age` | integer-valued | 0 | Recorded age field; input |
| `sex` | integer-valued | 0 | Sex code; input |
| `cp` | integer-valued | 0 | Coded cp field; clinical code definitions not supplied |
| `trestbps` | integer-valued | 1 | Recorded trestbps measurement; unit not supplied |
| `chol` | integer-valued | 0 | Recorded chol measurement; unit not supplied |
| `fbs` | integer-valued | 0 | Coded fbs field; threshold definition not supplied |
| `restecg` | integer-valued | 1 | Coded restecg field; code definitions not supplied |
| `thalach` | integer-valued | 1 | Recorded thalach measurement; unit not supplied |
| `exang` | integer-valued | 0 | Coded exang field; code definitions not supplied |
| `oldpeak` | decimal | 0 | Recorded oldpeak measurement; unit not supplied |
| `slope` | integer-valued | 0 | Coded slope field; code definitions not supplied |
| `ca` | integer-valued | 2 | Coded ca field; code definitions not supplied |
| `thal` | integer-valued | 1 | Coded thal field; code definitions not supplied |
| `target` | integer-valued | 0 | Binary target; exact label semantics not supplied |

## File and folder structure

```text
heart-disease-classification/
├── heart_missining.csv  # Local tabular dataset used by the notebook
├── heart_patient.ipynb  # Main analysis with embedded tables, plots, and saved outputs
├── README.md  # Project documentation, dataset schema, results, setup, and limitations
└── requirements.txt  # Existing pip dependency list; not a locked environment
```

## File descriptions

| File or folder | File type | Description |
| --- | --- | --- |
| [heart_missining.csv](heart_missining.csv) | CSV dataset | Local tabular dataset used by the notebook |
| [heart_patient.ipynb](heart_patient.ipynb) | Jupyter notebook | Main analysis with embedded tables, plots, and saved outputs |
| [README.md](README.md) | Markdown | Project documentation, dataset schema, results, setup, and limitations |
| [requirements.txt](requirements.txt) | Dependency manifest | Existing pip dependency list; not a locked environment |

## Project workflow

1. Inspect summary statistics, column values, types, and missingness.
2. Fill every input column's missing values with its full-dataset mode; generate box plots and a numerical correlation heatmap.
3. Split features from `target`, create the holdout, and fit `StandardScaler` only on the training subset.
4. Fit and evaluate KNN, Random Forest, and AdaBoost on the same scaled inputs. Instantiate Gradient Boosting and XGBoost without fitting or evaluating them.

## Exploratory analysis and visualization

A box plot for each of the 13 inputs and a correlation heatmap are implemented. Duplicate rows are not removed by the notebook.

## Preprocessing and feature engineering

All 13 fields other than `target` are used, in CSV order. They are numerically coded already; no new encoding or feature engineering is added. Mode imputation precedes splitting, while standardization follows splitting.

## Model training and testing

**Learning type:** Supervised binary classification. **Algorithm:** KNN, Random Forest, AdaBoost.

The 80/20 split uses `random_state=0`: 820 training rows and 205 test rows. Fitted models are `KNeighborsClassifier(n_neighbors=5)`, `RandomForestClassifier(n_estimators=10, random_state=1)`, and `AdaBoostClassifier(random_state=1)` with remaining parameters at library defaults. `GradientBoostingClassifier()` and `XGBClassifier()` are created but never fitted. There is no cross-validation or tuning.

## Model evaluation and results

Results come from the saved outputs of [heart_patient.ipynb](heart_patient.ipynb), cells 24, 28, 32 (one-based numbering, including blank cells). They were not recomputed or independently reproduced. Data, preprocessing, or package changes can change them.

| Metric / model | Recorded result |
| --- | --- |
| KNN accuracy | 88.29% |
| Random Forest accuracy | 99.02% |
| AdaBoost accuracy (%) | 88.78048780487805 |

### KNN confusion matrix (class order: 0, 1)

Saved output, cell 22:

```text
array([[84, 14],
       [10, 97]])
```

### KNN classification report

Saved output, cell 25:

```text
              precision    recall  f1-score   support

           0       0.89      0.86      0.88        98
           1       0.87      0.91      0.89       107

    accuracy                           0.88       205
   macro avg       0.88      0.88      0.88       205
weighted avg       0.88      0.88      0.88       205
```

Matrix rows are actual classes and columns are predicted classes, in the stated class order.

## Saved models and artifacts

No trained models, scalers, or exported predictions are saved as separate files.

## Installation and dependencies

Use Python 3 and a dedicated virtual environment as described in the [repository setup](../README.md#installation). From the repository root:

```bash
cd "heart-disease-classification"
python -m pip install -r requirements.txt
python -m pip install jupyter
jupyter notebook
```

The existing [requirements.txt](requirements.txt) lists:

```text
numpy
pandas
matplotlib
seaborn
scikit-learn
xgboost
```

Jupyter is not listed in this manifest, so the command adds the notebook interface separately.

Exact Python and complete package versions for the saved execution are not recorded. These are setup instructions, not a verified environment lock.

## How to run

Open [heart_patient.ipynb](heart_patient.ipynb) to inspect saved outputs without executing cells. To reproduce the analysis later, use a separate working copy and run cells from top to bottom after resolving these prerequisites. Modelling cells fit estimators; export cells can write artifacts. No notebook was executed for this documentation.

The saved loading cells use Google Colab paths beginning with `/content/`. In Colab, upload the relevant CSVs. For local Jupyter, set the paths in a separate working copy to files beside the notebook:

```python
df = pd.read_csv("heart_missining.csv")
```

For notebook prediction, prepare inputs in the documented order and use the fitted estimator. Apply any fitted scaler/encoder to new inputs without refitting it on those inputs.

## Key findings

Random Forest has the highest recorded accuracy in this one split. The 717 raw duplicate rows create a substantial risk that equivalent records appear on both sides of the split, so the 99.02% result does not establish performance on new patients.

## Limitations

- Exact duplicate records remain before random splitting; results may reflect overlap between training and testing records.
- Mode imputation uses the entire dataset before splitting.
- Gradient Boosting and XGBoost have no trained-model results. Only KNN has a stored confusion matrix and classification report.
- The medical interpretation of several category codes is unavailable, and no clinical validation is documented.

## Future enhancements

These are proposals, not implemented functionality.

- Resolve duplicated records before validation, ideally splitting by a documented patient identifier.
- Fit imputation inside a training-only pipeline and use stratified validation.
- Either complete or remove the unused classifier experiments in a future code revision.
